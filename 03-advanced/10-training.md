# Module 10: Voice Training

> Piper TTS အတွက် custom voice train လုပ်ပုံကို ရှင်းလင်းထားပါသည်။

## Overview

Piper တွင် voice training အတွက် VITS (Variational Inference with adversarial learning for end-to-end Text-to-Speech) model ကို အသုံးပြုပါသည်။

## Training Pipeline

```
Audio Dataset → Preprocessing → Training → Export → Voice Model
```

### Steps

1. **Dataset Preparation** - Audio files နှင့် text transcription
2. **Preprocessing** - Phonemization နှင့် audio normalization
3. **Training** - VITS model train ခြင်း
4. **Export** - ONNX format သို့ export ခြင်း

## Prerequisites

### System Requirements

| Resource | Minimum | Recommended |
|----------|---------|-------------|
| GPU VRAM | 8 GB | 24 GB (RTX 3090/4090) |
| RAM | 16 GB | 128 GB |
| Storage | 50 GB | 200 GB |
| GPU | NVIDIA | NVIDIA A6000/RTX 4090 |

### Software Dependencies

```bash
# System packages
sudo apt-get install build-essential cmake ninja-build python3-dev

# Clone repository
git clone https://github.com/OHF-Voice/piper1-gpl.git
cd piper1-gpl

# Virtual environment
python3 -m venv .venv
source .venv/bin/activate

# Training dependencies
pip install -e '.[train]'

# Build Cython extension
./build_monotonic_align.sh

# Dev build
python3 setup.py build_ext --inplace
```

### espeak-ng

```bash
sudo apt-get install espeak-ng
```

## Training Steps

### Step 1: Dataset Preparation

Dataset directory structure:

```
dataset/
├── metadata.csv    # Audio-text pairs
└── wav/            # Audio files
    ├── 001.wav
    ├── 002.wav
    └── ...
```

#### metadata.csv Format

Single speaker:
```csv
001|This is the first utterance.
002|This is the second utterance.
003|Third utterance here.
```

Multi-speaker:
```csv
001|speaker_1|This is speaker one.
002|speaker_2|This is speaker two.
003|speaker_1|Speaker one again.
```

### Step 2: Training Command

```bash
python3 -m piper.train fit \
  --data.voice_name "my_voice" \
  --data.csv_path /path/to/metadata.csv \
  --data.audio_dir /path/to/wav/ \
  --model.sample_rate 22050 \
  --data.espeak_voice "en-us" \
  --data.cache_dir /path/to/cache/ \
  --data.config_path /path/to/config.json \
  --data.batch_size 32 \
  --ckpt_path /path/to/checkpoint.ckpt
```

### Training Parameters

| Parameter | ရှင်းလင်းချက် |
|-----------|-------------|
| `data.voice_name` | Voice အမည် |
| `data.csv_path` | CSV file path |
| `data.audio_dir` | Audio directory |
| `model.sample_rate` | Audio sample rate (22050) |
| `data.espeak_voice` | espeak-ng voice (e.g., "en-us") |
| `data.cache_dir` | Cache directory |
| `data.config_path` | Output config path |
| `data.batch_size` | Training batch size |
| `ckpt_path` | Fine-tune checkpoint path |

### Step 3: Monitor Training

```bash
# TensorBoard
tensorboard --logdir /path/to/lightning_logs
```

Loss metrics:
- **loss_disc_all** - Discriminator loss
- **loss_gen_all** - Generator loss

Training "done" when `loss_disc_all` levels off.

### Step 4: Export Model

```bash
python3 -m piper.train.export_onnx \
  --checkpoint /path/to/checkpoint.ckpt \
  --output-file /path/to/model.onnx
```

### Step 5: Test Voice

```bash
echo "This is a test of my new voice." | \
  python3 -m piper -m /path/to/model.onnx -f test.wav
```

## Fine-tuning

Fine-tuning သည် existing model မှ စတင်ပြီး အသံအသစ် train လုပ်ခြင်းဖြစ်ပါသည်။

### Benefits

- **Faster Training** - From scratch ထက် ပိုမြန်ခြင်း
- **Less Data** - ဒေတာ နည်းနည်းဖြင့် ရခြင်း
- **Better Quality** - Pre-trained features အသုံးပြုခြင်း

### Fine-tune Command

```bash
# Existing checkpoint download
wget https://huggingface.co/datasets/rhasspy/piper-checkpoints/resolve/main/en/en_US/lessac/medium/epoch=2164-step=1355540.ckpt

# Fine-tune
python3 -m piper.train fit \
  --data.voice_name "my_voice" \
  --data.csv_path /path/to/metadata.csv \
  --data.audio_dir /path/to/wav/ \
  --model.sample_rate 22050 \
  --data.espeak_voice "en-us" \
  --data.cache_dir /path/to/cache/ \
  --data.config_path /path/to/config.json \
  --data.batch_size 32 \
  --ckpt_path epoch=2164-step=1355540.ckpt
```

### Multi-Speaker Fine-tune

```bash
python3 -m piper.train fit \
  --data.voice_name "multi_voice" \
  --data.csv_path /path/to/metadata.csv \
  --data.audio_dir /path/to/wav/ \
  --model.sample_rate 22050 \
  --data.espeak_voice "en-us" \
  --resume_from_single_speaker_checkpoint /path/to/single_speaker.ckpt
```

## Quality Levels

| Quality | Sample Rate | Config | Best For |
|---------|-------------|--------|----------|
| Low | 16,000 Hz | Smaller model | Embedded devices |
| Medium | 22,050 Hz | Default | General use |
| High | 22,050 Hz | Larger model | Best quality |

```bash
# High quality training
python3 -m piper.train fit \
  --quality high \
  ...
```

## Custom Phonemes

### Text Phoneme Mode

```bash
python3 -m piper.train fit \
  --data.phoneme_type text \
  ...
```

CSV format:
```csv
001|phonemes_for_utterance_1
002|phonemes_for_utterance_2
```

### Custom Phoneme IDs

```bash
python3 -m piper.train fit \
  --data.data_type phoneme_ids \
  --data.num_symbols 256 \
  --data.phonemes_path /path/to/phoneme_map.json \
  ...
```

## Training Tips

### Batch Size

- **8 GB VRAM** - batch_size 8-16
- **24 GB VRAM** - batch_size 32
- **48 GB VRAM** - batch_size 64+

```bash
# Max phoneme IDs (drop long sentences)
--max-phoneme-ids 400
```

### Training Duration

| Type | Epochs |
|------|--------|
| From scratch | ~2000 |
| Fine-tuning | ~1000 |

### Monitoring

```bash
# TensorBoard
tensorboard --logdir /path/to/lightning_logs
```

Look for:
- `loss_disc_all` leveling off
- `loss_gen_all` stabilizing

## Hardware Recommendations

| GPU | VRAM | Batch Size |
|-----|------|-----------|
| RTX 3060 | 12 GB | 16 |
| RTX 3090 | 24 GB | 32 |
| RTX 4090 | 24 GB | 32 |
| A6000 | 48 GB | 64 |
| RX 7600 | 8 GB | 8 |

## Troubleshooting

### Out of Memory

```bash
# Reduce batch size
--data.batch_size 8

# Limit phoneme length
--max-phoneme-ids 200
```

### Poor Quality

- More training data
- Longer training
- Fine-tune from existing checkpoint
- Check audio quality

### Slow Training

- Use GPU
- Increase batch size
- Use fine-tuning instead of from scratch

---

**နောက်တစ်ဆင့်**: [Module 11: Dataset Preparation](11-dataset-prep.md)

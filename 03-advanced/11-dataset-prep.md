# Module 11: Dataset Preparation

> Piper TTS voice training အတွက် dataset preparation ပြုလုပ်ပုံကို ရှင်းလင်းထားပါသည်။

## Dataset Requirements

### Audio Requirements

| Requirement | Specification |
|-------------|--------------|
| Format | WAV (recommended) |
| Sample Rate | 22,050 Hz (recommended) |
| Bit Depth | 16-bit |
| Channels | Mono (single channel) |
| Quality | Clean, no background noise |
| Duration | 5-15 seconds per utterance |

### Text Requirements

| Requirement | Specification |
|-------------|--------------|
| Encoding | UTF-8 |
| Language | Match espeak-ng voice |
| Coverage | Diverse sentences |
| Accuracy | Exact transcription |

## Dataset Structure

```
dataset/
├── metadata.csv        # Audio-text mapping
├── wav/               # Audio files
│   ├── 0001.wav
│   ├── 0002.wav
│   └── ...
└── README.md          # Dataset description
```

## metadata.csv Format

### Single Speaker

```csv
0001|This is the first sentence.
0002|This is the second sentence.
0003|Third utterance here.
```

Format: `<filename>|<text>`

### Multi-Speaker

```csv
0001|speaker_1|Hello from speaker one.
0002|speaker_2|Hello from speaker two.
0003|speaker_1|Speaker one again.
```

Format: `<filename>|<speaker_name>|<text>`

## Audio Preparation

### Recording Guidelines

1. **Quiet Environment** - Background noise နည်းသော နေရာ
2. **Consistent Distance** - Microphone နှင့် အကွာအဝေး တသမတ်တည်း
3. **Natural Pace** - သဘာဝကျသော စကားပြောနှုန်း
4. **Clear Articulation** - ရှင်းလင်းသော အသံထွက်

### Audio Processing

```bash
# Sample rate convert
sox input.wav -r 22050 output.wav

# Mono convert
sox input.wav output.wav channels 1

# Normalize volume
sox input.wav output.wav norm

# Trim silence
sox input.wav output.wav silence 1 0.1 1% reverse silence 1 0.1 1% reverse
```

### Batch Processing

```bash
#!/bin/bash
# All audio files ကို process ခြင်း
for file in raw_audio/*.wav; do
    filename=$(basename "$file")
    sox "$file" "wav/$filename" \
        rate 22050 \
        channels 1 \
        norm \
        silence 1 0.1 1% reverse silence 1 0.1 1% reverse
done
```

## Text Preparation

### Transcription Guidelines

1. **Exact Match** - Audio တွင် ပြောသည့်အတိုင်း ရေးခြင်း
2. **Punctuation** - Punctuation marks ထည့်ခြင်း (`.`, `,`, `?`, `!`)
3. **Numbers** - Text အဖြစ် ရေးခြင်း ("twenty-one" not "21")
4. **Abbreviations** - Expand လုပ်ခြင်း ("Doctor" not "Dr.")
5. **Special Characters** - UTF-8 encoding သုံးခြင်း

### Text Normalization

```python
import re

def normalize_text(text):
    """Text normalization"""
    # Numbers to words (basic)
    text = re.sub(r'(\d+)', lambda x: num2words(int(x.group())), text)
    
    # Abbreviations
    text = text.replace("Dr.", "Doctor")
    text = text.replace("Mr.", "Mister")
    
    # Clean whitespace
    text = re.sub(r'\s+', ' ', text).strip()
    
    return text
```

## Dataset Size

### Minimum Requirements

| Type | Utterances | Duration |
|------|-----------|----------|
| Fine-tune | 50-100 | 10-30 min |
| From scratch | 1000+ | 5-10 hours |
| Production | 5000+ | 20+ hours |

### Quality vs Quantity

- **Quality > Quantity** - Clean audio ပိုအရေးကြီးပါသည်
- **Diverse Content** - စာကြောင်းအမျိုးမျိုး ပါဝင်ခြင်း
- **Consistent Quality** - Audio quality တသမတ်တည်း

## Data Collection

### Sources

1. **Audiobooks** - Professional narration
2. **Podcasts** - Clean speech
3. **Custom Recording** - Target speaker
4. **Public Datasets** - LJSpeech, VCTK, etc.

### Public Datasets

| Dataset | Language | Speakers |
|---------|----------|----------|
| LJSpeech | English | 1 |
| VCTK | English | 109 |
| LibriTTS | English | 2456 |
| Common Voice | Multi | Many |

## Preprocessing

### Piper Preprocess Command

```bash
python3 -m piper_train.preprocess \
  --language en-us \
  --input-dir /path/to/dataset/ \
  --output-dir /path/to/training_dir/ \
  --dataset-format ljspeech \
  --single-speaker \
  --sample-rate 22050
```

### Output Files

```
training_dir/
├── config.json       # Voice config
├── dataset.jsonl     # Processed dataset
├── audio/            # Normalized audio (.pt)
└── ...
```

## Validation

### Dataset Check

```python
import csv

def validate_dataset(csv_path, wav_dir):
    """Dataset validation"""
    with open(csv_path, 'r') as f:
        reader = csv.reader(f, delimiter='|')
        for row in reader:
            filename = row[0]
            text = row[-1]
            
            # Check audio file exists
            wav_path = f"{wav_dir}/{filename}.wav"
            assert os.path.exists(wav_path), f"Missing: {wav_path}"
            
            # Check text not empty
            assert len(text.strip()) > 0, f"Empty text: {filename}"
            
    print("Dataset validation passed!")
```

### Audio Quality Check

```bash
# Audio info
soxi wav/*.wav

# Check for clipping
sox wav/*.wav -n stat 2>&1 | grep "Maximum amplitude"
```

## Best Practices

1. **Start Small** - Fine-tune ဖြင့် စတင်ခြင်း
2. **Clean Audio** - Background noise ဖယ်ရှားခြင်း
3. **Consistent Recording** - Same microphone, same environment
4. **Diverse Sentences** - စာကြောင်းအမျိုးမျိုး
5. **Accurate Transcription** - Text မှန်ကန်ခြင်း
6. **Punctuation** - Punctuation marks ထည့်ခြင်း

## Example Dataset Creation

```python
import os
import csv

def create_dataset(audio_dir, output_csv):
    """metadata.csv ဖန်တီးခြင်း"""
    with open(output_csv, 'w', newline='') as f:
        writer = csv.writer(f, delimiter='|')
        
        for filename in sorted(os.listdir(audio_dir)):
            if filename.endswith('.wav'):
                utt_id = filename.replace('.wav', '')
                # Transcription file မှ text ဖတ်ခြင်း
                txt_path = os.path.join(audio_dir, f"{utt_id}.txt")
                if os.path.exists(txt_path):
                    with open(txt_path, 'r') as txt:
                        text = txt.read().strip()
                    writer.writerow([utt_id, text])

create_dataset('wav/', 'metadata.csv')
```

---

**နောက်တစ်ဆင့်**: [Module 12: Model Export နှင့် Deployment](12-export-deploy.md)

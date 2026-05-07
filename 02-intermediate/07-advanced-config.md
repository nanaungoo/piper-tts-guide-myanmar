# Module 7: Advanced Configuration

> Piper TTS ၏ advanced configuration options များကို ရှင်းလင်းထားပါသည်။

## Voice Config File

Voice config file (`.onnx.json`) တွင် အောက်ပါ settings များ ပါဝင်ပါသည်:

```json
{
  "audio": {
    "sample_rate": 22050
  },
  "espeak": {
    "language": "en-us"
  },
  "num_symbols": 256,
  "num_speakers": 1,
  "phoneme_id_map": { ... },
  "inference": {
    "noise_scale": 0.667,
    "length_scale": 1.0,
    "noise_w_scale": 0.8
  }
}
```

## Inference Parameters

### noise_scale

Generator ထဲသို့ ထည့်သော noise ပမာဏ:

| Value | Effect |
|-------|--------|
| 0.0 | No variation (deterministic) |
| 0.333 | Less variation |
| 0.667 | Default |
| 1.0 | More variation |

```python
syn_config = SynthesisConfig(noise_scale=0.5)  # Less variation
```

### length_scale

Speaking speed control:

| Value | Effect |
|-------|--------|
| 0.5 | 2x faster |
| 0.75 | 1.33x faster |
| 1.0 | Normal speed |
| 1.5 | 1.5x slower |
| 2.0 | 2x slower |

```python
syn_config = SynthesisConfig(length_scale=0.8)  # Slightly faster
```

### noise_w_scale

Phoneme width variation:

| Value | Effect |
|-------|--------|
| 0.0 | No width variation |
| 0.4 | Less variation |
| 0.8 | Default |
| 1.2 | More variation |

## Audio Settings

### Sample Rate

| Quality | Sample Rate |
|---------|-------------|
| Low | 16,000 Hz |
| Medium | 22,050 Hz |
| High | 22,050 Hz |

### Volume Normalization

```python
# Auto normalization enable
syn_config = SynthesisConfig(normalize_audio=True)

# Raw audio (no normalization)
syn_config = SynthesisConfig(normalize_audio=False)
```

## Phoneme System

### espeak-ng Phonemes

Default ဖြင့် Piper သည် espeak-ng ကို phonemization အတွက် အသုံးပြုပါသည်:

```python
# espeak-ng phonemes
"espeak": {
    "language": "en-us"
}
```

### Custom Phonemes

Custom phoneme set အသုံးပြုနိုင်ပါသည်:

```python
"phoneme_type": "text"

# Custom phoneme id map
"phoneme_id_map": {
    "_": [0],    # PAD
    "^": [1],    # BOS
    "$": [2],    # EOS
    " ": [3],    # Whitespace
    "a": [4],
    "b": [5],
    ...
}
```

### Special Phoneme IDs

| ID | Symbol | ရှင်းလင်းချက် |
|----|--------|-------------|
| 0 | `_` | Padding (PAD) |
| 1 | `^` | Beginning of utterance (BOS) |
| 2 | `$` | End of utterance (EOS) |
| 3 | ` ` | Word separator (whitespace) |

## Multi-Speaker Configuration

```json
{
  "num_speakers": 3,
  "speaker_id_map": {
    "speaker_1": 0,
    "speaker_2": 1,
    "speaker_3": 2
  }
}
```

```python
# Speaker selection
voice.synthesize_wav("Hello", wav_file, speaker_id=0)
voice.synthesize_wav("Hello", wav_file, speaker_id=1)
```

## espeak-ng Integration

### Language Selection

```bash
# espeak-ng voices
espeak-ng --voices

# IPA output
espeak-ng -v en-us --ipa=3 -q "hello"
```

### Raw Phoneme Injection

```python
text = "The word is [[ həlˈəʊ ]]"
voice.synthesize_wav(text, wav_file)
```

```bash
# Command line
echo "I am [[ bˈætmæn ]]" | python3 -m piper -m en_US-lessac-medium -f batman.wav
```

## Performance Tuning

### GPU Acceleration

```python
# GPU enable
voice = PiperVoice.load("model.onnx", use_cuda=True)
```

```bash
# GPU package install
pip install onnxruntime-gpu

# CUDA check
python3 -c "import onnxruntime; print(onnxruntime.get_available_providers())"
```

### Batch Processing Optimization

```python
import wave
from piper import PiperVoice

# Model ကို တစ်ခါတည်း load
voice = PiperVoice.load("en_US-lessac-medium.onnx")

# Multiple texts process
texts = ["Text 1", "Text 2", "Text 3"]
for i, text in enumerate(texts):
    with wave.open(f"output_{i}.wav", "wb") as wav_file:
        voice.synthesize_wav(text, wav_file)
```

### Memory Management

```python
# Model unload
del voice
import gc
gc.collect()
```

## Environment Variables

| Variable | ရှင်းလင်းချက် |
|----------|-------------|
| `PIPER_DATA_DIR` | Default voice directory |
| `ONNXRUNTIME_PROVIDER` | ONNX Runtime provider |

## Logging

```python
import logging

logging.basicConfig(level=logging.DEBUG)
logger = logging.getLogger("piper")
```

## Advanced Synthesis

### Custom Audio Processing

```python
import wave
import numpy as np
from piper import PiperVoice

voice = PiperVoice.load("en_US-lessac-medium.onnx")

# Raw audio data ရယူခြင်း
for chunk in voice.synthesize("Process raw audio."):
    audio_data = chunk.audio_int16_bytes
    sample_rate = chunk.sample_rate
    # Custom processing...
```

### Multiple Output Formats

```python
import wave
from piper import PiperVoice

voice = PiperVoice.load("en_US-lessac-medium.onnx")

# WAV output
with wave.open("output.wav", "wb") as wav_file:
    voice.synthesize_wav("WAV output.", wav_file)

# Raw PCM output
with open("output.pcm", "wb") as pcm_file:
    for chunk in voice.synthesize("PCM output."):
        pcm_file.write(chunk.audio_int16_bytes)
```

## Troubleshooting

### Model Loading Error

```bash
# File ရှိမရှိ စစ်ဆေးခြင်း
ls -la *.onnx *.onnx.json

# Config file format စစ်ဆေးခြင်း
python3 -c "import json; json.load(open('model.onnx.json'))"
```

### Audio Quality Issues

```python
# Parameters adjust ခြင်း
syn_config = SynthesisConfig(
    noise_scale=0.333,      # Less noise
    length_scale=1.0,       # Normal speed
    normalize_audio=True,   # Auto normalize
)
```

### Performance Issues

```bash
# GPU check
nvidia-smi

# ONNX Runtime providers
python3 -c "import onnxruntime; print(onnxruntime.get_available_providers())"
```

---

**နောက်တစ်ဆင့်**: [Module 8: Home Assistant Integration](08-home-assistant.md)

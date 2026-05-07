# Module 2: Installation နှင့် Setup

> Piper TTS ကို install လုပ်ပုံနှင့် voice download ပြုလုပ်ပုံကို ရှင်းလင်းထားပါသည်။

## Installation Methods

### Method 1: pip (Recommended)

```bash
pip install piper-tts
```

### Method 2: Binary Releases

GitHub Releases မှ pre-built binaries download လုပ်နိုင်ပါသည်:

| Platform | Download |
|----------|----------|
| Linux x64 | [piper_amd64.tar.gz](https://github.com/rhasspy/piper/releases/download/v1.2.0/piper_amd64.tar.gz) |
| Linux ARM64 | [piper_arm64.tar.gz](https://github.com/rhasspy/piper/releases/download/v1.2.0/piper_arm64.tar.gz) |
| Linux ARMv7 | [piper_armv7.tar.gz](https://github.com/rhasspy/piper/releases/download/v1.2.0/piper_armv7.tar.gz) |

```bash
# Download နှင့် extract
wget https://github.com/rhasspy/piper/releases/download/v1.2.0/piper_amd64.tar.gz
tar xzf piper_amd64.tar.gz
```

### Method 3: From Source

```bash
git clone https://github.com/OHF-Voice/piper1-gpl.git
cd piper1-gpl
python3 -m venv .venv
source .venv/bin/activate
pip install -e .[dev]
```

## System Dependencies (Build from Source)

```bash
sudo apt-get install build-essential cmake ninja-build
```

## Voice Download

### Download Voices

```bash
# Voice list ကြည့်ခြင်း
python3 -m piper.download_voices

# Specific voice download
python3 -m piper.download_voices en_US-lessac-medium

# Custom directory တွင် download
python3 -m piper.download_voices en_US-lessac-medium --data-dir /path/to/voices/
```

### Voice Files

Voice တစ်ခုတွင် file ၂ ခု ပါဝင်ပါသည်:

```
en_US-lessac-medium.onnx       # Model file
en_US-lessac-medium.onnx.json  # Config file
```

### Manual Download

[Hugging Face](https://huggingface.co/rhasspy/piper-voices/tree/main) မှ direct download လုပ်နိုင်ပါသည်:

```bash
# Model file
wget https://huggingface.co/rhasspy/piper-voices/resolve/v1.0.0/en/en_US/lessac/medium/en_US-lessac-medium.onnx

# Config file
wget https://huggingface.co/rhasspy/piper-voices/resolve/v1.0.0/en/en_US/lessac/medium/en_US-lessac-medium.onnx.json
```

## Dependencies

### Optional: ffmpeg

Audio playback အတွက် `ffplay` install လုပ်နိုင်ပါသည်:

```bash
sudo apt-get install ffmpeg
```

### Optional: onnxruntime-gpu

GPU acceleration အတွက်:

```bash
pip install onnxruntime-gpu
```

## Installation စစ်ဆေးခြင်း

```bash
# piper version
python3 -m piper --help

# Quick test
echo "Hello, this is a test." | python3 -m piper -m en_US-lessac-medium -f test.wav
```

## Installation ပြဿနာများ

### Module Not Found

```bash
# Virtual environment အသုံးပြုပါ
python3 -m venv .venv
source .venv/bin/activate
pip install piper-tts
```

### Audio Device Issues

```bash
# ffplay ဖြင့် play ခြင်း
ffplay test.wav

# aplay ဖြင့် play ခြင်း
aplay test.wav
```

### Voice Not Found

```bash
# Voice directory စစ်ဆေးခြင်း
ls -la en_US-lessac-medium*

# Data directory သတ်မှတ်ခြင်း
python3 -m piper -m en_US-lessac-medium --data-dir /path/to/voices/ -f test.wav -- "Test"
```

## Environment Setup

### Python Virtual Environment

```bash
# ဖန်တီးခြင်း
python3 -m venv piper-env

# activate ခြင်း
source piper-env/bin/activate   # Linux/Mac
piper-env\Scripts\activate      # Windows

# piper install
pip install piper-tts

# deactivate
deactivate
```

### Data Directory Structure

```
voices/
├── en_US-lessac-medium.onnx
├── en_US-lessac-medium.onnx.json
├── de_DE-thorsten-medium.onnx
├── de_DE-thorsten-medium.onnx.json
└── ...
```

---

**နောက်တစ်ဆင့်**: [Module 3: Command Line အသုံးပြုပုံ](03-basic-usage.md)

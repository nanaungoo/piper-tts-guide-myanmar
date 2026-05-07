# Piper TTS Learning Path

> **Piper** သည် fast, local neural text-to-speech engine ဖြစ်ပြီး espeak-ng ကို phonemization အတွက် embed လုပ်ထားပါသည်။ VITS (Variational Inference with adversarial learning for end-to-end Text-to-Speech) model ကို အသုံးပြုထားပြီး ONNX Runtime ဖြင့် inference လုပ်ပါသည်။

## 📚 Learning Path ဖွဲ့စည်းပုံ

| Section | အကြောင်းအရာ | Level |
|---------|-------------|-------|
| [Module 1](01-beginner/01-introduction.md) | Piper TTS မိတ်ဆက် | 🟢 Beginner |
| [Module 2](01-beginner/02-installation.md) | Installation နှင့် Setup | 🟢 Beginner |
| [Module 3](01-beginner/03-basic-usage.md) | Command Line အသုံးပြုပုံ | 🟢 Beginner |
| [Module 4](01-beginner/04-voices.md) | Voices နှင့် Languages | 🟢 Beginner |
| [Module 5](02-intermediate/05-python-api.md) | Python API | 🟡 Intermediate |
| [Module 6](02-intermediate/06-http-api.md) | HTTP API / Web Server | 🟡 Intermediate |
| [Module 7](02-intermediate/07-advanced-config.md) | Advanced Configuration | 🟡 Intermediate |
| [Module 8](02-intermediate/08-home-assistant.md) | Home Assistant Integration | 🟡 Intermediate |
| [Module 9](03-advanced/09-building.md) | Source Code မှ Build ခြင်း | 🔴 Advanced |
| [Module 10](03-advanced/10-training.md) | Voice Training | 🔴 Advanced |
| [Module 11](03-advanced/11-dataset-prep.md) | Dataset Preparation | 🔴 Advanced |
| [Module 12](03-advanced/12-export-deploy.md) | Model Export နှင့် Deployment | 🔴 Advanced |

## 🎯 Learning Goals

### Beginner Level
- Piper TTS ဆိုတာ ဘာလဲ နားလည်ခြင်း
- Installation နှင့် basic command line usage
- Voice download နှင့် selection

### Intermediate Level
- Python API ဖြင့် application ထဲတွင် အသုံးပြုခြင်း
- HTTP server ဖြင့် speech service ဖန်တီးခြင်း
- Configuration tuning နှင့် Home Assistant integration

### Advanced Level
- Source code မှ compile ခြင်း
- Custom voice training
- Dataset preparation နှင့် model deployment

## 📋 Prerequisites

- Python 3.8+
- Basic command line knowledge
- Linux, Windows, သို့မဟုတ် Mac OS
- GPU (advanced training အတွက် NVIDIA GPU recommended)

## 🏗️ Architecture Overview

```
┌─────────────────────────────────────────────────┐
│                  Piper TTS                       │
├─────────────────────────────────────────────────┤
│  ┌──────────┐  ┌──────────┐  ┌──────────────┐  │
│  │   Text   │→ │ espeak-ng│→ │ VITS Model   │  │
│  │  Input   │  │Phonemizer│  │  (ONNX RT)   │  │
│  └──────────┘  └──────────┘  └──────────────┘  │
│                      ↓              ↓            │
│               ┌──────────┐  ┌──────────────┐    │
│               │ Phoneme  │  │ Audio Output │    │
│               │   IDs    │  │   (WAV)      │    │
│               └──────────┘  └──────────────┘    │
└─────────────────────────────────────────────────┘
```

## 🔗 Links

| Resource | Link |
|----------|------|
| GitHub Repository | [OHF-Voice/piper1-gpl](https://github.com/OHF-Voice/piper1-gpl) |
| Original Repository | [rhasspy/piper](https://github.com/rhasspy/piper) |
| Voice Models | [rhasspy/piper-voices](https://huggingface.co/rhasspy/piper-voices) |
| Training Checkpoints | [rhasspy/piper-checkpoints](https://huggingface.co/datasets/rhasspy/piper-checkpoints) |
| Voice Samples | [rhasspy.github.io/piper-samples](https://rhasspy.github.io/piper-samples) |
| Demo | [rhasspy.github.io/piper-samples/demo.html](https://rhasspy.github.io/piper-samples/demo.html) |

## 📜 License

Piper ကို GPL license ဖြင့် ထုတ်ပြန်ထားပါသည်။ Voice models များတွင် ကိုယ်ပိုင် license ရှိနိုင်ပါသည်။

---

> **Reference**: [Piper TTS](https://github.com/OHF-Voice/piper1-gpl) | [rhasspy/piper-voices](https://huggingface.co/rhasspy/piper-voices)

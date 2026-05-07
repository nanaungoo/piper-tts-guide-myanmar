# Module 1: Piper TTS မိတ်ဆက်

> Piper သည် fast, local neural text-to-speech engine ဖြစ်ပြီး GPU မလိုအပ်ဘဲ real-time speech synthesis ပြုလုပ်နိုင်ပါသည်။

## Piper TTS ဆိုတာ ဘာလဲ？

Piper သည် [Open Home Foundation](https://www.openhomefoundation.org/) မှ maintain လုပ်သော open source neural text-to-speech system ဖြစ်ပါသည်။ Local တွင် run ပြီး internet connection မလိုအပ်ပါ။

### အဓိက လက္ခဏာများ

| Feature | ရှင်းလင်းချက် |
|---------|-------------|
| **Fast** | Real-time speech synthesis |
| **Local** | Internet connection မလိုအပ်ခြင်း |
| **Neural** | VITS deep learning model အသုံးပြုခြင်း |
| **Compact** | Voice model တစ်ခုလုံး MB အနည်းငယ်သာ |
| **Multi-language** | ဘာသာစကား ၃၀ ကျော် support |
| **ONNX Runtime** | Cross-platform inference engine |

## Piper အသုံးပြးသူများ

Piper ကို အောက်ပါ projects များတွင် အသုံးပြုပါသည်:

- **Home Assistant** - Smart home voice control
- **NVDA** - Screen reader for visually impaired
- **Open Voice OS (OVOS)** - Open source voice assistant
- **LocalAI** - Local AI inference platform
- **JetsonGPT** - NVIDIA Jetson-based AI

## Architecture

```
Text Input
    ↓
┌─────────────────┐
│   espeak-ng     │ ← Phonemization (text → phonemes)
│   Phonemizer    │
└─────────────────┘
    ↓
┌─────────────────┐
│  Phoneme IDs    │ ← Phoneme → numerical ID mapping
│   Conversion    │
└─────────────────┘
    ↓
┌─────────────────┐
│  VITS Model     │ ← Neural speech synthesis
│  (ONNX Runtime) │
└─────────────────┘
    ↓
Audio Output (WAV)
```

### Components

1. **espeak-ng** - Text ကို phonemes သို့ ပြောင်းလဲခြင်း
2. **Phoneme ID Map** - Phonemes ကို numerical IDs သို့ mapping
3. **VITS Model** - Neural network model ဖြင့် speech synthesis
4. **ONNX Runtime** - Model inference engine

## VITS Model ဆိုတာ ဘာလဲ？

VITS (Variational Inference with adversarial learning for end-to-end Text-to-Speech) သည် end-to-end TTS model ဖြစ်ပါသည်။

### VITS ၏ အားသာချက်များ

- **End-to-end** - Text မှ audio သို့ တိုက်ရိုက်ပြောင်းလဲခြင်း
- **High Quality** - Natural sounding speech
- **Fast** - Real-time inference
- **Compact** - သေးငယ်သော model size

## Voice Quality Levels

| Quality | Sample Rate | Model Size | Usage |
|---------|-------------|------------|-------|
| **Low** | 16,000 Hz | Smaller | Resource-limited devices |
| **Medium** | 22,050 Hz | Medium | General use (recommended) |
| **High** | 22,050 Hz | Larger | Best quality |

## Piper vs Other TTS Systems

| Feature | Piper | eSpeak NG | Google TTS |
|---------|-------|-----------|------------|
| Type | Neural | Formant | Neural |
| Local | ✅ | ✅ | ❌ |
| Quality | High | Medium | High |
| Size | Small | Very Small | N/A |
| Speed | Fast | Very Fast | Fast |
| Languages | 30+ | 100+ | 40+ |
| Training | ✅ | ❌ | ❌ |

## Model Files

Voice တစ်ခုအတွက် file ၂ ခု လိုအပ်ပါသည်:

1. **`.onnx`** - Model file (e.g., `en_US-lessac-medium.onnx`)
2. **`.onnx.json`** - Config file (e.g., `en_US-lessac-medium.onnx.json`)

## Use Cases

- **Smart Home** - Home Assistant voice responses
- **Accessibility** - Screen readers, text readers
- **Education** - Language learning tools
- **Gaming** - NPC dialogue
- **Content Creation** - Video narration, podcast
- **Embedded Systems** - Raspberry Pi, IoT devices

## Supported Platforms

| Platform | Status |
|----------|--------|
| Linux (x64) | ✅ Full support |
| Linux (ARM64) | ✅ Raspberry Pi 4 |
| Linux (ARMv7) | ✅ Raspberry Pi 3 |
| Windows (x64) | ✅ Full support |
| macOS | ✅ Full support |

---

**နောက်တစ်ဆင့်**: [Module 2: Installation နှင့် Setup](02-installation.md)

# Module 3: Command Line အသုံးပြုပုံ

> Piper TTS ၏ command line interface ကို အသုံးပြုပုံကို ရှင်းလင်းထားပါသည်။

## အခြေခံ Command များ

### Text to Speech

```bash
# WAV file ထုတ်ခြင်း
echo "Hello, this is Piper TTS." | python3 -m piper -m en_US-lessac-medium -f output.wav

# Direct text input
python3 -m piper -m en_US-lessac-medium -f output.wav -- "This is a test sentence."
```

### Audio Playback

```bash
# ffplay ဖြင့် တိုက်ရိုက် play ခြင်း (file မသိမ်း)
echo "Hello world" | python3 -m piper -m en_US-lessac-medium

# WAV file ဖြင့် play ခြင်း
echo "Hello world" | python3 -m piper -m en_US-lessac-medium -f output.wav
ffplay output.wav
```

### File Input

```bash
# File မှ text ဖတ်ခြင်း
python3 -m piper -m en_US-lessac-medium -f output.wav --input-file input.txt
```

## Command Line Options

| Option | ရှင်းလင်းချက် |
|--------|-------------|
| `-m, --model` | Voice model name/path |
| `-f, --output-file` | Output WAV file path |
| `--data-dir` | Voice data directory |
| `--cuda` | GPU acceleration ဖွင့်ခြင်း |
| `--input-file` | Input text file(s) |
| `--sentence-silence` | Sentence ကြား silence (seconds) |
| `--volume` | Volume multiplier (default: 1.0) |
| `--no-normalize` | Auto volume normalization ပိတ်ခြင်း |
| `--output-raw` | Raw audio output (streaming) |
| `--length_scale` | Speaking speed (default: 1.0) |
| `--noise_scale` | Audio variation (default: 0.667) |
| `--noise_w_scale` | Phoneme width variation (default: 0.8) |

## Practical Examples

### 1. Basic Text to Speech

```bash
echo "Welcome to the world of speech synthesis." | \
  python3 -m piper -m en_US-lessac-medium -f welcome.wav
```

### 2. Multiple Sentences

```bash
cat << EOF | python3 -m piper -m en_US-lessac-medium -f multi.wav
This is the first sentence.
This is the second sentence.
And this is the third one.
EOF
```

### 3. Different Voices

```bash
# English (American)
echo "Hello" | python3 -m piper -m en_US-lessac-medium -f en.wav

# German
echo "Hallo" | python3 -m piper -m de_DE-thorsten-medium -f de.wav

# French
echo "Bonjour" | python3 -m piper -m fr_FR-siwis-medium -f fr.wav
```

### 4. Speed Control

```bash
# Slower speech (length_scale > 1.0)
echo "Slow speech" | python3 -m piper -m en_US-lessac-medium --length_scale 1.5 -f slow.wav

# Faster speech (length_scale < 1.0)
echo "Fast speech" | python3 -m piper -m en_US-lessac-medium --length_scale 0.7 -f fast.wav
```

### 5. Volume Control

```bash
# Louder
echo "Louder voice" | python3 -m piper -m en_US-lessac-medium --volume 1.5 -f loud.wav

# Quieter
echo "Quieter voice" | python3 -m piper -m en_US-lessac-medium --volume 0.5 -f quiet.wav
```

### 6. GPU Acceleration

```bash
echo "GPU accelerated" | python3 -m piper -m en_US-lessac-medium --cuda -f gpu.wav
```

### 7. Multiple Files

```bash
python3 -m piper -m en_US-lessac-medium -f output.wav \
  --input-file file1.txt --input-file file2.txt
```

## Raw Phonemes

Piper တွင် raw espeak-ng phonemes ထည့်နိုင်ပါသည်:

```bash
# Phonemes ထည့်ခြင်း
echo "I am the [[ bˈætmæn ]] not [[bɹˈuːs wˈe‍ɪn]]" | \
  python3 -m piper -m en_US-lessac-medium -f batman.wav
```

### espeak-ng ဖြင့် Phonemes ရယူခြင်း

```bash
# IPA phonemes ရယူခြင်း
espeak-ng -v en-us --ipa=3 -q "hello"
# Output: həlˈəʊ

# Phonemes ဖြင့် speech
echo "The word is [[ həlˈəʊ ]]" | \
  python3 -m piper -m en_US-lessac-medium -f phoneme.wav
```

## Streaming Output

```bash
# Raw audio stream output
echo "Streaming audio" | python3 -m piper -m en_US-lessac-medium --output-raw | aplay -r 22050 -f S16_LE -t raw -
```

## Batch Processing

### Multiple Text Files

```bash
#!/bin/bash
for file in *.txt; do
    output="${file%.txt}.wav"
    python3 -m piper -m en_US-lessac-medium -f "$output" --input-file "$file"
    echo "Generated: $output"
done
```

### Text Split ဖြင့်

```bash
# Long text ကို split ခြင်း
cat long_text.txt | split -l 10 - chunk_
for chunk in chunk_*; do
    python3 -m piper -m en_US-lessac-medium -f "${chunk}.wav" --input-file "$chunk"
done
```

## Command Output Summary

```bash
# Help ကြည့်ခြင်း
python3 -m piper --help

# Voice list
python3 -m piper.download_voices
```

---

**နောက်တစ်ဆင့်**: [Module 4: Voices နှင့် Languages](04-voices.md)

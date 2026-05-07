# Module 5: Python API

> Piper TTS ၏ Python API ကို application များတွင် အသုံးပြုပုံကို ရှင်းလင်းထားပါသည်။

## Installation

```bash
pip install piper-tts
```

## Basic Usage

### Simple WAV Generation

```python
import wave
from piper import PiperVoice

# Voice load ခြင်း
voice = PiperVoice.load("en_US-lessac-medium.onnx")

# WAV file ထုတ်ခြင်း
with wave.open("output.wav", "wb") as wav_file:
    voice.synthesize_wav("Welcome to Piper TTS!", wav_file)
```

### Voice Loading

```python
from piper import PiperVoice

# File path ဖြင့် load
voice = PiperVoice.load("/path/to/en_US-lessac-medium.onnx")

# GPU acceleration
voice = PiperVoice.load("en_US-lessac-medium.onnx", use_cuda=True)
```

## Synthesis Configuration

```python
from piper import PiperVoice, SynthesisConfig

voice = PiperVoice.load("en_US-lessac-medium.onnx")

# Configuration ဖန်တီးခြင်း
syn_config = SynthesisConfig(
    volume=0.5,              # Volume (0.0-1.0+, default: 1.0)
    length_scale=1.0,        # Speed (lower=faster, higher=slower)
    noise_scale=0.667,       # Audio variation
    noise_w_scale=0.8,       # Phoneme width variation
    normalize_audio=True,    # Auto volume normalization
)

with wave.open("output.wav", "wb") as wav_file:
    voice.synthesize_wav("Custom configuration.", wav_file, syn_config=syn_config)
```

### Configuration Parameters

| Parameter | Default | ရှင်းလင်းချက် |
|-----------|---------|-------------|
| `volume` | 1.0 | Volume multiplier |
| `length_scale` | 1.0 | Speaking speed |
| `noise_scale` | 0.667 | Generator noise |
| `noise_w_scale` | 0.8 | Phoneme width variation |
| `normalize_audio` | True | Auto normalization |

## Streaming Audio

```python
from piper import PiperVoice

voice = PiperVoice.load("en_US-lessac-medium.onnx")

# Streaming synthesis
for chunk in voice.synthesize("Streaming audio output."):
    # Audio format set ခြင်း
    set_audio_format(chunk.sample_rate, chunk.sample_width, chunk.sample_channels)
    # Audio data write ခြင်း
    write_raw_data(chunk.audio_int16_bytes)
```

### Streaming with PyAudio

```python
import pyaudio
from piper import PiperVoice

voice = PiperVoice.load("en_US-lessac-medium.onnx")
p = pyaudio.PyAudio()

stream = None
for chunk in voice.synthesize("Hello, streaming audio!"):
    if stream is None:
        stream = p.open(
            format=p.get_format_from_width(chunk.sample_width),
            channels=chunk.sample_channels,
            rate=chunk.sample_rate,
            output=True
        )
    stream.write(chunk.audio_int16_bytes)

stream.stop_stream()
stream.close()
p.terminate()
```

## Multi-line Text

```python
from piper import PiperVoice
import wave

voice = PiperVoice.load("en_US-lessac-medium.onnx")

text = """
This is the first sentence.
This is the second sentence.
And this is the third one.
"""

with wave.open("multi.wav", "wb") as wav_file:
    voice.synthesize_wav(text, wav_file)
```

## File Input

```python
from piper import PiperVoice
import wave

voice = PiperVoice.load("en_US-lessac-medium.onnx")

# File မှ text ဖတ်ခြင်း
with open("input.txt", "r") as f:
    text = f.read()

with wave.open("from_file.wav", "wb") as wav_file:
    voice.synthesize_wav(text, wav_file)
```

## Error Handling

```python
from piper import PiperVoice
import wave

try:
    voice = PiperVoice.load("en_US-lessac-medium.onnx")
    with wave.open("output.wav", "wb") as wav_file:
        voice.synthesize_wav("Test", wav_file)
except FileNotFoundError:
    print("Voice model file not found!")
except Exception as e:
    print(f"Error: {e}")
```

## GPU Acceleration

```python
from piper import PiperVoice

# GPU ဖြင့် load (onnxruntime-gpu လိုအပ်ပါသည်)
voice = PiperVoice.load("en_US-lessac-medium.onnx", use_cuda=True)
```

```bash
# GPU package install
pip install onnxruntime-gpu
```

## Complete Example

```python
import wave
import sys
from piper import PiperVoice, SynthesisConfig

def text_to_speech(text, voice_path, output_path, speed=1.0, volume=1.0):
    """Text to speech conversion function"""
    try:
        voice = PiperVoice.load(voice_path)

        syn_config = SynthesisConfig(
            volume=volume,
            length_scale=speed,
            normalize_audio=True,
        )

        with wave.open(output_path, "wb") as wav_file:
            voice.synthesize_wav(text, wav_file, syn_config=syn_config)

        print(f"Generated: {output_path}")
        return True
    except Exception as e:
        print(f"Error: {e}")
        return False

# အသုံးပြုခြင်း
if __name__ == "__main__":
    text = "Hello, this is a Piper TTS test."
    voice_path = "en_US-lessac-medium.onnx"
    output_path = "test_output.wav"

    text_to_speech(text, voice_path, output_path, speed=0.9, volume=1.2)
```

## Integration Examples

### With Flask

```python
from flask import Flask, request, send_file
from piper import PiperVoice
import wave
import io

app = Flask(__name__)
voice = PiperVoice.load("en_US-lessac-medium.onnx")

@app.route("/tts", methods=["POST"])
def tts():
    text = request.json.get("text", "")
    buffer = io.BytesIO()
    with wave.open(buffer, "wb") as wav_file:
        voice.synthesize_wav(text, wav_file)
    buffer.seek(0)
    return send_file(buffer, mimetype="audio/wav")

if __name__ == "__main__":
    app.run(host="0.0.0.0", port=5000)
```

### Batch Processing

```python
import os
import wave
from piper import PiperVoice

voice = PiperVoice.load("en_US-lessac-medium.onnx")

texts = {
    "greeting": "Hello, welcome!",
    "farewell": "Goodbye, see you later!",
    "thanks": "Thank you very much!",
}

output_dir = "output_audio"
os.makedirs(output_dir, exist_ok=True)

for name, text in texts.items():
    output_path = os.path.join(output_dir, f"{name}.wav")
    with wave.open(output_path, "wb") as wav_file:
        voice.synthesize_wav(text, wav_file)
    print(f"Generated: {output_path}")
```

---

**နောက်တစ်ဆင့်**: [Module 6: HTTP API / Web Server](06-http-api.md)

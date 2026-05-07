# Module 6: HTTP API / Web Server

> Piper TTS ၏ HTTP API နှင့် web server ကို အသုံးပြုပုံကို ရှင်းလင်းထားပါသည်။

## HTTP Server Setup

### Installation

```bash
pip install piper-tts[http]
```

### Run Server

```bash
# Voice download
python3 -m piper.download_voices en_US-lessac-medium

# Server start
python3 -m piper.http_server -m en_US-lessac-medium
```

Server သည် default port 5000 တွင် run ပါသည်:

```
http://localhost:5000
```

### Custom Host/Port

```bash
python3 -m piper.http_server -m en_US-lessac-medium --host 0.0.0.0 --port 8080
```

## API Endpoints

### POST / (Text to Speech)

WAV audio file ထုတ်ပေးပါသည်:

```bash
curl -X POST \
  -H 'Content-Type: application/json' \
  -d '{ "text": "This is a test." }' \
  -o test.wav \
  localhost:5000
```

### Request Body

```json
{
  "text": "Text to synthesize",
  "voice": "en_US-lessac-medium",
  "speaker": 0,
  "speaker_id": 0,
  "length_scale": 1.0,
  "noise_scale": 0.667,
  "noise_w_scale": 0.8
}
```

| Field | Required | Default | ရှင်းလင်းချက် |
|-------|----------|---------|-------------|
| `text` | Yes | - | Synthesize လုပ်မည့် text |
| `voice` | No | `-m` voice | Voice name |
| `speaker` | No | - | Multi-speaker အတွက် speaker name |
| `speaker_id` | No | - | Multi-speaker အတွက် speaker ID |
| `length_scale` | No | 1.0 | Speaking speed |
| `noise_scale` | No | 0.667 | Audio variation |
| `noise_w_scale` | No | 0.8 | Phoneme width variation |

### GET /voices

Available voices ကြည့်ခြင်း:

```bash
curl localhost:5000/voices
```

Response:
```json
{
  "voices": [
    {
      "name": "en_US-lessac-medium",
      "language": "en-us",
      "quality": "medium"
    }
  ]
}
```

## Usage Examples

### Basic TTS

```bash
# Simple text
curl -X POST \
  -H 'Content-Type: application/json' \
  -d '{ "text": "Hello world" }' \
  -o hello.wav \
  localhost:5000

# Play audio
ffplay hello.wav
```

### Custom Speed

```bash
# Slower speech
curl -X POST \
  -H 'Content-Type: application/json' \
  -d '{ "text": "Slow speech", "length_scale": 1.5 }' \
  -o slow.wav \
  localhost:5000

# Faster speech
curl -X POST \
  -H 'Content-Type: application/json' \
  -d '{ "text": "Fast speech", "length_scale": 0.7 }' \
  -o fast.wav \
  localhost:5000
```

### Multi-Speaker Voice

```bash
curl -X POST \
  -H 'Content-Type: application/json' \
  -d '{ "text": "Hello", "speaker_id": 0 }' \
  -o speaker0.wav \
  localhost:5000
```

## Python Client

```python
import requests
import json

def synthesize_text(text, output_path, server="http://localhost:5000"):
    """HTTP API ဖြင့် text synthesis"""
    response = requests.post(
        server,
        json={"text": text},
        headers={"Content-Type": "application/json"}
    )

    if response.status_code == 200:
        with open(output_path, "wb") as f:
            f.write(response.content)
        print(f"Generated: {output_path}")
    else:
        print(f"Error: {response.status_code}")

# အသုံးပြုခြင်း
synthesize_text("Hello from Python client!", "output.wav")
```

### With Configuration

```python
import requests

def synthesize_with_config(text, output_path, speed=1.0, volume=1.0):
    """Configuration ဖြင့် synthesis"""
    payload = {
        "text": text,
        "length_scale": speed,
        "noise_scale": 0.667,
        "noise_w_scale": 0.8,
    }

    response = requests.post(
        "http://localhost:5000",
        json=payload,
        headers={"Content-Type": "application/json"}
    )

    if response.status_code == 200:
        with open(output_path, "wb") as f:
            f.write(response.content)
        return True
    return False
```

## Multi-Voice Server

### Multiple Voices

```bash
# Voice directory တွင် voices အများအပြားထားခြင်း
python3 -m piper.http_server --data-dir /path/to/voices/ --port 5000
```

### Voice Switching

```bash
# Voice အမည်ဖြင့် request
curl -X POST \
  -H 'Content-Type: application/json' \
  -d '{ "text": "Hello", "voice": "en_US-lessac-medium" }' \
  -o en.wav \
  localhost:5000

curl -X POST \
  -H 'Content-Type: application/json' \
  -d '{ "text": "Hallo", "voice": "de_DE-thorsten-medium" }' \
  -o de.wav \
  localhost:5000
```

## Docker Deployment

```dockerfile
FROM python:3.10-slim

WORKDIR /app

RUN pip install piper-tts[http]

RUN python3 -m piper.download_voices en_US-lessac-medium

EXPOSE 5000

CMD ["python3", "-m", "piper.http_server", "-m", "en_US-lessac-medium", "--host", "0.0.0.0"]
```

```bash
# Build
docker build -t piper-tts .

# Run
docker run -p 5000:5000 piper-tts
```

## Systemd Service

```ini
[Unit]
Description=Piper TTS Server
After=network.target

[Service]
Type=simple
User=piper
WorkingDirectory=/opt/piper
ExecStart=/opt/piper/venv/bin/python3 -m piper.http_server -m en_US-lessac-medium --host 0.0.0.0 --port 5000
Restart=always
RestartSec=5

[Install]
WantedBy=multi-user.target
```

## Reverse Proxy (Nginx)

```nginx
server {
    listen 80;
    server_name tts.example.com;

    location / {
        proxy_pass http://localhost:5000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }
}
```

## Performance Tips

1. **Model Loading** - Server start လုပ်သောအခါ model ကို memory ထဲ load ထားပါ
2. **Concurrency** - Multiple requests handle လုပ်နိုင်ပါသည်
3. **Caching** - Synthesized audio ကို cache လုပ်ထားနိုင်ပါသည်
4. **GPU** - GPU available ဖြစ်ပါက `--cuda` flag ထည့်ပါ

---

**နောက်တစ်ဆင့်**: [Module 7: Advanced Configuration](07-advanced-config.md)

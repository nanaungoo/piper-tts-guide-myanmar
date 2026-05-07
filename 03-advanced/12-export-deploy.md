# Module 12: Model Export နှင့် Deployment

> Piper TTS model ကို export လုပ်ပြီး deploy လုပ်ပုံကို ရှင်းလင်းထားပါသည်။

## Model Export

### Export to ONNX

```bash
python3 -m piper.train.export_onnx \
  --checkpoint /path/to/checkpoint.ckpt \
  --output-file /path/to/model.onnx
```

### File Naming Convention

```
<language>-<speaker>-<quality>.onnx
<language>-<speaker>-<quality>.onnx.json
```

Examples:
```
en_US-lessac-medium.onnx
en_US-lessac-medium.onnx.json
de_DE-thorsten-medium.onnx
de_DE-thorsten-medium.onnx.json
```

### Export Process

```
Training Checkpoint (.ckpt)
    ↓
ONNX Export
    ↓
ONNX Simplifier (optimization)
    ↓
Final Model (.onnx)
```

### Export Script

```bash
#!/bin/bash
# export.sh

CHECKPOINT=$1
OUTPUT_DIR=$2
VOICE_NAME=$3

# Export to ONNX
python3 -m piper.train.export_onnx \
  --checkpoint "$CHECKPOINT" \
  --output-file "$OUTPUT_DIR/$VOICE_NAME.onnx"

# Copy config
cp "$OUTPUT_DIR/config.json" "$OUTPUT_DIR/$VOICE_NAME.onnx.json"

# Optimize (optional)
python3 -m onnxsim "$OUTPUT_DIR/$VOICE_NAME.onnx" "$OUTPUT_DIR/$VOICE_NAME.onnx"

echo "Exported: $OUTPUT_DIR/$VOICE_NAME.onnx"
echo "Config:   $OUTPUT_DIR/$VOICE_NAME.onnx.json"
```

## ONNX Optimization

### ONNX Simplifier

```bash
pip install onnxsim

python3 -m onnxsim model.onnx model_optimized.onnx
```

### Quantization

```bash
# Dynamic quantization
python3 -c "
import onnx
from onnxruntime.quantization import quantize_dynamic, QuantType

quantize_dynamic(
    model_input='model.onnx',
    model_output='model_quantized.onnx',
    weight_type=QuantType.QInt8
)
"
```

## Deployment

### Local Deployment

```bash
# Direct usage
echo "Hello from deployed model." | \
  python3 -m piper -m /path/to/model.onnx -f output.wav
```

### HTTP Server Deployment

```bash
# Start server
python3 -m piper.http_server \
  -m /path/to/model.onnx \
  --host 0.0.0.0 \
  --port 5000
```

### Docker Deployment

```dockerfile
FROM python:3.10-slim

WORKDIR /app

# Install dependencies
RUN pip install piper-tts[http]

# Copy model
COPY model.onnx /app/
COPY model.onnx.json /app/

# Expose port
EXPOSE 5000

# Run server
CMD ["python3", "-m", "piper.http_server", \
     "-m", "/app/model.onnx", \
     "--host", "0.0.0.0", \
     "--port", "5000"]
```

```bash
# Build
docker build -t my-piper-tts .

# Run
docker run -p 5000:5000 my-piper-tts
```

### Docker Compose

```yaml
version: '3'
services:
  piper:
    build: .
    ports:
      - "5000:5000"
    volumes:
      - ./voices:/voices
    environment:
      - PIPER_VOICE=/voices/model.onnx
    restart: unless-stopped
```

## Systemd Service

```ini
# /etc/systemd/system/piper-tts.service
[Unit]
Description=Piper TTS Server
After=network.target

[Service]
Type=simple
User=piper
Group=piper
WorkingDirectory=/opt/piper
ExecStart=/opt/piper/venv/bin/python3 -m piper.http_server \
    -m /opt/piper/voices/model.onnx \
    --host 0.0.0.0 \
    --port 5000
Restart=always
RestartSec=5
Environment=PYTHONUNBUFFERED=1

[Install]
WantedBy=multi-user.target
```

```bash
# Enable and start
sudo systemctl enable piper-tts
sudo systemctl start piper-tts
sudo systemctl status piper-tts
```

## Raspberry Pi Deployment

### Binary Installation

```bash
# Download ARM binary
wget https://github.com/rhasspy/piper/releases/download/v1.2.0/piper_arm64.tar.gz
tar xzf piper_arm64.tar.gz

# Run
echo "Hello from Raspberry Pi." | \
  ./piper -m model.onnx -f output.wav
```

### Performance Tips

1. **Low Quality Model** - `low` quality သုံးခြင်း
2. **Quantized Model** - ONNX quantization
3. **Pre-synthesize** - Common phrases ကို ကြိုတင်ဖန်တီးထားခြင်း

## Home Assistant Deployment

### Add-on Configuration

```yaml
# Piper add-on config
voices:
  - voice: model
    length_scale: 1.0
    noise_scale: 0.667
```

### Wyoming Protocol

```yaml
# Wyoming integration
wyoming:
  piper:
    host: localhost
    port: 10200
```

## Model Distribution

### Hugging Face Hub

```bash
# Install huggingface_hub
pip install huggingface_hub

# Login
huggingface-cli login

# Upload model
huggingface-cli upload rhasspy/my-voice model.onnx
huggingface-cli upload rhasspy/my-voice model.onnx.json
```

### GitHub Releases

```bash
# Create release
gh release create v1.0.0 \
    model.onnx \
    model.onnx.json \
    --title "My Voice v1.0.0" \
    --notes "Custom trained voice"
```

## Monitoring

### Health Check

```bash
# HTTP health check
curl -f http://localhost:5000/ || exit 1
```

### Prometheus Metrics

```python
from prometheus_client import Counter, Histogram, start_http_server

# Metrics
REQUEST_COUNT = Counter('tts_requests_total', 'Total TTS requests')
REQUEST_LATENCY = Histogram('tts_request_latency_seconds', 'Request latency')

@REQUEST_LATENCY.time()
def synthesize(text):
    REQUEST_COUNT.inc()
    # ... synthesis code
```

### Logging

```python
import logging

logging.basicConfig(
    level=logging.INFO,
    format='%(asctime)s - %(name)s - %(levelname)s - %(message)s',
    handlers=[
        logging.FileHandler('/var/log/piper-tts.log'),
        logging.StreamHandler()
    ]
)
```

## Backup and Recovery

### Model Backup

```bash
# Backup models
tar czf models-backup-$(date +%Y%m%d).tar.gz voices/

# Restore
tar xzf models-backup-20240101.tar.gz
```

### Config Backup

```bash
# Backup config
cp model.onnx.json model.onnx.json.backup
```

## Performance Optimization

### Caching

```python
from functools import lru_cache

@lru_cache(maxsize=100)
def get_cached_audio(text, voice):
    """Cache frequently used audio"""
    return synthesize(text, voice)
```

### Load Balancing

```nginx
upstream piper_backend {
    server 127.0.0.1:5001;
    server 127.0.0.1:5002;
    server 127.0.0.1:5003;
}

server {
    listen 80;
    location / {
        proxy_pass http://piper_backend;
    }
}
```

## Checklist

### Before Deployment

- [ ] Model exported to ONNX
- [ ] Config file (.onnx.json) included
- [ ] Model tested locally
- [ ] Docker image built
- [ ] Health check endpoint working
- [ ] Logging configured
- [ ] Backup strategy in place

### After Deployment

- [ ] Server running and accessible
- [ ] Audio quality verified
- [ ] Performance acceptable
- [ ] Monitoring in place
- [ ] Documentation updated

---

> 🎉 **Congratulations!** Piper TTS Learning Path ပြီးဆုံးပါပြီ။
>
> Reference: [Piper TTS](https://github.com/OHF-Voice/piper1-gpl) | [rhasspy/piper-voices](https://huggingface.co/rhasspy/piper-voices)

# 🔴 03 - Production Deployment

## Hugging Face Models ဖြင့် Production Setup

Hugging Face မှ download လုပ်ထားသော model များကို production environment မှာ deploy လုပ်ပုံကို ရှင်းပြပါမယ်။

---

## Model Optimization

### Quantization (int8)

faster-whisper int8 model များကို Hugging Face မှ တိုက်ရိုက် download လုပ်နိုင်ပြီး ဖြစ်ပါတယ်:

```python
from faster_whisper import WhisperModel

# int8 quantized model (production-ready)
model = WhisperModel(
    "rhasspy/faster-whisper-small-int8",
    device="cpu",
    compute_type="int8"
)
```

### ONNX Runtime (Piper)

Piper model များသည် ONNX format ဖြစ်ပြီး production-ready ဖြစ်ပါတယ်:

```python
from piper import PiperVoice

# ONNX model load
voice = PiperVoice.load("./models/en_US-lessac-medium.onnx")
```

---

## Caching Strategy

### Model Cache

```python
#!/usr/bin/env python3
"""Model caching for production."""
import os
from faster_whisper import WhisperModel
from piper import PiperVoice

class ModelCache:
    def __init__(self, cache_dir="./model_cache"):
        self.cache_dir = cache_dir
        os.makedirs(cache_dir, exist_ok=True)
        self._asr = None
        self._tts = {}
    
    @property
    def asr(self):
        if self._asr is None:
            self._asr = WhisperModel(
                "rhasspy/faster-whisper-small-int8",
                device="cpu",
                compute_type="int8"
            )
        return self._asr
    
    def get_tts(self, voice_name="en_US-lessac-medium"):
        if voice_name not in self._tts:
            self._tts[voice_name] = PiperVoice.load(f"./models/{voice_name}.onnx")
        return self._tts[voice_name]

# Singleton
models = ModelCache()
```

---

## Docker Deployment

### Dockerfile

```dockerfile
FROM python:3.11-slim

# System dependencies
RUN apt-get update && apt-get install -y \
    espeak-ng \
    alsa-utils \
    portaudio19-dev \
    && rm -rf /var/lib/apt/lists/*

# Python dependencies
RUN pip3 install faster-whisper piper-tts

# Models (pre-downloaded)
COPY models/ /app/models/

# Application
COPY app.py /app/
WORKDIR /app

CMD ["python3", "app.py"]
```

### Docker Compose

```yaml
version: '3.8'
services:
  voice-assistant:
    build: .
    devices:
      - /dev/snd:/dev/snd
    volumes:
      - ./models:/app/models
      - /tmp/.X11-unix:/tmp/.X11-unix
    environment:
      - DISPLAY=${DISPLAY}
```

---

## Systemd Service

### Service File

`/etc/systemd/system/voice-assistant.service`:
```ini
[Unit]
Description=Voice Assistant Service
After=network.target

[Service]
Type=simple
User=pi
WorkingDirectory=/home/pi/voice-assistant
ExecStart=/home/pi/voice-assistant/venv/bin/python3 app.py
Restart=always
RestartSec=5

[Install]
WantedBy=multi-user.target
```

### Enable Service

```bash
sudo systemctl daemon-reload
sudo systemctl enable voice-assistant
sudo systemctl start voice-assistant
```

---

## Model Update Workflow

### Script: update_models.sh

```bash
#!/bin/bash
# Update models from Hugging Face

MODELS_DIR="./models"

echo "📥 Updating ASR model..."
python3 -c "
from huggingface_hub import hf_hub_download
import os
out = os.path.join('${MODELS_DIR}', 'asr', 'faster-whisper-small-int8')
os.makedirs(out, exist_ok=True)
for f in ['model.bin', 'config.json', 'vocabulary.txt']:
    hf_hub_download('rhasspy/faster-whisper-small-int8', f, local_dir=out)
    print(f'  ✅ {f}')
"

echo "📥 Updating TTS voice..."
python3 -c "
from huggingface_hub import hf_hub_download
out = os.path.join('${MODELS_DIR}', 'tts', 'piper')
os.makedirs(out, exist_ok=True)
hf_hub_download('rhasspy/piper-voices', 
    'en/en_US/lessac/medium/en_US-lessac-medium.onnx', local_dir=out)
hf_hub_download('rhasspy/piper-voices', 
    'en/en_US/lessac/medium/en_US-lessac-medium.onnx.json', local_dir=out)
print('  ✅ Voice updated')
"

echo "🎉 Models updated!"
```

---

## Monitoring

### Health Check Script

```bash
#!/bin/bash
# health_check.sh

# ASR model check
if python3 -c "from faster_whisper import WhisperModel; WhisperModel('./models/asr/faster-whisper-small-int8')" 2>/dev/null; then
    echo "✅ ASR model OK"
else
    echo "❌ ASR model FAILED"
fi

# TTS model check
if python3 -c "from piper import PiperVoice; PiperVoice.load('./models/tts/piper/en_US-lessac-medium.onnx')" 2>/dev/null; then
    echo "✅ TTS model OK"
else
    echo "❌ TTS model FAILED"
fi

# Memory check
MEM=$(free | awk '/Mem:/ {printf "%.0f", $3/$2 * 100}')
echo "📊 Memory usage: ${MEM}%"
```

---

## Security

1. **Model integrity** — Download လုပ်ပြီးနောက် checksum စစ်ပါ
2. **Network isolation** — Model download server ကို separate network ထဲ ထားပါ
3. **Access control** — Model files ကို read-only permission သတ်မှတ်ပါ
4. **Updates** — Regular model updates လုပ်ပါ (security patches)

---

## Checklist

Production deploy မတိုင်မီ:

- [ ] Model files downloaded and verified
- [ ] int8 quantization enabled
- [ ] Model caching implemented
- [ ] Health check script ready
- [ ] Systemd service configured
- [ ] Update workflow documented
- [ ] Monitoring in place
- [ ] Backup strategy defined

---

## 🎉 ဂုဏ်ယူပါတယ်!

သင် Rhasspy Hugging Face Models Learning Path ကို ပြီးမြောက်ပါပြီ!

### သင်ယူပြီးသော အကြောင်းအရာများ:

- ✅ Hugging Face ပေါ်ရှိ Rhasspy models များ ရှာဖွေခြင်း
- ✅ ASR (faster-whisper) model download နှင့် setup
- ✅ TTS (Piper) voice download နှင့် setup
- ✅ Vosk ASR integration
- ✅ Pipeline integration
- ✅ Custom voice training
- ✅ Model fine-tuning
- ✅ Production deployment

---

**🔗 Resources:**
- **Rhasspy HF:** https://huggingface.co/rhasspy
- **Piper GitHub:** https://github.com/rhasspy/piper
- **Piper Training:** https://github.com/rhasspy/piper/blob/master/TRAINING.md

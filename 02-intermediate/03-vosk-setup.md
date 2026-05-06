# 🟡 03 - Vosk ASR Setup

## Vosk ဆိုတာဘာလဲ?

**Vosk** သည် offline speech recognition toolkit ဖြစ်ပြီး lightweight ဖြစ်ပြီး
embedded device များအတွက် သင့်တော်ပါတယ်။ ဘာသာစကား ၂၀ ကျော် support လုပ်ပါတယ်။

🔗 **Rhasspy Vosk Models:** https://huggingface.co/rhasspy/vosk-models
🔗 **Official Vosk Models:** https://alphacephei.com/vosk/models

---

## Installation

```bash
pip3 install vosk
```

---

## Model Download

### From Hugging Face (Rhasspy Mirror)

```python
from huggingface_hub import hf_hub_download

# Download Vosk model
path = hf_hub_download(
    repo_id="rhasspy/vosk-models",
    filename="vosk-model-small-en-us-0.15.zip"
)
```

### From Official Site

```bash
# English small model
wget https://alphacephei.com/vosk/models/vosk-model-small-en-us-0.15.zip
unzip vosk-model-small-en-us-0.15.zip

# English large model
wget https://alphacephei.com/vosk/models/vosk-model-en-us-0.22.zip
unzip vosk-model-en-us-0.22.zip
```

### Available Models

| Model | Size | Description |
|-------|------|-------------|
| `vosk-model-small-en-us-0.15` | 40MB | Small English |
| `vosk-model-en-us-0.22` | 1.8GB | Large English |
| `vosk-model-small-de-0.15` | 45MB | Small German |
| `vosk-model-small-fr-0.22` | 41MB | Small French |
| `vosk-model-small-cn-0.22` | 42MB | Small Chinese |

---

## Basic Usage

```python
import vosk
import wave
import json

# Model load
model = vosk.Model("vosk-model-small-en-us-0.15")

# Audio file open
wf = wave.open("audio.wav", "rb")

# Recognizer create
rec = vosk.KaldiRecognizer(model, wf.getframerate())

# Transcribe
while True:
    data = wf.readframes(4000)
    if len(data) == 0:
        break
    if rec.AcceptWaveform(data):
        result = json.loads(rec.Result())
        print(result.get("text", ""))

# Final result
final = json.loads(rec.FinalResult())
print(final.get("text", ""))
```

---

## Real-time Microphone

```python
import vosk
import sounddevice as sd
import queue
import json

model = vosk.Model("vosk-model-small-en-us-0.15")
rec = vosk.KaldiRecognizer(model, 16000)

audio_queue = queue.Queue()

def callback(indata, frames, time, status):
    audio_queue.put(bytes(indata))

# Start recording
with sd.RawInputStream(
    samplerate=16000,
    blocksize=8000,
    dtype='int16',
    channels=1,
    callback=callback
):
    print("🎤 Listening... (Ctrl+C to stop)")
    while True:
        data = audio_queue.get()
        if rec.AcceptWaveform(data):
            result = json.loads(rec.Result())
            text = result.get("text", "")
            if text:
                print(f"📝 {text}")
```

---

## Rhasspy Integration

### Wyoming Protocol Adapter

```python
#!/usr/bin/env python3
"""Vosk adapter for Rhasspy Wyoming protocol."""
import sys
import json
import vosk
import tempfile

def main():
    event_line = sys.stdin.readline()
    event = json.loads(event_line)
    
    payload_length = event.get("payload_length", 0)
    
    # Audio chunks accumulate
    audio_data = b""
    while True:
        line = sys.stdin.readline()
        if not line:
            break
        e = json.loads(line)
        if e.get("type") == "audio-stop":
            break
        if e.get("type") == "audio-chunk":
            pl = e.get("payload_length", 0)
            audio_data += sys.stdin.buffer.read(pl)
    
    # Vosk transcribe
    model = vosk.Model("vosk-model-small-en-us-0.15")
    rec = vosk.KaldiRecognizer(model, 16000)
    
    rec.AcceptWaveform(audio_data)
    result = json.loads(rec.FinalResult())
    text = result.get("text", "")
    
    # Wyoming event output
    output = {"type": "transcript", "data": {"text": text}}
    print(json.dumps(output), flush=True)

if __name__ == "__main__":
    main()
```

---

## Vosk vs faster-whisper

| Feature | Vosk | faster-whisper |
|---------|------|----------------|
| Model size | 40MB - 1.8GB | 75MB - 1.5GB |
| Speed (RPi4) | ⚡⚡⚡⚡ | ⚡⚡ |
| Accuracy | ★★★ | ★★★★ |
| Languages | 20+ | 90+ |
| Streaming | ✅ Built-in | ⚠️ Manual |
| Memory | Low | Medium |

---

## Tips

1. **Streaming:** Vosk သည် built-in streaming support ပါဝင်ပြီး real-time transcription အတွက် ပိုကောင်းပါတယ်
2. **Embedded:** Raspberry Pi, ESP32 အတွက် Vosk ကို ပိုအကြံပြုပါတယ်
3. **Multi-language:** Non-English အတွက် Vosk model ရှိပါက သုံးပါ
4. **Accuracy:** ပိုတိကျချင်ရင် large model သုံးပါ

---

**နောက်ထပ်:** [04-pipeline-integration.md](04-pipeline-integration.md)

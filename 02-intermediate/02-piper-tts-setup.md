# 🟡 02 - Piper TTS Setup

## Piper ဆိုတာဘာလဲ?

**Piper** သည် fast, local neural text-to-speech system ဖြစ်ပြီး
[VITS](https://github.com/jaywalnut310/vits) (Variational Inference with adversarial learning for end-to-end TTS) architecture ကို အသုံးပြုပါတယ်။

🔗 **Hugging Face:** https://huggingface.co/rhasspy/piper-voices

---

## Installation

```bash
pip3 install piper-tts
```

### System Dependencies (Linux)

```bash
sudo apt-get install espeak-ng
```

---

## Voice Download

### CLI ဖြင့်

```bash
# English voice download
piper --download-dir ./voices update

# Specific voice
python3 -c "
from piper import PiperVoice
voice = PiperVoice.load('en_US-lessac-medium')
"
```

### Python ဖြင့်

```python
from huggingface_hub import hf_hub_download

# Voice model download
model_path = hf_hub_download(
    repo_id="rhasspy/piper-voices",
    filename="en/en_US/lessac/medium/en_US-lessac-medium.onnx"
)

config_path = hf_hub_download(
    repo_id="rhasspy/piper-voices",
    filename="en/en_US/lessac/medium/en_US-lessac-medium.onnx.json"
)
```

---

## Basic Usage

### Command Line

```bash
# Text to WAV file
echo "Hello, this is Piper!" | piper --model en_US-lessac-medium --output_file hello.wav

# With custom settings
echo "Hello world" | piper \
  --model en_US-lessac-medium \
  --output_file hello.wav \
  --length_scale 1.0 \
  --noise_scale 0.667 \
  --noise_w 0.8
```

### Python

```python
from piper import PiperVoice
import wave

# Load voice
voice = PiperVoice.load("en_US-lessac-medium")

# Synthesize
with wave.open("output.wav", "wb") as wav_file:
    voice.synthesize("Hello from Piper TTS!", wav_file)
```

---

## Voice Quality Levels

### Low Quality (16kHz)
```python
voice = PiperVoice.load("en_US-lessac-low")
# 16,000 Hz sample rate, smaller model, faster
```

### Medium Quality (22.05kHz)
```python
voice = PiperVoice.load("en_US-lessac-medium")
# 22,050 Hz sample rate, balanced
```

### High Quality (22.05kHz)
```python
voice = PiperVoice.load("en_US-lessac-high")
# 22,050 Hz sample rate, larger model, best quality
```

---

## Available Voices (English)

| Voice | Quality | Gender | Description |
|-------|---------|--------|-------------|
| `en_US-lessac-medium` | medium | Male | Clear, professional |
| `en_US-amy-medium` | medium | Female | Natural, warm |
| `en_US-arctic-medium` | medium | Male | Expressive |
| `en_US-kusal-medium` | medium | Male | Casual |
| `en_GB-alan-medium` | medium | Male | British accent |

### List Available Voices

```python
from piper import PiperVoice
import json

# Voice list (from Hugging Face)
voices = [
    "en_US-lessac-medium",
    "en_US-amy-medium",
    "en_GB-alan-medium",
    "de-thorsten-medium",
    "fr-siwis-medium",
]

for voice_name in voices:
    try:
        voice = PiperVoice.load(voice_name)
        print(f"✅ {voice_name}: {voice.config.audio.sample_rate}Hz")
    except Exception as e:
        print(f"❌ {voice_name}: {e}")
```

---

## Advanced Configuration

### Synthesis Parameters

```python
from piper import PiperVoice
import wave

voice = PiperVoice.load("en_US-lessac-medium")

# Custom parameters
with wave.open("output.wav", "wb") as wav_file:
    voice.synthesize(
        "Hello world!",
        wav_file,
        length_scale=1.0,    # Speaking speed (lower = faster)
        noise_scale=0.667,   # Noise added to generator
        noise_w=0.8,         # Phoneme width variation
        speaker_id=0,        # Speaker ID (multi-speaker models)
    )
```

### Multi-speaker Models

```python
# Some voices support multiple speakers
voice = PiperVoice.load("en_US-arctic-medium")

# Different speakers
for speaker_id in range(voice.config.num_speakers):
    with wave.open(f"speaker_{speaker_id}.wav", "wb") as wav_file:
        voice.synthesize("Hello!", wav_file, speaker_id=speaker_id)
```

---

## Streaming Synthesis

```python
import io
import wave
from piper import PiperVoice

voice = PiperVoice.load("en_US-lessac-medium")

def synthesize_stream(text):
    """Synthesize to in-memory WAV."""
    buffer = io.BytesIO()
    with wave.open(buffer, "wb") as wav_file:
        voice.synthesize(text, wav_file)
    buffer.seek(0)
    return buffer.read()

# Usage
audio_data = synthesize_stream("Hello streaming!")
```

---

## Performance

```
Hardware: Raspberry Pi 4 (4GB)
Text: "Hello, this is a test of Piper text to speech."

Quality  | Time   | Model Size
---------|--------|----------
low      | 0.3s   | 15MB
medium   | 0.5s   | 25MB
high     | 0.8s   | 50MB
```

---

## Troubleshooting

| ပြဿနာ | ဖြေရှင်းချက် |
|--------|-------------|
| `espeak-ng not found` | `sudo apt-get install espeak-ng` |
| No audio output | WAV file ကို media player ဖြင့် ဖွင့်ပါ |
| Slow synthesis | `low` quality ပြောင်းပါ |
| Voice not found | `piper --download-dir ./voices update` |

---

**နောက်ထပ်:** [03-vosk-setup.md](03-vosk-setup.md)

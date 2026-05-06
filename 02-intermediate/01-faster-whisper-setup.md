# 🟡 01 - faster-whisper Setup

## faster-whisper ဆိုတာဘာလဲ?

**faster-whisper** သည် OpenAI ရဲ့ Whisper model ကို [CTranslate2](https://github.com/OpenNMT/CTranslate2/) ဖြင့်
re-implement လုပ်ထားတာဖြစ်ပါတယ်။ Original Whisper ထက် **၄ ဆ ပိုမြန်** ပြီး
**memory ၂ ဆ ပိုသက်သာ** ပါတယ်။

---

## Installation

```bash
pip3 install faster-whisper
```

### Optional Dependencies

```bash
# GPU support (CUDA)
pip3 install faster-whisper[cuda]

# GPU support (ROCm - AMD)
pip3 install faster-whisper[rocm]
```

---

## Rhasspy Hugging Face Models

Rhasspy က int8 quantized model ၄ မျိုး ပေးပါတယ်:

```python
from faster_whisper import WhisperModel

# Method 1: Auto-download from Hugging Face
model = WhisperModel("rhasspy/faster-whisper-tiny-int8", device="cpu")

# Method 2: Local path
model = WhisperModel("./models/asr/faster-whisper-tiny-int8", device="cpu")
```

---

## Configuration Options

### Device Selection

```python
# CPU (default)
model = WhisperModel("tiny", device="cpu", compute_type="int8")

# CUDA GPU
model = WhisperModel("tiny", device="cuda", compute_type="float16")

# Auto-select
model = WhisperModel("tiny", device="auto", compute_type="auto")
```

### Compute Types

| Type | Description | Speed | Accuracy |
|------|-------------|-------|----------|
| `int8` | Quantized (default) | ⚡⚡⚡ | ★★★★ |
| `float16` | Half precision | ⚡⚡ | ★★★★★ |
| `float32` | Full precision | ⚡ | ★★★★★ |

---

## Transcription Options

```python
segments, info = model.transcribe(
    "audio.wav",
    beam_size=5,              # Beam search size
    language="en",            # Language code (auto-detect if None)
    task="transcribe",        # "transcribe" or "translate"
    vad_filter=True,          # VAD filtering (removes silence)
    vad_parameters=dict(
        min_silence_duration_ms=500,
        speech_pad_ms=200,
    ),
    word_timestamps=True,     # Word-level timestamps
    initial_prompt="Hello,",  # Context prompt
)
```

---

## Advanced Usage

### Streaming Transcription

```python
import numpy as np
from faster_whisper import WhisperModel

model = WhisperModel("tiny", device="cpu", compute_type="int8")

def transcribe_chunks(audio_chunks, sample_rate=16000):
    """Stream audio chunks and transcribe."""
    all_text = []
    
    for chunk in audio_chunks:
        segments, _ = model.transcribe(
            chunk,
            beam_size=5,
            vad_filter=True,
        )
        for segment in segments:
            all_text.append(segment.text)
    
    return " ".join(all_text)
```

### Batch Processing

```python
import os
from faster_whisper import WhisperModel

model = WhisperModel("small", device="cpu", compute_type="int8")

def batch_transcribe(audio_dir, output_file="transcripts.txt"):
    """Transcribe all WAV files in directory."""
    with open(output_file, "w") as f:
        for filename in sorted(os.listdir(audio_dir)):
            if not filename.endswith(".wav"):
                continue
            
            filepath = os.path.join(audio_dir, filename)
            segments, info = model.transcribe(filepath, beam_size=5)
            
            text = " ".join(seg.text for seg in segments)
            f.write(f"{filename}\t{text}\n")
            print(f"✅ {filename}: {text[:50]}...")

batch_transcribe("./audio_files/")
```

---

## Performance Benchmark

```
Hardware: Raspberry Pi 4 (4GB)
Audio: 10 seconds English speech

Model          | Time    | RAM
---------------|---------|-----
tiny-int8      | 2.1s    | 100MB
base-int8      | 4.5s    | 200MB
small-int8     | 12.3s   | 500MB
medium-int8    | 35.7s   | 1.5GB
```

---

## Troubleshooting

| ပြဿနာ | ဖြေရှင်းချက် |
|--------|-------------|
| `ModuleNotFoundError` | `pip3 install faster-whisper` |
| CUDA error | `compute_type="int8"` ပြောင်းပါ |
| Slow transcription | `tiny` model ပြောင်းပါ |
| Poor accuracy | `small` သို့ `medium` ပြောင်းပါ |

---

**နောက်ထပ်:** [02-piper-tts-setup.md](02-piper-tts-setup.md)

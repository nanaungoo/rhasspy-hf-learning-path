# 🟢 01 - Hugging Face Models Overview

## Rhasspy ရဲ့ Hugging Face Organization

**Hugging Face** (🤗) သည် machine learning model များကို share လုပ်ရန် အကြီးဆုံး platform ဖြစ်ပါတယ်။
Rhasspy ကိုယ်ပိုင် organization page ရှိပြီး voice assistant အတွက် လိုအပ်သော model များအားလုံးကို ထိန်းသိမ်းထားပါတယ်။

🔗 **Organization Page:** https://huggingface.co/rhasspy

---

## Model အမျိုးအစားများ

### 1. 🗣️ ASR Models (Speech to Text)

#### faster-whisper Models

**faster-whisper** သည် OpenAI ရဲ့ Whisper model ကို CTranslate2 ဖြင့် optimize လုပ်ထားတာဖြစ်ပါတယ်။
Original Whisper ထက် ၄ ဆ ပိုမြန်ပြီး memory ပိုသက်သာပါတယ်။

| Model | Size | Speed | Accuracy | RAM | Downloads |
|-------|------|-------|----------|-----|-----------|
| `tiny-int8` | ~75MB | ⚡⚡⚡⚡ | ★★☆☆ | ~100MB | 2.76M |
| `base-int8` | ~140MB | ⚡⚡⚡ | ★★★☆ | ~200MB | 749K |
| `small-int8` | ~460MB | ⚡⚡ | ★★★★ | ~500MB | 575K |
| `medium-int8` | ~1.5GB | ⚡ | ★★★★★ | ~1.5GB | 208K |

> **int8** ဆိုတာ quantized model ဖြစ်ပြီး original model ထက် သေးငယ်ပြီး မြန်ဆန်ပါတယ်။
> Accuracy အနည်းငယ် လျော့ကျနိုင်ပေမယ့် production use အတွက် သင့်တော်ပါတယ်။

**Multi-language Support:** ဘာသာစကား ၉၀ ကျော် support လုပ်ပါတယ်။
Language auto-detect လုပ်နိုင်ပြီး English အပြင် အခြားဘာသာစကားများကိုလည်း တိကျစွာ recognize လုပ်ပါတယ်။

#### Vosk Models

**Vosk** သည် offline speech recognition toolkit ဖြစ်ပြီး lightweight model များ ပေးပါတယ်။

🔗 **Vosk Models:** https://huggingface.co/rhasspy/vosk-models

---

### 2. 🔊 TTS Models (Text to Speech)

#### Piper Voices

**Piper** သည် fast, local neural text-to-speech system ဖြစ်ပါတယ်။
VITS (Variational Inference with adversarial learning for end-to-end Text-to-Speech) architecture ကို အသုံးပြုပါတယ်။

🔗 **Piper Voices:** https://huggingface.co/rhasspy/piper-voices

**Supported Languages (30+):**
- English (US, GB, AU, IN)
- German, French, Spanish, Italian
- Portuguese, Dutch, Polish, Russian
- Chinese, Japanese, Korean
- Arabic, Hindi, Turkish
- နှင့် အခြား ဘာသာစကား အများအပြား

**Voice Quality Levels:**

| Quality | Sample Rate | Model Size | Description |
|---------|------------|------------|-------------|
| `low` | 16,000 Hz | သေး | Fast, smaller model |
| `medium` | 22,050 Hz | အလယ် | Balanced |
| `high` | 22,050 Hz | ကြီး | Best quality, slower |

---

## Model Download နည်းလမ်းများ

### Method 1: Rhasspy CLI (အကြံပြု)

```bash
# faster-whisper model download
config/programs/asr/faster-whisper/script/download.py tiny-int8

# Piper voice download
config/programs/tts/piper/script/download.py english
```

### Method 2: huggingface_hub Python Library

```python
from huggingface_hub import hf_hub_download

# faster-whisper tiny model download
path = hf_hub_download(
    repo_id="rhasspy/faster-whisper-tiny-int8",
    filename="model.bin"
)

# Piper voice download
path = hf_hub_download(
    repo_id="rhasspy/piper-voices",
    filename="en/en_US/lessac/medium/en_US-lessac-medium.onnx"
)
```

### Method 3: Git LFS

```bash
# Git LFS install
sudo apt install git-lfs
git lfs install

# Model repo clone
git clone https://huggingface.co/rhasspy/faster-whisper-tiny-int8

# Specific file download
git lfs pull --include="model.bin"
```

### Method 4: wget/curl

```bash
# Direct download (authentication လိုအပ်နိုင်)
wget https://huggingface.co/rhasspy/faster-whisper-tiny-int8/resolve/main/model.bin
```

---

## Model File Structure

### faster-whisper Model
```
faster-whisper-tiny-int8/
├── model.bin           ← Model weights
├── config.json         ← Model configuration
├── vocabulary.txt      ← Token vocabulary
└── tokenizer.json      ← Tokenizer config
```

### Piper Voice
```
en_US-lessac-medium/
├── en_US-lessac-medium.onnx      ← ONNX model
├── en_US-lessac-medium.onnx.json ← Config
└── MODEL_CARD                    ← Voice info
```

---

## ဘယ် Model ကို ရွေးချယ်မလဲ?

### ASR Model ရွေးချယ်ခြင်း

```
သင့်အခြေအနေ                    အကြံပြု Model
─────────────────────────────────────────────
Raspberry Pi, real-time     →  tiny-int8
Desktop, balanced           →  small-int8
Server, high accuracy       →  medium-int8
```

### TTS Voice ရွေးချယ်ခြင်း

```
သင့်အခြေအနေ                    အကြံပြု Quality
─────────────────────────────────────────────
Low-power device            →  low quality
General use                 →  medium quality
Audiobook / narration       →  high quality
```

---

**နောက်ထပ်:** [02-model-download.md](02-model-download.md)

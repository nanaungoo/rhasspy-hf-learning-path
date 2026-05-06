# 🤗 Rhasspy Hugging Face Models — လေ့လာရေးလမ်းညွှန် (Learning Path)

> **Hugging Face** တွင် Rhasspy ရဲ့ model များကို ရှာဖွေ download ရယူနိုင်ပါတယ်။
> Voice assistant pipeline တစ်ခုလုံးအတွက် လိုအပ်သော ASR model များနှင့် TTS voice များ ပါဝင်ပါတယ်။

---

## 📚 Learning Path ဖွဲ့စည်းပုံ

| အဆင့် | ခေါင်းစဉ် | အကြောင်းအရာ |
|--------|-----------|--------------|
| 🟢 Beginner | အခြေခံ | Hugging Face Models Overview, Model Download |
| 🟡 Intermediate | အလယ်အလတ် | Model Integration, Pipeline Setup, Inference |
| 🔴 Advanced | အဆင့်မြင့် | Custom Voice Training, Model Fine-tuning, Production |

---

## 🗂️ Hugging Face ပေါ်ရှိ Rhasspy Models

| Model | Type | Downloads | Description |
|-------|------|-----------|-------------|
| [piper-voices](https://huggingface.co/rhasspy/piper-voices) | TTS | 498 | Piper TTS voice models (30+ languages) |
| [faster-whisper-tiny-int8](https://huggingface.co/rhasspy/faster-whisper-tiny-int8) | ASR | 2.76M | Whisper tiny model (fastest) |
| [faster-whisper-base-int8](https://huggingface.co/rhasspy/faster-whisper-base-int8) | ASR | 749K | Whisper base model |
| [faster-whisper-small-int8](https://huggingface.co/rhasspy/faster-whisper-small-int8) | ASR | 575K | Whisper small model |
| [faster-whisper-medium-int8](https://huggingface.co/rhasspy/faster-whisper-medium-int8) | ASR | 208K | Whisper medium model (accurate) |
| [vosk-models](https://huggingface.co/rhasspy/vosk-models) | ASR | — | Vosk speech recognition models |

---

## 📂 ဖိုင်များ စာရင်း

```
rhasspy-hf-learning-path/
├── README.md                              ← ဒီဖိုင်
├── 01-beginner/
│   ├── 01-hf-models-overview.md          ← HF Models ခြုံငုံသုံးသပ်ချက်
│   ├── 02-model-download.md              ← Model Download နည်းလမ်းများ
│   └── 03-basic-inference.md             ← အခြေခံ Inference
├── 02-intermediate/
│   ├── 01-faster-whisper-setup.md        ← faster-whisper Setup
│   ├── 02-piper-tts-setup.md             ← Piper TTS Setup
│   ├── 03-vosk-setup.md                  ← Vosk ASR Setup
│   └── 04-pipeline-integration.md        ← Pipeline Integration
└── 03-advanced/
    ├── 01-custom-voice-training.md       ← Custom Voice Training
    ├── 02-model-finetuning.md            ← Model Fine-tuning
    └── 03-production-deployment.md       ← Production Deployment
```

---

## 🔗 အသုံးဝင်သော Link များ

- **Rhasspy HF:** https://huggingface.co/rhasspy
- **Piper GitHub:** https://github.com/rhasspy/piper
- **Piper Training:** https://github.com/rhasspy/piper/blob/master/TRAINING.md
- **Piper Checkpoints:** https://huggingface.co/datasets/rhasspy/piper-checkpoints
- **faster-whisper:** https://github.com/guillaumekln/faster-whisper
- **Vosk:** https://alphacephei.com/vosk/

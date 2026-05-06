# 🔴 02 - Model Fine-tuning

## Fine-tuning ဆိုတာဘာလဲ?

**Fine-tuning** ဆိုတာ trained model ကို ကိုယ်ပိုင် dataset ဖြင့် ထပ် train လုပ်ခြင်းဖြစ်ပါတယ်။
From scratch train လုပ်ခြင်းထက် ပိုမြန်ပြီး ပိုကောင်းတဲ့ result ရရှိပါတယ်။

---

## Fine-tune vs Train from Scratch

| Aspect | Fine-tune | From Scratch |
|--------|-----------|--------------|
| Time | ⚡ 1-2 days | 🐌 1-2 weeks |
| Data needed | 100-1000 utterances | 10,000+ utterances |
| Quality | ★★★★ | ★★★★★ |
| GPU required | Yes | Yes |

---

## ASR Fine-tuning (faster-whisper)

### Whisper Fine-tuning နည်းလမ်း

```python
# Whisper model fine-tuning (Hugging Face Transformers)
from transformers import WhisperForConditionalGeneration, WhisperProcessor

# Load pre-trained model
model = WhisperForConditionalGeneration.from_pretrained("openai/whisper-tiny")
processor = WhisperProcessor.from_pretrained("openai/whisper-tiny")

# Fine-tune with custom dataset
# (Requires custom training loop with audio dataset)
```

### Fine-tuning Script

```python
#!/usr/bin/env python3
"""Whisper fine-tuning example."""
import torch
from transformers import (
    WhisperForConditionalGeneration,
    WhisperProcessor,
    WhisperTokenizer,
    WhisperFeatureExtractor,
)
from datasets import Audio, Dataset

def prepare_dataset(audio_path, text):
    """Prepare single example."""
    feature_extractor = WhisperFeatureExtractor.from_pretrained("openai/whisper-tiny")
    tokenizer = WhisperTokenizer.from_pretrained("openai/whisper-tiny", language="en")
    
    # Audio processing
    import soundfile as sf
    audio, sr = sf.read(audio_path)
    
    inputs = feature_extractor(audio, sampling_rate=sr, return_tensors="pt")
    labels = tokenizer(text, return_tensors="pt").input_ids
    
    return inputs, labels

def fine_tune(epochs=10, learning_rate=1e-5):
    """Fine-tune Whisper model."""
    model = WhisperForConditionalGeneration.from_pretrained("openai/whisper-tiny")
    processor = WhisperProcessor.from_pretrained("openai/whisper-tiny")
    
    optimizer = torch.optim.AdamW(model.parameters(), lr=learning_rate)
    
    for epoch in range(epochs):
        # Training loop here
        # ...
        print(f"Epoch {epoch+1}/{epochs}")
    
    # Save
    model.save_pretrained("./finetuned-whisper")
```

---

## TTS Fine-tuning (Piper)

### အဆင့် ၁ — Existing Checkpoint Download

```bash
# English medium quality checkpoint
wget https://huggingface.co/datasets/rhasspy/piper-checkpoints/resolve/main/en/en_US/lessac/medium/epoch=2164-step=1355540.ckpt

# German checkpoint
wget https://huggingface.co/datasets/rhasspy/piper-checkpoints/resolve/main/de/de_DE/thorsten/medium/epoch=2100-step=1200000.ckpt
```

### အဆင့် ၂ — Dataset Prepare

```python
#!/usr/bin/env python3
"""Prepare dataset for Piper fine-tuning."""
import os
import csv
import soundfile as sf

def prepare_dataset(audio_dir, output_dir, speaker_name="my_speaker"):
    """Prepare dataset in Piper format."""
    os.makedirs(output_dir, exist_ok=True)
    os.makedirs(os.path.join(output_dir, "wav"), exist_ok=True)
    
    metadata = []
    
    for i, filename in enumerate(sorted(os.listdir(audio_dir))):
        if not filename.endswith(".wav"):
            continue
        
        # Audio file copy/convert
        src = os.path.join(audio_dir, filename)
        dst = os.path.join(output_dir, "wav", f"{i:04d}.wav")
        
        # Convert to 22050 Hz mono
        audio, sr = sf.read(src)
        sf.write(dst, audio, 22050)
        
        # Text (assume filename contains text or use separate mapping)
        text = filename.replace(".wav", "").replace("_", " ")
        metadata.append(f"{i:04d}|{text}")
    
    # Write metadata.csv
    with open(os.path.join(output_dir, "metadata.csv"), "w") as f:
        f.write("\n".join(metadata))
    
    print(f"✅ Prepared {len(metadata)} utterances")

prepare_dataset("./my_recordings/", "./my_dataset/")
```

### အဆင့် ၃ — Preprocessing

```bash
python3 -m piper_train.preprocess \
  --language en-us \
  --input-dir ./my_dataset/ \
  --output-dir ./training_dir/ \
  --dataset-format ljspeech \
  --single-speaker \
  --sample-rate 22050
```

### အဆင့် ၄ — Fine-tune Training

```bash
python3 -m piper_train \
  --dataset-dir ./training_dir/ \
  --accelerator 'gpu' \
  --devices 1 \
  --batch-size 32 \
  --validation-split 0.0 \
  --num-test-examples 0 \
  --max_epochs 10000 \
  --resume_from_checkpoint ./epoch=2164-step=1355540.ckpt \
  --checkpoint-epochs 1 \
  --precision 32
```

### အဆင့် ၅ — Export

```bash
python3 -m piper_train.export_onnx \
  ./training_dir/lightning_logs/version_0/checkpoints/epoch=*.ckpt \
  ./my_voice.onnx

cp ./training_dir/config.json ./my_voice.onnx.json
```

### အဆင့် ၆ — Test

```bash
echo 'Hello, this is my custom voice!' | piper -m ./my_voice.onnx --output_file test.wav
aplay test.wav
```

---

## Cross-language Fine-tuning

English checkpoint မှ အခြားဘာသာစကားအတွက် fine-tune လုပ်နိုင်ပါတယ်:

```bash
# English checkpoint ဖြင့် German fine-tune
python3 -m piper_train \
  --language de \
  --dataset-dir ./german_training_dir/ \
  --accelerator 'gpu' \
  --resume_from_checkpoint ./en_checkpoint.ckpt \
  --max_epochs 5000 \
  ...
```

---

## Multi-speaker Fine-tuning

### Dataset Format
```
001|speaker1|Hello, this is speaker one.
002|speaker2|Hello, this is speaker two.
```

### Training Command

```bash
python3 -m piper_train \
  --dataset-dir ./multi_speaker_dir/ \
  --accelerator 'gpu' \
  --resume_from_single_speaker_checkpoint ./single_speaker.ckpt \
  --max_epochs 10000 \
  ...
```

---

## Tips

1. **Small dataset (100 utterances):** Fine-tune ဖြင့် ကောင်းသော result ရနိုင်ပါတယ်
2. **Large dataset (1000+ utterances):** From scratch ပိုကောင်းနိုင်ပါတယ်
3. **Cross-language:** Language-specific phoneme သုံးပါ
4. **Quality monitoring:** TensorBoard ဖြင့် loss ကို စောင့်ကြည့်ပါ

---

**နောက်ထပ်:** [03-production-deployment.md](03-production-deployment.md)

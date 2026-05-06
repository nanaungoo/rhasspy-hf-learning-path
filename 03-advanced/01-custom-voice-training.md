# 🔴 01 - Custom Voice Training

## Piper Voice Training ဆိုတာဘာလဲ?

Piper ဖြင့် ကိုယ်ပိုင် voice model ကို train လုပ်နိုင်ပါတယ်။
သင့်ကိုယ်ပိုင်အသံဖြင့် TTS model ဖန်တီးလိုပါက ဒီအဆင့်များကို လိုက်နာပါ။

🔗 **Training Guide:** https://github.com/rhasspy/piper/blob/master/TRAINING.md
🔗 **Checkpoints:** https://huggingface.co/datasets/rhasspy/piper-checkpoints

---

## Training Process Overview

```
1. Dataset ပြင်ဆင်ခြင်း
   └── Audio recording + Text transcription
   
2. Preprocessing
   └── Audio normalization + Phonemization
   
3. Model Training
   └── VITS architecture training
   
4. Export
   └── ONNX format export
   
5. Inference
   └── Piper ဖြင့် အသုံးပြုခြင်း
```

---

## အဆင့် ၁ — Dependencies Install

```bash
# System dependencies
sudo apt-get install python3-dev espeak-ng

# Python environment
cd piper/src/python
python3 -m venv .venv
source .venv/bin/activate
pip3 install --upgrade pip wheel setuptools
pip3 install -e .

# Build monotonic alignment extension
bash build_monotonic_align.sh
```

---

## အဆင့် ၂ — Dataset ပြင်ဆင်ခြင်း

### Dataset Structure

```
my_dataset/
├── metadata.csv        ← Text + audio filename mapping
└── wav/                ← Audio files
    ├── 001.wav
    ├── 002.wav
    └── ...
```

### metadata.csv Format

#### Single Speaker
```
001|Hello, this is a test sentence.
002|The weather is nice today.
003|I love programming.
```

#### Multi-speaker
```
001|speaker1|Hello, this is a test sentence.
002|speaker1|The weather is nice today.
003|speaker2|I love programming.
```

### Audio Requirements

| Setting | Requirement |
|---------|------------|
| Format | WAV (PCM) |
| Sample Rate | 22,050 Hz (recommended) |
| Bit Depth | 16-bit |
| Channels | Mono |
| Duration | 2-15 seconds per utterance |
| Environment | Quiet room, minimal background noise |

### Recording Tips

1. **Consistent microphone** — recording session တစ်လျှောက်လုံး microphone တူညီပါ
2. **Consistent distance** — microphone နှင့် ပါးစပ် အကွာအဝေး တူညီပါ
3. **Natural speech** — သဘာဝကျကျ ပြောပါ
4. **Clean audio** — background noise မပါအောင် ရိုက်ကူးပါ

---

## အဆင့် ၃ — Preprocessing

```bash
python3 -m piper_train.preprocess \
  --language en-us \
  --input-dir /path/to/my_dataset/ \
  --output-dir /path/to/training_dir/ \
  --dataset-format ljspeech \
  --single-speaker \
  --sample-rate 22050
```

### Output Files

```
training_dir/
├── config.json         ← Model configuration
├── dataset.jsonl       ← Processed dataset
└── wav/                ← Normalized audio (.pt files)
    ├── 001_norm.pt
    ├── 001_spec.pt
    └── ...
```

---

## အဆင့် ၄ — Training

### Quality Levels

| Quality | Sample Rate | Model Size | Description |
|---------|------------|------------|-------------|
| `low` | 16,000 Hz | သေး | Fast, small model |
| `medium` | 22,050 Hz | အလယ် | Balanced |
| `high` | 22,050 Hz | ကြီး | Best quality |

### Fine-tune from Existing Model

```bash
# Download checkpoint
wget https://huggingface.co/datasets/rhasspy/piper-checkpoints/resolve/main/en/en_US/lessac/medium/epoch=2164-step=1355540.ckpt

# Training
python3 -m piper_train \
  --dataset-dir /path/to/training_dir/ \
  --accelerator 'gpu' \
  --devices 1 \
  --batch-size 32 \
  --validation-split 0.0 \
  --num-test-examples 0 \
  --max_epochs 10000 \
  --resume_from_checkpoint /path/to/checkpoint.ckpt \
  --checkpoint-epochs 1 \
  --precision 32
```

### Train from Scratch

```bash
python3 -m piper_train \
  --dataset-dir /path/to/training_dir/ \
  --accelerator 'gpu' \
  --devices 1 \
  --batch-size 32 \
  --validation-split 0.05 \
  --num-test-examples 5 \
  --max_epochs 2000 \
  --checkpoint-epochs 1 \
  --precision 32
```

### Training Parameters

| Parameter | Description | Recommendation |
|-----------|-------------|----------------|
| `--batch-size` | Batch size | 32 (24GB VRAM) |
| `--max_epochs` | Max epochs | 2000 (scratch) / 10000 (fine-tune) |
| `--max-phoneme-ids` | Max phonemes per utterance | 400 |
| `--precision` | Training precision | 32 |

---

## အဆင့် ၅ — Monitoring

```bash
# TensorBoard run
tensorboard --logdir /path/to/training_dir/lightning_logs
```

### Key Metrics

| Metric | Description |
|--------|-------------|
| `loss_disc_all` | Discriminator loss |
| `loss_gen_all` | Generator loss |

> **Stopping criteria:** `loss_disc_all` levels off (typically ~2000 epochs from scratch, ~1000 for fine-tuning)

---

## အဆင့် ၆ — Testing

```bash
# Test sentences
cat test_en-us.jsonl | \
  python3 -m piper_train.infer \
  --sample-rate 22050 \
  --checkpoint /path/to/training_dir/lightning_logs/version_0/checkpoints/*.ckpt \
  --output-dir /path/to/output
```

---

## အဆင့် ၇ — Export

```bash
# Export to ONNX
python3 -m piper_train.export_onnx \
  /path/to/model.ckpt \
  /path/to/model.onnx

# Copy config
cp /path/to/training_dir/config.json /path/to/model.onnx.json
```

### Test Exported Model

```bash
echo 'This is a test.' | piper -m /path/to/model.onnx --output_file test.wav
aplay test.wav
```

---

## Docker Training (Recommended)

```dockerfile
FROM nvcr.io/nvidia/pytorch:22.03-py3

RUN pip3 install 'pytorch-lightning'

ENV NUMBA_CACHE_DIR=.numba_cache
```

```bash
docker build -t piper-train .
docker run --gpus all -v /path/to/data:/data piper-train \
  python3 -m piper_train --dataset-dir /data/training_dir ...
```

---

## Tips

1. **Dataset quality** — Audio quality က training result ကို အများကြီး သက်ရောက်ပါတယ်
2. **Fine-tune > Scratch** — Existing checkpoint မှ fine-tune လုပ်ခြင်းက ပိုမြန်ပြီး ပိုကောင်းပါတယ်
3. **GPU required** — Training အတွက် NVIDIA GPU လိုအပ်ပါတယ်
4. **Patience** — Training ကြာချိန် GPU နှင့် dataset size ပေါ် မူတည်ပါတယ်

---

**နောက်ထပ်:** [02-model-finetuning.md](02-model-finetuning.md)

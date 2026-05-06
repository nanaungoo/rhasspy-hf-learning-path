# 🟢 02 - Model Download နည်းလမ်းများ

## Prerequisites

```bash
# Python 3.8+
python3 --version

# pip
pip3 --version

# Git (optional)
git --version
```

---

## အဆင့် ၁ — huggingface_hub Install

```bash
pip3 install huggingface_hub
```

> **မှတ်ချက်:** Public model များအတွက် authentication မလိုပါ။
> Private model သို့မဟုတ် rate limit ကျော်လွန်ပါက token လိုအပ်ပါတယ်။

---

## အဆင့် ၂ — faster-whisper Model Download

### Python Script ဖြင့်

```python
#!/usr/bin/env python3
"""faster-whisper model downloader."""
from huggingface_hub import hf_hub_download
import os

MODELS = {
    "tiny": "rhasspy/faster-whisper-tiny-int8",
    "base": "rhasspy/faster-whisper-base-int8",
    "small": "rhasspy/faster-whisper-small-int8",
    "medium": "rhasspy/faster-whisper-medium-int8",
}

def download_model(size="tiny", output_dir="./models/asr"):
    repo_id = MODELS[size]
    os.makedirs(output_dir, exist_ok=True)
    
    files = ["model.bin", "config.json", "vocabulary.txt"]
    for filename in files:
        path = hf_hub_download(
            repo_id=repo_id,
            filename=filename,
            local_dir=os.path.join(output_dir, f"faster-whisper-{size}-int8")
        )
        print(f"Downloaded: {path}")

if __name__ == "__main__":
    download_model("tiny")
```

### CLI ဖြင့်

```bash
# tiny model download
python3 -c "
from huggingface_hub import hf_hub_download
hf_hub_download('rhasspy/faster-whisper-tiny-int8', 'model.bin', local_dir='./models/tiny')
hf_hub_download('rhasspy/faster-whisper-tiny-int8', 'config.json', local_dir='./models/tiny')
hf_hub_download('rhasspy/faster-whisper-tiny-int8', 'vocabulary.txt', local_dir='./models/tiny')
"
```

---

## အဆင့် ၃ — Piper Voice Download

### Python Script ဖြင့်

```python
#!/usr/bin/env python3
"""Piper voice downloader."""
from huggingface_hub import hf_hub_download
import json
import os

def download_voice(language="en", country="US", name="lessac", 
                   quality="medium", output_dir="./models/tts"):
    repo_id = "rhasspy/piper-voices"
    
    # Voice path pattern
    voice_path = f"{language}/{language}_{country}/{name}/{quality}"
    model_file = f"{language}_{country}-{name}-{quality}.onnx"
    config_file = f"{model_file}.json"
    
    os.makedirs(output_dir, exist_ok=True)
    
    # Model download
    model_path = hf_hub_download(
        repo_id=repo_id,
        filename=f"{voice_path}/{model_file}",
        local_dir=output_dir
    )
    print(f"Downloaded model: {model_path}")
    
    # Config download
    config_path = hf_hub_download(
        repo_id=repo_id,
        filename=f"{voice_path}/{config_file}",
        local_dir=output_dir
    )
    print(f"Downloaded config: {config_path}")

if __name__ == "__main__":
    download_voice("en", "US", "lessac", "medium")
```

### Available Voices

```python
from huggingface_hub import HfApi

api = HfApi()
files = api.list_repo_files("rhasspy/piper-voices")

# Language အလိုက် filter
en_voices = [f for f in files if f.startswith("en/") and f.endswith(".onnx")]
for voice in en_voices[:10]:
    print(voice)
```

---

## အဆင့် ၄ — Download Script (All-in-One)

`download_models.py`:
```python
#!/usr/bin/env python3
"""Download all Rhasspy models from Hugging Face."""
from huggingface_hub import hf_hub_download
import argparse
import os

def download_faster_whisper(size="tiny", output_dir="./models"):
    """faster-whisper ASR model download"""
    repo_id = f"rhasspy/faster-whisper-{size}-int8"
    model_dir = os.path.join(output_dir, "asr", f"faster-whisper-{size}-int8")
    os.makedirs(model_dir, exist_ok=True)
    
    for filename in ["model.bin", "config.json", "vocabulary.txt"]:
        hf_hub_download(repo_id=repo_id, filename=filename, local_dir=model_dir)
    
    print(f"✅ Downloaded faster-whisper-{size}-int8")

def download_piper_voice(lang="en", country="US", name="lessac", 
                         quality="medium", output_dir="./models"):
    """Piper TTS voice download"""
    repo_id = "rhasspy/piper-voices"
    voice_dir = os.path.join(output_dir, "tts", "piper")
    os.makedirs(voice_dir, exist_ok=True)
    
    voice_path = f"{lang}/{lang}_{country}/{name}/{quality}"
    model_file = f"{lang}_{country}-{name}-{quality}.onnx"
    
    for suffix in ["", ".json"]:
        hf_hub_download(
            repo_id=repo_id,
            filename=f"{voice_path}/{model_file}{suffix}",
            local_dir=voice_dir
        )
    
    print(f"✅ Downloaded Piper voice: {lang}_{country}-{name}-{quality}")

def main():
    parser = argparse.ArgumentParser(description="Download Rhasspy models")
    parser.add_argument("--asr-size", default="tiny", 
                       choices=["tiny", "base", "small", "medium"])
    parser.add_argument("--tts-lang", default="en")
    parser.add_argument("--tts-country", default="US")
    parser.add_argument("--tts-name", default="lessac")
    parser.add_argument("--tts-quality", default="medium")
    parser.add_argument("--output-dir", default="./models")
    
    args = parser.parse_args()
    
    print("📥 Downloading ASR model...")
    download_faster_whisper(args.asr_size, args.output_dir)
    
    print("📥 Downloading TTS voice...")
    download_piper_voice(
        args.tts_lang, args.tts_country, 
        args.tts_name, args.tts_quality, args.output_dir
    )
    
    print("\n🎉 All models downloaded successfully!")

if __name__ == "__main__":
    main()
```

### အသုံးပြုပုံ

```bash
# Default (tiny ASR + English voice)
python3 download_models.py

# Custom
python3 download_models.py --asr-size small --tts-lang de --tts-country DE --tts-name thorsten

# Myanmar (if available)
python3 download_models.py --asr-size medium --tts-lang my
```

---

## Download Directory Structure

```
models/
├── asr/
│   └── faster-whisper-tiny-int8/
│       ├── model.bin
│       ├── config.json
│       └── vocabulary.txt
└── tts/
    └── piper/
        └── en/en_US/lessac/medium/
            ├── en_US-lessac-medium.onnx
            └── en_US-lessac-medium.onnx.json
```

---

## Download Tips

1. **Network:** Stable internet connection လိုပါတယ် (model ကြီးများ GB အဆင့်ရှိပါတယ်)
2. **Storage:** SSD သုံးပါက download ပိုမြန်ပါတယ်
3. **Cache:** Hugging Face cache directory (`~/.cache/huggingface/`) ကို ပြန်သုံးနိုင်ပါတယ်
4. **Resume:** Download ပျက်သွားပါက ပြန် run ရုံပါပဲ (resume ဖြစ်ပါတယ်)

---

**နောက်ထပ်:** [03-basic-inference.md](03-basic-inference.md)

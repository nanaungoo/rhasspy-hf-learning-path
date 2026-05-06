# 🟡 04 - Pipeline Integration

## Hugging Face Models ကို Rhasspy Pipeline ထဲ ထည့်ခြင်း

Hugging Face မှ download လုပ်ထားသော model များကို Rhasspy 3 pipeline ထဲ ထည့်နည်းကို ရှင်းပြပါမယ်။

---

## Configuration Structure

```yaml
# config/configuration.yaml

programs:
  mic:
    arecord:
      command: |
        arecord -q -r 16000 -c 1 -f S16_LE -t raw -
      adapter: |
        mic_adapter_raw.py --rate 16000 --width 2 --channels 1

  vad:
    silero:
      command: |
        script/speech_prob "share/silero_vad.onnx"
      adapter: |
        vad_adapter_raw.py --rate 16000 --width 2 --channels 1 --samples-per-chunk 512

  asr:
    faster-whisper:
      command: |
        script/wav2text "${data_dir}/tiny-int8" "${wav_file}"
      adapter: |
        asr_adapter_wav2text.py

  tts:
    piper:
      command: |
        bin/piper --model "${model}" --output_file -
      adapter: |
        tts_adapter_text2wav.py
      template_args:
        model: "${data_dir}/en_US-lessac-medium.onnx"

  snd:
    aplay:
      command: |
        aplay -q -r 22050 -f S16_LE -c 1 -t raw
      adapter: |
        snd_adapter_raw.py --rate 22050 --width 2 --channels 1

pipelines:
  default:
    mic:
      name: arecord
    vad:
      name: silero
    asr:
      name: faster-whisper
    tts:
      name: piper
    snd:
      name: aplay
```

---

## Model Path Configuration

### faster-whisper

```yaml
programs:
  asr:
    faster-whisper:
      command: |
        script/wav2text "${data_dir}/tiny-int8" "${wav_file}"
      adapter: |
        asr_adapter_wav2text.py
```

Model directory structure:
```
config/data/asr/faster-whisper/tiny-int8/
├── model.bin
├── config.json
└── vocabulary.txt
```

### Piper TTS

```yaml
programs:
  tts:
    piper:
      command: |
        bin/piper --model "${model}" --output_file -
      adapter: |
        tts_adapter_text2wav.py
      template_args:
        model: "${data_dir}/en_US-lessac-medium.onnx"
```

Voice directory structure:
```
config/data/tts/piper/
├── en_US-lessac-medium.onnx
└── en_US-lessac-medium.onnx.json
```

---

## Download Script Integration

### ASR Model Download

```bash
# Rhasspy download script
config/programs/asr/faster-whisper/script/download.py tiny-int8

# Custom download (Python)
python3 -c "
from huggingface_hub import hf_hub_download
import os
out = 'config/data/asr/faster-whisper/tiny-int8'
os.makedirs(out, exist_ok=True)
for f in ['model.bin', 'config.json', 'vocabulary.txt']:
    hf_hub_download('rhasspy/faster-whisper-tiny-int8', f, local_dir=out)
"
```

### TTS Voice Download

```bash
# Rhasspy download script
config/programs/tts/piper/script/download.py english

# Custom download (Python)
python3 -c "
from huggingface_hub import hf_hub_download
out = 'config/data/tts/piper'
os.makedirs(out, exist_ok=True)
hf_hub_download('rhasspy/piper-voices', 
    'en/en_US/lessac/medium/en_US-lessac-medium.onnx', local_dir=out)
hf_hub_download('rhasspy/piper-voices', 
    'en/en_US/lessac/medium/en_US-lessac-medium.onnx.json', local_dir=out)
"
```

---

## Multi-language Pipeline

```yaml
programs:
  asr:
    faster-whisper:
      command: |
        script/wav2text "${data_dir}/small-int8" "${wav_file}"
      adapter: |
        asr_adapter_wav2text.py

  tts:
    piper-en:
      command: |
        bin/piper --model "${model}" --output_file -
      adapter: |
        tts_adapter_text2wav.py
      template_args:
        model: "${data_dir}/en_US-lessac-medium.onnx"
    
    piper-de:
      command: |
        bin/piper --model "${model}" --output_file -
      adapter: |
        tts_adapter_text2wav.py
      template_args:
        model: "${data_dir}/de-thorsten-medium.onnx"

pipelines:
  english:
    asr:
      name: faster-whisper
    tts:
      name: piper-en
  
  german:
    asr:
      name: faster-whisper
    tts:
      name: piper-de
```

---

## Server Mode Setup

```yaml
programs:
  asr:
    faster-whisper.client:
      command: |
        client_unix_socket.py var/run/faster-whisper.socket

servers:
  asr:
    faster-whisper:
      command: |
        script/server --language "en" "${data_dir}/tiny-int8"

pipelines:
  default:
    asr:
      name: faster-whisper.client
```

---

## Complete Pipeline Example

```bash
#!/bin/bash
# setup_pipeline.sh

# 1. Clone Rhasspy
git clone https://github.com/rhasspy/rhasspy3
cd rhasspy3

# 2. Install programs
mkdir -p config/programs/{vad,asr,tts,snd}/
cp -R programs/vad/silero config/programs/vad/
cp -R programs/asr/faster-whisper config/programs/asr/
cp -R programs/tts/piper config/programs/tts/

# 3. Setup
config/programs/vad/silero/script/setup
config/programs/asr/faster-whisper/script/setup
config/programs/tts/piper/script/setup.py

# 4. Download models
config/programs/asr/faster-whisper/script/download.py tiny-int8
config/programs/tts/piper/script/download.py english

# 5. Write configuration
cat > config/configuration.yaml << 'EOF'
programs:
  mic:
    arecord:
      command: |
        arecord -q -r 16000 -c 1 -f S16_LE -t raw -
      adapter: |
        mic_adapter_raw.py --rate 16000 --width 2 --channels 1
  vad:
    silero:
      command: |
        script/speech_prob "share/silero_vad.onnx"
      adapter: |
        vad_adapter_raw.py --rate 16000 --width 2 --channels 1 --samples-per-chunk 512
  asr:
    faster-whisper:
      command: |
        script/wav2text "${data_dir}/tiny-int8" "${wav_file}"
      adapter: |
        asr_adapter_wav2text.py
  tts:
    piper:
      command: |
        bin/piper --model "${model}" --output_file -
      adapter: |
        tts_adapter_text2wav.py
      template_args:
        model: "${data_dir}/en_US-lessac-medium.onnx"
  snd:
    aplay:
      command: |
        aplay -q -r 22050 -f S16_LE -c 1 -t raw
      adapter: |
        snd_adapter_raw.py --rate 22050 --width 2 --channels 1

pipelines:
  default:
    mic:
      name: arecord
    vad:
      name: silero
    asr:
      name: faster-whisper
    tts:
      name: piper
    snd:
      name: aplay
EOF

echo "✅ Pipeline setup complete!"
echo "Run: script/run bin/asr_transcribe.py"
```

---

**နောက်ထပ်:** [03-advanced/](../03-advanced/) — Advanced level သို့

# 🟢 03 - အခြေခံ Inference

## Inference ဆိုတာဘာလဲ?

**Inference** ဆိုတာ trained model ကို သုံးပြီး prediction လုပ်ခြင်းဖြစ်ပါတယ်။
ASR အတွက် audio → text, TTS အတွက် text → audio ပြောင်းလဲခြင်း ဖြစ်ပါတယ်။

---

## faster-whisper Inference

### Install

```bash
pip3 install faster-whisper
```

### Basic Usage

```python
from faster_whisper import WhisperModel

# Model load ခြင်း
model = WhisperModel("tiny", device="cpu", compute_type="int8")

# Audio file transcribe ခြင်း
segments, info = model.transcribe("audio.wav", beam_size=5)

print(f"Detected language: {info.language} ({info.language_probability:.2f})")

for segment in segments:
    print(f"[{segment.start:.2f}s → {segment.end:.2f}s] {segment.text}")
```

### Hugging Face Model ဖြင့်

```python
from faster_whisper import WhisperModel

# Downloaded model path သုံးခြင်း
model = WhisperModel(
    "./models/asr/faster-whisper-tiny-int8",
    device="cpu",
    compute_type="int8"
)

segments, info = model.transcribe("audio.wav", beam_size=5)
for segment in segments:
    print(segment.text)
```

### Real-time Transcription

```python
import sounddevice as sd
import numpy as np
from faster_whisper import WhisperModel

model = WhisperModel("tiny", device="cpu", compute_type="int8")

def transcribe_stream(duration=5):
    """Record and transcribe audio."""
    print(f"🎤 Recording {duration} seconds...")
    audio = sd.rec(
        int(duration * 16000),
        samplerate=16000,
        channels=1,
        dtype='float32'
    )
    sd.wait()
    
    # Transcribe
    segments, info = model.transcribe(audio.flatten(), beam_size=5)
    
    text = ""
    for segment in segments:
        text += segment.text
    
    return text.strip()

# Test
result = transcribe_stream(5)
print(f"📝 Transcript: {result}")
```

---

## Piper TTS Inference

### Install

```bash
pip3 install piper-tts
```

### Basic Usage

```python
from piper import PiperVoice
import wave

# Voice load ခြင်း
voice = PiperVoice.load("./models/tts/piper/en/en_US/lessac/medium/en_US-lessac-medium.onnx")

# Text to speech
with wave.open("output.wav", "wb") as wav_file:
    voice.synthesize("Hello, this is Piper text to speech!", wav_file)

print("✅ Audio saved to output.wav")
```

### Command Line

```bash
# Piper CLI
echo "Hello world" | piper --model ./models/tts/piper/en/en_US/lessac/medium/en_US-lessac-medium.onnx --output_file hello.wav

# Play audio
aplay hello.wav
```

### Python Script

```python
#!/usr/bin/env python3
"""Simple Piper TTS script."""
from piper import PiperVoice
import wave
import sys

def text_to_speech(text, model_path, output_path="output.wav"):
    voice = PiperVoice.load(model_path)
    with wave.open(output_path, "wb") as wav_file:
        voice.synthesize(text, wav_file)
    print(f"✅ Saved: {output_path}")

if __name__ == "__main__":
    text = sys.argv[1] if len(sys.argv) > 1 else "Hello from Piper!"
    text_to_speech(text, "./models/tts/piper/en/en_US/lessac/medium/en_US-lessac-medium.onnx")
```

---

## Combined ASR + TTS Pipeline

```python
#!/usr/bin/env python3
"""Simple ASR + TTS pipeline."""
from faster_whisper import WhisperModel
from piper import PiperVoice
import wave
import sounddevice as sd
import numpy as np

class SimpleVoiceAssistant:
    def __init__(self, asr_model="tiny", tts_model_path=None):
        print("Loading ASR model...")
        self.asr = WhisperModel(asr_model, device="cpu", compute_type="int8")
        
        print("Loading TTS model...")
        self.tts = PiperVoice.load(tts_model_path)
    
    def listen(self, duration=5):
        """Record and transcribe."""
        print(f"🎤 Listening for {duration}s...")
        audio = sd.rec(
            int(duration * 16000),
            samplerate=16000,
            channels=1,
            dtype='float32'
        )
        sd.wait()
        
        segments, _ = self.asr.transcribe(audio.flatten(), beam_size=5)
        text = " ".join(seg.text for seg in segments)
        return text.strip()
    
    def speak(self, text, output="response.wav"):
        """Convert text to speech."""
        print(f"🔊 Speaking: {text}")
        with wave.open(output, "wb") as wav_file:
            self.tts.synthesize(text, wav_file)
        # Play (Linux)
        import subprocess
        subprocess.run(["aplay", output])
    
    def run(self):
        """Main loop."""
        while True:
            text = self.listen(5)
            if not text:
                continue
            
            print(f"📝 Heard: {text}")
            
            # Simple response
            if "hello" in text.lower():
                self.speak("Hello! How can I help you?")
            elif "bye" in text.lower():
                self.speak("Goodbye!")
                break
            else:
                self.speak(f"You said: {text}")

if __name__ == "__main__":
    assistant = SimpleVoiceAssistant(
        asr_model="tiny",
        tts_model_path="./models/tts/piper/en/en_US/lessac/medium/en_US-lessac-medium.onnx"
    )
    assistant.run()
```

---

## အကျဉ်းချုပ်

| Step | Tool | Command |
|------|------|---------|
| ASR Install | faster-whisper | `pip3 install faster-whisper` |
| TTS Install | piper-tts | `pip3 install piper-tts` |
| ASR Usage | WhisperModel | `model.transcribe("audio.wav")` |
| TTS Usage | PiperVoice | `voice.synthesize("text", wav_file)` |

---

**နောက်ထပ်:** [02-intermediate/](../02-intermediate/) — Intermediate level သို့

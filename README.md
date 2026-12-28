# JARVIS — Local Desktop Assistant

**Status:** Experimental / in active development  
**Platform:** Windows 11  
**Primary language:** Python

JARVIS is a personal desktop-assistant project exploring local language models, voice interaction and desktop automation.

## Project direction

The prototype is being developed around these components:

- **Local inference:** Ollama with a compact Qwen 2.5 model
- **Wake-word detection:** OpenWakeWord
- **Speech input:** SpeechRecognition and SoundDevice
- **Speech output:** Edge TTS
- **Desktop interaction:** PyAutoGUI
- **System information:** psutil
- **Audio controls:** pycaw
- **Display brightness:** screen-brightness-control

## Engineering goals

- Route common desktop commands deterministically instead of sending every request to the language model.
- Keep routine inference local where practical.
- Support natural voice commands for common desktop tasks.
- Improve responsiveness, error handling and interruption behaviour.
- Keep external actions explicit and observable.

## Current repository status

This GitHub repository currently contains the project licence and this overview. The working implementation is maintained separately and has **not yet been published here**. Treat this repository as a project in progress, not as a completed or independently reproducible release.

## Planned repository layout

```text
JARVIS/
├── jarvis.py
├── config.py
├── requirements.txt
├── README.md
├── LICENSE
└── docs/
    ├── architecture.md
    └── setup.md
```

The layout above is a target structure, not a claim that these files already exist.

## Development principles

- Do not commit API keys, credentials, personal data or local machine-specific paths.
- Keep experimental features clearly labelled.
- Document setup steps and known limitations before calling a release stable.
- Verify each feature on the target machine before describing it as working.

---

Maintained by Ayush Singh.

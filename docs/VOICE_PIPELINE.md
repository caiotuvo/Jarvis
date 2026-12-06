# Voice Pipeline (Wyoming, Whisper, Piper)

## Components
- **Wyoming Whisper:** Speech-to-Text service running on the remote Linux server (port `10300`).
- **Wyoming Piper:** Text-to-Speech service running on the remote Linux server (port `10200`) using voice model `pt_BR-faber-medium`.
- **Diagnostics & Testing:** Scripts such as `diagnostico_piper.py` and `teste_piper.py` validate audio output and synthesis latency.

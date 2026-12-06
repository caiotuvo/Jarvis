# Linux Server Configuration (Ollama & Audio)

## Overview
- Subnet: `192.168.15.0/24` (typically `192.168.15.40` or `192.168.15.38`).
- OS: Ubuntu Linux.
- Service Manager: `systemd`.

## Ollama Service Management
- Status: `sudo systemctl status ollama`
- Start: `sudo systemctl start ollama`
- Endpoint: `http://192.168.15.40:11434`
- Context Window: Configured with `num_ctx: 16384` for enhanced reasoning.

## Wyoming Protocol Services
- Wyoming Whisper (STT): port `10300`
- Wyoming Piper (TTS): port `10200` (`pt_BR-faber-medium`)

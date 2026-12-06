# Jarvis Architecture Overview

The **Jarvis** ecosystem integrates local client environments, proxy routing, remote local-LLM execution, and smart home automation into a cohesive AI infrastructure.

## Core Components

1. **Client / Windows Host (`D:\IA`):**
   - Runs **Claude Code** and **OpenJarvis** desktop/CLI interface.
   - Hosts **LiteLLM Proxy** on port `4101` to manage model routing, fallbacks, and parameter transformations.
2. **OpenJarvis (`Jarvis/OpenJarvis`):**
   - Advanced open-source AI assistant runtime (forked at `caiotuvo/OpenJarvis`), providing chat, desktop integration (Tauri), tools, and audio/speech workflows.
3. **LiteLLM Proxy (`start_litellm.ps1` & `litellm_config.yaml`):**
   - Acts as the central router for LLM calls.
   - Primary model: `gemini/gemini-3.5-flash-lite` (via API key).
   - Fallbacks: Remote Ollama (`192.168.15.40:11434`), OpenRouter (`nvidia/nemotron-3.5-lightning:free`), Groq (`llama-3.3-70b-versatile`), NVIDIA NIM, and DeepSeek.
4. **Remote Linux Server (`192.168.15.40` / `192.168.15.38`):**
   - Runs **Ollama** (`systemctl start ollama`) for local inference (`qwen2.5:3b`, etc.).
   - Hosts **Wyoming Whisper** (port `10300`) and **Wyoming Piper** (port `10200`) for voice-to-text and text-to-speech pipelines.
5. **Home Assistant:**
   - Integrated into the smart home ecosystem, connecting voice satellites and local automation agents.

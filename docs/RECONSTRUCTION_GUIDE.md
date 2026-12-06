# Environment Reconstruction & Recovery Guide

## Prerequisites
- Windows 10/11 Pro host.
- Python 3.12+ and UV toolchain.
- Access to the user's GitHub fork `https://github.com/caiotuvo/Jarvis` and `https://github.com/caiotuvo/OpenJarvis`.

## Step-by-Step Restoration
1. Clone the Jarvis repository recursively or update submodules:
   ```powershell
   git clone --recursive https://github.com/caiotuvo/Jarvis.git D:\IA
   cd D:\IA
   git submodule update --init --recursive
   ```
2. Configure local environment variables (`GEMINI_API_KEY`, etc.).
3. Copy `litellm_config.example.yaml` to `litellm_config.yaml` and populate local API keys.
4. Run LiteLLM initialization via `start_litellm.ps1`.

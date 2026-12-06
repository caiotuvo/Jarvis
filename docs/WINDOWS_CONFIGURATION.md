# Windows Host Configuration

## Environment & Shell
- Operating System: Windows 10/11 Pro
- Shell: PowerShell / Git Bash
- Python: Python 3.12+ (installed via Python.org or UV toolchain)
- Encoding: UTF-8 enforced (`$env:PYTHONUTF8="1"`, `$env:PYTHONIOENCODING="utf-8"`)

## Environment Variables
- `GEMINI_API_KEY`: API key for Google Gemini (primary model).
- `OPENROUTER_API_KEY`: API key for OpenRouter fallback.
- `GROQ_API_KEY`: API key for Groq fallback.
- `NVIDIA_NIM_API_KEY`: API key for NVIDIA NIM fallback.
- `DEEPSEEK_API_KEY`: API key for DeepSeek fallback.

## Startup Scripts
- `start_litellm.ps1`: Launches LiteLLM proxy in hidden window on port `4101` and redirects output to `litellm.log` and `litellm_error.log`.

# LiteLLM Proxy Configuration

## Architecture & Purpose
LiteLLM runs as a proxy server on port `4101` (`start_litellm.ps1`), translating incoming requests into provider-specific API calls with automatic fallbacks.

## Model List & Fallback Chain (`litellm_config.yaml`)
1. **`qwen-local` (Primary):**
   - Model: `gemini/gemini-3.5-flash-lite`
   - API Key: `os.environ/GEMINI_API_KEY`
2. **`ollama-fallback`:**
   - Model: `ollama_chat/qwen2.5:3b`
   - API Base: `http://192.168.15.40:11434`
   - Options: `num_ctx: 16384`
   - Drop params: `thinking`, `reasoning`, `reasoning_effort`
3. **`openrouter-fallback`:**
   - Model: `openrouter/nvidia/nemotron-3.5-lightning:free`
4. **`groq-fallback`:**
   - Model: `groq/llama-3.3-70b-versatile`
5. **`nvidia-fallback`:**
   - Model: `nvidia_nim/nvidia/nemotron-3.5-bolt-e4b`
6. **`deepseek-fallback`:**
   - Model: `deepseek/deepseek-chat` (configured out of active chain)

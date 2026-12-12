# LiteLLM

Configuração de referência do LiteLLM.

## Arquivo

- `litellm_config.example.yaml`: configuração sem credenciais reais.
- O arquivo ativo `D:\IA\litellm_config.yaml` permanece fora do Git.

## Variáveis de ambiente

- `NVIDIA_API_KEY`
- `OPENROUTER_API_KEY`
- `GROQ_API_KEY`
- `DEEPSEEK_API_KEY`
- `GEMINI_API_KEY`

## Roteamento

- Modelo local principal: `qwen-local`, usando Ollama.
- Modelo de teste: `qwen35-test`.
- Fallbacks: Gemini, NVIDIA, OpenRouter, Groq e DeepSeek.
- Estratégia: `simple-shuffle`.
- Safeguards classifier: Gemini.

## Segurança

Configure as variáveis de ambiente no servidor antes de iniciar o LiteLLM. Nunca armazene tokens neste repositório.

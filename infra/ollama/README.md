# Ollama

Servidor: 192.168.15.40:11434
Versão: 0.40.21

## Modelos instalados

| Modelo | ID | Tamanho |
|---|---|---:|
| qwen35-agent-test:latest | 27254e3fac7f | 3.3 GB |
| qwen3.5:4b | d8b0f5e9760c | 3.3 GB |
| phi4-mini:3.8b-q4_K_M | 78fad5d182a7 | 2.5 GB |
| qwen2.5:3b | 357c53fb659c | 1.9 GB |

## Ambiente efetivo

- OLLAMA_HOST=0.0.0.0
- OLLAMA_CONTEXT_LENGTH=32768
- OLLAMA_KEEP_ALIVE=-1
- OLLAMA_FLASH_ATTENTION=1
- OLLAMA_KV_CACHE_TYPE=q8_0

## Contexto dos modelos em execução no inventário

- qwen35-agent-test:latest: 16384
- qwen2.5:3b: 32768

## Observações

context.conf define OLLAMA_CONTEXT_LENGTH=8192.
override.conf define OLLAMA_CONTEXT_LENGTH=32768 e prevalece na configuração efetiva.
Os contextos individuais dos modelos podem diferir do contexto padrão do serviço.

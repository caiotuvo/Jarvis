# Proxy LLM gratuito para o Claude Code

Guia passo a passo com freellmpool 0.13.0 + LiteLLM, chaves em `.env`.

## O que você vai montar

```
Claude Code --> LiteLLM (:4000) --> Gemini / OpenRouter :free / Groq / Cerebras
                    |  (fallback)
                    +-----------> freellmpool (:8080) --> dezenas de rotas gratuitas
```

- **Caminho A (simples):** Claude Code direto no freellmpool. Passos 1 a 3.
- **Caminho B (mais robusto):** Claude Code, LiteLLM, provedores, com o freellmpool como último fallback. Passos 1 a 6.

**Aviso:** o proxy não gera créditos da Anthropic. Ele troca o modelo por modelos gratuitos de outros provedores, que costumam ser menores que um Claude. O caminho Anthropic do freellmpool é experimental (texto e tools, sem visão).

## Passo 1 — Pasta e arquivo .env

```bash
mkdir -p ~/llm-proxy && cd ~/llm-proxy
```

Crie o `.env.example` (sem segredos, pode ir para o Git):

```bash
# Chave do LiteLLM (invente uma, longa e aleatória)
LITELLM_MASTER_KEY=sk-troque-por-algo-longo-e-aleatorio
# Chave do freellmpool (obrigatória se expor fora do loopback)
FREELLMPOOL_PROXY_KEY=troque-por-outro-segredo

# Provedores: preencha só os que criar
GEMINI_API_KEY=
GROQ_API_KEY=
OPENROUTER_API_KEY=
CEREBRAS_API_KEY=
NVIDIA_API_KEY=
MISTRAL_API_KEY=
GITHUB_TOKEN=
HF_TOKEN=

# Roteamento do freellmpool: quality | fast | fair
FREELLMPOOL_ROUTING=quality
```

Depois:

```bash
cp .env.example .env
chmod 600 .env
echo '.env' >> .gitignore
```

Preencha o `.env` com as chaves reais e **apague ou comente as linhas das chaves que não tiver** (variável vazia pode ser lida como definida). Nunca cole chaves no chat nem no Git.

| Provedor | Variável | Onde criar |
| --- | --- | --- |
| Google Gemini | `GEMINI_API_KEY` | aistudio.google.com/apikey |
| Groq | `GROQ_API_KEY` | console.groq.com/keys |
| OpenRouter | `OPENROUTER_API_KEY` | openrouter.ai/keys |
| Cerebras | `CEREBRAS_API_KEY` | cloud.cerebras.ai (hoje é trial finito de US$ 5, não capacidade recorrente) |
| NVIDIA NIM | `NVIDIA_API_KEY` | build.nvidia.com |
| GitHub Models | `GITHUB_TOKEN` | qualquer PAT |

Sem nenhuma chave o freellmpool ainda responde por rotas sem chave (Pollinations, OVHcloud, Kilo Gateway), mas com menos capacidade. Passo a passo de cada cadastro: docs/ACCOUNTS.md no repositório do projeto.

## Passo 2 — Instalar e rodar o freellmpool

```bash
python3 -m venv .venv
. .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install freellmpool      # requer Python 3.11+

set -a; . ./.env; set +a               # carrega o .env nesta sessão

freellmpool doctor                     # checagem local
freellmpool capacity status            # quem está saudável ou sem chave
freellmpool ask --max-tokens 32 'Responda em uma frase: tudo certo?'
freellmpool proxy                      # sobe em http://localhost:8080
```

Teste em outro terminal:

```bash
curl -s http://localhost:8080/v1/models | head -c 300
```

Comandos úteis de manutenção: `freellmpool providers health` (testa cada provedor), `freellmpool keys checklist --target 5` (quais chaves faltam) e `freellmpool benchmark` (latência).

O proxy escuta em 127.0.0.1 por padrão. Se for expor, defina `FREELLMPOOL_PROXY_KEY`.

**Alternativa com Docker** (uma `--env` por chave que você tiver):

```bash
docker volume create freellmpool-data
docker run --rm -p 127.0.0.1:8080:8080 \
  --volume freellmpool-data:/home/freellmpool/.config/freellmpool \
  --env GROQ_API_KEY --env GEMINI_API_KEY --env OPENROUTER_API_KEY \
  ghcr.io/0xzr/freellmpool:0.13.0
```

## Passo 3 — Claude Code direto no freellmpool (Caminho A)

```bash
ANTHROPIC_BASE_URL=http://localhost:8080 \
ANTHROPIC_AUTH_TOKEN=dummy \
ANTHROPIC_API_KEY=dummy \
ANTHROPIC_MODEL=auto \
ANTHROPIC_SMALL_FAST_MODEL=auto \
CLAUDE_CODE_ENABLE_GATEWAY_MODEL_DISCOVERY=1 \
claude
```

Se o proxy exigir chave, use `$FREELLMPOOL_PROXY_KEY` no lugar de `dummy` em `ANTHROPIC_AUTH_TOKEN`. O comando `freellmpool code claude` imprime essa linha pronta. Se funcionar bem para você, pode parar aqui.

## Passo 4 — config.yaml do LiteLLM (Caminho B)

O LiteLLM dá fallback em ordem definida, retries e cooldown, e você controla qual modelo atende o Claude Code.

```bash
python -m pip install 'litellm[proxy]'
```

Salve como `config.yaml`:

```yaml
model_list:
  # Cadeia principal do Claude Code (a ordem está em fallbacks, abaixo)
  - model_name: free-coder
    litellm_params:
      model: gemini/gemini-2.5-flash
      api_key: os.environ/GEMINI_API_KEY

  - model_name: free-coder-2
    litellm_params:
      model: openrouter/qwen/qwen3-coder:free
      api_key: os.environ/OPENROUTER_API_KEY

  - model_name: free-coder-3
    litellm_params:
      model: groq/llama-3.3-70b-versatile
      api_key: os.environ/GROQ_API_KEY

  - model_name: free-coder-4
    litellm_params:
      model: cerebras/gpt-oss-120b
      api_key: os.environ/CEREBRAS_API_KEY

  # Último recurso: o pool do freellmpool (compatível com OpenAI)
  - model_name: free-pool
    litellm_params:
      model: openai/auto
      api_base: http://localhost:8080/v1
      api_key: os.environ/FREELLMPOOL_PROXY_KEY

  # Modelo rápido para tarefas pequenas do Claude Code
  - model_name: free-fast
    litellm_params:
      model: gemini/gemini-2.5-flash-lite
      api_key: os.environ/GEMINI_API_KEY

litellm_settings:
  drop_params: true          # descarta parâmetros que o provedor não aceita
  request_timeout: 120

router_settings:
  num_retries: 2
  allowed_fails: 3
  cooldown_time: 60          # segundos fora de rotação após falhas ou 429
  fallbacks:
    - free-coder: [free-coder-2, free-coder-3, free-coder-4, free-pool]
    - free-fast: [free-pool]
  context_window_fallbacks:
    - free-coder-4: [free-coder, free-pool]   # Cerebras tem contexto curto

general_settings:
  master_key: os.environ/LITELLM_MASTER_KEY
```

**Confira antes de usar:** ids de modelo e limites dos tiers gratuitos mudam sem aviso. Valide com `freellmpool models` e nas páginas dos provedores. Se não definir `FREELLMPOOL_PROXY_KEY`, troque a linha do `free-pool` por `api_key: unused`.

Suba tudo e teste:

```bash
set -a; . ./.env; set +a
freellmpool proxy &                         # porta 8080
litellm --config config.yaml --port 4000    # porta 4000
```

```bash
curl -s http://localhost:4000/v1/chat/completions \
  -H "Authorization: Bearer $LITELLM_MASTER_KEY" \
  -H 'Content-Type: application/json' \
  -d '{"model":"free-coder","messages":[{"role":"user","content":"diga oi"}]}'
```

Agora o Claude Code apontando para o LiteLLM:

```bash
ANTHROPIC_BASE_URL=http://localhost:4000 \
ANTHROPIC_AUTH_TOKEN=$LITELLM_MASTER_KEY \
ANTHROPIC_MODEL=free-coder \
ANTHROPIC_SMALL_FAST_MODEL=free-fast \
claude
```

## Passo 5 — Docker Compose (opcional)

```yaml
services:
  freellmpool:
    image: ghcr.io/0xzr/freellmpool:0.13.0
    env_file: .env
    volumes:
      - freellmpool-data:/home/freellmpool/.config/freellmpool
    ports:
      - '127.0.0.1:8080:8080'

  litellm:
    image: ghcr.io/berriai/litellm:main-stable
    command: ['--config', '/app/config.yaml', '--port', '4000']
    env_file: .env
    volumes:
      - ./config.yaml:/app/config.yaml:ro
    ports:
      - '127.0.0.1:4000:4000'
    depends_on:
      - freellmpool

volumes:
  freellmpool-data:
```

No Compose, troque o `api_base` do `free-pool` no `config.yaml` para `http://freellmpool:8080/v1`. Suba com `docker compose up -d`.

## Passo 6 — Atalho `claude-free`

Salve em `~/bin/claude-free` e rode `chmod +x ~/bin/claude-free`:

```bash
#!/usr/bin/env bash
cd ~/llm-proxy || exit 1
set -a; . ./.env; set +a
. .venv/bin/activate
if ! curl -s -o /dev/null http://localhost:4000/health/liveliness; then
  (freellmpool proxy >/tmp/freellmpool.log 2>&1 &)
  (litellm --config config.yaml --port 4000 >/tmp/litellm.log 2>&1 &)
  sleep 8
fi
ANTHROPIC_BASE_URL=http://localhost:4000 \
ANTHROPIC_AUTH_TOKEN=$LITELLM_MASTER_KEY \
ANTHROPIC_MODEL=free-coder \
ANTHROPIC_SMALL_FAST_MODEL=free-fast \
exec claude "$@"
```

## Solução de problemas

| Sintoma | O que fazer |
| --- | --- |
| 429 ou modelo some do nada | Normal em tier gratuito. O fallback cobre; veja `freellmpool capacity status` e `freellmpool providers health`. |
| Erro 413 ou contexto estourado | Modelos de contexto curto (Cerebras). O `context_window_fallbacks` desvia; o freellmpool também aprende o limite de cada modelo. |
| Tool calls falham ou o agente entra em loop | Modelo fraco para agente. Coloque Qwen3 Coder ou Gemini à frente na cadeia e use `FREELLMPOOL_ROUTING=quality`. O caminho Anthropic do freellmpool é experimental. |
| Model id inválido | Ids mudam. Rode `freellmpool models` e atualize o `config.yaml`. |
| Cotas zeradas | Os contadores locais do freellmpool resetam à meia-noite UTC; cada provedor tem a sua própria janela. |

## Segurança e boas práticas

- Mantenha `.env` fora do Git, com `chmod 600`, e os proxies em 127.0.0.1.
- Prompts vão para provedores terceiros, que podem moderar ou usar os dados em tiers gratuitos. Não envie segredos nem código sensível.
- Uma conta por provedor. Criar várias contas para burlar limite viola os termos, e o freellmpool não faz isso.
- Acesso de outra máquina: `freellmpool tailnet serve --port 8080` (via Tailscale, com chave gerada). Não exponha o :8080 na internet sem chave.

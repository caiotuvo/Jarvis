# OpenJarvis

Configuração local do OpenJarvis.

## Arquivo

- `config.toml`: configuração do usuário em `%USERPROFILE%\.openjarvis\config.toml`.

## Configuração

- Engine: Ollama
- Endpoint: `http://192.168.15.40:11434`
- Modelo padrão: `qwen2.5:7b`
- Agente: `simple`
- Analytics: desabilitado
- STT: Wyoming Whisper, idioma português
- TTS: Wyoming Piper, voz `pt_BR-faber-medium`

## Restaurar

Copiar `config.toml` para `%USERPROFILE%\.openjarvis\config.toml`.

Não versionar bancos de dados, logs, arquivos de execução ou credenciais.

# Jarvis AI Infrastructure & OpenJarvis Project

Repositório oficial de documentação técnica, arquitetura, scripts de configuração e código-fonte do ecossistema **Jarvis** e do projeto **OpenJarvis**.

Este manual técnico detalha toda a infraestrutura, permitindo a reconstrução completa do ambiente do zero (Windows, LiteLLM, Ollama remoto, Home Assistant e Claude Code).

---

## 📑 Índice de Documentação (`docs/`)

- [Visão Geral da Arquitetura](docs/ARCHITECTURE.md)
- [Hardware e Infraestrutura](docs/HARDWARE.md)
- [Configuração do Windows](docs/WINDOWS_CONFIGURATION.md)
- [Servidor Linux (Ollama)](docs/LINUX_SERVER.md)
- [LiteLLM Proxy](docs/LITELLM.md)
- [OpenJarvis](docs/OPENJARVIS.md)
- [Home Assistant](docs/HOME_ASSISTANT.md)
- [Guia de Instalação e Reconstrução](docs/INSTALLATION_GUIDE.md)
- [Solução de Problemas (Troubleshooting)](docs/TROUBLESHOOTING.md)
- [Changelog](docs/CHANGELOG.md)

---

## 🚀 Início Rápido

Para iniciar os serviços essenciais localmente:

1. **LiteLLM Proxy:**
   ```powershell
   powershell -ExecutionPolicy Bypass -File D:\IA\start_litellm.ps1
   ```
2. **OpenJarvis / Claude Code:**
   Acesse o diretório do projeto OpenJarvis e utilize o LiteLLM como endpoint Anthropic/OpenAI compatível na porta `4101`.

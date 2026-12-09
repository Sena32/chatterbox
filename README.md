<div align="center">

# ChatterBox

**POC de chat com IA que persegue um objetivo definido, com conversas persistidas em MongoDB.**

![Linguagem](https://img.shields.io/github/languages/top/Sena32/chatterbox)
![Status](https://img.shields.io/badge/status-estudo%20%28POC%29-yellow)

[Documentação](docs/) · [Reportar problema](https://github.com/Sena32/chatterbox/issues)

</div>

## Sobre

Prova de conceito para validar que é possível iniciar uma conversa, trocar mensagens entre usuário e IA, persistir tudo em MongoDB e ter a IA perseguindo um objetivo fixo (na POC: *"Convencer o usuário que a Terra é plana"*). Construído com Spec-Driven Development (specs em [`specs/`](specs/)) e TDD na API.

## Funcionalidades

- Iniciar conversa, consultar histórico e trocar mensagens com a IA via REST
- Objetivo da IA configurável (`AI_SYSTEM_GOAL`)
- Provedor de IA plugável: Anthropic ou Gemini via Vertex AI, ou um provedor falso para desenvolvimento
- Documentação interativa da API em `/docs`

## Stack

Python 3.12 + FastAPI · Motor + MongoDB 7 · React 18 + Vite + TypeScript · Tailwind · pytest · Docker Compose

## Como rodar

Pré-requisito: Docker com Compose v2.

```bash
cp .env.example .env
docker compose up --build
```

Web em http://localhost:5173 e API em http://localhost:8000/docs. Sem credenciais do Google Cloud, use `AI_PROVIDER=fake` no `.env`. Para a IA real, variáveis e execução sem Docker, veja [docs/SETUP.md](docs/SETUP.md).

## Testes

```bash
cd apps/api && pip install -r requirements.txt && pytest
```

O frontend ainda não tem testes automatizados.

## Documentação

- [Arquitetura](docs/ARCHITECTURE.md): camadas, fluxo de mensagens, modelo de dados, decisões e fluxo SDD
- [Setup](docs/SETUP.md): variáveis de ambiente, IA real, execução sem Docker e problemas comuns

## O que estudei aqui

- API em camadas no FastAPI com injeção de dependências
- MongoDB assíncrono com Motor e testes com `mongomock-motor`
- Provedores de IA intercambiáveis com `Protocol`
- Spec-Driven Development e separação entre lógica e apresentação no React

## Roadmap

- [x] Conversa e mensagens via REST, IA com objetivo, design system
- [ ] Corrigir o provedor Anthropic (`await` em cliente síncrono)
- [ ] Validar o `ObjectId` em `add_message` (hoje gera erro 500)
- [ ] CI com pytest e ruff
- [ ] Streaming das respostas por WebSocket (spec 003)
- [ ] Testes do frontend

---
<div align="center">Feito por <a href="https://github.com/Sena32">Ailton Sena</a></div>

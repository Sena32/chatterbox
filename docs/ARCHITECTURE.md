# Arquitetura: ChatterBox

## Visão geral

Monorepo com uma **API em camadas** (FastAPI), uma **SPA React** e **MongoDB**, todos orquestrados pelo Docker Compose. A IA é acessada por um provedor plugável, escolhido por `AI_PROVIDER`.

```mermaid
flowchart LR
    Web[chatterbox-web<br/>React 18 · :5173] -->|REST JSON| API[chatterbox-api<br/>FastAPI · :8000]
    API --> Ctrl[controllers]
    Ctrl --> Svc[services<br/>ConversationService · AIService]
    Svc --> Repo[repositories]
    Repo --> DB[(MongoDB 7<br/>coleção conversations)]
    Svc --> Prov{AIProvider}
    Prov --> Anthropic[Anthropic via Vertex AI]
    Prov --> Gemini[Gemini via Vertex AI]
    Prov --> Fake[FakeAIProvider]
```

## Estrutura

```
chatterbox/
├── apps/
│   ├── api/          # FastAPI: controllers → services → repositories → models
│   └── web/          # React: pages → hooks → services; components só de apresentação
├── specs/            # SDD: constitution.md + uma pasta por funcionalidade (spec, plan, tasks)
├── infra/            # Script de inicialização do Mongo
├── docs/             # Arquitetura e setup
├── .cursor/          # Regras (.mdc) e skills do agente de IA no editor
└── docker-compose.yml
```

## Camadas da API

```
HTTP Request
     │
     ▼
controllers/          ← FastAPI router, Pydantic I/O, HTTPException
     │ Depends(...)
     ▼
services/             ← Regras de negócio, orquestração, AIService
     │ injeção
     ▼
repositories/         ← Motor queries, mapeamento ObjectId→str
     │
     ▼
MongoDB               ← Coleção: conversations (mensagens embutidas)
```

Cada camada só conhece a camada imediatamente abaixo. As regras que o agente de IA segue ao gerar código nessa pasta estão em `.cursor/rules/010-backend-python-tdd.mdc`.

## Camadas do Web

```
pages/                ← Composição de hooks + componentes
  └─ hooks/           ← Estado, efeitos, chamadas a services
       └─ services/   ← fetch/WebSocket (sem React)
  └─ components/      ← Apresentação pura (props in, callbacks out)
       └─ types/      ← Interfaces TypeScript compartilhadas
```

Regras em `.cursor/rules/020-frontend-react.mdc`.

## Módulos

| Módulo | Responsabilidade | Pasta |
|---|---|---|
| controllers | Rotas REST de conversas | `apps/api/src/controllers` |
| services | `ConversationService` (orquestra mensagens) e `AIService` (monta prompt com objetivo + histórico) | `apps/api/src/services` |
| providers | Implementações de `AIProvider`: Anthropic, Gemini e Fake | `apps/api/src/services/providers` |
| repositories | Acesso ao MongoDB com Motor | `apps/api/src/repositories` |
| models | Schemas Pydantic `Conversation` e `Message` | `apps/api/src/models` |
| core | Configuração (`pydantic-settings`), injeção de dependências e exceções | `apps/api/src/core` |
| websocket | `ConnectionManager` para o streaming da spec 003 (rota ainda não registrada) | `apps/api/src/websocket` |
| web | Página de chat, hooks, cliente HTTP/WS e componentes | `apps/web/src` |

## Fluxo de dados: mensagem REST (specs 001 + 002)

```
1. Usuário digita e aperta "Enviar" → MessageInput.onSend()
2. useConversation.sendMessage(content) é chamado
3. conversationApi.sendMessage(id, content) faz POST /conversations/{id}/messages
4. ConversationController recebe o request
5. ConversationService.post_user_message():
   a. ConversationRepository.add_message(id, {sender:"user", content})
   b. AIService.reply_to(conversation) → chama provedor com system_goal + histórico
   c. ConversationRepository.add_message(id, {sender:"ai", content: resposta})
   d. Retorna as duas mensagens
6. Controller serializa e retorna 200
7. useConversation atualiza estado → ConversationView re-renderiza
```

## Fluxo planejado: streaming WebSocket (spec 003, ainda não implementado)

```
1. useChatSocket.sendMessage(content) → ws.send({content})
2. FastAPI WS endpoint recebe, persiste msg user
3. AIService.stream_reply_to() (async generator) → chunks
4. Para cada chunk: ws.send_json({type:"ai_message_chunk", content})
5. Ao final: persiste msg IA completa, ws.send_json({type:"ai_message_done"})
6. useChatSocket.onChunk → acumula em streamingMessage
7. useChatSocket.onDone → atualiza lista definitiva de mensagens
```

## Modelo de dados

```mermaid
erDiagram
    CONVERSATION ||--o{ MESSAGE : "embutidas"
    CONVERSATION {
        ObjectId _id
        datetime created_at
    }
    MESSAGE {
        string id
        string sender "user | ai"
        string content
        datetime created_at
    }
```

## Decisões técnicas

| Decisão | Escolha | Motivo |
|---------|---------|--------|
| Mensagens embutidas na conversa | Embedding no documento MongoDB | Volume de mensagens por conversa é baixo na POC; evita joins |
| AIProvider como Protocol | Protocol + implementação injetável | Testabilidade com FakeAIProvider sem chamadas reais de API |
| WebSocket por conversa | Um socket por `conversation_id` | Simples para POC; multiplexing não é requisito |
| Sem autenticação | Sem auth na POC | Requisito não solicitado pelo arquiteto para esta fase |
| pydantic-settings | Centraliza toda config em `core/config.py` | Evita `os.environ` espalhado, facilita override em testes |

## Fluxo de desenvolvimento (SDD)

1. Toda funcionalidade nasce como uma pasta em `specs/NNN-nome-da-feature/` com `spec.md` (o quê e por quê), `plan.md` (como, tecnicamente) e `tasks.md` (checklist executável). Os princípios do projeto estão em `specs/constitution.md`.
2. O agente de IA (ou qualquer pessoa) lê a spec correspondente antes de escrever código; as regras estão em `.cursor/rules/030-sdd-workflow.mdc`.
3. A implementação segue TDD: teste primeiro (red), implementação mínima (green), refatoração (refactor).

| Spec | Funcionalidade | Status |
|---|---|---|
| 001 | Iniciar conversa | concluída |
| 002 | IA responde com objetivo | concluída |
| 003 | Streaming de mensagens por WebSocket | não iniciada |
| 004 | Design system da UI | concluída |

## Pontos de atenção

- O provedor padrão (`anthropic`) usa `await` num cliente síncrono e falha na chamada; trocar para `AsyncAnthropicVertex`.
- Um `conversation_id` inválido em `add_message` gera erro 500 em vez de 404/422.
- Não há CI nem deploy.
- A rota WebSocket ainda não está registrada no `main.py`.

## Evolução futura (fora do escopo da POC)

- Autenticação (JWT / OAuth2)
- Múltiplos usuários por conversa (broadcast WS)
- Coleção separada de `messages` (se volume crescer)
- Cache de histórico (Redis) para conversas longas
- Monitoramento de telemetria das chamadas à IA

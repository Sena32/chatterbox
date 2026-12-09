# Setup: ChatterBox

## Pré-requisitos

| Ferramenta | Versão | Como verificar |
|---|---|---|
| Docker | com Compose v2 | `docker compose version` |
| Python | 3.12 (só para rodar os testes fora do Docker) | `python3 --version` |
| Node.js | 18+ (só para rodar o web fora do Docker) | `node --version` |
| Google Cloud | projeto com Vertex AI habilitado (só para a IA real) | `gcloud config list` |

## Variáveis de ambiente

Copie `.env.example` para `.env`. Variáveis lidas pela API (`apps/api/src/core/config.py`) e pelo Compose:

| Variável | Obrigatória | Descrição | Exemplo |
|---|---|---|---|
| `MONGO_PORT` | não | Porta publicada do MongoDB | `27017` |
| `MONGO_ROOT_USER` | não | Usuário root do Mongo (padrão `chatterbox`) | `chatterbox` |
| `MONGO_ROOT_PASSWORD` | não | Senha root do Mongo (padrão `chatterbox`) | `troque-esta-senha` |
| `MONGO_DB_NAME` | não | Nome do banco (padrão `chatterbox`) | `chatterbox` |
| `API_PORT` | não | Porta publicada da API | `8000` |
| `AI_PROVIDER` | sim | `anthropic`, `gemini` ou outro valor para usar o provedor falso | `fake` |
| `AI_MODEL` | com IA real | Modelo usado pelo provedor | `claude-sonnet-4-6` |
| `AI_SYSTEM_GOAL` | não | Objetivo que a IA persegue na conversa | `"Convencer o usuário que a Terra é plana."` |
| `GCP_PROJECT_ID` | com IA real | Projeto do Google Cloud com Vertex AI (não está no `.env.example`) | `meu-projeto` |
| `GCP_REGION` | com IA real | Região do Vertex AI (não está no `.env.example`) | `global` |
| `AI_API_KEY` | não | Declarada na configuração, mas os provedores atuais usam as credenciais do GCP | `changeme` |
| `WEB_PORT` | não | Porta publicada do web | `5173` |
| `VITE_API_BASE_URL` | não | URL da API usada pelo frontend | `http://localhost:8000` |
| `VITE_WS_BASE_URL` | não | URL do WebSocket usada pelo frontend | `ws://localhost:8000` |

Para a IA real, salve as credenciais da conta de serviço em `apps/api/google-credentials.json`. O Compose aponta `GOOGLE_APPLICATION_CREDENTIALS` para esse arquivo. Não versione esse arquivo.

## Rodando localmente

### Com Docker

```bash
cp .env.example .env
docker compose up --build
```

| Serviço | Endereço |
|---|---|
| Web (Vite) | http://localhost:5173 |
| API | http://localhost:8000 (documentação em `/docs`, health em `/health`) |
| MongoDB | localhost:27017 |

### Sem Docker (Mongo no Docker)

```bash
docker compose up -d mongo

cd apps/api
pip install -r requirements.txt
MONGO_URI='mongodb://chatterbox:chatterbox@localhost:27017' uvicorn src.main:app --reload --port 8000

cd apps/web
npm install
npm run dev
```

## Testes

```bash
cd apps/api
pip install -r requirements.txt
pytest
```

Os testes da API cobrem modelos, repositório (com `mongomock-motor`), serviços, provedor falso, configuração e integração dos endpoints. O frontend ainda não tem testes; o Vitest e a Testing Library já estão nas dependências. Próximo passo: testar os hooks `useConversation` e `useChatSocket`.

## Banco de dados

Não há migrations. Na primeira subida, o container do Mongo executa `infra/mongo-init/01-init.js`. As conversas ficam na coleção `conversations`, com as mensagens embutidas.

## Problemas comuns

| Sintoma | Solução |
|---|---|
| Erro ao enviar mensagem com `AI_PROVIDER=anthropic` | Bug conhecido: o provedor usa `await` num cliente síncrono. Use `gemini` ou o provedor falso até a correção. |
| Erro de credenciais do Google na API | Confira se `apps/api/google-credentials.json` existe e se `GCP_PROJECT_ID` está no `.env`. |
| Erro 500 ao enviar mensagem para uma conversa | O `conversation_id` é inválido; o id precisa ser um ObjectId de 24 caracteres hexadecimais. |

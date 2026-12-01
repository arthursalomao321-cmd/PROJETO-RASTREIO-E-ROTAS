# TrackFlow — Rastreamento de Entregas

API REST para acompanhar entregas e seus eventos de transporte. O projeto utiliza **FastAPI**, **MongoDB**, **Redis** e **Docker Compose**.

## 1. Arquitetura e decisões de modelagem

Foram escolhidas duas collections:

- `deliveries`: mantém um documento por entrega, com dados do cliente, destino, transportadora, situação atual, data de atualização e um resumo do último evento.
- `tracking_events`: armazena cada evento em um documento independente, associado à entrega por `delivery_id` e `tracking_code`.

### Por que separar os eventos?

Uma entrega pode possuir milhares de eventos. Incorporar todos em um único array faria o documento crescer continuamente, aumentaria o custo de atualização e poderia atingir o limite de 16 MB por documento do MongoDB. A collection separada permite gravação append-only, paginação/limitação de resultados e índices específicos para buscar os eventos recentes.

O documento `deliveries` mantém uma projeção resumida do estado atual para que a consulta de status não precise ler e ordenar todo o histórico.

### Campos das collections

**`deliveries`**: `_id`, `tracking_code` (único), `customer_id`, `customer_name`, `destination`, `carrier`, `status`, `latest_event` {status, description, location, occurred_at}, `created_at`, `updated_at`.

**`tracking_events`**: `_id`, `delivery_id` (ref. a `deliveries._id`), `tracking_code`, `status`, `description`, `location`, `occurred_at`, `created_at`.

### Índices MongoDB

| Collection | Índice | Finalidade |
|---|---|---|
| `deliveries` | `tracking_code` único | Busca direta e prevenção de códigos duplicados |
| `deliveries` | `(customer_id, updated_at)` | Entregas de um cliente, ordenadas por atualização |
| `deliveries` | `(status, updated_at)` | Filtro por situação e ordenação por atualização |
| `deliveries` | `updated_at` | Entregas atualizadas recentemente |
| `tracking_events` | `(delivery_id, occurred_at desc, _id desc)` | Últimos eventos de uma entrega |
| `tracking_events` | `(tracking_code, occurred_at desc)` | Consulta alternativa por código de rastreio |

Os índices são criados automaticamente quando a API inicia.

### Uso do Redis

Redis funciona como cache do estado atual por código de rastreio:

- chave: `delivery:latest:<tracking_code>`;
- valor: JSON com os dados resumidos da entrega;
- TTL: 300 segundos;
- cache miss: consulta MongoDB e preenche o cache;
- novo evento: invalida a chave para impedir que uma leitura posterior utilize estado antigo.

A collection `deliveries` continua sendo a fonte oficial dos dados. O Redis é descartável e pode ser reconstruído a partir do MongoDB. A invalidação após a gravação reduz a janela de dados desatualizados. Para ambientes de produção com concorrência muito alta, recomenda-se reforçar a consistência com transações/outbox ou atualização coordenada por versão.

## 2. Requisitos

- Docker Desktop instalado e em execução (Windows, macOS ou Linux).
- Git (opcional, para clonar/publicar o repositório).

## 3. Executar o projeto

No terminal, dentro da pasta do projeto:

```bash
docker compose up --build
```

A API ficará disponível em:

- API: http://localhost:8000
- Swagger / documentação interativa: http://localhost:8000/docs
- OpenAPI: http://localhost:8000/openapi.json
- Verificação de saúde: http://localhost:8000/health

Para encerrar:

```bash
docker compose down
```

Para apagar também os dados persistidos:

```bash
docker compose down -v
```

> Não execute o último comando se quiser preservar os dados de teste.

## 4. Endpoints

| Método | Rota | Descrição |
|---|---|---|
| POST | `/deliveries` | Cadastra uma entrega |
| GET | `/deliveries/{tracking_code}` | Consulta uma entrega |
| POST | `/deliveries/{tracking_code}/events` | Registra evento de rastreamento |
| GET | `/deliveries/{tracking_code}/events?limit=20` | Recupera os últimos eventos |
| GET | `/deliveries?status=EM_TRANSITO` | Lista por situação |
| GET | `/deliveries?customer_id=CLI-001` | Lista por cliente |
| GET | `/deliveries?updated_since_minutes=60` | Entregas atualizadas no período |
| GET | `/deliveries/{tracking_code}/status` | Retorna rapidamente o estado atual |

Os filtros de listagem podem ser combinados. O limite padrão é 50 e o máximo é 200.

## 5. Exemplos de validação

### Cadastrar entrega

```bash
curl -X POST http://localhost:8000/deliveries   -H "Content-Type: application/json"   -d '{
    "tracking_code": "TF-2026-0001",
    "customer_id": "CLI-001",
    "customer_name": "Maria Oliveira",
    "destination": "Palmas - TO",
    "carrier": "TrackLog"
  }'
```

### Registrar evento

```bash
curl -X POST http://localhost:8000/deliveries/TF-2026-0001/events   -H "Content-Type: application/json"   -d '{
    "status": "EM_TRANSITO",
    "description": "Objeto saiu da unidade de distribuição",
    "location": "Goiânia - GO"
  }'
```

### Consultar entrega e status atual

```bash
curl http://localhost:8000/deliveries/TF-2026-0001
curl http://localhost:8000/deliveries/TF-2026-0001/status
```

### Últimos eventos

```bash
curl "http://localhost:8000/deliveries/TF-2026-0001/events?limit=10"
```

### Consultar por cliente, situação e atualização recente

```bash
curl "http://localhost:8000/deliveries?customer_id=CLI-001"
curl "http://localhost:8000/deliveries?status=EM_TRANSITO"
curl "http://localhost:8000/deliveries?updated_since_minutes=1440"
```

Também é possível executar todas essas chamadas pela interface Swagger em `/docs`.

### Dados mínimos de validação (script pronto)

Com a API no ar, execute:

```bash
bash samples/seed.sh
```

O script cadastra 3 entregas, registra eventos e executa todas as consultas.

## 6. Códigos de resposta

- `201`: recurso criado.
- `200`: consulta realizada.
- `404`: entrega não encontrada.
- `409`: código de rastreio já cadastrado.
- `422`: dados enviados não passaram pela validação.

## 7. Estrutura do repositório

```text
trackflow/
├── app/
│   ├── __init__.py
│   ├── config.py
│   ├── database.py
│   ├── main.py
│   └── schemas.py
├── .env.example
├── .gitignore
├── Dockerfile
├── docker-compose.yml
├── requirements.txt
└── README.md
```

## 8. Publicar no GitHub

Crie um repositório vazio no GitHub. Na pasta do projeto, execute:

```bash
git init
git add .
git commit -m "Projeto TrackFlow - API de rastreamento"
git branch -M main
git remote add origin https://github.com/SEU-USUARIO/trackflow.git
git push -u origin main
```

Substitua `SEU-USUARIO` pelo seu usuário do GitHub. Envie o link do repositório ao professor.

## 9. Observações

- Não há credenciais fixas ou dependência de caminhos locais.
- MongoDB e Redis são acessados pelos nomes dos serviços na rede interna do Compose.
- Os dados ficam persistidos em volumes Docker.
- O Redis armazena somente cache; o MongoDB é a fonte oficial.
- Para produção, adicione autenticação, autorização, TLS, limites de requisição, observabilidade e política de backup.

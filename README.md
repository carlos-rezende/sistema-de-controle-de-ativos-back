# 📈 API de Gestão de Ativos Financeiros

![Python](https://img.shields.io/badge/Python-3.11+-blue.svg)
![FastAPI](https://img.shields.io/badge/FastAPI-Framework-009688)
![SQLAlchemy](https://img.shields.io/badge/SQLAlchemy-ORM-d71f00)
![License](https://img.shields.io/badge/License-MIT-green)

API REST em **FastAPI** para coletar, armazenar e analisar dados de **ativos financeiros**. Sincroniza cotações, histórico e dividendos pela [brapi](https://brapi.dev/), organiza carteiras e gera análises de performance (retorno, volatilidade, índice de Sharpe, drawdown).

## ✨ Funcionalidades

- **Sincronização de mercado** — cotações, dados históricos e dividendos via brapi
- **Carteiras e transações** — acompanhamento de posições
- **Análise de performance** — retorno simples/composto, volatilidade, Sharpe e drawdown
- **Persistência** com SQLAlchemy (SQLite por padrão)
- **Documentação interativa** automática (Swagger em `/docs`)

## 🧱 Stack

Python · FastAPI · SQLAlchemy · pandas · SQLite · brapi API

## 🔌 Principais rotas

| Método | Rota | Descrição |
| --- | --- | --- |
| `POST` | `/api/sync/quotes` | Sincroniza cotações/histórico/dividendos de tickers |
| `GET` | `/api/analytics/stock/{ticker}` | Análise de performance de um ativo |
| `GET` | `/analytics/...` | Análises de carteira |
| `GET/POST` | `/wallet/...` | Carteiras e transações |
| `GET` | `/ativos/...` | Ativos cadastrados |
| `GET` | `/health` | Healthcheck |

## 🚀 Como rodar

```bash
# 1. Dependências
pip install -r src/requirements.txt

# 2. Variáveis de ambiente — crie um arquivo .env na raiz:
#    BRAPI_TOKEN=seu_token_da_brapi
#    DATABASE_URL=sqlite:///./ativos.db   (opcional; este é o padrão)

# 3. Subir a API (a partir da raiz do projeto)
uvicorn src.main:app --reload

# 4. Acessar a documentação
#    http://localhost:8000/docs
```

## 📁 Estrutura

```
src/
  main.py            # aplicação FastAPI e rotas de sync/health
  routers/           # /ativos, /wallet, /analytics
  services/          # brapi_service, analytics_service
  models.py          # modelos SQLAlchemy
  schemas.py         # schemas Pydantic
  database.py        # engine e sessão
```

---

> Obtenha um token gratuito da brapi em https://brapi.dev/. Nunca versione o arquivo `.env`.

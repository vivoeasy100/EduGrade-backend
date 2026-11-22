# EduGrade Backend

API RESTful do EduGrade construída com FastAPI, responsável por toda a lógica de negócio, autenticação, banco de dados, OCR, IA e processamento de arquivos.

## 🚀 Tecnologias

- **FastAPI** - Framework web moderno e rápido
- **SQLAlchemy** - ORM assíncrono
- **Alembic** - Migrations de banco de dados
- **Pydantic** - Validação de dados
- **Tesseract OCR** - Reconhecimento óptico de caracteres
- **OpenAI API** - Correção automática com IA
- **Pytest** - Testes automatizados (cobertura ≥ 80%)

## 📁 Estrutura

```
backend/
├── app/
│   ├── api/routes/        # Rotas da API (REST)
│   ├── core/              # Config, security, database
│   ├── models/            # Modelos SQLAlchemy
│   ├── repositories/      # Camada de acesso a dados
│   ├── schemas/           # Schemas Pydantic (validação)
│   ├── services/          # Lógica de negócio
│   └── integrations/      # OCR, IA, Email, Storage, PDF, QR
├── migrations/            # Alembic migrations
└── tests/                 # Testes unitários e integração
```

## ⚙️ Configuração

```bash
# 1. Clone o repositório
git clone https://github.com/vivoeasy100/EduGrade-backend.git
cd EduGrade-backend

# 2. Crie o ambiente virtual
python -m venv .venv
source .venv/bin/activate  # Linux/Mac
# .venv\Scripts\activate   # Windows

# 3. Instale dependências
pip install -r requirements.txt

# 4. Configure variáveis de ambiente
cp .env.example .env
# Edite .env com suas credenciais

# 5. Execute migrations
alembic upgrade head

# 6. Inicie o servidor
uvicorn app.main:app --reload
```

## 🌐 Endpoints Principais

| Método | Endpoint | Descrição |
|--------|----------|-----------|
| GET | `/docs` | Documentação Swagger UI |
| GET | `/api/v1/health` | Health check |
| POST | `/api/v1/auth/login` | Login |
| GET | `/api/v1/exams` | Listar provas |
| POST | `/api/v1/exams` | Criar prova |
| POST | `/api/v1/imports` | Importar provas (OCR) |
| GET | `/api/v1/jobs/{id}` | Status de jobs |

## 🧪 Testes

```bash
# Rodar todos os testes com cobertura
pytest --cov=app --cov-fail-under=80 -v

# Rodar testes específicos
pytest tests/unit/test_auth.py -v
```

## 📦 Deploy

- **Railway/Render**: Conecte o repo e configure as variáveis de ambiente
- **Docker**: `docker build -t edugrade-backend .`
- **Variáveis obrigatórias**: `DATABASE_URL`, `SECRET_KEY`, `CORS_ORIGINS`

## 🔗 Frontend

Repositório separado: [EduGrade-frontend](https://github.com/vivoeasy100/EduGrade-frontend)

O frontend consome esta API via `API_BASE_URL` configurável via `.env`.

## Arquitetura em Camadas 

- **Routes (`api/routes`)**: Recebe requisições HTTP, valida entrada via Pydantic e retorna respostas.
- **Services (`services`)**: Concentra as regras de negócio e orquestra chamadas entre repositórios e integrações.
- **Repositories (`repositories`)**: Isola as consultas e operações no banco de dados via SQLAlchemy.
- **Integrations (`integrations`)**: Conecta serviços externos e utilitários pesados (OCR, IA, PDF, QR Code, Storage e Email).

## Pipeline de Correção

```mermaid
flowchart LR
    A[Upload de Prova] --> B[POST /api/v1/imports]
    B --> C[Job Assíncrono]
    C --> D[Leitura PDF / QR Code]
    D --> E[Tesseract OCR]
    E --> F[Correção via OpenAI API]
    F --> G[(Banco de Dados)]
    G --> H[GET /api/v1/jobs/id]
```

## Variáveis de Ambiente

| Variável | Obrigatória | Descrição |
| :--- | :---: | :--- |
| `DATABASE_URL` | **Sim** | String de conexão com o banco (SQLite ou PostgreSQL assíncrono) |
| `SECRET_KEY` | **Sim** | Chave secreta usada para assinar tokens JWT |
| `CORS_ORIGINS` | **Sim** | Lista JSON de origens liberadas (ex: `["http://localhost:8080"]`) |
| `OPENAI_API_KEY` | **Sim** | Chave da API da OpenAI para correção automática com IA |

## Solução de Problemas Comuns

- **Erro `TesseractNotFoundError`:** O Tesseract OCR precisa estar instalado no sistema operacional (não apenas via `pip`). Instale com `sudo apt install tesseract-ocr` (Linux), `brew install tesseract` (Mac) ou pelo instalador oficial no Windows.
- **Erro de tabela inexistente ao rodar a API:** Execute `alembic upgrade head` para criar as tabelas no banco antes de iniciar o Uvicorn.
- **Bloqueio de CORS no Frontend:** Confira se `http://localhost:8080` está na lista `CORS_ORIGINS` do `.env` e reinicie o servidor.
 
## Validacao da API 
 
Antes de publicar alteracoes, verifique os endpoints, os codigos de resposta HTTP e o tratamento de dados invalidos. 

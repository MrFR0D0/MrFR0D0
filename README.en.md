# 👋 Hi, I'm Dmitrii!

🇬🇧 English · [🇷🇺 Русский](https://github.com/MrFR0D0)

💻 I'm a Python backend developer and team lead. I build backend systems for manufacturing: I designed the backend of an MES for a metallurgical plant, built an internal FastAPI framework and, together with a self-hosted Gitea I introduced, consolidated the system from 50 containers into 10. Before software, I spent 8 years as a lead process engineer in aviation and energy machine-building, so I know shop-floor processes from the inside.

📢 Open to opportunities: Middle / Middle+ · Remote

📬 Contact: d.nikolaev1994@gmail.com · Telegram: [@my_UUID](https://t.me/my_UUID)

## 💼 Experience

### Backend Developer & Team Lead — industrial automation company

Backend of an **MES (Manufacturing Execution System) for a metallurgical plant**, covering the full production cycle — from raw material intake to finished goods.

- Led a team of 5 (2 backend and 3 frontend developers)
- Designed and developed the backend on FastAPI: API design and domain logic for the plant's business processes
- Worked with plant sensor data — scale weights, temperature, electrical current, voltage and others: signals are stored on our side and served through our aggregation API; other data comes from the customer's systems via their API
- Made weighing reliable: instead of showing the first raw reading while the scale is still settling, the service waits a couple of seconds for a stable signal and returns that weight — or a clear "weight is still changing, try again" error
- Built an aiokafka consumer service and the logic for detecting die wear trends on a wire-drawing mill: machine events and lab results are read from Kafka, and when a die is trending towards failure, the foreman gets an inspection signal and potentially defective output is blocked from shipping (details in the case below)
- Implemented point-in-time inventory and traceability on top of the graph layer: every quantity change creates a new product version linked to the previous one, and links carry validity periods — so the stock for any moment in the past is a query over the links valid at that time, and every batch can be traced back through its history
- Proposed and set up a self-hosted Gitea on the customer's server, which changed how services were built: a single container could now hold a full multi-module service instead of many small single-purpose containers
- Consolidated the microservice system from 50 containers to 10 services: Gitea made larger services possible, and my framework corex (below) became the core of all 10

### ⭐ Key achievement: corex — internal backend framework

**Context:** The backend team kept rebuilding the same plumbing — routing, authentication, database access, response models, and shared utilities — for every new service. This slowed delivery and introduced inconsistent, hard-to-track bugs.

**What I built:** On my own initiative, alongside my main responsibilities, I designed and developed an internal framework on top of FastAPI, which the company came to call corex. It standardizes these cross-cutting concerns into reusable layers, so new services and endpoints follow a consistent pattern instead of being rebuilt from scratch each time.

**Impact:** Together with the move to a self-hosted Gitea, the system was consolidated from 50 containers down to 10, and corex became the core of every one of them. Less duplicated code, fewer bugs caused by ad-hoc auth/routing implementations, and the team could focus on business logic instead of infrastructure boilerplate. It became the team's standard for every service.

*Implementation details and source code are proprietary to my employer and aren't shared publicly — happy to walk through the design decisions in an interview.*

### ⭐ Case: detecting die wear on a wire-drawing mill (Kafka)

**Context:** On the wire-drawing mill, wire is drawn through dies. Die wear affects wire quality, so it matters to spot a die trending towards failure early, rather than after potentially defective output has already been produced.

**What I built:** An aiokafka consumer service and the logic for detecting wear trends. Machine events and lab results are read from Kafka; the service analyzes them and determines that a die is heading towards failure.

**Impact:** On such a trend, the foreman gets a signal to inspect the die, and potentially defective output is blocked from shipping.

*The code belongs to my employer and isn't published — happy to walk through the solution in an interview.*

## 🧰 Skills & Tech

<!-- stack:start -->
| Category | Stack |
|---|---|
| **Languages** | <img height="28" src="https://skillicons.dev/icons?i=python,bash,js,ts,html,css" /><br/>Python, SQL, Shell (sh / bash), JavaScript, TypeScript, HTML / CSS |
| **Frameworks & Libraries** | <img height="28" src="https://skillicons.dev/icons?i=fastapi,django,flask,react,htmx,bootstrap" /> <img height="28" src="https://img.shields.io/badge/Jinja2-7E0C1B?style=flat-square&logo=jinja&logoColor=white" /> <img height="28" src="https://img.shields.io/badge/Pydantic-E92063?style=flat-square&logo=pydantic&logoColor=white" /><br/>FastAPI, Django, Flask, Jinja2, Pydantic, React, HTMX, Bootstrap |
| **Framework Extensions** | <img height="28" src="https://img.shields.io/badge/DRF-A30000?style=flat-square&logo=django&logoColor=white" /><br/>Django REST Framework, pydantic-settings, ReDoc / OpenAPI |
| **Async & Concurrency** | asyncio, threading, concurrent.futures, multiprocessing |
| **Message Brokers & Background Jobs** | <img height="28" src="https://img.shields.io/badge/Celery-37814A?style=flat-square&logo=celery&logoColor=white" /> <img height="28" src="https://img.shields.io/badge/Apache%20Kafka-231F20?style=flat-square&logo=apachekafka&logoColor=white" /> <img height="28" src="https://img.shields.io/badge/Apache%20Airflow-017CEE?style=flat-square&logo=apacheairflow&logoColor=white" /><br/>Celery, Apache Kafka (aiokafka), Apache Airflow |
| **Databases & ORM** | <img height="28" src="https://skillicons.dev/icons?i=postgres,sqlite,redis" /> <img height="28" src="https://img.shields.io/badge/TimescaleDB-1B1B1B?style=flat-square&logo=timescale&logoColor=white" /> <img height="28" src="https://img.shields.io/badge/SQLAlchemy-D71F00?style=flat-square&logo=sqlalchemy&logoColor=white" /> <img height="28" src="https://img.shields.io/badge/Alembic-6BA81E?style=flat-square&logoColor=white" /><br/>PostgreSQL, TimescaleDB, SQLite, Redis, SQLAlchemy, Alembic, asyncpg |
| **Bots & Integrations** | <img height="28" src="https://img.shields.io/badge/Telegram-26A5E4?style=flat-square&logo=telegram&logoColor=white" /><br/>HTTPX, pyTelegramBotAPI (telebot), VK API, MAX Bot API, Google Drive API, aiogram, Telethon, Axios |
| **Testing** | <img height="28" src="https://img.shields.io/badge/pytest-0A9EDC?style=flat-square&logo=pytest&logoColor=white" /><br/>pytest, unittest, coverage |
| **DevOps** | <img height="28" src="https://skillicons.dev/icons?i=docker,nginx,githubactions,gitlab" /> <img height="28" src="https://img.shields.io/badge/Gunicorn-499848?style=flat-square&logo=gunicorn&logoColor=white" /><br/>Uvicorn, Gunicorn, Docker, Docker Compose, Nginx, GitHub Actions, GitLab CI, GitHub Pages, Dependabot |
| **Development Tools** | <img height="28" src="https://skillicons.dev/icons?i=git,obsidian,vite,nodejs" /> <img height="28" src="https://img.shields.io/badge/Ruff-D7FF64?style=flat-square&logo=ruff&logoColor=black" /> <img height="28" src="https://img.shields.io/badge/mypy-2A6DB2?style=flat-square&logoColor=white" /> <img height="28" src="https://img.shields.io/badge/pre--commit-FAB040?style=flat-square&logo=precommit&logoColor=black" /> <img height="28" src="https://img.shields.io/badge/uv-DE5FE9?style=flat-square&logoColor=white" /> <img height="28" src="https://img.shields.io/badge/Jupyter-F37626?style=flat-square&logo=jupyter&logoColor=white" /><br/>Ruff, mypy, pre-commit, uv, Git, GitHub, Obsidian, Jupyter Notebook, Vite, Node.js, npm |
| **Security & Authentication** | <img height="28" src="https://img.shields.io/badge/Keycloak-4D4D4D?style=flat-square&logo=keycloak&logoColor=white" /><br/>argon2-cffi, PyJWT, Keycloak, cryptography |
| **Data Analysis** | <img height="28" src="https://img.shields.io/badge/pandas-150458?style=flat-square&logo=pandas&logoColor=white" /> <img height="28" src="https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white" /><br/>pandas, NumPy, Matplotlib |
| **Utility Libraries** | Loguru |

📋 [Full list of technologies](https://github.com/MrFR0D0/MrFR0D0/blob/master/STACK.en.md)
<!-- stack:end -->

**What I can do:**
- Design REST APIs and relational schemas, from data model to migrations (FastAPI, DRF, PostgreSQL, SQLAlchemy, Alembic)
- Work with event streams: Kafka consumers on aiokafka, real-time processing of equipment data
- Optimize SQL queries: indexes, `EXPLAIN ANALYZE`, eliminating N+1 queries
- Choose the right concurrency model: asyncio and threads for I/O-bound work, processes for CPU-bound work
- Build observable, well-tested services: structured logging with request IDs, unit and integration tests, strict linting and typing in CI
- Ship to production: Docker, Nginx/Gunicorn, CI/CD pipelines in GitHub Actions
- Lead a small development team: task breakdown, coordination, technical decisions

## 🚀 Projects

### 🏭 [onsite-floor](https://github.com/MrFR0D0/onsite-floor)

Self-hosted OEE and shop-floor traceability for small manufacturers — a source-available project that grows out of my MES and manufacturing background. *Early development: the technical foundation and authentication are in place; OEE and traceability features are still to come.*

**Built so far:**
- FastAPI service foundation: uniform response (`data` + `meta`) and error formats with stable error codes, limit/offset pagination, `X-Request-ID` in request logs, optional JSON logging, configuration via pydantic-settings
- Server-side session authentication: CSRF token, idle and maximum session lifetime, growing pauses after wrong passwords, Argon2 password hashing
- Roles and permissions, an audit log of sign-ins, sign-outs and password operations
- Access management without e-mail, suitable for an offline network: CLI commands to create the administrator and reset passwords
- `domain` / `data` / `presentation` layers, data changes go through a Unit of Work
- PostgreSQL with TimescaleDB, async SQLAlchemy, Alembic migrations, a Docker Compose database for development
- Unit, API, contract and integration tests: contract tests run one suite against the in-memory and PostgreSQL implementations, integration tests use a real database; branch coverage
- GitHub Actions CI on Python 3.14: ruff, strict mypy, applying migrations and checking them against the models, tests; pre-commit hooks for code checks, Dependabot

Stack: Python 3.14+, FastAPI, Pydantic, pydantic-settings, SQLAlchemy, asyncpg, Alembic, PostgreSQL, TimescaleDB, Argon2, Docker Compose, pytest, mypy, Ruff, GitHub Actions, uv

### 🔒 Content Automation Platform *(private)*

A joint side project: automated publishing of content from an Obsidian vault to messaging channels.

**What's built so far:**
- Idempotent publishing: a publish journal with atomic writes prevents duplicate posts on re-runs, and it is saved even after a partial failure
- Pluggable channels: a common `Sender` protocol and a channel registry, so new channels are added without touching the core
- Obsidian Markdown → Telegram HTML conversion, per-channel versions of a post, scheduled `publish_at`
- Runs in GitHub Actions: the private content repo is checked out via a deploy key, secrets are kept in GitHub Secrets, and only one run at a time is allowed to rule out duplicate posts
- Tests with fake clients, mypy, ruff, pre-commit, CI, Dependabot

Stack: Python 3.14, httpx, pydantic-settings, PyYAML, pytest, GitHub Actions, uv

*Private repository — happy to walk through the code and design decisions during an interview.*

### ⚔️ [Legends of Wuno](https://github.com/Kesh113/Legends-of-Wuno)

A commercial RPG game — volunteer (pro bono) backend contribution, working within a development team.

**My contribution:**
- Built the in-game shop module: product catalog, checkout endpoint, order-confirmation emails, inventory deduction on purchase
- Built character-creation endpoints: location, character, and nickname selection
- Configured Django/Celery entrypoints in Docker

Stack: Python 3.12, Django, DRF, PostgreSQL, Docker, Celery, Ruff, pre-commit

### 🥗 [Foodgram](https://github.com/MrFR0D0/foodgram)

A recipe publishing and management service · [Live demo (only static)](https://mrfr0d0.github.io/foodgram/)

**My contribution:**
- Full backend: authentication, subscriptions, shopping lists, favorites
- Docker build, deployment with Gunicorn and Nginx
- CI/CD with GitHub Actions: Docker image builds and deployment to a server with PostgreSQL

Stack: Python, Django, DRF, Docker, PostgreSQL, Nginx, Gunicorn, GitHub Actions

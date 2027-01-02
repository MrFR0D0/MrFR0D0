<!-- Файл собирается автоматически, ручные правки не сохранятся. -->

# 📋 Full list of technologies

🇬🇧 English · [🇷🇺 Русский](https://github.com/MrFR0D0/MrFR0D0/blob/master/STACK.ru.md) · [← Profile](https://github.com/MrFR0D0)

## Languages

| Technology | What it is |
|---|---|
| Python | General-purpose programming language. Good for backends, scripts, data analysis and automation. |
| JavaScript | Programming language of the browser. Makes pages interactive and also runs on the server with Node.js. |
| TypeScript | JavaScript with type checking. Finds errors before the code runs and helps in large projects. |
| HTML / CSS | Markup and styling of web pages: HTML sets the structure, CSS the look. |
| SQL | Query language for relational databases: reading and changing data, creating tables. |
| Shell (sh / bash) | Command-line language. Used to start programs and automate steps on servers and in containers. |

## Frameworks & Libraries

| Technology | What it is |
|---|---|
| FastAPI | Asynchronous API framework. Validates data by Python types and builds the documentation itself. |
| Django | Full web framework: ORM, admin panel, forms, templates, users and migrations included. |
| Flask | Minimalist web framework. Provides routes and templates, the rest comes with extensions. |
| React | Library for building interfaces from components. React DOM renders them on a web page. |
| HTMX | Updates parts of a page through HTML attributes, with almost no JavaScript. |
| Jinja2 | Template engine: puts data into text or HTML, supports loops and conditions. |
| Pydantic | Validates and converts data based on Python type annotations. |
| Bootstrap | CSS framework: a ready-made grid, buttons, forms and other interface elements. |
| Starlette | Lightweight ASGI framework, the base of FastAPI: routes, middleware, requests and responses. |
| Nuclio | Serverless platform: runs code on an HTTP request, a schedule or an event. nuclio-sdk provides the event and response types for Python. |

## Framework Extensions

| Technology | What it is |
|---|---|
| Django REST Framework | Toolkit on top of Django for REST APIs: serializers, permissions, pagination. |
| pydantic-settings | Reads settings from environment variables and .env files and validates them with Pydantic. |
| ReDoc / OpenAPI | OpenAPI: a standard for describing REST APIs. ReDoc turns such a description into a documentation page. |
| Flask-Login | Manages user sign-in in Flask: session, current user, protected pages. |
| Flask-WTF, WTForms | Forms for Flask: field definitions, input validation, CSRF protection. |
| Flask-SQLAlchemy | Connects SQLAlchemy to Flask and takes care of database configuration and sessions. |
| Werkzeug | Set of WSGI tools, the base of Flask. Includes password hashing functions. |
| Djoser | Ready-made endpoints for Django REST Framework: registration, sign-in, password change, profile. |
| Simple JWT | JWT authentication for Django REST Framework: issuing, refreshing and verifying tokens. |
| django-filter | Filters lists by query parameters, based on the fields of Django models. |
| django-cors-headers | Adds CORS headers so that the browser allows API requests from another address. |
| fastapi-problem-details | Brings FastAPI errors to the standard Problem Details format (RFC 9457). |
| python-multipart | Parses form data and uploaded files. FastAPI needs it to accept forms. |
| drf-spectacular | Builds an OpenAPI schema from Django REST Framework code and shows it in Swagger UI and ReDoc. |
| React Router | Routing in React: different addresses show different screens without reloading the page. |
| TanStack Query | Loading and caching server data in React. |

## Async & Concurrency

| Technology | What it is |
|---|---|
| asyncio | Python standard library module. Asynchronous code with async / await: many I/O operations in one thread. |
| threading | Python standard library module. Threads inside one process and the tools to synchronize them. |
| multiprocessing | Python standard library module. Runs code in separate processes: isolation and use of several cores. |
| concurrent.futures | Python standard library module. Pools of threads and processes for running functions in parallel. |
| contextvars | Python standard library module. Keeps the data of the current request or task in asynchronous code. |

## Message Brokers & Background Jobs

| Technology | What it is |
|---|---|
| Celery | Background task queue. Does long work separately from the web request. |
| Apache Kafka (aiokafka) | Event streaming broker. aiokafka reads and sends events from asynchronous Python. |
| Apache Airflow | Runs chains of tasks on a schedule and monitors them. |

## Databases & ORM

| Technology | What it is |
|---|---|
| PostgreSQL | Powerful open-source relational database. Reliable for production and complex queries. |
| Redis | Fast in-memory storage: cache, queues, counters. redis-py is the client for Python. |
| SQLite | Embedded database in a single file, with no separate server. Handy for prototypes and small programs. |
| SQLAlchemy | The main Python library for working with databases: an ORM and an SQL query builder. |
| Alembic | Migrations for SQLAlchemy: keeps the history of database schema changes and applies them in order. |
| TimescaleDB | PostgreSQL extension for time series: stores and aggregates sensor readings and events quickly. |
| asyncpg | Fast asynchronous PostgreSQL driver. |
| psycopg2 | Classic synchronous PostgreSQL driver. Django connects to the database through it. |
| aiocache | Asynchronous cache with one interface for memory, Redis and Memcached. |

## Bots & Integrations

| Technology | What it is |
|---|---|
| Axios | HTTP client for JavaScript: API requests from the browser and Node.js. |
| HTTPX | HTTP client with synchronous and asynchronous modes. |
| Google Drive API | Interface to Google Drive: finding, reading and uploading files from code. |
| Telethon | Telegram client over the MTProto protocol: works on behalf of an account or a bot. |
| aiogram | Asynchronous framework for Telegram bots. |
| pyTelegramBotAPI (telebot) | Library for Telegram bots: a wrapper around the Bot API with command handlers. |
| VK API | Programming interface of the VK social network: posts, communities, messages. |
| MAX Bot API | HTTP interface of the MAX messenger for bots and channel posts. |
| httpx2 | HTTP client with synchronous and asynchronous modes. Continuation of HTTPX by the Pydantic team. |
| Requests | The best-known synchronous HTTP client for Python, with a simple interface. |
| Telegram Bot API | Telegram's HTTP interface for bots: sending messages, photos and albums. |
| Totum | Low-code platform for accounting tables and business processes. |
| smtplib | Python standard library module. Sends e-mail over SMTP. |

## Testing

| Technology | What it is |
|---|---|
| pytest | The main testing tool in Python: simple assertions, fixtures, plugins. |
| unittest | Python standard library module. Tests as classes with assertions, and mocks for dependencies. |
| coverage | Measures which lines of code were executed during the tests. |
| pytest-cov | pytest plugin: shows how much of the code is covered by tests. |
| pytest-django | pytest plugin for Django: test database, client, settings. |
| pytest-timeout | pytest plugin: stops a test that runs for too long. |
| Vitest | Tests for JavaScript and TypeScript, runs on the Vite configuration. |
| Testing Library, web-vitals | Testing Library: interface tests from the user's point of view. web-vitals: page speed measurement. |

## DevOps

| Technology | What it is |
|---|---|
| Docker | Packs an application with its environment into a container that runs the same everywhere. |
| Docker Compose | Describes several containers and starts them together with one command. |
| Nginx | Web server and reverse proxy: serves static files and routes requests to the right services. |
| GitHub Actions | CI/CD by GitHub: tests, builds and deployment triggered by repository events. |
| GitLab CI | CI/CD by GitLab: a pipeline of checks, builds and releases. |
| Uvicorn | ASGI server. Accepts HTTP requests and passes them to an asynchronous application, such as one built with FastAPI. |
| Gunicorn | WSGI server for production. Runs a Python application in several processes. |
| Dependabot | GitHub service: finds outdated dependencies and opens pull requests with updates. |
| GitHub Pages | Free hosting of static sites straight from a repository. |
| Docker Hub | Public registry of Docker images. |
| launchd (macOS) | Scheduler and service manager of macOS: starts programs on a schedule and at login. |

## Development Tools

| Technology | What it is |
|---|---|
| Git, GitHub | Git keeps the history of code changes. GitHub hosts repositories and supports teamwork. |
| Node.js, npm | Node.js runs JavaScript outside the browser, npm installs its packages. |
| Vite | Fast development server and bundler for the frontend. |
| uv | Fast manager of Python packages, environments and versions. Replaces pip, venv and pip-tools. |
| Ruff | Very fast Python linter and formatter. Replaces Flake8, isort and Black. |
| mypy | Checks Python types without running the code and finds errors early. |
| pre-commit | Runs checks automatically before every commit. |
| Jupyter Notebook | Interactive notebooks: code, results and explanations in one document. |
| Biome | Linter and formatter for JavaScript, TypeScript and CSS in one program. Replaces ESLint and Prettier. |
| Loguru | Convenient logging instead of the standard logging module: minimal setup, colors, file rotation. |
| Obsidian | Application for notes in Markdown. Files are stored locally and connected with links. |
| Flake8 & plugins, isort | Flake8 checks Python style and simple errors, isort sorts imports. |
| Hatchling | Builds a Python project into a package using the settings from pyproject.toml. |
| setuptools | Classic tool for building Python packages. |
| Templater (Obsidian plugin) | Note templates with variables and JavaScript execution. |
| Meta Bind (Obsidian plugin) | Input fields, lists and buttons inside a note, linked to its properties. |
| Obsidian plugins: Git, Copilot, draw.io, Kanban, Drive on Demand, Embed Google Docs | Extend Obsidian: backups to Git, an AI assistant, diagrams, task boards, Google files and documents. |
| Mermaid | Language for diagrams as text: a diagram is drawn from its description right in Markdown. |
| logging | Python standard library module. Logging: levels, formats and output of program messages. |

## Security & Authentication

| Technology | What it is |
|---|---|
| Keycloak | Ready-made single sign-on server: users, roles, OAuth 2.0 and OpenID Connect. |
| argon2-cffi | Hashes passwords with the Argon2 algorithm, which resists guessing on graphics cards. |
| PyJWT | Creates and verifies JWTs: signed tokens for authorization. |
| cryptography | Cryptography for Python: keys, signatures, encryption, certificates. |

## Data Analysis

| Technology | What it is |
|---|---|
| pandas | Working with tables: reading Excel and CSV, filtering, grouping, merging. |
| NumPy | Fast calculations with arrays of numbers, the base of Python's scientific libraries. |
| Matplotlib | Draws charts and graphs and saves them to a file. |
| openpyxl | Reads and writes Excel files (.xlsx), including cell formatting. |

## Utility Libraries

| Technology | What it is |
|---|---|
| python-dotenv | Loads environment variables from a .env file, so that secrets are not kept in the code. |
| PyYAML | Reads and writes YAML, a format for settings and metadata. |
| pybase62 | Encodes numbers and bytes in Base62 (digits and Latin letters). Handy for short links. |
| Click | Creates terminal commands with decorators: parameters, validation, help. |
| argparse | Python standard library module. Parses command-line arguments and generates help. |
| tabulate | Prints data as a neat table in the terminal or in text. |
| python-dateutil | Extended work with dates: parsing different formats, intervals, time zones. |
| typing_extensions | New Python typing features for older versions of the language. |
| Pygame | Library for 2D games: graphics, sound, keyboard. |
| subprocess | Python standard library module. Starts external programs and reads their output. |
| python-docx | Reads and creates Word documents (.docx). |
| WeasyPrint | Turns HTML and CSS into PDF. |
| ReportLab | Creates PDFs from Python code: text, tables, graphics. |
| XlsxWriter | Writes Excel files with formatting, formulas and charts. |
| pypdf | Reads and changes PDFs: pages, text, merging. |
| Pillow | Image processing: opening, resizing, changing the format. |
| pillow-heif | Adds HEIC/HEIF support to Pillow, the photo format of the iPhone. |
| tzdata | Time zone database for Python, needed by the zoneinfo module. |

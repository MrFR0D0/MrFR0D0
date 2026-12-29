# 👋 Привет, я Дмитрий!

[🇬🇧 English](https://github.com/MrFR0D0/MrFR0D0/blob/master/README.en.md) · 🇷🇺 Русский

💻 Я Python backend-разработчик и тимлид. Создаю backend-системы для производства: проектировал backend MES для металлургического завода, разработал внутренний фреймворк на FastAPI и вместе с внедрённым мной self-hosted Gitea сократил систему с 50 контейнеров до 10. До разработки я 8 лет работал ведущим инженером-технологом в авиационном и энергетическом машиностроении, поэтому знаю производственные процессы изнутри.

📢 Открыт к предложениям: Middle / Middle+ · Удалённо

📬 Контакты: d.nikolaev1994@gmail.com · Telegram: [@my_UUID](https://t.me/my_UUID)

## 💼 Опыт работы

### Backend-разработчик и тимлид — компания в сфере промышленной автоматизации

Backend **MES (системы управления производством) для металлургического завода**, охватывающей весь производственный цикл — от приёмки сырья до выпуска готовой продукции.

- Руководил командой из 5 человек (2 backend- и 3 frontend-разработчика)
- Проектировал и разрабатывал backend на FastAPI: проектирование API и доменной логики для бизнес-процессов завода
- Работал с данными датчиков завода — масса с весов, температура, сила тока, напряжение и другие: сигналы хранятся на нашей стороне и отдаются через наш агрегирующий API; остальные данные приходят из систем заказчика через их API
- Сделал взвешивание надёжным: вместо первого «сырого» показания, пока весы ещё колеблются, сервис пару секунд ждёт стабильный сигнал и возвращает эту массу — или понятную ошибку «масса на весах ещё меняется, попробуйте позже»
- Разработал сервис-консьюмер на aiokafka и логику выявления тенденции износа фильер на волочильном стане: события станка и результаты лабораторных анализов читаются из Kafka, а при тенденции к выходу фильеры из строя мастер получает сигнал о проверке, а потенциально дефектная продукция блокируется к отгрузке (подробнее — в кейсе ниже)
- Реализовал остатки на любой момент времени и прослеживаемость на графовом слое: каждое изменение количества создаёт новую версию продукции, связанную с предыдущей, а у связей есть периоды действия — поэтому остаток на любой момент в прошлом получается запросом по связям, действовавшим в этот момент, а любую партию можно проследить по её истории
- Предложил и развернул self-hosted Gitea на сервере заказчика, что изменило подход к созданию сервисов: один контейнер теперь мог содержать полноценный многомодульный сервис вместо множества мелких узкоспециализированных контейнеров
- Сократил микросервисную систему с 50 контейнеров до 10 сервисов: Gitea сделала возможными более крупные сервисы, а мой фреймворк corex (ниже) стал ядром всех 10

### ⭐ Ключевое достижение: corex — внутренний backend-фреймворк

**Контекст:** Backend-команда раз за разом заново писала одну и ту же инфраструктуру — роутинг, аутентификацию, доступ к БД, модели ответов и общие утилиты — для каждого нового сервиса. Это замедляло разработку и порождало несогласованные, трудно отслеживаемые ошибки.

**Что я сделал:** По собственной инициативе, параллельно с основными задачами, я спроектировал и разработал внутренний фреймворк поверх FastAPI, который в компании стали называть corex. Он выносит эти сквозные задачи в переиспользуемые слои, поэтому новые сервисы и эндпоинты строятся по единому шаблону, а не пишутся каждый раз с нуля.

**Результат:** Вместе с переходом на self-hosted Gitea система сократилась с 50 контейнеров до 10, и corex стал ядром каждого из них. Меньше дублирующегося кода, меньше ошибок из-за разрозненных реализаций авторизации и роутинга, и команда смогла сосредоточиться на бизнес-логике, а не на инфраструктурном шаблонном коде. Фреймворк стал стандартом команды для всех сервисов.

*Детали реализации и исходный код являются собственностью работодателя и не публикуются — готов подробно рассказать о проектных решениях на собеседовании.*

### ⭐ Кейс: выявление износа фильер на волочильном стане (Kafka)

**Контекст:** На волочильном стане проволока протягивается через фильеры. Износ фильеры сказывается на качестве проволоки, поэтому важно заметить тенденцию к выходу фильеры из строя заранее, а не после того, как выпущена потенциально дефектная продукция.

**Что я сделал:** Разработал сервис-консьюмер на aiokafka и логику выявления тенденции износа. События станка и результаты лабораторных анализов читаются из Kafka, сервис анализирует их и определяет, что фильера движется к выходу из строя.

**Результат:** При такой тенденции мастер получает сигнал о проверке фильеры, а потенциально дефектная продукция блокируется к отгрузке.

*Код принадлежит работодателю и не публикуется — готов рассказать о решении на собеседовании.*

## 🧰 Навыки и технологии

<!-- stack:start -->
| Категория | Стек |
|---|---|
| **Языки** | <img height="28" src="https://skillicons.dev/icons?i=python,bash,js,ts,html,css" /><br/>Python, SQL, Shell (sh / bash), JavaScript, TypeScript, HTML / CSS |
| **Фреймворки и библиотеки** | <img height="28" src="https://skillicons.dev/icons?i=fastapi,django,flask,react,htmx,bootstrap" /> <img height="28" src="https://img.shields.io/badge/Jinja2-7E0C1B?style=flat-square&logo=jinja&logoColor=white" /> <img height="28" src="https://img.shields.io/badge/Pydantic-E92063?style=flat-square&logo=pydantic&logoColor=white" /><br/>FastAPI, Django, Flask, Jinja2, Pydantic, React, HTMX, Bootstrap |
| **Расширения фреймворков** | <img height="28" src="https://img.shields.io/badge/DRF-A30000?style=flat-square&logo=django&logoColor=white" /><br/>Django REST Framework, pydantic-settings, ReDoc / OpenAPI |
| **Асинхронность и конкурентность** | asyncio, threading, concurrent.futures, multiprocessing |
| **Брокеры сообщений и фоновые задачи** | <img height="28" src="https://img.shields.io/badge/Celery-37814A?style=flat-square&logo=celery&logoColor=white" /> <img height="28" src="https://img.shields.io/badge/Apache%20Kafka-231F20?style=flat-square&logo=apachekafka&logoColor=white" /> <img height="28" src="https://img.shields.io/badge/Apache%20Airflow-017CEE?style=flat-square&logo=apacheairflow&logoColor=white" /><br/>Celery, Apache Kafka (aiokafka), Apache Airflow |
| **Базы данных и ORM** | <img height="28" src="https://skillicons.dev/icons?i=postgres,sqlite,redis" /> <img height="28" src="https://img.shields.io/badge/TimescaleDB-1B1B1B?style=flat-square&logo=timescale&logoColor=white" /> <img height="28" src="https://img.shields.io/badge/SQLAlchemy-D71F00?style=flat-square&logo=sqlalchemy&logoColor=white" /> <img height="28" src="https://img.shields.io/badge/Alembic-6BA81E?style=flat-square&logoColor=white" /><br/>PostgreSQL, TimescaleDB, SQLite, Redis, SQLAlchemy, Alembic, asyncpg |
| **Боты и интеграции** | <img height="28" src="https://img.shields.io/badge/Telegram-26A5E4?style=flat-square&logo=telegram&logoColor=white" /><br/>HTTPX, pyTelegramBotAPI (telebot), VK API, MAX Bot API, Google Drive API, aiogram, Telethon, Axios |
| **Тестирование** | <img height="28" src="https://img.shields.io/badge/pytest-0A9EDC?style=flat-square&logo=pytest&logoColor=white" /><br/>pytest, unittest, coverage |
| **DevOps** | <img height="28" src="https://skillicons.dev/icons?i=docker,nginx,githubactions,gitlab" /> <img height="28" src="https://img.shields.io/badge/Gunicorn-499848?style=flat-square&logo=gunicorn&logoColor=white" /><br/>Uvicorn, Gunicorn, Docker, Docker Compose, Nginx, GitHub Actions, GitLab CI, GitHub Pages, Dependabot |
| **Инструменты разработки** | <img height="28" src="https://skillicons.dev/icons?i=git,obsidian,vite,nodejs" /> <img height="28" src="https://img.shields.io/badge/Ruff-D7FF64?style=flat-square&logo=ruff&logoColor=black" /> <img height="28" src="https://img.shields.io/badge/mypy-2A6DB2?style=flat-square&logoColor=white" /> <img height="28" src="https://img.shields.io/badge/pre--commit-FAB040?style=flat-square&logo=precommit&logoColor=black" /> <img height="28" src="https://img.shields.io/badge/uv-DE5FE9?style=flat-square&logoColor=white" /> <img height="28" src="https://img.shields.io/badge/Jupyter-F37626?style=flat-square&logo=jupyter&logoColor=white" /><br/>Ruff, mypy, pre-commit, uv, Git, GitHub, Obsidian, Jupyter Notebook, Vite, Node.js, npm |
| **Безопасность и авторизация** | <img height="28" src="https://img.shields.io/badge/Keycloak-4D4D4D?style=flat-square&logo=keycloak&logoColor=white" /><br/>argon2-cffi, PyJWT, Keycloak, cryptography |
| **Анализ данных** | <img height="28" src="https://img.shields.io/badge/pandas-150458?style=flat-square&logo=pandas&logoColor=white" /> <img height="28" src="https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white" /><br/>pandas, NumPy, Matplotlib |
| **Вспомогательные библиотеки** | Loguru |

📋 [Полный перечень технологий](https://github.com/MrFR0D0/MrFR0D0/blob/master/STACK.md)
<!-- stack:end -->

**Что я умею:**
- Проектировать REST API и реляционные схемы — от модели данных до миграций (FastAPI, DRF, PostgreSQL, SQLAlchemy, Alembic)
- Работать с потоками событий: консьюмеры Kafka на aiokafka, обработка данных оборудования в реальном времени
- Оптимизировать SQL-запросы: индексы, `EXPLAIN ANALYZE`, устранение N+1 запросов
- Выбирать подходящую модель конкурентности: asyncio и потоки для I/O-bound задач, процессы для CPU-bound задач
- Создавать наблюдаемые и хорошо протестированные сервисы: структурированное логирование с request ID, unit- и интеграционные тесты, строгий линтинг и проверка типов в CI
- Выводить в продакшен: Docker, Nginx/Gunicorn, CI/CD-пайплайны в GitHub Actions
- Руководить небольшой командой разработки: декомпозиция задач, координация, технические решения

## 🚀 Проекты

### 🏭 [onsite-floor](https://github.com/MrFR0D0/onsite-floor)

Self-hosted система учёта OEE и прослеживаемости на производстве для небольших предприятий — source-available проект, выросший из моего опыта в MES и производстве. *Ранняя стадия разработки: готовы технический фундамент и авторизация, функции учёта OEE и прослеживаемости ещё впереди.*

**Что уже сделано:**
- Фундамент сервиса на FastAPI: единые форматы ответов (`data` + `meta`) и ошибок со стабильными кодами, пагинация limit/offset, `X-Request-ID` в логах запроса, опциональные JSON-логи, настройки через pydantic-settings
- Авторизация на серверных сессиях: CSRF-токен, ограничения по времени простоя и общему сроку жизни сессии, нарастающие паузы после неверных паролей, хеширование паролей Argon2
- Роли и права доступа, журнал аудита входов, выходов и операций с паролями
- Управление доступом без e-mail, пригодное для сети без интернета: CLI-команды для создания администратора и сброса пароля
- Слои `domain` / `data` / `presentation`, изменения данных через Unit of Work
- PostgreSQL с TimescaleDB, асинхронный SQLAlchemy, миграции Alembic, база для разработки в Docker Compose
- Unit-, API-, контрактные и интеграционные тесты: контрактные проверяют реализации в памяти и в PostgreSQL одним набором, интеграционные работают с настоящей БД; измеряется покрытие ветвей
- CI в GitHub Actions на Python 3.14: ruff, mypy в строгом режиме, применение миграций и сверка их с моделями, тесты; pre-commit хуки с проверками кода, Dependabot

Стек: Python 3.14+, FastAPI, Pydantic, pydantic-settings, SQLAlchemy, asyncpg, Alembic, PostgreSQL, TimescaleDB, Argon2, Docker Compose, pytest, mypy, Ruff, GitHub Actions, uv

### 🔒 Платформа автоматизации контента *(приватный)*

Совместный pet-проект: автоматическая публикация контента из хранилища Obsidian в каналы мессенджеров.

**Что уже сделано:**
- Идемпотентная публикация: журнал публикаций с атомарной записью исключает дубли постов при повторных запусках и сохраняется даже после частичного сбоя
- Подключаемые каналы: общий протокол `Sender` и реестр каналов, поэтому новые каналы добавляются без изменения ядра
- Конвертация Markdown Obsidian → HTML Telegram, отдельные версии поста для каждого канала, отложенная публикация по `publish_at`
- Запуск в GitHub Actions: приватный репозиторий с контентом подключается по deploy key, секреты хранятся в GitHub Secrets, одновременно разрешён только один запуск, чтобы исключить дубли постов
- Тесты с фейковыми клиентами, mypy, ruff, pre-commit, CI, Dependabot

Стек: Python 3.14, httpx, pydantic-settings, PyYAML, pytest, GitHub Actions, uv

*Приватный репозиторий — готов показать код и рассказать о проектных решениях на собеседовании.*

### ⚔️ [Legends of Wuno](https://github.com/Kesh113/Legends-of-Wuno)

Коммерческая RPG-игра — безвозмездное (pro bono) участие в backend-разработке в составе команды.

**Мой вклад:**
- Разработал модуль внутриигрового магазина: каталог товаров, эндпоинт оформления заказа, письма с подтверждением заказа, списание товаров со склада при покупке
- Разработал эндпоинты создания персонажа: выбор локации, персонажа и никнейма
- Настроил entrypoint-скрипты Django/Celery в Docker

Стек: Python 3.12, Django, DRF, PostgreSQL, Docker, Celery, Ruff, pre-commit

### 🥗 [Foodgram](https://github.com/MrFR0D0/foodgram)

Сервис для публикации рецептов и управления ими · [Живое демо (только статическая версия)](https://mrfr0d0.github.io/foodgram/)

**Мой вклад:**
- Весь backend: аутентификация, подписки, списки покупок, избранное
- Сборка Docker, деплой с Gunicorn и Nginx
- CI/CD в GitHub Actions: сборка Docker-образов и деплой на сервер с PostgreSQL

Стек: Python, Django, DRF, Docker, PostgreSQL, Nginx, Gunicorn, GitHub Actions

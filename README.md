# Календарь звонков

[![hexlet-check](https://github.com/AntonUpro/ai-for-developers-project-387/actions/workflows/hexlet-check.yml/badge.svg)](https://github.com/AntonUpro/ai-for-developers-project-387/actions)

Разработайте совместно с ИИ сервис для бронирования календаря

Учебный проект Хекслета: https://ru.hexlet.io/programs/ai-for-developers
Как это должно работать: https://files.hexlet.app/a/2ipc5m

## Адрес приложения

Работающий адрес приложения из предыдущего проекта: **http://localhost:5173**

## Стек

- **Контракт**: TypeSpec → OpenAPI 3.0 (`api/`), клиентский SDK — @hey-api/openapi-ts, серверные типы и валидация — oapi-codegen
- **Бэкенд**: Go + chi, PostgreSQL 18 (sqlc + pgx + goose)
- **Фронтенд**: Vue 3 + Vite + TypeScript (shadcn-vue — со следующих фич), Vitest, ESLint
- **Окружение**: mise (версии, задачи, daemons), hk (git-хуки), Docker, GitHub Actions

Структура: `api/` — спецификация и OpenAPI, `backend/` — Go-модуль, `frontend/` — Vue-приложение.
Решения по стеку — `docs/adr/`, доменные термины — `GLOSSARY.md`, рабочие правила — `AGENTS.md`.

## Установка

Нужны [mise](https://mise.jdx.dev/) и Docker.

```bash
git clone https://github.com/AntonUpro/ai-for-developers-project-387.git
cd ai-for-developers-project-387
mise install        # инструменты с версиями из mise.toml
mise run install    # зависимости api, frontend, backend
mise x -- hk install --mise  # git-хуки: проверки и Conventional Commits
```

## Использование

```bash
mise daemons start        # бэкенд :8080 и фронтенд :5173 фоном
mise daemons logs         # логи, mise daemons stop — остановка
```

Перед запуском бэкенда и тестов поднимите PostgreSQL (в том числе тестовую БД `calendar_test`):

```bash
docker compose up --wait postgres
mise run dev:backend
```

Либо в двух терминалах: `mise run dev:backend` и `mise run dev:frontend`.
Фронтенд: http://localhost:5173 (проксирует `/api` на бэкенд), API: http://localhost:8080/api/health.
Приложение подключается к PostgreSQL через `DATABASE_URL` (значение по умолчанию задано в `mise.toml`) и применяет встроенные goose-миграции при старте.

Доступность Владельца задаётся еженедельным шаблоном в `OWNER_AVAILABILITY_JSON`; без переменной используется понедельник–пятница `09:00–18:00` по `Europe/Moscow`. Для каждого дня недели допускается не более одного интервала внутри суток, некорректный JSON или интервал предотвращает запуск:

```bash
OWNER_AVAILABILITY_JSON='{
  "monday": {"start": "09:00", "end": "18:00"},
  "wednesday": {"start": "10:00", "end": "16:00"}
}' mise run dev:backend
```

```bash
mise run generate        # TypeSpec → OpenAPI → SDK, Go API и sqlc
mise run check:contract  # повторяет генерацию и проверяет актуальность артефактов
mise run check           # контракт, линтеры, типы, тесты (как в CI)
mise run build           # фронтенд + Go-бинарь в bin/server
```

Smoke-проверка реального сервера на пустой БД:

```bash
curl --fail-with-body -i http://localhost:8080/api/event-types
```

Ожидается HTTP `200`, `Content-Type: application/json` и тело `[]`.

Docker (один контейнер: API + статика фронтенда):

```bash
docker build -t calendar .
docker run -p 8080:8080 calendar
```

Без `DATABASE_URL` контейнер запускает встроенный PostgreSQL 17 и применяет миграции при старте. Данные живут внутри контейнера; для постоянного хранения подключите внешнюю базу:

```bash
docker run -p 8080:8080 -e DATABASE_URL='postgres://calendar:calendar@host.docker.internal:5432/calendar?sslmode=disable' calendar
```

## Релизы

Версии и журнал изменений формируются автоматически из Conventional Commits. Workflow `release-please` (`.github/workflows/release-please.yml`) запускается на push в `main`: `release-please` поддерживает открытый release PR с новой версией и `CHANGELOG.md`, обновляя его при каждом новом коммите. Конфигурация — `release-please-config.json` (`release-type: simple`, первый релиз — `0.1.0`) и `.release-please-manifest.json`, где хранится текущая версия начиная с `0.0.0`.

Release PR сливается только вручную; после слияния workflow создаёт тег `vX.Y.Z` и GitHub Release. Публикация npm-пакета, Docker-образа и автоматический деплой не выполняются. Release PR, созданный `GITHUB_TOKEN`, не запускает `ci` — обязательная проверка проходит на `main` и на обычных PR.

## Агент в GitHub Actions

Четыре workflow запускают OpenCode CLI (закреплён `@opencode/cli@2.5.1`, модель `opencode/deepseek-v4.1-flash`) и срабатывают только для логинов из переменной репозитория `AGENT_USERS` (JSON-массив). Без неё задания пропускаются, поэтому в форке без настройки ничего не запускается:

- `opencode.yml` — отвечает на комментарии `/oc` и `/opencode` в issue и комментариях к PR: читает задачу, меняет код, пушит ветку и открывает PR.
- `opencode-review.yml` — независимое ревью PR из веток репозитория: читает diff и CI, публикует один комментарий, код не меняет.
- `opencode-triage.yml` — предварительный разбор нового issue: категория, следующий шаг, открытые вопросы.
- `opencode-audit.yml` — еженедельно (понедельник) ищет `TODO`, `FIXME`, `HACK` и ведёт один переиспользуемый issue-журнал.

Нужны секреты `OPENCODE_API_KEY` и `AGENT_GITHUB_TOKEN`: ветки и PR агент отправляет вторым, чтобы на них запускались `ci` и ревью. Комментарии публикуются через `GITHUB_TOKEN`, поэтому события от них не перезапускают workflow.

---

<details>
<summary>Автоматические тесты Хекслета</summary>

Тесты запускаются на каждый коммит. За запуск отвечает файл `.github/workflows/hexlet-check.yml` — не удаляйте и не переименовывайте ни его, ни репозиторий.

</details>

## О Хекслете

[Хекслет](https://ru.hexlet.io/) — школа программирования: авторские курсы, поддержка наставников и реальные проекты, которые остаются в резюме. Этот репозиторий — один из таких проектов.

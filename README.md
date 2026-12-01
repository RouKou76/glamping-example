# Glamping — система управления глэмпингом

Полный цикл взаимодействия гостя с глэмпингом: заказ еды, услуг и трансфера, realtime-чат с персоналом, просмотр PDF-каталогов — и админ-панель для персонала с заявками, заселением, контентом, ролями и правами.

Проект состоит из трёх частей:

| Часть               | Назначение                                                              |
| ------------------- | ----------------------------------------------------------------------- |
| `glamping-backend`  | API-сервер (NestJS + PostgreSQL)                                        |
| `glamping-frontend` | Фронтенд: SPA гостя (экран в домике) и SPA админки (персонал)           |
| Инфраструктура      | nginx (реверс-прокси), PM2, docker-compose, скрипты деплоя и бэкапов    |

---

## Демо в Docker (одна команда)

Из корня репозитория:

```bash
docker compose up --build -d
```

Если пользователь не в группе `docker`, используйте `sudo docker compose up --build -d`. Первая сборка занимает несколько минут (установка зависимостей и сборка фронтенда).

Поднимается PostgreSQL, API и nginx с обоими фронтендами. Откройте `http://<IP-хоста>:8080` (порт можно изменить: `DEMO_PORT=9000 docker compose up --build -d`).

- Гостевой экран: `http://<IP-хоста>:8080/`
- Админка: `http://<IP-хоста>:8080/admin/` (логин `admin`, пароль `admin123`)
- Swagger: `http://<IP-хоста>:8080/api/docs`
- Проверка: `curl http://localhost:8080/api/health`

При старте выполняются миграции и демо-сид (роли, пользователь, домики, меню, услуги, трансферы, настройки). Чтобы привязать гостевой экран к домику: админка → «Домики» → «Настроить планшет» → скопируйте ссылку с `?token=...&hid=...` или отсканируйте QR-код.

Данные БД и загруженные PDF-каталоги хранятся в именованных томах `pgdata` и `uploads`, поэтому переживают пересоздание контейнеров. Остановка без потери данных:

```bash
docker compose down
```

Полный сброс (удаляет БД и загруженные каталоги):

```bash
docker compose down -v
```

Полезно знать:

- Сид выполняется при **каждом** старте API и перезаписывает настройки демо-значениями (`Название глэмпинга`, `+7 (XXX) XXX-XX-XX`, `WIFI_SSID`, `WIFI_PASSWORD`). Меняйте их в админке → «Информация», но после рестарта контейнера они вернутся к заглушкам.
- Проект Compose зафиксирован как `glamping-example`, поэтому стек не конфликтует с другим запущенным `glamping` (контейнеры, сеть, тома и образы отдельные).
- Это демонстрационный контур: CORS отражает любой Origin, JWT-секрет и пароль БД фиксированы, TLS нет. Для прода используйте существующий конфиг nginx/PM2 и свои секреты.

---

## Возможности

**Гостевой экран (в домике)**
- Заказ услуг: еда, минибар, уборка, полотенца, трансфер, банный чан (купе), ворота, кастомные услуги.
- Платное меню: категории/подкатегории, цены, скрытие позиций и итог заказа.
- Каталог услуг с динамической формой заказа (JSON-схема) и проверкой занятости слотов на дату.
- Realtime-чат «гость — администратор» (WebSocket).
- Просмотр PDF-каталогов (буклетов) с версионированием.
- Информация об отеле: Wi-Fi, телефон, правила; языки ru/en/zh.
- Привязка экрана к домику по device-токену; запрос на выезд прямо с экрана.

**Админ-панель (персонал)**
- Доска заявок гостей со статусами `new → accepted → in_progress → done → archived` и назначением исполнителя.
- Управление домиками и заселением (check-in/check-out, смена статуса).
- Управление контентом: меню, каталог услуг, информация об отеле, PDF-каталоги.
- Чат со всеми гостями.
- Роли и права доступа (RBAC): произвольные роли и наборы прав.

**Общее**
- Аутентификация: JWT access + refresh-токен в httpOnly-куке, сессии в БД с лимитом на пользователя, детект переиспользования refresh-токена.
- Web Push-уведомления (VAPID) о новых заявках/сообщениях, если персонал не в сети.
- Realtime-обновления через Socket.IO для гостей и администраторов.
- Тёмная тема, кросс-таб синхронизация сессии, Sentry для ошибок.

---

## Оглавление

- [Демо в Docker](#демо-в-docker-одна-команда)
- [Архитектура](#архитектура)
- [Технологический стек](#технологический-стек)
- [Структура репозитория](#структура-репозитория)
- [База данных и миграции](#база-данных-и-миграции)
- [Документация API](#документация-api)
- [Локальная разработка](#локальная-разработка)
- [Конфигурация (переменные окружения бэкенда)](#конфигурация-переменные-окружения-бэкенда)

---

## Архитектура

```
                         ┌────────────────────────────┐
   Гостевой экран  ──▶   │  nginx (HTTPS)             │
   (SPA guest, :5173)    │  /api        → NestJS      │
                         │  /socket.io  → NestJS (WS) │
   Админ-панель  ──▶     │  /admin/     → dist admin  │
   (SPA admin, :5174)    │  /           → dist guest  │
                         └────────────┬───────────────┘
                                      │
                        ┌─────────────▼─────────────┐
                        │   glamping-backend        │
                        │   NestJS, глобальный      │
                        │   префикс /api            │
                        └─────────────┬─────────────┘
                                      │  Prisma
                        ┌─────────────▼─────────────┐
                        │   PostgreSQL 15           │
                        └───────────────────────────┘
```

- Клиенты общаются с API через HTTP (`/api/*`) и WebSocket (`/socket.io`).
- Бэкенд работает под PM2, фронтенды — статика, раздаваемая nginx.
- Swagger-документация API доступна по адресу `/api/docs`.

Локальная разработка: MySQL не требуется — БД поднимается в `docker-compose` (см. раздел «База данных»).

---

## Технологический стек

| Слой             | Технологии                                                                                     |
| ---------------- | ---------------------------------------------------------------------------------------------- |
| Бэкенд           | NestJS 11, Prisma 7, PostgreSQL 15, Socket.IO, Passport/JWT, argon2, class-validator, Swagger, Joi, Sentry, helmet |
| Фронтенд         | React 18, Vite 6, TypeScript, Tailwind CSS 3, i18next (ru/en/zh), react-router 7, Socket.IO-client, vitest |
| Структура Фронта  | npm workspaces: `packages/api`, `packages/types`, `packages/ui`, `packages/utils`               |
| Инфраструктура   | nginx, PM2, docker-compose, bash-скрипты деплоя и бэкапов                                       |

Требования для локальной разработки: Node.js 20+, npm, docker (с docker-compose).

---

## Структура репозитория

```
app/
├── glamping-backend/          # NestJS API
│   ├── src/
│   │   ├── auth/              # логин/логаут, refresh-токены, сессии
│   │   ├── houses/            # домики, заселение, device-токены
│   │   ├── tickets/           # заявки гостей (статусы, назначение)
│   │   ├── tasks/             # алиас заявок — «доска задач» персонала
│   │   ├── menu/              # меню с категориями и ценами
│   │   ├── services-catalog/  # каталог услуг, бронирование слотов
│   │   ├── transfers/         # направления трансфера
│   │   ├── messages/          # чат «гость — администратор»
│   │   ├── info/              # информация об отеле (таблица settings)
│   │   ├── settings/          # алиас info (GET/PUT /api/settings)
│   │   ├── catalog/           # PDF-каталоги с версионированием
│   │   ├── push/              # Web Push подписки и рассылка
│   │   ├── roles/             # роли и права доступа
│   │   ├── users/             # пользователи админки
│   │   ├── gateway/           # WebSocket-шлюз (Socket.IO)
│   │   ├── config/            # Joi-валидация .env
│   │   ├── common/            # prisma, guards, interceptors, filters, декораторы
│   │   ├── app.module.ts
│   │   └── main.ts
│   ├── prisma/                # schema.prisma, миграции, seed.ts
│   ├── uploads/catalogs/      # загруженные PDF-каталоги
│   ├── docker-compose.yml     # PostgreSQL + pgAdmin (локально)
│   ├── Makefile               # цели dev/build/start/seed/migrate/...
│   └── ecosystem.config.js    # конфиг PM2
├── glamping-frontend/         # npm workspaces
│   ├── apps/
│   │   ├── guest/             # SPA гостя (Vite, порт 5173, роуты / /chat /info /catalog/:id)
│   │   └── admin/             # SPA админки (Vite, порт 5174, base /admin)
│   └── packages/
│       ├── api/               # HTTP-клиент, хуки (useApi, useWebSocket, push)
│       ├── types/             # общие TS-типы домена
│       ├── ui/                # UI-кит (Badge, Modal, BottomSheet, тема)
│       └── utils/             # i18n (ru/en/zh) и общие утилиты
├── nginx/glamping.conf        # конфиг реверс-прокси
└── scripts/                   # деплой, бэкап/восстановление БД, сид трансферов
```

---

## База данных и миграции

БД — PostgreSQL, доступ через Prisma. Схема: `prisma/schema.prisma` (домики, сессии гостей, заявки, меню, услуги, роли, пользователи, чат, настройки, push-подписки, направления трансфера).

**Локальный запуск БД** (PostgreSQL на порту `5433`, pgAdmin на `5050`):

```bash
cd glamping-backend
docker compose up -d
```

**Команды** (через npm-скрипты или `make`):

| Действие               | Команда                              |
| ---------------------- | ------------------------------------ |
| Генерация Prisma client | `npm run prisma:generate`            |
| Миграция (dev)         | `npx prisma migrate dev`             |
| Миграция (prod)        | `npx prisma migrate deploy`          |
| Сид (демо-данные)      | `npm run prisma:seed`                |
| Prisma Studio          | `npm run prisma:studio`              |
| Всё сразу (dev)        | `make dev`                           |

Короткие цели Makefile: `make dev`, `make build`, `make start`, `make stop`, `make seed`, `make migrate`, `make studio`, `make test`, `make lint`, `make logs`.

---

## Документация API

Интерактивная Swagger-документация доступна по адресу `/api/docs` (с Bearer-авторизацией). Все ответы API обёрнуты в единый формат:

```json
{ "success": true, "data": { }, "timestamp": "2026-01-01T00:00:00.000Z" }
```

Авторизация гостевых ручек (заявки, чат) — по device-токену заголовка `x-device-token`; ручек админки — по JWT (Bearer) с проверкой прав роли.

### Основные REST-эндпоинты

| Модуль     | Метод / Путь                                            | Описание                                      |
| ---------- | -------------------------------------------------------- | --------------------------------------------- |
| Auth       | `POST /api/auth/login`                                   | Вход (JWT в куке + access-токен)              |
|            | `POST /api/auth/refresh`                                 | Обновление пары токенов                       |
|            | `POST /api/auth/logout`                                  | Выход                                         |
|            | `GET /api/auth/me`                                       | Текущий пользователь                          |
| Health     | `GET /api/health`                                        | Статус БД, uptime                             |
| Houses     | `GET /api/houses`                                        | Список домиков                                |
|            | `GET /api/houses/sessions`                               | Активные сессии гостей                        |
|            | `POST /api/houses/:id/check-in`                          | Заселение                                     |
|            | `POST /api/houses/:id/check-out`                         | Выезд                                         |
|            | `POST /api/houses/:id/checkout-request`                  | Запрос гостя на выезд                         |
|            | `POST/DELETE /api/houses/:id/device-token`               | Установить/сбросить device-токен экрана       |
| Tickets    | `GET /api/tickets`                                       | Заявки (фильтры houseId/status/assignedTo)    |
|            | `POST /api/tickets`                                      | Создать заявку (публично, rate-limit)         |
|            | `PATCH /api/tickets/:id`                                 | Обновить статус/исполнителя                   |
| Tasks      | `GET /api/tasks`                                         | Доска задач персонала (алиас tickets)         |
|            | `POST /api/tasks/:id/cancel`                             | Отмена заявки (статус `archived`)             |
| Menu       | `GET /api/menu?showHidden=`                              | Меню (скрытые позиции — для админки)          |
|            | `POST /api/menu`, `POST /api/menu/:id`, `DELETE /api/menu/:id` | CRUD позиций меню                    |
| Services   | `GET /api/services?showInactive=`                        | Каталог услуг                                 |
|            | `GET /api/services/:id/availability?date=`               | Свободные слоты на дату                       |
|            | `POST /api/services`, `POST /api/services/:id`, `DELETE /api/services/:id` | CRUD услуг        |
| Transfers  | `GET /api/transfers`                                     | Направления трансфера                         |
| Messages   | `GET /api/messages?houseId=`                             | Сообщения чата домика                         |
|            | `POST /api/messages`, `POST /api/messages/:id/read`      | Отправить / отметить прочитанным              |
| Push       | `GET /api/push/vapid-key`, `GET /api/push/stats`         | VAPID-ключ и статистика                      |
|            | `POST/DELETE /api/push/subscribe`                        | Подписка/отписка браузера                     |
| Catalog    | `GET /api/catalog/:catalogId`                            | Информация о версиях PDF-каталога             |
|            | `GET /api/catalog/:catalogId/pdf`                        | Файл текущей активной версии                 |
|            | `POST /api/catalog/:catalogId/upload`                    | Загрузить новую версию                        |
|            | `POST /api/catalog/:catalogId/switch`                    | Переключить активную версию                   |
| Roles      | `GET/POST /api/roles`, `POST/DELETE /api/roles/:id`      | CRUD ролей                                    |
| Users      | `GET/POST /api/users`, `POST/DELETE /api/users/:id`      | CRUD пользователей админки                    |
| Info       | `GET /api/info`, `PUT /api/info`                         | Информация об отеле (алиас — `/api/settings`) |

### WebSocket (Socket.IO)

Путь `/socket.io`, аутентификация — при handshake:
- `{ role: 'admin', token }` — проверка JWT, подключение в комнату `admins`;
- `{ houseId }` — проверка существования домика, подключение в комнату `house:<id>`.

Серверные события:

| Событие                     | Получатели                  | Значение                                        |
| --------------------------- | --------------------------- | ----------------------------------------------- |
| `server:connection:status`  | клиенту                     | подтверждение соединения                        |
| `server:info:updated`       | админы + домики             | обновилась информация об отеле                  |
| `server:menu:updated`       | админы + домики             | обновилось меню                                 |
| `server:services:updated`   | админы + домики             | обновился каталог услуг                         |
| `server:message:new`        | домик + админы              | новое сообщение чата                            |
| `server:house:updated`      | админы                      | изменился домик                                 |
| `server:session:updated`    | конкретный домик            | обновилась сессия гостя                         |
| `server:ticket:created`     | админы                      | создана заявка                                  |
| `server:ticket:updated`     | админы                      | обновлена заявка                                |

---

## Локальная разработка

**1. Бэкенд**

```bash
cd glamping-backend
npm install
cp .env.example .env            # заполнить JWT_SECRET, при желании VAPID/Sentry
docker compose up -d            # PostgreSQL + pgAdmin
npm run prisma:generate
npx prisma migrate dev
npm run prisma:seed             # демо-данные
npm run start:dev               # API на http://localhost:3000/api
```

**2. Фронтенд**

```bash
cd glamping-frontend
npm install                    # npm workspaces
npm run dev                     # guest :5173 + admin :5174
```

Vite-прокси уже настроен: `/api` и `/socket.io` → `http://localhost:3000`. Переменные окружения фронта: `VITE_API_BASE_URL`, `VITE_WS_URL` (по умолчанию — same-origin).

**Проверка:** Swagger — `http://localhost:3000/api/docs`, гостевой экран — `http://localhost:5173`, админка — `http://localhost:5174/admin`.

---

## Конфигурация (переменные окружения бэкенда)

Все переменные описаны в `glamping-backend/.env.example` и валидируются Joi-схемой при старте. Ключевые:

| Переменная               | Описание                                                       |
| ------------------------ | -------------------------------------------------------------- |
| `DATABASE_URL`           | строка подключения PostgreSQL, обязательная                    |
| `JWT_SECRET`             | секрет подписи токенов, обязательная (сгенерировать: `openssl rand -hex 32`) |
| `JWT_EXPIRES_IN`         | срок жизни access-токена, по умолчанию `15m`                   |
| `REFRESH_EXPIRES_IN`     | срок жизни refresh-токена, по умолчанию `7d`                   |
| `COOKIE_SECURE`          | `true` при HTTPS (продакшн), `false` для http на LAN/dev       |
| `MAX_SESSIONS_PER_USER`  | лимит активных сессий на пользователя, `0` — без лимита        |
| `PORT`                   | порт API, по умолчанию `3000`                                  |
| `FRONTEND_URL`           | разрешённые CORS-origin'ы через запятую                        |
| `VAPID_PUBLIC_KEY` / `VAPID_PRIVATE_KEY` / `VAPID_SUBJECT` | ключи Web Push (сгенерировать: `npx web-push generate-vapid-keys`) |
| `SENTRY_DSN`             | DSN Sentry (опционально, включается при заполнении)            |

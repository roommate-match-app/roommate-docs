# Backend: текущее состояние и план работ

Документ описывает актуальное состояние репозитория `roommate-backend`, реализованные задачи и направления развития.

Роли (см. `README.md`):
* **[Шейко Артём]** — Backend-разработчик / Тимлид / **Database Engineer**.
* **[Чепур Алексей]** — DevOps / Backend-разработчик / Frontend-разработчик.

> Задачи Database Engineer выделены в [db-engineer-tasks.md](db-engineer-tasks.md).

## 1. Текущее состояние

| Компонент | Состояние |
| :--- | :--- |
| `app/main.py` | FastAPI-приложение, подключение роутеров, CORS, rate limit, обработчики ошибок, `/health`, `/health/db` |
| `app/core/config.py` | `pydantic-settings`, обязательные `DATABASE_URL` и `SECRET_KEY`, CORS, лимиты, загрузки |
| `app/core/security.py` | bcrypt, JWT access/refresh |
| `app/core/middleware.py` | `X-Request-ID`, логирование, rate limit |
| `app/core/validation_errors.py` | Локализация ошибок Pydantic/FastAPI на русский |
| `app/db/models/` | 20 ORM-моделей SQLAlchemy 2.0 |
| `app/db/schemas/` | Pydantic-DTO по разделам API |
| `app/db/database.py` | engine, `SessionLocal`, `Base`, `get_db` |
| `app/api/routers/` | Роутеры auth, profiles, browse, likes, chats, announcements, reviews, notifications, favorites, complaints, uploads, admin |
| `app/services/` | matching, notifications, chat (совпадение+чат), media (удаление файлов) |
| `migrations/` | Alembic: `0001_initial`, `0002_announcement_fields`, `0003_remove_announcement_free` |
| `tests/` | 31 pytest-тест (SQLite, без внешней БД) |
| `scripts/deploy.sh` | Деплой обоих репозиториев на VPS |
| `.github/workflows/ci.yml` | Линт, тесты, проверка миграций на PostgreSQL, деплой |
| `openapi.json` | Экспортированная OpenAPI-схема |

## 2. Реализованные возможности API

### Аутентификация и пользователи
* `POST /api/auth/register`, `/login`, `/refresh`; `GET /api/auth/me`.
* JWT access + refresh, bcrypt-хеширование, роли `user`/`admin`, блокировка.

### Анкета и предпочтения
* `GET/POST/PUT /api/profiles/me`, `GET/PUT /api/profiles/me/preferences`.
* `GET /api/profiles/{user_id}`, `POST /api/profiles/{user_id}/view`.
* Поля анкеты: `first_name`, `age`, `gender`, `city`, `district` (необязателен), `metro_station`, `bio`, `photo_url`, `hobbies`, `bad_habits`.
* Фамилия удалена; `minutes_to_metro` остаётся nullable-полем для совместимости и не используется в UI.
* Профиль и предпочтения доступны только авторизованным пользователям.

### Подбор и совпадения
* `GET /api/candidates` — фильтры по городу, району, метро, полу, возрасту, минимальной совместимости; пагинация; сортировка по совместимости.
* `POST/DELETE /api/likes/{user_id}`, `GET /api/likes/sent`, `/received`.
* `GET /api/matches`, `GET /api/matches/{match_id}`.
* Взаимный лайк создаёт `match` и `chat`; уведомления содержат `chat_id`.

### Чаты и уведомления
* `GET /api/chats`, `GET /api/chats/unread-count`, `GET/POST /api/chats/{chat_id}/messages`, `POST /api/chats/{chat_id}/read`.
* WebSocket: `/api/chats/ws/{chat_id}?token=...`.
* `GET /api/notifications`, `/unread-count`, `POST /read-all`, `POST /{id}/read`.
* Уведомления типов `like`, `match`, `message`, `application`, `review`; поле `chat_id` ссылается на чат.

### Объявления и заявки
* `POST /api/announcements`, `GET /api/announcements` (фильтры: `city`, `district`, `metro_station`, `max_price`, `rental_type`; скрытые исключены).
* `GET /api/announcements/mine` — все объявления текущего пользователя, включая скрытые.
* `GET/PUT/DELETE /api/announcements/{id}` — владелец может редактировать, скрывать (`hidden`) и удалять.
* Фотографии: до 10, `is_main`, `position`; при удалении объявления файлы удаляются из `UPLOAD_DIR`.
* `rental_type`: `room` / `apartment`; `total_rooms >= 0` (0 — студия); `title`, `hidden`, `rules.pets_allowed`.
* `applications_count` возвращается в `AnnouncementOut`.
* `POST /api/announcements/{id}/applications` — создаёт заявку, чат и стартовое сообщение владельцу; уведомление владельца содержит `chat_id`.
* `GET /api/announcements/{id}/applications`, `GET /api/applications/me`, `PATCH /api/applications/{id}`.

### Отзывы, избранное, жалобы, загрузки, администрирование
* `POST /api/reviews`, `GET /api/users/{id}/reviews`, `GET /api/users/{id}/rating`.
* `GET/POST /api/favorites`, `DELETE /api/favorites/{id}`.
* `POST/GET /api/complaints`, `GET /api/complaints/me`.
* `POST /api/uploads`, раздача `/media`.
* `/api/admin/users` (поиск, блок/разблок), `/api/admin/complaints` (список, изменение статуса), `/api/admin/announcements` (список, удаление с очисткой фото).

## 3. Качество и инфраструктура

* Все ошибки валидации и HTTP-ошибки локализованы на русский.
* Тесты: 31 pytest-тест, включая сквозной сценарий UC-1 — UC-10, заявки с авточатом, объявления (фото, скрытие, удаление файлов, rental_type, студия), ошибки API.
* CI: `ruff`, `pytest`, применение миграций на PostgreSQL 16.
* CD: после успешных проверок GitHub Actions подключается к VPS и запускает `scripts/deploy.sh`.
* Секреты и настройки хранятся в `.env` на сервере; в репозитории только `.env.example`.

## 4. Направления развития

* Отдельная административная панель (сейчас модерация через Swagger/API).
* Более детальное покрытие тестами граничных случаев и фронтенда.
* Индексы под активные фильтры и рост данных.
* Автоматические резервные копии БД и медиа.
* Интеграция внешних источников жилья только через официальные API/фиды.

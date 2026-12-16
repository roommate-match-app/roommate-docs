# Задачи Database Engineer

Документ описывает зону ответственности Database Engineer ([Шейко Артём]) и текущее состояние слоя данных в `roommate-backend`.

Общий план backend-команды: [backend-plan.md](backend-plan.md).

## 1. Зона ответственности

* Схема базы данных PostgreSQL 16: таблицы, связи, внешние ключи, ограничения.
* SQLAlchemy-модели и их соответствие схеме.
* Миграции Alembic.
* Ограничения целостности и производительность выборок.
* Подготовка БД к локальному запуску, тестам и деплою.

## 2. Текущее состояние

| Артефакт | Состояние |
| :--- | :--- |
| `app/db/models/models.py` | ✅ 20 ORM-моделей (SQLAlchemy 2.0) |
| `app/db/database.py` | ✅ engine, `SessionLocal`, `Base`, `get_db` |
| `app/db/schemas/` | ✅ Pydantic-DTO, включая поля объявлений и уведомлений |
| `app/db/DB.sql` | ✅ справочный DDL, соответствует актуальной схеме |
| `alembic.ini`, `migrations/` | ✅ Alembic настроен, `env.py` использует `settings.DATABASE_URL` |
| `migrations/versions/0001_initial.py` | ✅ начальная схема (20 таблиц) |
| `migrations/versions/0002_announcement_fields.py` | ✅ `title`, `rental_type`, `hidden`, `total_rooms >= 0` |
| `migrations/versions/0003_remove_announcement_free.py` | ✅ удалено устаревшее поле `free` |
| `app/db/seed.sql`, `seed_demo.sql` | ❌ удалены из репозитория; данные создаются через интерфейс |
| `tests/` | ✅ 31 тест на SQLite, миграции проверяются на PostgreSQL в CI |

## 3. Актуальная схема (20 таблиц)

`users`, `profiles`, `hobbies`, `bad_habits`, `preferences`, `likes`, `matches`, `chats`, `messages`, `announcements`, `announcement_rules`, `addresses`, `announcement_amenities`, `announcement_photos`, `applications`, `notifications`, `favorites`, `views`, `complaints`, `reviews`.

### Ключевые ограничения и изменения

* `profiles`: `first_name` без `last_name`; `age` 18–99; `gender` `male`/`female`; `district` может быть пустой строкой; `minutes_to_metro` nullable и не используется в UI.
* `announcements`:
  * `rental_type` с CHECK `IN ('room', 'apartment')`;
  * `total_rooms` с CHECK `>= 0` (0 — студия);
  * `room_price >= 0`, `area > 0`;
  * `title`, `hidden` (по умолчанию `FALSE`);
  * поле `free` удалено.
* `addresses`: `district` может быть пустой строкой, `announcement_id` уникален.
* `announcement_photos`: до 10 фотографий на объявление (валидация в API), `is_main`, `position >= 0`.
* `applications`: статус `pending`/`accepted`/`rejected`, уникальная пара `(announcement_id, applicant_id)`.
* `notifications`: `chat_id` nullable, FK на `chats` с `ON DELETE SET NULL`.
* `likes`: уникальная пара `(from_user_id, to_user_id)`, запрет лайка себе.
* `matches`: `user1_id < user2_id`, уникальная пара.
* `chats`: `match_id` уникален (1:1).
* `reviews`: рейтинг 1–5, уникальная пара `(reviewer_id, reviewed_user_id)`.
* `favorites` и `views`: полиморфная связь `target_type` (`profile`/`announcement`) + `target_id`.

## 4. Выполненные задачи

| ID | Задача | Статус |
| :--- | :--- | :--- |
| **DB-1** | Исправление пакета и связки «модели ↔ движок» | ✅ выполнено |
| **DB-2** | Согласование `DB.sql` и ORM, устранение дублей ограничений | ✅ выполнено |
| **DB-3** | Alembic и baseline-миграция | ✅ выполнено (единая чистая `0001_initial`) |
| **DB-4** | Демо-данные `seed.sql` | ✅ выполнено ранее, затем удалено из репозитория для чистоты |
| **DB-5** | Расширение схемы до 20 сущностей | ✅ выполнено |
| **DB-6** | Ограничения и уникальность под мэтчинг/лайки/заявки | ✅ выполнено |
| **DB-7** | Инфраструктура БД и гигиена репозитория | ✅ выполнено |

## 5. Направления развития

* Добавить индексы под активные фильтры (`rental_type`, `hidden`, `city`, `metro_station`, `created_at`) по мере роста данных.
* Настроить автоматические резервные копии PostgreSQL.
* При необходимости — миграции для новых полей карты/геокодирования.
* Поддерживать единый источник истины: ORM → Alembic → справочный `DB.sql`.

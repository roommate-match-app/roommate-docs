# Задачи Database Engineer

Документ выделяет зону ответственности Database Engineer ([Шейко Артём]) отдельно от остальных
backend-задач и описывает его текущие задачи на основе фактического состояния репозитория
`roommate-backend`.

Общий план backend-команды: [backend-plan.md](backend-plan.md).

> **Статус реализации:** задачи DB-1..DB-7 выполнены в репозитории `roommate-backend`
> (пакет исправлен, `app/db/database.py` создан, схемы согласованы, Alembic инициализирован
> с baseline-миграцией, `seed.sql` наполнен, схема расширена до 20 сущностей).

---

## 1. Зона ответственности

* Схема базы данных (PostgreSQL 16): таблицы, связи, внешние ключи, ограничения.
* SQLAlchemy-модели и их соответствие SQL-схеме.
* Миграции Alembic (baseline + последующие изменения).
* Индексы и производительность выборок (фильтрация, мэтчинг).
* Seed-данные для локальной разработки и демонстрации.

---

## 2. Текущее состояние (файлы зоны ответственности)

| Файл | Состояние |
| :--- | :--- |
| `app/db/DB.sql` | ✅ сырой DDL, 13 таблиц |
| `app/db/sсhemas/models.py` | ⚠️ ORM-модели есть, но импорт `app.db.database` не разрешается |
| `app/db/seed.sql` | ❌ пустой (0 байт) |
| `app/db/database.py` | ❌ отсутствует |
| `app/db/__init__.py` | ❌ отсутствует |
| Alembic (`alembic.ini`, `migrations/`) | ❌ отсутствует |

---

## 3. Текущие задачи

### DB-1 — Починить пакет и связку «модели ↔ движок» (блокер)

* Создать `app/db/database.py`: `engine = create_engine(settings.DATABASE_URL)`,
  `SessionLocal = sessionmaker(...)`, `Base` (`DeclarativeBase` в стиле SQLAlchemy 2.0), `get_db()`.
* Создать пустые `__init__.py` в `app/`, `app/core/`, `app/db/`, `app/db/schemas/`.
* Исправить имя папки `sсhemas` (кириллическая «с») → `schemas` (латиница).
* Развести ORM-модели (`app/db/models/`) и Pydantic-DTO (`app/db/schemas/`).

**Критерий приёмки:** `python -c "from app.db.models import User; print(User.__tablename__)"` выполняется без ошибок.

### DB-2 — Свести `DB.sql` и ORM к единому источнику истины

* Выбрать источник истины (рекомендуется ORM + Alembic), `DB.sql` сделать bootstrap-скриптом.
* Устранить расхождения по `UNIQUE`, `ON DELETE`, `server_default` и именам CHECK-констрейнтов.
* Исправить дубль имени `check_noise_pref` в `models.py` (`BadHabits` и `Preferences`).

**Критерий приёмки:** метаданные моделей соответствуют `DB.sql` (или `DB.sql` перегенерирован из моделей).

### DB-3 — Alembic и baseline-миграция (deliverable Фазы 1)

* Добавить `alembic` в `requirements.txt`, выполнить `alembic init`.
* Настроить `env.py` под `Base.metadata` и `settings.DATABASE_URL`.
* Сгенерировать baseline-миграцию на текущие 13 таблиц.

**Критерий приёмки:** `alembic upgrade head` на чистой БД создаёт всю схему.

### DB-4 — Наполнить `seed.sql` демонстрационными данными

* Профили, хобби, привычки, предпочтения.
* Связки `likes → matches → chats → messages`.
* `announcements` + `addresses` + `announcement_rules`; несколько `reviews`.

**Критерий приёмки:** фронтенд работает на реальных данных из БД вместо моков `localStorage`.

### DB-5 — Расширить схему до 20 сущностей из `entities-and-erd.md`

* Добавить отсутствующие сущности: анкета (`questionnaires`), `photos`, `housing`/`rooms`,
  `amenities`, `applications`, `notifications`, `complaints`, `views`, `favorites`
  (полиморфная связь `target_type` + `target_id`).
* Согласовать имена таблиц с `roadmap.md`; при изменении — обновить документацию.

**Критерий приёмки:** схема покрывает все 20 сущностей (или зафиксировано обоснованное объединение).

### DB-6 — Индексы и ограничения под мэтчинг и фильтрацию (Фаза 2.2)

* Индексы по `metro_station`, бюджету, `city`/`district`, привычкам.
* Составные индексы по `matches`, `messages(chat_id, sent_at)`.
* `GIN`/`pg_trgm` для поиска по `TEXT[]`-предпочтениям при необходимости.

**Критерий приёмки:** `EXPLAIN ANALYZE` ключевых выборок использует индексы.

### DB-7 — Инфраструктура БД и гигиена

* Проверить `docker-compose.yml` (PostgreSQL 16-alpine, том `postgres_data`).
* При необходимости подключить `DB.sql`/`seed.sql` как init-скрипты контейнера.
* Обновить `.env.example` и `README.md` при появлении Alembic.

**Критерий приёмки:** `docker compose up` поднимает БД, применимую миграциями.

---

## 4. Приоритеты

| Приоритет | Задачи | Обоснование |
| :--- | :--- | :--- |
| P0 (блокер) | DB-1, DB-2, DB-3 | Без них backend и миграции не запускаются |
| P1 | DB-4 | Нужно фронтенду для интеграции |
| P2 | DB-5, DB-6 | Расширение функциональности (Фаза 2) |
| P3 | DB-7 | Инфраструктурная гигиена |

# Сущности системы и ERD

## Обзор

В базе данных проекта 20 таблиц. Источник истины по схеме — ORM-модели `roommate-backend/app/db/models/models.py` и миграции Alembic. Файл `app/db/DB.sql` носит справочный характер.

## Таблицы

| Таблица | Назначение |
| :--- | :--- |
| `users` | Учётные записи: email, хеш пароля, роль (`user`/`admin`), блокировка, даты |
| `profiles` | Анкета: имя, возраст, пол, город, район, метро, фото, описание |
| `hobbies` | Интересы и хобби анкеты (14 булевых признаков) |
| `bad_habits` | Привычки: курение, животные, режим сна, шум, гости |
| `preferences` | Предпочтения к соседу: возраст, бюджет, город, район/метро, привычки |
| `likes` | Лайки «Мне подходит» (уникальная пара from → to) |
| `matches` | Взаимные совпадения (пара пользователей, `user1_id < user2_id`) |
| `chats` | Чаты, привязанные к совпадению (1:1) |
| `messages` | Сообщения чата, флаг прочтения |
| `announcements` | Объявления о сдаче жилья |
| `addresses` | Адрес объявления (город, улица, дом, район, метро) |
| `announcement_rules` | Правила проживания, включая `pets_allowed` |
| `announcement_amenities` | Удобства объявления |
| `announcement_photos` | Фотографии объявления (до 10) |
| `applications` | Заявки/отклики на объявления |
| `notifications` | Уведомления пользователя, ссылка на чат `chat_id` |
| `favorites` | Избранное: полиморфная связь на анкету или объявление |
| `views` | Просмотры анкет/объявлений (полиморфная связь) |
| `complaints` | Жалобы пользователей |
| `reviews` | Отзывы и рейтинг |

## Ключевые поля и связи

### Пользователи и анкеты

* `profiles.user_id → users.id` (1:1, каскадное удаление).
* Фамилия (`last_name`) в анкете не хранится — только `first_name`.
* `profiles.district` может быть пустой строкой; поле района необязательно.
* `profiles.minutes_to_metro` остаётся в схеме как nullable-поле для совместимости, но в интерфейсе анкеты не используется.
* `hobbies`, `bad_habits`, `preferences` связаны с `profiles` как 1:1.
* `preferences.budget_max` — бюджет пользователя; в интерфейсе анкеты вынесен в основную информацию.

### Лайки, совпадения и чаты

* `likes` имеет уникальное ограничение `(from_user_id, to_user_id)` и запрет лайка самого себя.
* `matches` хранит нормализованную пару пользователей; повторная пара запрещена уникальным ограничением.
* `chats.match_id → matches.id` (1:1).
* Чат создаётся:
  * при взаимном лайке;
  * при отклике на объявление (сразу, вместе со стартовым сообщением).
* `notifications.chat_id → chats.id` (`ON DELETE SET NULL`) позволяет открыть нужный чат из уведомления.

### Объявления

* `announcements.user_id → users.id`.
* `rental_type` — `'room'` или `'apartment'`; определяет тип сдаваемого объекта.
* `title` — пользовательский заголовок объявления.
* `hidden` — скрытие объявления владельцем: скрытые не попадают в общую ленту, но доступны в `/api/announcements/mine`.
* `room_price` — стоимость в месяц (комнаты или квартиры в зависимости от `rental_type`).
* `total_rooms`:
  * `0` — студия;
  * для квартиры — количество комнат;
  * для комнаты — количество свободных комнат.
* `area`, `move_in_date`, `description`, `created_at`.
* Поле `free` удалено миграцией `0003_remove_announcement_free`.
* `addresses.district` может быть пустым; `announcement_id` уникален (1:1).
* `announcement_photos` — до 10 фотографий, `is_main` и `position`.
* `applications` — заявки на подселение; статус `pending` / `accepted` / `rejected`.

### Полиморфные и служебные связи

* `favorites` и `views` используют `target_type` (`profile` / `announcement`) + `target_id`.
* `reviews` имеет уникальную пару `(reviewer_id, reviewed_user_id)` и рейтинг 1–5.
* `complaints` хранит жалобу с статусом `open` / `resolved` / `rejected`.
* `users.is_blocked` используется для запрета входа и скрытия анкет из подбора.

## ERD (актуальная схема)

```mermaid
erDiagram
    users ||--o| profiles : has
    users ||--o{ likes : sends
    users ||--o{ matches : participates
    users ||--o{ messages : sends
    users ||--o{ announcements : owns
    users ||--o{ notifications : receives
    users ||--o{ favorites : saves
    users ||--o{ views : views
    users ||--o{ complaints : complains
    users ||--o{ reviews : writes

    profiles ||--o| hobbies : has
    profiles ||--o| bad_habits : has
    profiles ||--o| preferences : has

    matches ||--o| chats : opens
    chats ||--o{ messages : contains
    chats ||--o{ notifications : referenced_by

    announcements ||--o| addresses : located_at
    announcements ||--o| announcement_rules : has
    announcements ||--o| announcement_amenities : has
    announcements ||--o{ announcement_photos : has
    announcements ||--o{ applications : receives

    users {
      uuid id PK
      string email
      string password_hash
      string role
      bool is_blocked
    }
    profiles {
      uuid id PK
      uuid user_id FK
      string first_name
      int age
      string gender
      string city
      string district
      string metro_station
      string bio
      string photo_url
    }
    preferences {
      uuid id PK
      uuid profile_id FK
      int age_min
      int age_max
      int budget_max
      string city_preference
      string_array district_preference
      string_array metro_preference
    }
    announcements {
      uuid id PK
      uuid user_id FK
      string title
      string rental_type
      bool hidden
      int room_price
      int total_rooms
      int area
      date move_in_date
      text description
    }
    announcement_photos {
      uuid id PK
      uuid announcement_id FK
      text url
      bool is_main
      int position
    }
    applications {
      uuid id PK
      uuid announcement_id FK
      uuid applicant_id FK
      text message
      string status
    }
    notifications {
      uuid id PK
      uuid user_id FK
      string type
      text body
      uuid chat_id FK
      bool is_read
    }
```

## Примечание об изображении ERD

Файл [assets/erd.png](assets/erd.png) — историческая иллюстрация концептуальной ERD. Актуальная схема соответствует таблицам и связям, описанным выше, и миграциям `0001_initial`, `0002_announcement_fields`, `0003_remove_announcement_free`.

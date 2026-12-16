# КакДостатьСоседа — Документация

Сервис поиска соседа для совместной аренды жилья. Приложение помогает найти подходящего человека для совместного проживания, обсудить детали в чате и подобрать жильё.

## Команда

* **[Шейко Артём]** — Backend-разработчик / **Тимлид** / **Database engineer**
* **[Чепур Алексей]** — DevOps / **Backend-разработчик** / Frontend-разработчик
* **[Губаревич Игорь]** — **Frontend-разработчик** / **UX/UI+Дизайнер**

[Ссылка на проект в Figma](https://www.figma.com/design/YmwdskpQePYcWLkfqDmh6W/gloss_lab?node-id=1681-249&t=CCXvYYjUyIQESRJr-1)

## Репозитории проекта

| Репозиторий | Назначение |
| :--- | :--- |
| [roommate-backend](https://github.com/roommate-match-app/roommate-backend) | FastAPI API, PostgreSQL, Alembic, Docker, тесты |
| [roommate-frontend](https://github.com/roommate-match-app/roommate-frontend) | React + TypeScript + Vite SPA |
| [roommate-docs](https://github.com/roommate-match-app/roommate-docs) | Проектная документация |

## Технологический стек

* **Backend:** Python 3.12, FastAPI, SQLAlchemy 2.0, Alembic, Pydantic v2, PyJWT, bcrypt
* **Frontend:** React 19, TypeScript, Vite, Leaflet + OpenStreetMap (карта), собственный CSS
* **База данных:** PostgreSQL 16
* **Инфраструктура:** Docker, Docker Compose, Nginx, GitHub Actions, VPS (Ubuntu)
* **Тестирование:** pytest (SQLite), ruff, ESLint, TypeScript, Vite build

## Демо-стенд

* Сайт: http://45.94.37.109
* Swagger API: http://45.94.37.109:8000/docs
* Health-check: http://45.94.37.109/health
* Проверка БД: http://45.94.37.109/health/db

> Демо-стенд работает по HTTP (без HTTPS), так как домен пока не подключён.

## Что уже реализовано

* Регистрация и вход по JWT (access + refresh), роли `user` и `admin`, блокировка пользователей.
* Анкета пользователя: имя, возраст, пол, город, необязательный район, метро, бюджет, описание, фото, интересы и бытовые привычки.
* Подбор соседей с расчётом совместимости, рабочими фильтрами, сортировкой и режимом карты.
* Лайки «Мне подходит» и взаимные совпадения с автоматическим созданием чата.
* Чат: REST + WebSocket, история сообщений, счётчики непрочитанного.
* Уведомления, в том числе переход из уведомления о заявке сразу в чат.
* Отзывы и рейтинг пользователей.
* Объявления о жилье:
  * типы «Сдаю комнату» / «Сдаю квартиру»;
  * до 10 фотографий, слайдер и полноэкранный просмотр;
  * «Студия» в количестве комнат;
  * необязательный район;
  * переключатель «Можно с животными»;
  * скрытие, редактирование и удаление своих объявлений с очисткой фотографий;
  * раздел «Мои объявления» с датой публикации и числом откликов;
  * публичные фильтры «Ищу комнату» / «Ищу квартиру».
* Заявки на подселение: при отклике автоматически создаётся чат и отправляется стартовое сообщение владельцу.
* Избранное: анкеты и объявления.
* Карта: люди и комнаты, приблизительное расположение по метро/городу.
* Обновлённый справочник метро Москвы и Санкт-Петербурга с цветами линий.
* Загрузка изображений `/api/uploads` и раздача `/media`.
* Администрирование через API: пользователи, жалобы, объявления.
* CI/CD: GitHub Actions запускает проверки и автоматически деплоит оба репозитория на VPS.

## Проектная документация

* [Концепция и функциональные требования](concept.md)
* [Варианты использования (Use Cases)](use-cases.md)
* [Сущности и ERD-диаграмма](entities-and-erd.md)
* [Roadmap проекта](roadmap.md)
* [План работ backend-команды](backend-plan.md)
* [Задачи Database Engineer](db-engineer-tasks.md)
* [ERD-диаграмма (историческая иллюстрация)](assets/erd.png)

## Быстрый запуск локально

Требуются Docker и Docker Compose, а также каталоги `roommate-backend` и `roommate-frontend` рядом друг с другом.

```bash
cd roommate-backend
cp .env.example .env   # заполнить SECRET_KEY, DATABASE_URL, POSTGRES_*
docker compose up -d --build
```

После запуска:

* сайт — http://localhost;
* Swagger — http://localhost:8000/docs.

## Проверки

```bash
# backend
cd roommate-backend
python -m ruff check .
python -m pytest -q

# frontend
cd roommate-frontend
npm run lint
npm run build
```

## Деплой

Деплой выполняется автоматически из GitHub Actions после push в `main`:

1. backend: `ruff`, `pytest`, проверка миграций на PostgreSQL;
2. frontend: `npm ci`, `eslint`, `vite build`;
3. SSH на VPS → `scripts/deploy.sh` → `git pull` обоих репозиториев → `docker compose up -d --build --wait` → проверка `/health`.

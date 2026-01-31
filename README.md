# LeafAuto Trust MVP

Платформа проверенных автомобилей с ручной модерацией, очередями и строгой логикой статусов.

## Стек

- Next.js (App Router)
- PostgreSQL + Prisma
- Resend (email)

## Быстрый старт

1. Скопировать переменные окружения:

```bash
cp .env.example .env
```

2. Запустить Postgres:

```bash
docker compose up -d
```

3. Применить схему:

```bash
npm run db:push
```

4. Запустить приложение:

```bash
npm run dev
```

## Env переменные

- `DATABASE_URL` — подключение к Postgres.
- `RESEND_API_KEY` — ключ Resend.
- `RESEND_FROM` — адрес отправителя.
- `JWT_SECRET` — секрет для JWT.
- `APP_URL` — базовый URL для ссылок в письмах.
- `CRON_SECRET` — защита cron‑эндпойнта.

## Cron для таймеров

Эндпойнт: `POST /api/cron/expire-confirmations`  
Заголовок: `x-cron-secret: <CRON_SECRET>`

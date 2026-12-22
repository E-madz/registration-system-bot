# Registration System Bot

A multi-messenger registration platform built with **Laravel 13** and **Vue 3**. Admins define programs and dynamic registration forms through a web dashboard, while users browse programs, complete step-by-step registrations, upload files, and edit answers directly inside **Telegram**, **Bale**, or **Rubika**.

## Key Features

- **Multi-Messenger Adapter Architecture:** A single platform-agnostic contract ([`MessengerAdapter`](backend/app/Contracts/MessengerAdapter.php)) with normalized DTOs (`IncomingUpdate`, `KeyboardButton`) powers Telegram, Bale, and Rubika without duplicating conversation logic.
- **Dynamic Program & Form Builder:** Manage programs (`draft`, `published`, `closed`, `canceled`, `archived`), optional media, capacity limits, registration windows, and custom ordered fields supporting 9 types: `text`, `textarea`, `number`, `email`, `phone`, `date`, `select`, `multiselect`, and `file`.
- **Stateful Conversation & Registration Flow:** Persists per-user conversation state in the database, supports back navigation, validation with Persian error messages, file download/storage to local disk, and optional **post-submission editing** of marked fields.
- **Asynchronous Notifications & Delivery Tracking:** Admin broadcasts and automatic registration-cancellation notifications are dispatched via Laravel queues (`SendNotificationDeliveryJob`) with per-user delivery status and automatic **bot-blocked detection** (cleared when the user messages the bot again).
- **User Moderation & Data Export:** Filterable bot user directory (platform, ban status, blocked status, search), ban/unban controls, registration cancellation with reason, and registration export endpoint.
- **Local Bot Simulator:** Built-in `php artisan bot:simulate` command to exercise and inspect the full conversation flow in the terminal without live webhooks or external network access.

## Architecture

```mermaid
flowchart LR
    TG["Telegram / Bale / Rubika"] -->|Webhook POST| WC["Webhook Controllers"]
    WC --> AF["MessengerAdapterFactory"]
    AF --> MA["Telegram / Bale / Rubika Adapters"]
    MA --> BCS["BotConversationService"]
    BCS --> RFS["RegistrationFlowService"]
    RFS --> DB[("MySQL / SQLite")]
    BCS --> DB

    SPA["Vue 3 Admin Panel"] -->|REST API + Sanctum| AC["Admin API Controllers"]
    AC --> DB
    AC --> NS["NotificationService"]
    NS -->|Dispatch| Q[("Database Queue")]
    Q --> JOB["SendNotificationDeliveryJob"]
    JOB --> AF
```

## Tech Stack

| Layer | Technologies |
| --- | --- |
| **Backend** | PHP 8.3+, Laravel 13, Laravel Sanctum, MySQL (SQLite for testing), Database Queue, PHPUnit 12 |
| **Frontend** | Vue 3 (`<script setup>`), Vite 8, Vue Router 5, Pinia 4, Axios |
| **Dev Tooling** | Bash webhook tunnel script (`scripts/dev-tunnel.sh`) using Pinggy SSH tunnels with auto-reconnect |

## Project Structure

```text
.
├── backend/                 # Laravel 13 API, webhook engine, queue jobs, tests
│   ├── app/
│   │   ├── Console/Commands/    # bot:simulate CLI command
│   │   ├── Contracts/           # MessengerAdapter interface
│   │   ├── DataTransferObjects/ # IncomingUpdate, KeyboardButton
│   │   ├── Http/Controllers/    # Admin API & messenger webhook controllers
│   │   ├── Jobs/                # SendNotificationDeliveryJob
│   │   ├── Models/              # Program, ProgramField, Registration, BotUser, Notification, ...
│   │   └── Services/            # Conversation, registration flow, notifications, messenger adapters
│   ├── database/migrations/     # Schema definitions
│   ├── routes/api.php           # Webhooks & Sanctum-protected admin endpoints
│   └── tests/                   # Feature & unit test suites
├── frontend/                # Vue 3 + Vite admin dashboard
├── scripts/
│   └── dev-tunnel.sh        # Shared Pinggy tunnel + automatic webhook registration
└── DEV_SETUP.md             # Detailed local dev checklist in Persian (incl. VPN/proxy setup)
```

## Quick Start

### 1. Backend

```bash
cd backend
composer install
cp .env.example .env
php artisan key:generate
# Configure DB_* and any messenger tokens/secrets you want to enable in .env
php artisan migrate
php artisan storage:link
php artisan db:seed        # Seeds test admin: test@example.com / password
php artisan serve
```

### 2. Queue Worker (Notifications)

In a separate terminal, start the queue worker so notification jobs and auto-cancellation alerts are sent:

```bash
cd backend
php artisan queue:work
```

### 3. Frontend (Admin Panel)

```bash
cd frontend
npm install
cp .env.example .env       # Default VITE_API_URL=http://localhost:8000/api
npm run dev                # http://localhost:5173
```

### 4. Local Webhook Tunnel (Optional)

To expose your local server and automatically register webhooks for all configured messengers in `backend/.env`:

```bash
./scripts/dev-tunnel.sh
```

The script opens a **Pinggy** SSH reverse tunnel (no extra npm packages required), registers Telegram, Bale, and both Rubika endpoints (`ReceiveUpdate` and `ReceiveInlineMessage`), handles Rubika `InvalidUrl` retries, and reconnects automatically when the free-tier tunnel expires.

> For a Persian step-by-step local setup guide including VPN/proxy troubleshooting, see [DEV_SETUP.md](./DEV_SETUP.md).

### 5. Simulate Without External Messengers

To review the full bot UX locally without tokens, webhooks, or internet access (`local`/`testing` only):

```bash
cd backend
php artisan bot:simulate
```

## Key Environment Variables (`backend/.env`)

| Variable | Purpose |
| --- | --- |
| `DB_*` | Database connection (default: MySQL, `registration_system_bot`) |
| `QUEUE_CONNECTION` | Set to `database` by default for queued notification delivery |
| `TELEGRAM_BOT_TOKEN` / `TELEGRAM_WEBHOOK_SECRET` | Telegram bot credentials and webhook path secret |
| `TELEGRAM_HTTP_PROXY` | Optional HTTP proxy URL (e.g. `http://127.0.0.1:12334`) applied to all Telegram API calls across web, queue worker, and artisan processes |
| `BALE_BOT_TOKEN` / `BALE_WEBHOOK_SECRET` | Bale bot credentials and webhook path secret |
| `RUBIKA_BOT_TOKEN` / `RUBIKA_WEBHOOK_SECRET` | Rubika bot credentials and webhook path secret |

## API Overview

### Public & Webhook Routes

| Method | Endpoint | Description |
| --- | --- | --- |
| `POST` | `/api/webhook/telegram/{secret}` | Telegram webhook receiver |
| `POST` | `/api/webhook/bale/{secret}` | Bale webhook receiver |
| `POST` | `/api/webhook/rubika/{secret}` | Rubika webhook receiver |
| `POST` | `/api/login` | Admin login (returns Sanctum token) |

### Protected Admin Routes (`auth:sanctum`)

| Group | Endpoints |
| --- | --- |
| **Auth & Dashboard** | `POST /api/logout`, `GET /api/me`, `GET /api/dashboard` |
| **Programs** | `apiResource /api/programs`, `PATCH /api/programs/{program}/status`, `POST/DELETE /api/programs/{program}/media` |
| **Dynamic Fields** | `GET/POST /api/programs/{program}/fields`, `POST .../reorder`, `PUT/DELETE .../{field}` |
| **Bot Users** | `GET /api/bot-users`, `PATCH /api/bot-users/{botUser}/ban`, `PATCH .../unban` |
| **Registrations** | `GET /api/programs/{program}/registrations`, `GET .../export`, `GET .../{registration}`, `PATCH .../{registration}/cancel` |
| **Notifications** | `GET/POST /api/notifications`, `GET /api/notifications/{notification}` |

## Testing

Run the automated PHPUnit test suite (feature and unit tests covering auth, program management, field locking, conversation browsing, full registration flow, post-submit editing, file upload/download, webhooks for all three messengers, bot blocking detection, user bans, notifications, and Telegram proxy configuration):

```bash
cd backend
php artisan test
```

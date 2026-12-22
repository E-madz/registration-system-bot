# Backend — Registration System Bot

Laravel 13 REST API and multi-messenger bot webhook engine powering the registration system.

See the [root README](../README.md) for the full project overview and architecture, or [DEV_SETUP.md](../DEV_SETUP.md) for local tunnel/VPN development setup (Persian).

## Tech Stack

- **PHP 8.3+** & **Laravel 13**
- **Laravel Sanctum** (token authentication for the admin API)
- **MySQL** (SQLite-compatible for tests/quick local runs)
- **Database Queue** (`QUEUE_CONNECTION=database`) for asynchronous notification delivery
- **PHPUnit 12** for feature and unit tests

## Setup

```bash
composer install
cp .env.example .env
php artisan key:generate
# Configure DB_* and messenger credentials (TELEGRAM_*, BALE_*, RUBIKA_*)
# Optional: set TELEGRAM_HTTP_PROXY if Telegram is unreachable directly
php artisan migrate
php artisan storage:link
php artisan db:seed   # creates test@example.com / password
```

## Running Locally

```bash
php artisan serve
php artisan queue:work   # required to dispatch notification jobs
```

To simulate a full bot conversation in the terminal without real messenger credentials or network access (`local`/`testing` only):

```bash
php artisan bot:simulate
```

## Key Structure

- `app/Contracts/MessengerAdapter.php` — Platform-agnostic contract implemented by all messengers
- `app/Services/Messengers/` — `TelegramAdapter`, `BaleAdapter`, `RubikaAdapter`, shared `AbstractTelegramCompatibleAdapter`, and `MessengerAdapterFactory`
- `app/Services/BotConversationService.php` — Incoming update routing, user tracking, moderation, and browsing
- `app/Services/RegistrationFlowService.php` — Step-by-step dynamic form collection, validation, file uploads, and post-submission editing
- `app/Services/NotificationService.php` & `app/Jobs/SendNotificationDeliveryJob.php` — Queued notification fan-out and delivery/block detection
- `routes/api.php` — Webhook endpoints and Sanctum-protected admin REST API

## Testing

```bash
php artisan test
```

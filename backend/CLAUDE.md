# Backend Agent Guidelines

This is the **Laravel 13** backend for **Registration System Bot**, a multi-messenger registration platform supporting **Telegram**, **Bale**, and **Rubika**, paired with a Vue 3 admin panel in `../frontend`.

See [`../README.md`](../README.md) for the full architecture and API overview, and [`README.md`](README.md) for backend setup details.

## Requirements & Key Commands

- **PHP 8.3+** (see `composer.json`), **Composer**, and **MySQL** (or SQLite for tests/quick local runs).
- Install dependencies: `composer install`
- Run migrations & storage symlink: `php artisan migrate && php artisan storage:link`
- Run test suite: `php artisan test`
- Code style (Laravel Pint): `./vendor/bin/pint`
- Queue worker (needed for notification delivery): `php artisan queue:work`
- Local bot simulator (`local`/`testing` only): `php artisan bot:simulate`

## Architecture Notes

- **Multi-messenger adapter pattern:** All platforms implement [`app/Contracts/MessengerAdapter.php`](app/Contracts/MessengerAdapter.php) and return/consume normalized DTOs in `app/DataTransferObjects/` (`IncomingUpdate`, `KeyboardButton`).
  - Telegram and Bale share `AbstractTelegramCompatibleAdapter`.
  - Rubika uses `RubikaAdapter` (both `ReceiveUpdate` for `chat_keypad` and `ReceiveInlineMessage` for `inline_keypad` must be handled).
  - Resolve adapters through `MessengerAdapterFactory`.
- **Conversation & registration logic:**
  - `BotConversationService` routes incoming updates, tracks `BotUser` records, enforces bans, clears `is_blocked` when a user messages again, and handles browsing.
  - `RegistrationFlowService` handles dynamic form collection, validation (Persian validation messages in `lang/fa/validation.php`), file uploads to the `public` disk, and post-submission editing for fields marked `is_editable_after_submit`.
- **Notifications & queues:** `NotificationService` dispatches `SendNotificationDeliveryJob` onto the configured queue (`QUEUE_CONNECTION=database` by default) and tracks per-user delivery status and bot-blocked detection.
- **API & auth:** All routes live in `routes/api.php`. Webhooks are secret-path POST endpoints (`/api/webhook/{platform}/{secret}`). Admin endpoints are protected by `auth:sanctum`.

## Environment & Testing Conventions

- Do **not** commit `.env` or real tokens/secrets. Use `backend/.env.example` as the template.
- For Telegram connectivity behind a proxy, use `TELEGRAM_HTTP_PROXY` in `.env` (consumed via `config('services.telegram.proxy')` in `TelegramAdapter`) instead of relying on shell-level proxy env vars.
- When changing backend behavior, add or update PHPUnit tests under `tests/Feature/` or `tests/Unit/` and run `php artisan test` to verify.

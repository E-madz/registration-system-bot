# Frontend — Admin Panel

Vue 3 single-page admin dashboard for managing programs, dynamic registration fields, bot users, registrations, and notifications.

See the [root README](../README.md) for the full project overview.

## Tech Stack

- **Vue 3** (`<script setup>` SFCs)
- **Vite 8**
- **Vue Router 5**
- **Pinia 4** (auth state)
- **Axios** (API client)

## Setup

```bash
npm install
cp .env.example .env
# Set VITE_API_URL (default: http://localhost:8000/api)
```

## Scripts

```bash
npm run dev      # start local Vite dev server (http://localhost:5173)
npm run build    # build production bundle
npm run preview  # preview production build locally
```

## Views

- `LoginView.vue` — Admin authentication
- `DashboardView.vue` — Overview metrics
- `ProgramsListView.vue` / `ProgramDetailView.vue` — Program CRUD, status, media upload, and dynamic field builder
- `RegistrationsListView.vue` / `RegistrationDetailView.vue` — Registration inspection, cancellation, and export
- `UsersListView.vue` — Bot user directory with filters and ban/unban controls
- `NotificationsListView.vue` / `NotificationDetailView.vue` — Broadcast/targeted notifications and delivery logs

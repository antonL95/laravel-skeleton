# Laravel React Starter Kit

A modern, full-stack Laravel application skeleton with a React/Inertia frontend, a Filament admin panel, passkey + two-factor authentication, payments, real-time features, an AI SDK, and a production-ready Docker setup.

## Overview

- **Backend**: Laravel 13 (PHP 8.5)
- **Frontend**: React 19 + TypeScript 6 + Inertia.js 3 (via the `@inertiajs/vite` plugin), bundled with Vite 8
- **Admin Panel**: Filament 5
- **Authentication**: Laravel Fortify (login, registration, password reset, email verification, two-factor TOTP, and **passkeys / WebAuthn**) plus Laravel Socialite (Google OAuth)
- **Payments**: Laravel Cashier 16 with Stripe
- **Real-time**: Laravel Reverb (WebSockets) with Laravel Echo
- **AI**: `laravel/ai` (the official Laravel AI SDK)
- **Monitoring**: Laravel Nightwatch
- **Styling**: Tailwind CSS 4
- **Type-safe routing**: Laravel Wayfinder
- **Server runtime**: Laravel Octane (FrankenPHP) with Inertia SSR
- **Testing**: Pest 4 (unit, feature, and browser tests)

## Authentication

Authentication is provided by Laravel Fortify and managed from the Settings → Security page:

- Email/password login, registration, password reset, and email verification
- Two-factor authentication (TOTP) with recovery codes
- **Passkeys (WebAuthn)**: register platform authenticators (Face ID, Touch ID, Windows Hello, security keys), sign in passwordlessly from the login page, and manage passkeys from settings
- Google OAuth via Laravel Socialite

## Environment Variables

### Stripe (Cashier)
- `STRIPE_KEY`, `STRIPE_SECRET`, `STRIPE_WEBHOOK_SECRET`
- `CASHIER_CURRENCY`, `CASHIER_CURRENCY_LOCALE`

### Storage (AWS S3 / DigitalOcean Spaces)
- `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, `AWS_DEFAULT_REGION`, `AWS_BUCKET`
- `DO_ACCESS_KEY_ID`, `DO_SECRET_ACCESS_KEY`, `DO_DEFAULT_REGION`, `DO_BUCKET`, `DO_ENDPOINT`

### Authentication
- `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET`, `GOOGLE_REDIRECT_URI`
- `PASSKEYS_USER_HANDLE_SECRET` (optional; defaults to the application key)

### Real-time (Reverb)
- `REVERB_APP_ID`, `REVERB_APP_KEY`, `REVERB_APP_SECRET`
- `REVERB_HOST`, `REVERB_PORT`, `REVERB_SCHEME`

### AI (laravel/ai)
- Provider keys as configured in `config/ai.php` (e.g. `OPENAI_API_KEY`)

### Monitoring (Nightwatch)
- `NIGHTWATCH_TOKEN`, `NIGHTWATCH_REQUEST_SAMPLE_RATE`

## Testing

The project uses **Pest 4**:

- **Unit tests**: `tests/Unit/`
- **Feature tests**: `tests/Feature/` (auth, settings, passkeys, dashboard, etc.)
- **Browser tests**: `tests/Browser/` (end-to-end via Playwright/Chromium)
- **Architecture tests**: `tests/Unit/ArchitecturalTest.php`

Unit, feature and browser tests run against PostgreSQL in the `pgsql` container, in the `laravel_test` database. Run them with `bin/dev test`; see Local development below.

## Project Structure

```
├── app/
│   ├── Actions/            # Single-purpose action classes (incl. Fortify actions)
│   ├── Data/               # Spatie LaravelData DTOs (#[TypeScript] -> App.Data.*)
│   ├── Filament/Admin/     # Filament admin panel resources
│   ├── Http/Controllers/   # Controllers (RESTful resource / single-action)
│   ├── Models/             # Eloquent models (User, Passkey, ...)
│   └── Providers/          # App, Fortify, Filament, TypeScriptTransformer providers
├── resources/
│   ├── js/
│   │   ├── components/      # React components (incl. shadcn/ui in components/ui)
│   │   ├── pages/           # Inertia pages
│   │   ├── layouts/         # Layouts (app, auth, settings)
│   │   ├── hooks/           # React hooks (use-translation, ...)
│   │   ├── wayfinder/       # Generated type-safe routes (@/wayfinder/*)
│   │   ├── types/           # Generated DTO/types
│   │   └── app.tsx          # Entry point (SSR handled by @inertiajs/vite)
│   └── css/app.css          # Tailwind CSS
├── .claude/rules/           # Path-scoped AI coding guidelines
├── tests/{Unit,Feature,Browser}/
├── docker-compose.yaml      # Production stack (Coolify/Traefik)
├── Dockerfile               # Multi-stage build (worker / web / ssr)
└── .github/workflows/       # CI (lint, build, types, arch, tests, browser shards)
```

## Docker

Multi-stage `Dockerfile` (PHP 8.5, FrankenPHP) builds three targets and `docker-compose.yaml` runs them:

- **app** (`web`): Octane + FrankenPHP behind Traefik
- **worker**: queue worker
- **scheduler**: `schedule:work`
- **ssr**: Inertia SSR server (`inertia:start-ssr --runtime=bun`, port 13714)
- **nightwatch-agent**: monitoring agent

## Key Features

- **Admin panel** (Filament 5): CRUD resources, settings (Spatie Laravel Settings), notifications
- **Frontend** (React + Inertia 3): SSR, type-safe routing (Wayfinder), shadcn/ui + Radix UI, dark/light mode, i18n via `useTranslation`
- **Payments** (Cashier): subscriptions, webhooks, multi-currency
- **Passkeys & 2FA** via Fortify

## Contributing

- Follow the conventions in `.claude/rules/`
- Format and lint with `composer lint` (Pint, Rector, oxlint, oxfmt)
- Make sure `composer test:types`, `composer test:arch` and `composer test` pass before committing

## Local development

### Standard setup

Requires PHP 8.5, Composer, Bun, and PostgreSQL 18.

1. Copy `.env.example` to `.env` and configure `APP_URL` and your PostgreSQL connection:
   ```bash
   cp .env.example .env
   ```
2. Install dependencies, generate an application key, run migrations, and start the dev servers:
   ```bash
   composer install
   bun install --frozen-lockfile
   php artisan key:generate
   php artisan migrate
   composer dev
   ```
3. Run `php artisan reverb:start` in a separate terminal if you need local WebSocket broadcasts.
4. Run the test suite with `composer test:unit` (and `composer test:browser` for Playwright browser tests).

### Isolated container workflow (optional)

If you prefer running PHP, Composer, Bun, and tests inside isolated Docker containers with zero host runtimes, this repository includes `compose.dev.yaml`, `docker/`, and `bin/dev`. That setup expects an external Docker reverse proxy and local CA network alongside Bitwarden Secrets Manager (`bws`) for optional external API secrets. You can adapt `compose.dev.yaml` and `bin/dev` to your own local Docker proxy or ignore them and use the standard setup above.

### Files the containers cannot change

The project is mounted read and write, because the containers install dependencies, format code and generate files. Files that run on the Mac outside Docker are mounted read only on top of it: `.git`, `.claude`, `.agents`, `.codex`, `.github`, `AGENTS.md`, `CLAUDE.md`, `.mcp.json`, `opencode.json`, `.idea`, `bin`, `docker`, `compose.dev.yaml`, `Dockerfile`, `docker-compose.yaml`. Package code running in a container can therefore not plant a git hook or change what `bin/dev` or Compose starts. A new file of that kind needs an entry in `x-project-volumes` in `compose.dev.yaml`, repeated in the services that list their volumes one by one.

Supply chain protection: `bunfig.toml` refuses npm versions younger than seven days, `trustedDependencies` lists the only packages allowed to run install scripts, and Composer's `policy` blocks packages with security advisories or a malware flag.

## License

This project is licensed under the MIT License.

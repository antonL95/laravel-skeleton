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
- Format and lint with `bin/dev composer lint` (Pint, Rector, oxlint, oxfmt)
- Make sure `bin/dev composer test:types`, `bin/dev composer test:arch` and `bin/dev test` pass before committing

## Local development

The local stack runs in Docker. No PHP, Composer, Bun or Node runs on the Mac: every install, build and test runs inside a container. The skeleton needs no secrets: the app key is generated, and storage, mail and Reverb are local services with fixed values. When an app adds real secrets, `bin/dev` reads them from Bitwarden Secrets Manager and hands them only to `php` and `queue`, and they never touch the disk.

### One time setup

1. Set up `antonL95/devstack` next to this checkout as its readme describes, including any setup your Docker runtime needs.
2. Copy `.env.example` to `.env`. It holds only non secret configuration. The first `bin/dev up` generates a local `APP_KEY` in it.
3. Install the dependencies and start the stack:
   ```bash
   bin/dev composer install
   bin/dev bun install
   bin/dev up
   bin/dev artisan migrate
   ```
   `bin/dev up` also starts devstack, which creates the local CA.
4. Run `bin/devstack trust` once in the devstack checkout, so the Mac trusts the local CA and resolves `*.test` names. Then open https://laravel-skeleton.test.

The stack serves the application at https://laravel-skeleton.test, Vite at https://vite.laravel-skeleton.test and Reverb at https://reverb.laravel-skeleton.test. The devstack router issues the certificates for these names from its local CA. The containers trust that CA through the `devstack-ca` volume mounted at `/etc/devstack`, and they resolve `*.test` through the devstack DNS, so the app broadcasts to its own Reverb server through the same https address the browser uses. Chromium in the `tools` container trusts the CA too, because the browser tests open the Reverb address.

Reverb runs in this stack, in the `reverb-server` container with local keys. The service is not named `reverb`, so that it does not take over the `reverb` network name of the shared devstack Reverb. Mail goes to the shared devstack Mailpit at https://mailpit.devstack.test. Files on the `digital_ocean` disk go to the shared devstack RustFS at https://s3.devstack.test, in a bucket named after the stack that anyone on this machine can read. `bin/dev up` starts both and creates the bucket. The last `bin/dev down` stops the shared devstack services too.

### Daily commands

| Command | What it does |
|---------|--------------|
| `bin/dev up` | Builds the images and starts the stack, with secrets from Bitwarden when the app lists any. The queue worker stays off |
| `bin/dev up --workers` | Also starts the queue worker. It can call outside services and paid APIs, so start it only when you need it |
| `bin/dev workers:stop` | Stops the queue worker |
| `bin/dev restart` | Recreates the running app containers (`php`, `queue`) with freshly fetched secrets when the app lists any |
| `bin/dev down` | Stops the stack and keeps the data volumes. Stacks never start on their own, so after a reboot run `bin/dev up` in the projects you work on |
| `bin/dev down --others` | Stops every other `bin/dev` stack on this machine, of any project, and leaves this one running |
| `bin/dev secrets:check` | Lists which of the expected secrets Bitwarden holds, by name only |
| `bin/dev logs [service]` | Follows the logs |
| `bin/dev compose ...` | Runs any `docker compose` command against this checkout's stack |
| `bin/dev artisan ...` | Runs Artisan in the `php` container |
| `bin/dev tinker` | Opens Tinker in the `php` container |
| `bin/dev shell` | Opens bash in the `php` container |
| `bin/dev test` | Runs `composer test:unit-local` in the `tools` container |
| `bin/dev composer ...` | Runs Composer in a one off `tools` container with a random throwaway `APP_KEY`, for example `bin/dev composer lint` |
| `bin/dev bun ...` | Runs Bun in a one off `bun` container, for example `bin/dev bun add <package>` |
| `bin/dev tools ...` | Runs a command in the `tools` container with a random throwaway `APP_KEY` |

Always go through `bin/dev`, including `bin/dev compose` instead of a plain `docker compose`. A plain `docker compose up` recreates the app containers without secrets, and only `bin/dev` checks that `.env` has not been changed to point Compose somewhere else.

Add a secret only when it works outside this machine, such as an API key. Give everything else a fixed local value in `compose.dev.yaml`.

1. Install the Bitwarden Secrets Manager CLI `bws` from the [Bitwarden SDK releases](https://github.com/bitwarden/sdk-sm/releases).
2. Store the machine account access token in the macOS Keychain, once per Mac (the command prompts for it): `security add-generic-password -a "$USER" -s bws-dev -w`.
3. Create `.dev.local` in the project root (it is gitignored) with the id of the Bitwarden project: `echo 'BWS_PROJECT_ID=<project id>' > .dev.local`.
4. Create the secret in Bitwarden. Use the plain name when several apps share it, such as `OPENAI_API_KEY`, and the `LARAVEL_SKELETON_` prefix when only this app uses it. The prefixed one wins when both exist.
5. Add its name without the prefix to `x-app-secrets` in `compose.dev.yaml` and run `bin/dev restart`.

### Worktrees

Every git worktree gets its own stack named after its folder, served at `https://laravel-skeleton-<folder>.test`, with Vite and Reverb at `vite.` and `reverb.` in front of that name. Inside a new worktree run `bin/dev worktree:init` (it copies `.env` with the worktree's URLs, without the app key, and `.dev.local` when there is one), then the install commands above. `bin/dev worktree:list` shows the stacks, `bin/dev worktree:remove <name> [--force]` deletes a worktree together with its containers and volumes (it keeps the branch and refuses uncommitted changes without `--force`), and `bin/dev worktree:prune` deletes stacks whose worktree was removed some other way.

### Files shared between projects and worktrees

The `tools` container uses the PHP tools image that devstack builds once for every project. The Playwright version it holds is set in `bin/dev` as `playwright_version` and has to match the `playwright` package. Composer and Bun keep their downloads in the `devstack-composer-cache` and `devstack-bun-cache` volumes, which every project uses. `bin/dev worktree:init` clones `vendor` from the main checkout, which takes almost no disk space on APFS.

`node_modules` is a volume named after the hash of `bun.lock`, so worktrees with the same lockfile share one copy. Only `bun-install` can write to it, one install at a time, and every other container mounts it read only. Vite keeps its cache in volumes of its own stack. `bin/dev up` installs what is missing. Adding or updating a package changes the lockfile and therefore fills a new volume, which leaves other worktrees alone. `bin/dev node-modules:prune` deletes the volumes no worktree uses.

### Files the containers cannot change

The project is mounted read and write, because the containers install dependencies, format code and generate files. Files that run on the Mac outside Docker are mounted read only on top of it: `.git`, `.claude`, `.agents`, `.codex`, `.github`, `AGENTS.md`, `CLAUDE.md`, `.mcp.json`, `opencode.json`, `.idea`, `bin`, `docker`, `compose.dev.yaml`, `Dockerfile`, `docker-compose.yaml`. Package code running in a container can therefore not plant a git hook or change what `bin/dev` or Compose starts. A new file of that kind needs an entry in `x-project-volumes` in `compose.dev.yaml`, repeated in the services that list their volumes one by one.

Supply chain protection: `bunfig.toml` refuses npm versions younger than seven days, `trustedDependencies` lists the only packages allowed to run install scripts, and Composer's `policy` blocks packages with security advisories or a malware flag.

## License

This project is licensed under the MIT License.

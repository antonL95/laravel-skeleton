# Laravel Skeleton

Installed package versions are in `composer.lock` and `package.json`.

## Rules

Detailed guidelines are in `.claude/rules/` - they load automatically based on file context:

| Rule | Scope |
|------|-------|
| `foundation.md` | Global conventions |
| `boost.md` | Laravel Boost MCP tools |
| `dev-environment.md` | Docker stack, `bin/dev` and the local URLs |
| `php.md` | PHP files (`**/*.php`) |
| `laravel.md` | Laravel patterns (`**/*.php`) |
| `octane.md` | Octane runtime constraints (`**/*.php`) |
| `pint.md` | Pint formatting (`**/*.php`) |
| `testing.md` | Tests (`tests/**/*.php`) |
| `frontend.md` | Frontend (`resources/js/**/*.{ts,tsx}`, `**/*.css`) |
| `filament.md` | Filament (`app/Filament/**/*.php`) |
| `ai-sdk.md` | Laravel AI SDK (`**/*.php`) |
| `browser-testing.md` | Browser tests (`tests/Browser/**/*.php`, `resources/js/**/*.{ts,tsx}`) |

Comment restrictions live with the language they apply to: `php.md` for PHP, Blade, and PHPDoc; `frontend.md` for TS, TSX, and CSS.

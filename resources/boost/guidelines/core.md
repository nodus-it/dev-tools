# Nodus standard

Shipped by `nodus-it/dev-tools`; Laravel Boost merges it into the generated agent
guidelines. Change it here, never in a generated `CLAUDE.md`. Project-specific
exceptions belong in `.ai/guidelines/<project>-conventions.md`.

**Scope:** new projects follow every rule. In existing code the rules apply to
what you write or touch; do not refactor working code only to conform.

- **Runtime:** PHP and Laravel versions as pinned in `composer.json` (`require`)
  and the CI variable `PHP_VERSION`.
- **HTTP and external APIs → Saloon** (connector + request classes). No `Http::`,
  Guzzle or hand-rolled cURL clients.
- **Tests → Pest** (`pestphp/pest` + `pest-plugin-laravel`).
- **Admin and back-office UI → Filament.**
- **New DTOs → `spatie/laravel-data`.** No new hand-rolled DTO base classes;
  existing DTOs stay until their code is reworked anyway.
- **QA through `nodus-it/dev-tools`** (require-dev):
  - `composer qa:pint`: code style (central `pint.json`)
  - `composer qa:stan`: PHPStan/Larastan (thin `phpstan.neon` inheriting the central base)
  - `composer qa:test`: Pest
  - `composer qa`: all three in one run

  Do not add `laravel/pint` or `phpstan/phpstan` as require-dev duplicates;
  `larastan/larastan` stays in the project.
- **App structure:** business logic in `App\Services` (no parallel `Actions/`).
  `App\Integrations` is always top level (transport, Saloon). Segment vocabulary:
  `Models · Services · Http · Filament · Jobs · Console · Enums · Events ·
  Listeners · Policies · Notifications · Support · Providers`.
- **Architecture rules are Pest arch tests** (`Nodus\DevTools\Arch::baseline()`):
  no debug calls in `app/`, `declare(strict_types=1)`, namespace casing matches
  the path, HTTP clients only in `App\Integrations`.

After PHP changes run `vendor/bin/pint --dirty --format agent`; before a commit
`composer qa` must pass.

# AGENTS.md

This file gives guidance to coding agents that work in this repository.

The Symfony application is in `app/`. Read `app/AGENTS.md` for the Symfony conventions (configuration, tests, code,
writing). `app/AGENTS.md` is the default file that Symfony maintains, so don't edit it. Where `app/AGENTS.md` conflicts
with this file, this file wins. The main difference: this project runs in Docker, not with the Symfony CLI.

## Layout

- `app/`: the Symfony application (PHP, Twig, assets, tests, tool configuration). `composer.json` gives the versions.
- `docker/`: `Dockerfile` (multi-stage: `app` for production, `local` for development) and `docker-entrypoint.sh`.
- `compose.yaml`: the base Compose file.
- `compose.override.yaml`: local development. Adds PostgreSQL, mounts `./app` as a volume and runs a Sass watcher
  (`styles` service).
- `compose.remote.yaml`: builds the production `app` stage.
- `.env.dist`: Docker Compose variables (ports, local user and group IDs, `XDEBUG_MODE`). Copy it to `.env` in the
  project root to override them. This root `.env` is not Symfony's `app/.env`.
- `fly.toml`: deployment to Fly.io.
- `.github/workflows/`: CI.

Stack: PHP 8.5+ on FrankenPHP (worker mode), Symfony 8.2, Doctrine ORM 3, PostgreSQL 18, AssetMapper,
symfonycasts/sass-bundle, Stimulus and Turbo.

## Running the app

```shell
docker compose up --build --wait            # app, database and Sass watcher; https://localhost
XDEBUG_MODE=debug docker compose up --build --wait   # with Xdebug step debugging
```

- `./app` is mounted into the container, so changes to PHP, Twig and assets are live without a rebuild.
- In dev, FrankenPHP worker mode restarts the workers when `php`, `yaml`, `twig`, `env` or `scss` files change.
- Rebuild (`--build`) after a change to `docker/`, the Compose files or the root `.env`.
- On start, the dev entrypoint runs `composer install` and `doctrine:migrations:migrate`. The prod entrypoint runs
  `sass:build` and `asset-map:compile`.
- The container runs as `www-data`, mapped to the local user and group IDs, so files created in the container belong
  to the host user. Don't run commands as root.
- Logs: `app/var/log/dev.log` on the host. The profiler is at https://localhost/_profiler.

## Running commands

Run all PHP, Composer and console commands in the `app` container. Translate the commands of `app/AGENTS.md`:

| `app/AGENTS.md`          | This project                                  |
|--------------------------|-----------------------------------------------|
| `symfony console <cmd>`  | `docker compose exec app bin/console <cmd>`   |
| `php bin/phpunit`        | `docker compose exec app composer test`       |
| `composer <cmd>`         | `docker compose exec app composer <cmd>`      |
| `symfony serve -d`       | `docker compose up --build --wait`            |

`DATABASE_URL` is set by `compose.override.yaml`, so console commands in the container reach the database.

## Quality checks

```shell
composer code-quality          # all of the below: Rector, PHP-CS-Fixer, PHPStan, PHPUnit
composer test                  # dump-autoload (strict PSR) + PHPUnit, no coverage
composer test -- --filter Name # one test; arguments after -- go to PHPUnit
composer lint                  # PHP-CS-Fixer, fixes in place
composer lint:dry-run
composer phpstan               # level 8
composer rector                # applies Rector rules
composer rector:dry-run
```

- PHPStan: level 8, bleeding edge, with the Symfony, Doctrine and deprecation-rules extensions.
- PHP-CS-Fixer: `@Symfony` ruleset, no Yoda comparisons, single-line PHPDocs, one space around `.`.
- Rector: PHP 8.5 set, PHPUnit sets based on the installed version, type declarations.
- PHPUnit fails on deprecations, notices and warnings.
- Caches are in `app/var/` (`phpstan`, `rector`, `phpunit`).

CI (`.github/workflows/code-quality.yaml`) runs on every pull request and on `main`: Rector dry-run, PHP-CS-Fixer
dry-run, PHPStan and PHPUnit. CI uses PHP 8.5. The Docker image uses PHP 8.6. CI stays on 8.5 until PHP-CS-Fixer
supports 8.6, so code must run on both versions.

## Deployment

Fly.io builds the `app` stage of `docker/Dockerfile`. The release command runs `doctrine:migrations:migrate` before
each deploy, so a migration must work on the production database.

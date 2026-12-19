---
title: Welcome
description: bulletinbored — minimal, extensible forum software with zero dependencies.
---
# Welcome to bulletinbored

**bulletinbored** is minimal, extensible forum software with zero dependencies. Upload files and run — no Composer, no Docker, no deployment needed.

## Why bulletinbored?

- ⚡ **Zero Dependencies** — No Composer, no Docker, no Node.js. Just PHP 8.1+ with PDO. Upload the files and you're live.
- 🗄️ **SQLite & MySQL** — Choose your database. SQLite works out of the box; MySQL is supported via `config.json`.
- 🔌 **Plugin System** — Extend functionality with plugins. Hooks, custom routes, middleware, dependencies, and settings API.
- 🎨 **Theme System** — Themes work like plugins: create a folder with a `style.css` and change the forum's look.
- 🔗 **SEO-Friendly URLs** — Clean URLs like `/thread/1-slug` and `/category/2-name` via rewrite rules.
- 🛡️ **User Management** — Registration, profiles with avatars, roles, moderation, and notifications built in. Private messaging is available through plugins.
- 🔐 **Centralized Authorization** — Role-based permissions with `AuthZ`, ownership-aware checks, and `can:*` middleware. No `is_admin()` bypasses.
- 👁️ **Core Content Visibility** — `public`, `followers` and `private` thread/profile visibility enforced by the core for listings, search, profiles, thread views and downloads, with default-deny when no plugin supplies the follow graph.
- 🌐 **Localization** — Multilingual support via JSON translation files (EN ships with the core; add more under `lang/`).
- 🔄 **Auto Updates** — Update Manager with preflight checks, verified release downloads (SHA-256), maintenance mode, backup/restore, database backup and GitHub Releases integration.
- 🖥️ **Admin Panel** — Full dashboard: categories, users, moderation, settings, plugins, themes, catalog, updates.
- 🔐 **Two-Factor Authentication** — Optional TOTP 2FA with authenticator apps, plus session versioning and hardened login throttling.
- 📦 **Local Assets** — Bootstrap, Font Awesome and fonts ship with the core; no external CSS/font CDN is required.
- 🧪 **Zero-dependency Testing** — 509 registered tests (about 2,100 assertions) covering auth, content, migrations, plugins, renderer, updates, email queue, 2FA and security.

## Repository

- Core: https://github.com/bulletinbored/bulletinbored-core
- Plugins/Themes catalog: https://github.com/bulletinbored/bulletinbored-core/blob/master/data/catalog.json

## Quick Start

1. Upload all files to a PHP-enabled web server (PHP 8.1+, PDO/SQLite or PDO/MySQL extension)
2. Ensure Apache `mod_rewrite` is enabled (for SEO-friendly URLs)
3. Ensure the `data/`, `uploads/`, `uploads/avatars/`, and `uploads/private/` directories are writable by the web server
4. Visit the site in your browser — the 3-step installer starts automatically

See [Installation](installation) for the full guide.

## Documentation

- [Architecture](architecture) — Understand the MVC structure, manager system, and directory layout.
- [API Reference](api-reference) — Public helpers, hooks, managers and core services for plugins/themes.
- [Route Map](routes) — Every HTTP route, handler, middleware and entrypoint.
- [Action Handlers](action-handlers) — Core request handlers, their modules and protections.
- [Configuration](configuration) — Database, email, themes, localization, and update server settings.
- [Rendering](rendering) — Micro template engine: escaping, components, slots, view composers.
- [CLI & Migrations](cli-migrations) — Zero-dependency CLI (`bb.php`), migration system, `doctor` diagnostics.
- [Plugin Development](plugins) — Create plugins with hooks, custom routes, CLI commands.
- [Theme Development](themes) — Build custom themes with a single `style.css` file.
- [Managers](managers) — PluginManager, ThemeManager, and UpdateManager in detail.
- [Localization](localization) — Add new languages and manage translation files.
- [Testing](testing) — Zero-dependency test suite, E2E flow tests.
- [Versioning](versioning) — Semantic versioning and release management.
- [Database](database) — Lightweight query builder (DbQuery), immutability, pagination.
- [Security Model](security) — Trust model, known risks, hardening options, trusted proxies.

## License

BSD Zero Clause — see [License](license).
---
title: Manual Installation
description: Configure config.json manually instead of using the web installer.
---
# Manual Installation

If you prefer to configure `config.json` yourself instead of using the web installer, copy `config-sample.json` to `config.json` and set your database and site settings manually. Once `config.json` is in place, visiting the site will initialize the database on first access.

See [Configuration](configuration) for the full list of options.

`config-sample.json` uses `data/database.sqlite` as a readable example, but the runtime does not resolve paths relative to the source file. Replace `db_path` (and the `*_manifest` paths) with real absolute paths for your server. The web installer does this for you: it resolves the default path to the actual server path and writes that value to `config.json`.

```json
// config.json
{
    "db_driver": "sqlite",
    "db_path": "/var/www/bulletinbored/data/database.sqlite",
    "site_name": "bulletinbored",
    "admin_user": "admin",
    "theme": "freshbored",
    "app_url": "https://forum.example.com",
    "base_path": "",
    "base_url": "",
    "telemetry": false
}
```

`app_url` is the canonical public address used to build password-reset and
verification links. If it is missing (and no legacy full-URL `base_url` is set),
those e-mails refuse to generate host-header-derived links. `base_path` is only
needed when the forum lives in a subdirectory. `telemetry` is opt-in and defaults
to disabled.

`admin_pass` is optional here. It is read only on the first request, when no admin user exists yet. If you omit it, a temporary password is generated and written to the PHP error log with a `CHANGE THIS IMMEDIATELY` note, so set a strong value or check the log before logging in. `config.json` is hardened to mode `0600` by the application after boot.
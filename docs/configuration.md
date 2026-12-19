---
title: Configuration
description: Database, email, themes, localization, and update server settings.
---
# Configuration

Edit `config.json` to customize your installation.

```json
{
    "db_driver": "sqlite",
    "db_path": "/var/www/bulletinbored/data/database.sqlite",
    "sqlite_busy_timeout": 60000,
    "db_host": "localhost",
    "db_name": "forum",
    "db_user": "root",
    "db_pass": "",

    "site_name": "bulletinbored",
    "admin_user": "admin",

    "mail_from": "noreply@yourdomain.com",
    "mail_from_name": "bulletinbored",
    "mail_method": "mail",

    "theme": "freshbored",

    "avatar_max_size": 2097152,
    "avatar_allowed_types": ["image/jpeg", "image/png", "image/gif", "image/webp"],

    "app_url": "https://forum.example.com",
    "base_url": "",
    "base_path": "",
    "nested_replies_limit": 30,
    "stats_cache_ttl": 120,
    "safe_mode": false,
    "force_https": true,
    "hsts_max_age": 31536000,
    "hsts_include_subdomains": false,
    "cookie_secure": true,
    "email_notifications": true,
    "version": "1.3.1",
    "plugin_manifest": "/var/www/bulletinbored/data/plugins.json",
    "theme_manifest": "/var/www/bulletinbored/data/themes.json",
    "update_manifest": "/var/www/bulletinbored/data/updates.json",
    "update_server": "https://github.com/bulletinbored/bulletinbored-core",
    "update_mirror": "https://extend.bulletinbored.net",
    "allow_prerelease_updates": false,
    "allow_catalog_only": true,
    "rate_limit_multiplier": 1,
    "trusted_proxies": ["127.0.0.1", "::1"],

    "install_id": "",
    "telemetry": false,
    "telemetry_url": "https://www.bulletinbored.net/heartbeat.php"
}
```

`db_path` and the `*_manifest` paths must be real absolute paths: the runtime does not expand `__DIR__`. The example above uses `/var/www/bulletinbored`; replace it with your installation path. When you use the web installer it resolves the database path for you and writes the server path to `config.json`.

## Version

The application reads `version` from `config.json` at boot. Do not edit it by hand: the installer and the updater write it from the `VERSION` file. See [Versioning](versioning) for how to manage releases.

`app_url` is the canonical public address (scheme + host + optional subdirectory) used for e-mail links such as password reset and verification. `base_path` is the URL path prefix when the forum is installed in a subdirectory; when omitted, `base_url`/`app_url` paths or `SCRIPT_NAME` are used. For backward compatibility a full-URL `base_url` is still accepted when `app_url` is empty. Password-reset and verification e-mails **refuse** to build links from `Host` headers when no canonical URL is configured.

## Database

SQLite requires no additional setup. The database file is created automatically at the path set in `db_path`.

`sqlite_busy_timeout` is the lock wait in milliseconds for concurrent SQLite writers (`lib/BbPdo.php`). The sample uses `60000` (60 seconds); lowering it makes writers fail earlier with "database is locked". When omitted, the PDO driver default applies.

### MySQL

To use MySQL, set:

```json
"db_driver": "mysql",
"db_host": "localhost",
"db_name": "forum",
"db_user": "root",
"db_pass": ""
```

The schema is migration-driven: `src/setup.php` runs pending migrations from `migrations/` on boot, and those migrations create the tables and seed defaults. See [CLI & Migrations](cli-migrations).

## Email

The forum uses PHP's `mail()` function by default. For SMTP support, set:

```json
"mail_method": "smtp",
"mail_host": "smtp.example.com",
"mail_port": 587,
"mail_username": "user@example.com",
"mail_password": "secret",
"mail_secure": "tls",
"mail_timeout": 10,
"mail_require_tls_for_auth": true
```

| Key | Default | Effect |
|---|---|---|
| `mail_secure` | `""` | Encryption for SMTP: empty, `tls` (STARTTLS), or `ssl`. |
| `mail_timeout` | `10` | Socket timeout in seconds (`src/Helpers/Mail.php`). |
| `mail_require_tls_for_auth` | `false` | When `true`, refuse to send SMTP credentials over an unencrypted connection. |

## Notifications and e-mail queue

Notification e-mails for replies and mentions are sent by default. Set:

```json
"email_notifications": false
```

to keep in-app notifications only (no e-mail). This does not affect
registration/verification or password-reset e-mails.

Outgoing notification/verification/reset e-mails are written to the
`email_queue` table. Every successful enqueue schedules post-response
processing automatically (startup requests are not left waiting for an
unrelated notification event), and a periodic opportunistic check runs at most
once per minute for leftovers. Workers claim rows atomically
(`pending` → `processing`) and re-check `available_at` in the claim UPDATE so
backoff cannot be raced, so concurrent requests cannot send the same email
twice; stale claims are recovered after 15 minutes, and stale workers that
already consumed the fifth attempt become failed with their body cleared
instead of remaining pending. Failed attempts use exponential backoff (30s, 60s,
120s, 240s) and stop after 5 attempts. Delivered messages are deleted immediately
(no password-reset/verification token remains in clear text), failed final
payloads have their body cleared, and non-pending rows are purged after
`email_queue_retention_days`. A `php bb.php email-queue [limit]` CLI command is
available for optional cron use; direct SMTP test messages still use
`send_email()` synchronously.

## Telemetry

bulletinbored can send an anonymous daily "heartbeat" so the project can count
**active installations**. It is **opt-in** (disabled unless explicitly enabled).
The installer offers an unchecked opt-in checkbox; upgraded installations
without a `telemetry` key stay disabled until an administrator enables it.

```json
"install_id": "f47ac10b-58cc-4372-a567-0e02b2c3d479",
"telemetry": true,
"telemetry_url": "https://www.bulletinbored.net/heartbeat.php"
```

| Key | Default | Effect |
|---|---|---|
| `install_id` | generated at install | Random UUID identifying the installation. Not derived from your domain, users or IP. |
| `telemetry` | `false` | Must be explicitly `true` (or `1`) to enable the heartbeat. Also switchable in **Admin → Settings → "Send anonymous statistics"**. |
| `telemetry_url` | bulletinbored collector | Collector endpoint. Change it only if you host your own collector. |

The payload contains only the `install_id`, core version, PHP version, database
driver, plugin/theme counts and the active language. **No IP address, domain,
user data, posts or content are ever sent.** The heartbeat is registered to run
after the response (via `register_shutdown_function()` and
`fastcgi_finish_request()` when available), at most once per day, with a short
timeout; every failure is ignored. See the [Security Model](security) for the
privacy rationale.

## HTTPS

`force_https` (default `true`) redirects plain-HTTP requests to HTTPS. Disable
it only on hosts without a valid certificate, or during local development:

```json
"force_https": false
```

`cookie_secure` (default `true`) marks the session cookie `Secure`; keep it on
for HTTPS deployments. Behind a reverse proxy that terminates TLS, forward
`X-Forwarded-Proto` (see [Installation](installation)).

`hsts_max_age` (default `31536000` seconds) controls the `Strict-Transport-Security`
max-age; set it to `0` to disable HSTS entirely. `hsts_include_subdomains`
(default `false`) is opt-in and applies HSTS to every subdomain, so enable it
only when all subdomains have valid certificates (`src/csp.php`).

`trusted_proxies` (default `["127.0.0.1", "::1"]`) lists the proxy addresses
whose `X-Forwarded-*` headers are trusted. Entries may be plain IPv4/IPv6
addresses or CIDR ranges (`src/TrustedProxies.php`). `X-Forwarded-For` is
resolved right-to-left: entries are trusted only while the address on their
right is a configured proxy, and the first untrusted address is used as the
client IP. Client-supplied entries further left cannot spoof the IP.
`X-Forwarded-Proto` accepts only exact `http`/`https` values, and malformed IP
or CIDR values are rejected.

## Theme

Set the active theme by folder name:

```json
"theme": "freshbored"
```

## Localization

Configure the default language and available languages:

```json
"default_lang": "en",
"available_langs": ["en", "it"]
```

## Settings saved from the admin panel

These keys are written to `config.json` by **Admin → Settings** (`src/actions/admin/settings.php`). They keep their fallback when missing:

| Key | Default when absent | Effect |
|---|---|---|
| `attachments_enabled` | off | Enables file attachments in the new-thread form. |
| `site_logo` | empty | URL or path of the header logo; also embedded in outgoing e-mail. |
| `site_favicon` | empty | URL or path of the favicon. |
| `notify_admin_email` | empty | Address that receives admin notification e-mails. |
| `app_url` | empty | Canonical public application URL; required for reset/verification e-mail links. |
| `base_path` | derived | URL path prefix for subdirectory installations. |
| `telemetry` | `0` | Anonymous statistics opt-in flag. |

Additional runtime tuning keys (not shown in the Settings form):

| Key | Default when absent | Effect |
|---|---|---|
| `nested_replies_limit` | `30` | Maximum descendant replies loaded per root comment per page (a "Show more replies" link expands a branch). |
| `nested_replies_max_chunks` | `100` | Maximum cumulative `reply_chunk` steps per branch; the link is hidden at the cap. |
| `stats_cache_ttl` | `120` | Seconds for the forum statistics cache; `0` disables caching. Tests bypass the cache. |
| `safe_mode` | `false` | Boot without loading plugins (also `data/.safe_mode` or `?safemode=1` for a verified admin). |
| `email_queue_retention_days` | `7` | Days to keep failed/non-pending email-queue rows before purging them (delivered rows are deleted immediately). |
| `backup_retention_count` | `5` | Newest complete core/database backups kept per type (also caps core update backups). |
| `backup_retention_days` | `30` | Backups newer than this many days are kept even beyond the count limit. |
| `backup_allow_non_transactional` | `false` | Allow MySQL/MariaDB backups when non-transactional tables (MyISAM, etc.) are present; default fails closed because a consistent snapshot is not possible. |

## Rate Limiting (Security Hardening)

Sensitive actions are throttled by a dependency-free, file-based rate limiter (`rate_limit()` in `src/Security.php`). Each `(action, key)` bucket keeps a sliding window of timestamps in `data/ratelimit/{bucket}.json`. The default limits applied in `src/actions/` handlers are:

| Action | Max attempts | Window | Bucket key |
|---|---|---|---|
| `login` | 5 | 900s (15 min) | IP + normalized username |
| `login_ip` | 20 | 900s (15 min) | IP only |
| `login_account` | 10 | 900s (15 min) | normalized username only |
| `register` | 5 | 3600s (1 h) | IP |
| `forgot_password` | 5 | 3600s (1 h) | IP |
| `reset_password` | 10 | 3600s (1 h) | IP |
| `new_thread` | 20 | 3600s (1 h) | user id (0 if guest) |
| `reply` | 30 | 3600s (1 h) | user id (0 if guest) |
| `edit_post` / `edit_thread` | 30 / 20 | 3600s (1 h) | user id |
| `delete_post` / `delete_thread` | 20 / 10 | 3600s (1 h) | user id |
| `watch` / `unwatch` | 30 | 3600s (1 h) | user id |
| `upload_image` / `editbored_upload` | 20 | 3600s (1 h) | user id |
| `edit_profile` / `remove_avatar` | 20 | 3600s (1 h) | user id |
| `admin_cleanup_uploads` | 10 | 3600s (1 h) | user id |
| `logout_others` | 5 | 3600s (1 h) | user id |
| `admin_disconnect_user` | 20 | 3600s (1 h) | user id |
| Admin actions (settings, catalog, categories, languages, moderation, plugins, themes, updates, roles, users) | 10–30 | 3600s (1 h) | user id |

These per-action limits are scaled by `rate_limit_multiplier` (default `1`),
which lets an administrator tighten or relax every limit at once without
editing handlers. The value is clamped between `0.1` and `10`, and the
resulting maximum is at least `1` (`src/Security.php`).

The `data/ratelimit/` directory is created automatically. Sensitive actions
fail closed (denied) when the limiter cannot open the bucket, acquire its lock,
parse it, or persist the updated hit (disk full / read-only file). Buckets older
than 24 hours are removed opportunistically by `rate_limit_gc()` so the
directory does not grow without bound.

## Security Hardening

bulletinbored trusts its administrator to install code (plugins, themes, language packs, updates). The following options harden that trust boundary; see the [Security Model](security) for the full threat model.

```json
"plugin_verify_files": true,
"theme_verify_files": true,
"allow_catalog_only": true
```

| Key | Default | Effect |
|---|---|---|
| `plugin_verify_files` | `true` | When installing a plugin from a ZIP, reject the package if its extracted files do not match the `files` list declared in `manifest.json` (catches dropped-in/backdoor files). Plugins without a `files` key are skipped. Boolean values may be `true`/`false` or `1`/`0`/`"1"`/`"0"`. |
| `theme_verify_files` | `true` | Same integrity check for themes. |
| `allow_catalog_only` | `true` | When `true`, only catalog entries marked `official: true` may be installed. Catalog, plugin, theme and API install paths all use `CatalogResolver`, which ignores client-supplied repository URLs and enforces this policy server-side. This narrows the trusted source surface but does **not** pre-approve updates, since a curated source can still publish a new version at any time (see [Security Model](security)). |
| `safe_mode` | `false` | Boot without loading plugins so a broken plugin can be disabled from the admin panel. Also available via `data/.safe_mode` or `?safemode=1` for a verified admin; toggleable from **Admin → Plugins**. |

Manifests may include an optional `checksums` (or `files_sha256`) map of
`relative/path => sha256`. When present, package verification rejects any file
whose hash does not match, in addition to the `files` list check.

Disabling a `*_verify_files` check weakens tamper detection and is not recommended
on a production forum with untrusted users.

## Updates

Configure an update server if you want automatic update checking:

```json
"update_server": "https://github.com/bulletinbored/bulletinbored-core",
"update_mirror": "https://extend.bulletinbored.net",
"allow_prerelease_updates": false
```

If `update_server` points to a GitHub repository, the Update Manager uses the GitHub Releases API automatically and no additional server setup is required. GitHub's `/releases/latest` endpoint skips prereleases.

Core updates download the official release asset `bulletinbored-core.zip` and its published `bulletinbored-core.zip.sha256` checksum, verify the SHA-256, and reject the update on a mismatch or missing checksum. While files are being replaced, a `data/.maintenance` flag makes other requests return `503` (an authenticated admin session may pass through), an exclusive update lock prevents concurrent updates, and the database is backed up under `data/backups/` before any file is touched: SQLite uses a consistent `VACUUM INTO` snapshot (WAL-safe) and MySQL/MariaDB use a PHP dump with mandatory consistent-snapshot transaction, byte-exact writes, tables/data/views/triggers export, dependency-ordered views, generated-column-safe INSERTs and a verified completion footer (no shell dependency); non-transactional engines fail closed unless `backup_allow_non_transactional` is enabled. If the backup fails, the update is aborted before modifying files. Automatic database/core backups are pruned by the same retention policy (`backup_retention_count`/`backup_retention_days`, including `UpdateBackup` core pruning), and **Admin → Diagnostics** shows space usage, lists backups, allows verified download (core backups as ZIP), deletion and manual pruning for users with `backups.manage`. A backup→restore integration test runs in the MySQL/MariaDB CI matrix. The installation is checked before maintenance mode ends, and `VERSION` in the package must match the requested tag. The raw GitHub source archive of a tag is not used for automatic updates. Pending migrations also take a verified pre-migration backup and abort if it cannot be created.

Extension update checks only follow a trusted source: catalog entries are matched by **type and name** (a plugin and theme can share a name safely), repositories/releases are compared with the installed registry (`data/installed.json`) and mirror entries, and cached versions are keyed by repository. Custom/local themes and plugins (for example a theme based on `freshbored` with its own folder name) are never checked against official catalog or mirror versions and never offered an update. The bundled `freshbored` theme is shipped and updated with the core package, so it is not offered as a separate auto-update. The admin Catalog page reconciles the displayed installed version with each theme's `manifest.json` on disk so a stale `installed.json` version cannot show a false "Update available" badge.

`versions.json` is fetched from `update_mirror`, not from `update_server` (`lib/UpdateFetcher.php`). For non-GitHub servers, point `update_mirror` at the server that exposes `versions.json`. See [Update Manager](managers#update-manager) for details.

Set `allow_prerelease_updates` to `true` to be offered prereleases such as `1.0.0-rc.1`. A stable installation never receives one unless this key is enabled; an installation already running a prerelease may follow the next prerelease. See [Versioning](versioning).

### GitHub token

GitHub API has a rate limit of 60 requests/hour for unauthenticated requests. If you expect many update checks, you can provide a GitHub personal access token to raise the limit to 5000 requests/hour:

```json
"github_token": "ghp_xxxxxxxxxxxx"
```

The token must have the `public_repo` scope. Create one at https://github.com/settings/tokens

> **Security**: never commit `github_token` to a public repository. Store it in an environment variable or a file outside version control.
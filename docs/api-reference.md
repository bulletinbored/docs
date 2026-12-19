---
title: API Reference
description: Public APIs available to plugins and themes — helpers, hooks, managers and core services.
---
# API Reference

**Updated:** 2026-12-19 (version 1.3.1)

This page inventories the public APIs a plugin or theme may legitimately call.
It is the basis for **Plugin API v1**. Function file paths are given without line
numbers because they drift; see the file for exact signatures.

## 1. Global helpers

Global helpers are loaded by `src/helpers.php`, which pulls the modules from
`src/Helpers/`, plus CSRF/rate-limit helpers from `src/Security.php`. The CSP
helpers in `src/csp.php` are loaded separately by `src/bootstrap.php:68`, not by
`helpers.php`.

### URL & routing — `src/Helpers/Url.php`

| Function | Signature |
|----------|-----------|
| `url()` | `url(string $action, array $params = [], bool $absolute = false): string` |
| `bb_app_url()` | `bb_app_url(): ?string` — canonical public URL from `app_url`/legacy full-URL `base_url` |
| `bb_canonical_absolute_url()` | `bb_canonical_absolute_url(string $action, array $params = []): ?string` — token-link builder that refuses host-header fallback |
| `bb_is_valid_http_url()` | `bb_is_valid_http_url(string $url): bool` |
| `bb_build_url()` | `bb_build_url(string $base, string $action, array $params = []): string` |
| `current_route_action()` | `current_route_action(): string` |
| `slugify()` | `slugify(string $text): string` |

`redirect()` and `base_url()` live in `src/helpers.php`, not in
`src/Helpers/Url.php`. `base_url()` now returns only the path prefix (extracted
from `base_path`, a full-URL `base_url`, or `SCRIPT_NAME`); absolute URLs use
`bb_app_url()` and, for password-reset/verification links,
`bb_canonical_absolute_url()` exclusively.

| Function | Signature |
|----------|-----------|
| `redirect()` | `redirect(string $url, int $status = 302): \Bulletin\Response` |
| `base_url()` | `base_url(): string` |

### Translation & i18n — `src/bootstrap.php`

| Function | Signature |
|----------|-----------|
| `t()` | `t(string $key, array $params = [], string $scope = 'core'): string` |
| `pt()` | `pt(string $pluginName, string $key, array $params = []): string` |
| `tt()` | `tt(string $themeName, string $key, array $params = []): string` |
| `load_lang_file()` | `load_lang_file(string $path): array` |

### Output escaping & sanitization — `src/Helpers/Text.php`

| Function | Signature |
|----------|-----------|
| `escape()` | `escape($s): string` |
| `render_site_name()` | `render_site_name(string $name): string` |
| `validate_input()` | `validate_input($data): string` |
| `clean_text()` | `clean_text($data): string` |

`clean_text()` and `validate_input()` trim input and do **not** HTML-escape or
strip slashes; values are stored as typed and escaped once on output with
`escape()`, like usernames. Backslashes in code, paths and Markdown are preserved
verbatim (`stripslashes()` was removed in 1.3.0).

### CSRF & rate limiting — `src/Security.php`

| Function | Signature |
|----------|-----------|
| `generate_csrf_token()` | `generate_csrf_token(): string` |
| `validate_csrf_token()` | `validate_csrf_token(string $token): bool` |
| `csrf_validate_request()` | `csrf_validate_request(): bool` |
| `csrf_field()` | `csrf_field(): string` |
| `csrf_validate_token_value()` | Accepts current token or an unexpired session-pool token; consumes/rotates when `$consume` is true |
| `rate_limit()` | `rate_limit(string $action, int $max = 10, int $window = 300, ?string $key = null): bool` |
| `rate_limit_sensitive_actions()` | `rate_limit_sensitive_actions(): array` |
| `rate_limit_client_ip()` | `rate_limit_client_ip(): string` |
| `log_security_event()` | `log_security_event(string $event, array $context = []): void` |
| `log_admin_action()` | `log_admin_action(string $action, array $context = []): void` |

`generate_csrf_token()` adds each issued token to `$_SESSION['csrf_pool']`
(pruning expired entries and capping the pool), so multiple open forms/tabs stay
valid. `csrf_validate_request()` consumes the used token and rotates
`$_SESSION['csrf_token']`; replaying a used token fails. JSON endpoints such as
`api/install.php` call `csrf_validate_token_value($token, true)`.

### CSP — `src/csp.php`

| Function | Signature |
|----------|-----------|
| `generate_csp_nonce()` | `generate_csp_nonce(): string` |
| `csp_nonce()` | `csp_nonce(): string` |
| `send_security_headers()` | `send_security_headers(string $nonce, array $config = [], ?bool $isHttps = null): void` |
| `build_hsts_header()` | `build_hsts_header(array $config = []): ?string` |

### Session & auth state — `src/Helpers/AuthHelpers.php`

| Function | Signature |
|----------|-----------|
| `is_logged_in()` | `is_logged_in(): bool` (verifies against the database and memoizes the identity per request; tests bypass the cache) |
| `is_admin()` | `is_admin(): bool` |
| `can_access_admin()` | `can_access_admin(): bool` (admin role or `admin.access`) |
| `bb_require_permission()` | `bb_require_permission(string $permission, string $message = 'Not authorized'): void` |
| `bb_can_moderate_categories()` | `bb_can_moderate_categories(int $userId): bool` |
| `bb_verify_second_factor()` | `bb_verify_second_factor(PDO $pdo, array $user, string $code): array` (replay-protected TOTP or one-time recovery code; atomic consumption) |
| `bb_bump_sessions_keep_current()` | `bb_bump_sessions_keep_current(PDO $pdo, int $userId): void` (bumps `session_version` and refreshes the current session) |
| `can_post_in_category()` | `can_post_in_category(PDO $pdo, int $categoryId, int $userId): bool` (new threads and replies) |
| `bb_thread_is_locked()` / `bb_thread_is_sticky()` | `bb_thread_is_locked(array $thread): bool` / `bb_thread_is_sticky(array $thread): bool` |
| `bb_update_thread_flags()` | `bb_update_thread_flags(PDO $pdo, int $threadId, ?bool $locked = null, ?bool $sticky = null): void` |
| `bb_set_thread_status()` | `bb_set_thread_status(PDO $pdo, int $threadId, string $status): void` |
| `bb_thread_flags_supported()` | `bb_thread_flags_supported(PDO $pdo): bool` |
| `bb_plugin_safe_mode_enabled()` | `bb_plugin_safe_mode_enabled(?PDO $pdo = null): bool` |
| `is_banned()` | `is_banned(): bool` |
| `is_suspended()` | `is_suspended(): bool` |
| `can_view_thread()` | `can_view_thread(string $threadStatus): bool` |
| `validate_password_strength()` | `validate_password_strength(string $password): array` |

> **Authorization:** permission checks must go through the `AuthZ` service
> (`$authz->can()` / `$authz->canOnOwned()`). The legacy
> `user_has_permission()` helper has been **removed** in 0.9.0 — update plugins
> that still call it.

### Text & content — `src/Helpers/Text.php`

| Function | Signature |
|----------|-----------|
| `time_ago()` | `time_ago(string $datetime): string` |
| `compact_number()` | `compact_number($n): string` |
| `excerpt()` | `excerpt($text, int $length = 110): string` |
| `marked_parse()` | `marked_parse($text): string` |

### Avatar & rendering — `src/Helpers/Avatar.php`

| Function | Signature |
|----------|-----------|
| `render_avatar()` | `render_avatar($username, $avatar = '', $size = 44, $class = ''): string` |
| `avatar_initial()` | `avatar_initial($name): string` |
| `avatar_color()` | `avatar_color($name): string` |

The fallback avatar is rendered as an inline `<svg>` (CSP-safe).

### Forum data — `src/Helpers/Data.php`

| Function | Signature |
|----------|-----------|
| `sidebar_categories()` | `sidebar_categories(): array` |
| `forum_statistics()` | `forum_statistics(): array` |
| `thread_sort_options()` | `thread_sort_options(): array` |
| `fetch_threads()` | `fetch_threads(array $opts = []): array` — `sticky_first` orders sticky threads first; reply sorting counts visible posts; search uses full-text when available |
| `bb_search_condition()` | `bb_search_condition(PDO $pdo, string $query, string $alias = 't'): ?array` |
| `bb_compute_forum_statistics()` | `bb_compute_forum_statistics(PDO $pdo): array` |

`forum_statistics()` caches counts for `stats_cache_ttl` seconds (default 120;
`0` disables; tests bypass the cache).

### Content visibility — `src/Helpers/Visibility.php`

| Function | Signature |
|----------|-----------|
| `bb_normalize_visibility()` | `bb_normalize_visibility(mixed $visibility): string` |
| `bb_thread_visibility()` | `bb_thread_visibility(array $thread): string` |
| `bb_profile_visibility()` | `bb_profile_visibility(?array $user): string` |
| `bb_effective_thread_visibility()` | `bb_effective_thread_visibility(array $thread): string` |
| `bb_thread_visibility_condition()` | `bb_thread_visibility_condition(string $alias = 't', ?int $viewerId = null, ?PluginManager $pm = null, ?string $authorAlias = 'u'): array` |
| `bb_can_view_thread()` | `bb_can_view_thread(array $thread, ?int $viewerId = null, ?PluginManager $pm = null): bool` |
| `bb_can_view_profile()` | `bb_can_view_profile(array $user, ?int $viewerId = null, ?PluginManager $pm = null): bool` |
| `bb_plugin_audience_sql()` | `bb_plugin_audience_sql(string $alias = 't', ?int $viewerId = null, ?PluginManager $pm = null): ?array` |
| `bb_profile_visibility_select()` | `bb_profile_visibility_select(string $alias = 'u', string $as = 'author_profile_visibility'): string` |

`bb_thread_visibility_condition()` returns `['sql' => ..., 'params' => [...]]`
with positional placeholders. The query must join `users` as the author alias so
the profile visibility of social posts can be evaluated. `bb_can_view_thread()`
allows the author and privileged moderators, allows `public`, denies `private`,
and asks the plugin hooks for `followers`. If no plugin answers, `followers` and
`private` stay hidden. Unknown visibility values normalize to `private`, and
profile-visibility read errors fail closed to `private`.

### Upload & files — `src/Helpers/Upload.php`

| Function | Signature |
|----------|-----------|
| `validate_upload()` | `validate_upload(string $tmpPath, string $origName, array $allowed, int $maxSize): ?array` |
| `validate_uploaded_file()` | `validate_uploaded_file(string $tmpPath, string $origName, array $allowed, int $maxSize): ?array` |
| `get_uploaded_images()` | `get_uploaded_images(): array` |
| `bb_delete_uploads_for_posts()` | `bb_delete_uploads_for_posts(PDO $pdo, array $postIds): int` |
| `bb_delete_uploads_for_thread()` | `bb_delete_uploads_for_thread(PDO $pdo, int $threadId): int` |
| `bb_delete_thread_cascade()` | `bb_delete_thread_cascade(PDO $pdo, int $threadId): void` |
| `bb_copy_upload_file()` | `bb_copy_upload_file(string $oldFilename): ?string` |
| `bb_find_orphan_uploads()` | `bb_find_orphan_uploads(PDO $pdo): array` |
| `bb_cleanup_orphan_uploads()` | `bb_cleanup_orphan_uploads(PDO $pdo): int` |

### Email & notifications — `src/Helpers/Mail.php`, `src/Helpers/Notifications.php`

| Function | Signature |
|----------|-----------|
| `send_email()` | `send_email($to, $subject, $body): bool` |
| `queue_email()` | `queue_email($to, $subject, $body): bool` (inserts into `email_queue` and schedules post-response processing; falls back to direct send if queue is unavailable) |
| `process_email_queue()` | `process_email_queue(int $limit = 5, ?callable $sender = null): int` (atomic `pending`→`processing` claims including `available_at` re-check, stale/exhausted max-attempt recovery to failed with cleared bodies, exponential backoff, deletes delivered rows, clears exhausted bodies; optional sender override for tests) |
| `bb_schedule_email_queue_processing()` | `bb_schedule_email_queue_processing(int $limit = 5): void` (shutdown hook, uses `fastcgi_finish_request()` when available) |
| `bb_maybe_process_email_queue_periodic()` | `bb_maybe_process_email_queue_periodic(int $limit = 5): void` (at most once per minute for leftovers; called from the request shutdown hook) |
| `notify_thread_reply()` | `notify_thread_reply($thread, int $authorId, string $content): void` |
| `notify_admin_new_user()` | `notify_admin_new_user($username, $email = ''): bool` |
| `notify_mentioned_users()` | `notify_mentioned_users($pdo, $content, $threadId, $threadTitle, $authorName, int $authorId = 0): int` |
| `create_notification()` | `create_notification(PDO $pdo, int $userId, string $type, string $title, string $message, string $link = ''): void` |
| `notification_label()` | `notification_label(array $n): string` |

`notify_thread_reply()` creates in-app notifications for the thread author and
all watchers (and queues emails when `email_notifications` is enabled). Both
`notify_thread_reply()` and `notify_mentioned_users()` check
`bb_can_view_thread()` for every recipient and skip users who cannot see the
thread; mentions also skip the author and ignore addresses like `foo@bar`.
`bb_prune_thread_notifications()` removes stale reply/mention notifications
after visibility/status changes. `bb_notification_thread_context()` loads a
thread with author profile visibility for these checks.

`create_notification()` is the core notification adapter. Use it for new
notifications instead of inserting into `notifications` directly; it emits the
`notification_created` hook so plugins (bellbored, e-mail digests, push) can
react without owning the notification model.

### Markdown — `src/markdown.php`

| Function | Signature |
|----------|-----------|
| `bb_render_content()` | `bb_render_content(string $text): string` |
| `bb_parse_markdown()` | `bb_parse_markdown(string $src): string` |
| `bb_parse_inline()` | `bb_parse_inline(string $text): string` |
| `bb_esc()` | `bb_esc(string $s): string` |

## 2. Hook system

Hooks are registered on the `PluginManager` instance.

| Method | Signature |
|--------|-----------|
| `addHook()` | `addHook(string $event, callable $callback, int $priority = 10): void` |
| `removeHook()` | `removeHook(string $event, callable $callback): void` |
| `runHook()` | `runHook(string $event, mixed ...$args): void` |
| `applyHook()` | `applyHook(string $event, mixed ...$args): mixed` |
| `filter()` | `filter(string $event, mixed $value, mixed ...$args): mixed` |
| `checkHook()` | `checkHook(string $event, mixed ...$args): bool` |
| `checkHookAll()` | `checkHookAll(string $event, mixed ...$args): bool` |
| `captureHook()` | `captureHook(string $event, mixed ...$args): void` |

### Core hooks

| Hook | Type | Description |
|------|------|-------------|
| `thread_not_found` | `applyHook` | Fallback content when a thread is not found. |
| `thread_before_view` | `filter` | Filter thread data before display. |
| `thread_followers_visibility_sql` | `filter` | Return `['sql' => ..., 'params' => [...]]` for the followers branch of listing queries. |
| `thread_listing_audience_sql` | `filter` | Return `['sql' => ..., 'params' => [...]]` for block/mute filters in listings. |
| `thread_view_decision` | `applyHook` | `$thread`, `$viewerId`, `$visibility`: return `true`/`false` to allow/deny. Used for followers and public block vetoes. |
| `profile_view_decision` | `applyHook` | `$user`, `$viewerId`, `$privacy`: return `true`/`false` for followers-only profiles. |
| `thread_posts_before_view` | `filter` | Filter the posts array before display. |
| `thread_before_render` / `thread_after_render` | `runHook` | Around thread rendering. |
| `thread_before_create` | `filter` | Filter data before thread creation. |
| `thread_create_block` | `checkHook` | Veto thread creation. |
| `thread_after_create` | `runHook` | After thread creation. |
| `post_before_create` | `filter` | Filter data before post creation. |
| `post_create_block` | `checkHook` | Veto post creation. |
| `post_after_create` | `runHook` | After post creation. |
| `post_before_update` / `post_after_update` | `filter` / `runHook` | Around post edits. |
| `thread_before_update` / `thread_after_update` | `filter` / `runHook` | Around thread edits. |
| `post_delete_block` / `post_before_delete` / `post_after_delete` | `checkHook` / `runHook` | Post deletion. |
| `thread_delete_block` / `thread_before_delete` / `thread_after_delete` | `checkHook` / `runHook` | Thread deletion. |
| `auth_before_verify` | `filter` | Filter the user before verification. |
| `auth_login_block` | `checkHook` | Veto login. |
| `auth_after_login` / `auth_login_failed` | `runHook` | Login outcomes. |
| `user_registered` | `runHook` | After registration. |
| `user_after_delete` | `runHook` | `$userId`: after an admin deletes a user (plugins clean their own rows). |
| `notification_created` | `runHook` | `$notificationId`, `$userId`, `$type`, `$title`, `$message`, `$link`: after `create_notification()` inserts a row. |
| `render_content` | `applyHook` | Override content rendering (`src/markdown.php`). |
| `permission_{name}` | `checkHook` | Dynamic permission checks. |

Render hooks emitted by `views/header.php`: `before_render`,
`frontend_before_render`, `admin_before_render`, `navbar_icons`,
`mobile_tabbar_icons`, `mobile_stack_tabs`, `mobile_stack_panes`,
`footer_before_render`.

Render hook emitted by `views/admin_header.php`: `admin_sidebar_items` (admin
sidebar entries).

## 3. PluginManager

`lib/PluginManager.php` is a thin facade composed from four traits
(`lib/PluginManager/PluginHooks.php`, `PluginManifest.php`,
`PluginDependencies.php`, `PluginPackages.php`).

| Method | Signature |
|--------|-----------|
| `setRouter()` | `setRouter(Bulletin\Router $router): void` |
| `registerRoute()` | `registerRoute(string $method, string $pattern, callable $handler, array $middleware = []): void` |
| `registerMiddleware()` | `registerMiddleware(string $name, callable $fn): void` |
| `getRouter()` | `getRouter(): ?Bulletin\Router` |
| `applyRoutes()` | `applyRoutes(): void` |
| `discover()` | `discover(): array` |
| `getAll()` | `getAll(): array` |
| `getEnabled()` | `getEnabled(): array` |
| `getByName()` | `getByName(string $name): ?array` |
| `isEnabled()` | `isEnabled(string $name): bool` |
| `enable()` / `disable()` | `enable(string $name): bool` / `disable(string $name): bool` |
| `enableWithDeps()` | `enableWithDeps(string $name): array` |
| `checkDependencies()` | `checkDependencies(string $name): array` |
| `detectCycle()` | `detectCycle(string $name, array $visited = [], array $path = []): ?array` |
| `getDependents()` | `getDependents(string $name): array` |
| `getSetting()` / `setSetting()` | `getSetting(string $pluginName, string $key, mixed $default = null): mixed` / `setSetting(string $pluginName, string $key, mixed $value): void` |
| `loadTranslations()` | `loadTranslations(string $lang): void` |
| `loadEnabled()` | `loadEnabled(): array` |
| `getVersion()` | `getVersion(string $name): string` |
| `validateManifest()` | `validateManifest(array $manifest): array` |
| `normalizeManifest()` | `normalizeManifest(array $manifest): array` |
| `getPluginState()` | `getPluginState(string $name): string` |
| `getFailedPlugins()` / `recoverPlugin()` | failure recovery |
| `installFromZip()` | `installFromZip(string $zipPath, ?string $expectedName = null, bool $replacing = false, ?callable $afterSuccess = null): array` |
| `updateFromZip()` | `updateFromZip(string $name, string $zipPath): array` |
| `installFromRepo()` | `installFromRepo(string $repoUrl, ?string $tag = null, ?string $expectedName = null): array` |
| `verifyExtractedPackage()` | `verifyExtractedPackage(string $targetDir): ?array` |
| `uninstall()` / `delete()` / `removeMissing()` | lifecycle/cleanup |

### Plugin lifecycle semantics

- A **fresh install** runs `on_install`; an **update** does not (it runs `on_update` instead). This prevents one-off setup work from repeating.
- `plugin_installed` / `plugin_updated` hooks and the lifecycle functions run **before** the previous version's backup is discarded, so a failure can still roll back.
- If a lifecycle hook throws, `installFromZip()` / `updateFromZip()` restore both the previous files **and** the previous `installed.json` record, keeping the filesystem and metadata consistent, and return a failure result.
- `installFromRepo()` stages the repository in a temporary directory and then runs the same validation and commit/rollback pipeline as `installFromZip()`. Reinstalling over an existing plugin is treated as an update, so it runs `on_update` and rolls back files plus metadata on failure.

## 4. Renderer (`Bulletin\Renderer`) — `src/Renderer.php`

`__construct(string $viewsPath)`, `addGlobal()`, `composer()`, `composeAll()`,
`render()`, `display()`, `e()`, `raw()`, `partial()`, `renderPartial()`,
`slot()` / `endSlot()` / `hasSlot()` / `slotContent()` / `renderSlot()`,
`yield()`, `layout()`, `extend()`, `when()`, `each()`, `escapeAttr()`,
`csrfField()`, `url()`, `t()`, `renderComponent()`, `displayComponent()`.

## 5. Database

### `BbPdo` — `lib/BbPdo.php`

PDO wrapper with SQLite/MySQL normalization: `__construct()`, `exec()`,
`query()`, `prepare()`.

### `DbQuery` — `lib/DbQuery.php`

Lightweight query builder: `table()`, `select()`, `where()`, `whereIn()`,
`whereNull()`, `whereNotNull()`, `whereBetween()`, `whereRaw()`, `join()`,
`leftJoin()`, `orderBy()`, `limit()`, `offset()`, `get()`, `first()`,
`count()`, `insert()`, `insertIgnore()`, `update()`, `delete()`, `raw()`,
`rawFirst()`, `rawExec()`, `exists()`, `pluck()`, `paginate()`.

Identifiers (table, column and join names) and `select()` column expressions
are checked against an allow-list pattern, and `where()` operators
are limited to `=`, `!=`, `<>`, `<`, `<=`, `>`, `>=`, `LIKE`, `NOT LIKE`, `IS`
and `IS NOT`. Invalid input throws `InvalidArgumentException` (`lib/DbQuery.php:38,55-100,196-252`). `where()` rewrites a `null` value with `=`/`IS`
to `IS NULL` and with `!=`/`<>`/`IS NOT` to `IS NOT NULL`. `count()` counts the
rows returned by the query, so with a join it counts joined rows rather than
distinct rows of the main table (`lib/DbQuery.php:330-344`).

## 6. Request (`Bulletin\Request`) — `src/Request.php`

`get()`, `post()`, `input()`, `has()`, `raw()`, `sanitize()` (static), plus the
typed getters `string()`, `int()`, `bool()`, `email()` and `enum()`
(`src/Request.php:98-147`).

## 7. Router (`Bulletin\Router`) — `src/Router.php`

`middleware()`, `group()`, `api()`, `view()`, `get()`, `post()`, `put()`,
`delete()`, `patch()`, `any()`, `registerMiddleware()`, `dispatch()`,
`registerCanMiddleware()`.

## 8. ThemeManager — `lib/ThemeManager.php`

`loadTranslations()`, `discover()`, `getAll()`, `getActive()`,
`getActiveMeta()`, `activate()`, `getCssUrl()`, `getCssPath()`, `getVersion()`,
`installFromZip()`, `updateFromZip()`, `delete()`, `removeMissing()`, `installFromRepo()`.

## 9. UpdateManager — `lib/UpdateManager.php`

`setVersion()`, `getVersion()`, `recordCheck()`, `getAvailableUpdate()`,
`checkAll()`, `applyUpdate()`, `applyCoreUpdate()`, `applyCoreUpdateFromZip()`,
`applyExtensionUpdate()`, `getRemoteVersion()`, `getLockedExtensions()`,
`preflight()`, `getCatalog()`.

`applyCoreUpdate()` downloads the official release asset
`bulletinbored-core.zip` plus `.sha256`, verifies the hash and package `VERSION`
against the requested tag, and runs with an update lock, maintenance flag,
verified database backup and post-copy verification. If the database backup
fails, the update aborts before copying files. Raw tag source archives are not
used for automatic updates.

`checkAll()` scopes catalog lookups by type + name, resolves each extension
through `resolveExtensionSource()` (catalog repository or verified
`data/installed.json` registry), and skips custom/local themes and plugins with
no trusted update source (calling `UpdateFetcher::forgetCachedVersion()` so stale
cache entries disappear). The bundled `freshbored` theme is treated as part of
the core package and never offered as a separate auto-update. `UpdateFetcher`
keys cached versions by repository URL and ignores mirror entries whose
repository differs from the requested one.

Prerelease handling: `setAllowPrerelease()`, `allowsPrerelease()`,
`isPrerelease()` (static), and `isUpdateAllowed(string $installed, ?string $remote): bool`
(`lib/UpdateManager.php:41-95,241-307,802-836`). A prerelease is only offered
when the installation already runs a prerelease or the administrator enabled
`allow_prerelease_updates`.

Extension updates are **delegated** to the owning manager: `applyExtensionUpdate()` and the ZIP-upload path of `applyUpdate()` call `PluginManager::updateFromZip()` for plugins and `ThemeManager::updateFromZip()` for themes, so the Update Manager does not run its own install pipeline. See [Managers → Applying updates](managers.md#applying-updates).

## 10. Migrator — `lib/Migrator.php`

`__construct(PDO $pdo, array $config)`, `addPath()`, `addPluginPaths()`,
`migrationsTableExists()`, `needsMigration()`, `ensureMigrationsTable()`,
`getAllMigrations()`, `getRanMigrations()`, `getPending()`, `getNextBatch()`,
`getLastBatch()`, `getMigrationsByBatch()`, `getBatchFor()`, `runUp()`,
`runDown()`, `rollbackByName()`.

`migrate()` has a cheap fast path (`migrationsTableExists()` + `needsMigration()`)
so current schemas skip lock and file scanning; when work is pending it takes a
blocking lock, re-checks pending migrations, and creates a verified database
backup in `data/backups/` (throws and refuses to migrate if backup fails). A
migration class may override `useTransaction(PDO $pdo): bool` (returning
`false` for the SQLite table-rebuild migration, which manages
`PRAGMA foreign_keys`, its own transaction and `sqlite_sequence` counters).

Recovery API (`lib/Migrator.php:320-359,459-505`):
`getInterruptedMigrations()`, `isInterrupted(string $name)`,
`forgetInterrupted(string $name)` and `recoverInterrupted(string $name, ?int $batch = null)`.
An interrupted non-core migration is only retried automatically when its
migration class implements `isIdempotent(): bool` and returns `true`; otherwise
`runUp()` throws an actionable `RuntimeException` and the operator must repair
the schema and call `recoverInterrupted()` or `forgetInterrupted()`.

## 11. AdminAuth (`AdminAuth`) — `lib/AdminAuth.php`

Database-backed verification for endpoints that bypass `src/bootstrap.php`
(most notably `api/install.php`):

| Method | Signature |
|--------|-----------|
| `connect()` | `connect(array $config): PDO` |
| `verifySession()` | `verifySession(PDO $pdo, array $session): ?array` |

`verifySession()` rejects a missing user id or `session_version`, a deleted
account, a stale `session_version` (role/status/password changed), a current
role other than `admin`, and banned or still-suspended accounts. `api/install.php`
uses both methods, requires a CSRF token and is rate-limited to 20 requests per
hour (`api/install.php`).

## 12. Application state (`App`) — `src/App.php`

The shared application state primarily lives in `App::getInstance()` (a few
legacy globals remain in the bootstrap, header view and `AuthZ`):

| Property | Description |
|----------|-------------|
| `config` | Configuration array (from `config.json`). |
| `pdo` | Database connection (`BbPdo`). |
| `authz` | `AuthZ` service. |
| `i18n` | Translation registry (core + `plugin:<name>` + `theme:<name>` scopes). |
| `pluginManager` | `PluginManager` instance (when wired by `index.php`). |
| `themeManager` | `ThemeManager` instance. |
| `updateManager` | `UpdateManager` instance. |
| `cspNonce` | Per-request CSP nonce. |
| `forwardedProto` / `forwardedSsl` / `forwardedFor` | Validated proxy headers. |

> Older plugins that used `global $pdo, $config, $pluginManager` still work
> because `index.php` defines those variables, but new code should use
> `App::getInstance()`.

## 13. Plugin initialisation convention

A plugin defines an init function named after its key:

```php
function myplugin_init() {
    $app = App::getInstance();
    $pdo = $app->pdo;
    $pluginManager = $app->pluginManager;
    // Register hooks, routes, middleware, ...
}
```

`PluginManager::loadEnabled()` includes the bootstrap file and calls
`<key>_init()` automatically.

## 14. Changes in 1.0.0 relevant to plugin authors

- `DbQuery` validates table and column identifiers and the `where()`/join
  operators against an allow-list; invalid input throws
  `InvalidArgumentException`. `select()` no longer accepts expressions or
  functions: use `raw()`/`rawFirst()` for those (`lib/DbQuery.php`).
- New `DbQuery` methods: `join()`, `leftJoin()`, `whereNull()`,
  `whereNotNull()`, `whereBetween()`. With a join, `count()` counts joined rows,
  not distinct rows of the main table.
- `user_has_permission()` removed, use `AuthZ`.
- Page routes `/watch`, `/unwatch` and `/logout` are POST-only. Added
  `POST /logout-others` and the admin `POST /admin/disconnect-user`.
- Role, status, ban, suspend and password changes bump `users.session_version`,
  so existing sessions are invalidated and must log in again.
- Plugin migrations interrupted on a driver without transactional DDL are only
  retried automatically when the migration class implements
  `isIdempotent(): bool`; use `recoverInterrupted()` or `forgetInterrupted()`
  after a manual repair (`lib/Migrator.php`).
- Extension `core` constraints are matched against the base version, so a
  plugin declaring `"core": ">=1.0.0"` can be tested on `1.0.0-rc.1`.
- `api/install.php` is a runtime admin endpoint, not an installer. It verifies
  the administrator against the database with `AdminAuth`, requires a CSRF
  token and is rate-limited to 20 requests per hour.
- `PluginManager` was split into traits; all previously public methods remain
  available through the facade.


## 15. ConfigManager (`lib/ConfigManager.php`)

Locked, atomic persistence for `config.json` and JSON metadata:

| Method | Signature |
|--------|-----------|
| `path()` | `path(): string` |
| `read()` | `read(): array` |
| `save()` | `save(array $config): bool` |
| `update()` | `update(callable $mutator): bool` (holds `flock(LOCK_EX)` across read-modify-write; callback may return `false` to abort or an array to replace) |
| `writeJson()` | `writeJson(string $path, array $data, int $mode = 0644): bool` |

All admin configuration writes and JSON metadata updates use `ConfigManager` +
`AtomicFile`; a failed write is reported instead of silently claiming success.
`save()`/`update()` also sync `App::getInstance()->config` and `$GLOBALS['config']`.

## 16. CatalogResolver (`lib/CatalogResolver.php`)

Single installation-resolution service used by admin catalog/plugin/theme pages
and `api/install.php`:

| Function | Signature |
|----------|-----------|
| `bb_catalog_load()` | `bb_catalog_load(?array $catalog = null): array` |
| `bb_catalog_find()` | `bb_catalog_find(string $type, string $name, ?array $catalog = null): ?array` |
| `bb_catalog_item_installable()` | `bb_catalog_item_installable(array $item, bool $catalogOnly): bool` |
| `bb_catalog_validate_tag()` | `bb_catalog_validate_tag(?string $tag): ?string` |
| `bb_install_catalog_extension()` | `bb_install_catalog_extension(string $type, string $name, bool $catalogOnly, ?string $requestedTag = null, ?string $fallbackRepo = null, ?array $catalog = null): array` |
| `bb_installed_record_save()` | `bb_installed_record_save(string $type, string $name, string $repo, string $version): bool` |

Repository URLs are read from the verified catalog; a client-supplied `repo`
cannot override a catalog entry. In catalog-only mode entries must be
`official: true` and not `third_party`. Tags are validated and repository
download helpers do not fall back to `main`/`master` when a requested tag fails.

## 17. Totp (`lib/Totp.php`)

Dependency-free RFC 6238 TOTP (SHA-1, 30 s step, 6 digits):

| Method | Signature |
|--------|-----------|
| `generateSecret()` | `generateSecret(int $bytes = 20): string` |
| `base32Encode()` / `base32Decode()` | `(string): string` |
| `code()` | `code(string $secret, ?int $timestamp = null, int $period = 30, int $digits = 6): string` |
| `verifyCode()` | `verifyCode(string $secret, string $code, int $window = 1, int $period = 30, ?int $now = null): ?int` (returns matched time step for replay protection) |
| `verify()` | `verify(string $secret, string $code, int $window = 1, int $period = 30): bool` |
| `generateRecoveryCodes()` | `generateRecoveryCodes(int $count = 8): array` (12 characters, 4-4-4 formatted) |
| `normalizeRecoveryCode()` / `hashRecoveryCodes()` | `(string): string` / `(array $codes): array` (`password_hash()` for new codes; legacy SHA-256 hashes still verified) |
| `provisioningUri()` | `provisioningUri(string $secret, string $account, string $issuer = 'bulletinbored'): string` |

Users enable optional 2FA from **Edit profile** (`totp_action=enable|regenerate_recovery|disable` with current-password confirmation; disable also requires a current TOTP or recovery code). When `users.totp_enabled = 1`, login requires a valid `totp_code` or one-time recovery code (the `auth_after_login` hook fires only after both password and second factor succeed).

## 18. Changes in 1.3.0 relevant to plugin authors

- **Notifications/e-mail:** reply/mention recipients are filtered with
  `bb_can_view_thread()`; visible recipients' e-mails go through the persistent
  `email_queue` (`queue_email()`) instead of blocking on synchronous SMTP.
  `bb_prune_thread_notifications()` is called after visibility/status changes.
- **Local frontend assets:** core ships Bootstrap/Font Awesome/Sortable and
  webfonts under `assets/vendor/`; the CSP no longer allows external CSS/font
  CDNs (`style-src 'self'` + nonce, `font-src 'self' data:`). Plugins that need
  external assets must serve them locally or extend CSP intentionally.
- **CSRF:** tokens are issued into a per-form session pool and consumed once;
  AJAX/JSON endpoints should send a token rendered with `csrf_field()` /
  `generate_csrf_token()` and validate with `csrf_validate_token_value()`.
- **Input:** `validate_input()`/`Request::sanitize()` no longer strip
  backslashes; stored Markdown/code is preserved verbatim.
- **Permissions:** admin handlers enforce specific permissions beyond
  `admin.access`; moderation handlers require the action-specific permission,
  with `moderation.manage` only acting as a gateway for legacy umbrella-only
  roles (roles defining specific moderation permissions enforce each one).
  Custom roles previously relying on `admin.access` alone must be granted the
  specific management permissions. Unknown middleware names deny with `403`.
- **Independent thread flags:** `threads.is_sticky`/`threads.is_locked` can be
  combined; use `bb_thread_is_locked()`, `bb_thread_is_sticky()` and
  `bb_update_thread_flags()` instead of checking `status` directly.
- **Moderation:** split/merge/copy/move preserve source content, post IDs,
  nesting, attachments and effective visibility; merge expects
  `target_thread_id`; split/copy inherit visibility; moderation refuses to
  widen visibility. Attachment files are deleted with their rows and
  `bb_cleanup_orphan_uploads()` / admin Diagnostics can remove stale files.
- **Visibility:** unknown visibility values normalize to `private`; profile
  visibility read errors fail closed; the visibility migration aborts instead of
  leaving public defaults.
- **Updates/packages:** core auto-updates require the release asset + SHA-256
  match; manifest `checksums`/`files_sha256` entries are verified when present;
  `plugin_verify_files`/`theme_verify_files` accept booleans and integers
  consistently; catalog installs go through `CatalogResolver`.
- **Safe mode:** `data/.safe_mode`, `"safe_mode": true`, or `?safemode=1` as a
  verified admin boots without loading plugins.
- **Localization:** new English keys in `lang/en.json` are mirrored in the
  `bulletinbored/langs` repository across `en`, `it`, `de`, `fr` and `es`.


## 19. DatabaseBackup (`lib/DatabaseBackup.php`)

Consistent, verified database snapshots used before core updates and pending migrations:

| Function | Signature |
|----------|-----------|
| `bb_backup_database()` | `bb_backup_database(?PDO $pdo, array $config, string $backupDir, string $prefix = 'db'): array` (`{ok, path, error, skipped}`) |
| `bb_backup_database_sqlite()` | `bb_backup_database_sqlite(?PDO $pdo, array $config, string $backupDir, string $prefix): array` (uses `VACUUM INTO`, WAL-safe) |
| `bb_backup_database_mysql()` | `bb_backup_database_mysql(PDO $pdo, string $backupDir, string $prefix, array $options = []): array` (mandatory consistent snapshot, byte-exact writes, tables/data/dependency-ordered views/triggers export, generated-column-safe INSERTs excluding only `VIRTUAL`/`STORED GENERATED` while preserving `DEFAULT_GENERATED` columns, non-transactional guard, verification footer; no shell dependency) |
| `bb_backup_list_all()` / `bb_backup_usage()` | `bb_backup_list_all(string $backupDir): array` / `bb_backup_usage(string $backupDir): array` |
| `bb_backup_find()` / `bb_backup_delete_entry()` | lookup by basename / delete one artifact (core directory + manifest or DB file) |
| `bb_backup_prune()` | `bb_backup_prune(string $backupDir, int $keepCount = 5, int $keepDays = 30): array` (keeps newest complete backups per type plus recent ones) |

A failed, short, empty or incomplete backup returns `ok: false` and aborts the caller; no partial backup file is left behind. A full backup→restore integration test runs in the MySQL/MariaDB CI matrix.

## 20. Changes in 1.3.1

- **Email queue:** `queue_email()` schedules processing automatically; `process_email_queue()` accepts an optional sender callback for tests, uses atomic claims/stale recovery/backoff, deletes delivered rows and clears exhausted bodies; `bb.php email-queue [limit]` provides optional cron processing.
- **2FA:** `bb_verify_second_factor()` enforces TOTP replay protection or consumes a hashed one-time recovery code; disabling requires a current code; enable/disable bump `session_version`; login fails closed when enabled without a secret.
- **Moderation:** merge rejects restricted threads with different owners; split rejects restricted threads whose first comment has another author and keeps hidden/pending opening comments restricted; copy/split preserve `is_sticky`/`is_locked`; specific moderation permissions are authoritative over `moderation.manage` for roles that define them.
- **Database:** SQLite FK rebuild preserves `sqlite_sequence` and rolls back on index/trigger errors; verified backups are required before updates/migrations.
- **Search/comments/UI:** `fetch_threads()` falls back to LIKE on FTS errors, short tokens or searches with `total === 0` (empty later pages do not trigger fallback); expanded nested replies advance with `reply_chunk` and the link hides at `nested_replies_max_chunks` (default 100); the admin header warns when no canonical `app_url`/`base_url` is configured.
- **Also in 1.3.1:** email queue stale/exhausted max-attempt rows become failed with cleared bodies, the claim re-checks `available_at` and uses a per-message claim timestamp; 2FA recovery codes are 12 characters, stored with `password_hash()` (legacy SHA-256 still accepted) and can be regenerated via `totp_action=regenerate_recovery`; `20261221_sqlite_sequence_floor.php` raises lowered SQLite counters to `MAX(pk)`; MySQL backup exports dependency-ordered views, triggers and generated-column tables (preserving `DEFAULT_GENERATED` timestamp defaults and historical values), rejects non-transactional engines by default and is covered by a restore integration test; automatic DB/core backups use matching retention policies, and Admin → Diagnostics lists usage, downloads (core ZIP verified), deletes and prunes them under the dedicated `backups.manage` permission (`20261222_backups_permission.php`).

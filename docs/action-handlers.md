---
title: Action Handlers
description: Inventory of the core request handlers, their modules and the protections applied.
---
# Action Handlers

**Updated:** 2026-12-19 (version 1.3.1)

Core request handlers live in `src/actions/`. The top-level dispatcher files
(`posts.php`, `users.php`, `content.php`, `misc.php`, `admin.php`) are thin and
include the focused modules. Every handler now returns a `Bulletin\Response`
(or `bool` for legacy dispatching) instead of echoing and calling `die()`/`exit()`;
the router sends the response.

| Module | Lines | Responsibility |
|--------|-------|----------------|
| `src/actions/admin.php` | ~140 | Admin dispatcher + dashboard. |
| `src/actions/admin/settings.php` | ~205 | Site settings, canonical URL, SMTP, image upload. |
| `src/actions/admin/moderation.php` | ~692 | Moderate, front-moderate, split, merge, copy, move, duplicate. |
| `src/actions/admin/users.php` | ~368 | Roles, user CRUD, ban/unban/suspend, disconnect. |
| `src/actions/admin/categories.php` | ~84 | Category CRUD and ordering. |
| `src/actions/admin/langs.php` | ~214 | Language management. |
| `src/actions/admin/plugins.php` | ~120 | Plugin management, safe-mode toggle. |
| `src/actions/admin/themes.php` | ~85 | Theme management. |
| `src/actions/admin/catalog.php` | ~190 | Extension catalog (catalog-only via CatalogResolver, disk manifest version reconciliation). |
| `src/actions/admin/updates.php` | ~188 | Core/extension updates. |
| `src/actions/admin/diagnostics.php` | ~215 | System diagnostics, orphan-upload preview/cleanup, permission-gated backup management/download. |
| `src/actions/posts.php` | ~42 | Posts dispatcher. |
| `src/actions/posts-thread.php` | ~489 | Thread view, bounded nested replies, watch/unwatch, image upload. |
| `src/actions/posts-new.php` | ~96 | New thread creation. |
| `src/actions/posts-edit.php` | ~461 | Reply, edit/delete post, edit/delete thread, attachment cleanup. |
| `src/actions/users.php` | ~805 | Login (optional TOTP), register, verify, profile/2FA, password reset, logout-others. |
| `src/actions/content.php` | ~134 | Search (FTS with LIKE fallback), category view, download. |
| `src/actions/misc.php` | ~44 | Markdown preview, mention autocomplete. |

## Handler inventory

### Posts / threads (`posts-thread.php`, `posts-new.php`, `posts-edit.php`)

| Function | Signature |
|----------|-----------|
| `handle_thread_view()` | `(array $params = []): Response` |
| `handle_upload_image()` | `(): Response` |
| `handle_watch()` / `handle_unwatch()` | `(): Response` |
| `handle_new_thread()` | `(string $method): Response` |
| `handle_reply_post()` | `(): Response` |
| `handle_edit_post()` | `(string $method, array $params = []): Response` |
| `handle_edit_thread()` | `(string $method, array $params = []): Response` |
| `handle_delete_post()` | `(array $params = []): Response` |
| `handle_delete_thread()` | `(array $params = []): Response` |

### Users (`users.php`)

| Function | Signature |
|----------|-----------|
| `handle_login()` | `(string $method): Response` |
| TOTP second factor | `totp_code` accepts a 6-digit TOTP (replay-protected per time step) or one-time recovery code when `users.totp_enabled = 1`; enabled without a secret fails closed |
| `handle_register()` | `(string $method): Response` |
| `handle_logout()` | `(): Response\|bool` |
| `handle_logout_others_post()` | `(): Response\|bool` |
| `handle_verify_email()` | `(): Response` |
| `handle_profile()` | `(array $params = []): Response` |
| `handle_edit_profile()` | `(string $method): Response` (also handles `totp_action=enable|disable`: enable generates one-time recovery codes; disable requires password + current TOTP/recovery code and bumps other sessions) |
| `handle_remove_avatar()` | `(string $method): Response` |
| `handle_forgot_password()` | `(string $method): Response` |
| `handle_reset_password()` | `(string $method): Response` |

### Content & misc (`content.php`, `misc.php`)

| Function | Signature |
|----------|-----------|
| `handle_search()` | `(): Response` |
| `handle_category()` | `(array $params = []): Response` |
| `handle_download()` | `(array $params = []): Response` |
| `handle_markdown_preview()` | `(): Response` |
| `handle_mention_users()` | `(): Response` |

### Admin (`admin.php` + `admin/*`)

| Function | Signature |
|----------|-----------|
| `handle_admin_dashboard()` | `(): Response` |
| `handle_admin_settings_get()` / `handle_admin_settings_post()` | `(): \Bulletin\Response\|bool` / `(): ?string` |
| `handle_admin_smtp_get()` / `handle_admin_smtp_post()` | `(): Response` / `(): ?string` |
| `handle_admin_upload_site_image()` / `handle_admin_get_images()` | `(): Response` |
| `handle_admin_moderation_get()` | `(): Response` |
| `handle_moderate_post()` | `(array $params = []): Response` |
| `handle_frontend_moderate_post()` | `(): Response` |
| `handle_split_thread_post()` / `handle_merge_thread_post()` | `(): Response` |
| `handle_admin_roles_get()` / `handle_admin_roles_action_post()` | `(): Response` |
| `handle_admin_users_get()` / `handle_admin_user_edit()` | `(): Response\|bool` / `(string $method, array $params = []): Response\|bool` |
| `handle_admin_create_user_post()` / `handle_delete_user_post()` | `(): Response\|bool` |
| `handle_admin_ban_user_post()` / `handle_unban_user_post()` / `handle_suspend_user_post()` | `(): Response\|bool` |
| `handle_admin_disconnect_user_post()` | `(): \Bulletin\Response\|bool` |
| `handle_admin_categories()` / `handle_delete_category_post()` / `handle_update_category_order_post()` | `(): Response` |
| `handle_admin_langs()` | `(string $method)` |
| `handle_admin_diagnostics_get()` | `(GET preview, POST cleanup_uploads): Response` |
| `handle_admin_plugins()` / `handle_admin_themes()` | `(string $method): Response` |
| `handle_admin_catalog()` | `(string $method): Response` |
| `handle_admin_updates()` | `(string $method): Response` |

## Protections

Every state-changing handler applies CSRF validation and (since 0.9.0) a rate
limit. Sensitive actions fail **closed** when the limiter cannot operate. The
rate-limit actions and windows are listed in
[Configuration → Rate Limiting](configuration#rate-limiting-security-hardening).

| Operation | CSRF | Auth | Rate limit | Authorization |
|-----------|------|------|------------|---------------|
| Login / register / password reset | yes | guest | yes | login rate-limited per IP, normalized account and combined; optional TOTP second factor |
| Create thread / reply | yes | auth | yes | `can_post_in_category()` (`allowed_roles`) for both new threads and replies |
| Edit / delete post / thread | yes | auth | yes | owner or `AuthZ`; locked check via `bb_thread_is_locked()` |
| Upload image / edit profile / remove avatar | yes | auth | yes | self; 2FA changes require current password |
| Watch / unwatch | yes | auth | yes | self |
| Admin settings / user / category / plugin / theme / update actions | yes | admin | yes | `admin` middleware + handler `bb_require_permission()` (`settings.manage`, `users.*`, `roles.manage`, `categories.manage`, `plugins.manage`, `themes.manage`, `langs.manage`, etc.). Role changes require `roles.manage`, status changes `users.ban`, granting admin is admin-only. |
| `/admin/moderate`, `/admin/front-moderate`, `/admin/split-thread`, `/admin/merge-thread` | yes | admin | yes | `admin` middleware + action permission (`threads.approve/delete/lock/sticky/move/copy/split/merge`); `moderation.manage` only gates legacy umbrella-only roles |
| `POST /moderate/{id}` | yes | auth | yes | `can:moderation.manage` route gate + action-specific moderation permission (`index.php:244-246`) |
| `POST /admin/diagnostics` (orphan cleanup) | yes | admin | yes | `admin` middleware + `settings.manage` |
| `POST /admin/diagnostics` (delete/prune backups) and `GET /admin/diagnostics/backup-download` | yes | admin | yes | `admin` middleware + `backups.manage` |

Moderation handlers (`split`, `merge`, `copy`, `move`, `delete`) preserve source threads, post IDs, nesting and attachments; merge selects the target by `target_thread_id`, rejects operations that widen visibility or expose hidden/pending threads, and rejects merging restricted (private/followers-only) threads owned by different authors; split rejects restricted threads when the first selected comment has a different author and keeps hidden/pending opening comments restricted. `bb_update_thread_flags()` updates independent `is_sticky`/`is_locked` flags while keeping legacy `status` in sync; copy/split preserve both flags.

## History

Earlier versions used 49 `die()` and 3 `exit()` calls in the handlers and
returned `bool` from every routing callback. That legacy control flow has been
removed; only `Response`-based returns (and a single binary-download path) remain.

---
title: Localization
description: bulletinbored documentation
---
# Localization (i18n)

The forum includes a basic translation system managed from the admin dashboard.

1. Create translation files in `lang/` (e.g., `lang/en.json`, `lang/it.json`)
2. Each file is a JSON object of key => translated string
3. Go to **Admin → Languages** to configure:
   - **Default Language**: the language used by default
   - **Available Languages**: derived from the installed `lang/*.json` files; the page saves the list it finds
4. Use `t('key')` in views and code to output translated strings

The forum ships with English (`lang/en.json`). Additional languages can be added as `lang/<code>.json` and enabled in **Admin → Languages** (see `views/admin_langs.php`). When a key is missing at runtime, `t()` returns the key itself, so every key used in code must exist in `lang/en.json` (and preferably keep all locales in the `bulletinbored/langs` mirror in sync: `en`, `it`, `de`, `fr`, `es`).

New strings in 1.3.0 include two-factor authentication (`totp_*`, `two_factor_*`), canonical URL settings (`app_url`, `base_path`), orphan-upload cleanup, progressive replies (`show_more_replies`), permission labels (`can_access_admin`, `can_manage_*`, …) and localized password-reset/verification e-mail text. 1.3.1 adds recovery-code/replay/configuration strings (`totp_or_recovery_code`, `totp_recovery_codes_title`, `totp_recovery_codes_hint`, `totp_replayed`, `totp_configuration_error`) and the admin `app_url_missing_warning` notice, plus `regenerate_recovery_codes` and `totp_recovery_codes_regenerated`, the backup-management UI keys (`backup_*`, `type_core`, `type_database`, `no_backups`) and the `can_manage_backups` permission label.

## Translation File Format

Each language file is a JSON object mapping string keys to string values:

```json
{
    "site_name": "bulletinbored",
    "home": "Home",
    "login": "Login",
    "logout": "Logout"
}
```

Uploaded language files are validated as a JSON object of string keys/values; a PHP file is no longer accepted (translation files are parsed as data, never executed).

## Using Translations

In views and `index.php`:

```php
<?= t('home') ?>
```

With parameters (placeholders use `{name}`):

```php
<?= t('reply_notification_subject', ['title' => $threadTitle]) ?>
<?= t('username_too_long', ['max' => 30]) ?>
```

Plugins and themes can ship their own translations and read them through scoped helpers:

```php
// plugins/editbored/lang/en.json -> pt('editbored', 'bold')
<?= pt('editbored', 'bold') ?>

// themes/freshbored/lang/en.json -> tt('freshbored', 'some_key')
<?= tt('freshbored', 'some_key') ?>
```

A plugin reads `plugins/<folder>/lang/<lang>.json`; a theme reads `themes/<folder>/lang/<lang>.json`. The files are loaded into separate `plugin:<name>` and `theme:<name>` scopes before plugin init hooks run (`src/bootstrap.php`, `lib/PluginManager.php`, `lib/ThemeManager.php`).

## Managing Languages

- Upload a new language as a single `.json` file from **Admin → Languages** (`views/admin_langs.php`). A ZIP is not accepted.
- Install or update a language from the official remote repository: enter the language code and a repository download URL. Only URLs from the official language repository (GitHub `bulletinbored/langs`) or the configured language mirror are allowed, and the downloaded content must be a valid JSON object (`src/actions/admin/langs.php`).
- Delete installed language files from **Admin → Languages** (except the default language).
- When adding a key to core code: add the English value to `lang/en.json`, mirror it to the other locale files in the `bulletinbored/langs` repository, and keep placeholder names (`{max}`, `{title}`, …) identical across translations. The language manager stores local checksums in `data/lang-meta.json` so mirror updates are detected.

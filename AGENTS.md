# AGENTS.md

## Cursor Cloud specific instructions

### Overview

This is **AVBook**, a Laravel 5.8 PHP application (media catalog). It uses MySQL as its database and Bootstrap/jQuery/Vue.js for the frontend.

### System Requirements

- **PHP 7.4** (from `ppa:ondrej/php`) with extensions: pdo, pdo_mysql, mbstring, xml, json, bcmath, curl, zip, gd
- **Composer** (PHP dependency manager)
- **MySQL 8.0** (database)
- **Node.js 14** (for frontend asset compilation via Laravel Mix 4 — use nvm)

### Key Gotchas

1. **Composer 2 + Laravel 5.8 incompatibility**: After `composer install`, the `package:discover` post-autoload script fails because Composer 2 changed `installed.json` format (packages now nested under `"packages"` key). Fix by patching `vendor/laravel/framework/src/Illuminate/Foundation/PackageManifest.php` line ~116: change `$packages = json_decode(...)` to extract `['packages']` from the decoded array if the key exists. Then run `php artisan package:discover`.

2. **webpack.mix.js missing**: The repo does not include `webpack.mix.js`. Create it for frontend builds:
   ```js
   const mix = require('laravel-mix');
   mix.js('resources/js/app.js', 'public/js')
      .sass('resources/sass/app.scss', 'public/css');
   ```
   Pre-compiled assets exist in `public/css/app.css` and `public/js/app.js`, so this is only needed if modifying frontend source.

3. **Node version**: Laravel Mix 4 requires Node.js 14. Use `nvm use 14` before running `npm ci` or `npm run dev`.

4. **Vue version mismatch**: If `vue-template-compiler` gets auto-installed at a newer version than `vue`, install matching version: `npm install vue-template-compiler@2.6.10 --save-dev`.

5. **Feature test pre-existing failure**: `tests/Feature/ExampleTest.php` expects HTTP 200 from `/`, but the route returns 302 (redirect to `/censored?`). This is a pre-existing issue.

### Running Services

- **MySQL**: `sudo mysqld --user=mysql --datadir=/var/lib/mysql &` (ensure `/var/run/mysqld` exists with mysql ownership)
- **Laravel dev server**: `php artisan serve --host=0.0.0.0 --port=8000`

### Database

- Database: `avbook`, User: `avbook`, Password: `avbook` (configured in `.env`)
- Run migrations: `php artisan migrate`

### Common Commands

| Task | Command |
|---|---|
| Install PHP deps | `composer install` |
| Install JS deps | `nvm use 14 && npm ci` |
| Build frontend | `nvm use 14 && npm run dev` |
| Run tests | `vendor/bin/phpunit` |
| Start dev server | `php artisan serve --host=0.0.0.0 --port=8000` |
| Run migrations | `php artisan migrate` |

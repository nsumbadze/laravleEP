# Laravel + Vue

My starting point for Laravel 12 projects with Vue 3, Inertia and Tailwind.

## Local setup

You'll need PHP 8.2+ with SQLite, Composer 2 and Node 22.12+.

```sh
cp .env.example .env
composer install
php artisan key:generate
touch database/database.sqlite
php artisan migrate
npm ci
composer run dev
```

Open http://127.0.0.1:8000. The home page is in `resources/js/Pages/Home.vue`.

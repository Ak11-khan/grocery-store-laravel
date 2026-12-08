# Grocery Store (Laravel version)

This is the Laravel rebuild of my plain PHP project, [grocery-store-php](https://github.com/Ak11-khan/grocery-store-php).

I first built the grocery store with plain PHP and MySQL. Then I started rebuilding it in Laravel to learn the framework: routes, controllers, Eloquent models, migrations and Blade layouts.

**Status:** work in progress. The admin panel is mostly done. The customer pages are not moved over yet.

![Brands page](docs/screenshots/brands.png)

## What works

| Admin area | Add | List | Edit |
|---|:---:|:---:|:---:|
| Products | ✅ | ✅ | ⏳ |
| Brands | ✅ | ✅ | ✅ |
| Categories | ✅ | ✅ | ✅ |
| Users | ✅ | ✅ | ⏳ |

- One shared admin layout (Blade `@extends` / `@section`)
- Form validation with error and success messages
- Product image upload

## Still to do

- Edit pages for products and users, and delete buttons
- Customer pages: home, product details, search, cart (still plain PHP copies in `resources/views/publics`)
- Login and middleware to protect the admin area

## PHP version vs Laravel version

| | grocery-store-php | This repo |
|---|---|---|
| Pages | One PHP file per page | Routes + controllers + Blade views |
| Database | `mysqli` queries | Eloquent models + migrations |
| Layout | Copied into each page | One shared layout |

## Screenshots

*Screens shown with demo data.*

| Brands | User registration |
|---|---|
| ![Brands](docs/screenshots/brands.png) | ![User registration](docs/screenshots/user-registration.png) |

## Tech stack

Laravel 10, PHP 8.1, MySQL, Blade

## Run it locally

```bash
git clone https://github.com/Ak11-khan/grocery-store-laravel.git
cd grocery-store-laravel

composer install
cp .env.example .env
php artisan key:generate
```

Set your database name, user and password in `.env`, then:

```bash
php artisan migrate
php artisan storage:link
php artisan serve
```

Open http://localhost:8000/admin

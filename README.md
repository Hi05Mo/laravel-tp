# TP Laravel

## Description
This project is a practical introduction to Laravel framework.

## Technologies
- PHP
- Laravel
- MySQL
- Blade

## Features
- Routes and Controllers
- Blade Views
- Database connection
- CRUD operations using Eloquent ORM

## Installation

```bash
git clone https://github.com/Hi05Mo/laravel-tp.git
cd tp-laravel
composer install
```

Create a `.env` file:

```bash
cp .env.example .env
php artisan key:generate
```

Configure your database in `.env`, then run:

```bash
php artisan migrate
php artisan serve
```

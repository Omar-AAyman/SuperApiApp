# SuperApiApp

A small Laravel 10 REST API for personal task lists. Users register, log in with a Laravel Sanctum token, and manage only their own tasks.

## Features

- Register, login and logout with Sanctum personal access tokens
- Task CRUD (`/api/tasks`) scoped to the authenticated user
- Form Request validation and a shared JSON response trait (`HttpResponses`)

## Endpoints

| Method | Path | Auth |
| --- | --- | --- |
| POST | `/api/register` | — |
| POST | `/api/login` | — |
| POST | `/api/logout` | Bearer token |
| GET / POST | `/api/tasks` | Bearer token |
| GET / PUT / DELETE | `/api/tasks/{task}` | Bearer token |

## Run locally

```bash
composer install
cp .env.example .env
php artisan key:generate
php artisan migrate
php artisan serve
```

## Stack

PHP 8.1 · Laravel 10 · Laravel Sanctum · MySQL

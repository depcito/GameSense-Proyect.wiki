# Coding Rules

These rules are based on how GameSense has been built so far (code, commits and branches). Every push must follow them, together with the Architecture and [Interesting Features](Interesting-Features) pages. If a teammate pushes code that breaks a rule, point them to this page.

## Controllers

1. Never use `echo`, `dd()` or `var_dump()` in a controller. Always return a `view()`, a `redirect()` or a JSON response.
2. Controllers only coordinate: validate the request, call the models and return a response. Business logic that belongs to an entity goes in the model (for example `Order::cancel()`).
3. Always send data to views in a single `$viewData` array with a `title` key: `view('product.index', ['viewData' => $viewData])`.
4. Declare the return type of every method (`View`, `RedirectResponse`, `JsonResponse`).
5. Validate every request with `$request->validate()` before using its data.
6. Never trust prices or totals sent by the user. Read them from the database.
7. Any operation that changes several tables must run inside `DB::transaction()`.
8. Texts and titles must come from translation files with `__()`, never hardcoded.
9. Admin controllers live in `app/Http/Controllers/Admin`, API controllers in `Api`.

## Models

1. Every model keeps the attributes documented in a comment block at the top of the class.
2. Access attributes only through getters and setters (`getTitle()`, `setStock()`), not directly in controllers or views.
3. Relationships are declared in the model (`hasMany`, `belongsTo`) with their return type.
4. Constants are used for fixed values (`Order::STATUS_PAID`, `Payment::METHODS`), never repeated strings.
5. Define `$fillable` in every model.
6. Every change to a table is a new migration. Never edit a migration that is already in `main`.
7. Statuses, methods and similar values shown to the user are translated with `EnumLabel`.

## Views

1. All views are Blade files (`.blade.php`).
2. Storefront views extend `layouts.app` and admin views extend `admin.layout`.
3. Never open or close `<?php ?>` inside a view. Use Blade directives (`@if`, `@foreach`, `@forelse`, `{{ }}`).
4. Views only display data. They never query the database or call models statically.
5. Use `{{ }}` to print values (it escapes HTML). Avoid `{!! !!}`.
6. Always use `route('name')` to build links, never hardcoded URLs.
7. Every form includes `@csrf` and uses `@method` for PUT/DELETE.
8. No hardcoded text: use translation keys (`__('product/index.title')`).
9. Views are organized in one folder per entity (`product/`, `order/`, `admin/product/`).

## Routes

1. Every route points to a controller method. No logic inside `routes/*.php`.
2. Every route has a name (`->name('product.show')`) and uses the format `entity.action`.
3. Routes that need a logged-in user go inside `Route::middleware('auth')`.
4. Admin routes go in `routes/admin.php` (prefix `/admin`, middleware `admin`). API routes go in `routes/api.php`.
5. Routes that receive an `{id}` should use `whereNumber('id')` when needed.
6. Use the correct HTTP verb: `GET` to read, `POST` to create, `PUT` to update, `DELETE` to remove.

## Database and Security

1. Never commit the `.env` file. Use `.env.example`.
2. Passwords are always hashed. Never store them as plain text.
3. Protected pages use the `auth` or `admin` middleware.
4. Never write raw SQL with user input. Use Eloquent.

## Translations

1. Every new text is added in both languages: `lang/es` and `lang/en`.
2. The translation files mirror the folder structure of the views and controllers.

## Tests

1. Every new feature includes tests in `tests/Feature` (or `tests/Unit` for models).
2. Run `php artisan test` before pushing. A push with failing tests must not be merged.

## Code Style

1. Run Laravel Pint before committing.
2. Classes use `PascalCase`, methods and variables use `camelCase`, tables use plural `snake_case`.
3. Use the `Interfaces` + `Providers` pattern when a service can change (for example `ImageStorage`).

## Git

1. Work in a branch per feature (`order`, `payment`, `review`, `Lang-EN`) and merge it into `main`. Never push directly to `main`.
2. Commit messages are short, in English and in the imperative: `Add shopping cart`, `Fix import style in locale tests`.
3. Keep each commit focused on one change.
4. Merge `main` into your branch before merging your branch into `main`.

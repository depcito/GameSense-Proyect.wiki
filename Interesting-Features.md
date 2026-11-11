# Interesting Features

These are the four most interesting features of GameSense and where each one starts in the code.

## 1. Atomic checkout

When a user confirms a purchase, the whole process runs inside a single database transaction. Products are locked and their stock is validated again, then the order and its items are created, the stock is reduced, and the payment is registered. Prices are always taken from the products, never from the request. If anything fails, nothing is saved.

| File | Starts at |
|------|-----------|
| `app/Http/Controllers/CheckoutController.php` | Line 45 (`save`), transaction at line 62 |
| `app/Models/Payment.php` | Line 34 (`register`) |

## 2. Order cancellation with refund

A paid order can be cancelled. The order is locked, the stock of every item goes back to its product, the payment is marked as refunded and the order is marked as cancelled, all in one transaction.

| File | Starts at |
|------|-----------|
| `app/Models/Order.php` | Line 170 (`canBeCancelled`) and line 175 (`cancel`) |
| `app/Http/Controllers/OrderController.php` | Line 44 (`cancel`) |

## 3. Multi-language support (Spanish / English)

The visitor can switch the language of the site. The choice is stored in the session and applied on every request by a middleware. Values stored in the database (statuses, payment methods, formats, types) are also translated.

| File | Starts at |
|------|-----------|
| `app/Http/Controllers/LocaleController.php` | Line 14 (`update`) |
| `app/Http/Middleware/SetLocale.php` | Line 15 (`handle`) |
| `bootstrap/app.php` | Line 29 (middleware registration) |
| `routes/web.php` | Line 17 (`POST /locale`) |

## 4. Interchangeable image storage

Images are handled through the `ImageStorage` interface, so the storage can be changed without touching the controllers. The service provider binds the interface to the Google Cloud Storage implementation, and a local implementation is also available.

| File | Starts at |
|------|-----------|
| `app/Providers/ImageServiceProvider.php` | Line 11 (`register`), binding at line 13 |
| `app/Utils/ImageGCPStorage.php` | Line 11 (class) |
| `app/Utils/ImageLocalStorage.php` | Line 9 (class) |

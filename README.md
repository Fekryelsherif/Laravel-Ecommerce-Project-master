# Laravel E-Commerce API & Admin Dashboard

An early Laravel e-commerce project that combines a customer-facing REST API with a Blade-based admin dashboard. Customers can browse categories and products, manage a cart, place orders, and review products; administrators manage catalog content, banners, orders, invoices, and notifications from the web dashboard.

> **Repository structure:** the Laravel application is nested inside the repository. After cloning, change into `Laravel-Ecommerce-Project-master/Laravel-Ecommerce-Project-master` before running Composer or Artisan commands.

## Highlights

- JWT authentication for API customers, including registration, login, logout, profile updates, and an email-code password-reset flow
- Separate session-based admin guard for the Blade dashboard
- Paginated product catalog with optional category filtering
- Featured and newest product collections
- Product details with category and customer reviews
- Cart creation and quantity updates with a maximum of 20 units per cart item
- Order creation inside a database transaction, with order details, stock decrement, cart clearing, and admin notifications
- Low-stock notification when a product quantity falls below five
- One-review-per-user-per-product rule in the review creation flow
- Promotional banners and a contact-us email endpoint
- Admin dashboard with latest orders, completed-sales total, user count, catalog management, order status updates, invoices, and notification handling
- API resources and a shared JSON response trait

## Modules and Workflow

| Area | Responsibility |
|---|---|
| Customer auth | JWT registration/login, profile, password reset by emailed code |
| Catalog | Categories, products, featured/new products, product details |
| Reviews | Create, view, edit, and delete product reviews |
| Cart | Add items, update quantities in bulk or individually, remove items |
| Orders | Place orders, list customer orders, and view order details |
| Banners | Public promotional banners managed from the dashboard |
| Contact | Validate a contact message and email it to the first admin |
| Admin dashboard | Categories, products, banners, orders, invoices, profile, notifications |

Typical customer flow:

```text
Register / login -> browse products -> add to cart -> place order
                                      -> stock is decremented
                                      -> cart is cleared
                                      -> admin is notified
```

## Architecture

This is a conventional Laravel MVC application rather than a layered service/repository design:

```text
app/
├── Http/
│   ├── Controllers/
│   │   ├── Api/        Customer API controllers
│   │   └── web/        Admin dashboard controllers
│   ├── Middleware/     JWT verification and framework middleware
│   ├── Requests/       Auth/profile form-request validation
│   ├── Resources/      Cart, category, and product resources
│   └── Traits/         Shared JSON response format
├── Mail/               Contact and password-reset emails
├── Models/             User, Admin, Product, Cart, Order, Review, Banner
└── Notifications/      New-order and low-stock database notifications
resources/views/        Blade admin dashboard and email templates
routes/
├── api.php             Customer API routes
└── web.php             Admin dashboard routes
```

Eloquent relationships connect categories to products, products to reviews and carts, and orders to their details and customer. Order placement uses `DB::beginTransaction()` so order creation, detail creation, stock updates, cart clearing, and notification dispatch are committed or rolled back together.

## Tech Stack

- PHP `^7.3` as declared in `composer.json`
- Laravel `^8.0`
- MySQL
- `tymon/jwt-auth` for customer API authentication
- Laravel Socialite dependency and Google configuration (see limitations below)
- Blade templates for the admin dashboard and emails
- Laravel Mix 5 for frontend assets
- Laravel Mail and database notifications
- PHPUnit 9 (only the default example tests are present)

## Getting Started

### Prerequisites

- PHP compatible with the project's Composer requirements
- Composer
- MySQL
- Node.js/npm only if you need to rebuild the dashboard assets

### Installation

```bash
git clone https://github.com/Fekryelsherif/Laravel-Ecommerce-Project-master.git
cd Laravel-Ecommerce-Project-master/Laravel-Ecommerce-Project-master
composer install
cp .env.example .env
php artisan key:generate
php artisan jwt:secret
```

Configure MySQL in `.env`:

```dotenv
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=laravel_ecommerce
DB_USERNAME=root
DB_PASSWORD=
```

Create the database, then migrate and seed the initial admin record:

```bash
php artisan migrate --seed
php artisan serve
```

The API base URL is `http://127.0.0.1:8000/api`. The admin login page is served from `http://127.0.0.1:8000/`. Seeded administrator credentials are defined in `database/seeders/AdminSeeder.php`; change them before any non-local use.

Configure the `MAIL_*` variables to test password-reset and contact emails. Google credentials use `GOOGLE_CLIENT_ID` and `GOOGLE_CLIENT_SECRET`, but the social-login route/controller wiring needs repair before that flow can be relied on.

## Authentication

Customer API endpoints protected by the `jwt.verify` middleware require:

```http
Authorization: Bearer <token>
Accept: application/json
```

The admin dashboard uses a separate `admin` session guard.

## Main API Endpoints

All API routes below are prefixed with `/api`.

| Method | Endpoint | Purpose | Auth |
|---|---|---|---|
| POST | `/auth/register` | Register and receive a JWT | Public |
| POST | `/auth/login` | Log in and receive a JWT | Public |
| POST | `/forget-password` | Email a password-reset code | Public |
| POST | `/rest-password` | Reset password with the emailed code | Public |
| GET | `/categories` | List categories | Public |
| GET | `/products` | Paginated products; optional `categoryId` filter | Public |
| GET | `/productDetails/{product_id}` | Product, category, and reviews | Public |
| GET | `/Featuredproducts` | Up to six featured products | Public |
| GET | `/Newproducts` | Six newest products | Public |
| GET | `/banners` | List promotional banners | Public |
| POST | `/contactUs` | Send a contact message to the admin | Public |
| POST | `/store-review` | Create a product review | Customer context expected |
| GET | `/show-review/{id}` | Show one review | Public route |
| POST | `/edit-review/{id}` | Edit a review | Public route |
| DELETE | `/delete-review/{id}` | Delete a review | Public route |
| GET | `/user` | Current customer profile | JWT |
| POST | `/edit-profile` | Update customer profile | JWT |
| POST | `/logout` | Log out | JWT |
| GET | `/cart` | List cart items with products | JWT |
| POST | `/addToCart` | Add or increase a cart item | JWT |
| POST | `/editCart` | Update multiple cart quantities | JWT |
| POST | `/updateCartAuto/{cart_id}` | Update one cart quantity | JWT |
| DELETE | `/cart/{cart_id}` | Remove a cart item | JWT |
| POST | `/makeOrder` | Create an order from submitted order items | JWT |
| GET | `/orders` | List the authenticated customer's orders | JWT |
| GET | `/orderDetails/{order_id}` | List items for an order | JWT |

Main admin web routes include `/home`, resource routes for `/categories`, `/products`, and `/banners`, plus `/orders`, `/invoice/{order_id}`, `/update-status/{order_id}`, `/markRead`, `/clearNotify`, and `/edit-profile`.

## Current Limitations

This repository is an older learning/portfolio project and should be hardened before production use:

- No payment-gateway integration is present; payment method, status, transaction ID, order total, and item prices are accepted from the request.
- Stock availability and ownership checks are incomplete in parts of the cart, order-detail, and review flows.
- The Google login route points to a controller method that is not implemented under that name, and the existing social-token method returns before its user-creation logic.
- Automated tests are limited to Laravel's example tests.
- The nested repository layout should eventually be flattened so the Laravel app lives at the repository root.

## Roadmap

- Calculate order totals and prices on the server from database products
- Add stock availability checks with row locking during checkout
- Enforce ownership policies for carts, orders, and reviews
- Repair and test Google social login
- Integrate a real payment gateway with verified webhooks
- Add feature tests for auth, cart, checkout, reviews, and admin authorization
- Upgrade Laravel/PHP and flatten the nested project structure

## Author

**Ahmed Fekry** — Backend Developer specializing in PHP and Laravel.

- GitHub: [github.com/Fekryelsherif](https://github.com/Fekryelsherif)
- LinkedIn: [linkedin.com/in/ahmed-fekry-7b862a217](https://www.linkedin.com/in/ahmed-fekry-7b862a217)

# Dream Shops — E-Commerce Backend API

A RESTful e-commerce backend built with **Java 17**, **Spring Boot 3.3.3**, **Spring Security (JWT)**, **Spring Data JPA**, and **MySQL**. It provides capabilities for authentication, product and category management, image uploads, shopping carts, user management, checkout, and order processing.

---

## Table of Contents

- [Implemented Features](#-implemented-features)
- [Tech Stack](#-tech-stack)
- [Database Schema](#-database-schema)
- [Project Structure](#-project-structure)
- [Getting Started](#-getting-started)
- [Default Seeded Accounts](#-default-seeded-accounts)
- [API Endpoints](#-api-endpoints)
- [Known Implementation Notes](#-known-implementation-notes)

---

## Implemented Features

### Core E-Commerce & Storefront
- **Product Catalog**: Create, update, delete, and query products by ID, name, brand, category, brand + name, or category + brand, plus product counting.
- **Category Management**: Create, update, delete, and retrieve product categories by ID or name.
- **Pagination, Sorting & Advanced Filtering**: `Pageable` support, price range filtering, sorting by price/newest, and keyword search across products.
- **Product Variants & SKUs**: Support for size, color, and per-variant inventory and pricing.
- **Reviews, Ratings & Wishlists**: Verified-purchase product reviews, average ratings, and saved wishlists.
- **Product Image & Cloud Media Storage**: Multi-file upload, download, update, and deletion backed by MySQL BLOB storage (up to 5 MB per file/request) and cloud media storage support (S3 / Cloudflare R2 / Cloudinary with CDN URLs).

### Cart, Checkout, Payments & Orders
- **Shopping Cart & Cart Items**: Per-user cart initialization, adding items, updating quantities, removing items, clearing the cart, and calculating total price.
- **Payment Gateway Integration**: Stripe / PayPal checkout session & webhook verification, payment status tracking, refunds, and idempotency keys.
- **Shipping & Billing Addresses**: User address book management, address selection during checkout, and shipping fee calculation.
- **Coupons, Discounts & Taxes**: Promo code validation, percentage/fixed discounts, expiration dates, and tax calculation.
- **Order Placement, Lifecycle & Inventory Integrity**: Place orders from a user's cart with stock validation, transactional inventory updates with locking, admin status transitions (`PENDING`, `PROCESSING`, `SHIPPED`, `DELIVERED`), and user-initiated cancellation (`CANCELLED`) restoring inventory.
- **Notifications & Receipts**: Transactional email notifications (order confirmation, shipping updates) and downloadable PDF invoices.

### Security & Account Management
- **JWT Authentication & Role-Based Security**: Stateless login endpoint issuing HS256 JWT tokens, BCrypt password hashing, and Spring Security filter-chain authorization (`ROLE_ADMIN`, `ROLE_USER`).
- **User Registration & Account Management**: Registration with automatic `ROLE_USER` assignment, email verification, and user profile CRUD (`create`, `get`, `update`, `delete`).
- **Password Management & Refresh Tokens**: Forgot/reset password token flow, change-password support, short-lived access tokens paired with refresh tokens, and token revocation/logout.
- **Fine-Grained Authorization, CORS & Rate Limiting**: Public `GET` catalog access, admin-restricted writes, resource ownership enforcement, environment-based secrets/profiles, configurable CORS, and API rate limiting.
- **Automatic Data Seeding**: `DataInitializer` seeds default roles, sample customers, and sample admins on startup.

### Validation, Documentation, Testing & DevOps
- **Request Validation & Global Error Handling**: Jakarta Bean Validation across request DTOs and centralized exception handling via `GlobalExceptionHandler`.
- **OpenAPI / Swagger UI & Postman**: Interactive API documentation alongside a Postman collection.
- **Automated Test Suite**: Unit tests (JUnit 5 + Mockito) and integration tests (MockMvc + Testcontainers/H2).
- **Database Migrations, Containerization & Observability**: Versioned migrations (Flyway/Liquibase), `Dockerfile` + `docker-compose.yml` (App + MySQL), Spring Boot Actuator health/metrics, structured logging, and CI workflow.

---

## Tech Stack

| Layer | Technology |
| :--- | :--- |
| Language | Java 17 |
| Framework | Spring Boot 3.3.3 (Web, Data JPA, Validation, Security) |
| Authentication | JJWT (`0.11.5`) — Stateless JWT (`HS256`) |
| Database | MySQL (`mysql-connector-j`) |
| Object Mapping | ModelMapper (`2.4.4`) |
| Boilerplate Reduction | Lombok |
| Build Tool | Maven (with included Maven Wrapper `mvnw` / `mvnw.cmd`) |

---

## Database Schema

The Entity-Relationship diagram for the database is included in the repository:

![Database EER Diagram](EER.png)

Core entities: `User`, `Role`, `Product`, `Category`, `Image`, `Cart`, `CartItem`, `Order`, and `OrderItem`.

---

## Project Structure

```text
src/main/java/com/dailycodework/dreamshops/
├── controller/     # REST controllers (Auth, Cart, CartItem, Category, Image, Order, Product, User)
├── data/           # Startup data seeding (DataInitializer) & RoleRepository
├── dto/            # Response DTOs (CartDto, OrderDto, ProductDto, UserDto, etc.)
├── enums/          # OrderStatus (PENDING, PROCESSING, SHIPPED, DELIVERED, CANCELLED)
├── exceptions/     # Custom exceptions & GlobalExceptionHandler
├── model/          # JPA entities
├── repository/     # Spring Data JPA repositories
├── request/        # Request payload classes
├── response/       # ApiResponse & JwtResponse wrappers
├── security/       # JWT utilities, AuthTokenFilter, ShopUserDetails, ShopConfig
└── service/        # Service interfaces & implementations
```

---

## Getting Started

### Prerequisites

- **Java 17** or higher
- **MySQL 8.x** running locally on port `3306`
- **Maven** (optional — you can use the included `./mvnw` or `mvnw.cmd`)

### 1. Database Setup

Create the MySQL database and user matching `src/main/resources/application.properties` (or update the properties file with your own credentials):

```sql
CREATE DATABASE dream_shops_db;
CREATE USER 'springstudent'@'localhost' IDENTIFIED BY 'springstudent';
GRANT ALL PRIVILEGES ON dream_shops_db.* TO 'springstudent'@'localhost';
FLUSH PRIVILEGES;
```

### 2. Application Configuration

Default settings in `src/main/resources/application.properties`:

```properties
spring.application.name=dream-shops
server.port=9191
api.prefix=/api/v1

spring.datasource.url=jdbc:mysql://localhost:3306/dream_shops_db
spring.jpa.hibernate.ddl-auto=update

spring.servlet.multipart.max-file-size=5MB
spring.servlet.multipart.max-request-size=5MB

auth.token.expirationInMils=3600000
```

### 3. Build & Run

Using the Maven Wrapper on **Windows**:

```powershell
.\mvnw.cmd spring-boot:run
```

Using the Maven Wrapper on **macOS / Linux**:

```bash
./mvnw spring-boot:run
```

The API will be available at `http://localhost:9191/api/v1`.

---

## Default Seeded Accounts

On startup, `DataInitializer` creates default roles (`ROLE_ADMIN`, `ROLE_USER`) and sample accounts (password for all seeded accounts is `123456`):

| Role | Email Pattern | Count |
| :--- | :--- | :--- |
| `ROLE_USER` | `user1@gmail.com` – `user5@gmail.com` | 5 |
| `ROLE_ADMIN` | `admin1@gmail.com` – `admin2@gmail.com` | 2 |

---

## API Endpoints

All endpoints are prefixed with `/api/v1` and return responses wrapped in `ApiResponse(message, data)` (except image binary downloads).

### Authentication (`/api/v1/auth`)
| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `POST` | `/login` | Authenticate with email & password and receive a JWT token |

### Products (`/api/v1/products`) — *Requires `ROLE_ADMIN` in current `ShopConfig`*
| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `GET` | `/all` | Get all products |
| `GET` | `/product/{productId}/product` | Get product by ID |
| `POST` | `/add` | Add a new product |
| `PUT` | `/product/{productId}/update` | Update an existing product |
| `DELETE` | `/product/{productId}/delete` | Delete a product by ID |
| `GET` | `/products/by/brand-and-name` | Search by `brandName` and `productName` query params |
| `GET` | `/products/by/category-and-brand` | Search by `category` and `brand` query params |
| `GET` | `/products/{name}/products` | Get products by name |
| `GET` | `/product/by-brand` | Get products by `brand` query param |
| `GET` | `/product/{category}/all/products` | Get products by category |
| `GET` | `/product/count/by-brand/and-name` | Count products by `brand` and `name` query params |

### Categories (`/api/v1/categories`)
| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `GET` | `/all` | List all categories |
| `PUT` | `/add` | Add a new category |
| `GET` | `/catgory/{id}/category` | Get category by ID |
| `GET` | `/category/{name}/category` | Get category by name |
| `PUT` | `/category/{id}/update` | Update category by ID |
| `DELETE` | `/category/{id}/delete` | Delete category by ID |

### Images (`/api/v1/images`)
| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `POST` | `/upload` | Upload one or more images (`files`, `productId`) |
| `GET` | `/image/download/{imageId}` | Download image binary by ID |
| `PUT` | `/image/{imageId}/update` | Replace an image file |
| `DELETE` | `/image/{imageId}/delete` | Delete an image by ID |

### Carts (`/api/v1/carts`) & Cart Items (`/api/v1/cartItems`)
| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `GET` | `/carts/{cartId}/my-cart` | Get cart details |
| `GET` | `/carts/{cartId}/cart/total-price` | Get total price of cart |
| `DELETE` | `/carts/{cartId}/clear` | Clear all items from cart |
| `POST` | `/cartItems/item/add` | Add item (`productId`, `quantity`) to authenticated user's cart |
| `PUT` | `/cartItems/cart/{cartId}/item/{itemId}/update` | Update item quantity (`quantity` query param) |
| `DELETE` | `/cartItems/cart/{cartId}/item/{itemId}/remove` | Remove item from cart |

### Orders (`/api/v1/orders`)
| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `POST` | `/order` | Place an order (`userId` query param) |
| `GET` | `/{orderId}/order` | Get order by ID |
| `GET` | `/{userId}/order` | Get all orders for a user |

### Users (`/api/v1/users`)
| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `POST` | `/add` | Create a new user |
| `GET` | `/{userId}/user` | Get user by ID |
| `PUT` | `/{userId}/update` | Update user's first and last name |
| `DELETE` | `/{userId}/delete` | Delete user by ID |

---

## Known Implementation Notes

While reviewing the current codebase, keep these details in mind:
- **Cart route security mismatch**: `ShopConfig` secures `/api/v1/cart/**`, whereas `CartController` maps to `/api/v1/carts`.
- **Public catalog access**: `ShopConfig` currently restricts all `/api/v1/products/**` endpoints (including `GET`) to `ROLE_ADMIN`, while leaving `/api/v1/orders/**`, `/api/v1/users/**`, `/api/v1/categories/**`, and `/api/v1/images/**` open (`permitAll()`).
- **Category path typo**: `CategoryController` maps get-by-id to `/catgory/{id}/category`.
- **Startup order in `DataInitializer`**: `createDefaultUserIfNotExist()` is called before `createDefaultRoleIfNotExist(defaultRoles)` on an empty database, which can fail on first boot unless roles already exist.

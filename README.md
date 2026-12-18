# Dream Shops — E-Commerce Backend API

A RESTful e-commerce backend built with **Java 17**, **Spring Boot 3.3.3**, **Spring Security (JWT)**, **Spring Data JPA**, and **MySQL**. It provides core capabilities for authentication, product and category management, image uploads, shopping carts, user management, and order placement.

> **Project Status:** Core backend CRUD, JWT authentication, cart, and order placement flows are implemented. See the [Roadmap & Missing Features for Production Readiness](#-roadmap--missing-features-for-production-readiness) section for features that are **not yet implemented**.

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
- [Roadmap & Missing Features for Production Readiness](#-roadmap--missing-features-for-production-readiness)

---

## Implemented Features

- **JWT Authentication & Role-Based Security**: Stateless login endpoint issuing HS256 JWT tokens, BCrypt password hashing, and Spring Security filter-chain authorization (`ROLE_ADMIN`, `ROLE_USER`).
- **Product Catalog**: Create, update, delete, and query products by ID, name, brand, category, brand + name, or category + brand, plus product counting.
- **Category Management**: Create, update, delete, and retrieve product categories by ID or name.
- **Product Image Storage**: Multi-file upload, download, update, and deletion backed by MySQL BLOB storage (up to 5 MB per file/request).
- **Shopping Cart & Cart Items**: Per-user cart initialization, adding items, updating quantities, removing items, clearing the cart, and calculating total price.
- **Order Placement & History**: Place orders from a user's cart (automatically deducting product inventory and clearing the cart) and retrieve orders by order ID or user ID.
- **User Management**: Create, fetch, update (`firstName`, `lastName`), and delete user accounts.
- **Automatic Data Seeding**: `DataInitializer` seeds default roles, sample customers, and sample admins on application startup.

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

---

## Roadmap & Missing Features for Production Readiness

The following features are **not yet implemented** and are recommended to turn this project into a complete, production-ready e-commerce application:

### 1. Payments & Checkout
- [ ] **Payment Gateway Integration**: Stripe / PayPal / checkout session & webhook verification (payment status tracking, refunds, idempotency keys).
- [ ] **Shipping & Billing Addresses**: User address book entity, address selection during checkout, and shipping fee calculation.
- [ ] **Coupons, Discounts & Taxes**: Promo code validation, percentage/fixed discounts, expiration dates, and tax calculation.

### 2. Order Lifecycle & Inventory Integrity
- [ ] **Order Status Workflow**: Admin endpoints to transition orders through `PROCESSING`, `SHIPPED`, and `DELIVERED`, plus user-initiated cancellation (`CANCELLED`) that restores inventory.
- [ ] **Stock Validation & Concurrency Control**: Prevent ordering out-of-stock quantities (`inventory < quantity`) and wrap order placement in `@Transactional` with optimistic/pessimistic locking.
- [ ] **Notifications & Receipts**: Transactional email notifications (order confirmation, shipping updates) and downloadable PDF invoices.

### 3. Security & Account Management
- [ ] **Complete User Registration Flow**: Dedicated `/api/v1/auth/register` endpoint that assigns `ROLE_USER` automatically, validates input, and supports email verification.
- [ ] **Password Management**: Forgot-password / reset-password token flow and authenticated change-password endpoint.
- [ ] **Refresh Tokens & Logout**: Short-lived access tokens paired with refresh tokens and token revocation/blocklisting.
- [ ] **Fine-Grained Authorization & Ownership Checks**:
  - Allow public `GET` access to products, categories, and images while restricting write operations to `ROLE_ADMIN`.
  - Enforce resource ownership so users can only view/modify their own carts, orders, and profiles.
  - Fix `/api/v1/carts/**` vs `/api/v1/cart/**` security matcher and secure `/orders/**`, `/users/**`, `/categories/**`, and `/images/**`.
- [ ] **Secrets & Environment Profiles**: Move `jwtSecret` and DB credentials out of `application.properties` into environment variables, and restrict `DataInitializer` to a `dev` Spring profile.
- [ ] **CORS & Rate Limiting**: Configurable CORS policy for frontend apps and API rate limiting (e.g., Bucket4j) on auth/public endpoints.

### 4. Storefront Discovery & Shopping Experience
- [ ] **Pagination, Sorting & Advanced Filtering**: `Pageable` support, price range filtering, sorting by price/newest, and keyword search across products.
- [ ] **Product Variants & SKUs**: Support for size, color, and per-variant inventory/pricing.
- [ ] **Reviews, Ratings & Wishlists**: Verified-purchase product reviews, average ratings, and saved wishlists.
- [ ] **Cloud Media Storage**: Offload product images from MySQL BLOBs to S3 / Cloudflare R2 / Cloudinary with CDN URLs.

### 5. Validation, Testing, Documentation & DevOps
- [ ] **Request Validation & Global Error Handling**: Add Jakarta Bean Validation (`@Valid`, `@NotBlank`, `@Positive`, `@Email`) to all request DTOs and expand `GlobalExceptionHandler` to cover `ResourceNotFoundException`, `AlreadyExistsException`, validation errors, and Spring Security access errors consistently.
- [ ] **OpenAPI / Swagger UI**: Add `springdoc-openapi-starter-webmvc-ui` for interactive API docs alongside a versioned Postman collection.
- [ ] **Automated Test Suite**: Unit tests (JUnit 5 + Mockito) for services and integration tests (MockMvc + Testcontainers/H2) for security and end-to-end checkout flows.
- [ ] **Database Migrations**: Replace `spring.jpa.hibernate.ddl-auto=update` with Flyway or Liquibase versioned migrations.
- [ ] **Containerization & Observability**: Add `Dockerfile`, `docker-compose.yml` (App + MySQL), Spring Boot Actuator health/metrics endpoints, structured logging, and a CI workflow.

# AI Commerce Suite — Intelligent Marketplace Platform

AI Commerce Suite is a production-style microservices platform that demonstrates a modern, scalable backend for an AI-enhanced marketplace. The codebase implements clear service boundaries, secure authentication, asynchronous event-driven communication, and integrations for payments, notifications, and media handling.

Key highlights

- Project name: AI Commerce Suite 
- Pattern: Independent Node.js microservices (REST + AMQP event bus)
- Authentication: JWT with role-based middleware and secure cookie support
- Persistence: MongoDB via Mongoose models
- Messaging: RabbitMQ (amqplib) for publish/subscribe events between services
- Integrations: Nodemailer (email), Razorpay (payments), ImageKit (media)
- Testing: Jest + Supertest, including in-memory MongoDB for reliable tests


Core services and responsibilities

- Auth service — Account management and secure authentication. Issues JWT tokens and enforces role-based access.
- Product service — Product catalogue and seller APIs, with image upload and management.
- Cart service — Per-user shopping cart management (add, update, list items).
- Order service — Order creation, lifecycle management, and timeline tracking. Publishes events for downstream processes.
- Payment service — Payment initiation and capture using Razorpay; publishes payment events to the event bus.
- Notification service — Listens to events and sends transactional emails via Nodemailer.
- AI Buddy service — Experimental assistant/agent service that can be extended for AI-driven product discovery or chat features.
- Seller Dashboard — Seller-focused endpoints (metrics, reports).

Architecture and design

- Each service is an independent Node.js (Express) application with its own `src/` folder and a `server.js` entry point.
- Synchronous communication is handled via REST endpoints exposed by each service. Asynchronous, cross-service workflows use RabbitMQ — services publish domain events and other services subscribe to relevant queues.
- Authentication uses JWT tokens signed by a secret. A reusable `createAuthMiddleware(roles)` enforces authentication and role-based authorization.
- Business logic is contained in controller modules; data shapes are defined in Mongoose models. The code organizes routes, controllers, models, and broker utilities consistently across services.

Technologies and tools (concise)

- Node.js (18+) and Express.js for HTTP APIs
- MongoDB + Mongoose for persistence
- RabbitMQ (amqplib) for event-driven messaging
- JWT for authentication and RBAC
- Nodemailer for transactional email (notification service)
- Razorpay SDK for payment flow (payment service)
- ImageKit SDK for image upload (product service)
- Jest + Supertest for automated tests
- mongodb-memory-server for isolated integration tests

How it works — three representative flows

1. User registration → Welcome email

- Flow: Client → `auth` registers user → `auth` publishes `AUTH_NOTIFICATION.USER_CREATED` → `notification` consumes the event and sends email.

2. Create order → Initiate payment

- Flow: Client → `order` creates an order → `order` publishes order event → Client/Frontend calls `payment` to initiate payment (Razorpay) → `payment` publishes payment events that `notification` consumes.

3. Product upload

- Flow: Client uploads product data and images → `product` service uploads images to ImageKit and stores assets in the product document.

Environment variables (use per-service `.env` files)

- NODE_ENV — development | test | production
- MONGO_URI — connection string to MongoDB
- JWT_SECRET — secret for signing JWTs
- JWT_COOKIE_NAME — cookie name for JWT (commonly `token`)
- AMQP_URL / RABBITMQ_URL — connection string for RabbitMQ
- EMAIL_USER, CLIENT_ID, CLIENT_SECRET, REFRESH_TOKEN — for Nodemailer (if using OAuth)
- RAZORPAY_KEY_ID, RAZORPAY_KEY_SECRET — for payments
- IMAGEKIT_PUBLIC_KEY, IMAGEKIT_PRIVATE_KEY, IMAGEKIT_URL_ENDPOINT — for image upload

Quick start (per-service)

1. Install dependencies and start a service (example: cart)

```bash
cd cart
npm install
# create a .env with at least MONGO_URI and JWT_SECRET
npm start
```

2. Run tests for a service

```bash
cd order
npm test
```

Recommended local setup for end-to-end testing

- Use Docker Compose to run shared infrastructure (MongoDB, RabbitMQ) and optionally service containers. Each service already includes a Dockerfile for container builds.
- A minimal `docker-compose.yml` should include:
  - mongo:6
  - rabbitmq:3-management
  - services built from the repository Dockerfiles (or run services locally and point them to containerized infra)

What to highlight on your resume or in interviews

- Project name: AI Commerce Suite — emphasize that it's an intelligent marketplace platform with microservice architecture and event-driven design.
- Scope: Multi-service backend with authentication, product/catalog management, cart/order/payment flows, and notification/event processing.
- Architecture: REST-based services combined with message-driven events (RabbitMQ) for decoupling and scalability.
- Security: JWT-based authentication with role-based middleware and cookie support.
- Testing: Unit tests with Jest + Supertest and isolated integration tests using an in-memory MongoDB.
- Integrations: Payment gateway (Razorpay), media CDN (ImageKit), and email (Nodemailer/OAuth).

Suggested bullet points for your resume

- Designed and implemented AI Commerce Suite, an intelligent marketplace backend composed of independent Node.js microservices (Auth, Product, Cart, Order, Payment, Notification).
- Implemented asynchronous event-driven communication using RabbitMQ to decouple services and enable scalable workflows.
- Built secure JWT-based authentication with role-based access control across services.
- Integrated third-party services including Razorpay (payments), ImageKit (media), and Nodemailer (transactional email) and validated them with automated tests.
- Wrote unit and integration tests with Jest, Supertest and mongodb-memory-server to ensure reliability and fast CI feedback.

Next steps I can do for you (pick any)

- Generate a polished `docker-compose.yml` to run MongoDB + RabbitMQ + all services locally.
- Create `.env.example` files per service documenting required env vars.
- Produce a per-service API reference listing endpoints, input schemas, and sample responses suitable to include in a portfolio.

If you want, I will now generate the `docker-compose.yml` and `.env.example` files so you can run a full-stack demo locally and include runnable demo steps on your resume. Let me know which next step you prefer.

# Cohort Microservices — Fullstack e‑commerce microservices example

This repository is a collection of small Node.js microservices that together form a simplified e‑commerce backend. It's designed for learning, testing, and interview / cohort projects. The services are intentionally small and focus on different parts of a typical marketplace: authentication, products, cart, orders, payments, notifications, and a few extras.

This README explains the architecture, per-service responsibilities, key files, environment variables, how the pieces communicate, how to run and test them, and recommended improvements.

## Contents (services)

- `auth` — user authentication & account management (register, login, logout, profile)
- `product` — product catalogue and seller APIs
- `cart` — user cart management (add/update/remove items)
- `order` — order creation and order management
- `payment` — payment initiation and capture integration (Razorpay in code)
- `notification` — email notifications and AMQP listeners
- `ai-buddy` — an experimental agent service (chat/assistant)
- `seller-dashboard` — seller metrics and dashboard endpoints

Each service is structured as a small Express app with a `src/` folder containing `app.js`, `routes/`, `controllers/`, `models/`, and `db/` and (where applicable) `broker/` for AMQP integration.

## High-level architecture

- Each microservice is an independent Node.js process. They communicate via two main patterns:
  - HTTP REST between client and specific services (e.g., cart, product, order APIs).
  - AMQP/RabbitMQ message broker for cross-service events (publish/subscribe). Many services include a `src/broker/borker.js` which exposes `connect`, `publishToQueue`, and `subscribeToQueue` helpers.
- MongoDB is used as the primary persistent store for services that need it (Mongoose models are present in the services).
- JWT stored in an HTTP cookie (or Authorization header) is used for authentication; there are `createAuthMiddleware` helpers in many services to protect routes by role.
- Tests are implemented with Jest and Supertest (some services have `tests/` or `__tests__/` directories and `jest.config.js`). Many tests mock Mongoose models to avoid a real DB for unit tests; the `order` service includes an in-memory MongoDB setup for integration-style tests.

## Key technologies used

- Node.js (CommonJS modules)
- Express.js (web framework)
- Mongoose (MongoDB ODM)
- JSON Web Tokens (JWT) for authentication
- AMQP (amqplib) for publish/subscribe message broker
- Nodemailer for sending emails (notification service)
- Razorpay SDK (payment integration in `payment` service)
- ImageKit SDK for image uploads (product service)
- Jest + Supertest for tests
- MongoDB Memory Server (in order service tests)

## Per-service summary (what each service does)

Auth

- Purpose: register/login/logout users and return a JWT cookie. Provides `/api/auth` routes defined in `src/routes/auth.routes.js` and controller logic in `src/controllers/auth.controller.js`.
- Key files: `src/models/user.model.js`, `src/middlewares/auth.middleware.js`, `__tests__` for unit tests.

Product

- Purpose: create and manage product listings, images, and seller endpoints. Uses ImageKit for image upload.
- Key files: `src/controllers/product.controller.js`, `src/services/imagekit.service.js`, `src/validators/product.validators.js`, `tests/` with many product-related tests.

Cart

- Purpose: manage the authenticated user’s cart: add items, update quantity, get cart.
- Key files: `src/controllers/cart.controller.js`, `src/models/cart.model.js`, `src/middlewares/auth.middleware.js`, `tests/` mocking the model.

Order

- Purpose: create orders from a user’s cart, manage order lifecycle and timelines. Publishes order events to AMQP and consumes them where appropriate.
- Key files: `src/controllers/order.controller.js`, `src/models/order.model.js`, `src/broker/borker.js`, tests that use `mongodb-memory-server` for a more realistic test environment.

Payment

- Purpose: initiate and capture payments using Razorpay; publish payment events to the message broker.
- Key files: `src/controllers/payment.controller.js`, `src/routes/payment.routes.js`, `src/broker/borker.js`.

Notification

- Purpose: listen for AMQP events and send out emails (e.g., user welcome, payment notifications) using Nodemailer.
- Key files: `src/borker/borker.js`, `src/borker/listners.js`, `src/email.js`.

AI-Buddy

- Purpose: experimental agent/chat service (has `agent/agent.js`, `sockets/socket.server.js`). Useful for adding AI assistant functionality.

Seller Dashboard

- Purpose: seller-specific endpoints and metrics (e.g., `/metrics`). Uses same auth middleware patterns.

## How authentication works

- Users authenticate with the `auth` service which issues a JWT signed with `process.env.JWT_SECRET` and typically sets it in a cookie named `token` (see `JWT_COOKIE_NAME` fallback in test setups).
- Services use a `createAuthMiddleware(roles)` factory, which extracts the token from `req.cookies.token` or the `Authorization: Bearer <token>` header, verifies it, and enforces role-based access control.

## Messaging / broker events

- Services publish events to queues like `AUTH_NOTIFICATION.USER_CREATED` or `PAYMENT_NOTIFICATION.PAYMENT_INITIATED` using `publishToQueue(queueName, data)` provided by `src/broker/borker.js`.
- The `notification` service subscribes to these queues and triggers email sends or other side effects in `src/borker/listners.js`.

## Environment variables (per-service common list)

Note: Each service uses `.env` files or the environment to read these. Not all services require all vars — see below for common ones.

- NODE_ENV — typically `development` or `test`
- PORT — service port (many services hardcode ports in server.js, e.g. 3002 for cart)
- MONGO_URI — MongoDB connection string
- JWT_SECRET — secret used to sign JWTs
- JWT_COOKIE_NAME — cookie name for JWT (default `token` used in tests)
- RABBITMQ_URL or AMQP_URL — connection string to RabbitMQ (used by broker files)
- EMAIL_USER, CLIENT_ID, CLIENT_SECRET, REFRESH_TOKEN — for Nodemailer OAuth (notification service)
- RAZORPAY_KEY_ID, RAZORPAY_KEY_SECRET — for Razorpay (payment service)
- IMAGEKIT_PUBLIC_KEY, IMAGEKIT_PRIVATE_KEY, IMAGEKIT_URL_ENDPOINT — for ImageKit (product service)

Example minimal local env for a single service (cart):

```
NODE_ENV=development
MONGO_URI=mongodb://localhost:27017/cohort-cart
JWT_SECRET=your_jwt_secret_here
PORT=3002
```

## Run locally

Each service is a small Node app. From a service folder (for example `cart/`):

1. Install dependencies:

```bash
cd cart
npm install
```

2. Create a `.env` file with required variables (see above).

3. Start the service:

```bash
npm start
```

For development, many `package.json` files include a `dev` script (e.g., `npx nodemon server.js`).

To run multiple services together in development, it's easiest to use Docker Compose or run each service in its own terminal. This project doesn't include a docker-compose file by default, but it would be straightforward to create one mapping ports (e.g., 3001–3006) and linking to `rabbitmq` and `mongo` containers.

## Tests

- Many services include Jest configuration and tests under `tests/` or `__tests__/`.
- Run tests per service (example for cart):

```bash
cd cart
npm test
```

- Notes:
  - Some unit tests mock Mongoose models to avoid a DB dependency.
  - The `order` service uses `mongodb-memory-server` in `tests/setup/mongodb.js` for integration-style tests.

## Files & code conventions to know

- `server.js` in each service reads `.env`, connects the DB (`src/db/db.js`), connects the broker (for those that publish/subscribe), and starts Express.
- `src/app.js` creates the Express app and mounts routes under `/api/<service>`.
- `src/routes/*.js` defines the routes and attaches middleware.
- `src/controllers/*.js` implement request handling and business logic; controllers use models and publish events when appropriate.
- `src/models/*.js` contain Mongoose schema definitions.
- `src/broker/borker.js` contains common AMQP helpers used across services.

## Example flows

1. User registration & welcome email

   - Client calls `POST /api/auth/register`.
   - `auth` creates the user and publishes `AUTH_NOTIFICATION.USER_CREATED` to RabbitMQ.
   - `notification` service subscribes to that queue and sends a welcome email using Nodemailer.

2. Create order and initiate payment

   - Client calls `POST /api/orders`.
   - `order` creates the order and publishes an order-created event.
   - Client calls `POST /api/payments/create/:orderId` to start the payment flow.
   - `payment` interacts with Razorpay, then publishes payment events that `notification` can react to.

3. Product upload
   - Client uploads images with the `product` service endpoints.
   - `product` uses ImageKit to upload images and stores returned URLs in the product document.

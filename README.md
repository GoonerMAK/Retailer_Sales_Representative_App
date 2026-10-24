# Nationwide_Sales_Distribution_System
An app that would help sale representatives (SRs) sell products to retailers across a nation. Each SR will be assigned to a list of retailers from a nationwide pool of ~millions. This project focuses on data modelling, performance and scalability. Scalability in terms of software design, root-level performance, readability and maintainability


## Prerequisites

- Node.js 20+
- Docker (for Postgres and Redis)

## Setup

```bash
# 1. Environment files - copy each example and fill in the values
cp .env.example .env                  # docker-compose credentials (postgres user/password/db)
cp server/.env.example server/.env    # DATABASE_URL, BETTER_AUTH_SECRET, ADMIN_*, PORT, REDIS_URL, FRONTEND_URL
cp client/.env.example client/.env.local

# 2. Start Postgres + Redis (both have healthchecks, so `up -d` waits until they are ready)
npm run db:up

# 3. Install dependencies for server and client
npm install          # root runner (concurrently)
npm run install:all

# 4. Apply migrations and seed the database
npm run db:setup

# 5. Create the first admin (public sign-up is disabled; uses ADMIN_* from server/.env)
npm --prefix server run create-admin

# 6. Run both apps (server on PORT, client on 3000)
npm run dev
```

### Useful scripts

| Command | What it does |
|---------|--------------|
| `npm run dev` | Runs server and client together |
| `npm run dev:server` / `npm run dev:client` | Runs one of them |
| `npm run build` | Builds both |
| `npm run lint` | Lints both |
| `npm run typecheck` | Type-checks the server |
| `npm run db:up` / `npm run db:down` | Starts / stops Postgres + Redis |
| `npm run db:migrate` | `prisma migrate dev` (create/apply a migration after a schema change) |
| `npm run db:setup` | `prisma migrate deploy` + seed |
| `npm run db:reset` | `prisma migrate reset` (drops, re-migrates, re-seeds) |
| `npm run db:studio` | Opens Prisma Studio |
| `npm test` | Runs the server unit tests (Jest) |
| `npm run test:e2e` | Runs the client end-to-end tests (Playwright) |
| `npm run check` | Lint + typecheck + format:check for server and client |

The server also exposes a health check at `GET /health` (also available as `GET /api/health`).

> **Note:** all API routes are mounted under the `/api` prefix, e.g. `POST /api/auth/login`.




## API Endpoints

### Authentication APIs

Authentication is handled by [Better Auth](https://www.better-auth.com). Sessions are stored in the database and sent as the `better-auth.session_token` cookie. Public sign-up is disabled: accounts are created by an admin.

| Method | Endpoint | Description | Authentication |
|--------|----------|-------------|----------------|
| POST | `/api/auth/sign-in/email` | Sign in with email and password (rate limited) | No |
| POST | `/api/auth/sign-out` | Sign out and revoke the current session | Yes |
| GET | `/api/auth/get-session` | Get the current user and session | Yes |

### User APIs (admin only)

| Method | Endpoint | Description | Authentication |
|--------|----------|-------------|----------------|
| POST | `/api/user` | Create a new user | Admin |
| PUT | `/api/user/:id` | Update an existing user | Admin |
| DELETE | `/api/user/:id` | Delete a user | Admin |
| GET | `/api/users` | Get all users (default: offset=0, limit=10) | Admin |
| GET | `/api/user/:id` | Get user by ID | Admin |

### Area APIs

| Method | Endpoint | Description | Authentication |
|--------|----------|-------------|----------------|
| POST | `/api/area` | Create a new area | Yes |
| PUT | `/api/area/:id` | Update an existing area | Yes |
| DELETE | `/api/area/:id` | Delete an area | Yes |
| GET | `/api/areas` | Get all areas (default: offset=0, limit=10) | Yes |
| GET | `/api/areas?region_id={uuid}&offset={number}&limit={number}` | Get areas with query filters | Yes |
| GET | `/api/area/:id` | Get area by ID | Yes |

### Distributor APIs

| Method | Endpoint | Description | Authentication |
|--------|----------|-------------|----------------|
| POST | `/api/distributor` | Create a new distributor | Yes |
| PUT | `/api/distributor/:id` | Update an existing distributor | Yes |
| DELETE | `/api/distributor/:id` | Delete a distributor | Yes |
| GET | `/api/distributors` | Get all distributors (default: offset=0, limit=10) | Yes |
| GET | `/api/distributors?name={name}&offset={number}&limit={number}` | Get distributors with query filters | Yes |
| GET | `/api/distributor/:id` | Get distributor by ID | Yes |

### Region APIs

| Method | Endpoint | Description | Authentication |
|--------|----------|-------------|----------------|
| POST | `/api/region` | Create a new region | Yes |
| PUT | `/api/region/:id` | Update an existing region | Yes |
| DELETE | `/api/region/:id` | Delete a region | Yes |
| GET | `/api/regions` | Get all regions (default: offset=0, limit=10) | Yes |
| GET | `/api/regions?name={name}&offset={number}&limit={number}` | Get regions with query filters | Yes |
| GET | `/api/region/:id` | Get region by ID | Yes |

### Retailer APIs

| Method | Endpoint | Description | Authentication |
|--------|----------|-------------|----------------|
| POST | `/api/retailer` | Create a new retailer | Yes |
| PUT | `/api/retailer/:id` | Update an existing retailer | Yes |
| DELETE | `/api/retailer/:id` | Delete a retailer | Yes |
| GET | `/api/retailers` | Get all retailers (default: offset=0, limit=10) | Yes |
| GET | `/api/retailers?&assigned={true}` | Get all assigned retailers (default: offset=0, limit=10) | Yes |
| GET | `/api/retailers?distributor_id={uuid}&territory_id={uuid}&point={point}&offset={number}&limit={number}` | Get retailers with query filters | Yes |
| GET | `/api/retailer/:id` | Get retailer by ID | Yes |

### Sales Representative APIs

| Method | Endpoint | Description | Authentication |
|--------|----------|-------------|----------------|
| POST | `/api/sales-representative` | Create a new sales representative | Yes |
| PUT | `/api/sales-representative/:id` | Update an existing sales representative | Yes |
| DELETE | `/api/sales-representative/:id` | Delete a sales representative | Yes |
| GET | `/api/sales-representatives` | Get all sales representatives (default: offset=0, limit=10) | Yes |
| GET | `/api/sales-representatives?username={username}&territory_id={uuid}&offset={number}&limit={number}` | Get sales representatives with query filters | Yes |
| GET | `/api/sales-representative/:id` | Get sales representative by ID | Yes |

### Territory APIs

| Method | Endpoint | Description | Authentication |
|--------|----------|-------------|----------------|
| POST | `/api/territory` | Create a new territory | Yes |
| PUT | `/api/territory/:id` | Update an existing territory | Yes |
| DELETE | `/api/territory/:id` | Delete a territory | Yes |
| GET | `/api/territories` | Get all territories (default: offset=0, limit=10) | Yes |
| GET | `/api/territories?name={name}&area_id={uuid}&offset={number}&limit={number}` | Get territories with query filters | Yes |
| GET | `/api/territory/:id` | Get territory by ID | Yes |


## Postman Setup & Usage Guide

### 1. Create the First Admin

Public sign-up is disabled. Bootstrap an admin from the `ADMIN_*` values in `server/.env`:
```bash
npm --prefix server run create-admin
```

Further accounts are created by an admin through `POST /api/user`.

---

### 2. Sign In

```
POST /api/auth/sign-in/email
```

**Request Body (JSON):**
```json
{
  "email": "admin@example.com",
  "password": "your_password"
}
```

**Response:** 200 OK

The response sets a `better-auth.session_token` cookie. Postman stores it in its cookie jar and sends it with every following request to the same host, so no manual header is needed.

---

### 3. Verify the Session

```
GET /api/auth/get-session
```

**Response:**
- **200 OK** with the user and session when signed in
- **200 OK** with `null` when no valid session cookie was sent

---

### 4. Making Authenticated Requests

All other APIs require the session cookie. A request without it returns **401 Unauthorized**.

#### Example: Get All Regions
```
GET /api/regions
```

#### Example: Create a New Area
```
POST /api/area
Content-Type: application/json

{
  "name": "Agargaon",
  "region_id": "550e8400-e29b-41d4-a716-446655440000"
}
```

#### Example: Get Retailers with Filters
```
GET /api/retailers?region_id=550e8400-e29b-41d4-a716-446655440000&assigned=true
```

---

### 5. Sign Out

```
POST /api/auth/sign-out
```

The session is deleted from the database, so the cookie stops working immediately.

---

### Quick Reference

| Step | Endpoint | Method | Authentication Required |
|------|----------|--------|------------------------|
| 1. Create admin | `npm --prefix server run create-admin` | CLI | No |
| 2. Sign in | `/api/auth/sign-in/email` | POST | No |
| 3. Verify session | `/api/auth/get-session` | GET | Session cookie |
| 4. All other APIs | Various | Various | Session cookie |
| 5. Sign out | `/api/auth/sign-out` | POST | Session cookie |

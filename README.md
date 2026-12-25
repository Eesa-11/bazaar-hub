# Bazaar Hub

A full-stack online marketplace where any user can both buy and sell. It supports
fixed-price listings, live auctions with real-time bidding, order tracking, product
reviews and buyer–seller chat.

**Stack:** React · Tailwind CSS · Node.js · Express · PostgreSQL · Redis · Socket.IO · JWT

## Features

- **Accounts:** registration and login with bcrypt-hashed passwords and JWT auth; one account can buy and sell
- **Listings:** create, edit and delete products with image uploads (Multer) and request validation (Joi)
- **Auctions:** timed auctions with live bid updates pushed over Socket.IO
- **Orders:** checkout for fixed-price items and won auctions; sellers update status and tracking numbers
- **Reviews:** buyers rate and review products
- **Messaging:** real-time buyer–seller chat with an inbox and per-user threads
- **Notifications:** real-time alerts over Socket.IO, kept for 7 days in Redis
- **Seller dashboard:** manage products, auctions and incoming orders in one place

## Architecture

```
React SPA (Tailwind) ──REST (axios)──▶ Express API ──▶ PostgreSQL
        ▲                                   │
        └──────── Socket.IO (bids, chat) ◀──┤
                                            └──▶ Redis (notification store)
```

| Layer | Contents |
|---|---|
| `backend/src/routes` | REST endpoints for auth, products, auctions, orders, messages |
| `backend/src/controllers` | Request handling and business logic |
| `backend/src/models` | PostgreSQL data access (`pg`) |
| `backend/src/services` | Socket.IO rooms (bids, chat) and Redis-backed notifications |
| `backend/src/middleware` | JWT auth guard, file uploads |
| `backend/migrations` | Schema: users, products, auctions, bids, orders, reviews, messages |
| `frontend/src` | React pages, auth context, API and socket clients |

### API overview

| Resource | Endpoints |
|---|---|
| Auth | `POST /api/auth/register`, `POST /api/auth/login`, `GET/PUT /api/auth/profile` |
| Products | `GET/POST /api/products`, `GET/PUT/DELETE /api/products/:id`, `GET/POST /api/products/:id/reviews` |
| Auctions | `GET/POST /api/auctions`, `GET /api/auctions/:id`, `POST /api/auctions/:id/bid` |
| Orders | `POST /api/orders`, `POST /api/orders/auction`, `GET /api/orders/buyer`, `GET /api/orders/seller`, `PUT /api/orders/:id/status` |
| Messages | `GET /api/messages/inbox`, `GET /api/messages/thread/:userId`, `POST /api/messages` |

## Getting started

**Prerequisites:** Node.js 18+, PostgreSQL 14+, Redis

```bash
# 1. Create the database
psql -U postgres -c "CREATE DATABASE bazaar_hub;"

# 2. Backend
cd backend
cp .env.example .env        # set DATABASE_URL and JWT_SECRET
npm install
npm run migrate             # create tables
npm run dev                 # API on http://localhost:5000

# 3. Frontend (new terminal)
cd frontend
cp .env.example .env
npm install
npm start                   # app on http://localhost:3000
```

### Environment variables

| Variable | Purpose |
|---|---|
| `DATABASE_URL` | PostgreSQL connection string |
| `JWT_SECRET` | Secret used to sign auth tokens |
| `REDIS_URL` | Redis connection (default `redis://localhost:6379`) |
| `FRONTEND_URL` | Allowed CORS origin (default `http://localhost:3000`) |
| `REACT_APP_API_URL` | API base URL used by the frontend |

## Troubleshooting

- **Port already in use:** change `PORT` in `backend/.env` or stop the other process.
- **Database connection failed:** check PostgreSQL is running and `DATABASE_URL` is correct.
- **Redis connection failed:** start the Redis service (`brew services start redis` on macOS).

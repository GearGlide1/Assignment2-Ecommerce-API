# E-Commerce Backend API

A single-file Express and MongoDB API for the Assignment 2 e-commerce project.
The supplied backend remains in `server.js`.

## Run locally

1. Install Node.js 20 or newer.
2. Copy `.env.example` to `.env` and set `MONGO_URI` and `JWT_SECRET`.
3. Install dependencies and start the API:

   ```sh
   npm install
   npm start
   ```

The local server uses port `3000`. Check `http://localhost:3000/health` for the
API and MongoDB connection state (`1` means connected). Never commit `.env`.

The local configuration uses the separate `ecommerce_assignment2` database on
the supplied cluster. Include the intended database name in `MONGO_URI`; if no
database name is included, MongoDB uses its default database.

## Create an admin account safely

Register through `/api/auth/register` as usual; public registration always
creates a customer. In MongoDB Atlas Data Explorer, locate that user's document
in the `users` collection in the intended database and change only its `role`
field from `customer` to `admin`. Do not change collection data or schemas.

## Deploy on Render

The included `render.yaml` configures the Node web service and `/health` check.
Set `MONGO_URI` and `JWT_SECRET` as private environment values in Render.
Render supplies `PORT` at runtime.

## API routes

- `POST /api/auth/register`, `POST /api/auth/login`
- `GET /api/products`, `GET /api/products/:id`
- `POST /api/products`, `PUT /api/products/:id`, `DELETE /api/products/:id`
- `POST /api/cart`, `GET /api/cart`, `PATCH /api/cart/:productId`,
  `DELETE /api/cart/:productId`
- `POST /api/orders`, `GET /api/orders/my-orders`, `GET /api/orders`,
  `PATCH /api/orders/:id/status`
- `GET /`, `GET /health`

Send protected requests with `Authorization: Bearer <token>`.

# music-platform

Backend foundation for a music platform — the API and authentication layer, built with Node.js, Express 5, and MongoDB (Mongoose).

This repository is the server-side groundwork, not a finished streaming product. It sets up the structure, security middleware, database connection, and auth flow that the rest of the platform will build on.

## Stack

- **Runtime / framework:** Node.js, Express 5
- **Database:** MongoDB with Mongoose
- **Auth:** JWT (jsonwebtoken), bcrypt/bcryptjs password hashing, cookie-parser
- **Security:** Helmet, express-rate-limit
- **Config:** dotenv

## Current scope

- Health-check route
- Authentication routes, controller, and middleware (JWT-based)
- User model
- Request/auth middleware
- Structured `src/` layout ready for feature modules

## Project structure

```
src/
  controllers/   # Route handlers (e.g. auth)
  db/            # Database connection
  middlewares/   # Auth and request middleware
  models/        # Mongoose models (e.g. user)
  routes/        # Express routes (health, auth)
```

## Setup

```bash
npm install
```

Copy the example environment file and fill in your own values:

```bash
cp .env.example .env
```

Then run the server:

```bash
npm run dev    # development
npm start      # production
npm run check  # syntax/check pass
```

## Status

Early-stage backend foundation. Streaming, catalog, and playback features are not implemented yet — the focus so far is a clean, secure auth and API base.

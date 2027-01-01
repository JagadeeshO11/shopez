# ShopEZ

ShopEZ is a full-stack e-commerce application with a React storefront and an Express/MongoDB API.

## Repositories

- Frontend: https://github.com/JagadeeshO11/shopez
- Backend: https://github.com/JagadeeshO11/shopezbe

## Frontend

The storefront includes product discovery, category browsing, product details, customer authentication, cart, profile, wishlist and sharing. The admin area includes product, user, order and wishlist management.

### Run locally

```bash
npm install
npm start
```

The development server runs at http://localhost:3000.

Set the API endpoint in `src/config.js` when using a local backend.

## Backend

The API uses Express, MongoDB/Mongoose, JWT access tokens and rotating refresh-token sessions.

### Run locally

```bash
npm install
cp .env.example .env
npm run dev
```

Configure `MONGODB_URI`, `JWT_SECRET` and `CLIENT_URL` in `.env`.

### API overview

- `/api/health` service and database health
- `/api/v1/auth` registration, login, refresh, logout and sessions
- `/api/v1/products` product discovery and administration
- `/api/v1/cart` customer cart
- `/api/v1/orders` checkout and order management
- `/api/v1/users` profile and administration
- `/api/v1/wishlist` saved products

## Renewal notes

The premium storefront refresh retains the existing React routes and customer/admin workflows. Product search now searches product names, descriptions and brands rather than only matching category names. The API supports safe search, filters, sorting and optional pagination on product listings.

Never commit real environment files, database credentials or signing secrets.

# Fernwick: e-commerce store

A small full-stack e-commerce app: product catalog with search and filters, a persistent cart, and server-validated checkout.

![Node.js](https://img.shields.io/badge/Node.js-Express-green)
![JavaScript](https://img.shields.io/badge/JavaScript-vanilla-yellow)
[![CI](https://github.com/likith-panakanti/ecommerce-store/actions/workflows/ci.yml/badge.svg)](https://github.com/likith-panakanti/ecommerce-store/actions/workflows/ci.yml)

**Stack:** Node.js, Express, vanilla JavaScript front end. Data is stored in memory, so it resets on restart.

## Features

- Product catalog with category filter and text search
- Cart that persists in the browser
- Checkout where prices, totals and stock are re-checked on the server, so a changed client price is never trusted
- Consistent JSON error responses for invalid orders (empty cart, quantity above stock)
- API tests with Node's built-in test runner (4 tests, run in CI on every push)

## Known limitations (honest scope)

- In-memory data only: orders reset when the server restarts
- No user accounts, authentication or real payment provider yet
- Small fixed catalog; this is a learning project, not a production store

## Run it

```bash
npm install
npm start        # http://localhost:3000
npm test         # API tests (Node's built-in test runner)
```

## Project structure

```
src/
  app.js              Express app (static files + API routes)
  server.js           Starts the server
  store.js            In-memory data layer (replace with a database)
  data/products.js    Product catalog
  routes/products.js  GET /api/products, GET /api/products/:id
  routes/orders.js    POST /api/orders, GET /api/orders/:id
public/
  index.html, style.css, app.js   Storefront UI
test/api.test.js      API tests
```

## API

| Method | Path | Description |
| --- | --- | --- |
| GET | `/api/products?category=&q=` | List and filter products |
| GET | `/api/products/:id` | One product |
| POST | `/api/orders` | Place an order (prices and stock are checked on the server) |
| GET | `/api/orders/:id` | Fetch an order |

## Next steps I am learning towards

- Replace `store.js` with PostgreSQL or MongoDB
- Add user accounts and order history
- Add a payment provider such as Stripe

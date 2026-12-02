# Stockroom — MongoDB inventory dashboard

A portfolio project for tracking products, stock levels, and inventory value. It includes a responsive browser demo, a Node.js HTTP API, MongoDB CRUD operations, a unique SKU index, and an aggregation pipeline for summary metrics.

## Live demo
https://almaz7869.github.io/stockroom/

The GitHub Pages demo uses bundled sample data in your browser. It is interactive, but changes last for the current page session. No database credentials are exposed in the public demo.

## Run with MongoDB
1. Install Node.js 20 or later.
2. Copy `.env.example` to `.env` and set `MONGODB_URI` to your MongoDB Atlas or local connection string. Set `DB_NAME` if you want another database.
3. Install dependencies with `npm install`.
4. Load the sample catalog with `npm run seed`.
5. Start the app with `npm start` and open `http://localhost:3000`.

Set environment variables in your shell or use a local dotenv runner. Never commit your `.env` or connection string.

## API
- `GET /api/health` — connection status
- `GET /api/products?q=&category=` — filter and list documents
- `POST /api/products` — create a catalog document
- `PATCH /api/products/:id` — update a product
- `DELETE /api/products/:id` — remove a product
- `GET /api/summary` — aggregate products, units, inventory value, and low stock

## MongoDB concepts shown
- Product documents in a `products` collection
- Unique index on `sku`
- CRUD with MongoDB's official Node.js driver
- Input validation and SKU conflict handling
- `$group`, `$sum`, `$multiply`, `$cond`, and `$project` aggregation stages

The API follows the [MongoDB Node.js driver guide](https://www.mongodb.com/docs/drivers/node/current/get-started/) and uses the [aggregation pipeline](https://www.mongodb.com/docs/drivers/node/current/aggregation/) for summary metrics.

# STRYDRA — Shoe Storefront

A static-first shoe storefront built on Express.js: a filterable, sortable product catalog, product detail pages and a client-side cart, served over a small JSON API.

**Live demo:** https://static-web-1-beta.vercel.app

![STRYDRA home page](docs/screenshots/home.png)

![STRYDRA shop page](docs/screenshots/shop.png)

## Features

- Catalog of 8 shoes across five categories: Running, Casual, Outdoor, Training, Formal
- Shop page with category filter chips and sorting (price low to high, high to low, name A to Z)
- Product detail pages with add-to-cart
- Cart kept in `localStorage` with a running order summary
- Out-of-stock badges
- JSON product API — the data layer is ready to swap for a real database

## Tech stack

| Layer | What it uses |
|---|---|
| Server | Node.js + Express 4 |
| Frontend | Vanilla JavaScript, `fetch` + DOM rendering |
| Styling | Plain CSS: shared `global.css` plus one stylesheet per page |
| Data | `data/products.json` |

## Getting started

```bash
npm install
npm run dev      # nodemon, auto-restarts on changes
# or
npm start        # plain node
```

Then open http://localhost:3000

## Pages

| URL | Page |
|---|---|
| `/` | Home — hero, categories, featured four |
| `/shop` | All products with filter + sort |
| `/product?id=1` | Single product detail |
| `/cart` | Cart with order summary |

## API

| Method | URL | Returns |
|---|---|---|
| GET | `/shop/api` | All products (JSON) |
| GET | `/shop/api?category=Running` | Filtered by category |
| GET | `/shop/api?sort=price-asc` | Sorted |
| GET | `/product/api/:id` | Single product (JSON) |

## Project map

| Path | What it does |
|---|---|
| `app.js` | Express entry point — middleware, routes, server |
| `routes/` | One file per page — wires URLs to controllers |
| `controllers/` | Logic layer — serves pages or returns JSON |
| `data/products.json` | Product data — swap for a real database later |
| `middleware/logger.js` | Logs every request to the console |
| `utils/formatPrice.js` | `$94.99` formatter, importable anywhere |
| `views/` | HTML pages, served via `res.sendFile` |
| `public/css/` | Stylesheets — `global.css` + one per page |
| `public/js/` | Frontend JavaScript — fetches from the API, renders the UI |
| `docs/screenshots/` | Storefront screenshots used above |

## Taking it further

- **Products:** edit `controllers/shopController.js` and `productController.js` to read from a database instead of `products.json`.
- **Cart:** move `getCart`/`saveCart` in `public/js/cart.js` from `localStorage` to `fetch()` calls once there is server-side cart logic.
- **Checkout:** the checkout button in `views/cart.html` currently calls `alert()`. Wire it to a real order route with `fetch()`.

## License

Released under the [MIT License](LICENSE).

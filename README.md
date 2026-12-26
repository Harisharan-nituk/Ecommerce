# Ecommerce

Full-stack ecommerce platform with a Node.js API and a React storefront. The app supports customer shopping, seller tools, and admin operations.

The live code lives under `We-Mart/`:

- `We-Mart/ecommerce-system-nodejs` — Express API, JWT auth, RBAC, products, cart, orders, payments, seller wallet
- `We-Mart/ecommerce-system-react` — React + Vite frontend for shoppers, sellers, and admins

## Features

- JWT authentication and role-based access control
- Product catalog, categories, cart, checkout, and order tracking
- Seller portal with products, orders, wallet, and payouts
- Admin dashboard for users, roles, inventory, and reports
- MySQL for core commerce data and MongoDB for logs and supporting documents

## Run locally

### Backend

```bash
cd We-Mart/ecommerce-system-nodejs
npm install
cp .env.example .env   # if the example file is present
npm run dev
```

The API defaults to [http://localhost:3000](http://localhost:3000). See `We-Mart/ecommerce-system-nodejs/SETUP.md` for database and environment setup.

### Frontend

```bash
cd We-Mart/ecommerce-system-react/frontend
npm install
npm run dev
```

The storefront defaults to [http://localhost:5173](http://localhost:5173). Point `VITE_API_URL` at the backend if it is not running on the default port.

## Stack

React, Vite, Zustand, Node.js, Express, MySQL, MongoDB, JWT

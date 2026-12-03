# FirstApp

A training-commerce demo built with Angular. It covers the customer flow from browsing the course catalogue to checkout and order history, with separate administration and user-management screens.

## Features

- Training catalogue with search, cart and checkout
- Order list and order details
- Registration and sign-in against a local mock API
- Administration and user screens guarded by a client-side Angular route guard

This is a training project, not a production storefront. Checkout does not process a real payment. The mock API and client-side authentication are not a security boundary; do not enter real credentials or customer data.

## Tech stack

Angular 21, TypeScript, Bootstrap 5, RxJS, JSON Server and Vitest.

## Local setup

Use Node.js 22.12+ on the 22.x line, or Node.js 24+. The Angular CLI lockfile also supports Node.js 20.19+ on the 20.x line.

```bash
npm ci
npm run dev
```

Open [the Angular app](http://localhost:4200/). The `dev` script starts Angular and JSON Server together. The mock API watches [db.json](db.json) on port 3000; changes made in the demo can update that file. To start the processes separately, use `npm start` and `npm run api` in different terminals.

## Build and tests

```bash
npm run build
npm test -- --watch=false
```

The build writes to `dist/`. Unit tests use Angular's Vitest runner. No end-to-end suite is configured in the repository.

## Project structure

- [src/app/components/](src/app/components/): catalogue, authentication, cart, checkout, orders and administration
- [src/app/services/](src/app/services/): state and calls to the mock API
- [src/app/app.routes.ts](src/app/app.routes.ts): entry points and routes
- [db.json](db.json): local fixture collections

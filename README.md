# DishDash

A full-stack food ordering and delivery platform with customer and restaurant-facing interfaces, built using React, Node.js, Express and MongoDB.

DishDash models the journey from discovering restaurants and browsing menus to checkout, order management and delivery tracking. It is a portfolio application; card payment processing is simulated, not a live payment gateway.

## Demo

[Configured frontend deployment on Render](https://dishdash-front.onrender.com/)

[Configured backend endpoint](https://dish-dash-backend-ogtn.onrender.com/)

Use test accounts and synthetic details only. Deployment availability has not been independently confirmed in this review.

## Features

### Customer experience

- Registration, login, email verification and password recovery.
- Restaurant and menu discovery, search and favourites.
- Shopping cart, checkout, delivery addresses and order history.
- Map-based location selection, route display and delivery pricing.
- Payment-method selection and order tracking interfaces.

### Restaurant experience

- Restaurant dashboard, profile and menu management.
- Inventory, incoming orders and analytics interfaces.

### Backend

- Express REST API, MongoDB models and service/controller separation.
- JWT authentication, role middleware and request rate limiting.
- Geoapify routing integration and Nodemailer email integration.
- Order and payment records with a simulated card checkout flow.

## Technology stack

| Layer        | Technologies                                             |
| ------------ | -------------------------------------------------------- |
| Frontend     | React, Vite, React Router, Axios, Leaflet, React Leaflet |
| Backend      | Node.js, Express, JWT, bcrypt, express-rate-limit        |
| Database     | MongoDB, Mongoose                                        |
| Integrations | Geoapify, SMTP via Nodemailer                            |
| Hosting      | Render (configured links above)                          |

## Architecture

```mermaid
flowchart LR
    C[Customer interface] --> API[Express REST API]
    R[Restaurant interface] --> API
    API --> DB[(MongoDB)]
    API --> Maps[Geoapify routing]
    API --> Mail[SMTP email]
    API --> P[Simulated payment flow]
```

```text
DishDash/
├── backend/
│   ├── app.js
│   ├── server.js
│   └── src/
│       ├── controllers/
│       ├── middleware/
│       ├── models/
│       ├── routes/
│       └── services/
├── frontend/
│   └── src/
│       ├── components/
│       ├── context/
│       ├── pages/
│       ├── routes/
│       └── services/
└── postman/
```

## Running locally

Install Node.js and npm, and configure a MongoDB development instance. Node.js 24 LTS is a suggested starting point for the current frontend dependencies.

```bash
git clone https://github.com/Khulile02/DishDash.git
cd DishDash/backend
npm ci
```

Create `backend/.env` with your own local settings:

```dotenv
PORT=5325
CLIENT_URL=http://localhost:5173
FRONTEND_URL=http://localhost:5173
MONGO_URI=mongodb://127.0.0.1:27017/dishdash_dev
JWT_SECRET=replace-with-a-long-random-secret
GEOAPIFY_API_KEY=your-development-key
SMTP_HOST=your-smtp-host
SMTP_PORT=587
SMTP_USER=your-development-account
SMTP_PASS=your-development-password
```

SMTP and Geoapify credentials are required to exercise their respective features. Never commit real credentials.

```bash
npm run dev
```

The frontend currently points at the hosted backend in `frontend/src/services/api.js`. To run entirely locally, change its Axios `baseURL` to `http://localhost:5325/api` (prefer making this configurable through `VITE_API_BASE_URL` in a follow-up change).

Open a second terminal from the repository root:

```bash
cd frontend
npm ci
npm run dev
```

## API overview

| Route group                         | Purpose                                |
| ----------------------------------- | -------------------------------------- |
| `/api/auth`                         | Authentication                         |
| `/api/restaurant`, `/api/menuItems` | Restaurants and menus                  |
| `/api/addresses`, `/api/favourite`  | Customer data                          |
| `/api/order`, `/api/orderItem`      | Order processing                       |
| `/api/payment`                      | Payment records and simulated checkout |
| `/api/search`                       | Discovery                              |
| `/api/routes`, `/api/maps`          | Delivery routing and maps              |

## Quality and limitations

The frontend provides `npm run lint` and `npm run build`. The backend test script currently reports that no tests are configured; it is not evidence of passing automated tests.

Next improvements include API integration tests, server-validated balances and atomic order/payment updates, environment-based API configuration, CI and a safe seeded demo. Do not enter real card details into this prototype. Real payment processing would require a suitable provider and additional security controls.

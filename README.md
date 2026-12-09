# CRM — Customer Relationship Management Platform

**Live Demo:** [crm-c7zo.vercel.app](https://crm-c7zo.vercel.app/)

A full-stack CRM application built as a monorepo with a **Node.js/Express REST API** and a **React/Vite** frontend. The backend is built from scratch; the frontend was generated using Gemini AI to provide a visual interface for the API.

---

## ✨ Features

- **Role-Based Access Control** — Owner, Admin, Manager, and Sales Rep roles with granular permissions
- **Contact Management** — Full CRUD with lead source tracking and status pipeline
- **Deal Pipeline** — Five-stage sales pipeline (Lead → Qualified → Proposal → Won / Lost)
- **Task Management** — Priority levels, status tracking, linked to contacts or deals
- **Activity Logging** — Track calls, emails, meetings, notes, and system events
- **Dashboard Analytics** — Revenue totals, deal counts, pipeline breakdown
- **Authentication** — JWT with httpOnly cookies, password reset flow via email
- **Input Validation** — Schema-based validation on every endpoint using Zod
- **API Features** — Filtering, sorting, field selection, and pagination
- **Automated Testing** — Integration and unit test suite with Jest & Supertest
- **Deployment** — Backend and frontend independently deployed on Vercel

---

## 🛠 Tech Stack

### Backend

| Category       | Technologies                                                             |
| -------------- | ------------------------------------------------------------------------ |
| **Runtime**    | Node.js, Express 4                                                       |
| **Database**   | MongoDB (Atlas), Mongoose 9                                              |
| **Auth**       | JWT, bcryptjs                                                            |
| **Validation** | Zod 4                                                                    |
| **Security**   | Helmet, express-rate-limit, xss-clean, express-mongo-sanitize, HPP, CORS |
| **Email**      | Nodemailer                                                               |
| **Testing**    | Jest 30, Supertest 7                                                     |
| **Deployment** | Vercel (Serverless), Docker, Docker Compose                              |

---

## 📁 Project Structure

```
CRM/
├── backend/                    # Express REST API
│   ├── server.js               # Entry point & DB connection
│   ├── vercel.json             # Vercel serverless config
│   ├── jest.config.js          # Test configuration
│   └── src/
│       ├── app.js              # Express app, middleware stack & routes
│       ├── config/             # Database connection (singleton pattern)
│       ├── controllers/        # Route handlers (8 controllers)
│       │   ├── authController.js
│       │   ├── contactController.js
│       │   ├── dealController.js
│       │   ├── taskController.js
│       │   ├── activityController.js
│       │   ├── userController.js
│       │   ├── dashboardController.js
│       │   └── errorController.js
│       ├── models/             # Mongoose schemas (6 models)
│       │   ├── User.js
│       │   ├── Company.js
│       │   ├── Contact.js
│       │   ├── Deal.js
│       │   ├── Task.js
│       │   └── Activity.js
│       ├── routes/             # API route definitions (7 routers)
│       ├── middlewares/
│       │   ├── auth.js         # JWT verification & role-based access
│       │   └── validate.js     # Reusable Zod validation middleware
│       ├── validators/         # Zod schemas per resource (6 validators)
│       └── utils/
│           ├── appError.js     # Custom error class
│           ├── catchAsync.js   # Async error wrapper
│           ├── apiFeatures.js  # Filter, sort, paginate, field select
│           ├── buildfilter.js  # Query filter builder
│           └── email.js        # Nodemailer transporter
│
├── backend/__tests__/          # Automated test suite
│   ├── setup.js                # Test environment bootstrap
│   ├── integration/            # API integration tests
│   │   ├── auth.test.js
│   │   ├── contacts.test.js
│   │   ├── deals.test.js
│   │   └── tasks.test.js
│   └── unit/                   # Unit tests
│       ├── apiFeatures.test.js
│       ├── appError.test.js
│       └── buildFilter.test.js
│
├── frontend/                   # React SPA (pages, routing, API service layer)
│
├── docker-compose.yml          # Run backend + MongoDB with one command
└── README.md
```

---

## 🚀 Getting Started

### Prerequisites

- **Node.js** 22.12+ (CI and Docker use Node 22)
- **MongoDB** — Replica set (transactions are required for registration), local install or [MongoDB Atlas](https://www.mongodb.com/atlas) cluster
- **Docker with Compose v2** (optional) — [Docker Desktop](https://www.docker.com/products/docker-desktop/), with its engine running, for the backend and MongoDB

### 1. Clone the Repository

```bash
git clone https://github.com/abdelrahman20044/CRM.git
cd CRM
```

### 2. Backend Setup

From the repository root:

```bash
cd backend
npm ci
cp .env.example config.env
```

In PowerShell, use `Copy-Item .env.example config.env` instead of `cp`. Edit the new private `backend/config.env` file. For a local MongoDB server, use:

```env
NODE_ENV=development
PORT=3000
DATABASE=mongodb://127.0.0.1:27017/crm?replicaSet=rs0
JWT_SECRET=your-secret-key-here
EXPIRES_IN=90d
JWT_COOKIE_EXPIRES_IN=90

EMAIL_HOST=smtp.mailtrap.io
EMAIL_PORT=2525
EMAIL_USERNAME=your-mailtrap-username
EMAIL_PASSWORD=your-mailtrap-password

FRONTEND_URL=http://localhost:5173
```

Registration requires a MongoDB replica set; Compose initializes one automatically. See [database and environment setup](backend/README.md#database-and-origin-configuration) for native replica-set commands, all variables, and the exact CORS allowlist. Replace the JWT and SMTP placeholders with your own values. SMTP is needed for password-reset email. For Atlas, set `DATABASE` to your cluster URI and, if it contains `<db_password>`, set `DATABASE_PASSWORD` separately; `src/config/db.js` replaces that placeholder.

Start the backend while still in `CRM/backend`:

```bash
npm start
```

The API will run at `http://localhost:3000`. The standalone entry point listens in every environment; set `NODE_ENV=development` for local logging. `npm start` uses nodemon to restart Node.js after code changes; `node server.js` runs it once without watching.

### 3. Frontend Setup

Open a second terminal at the repository root, leaving the backend running:

```bash
cd frontend
npm ci
npm run dev
```

If navigating from `CRM/backend` instead, use `cd ../frontend`. The frontend normally runs at `http://localhost:5173`; Vite proxies `/api` requests to `http://localhost:3000`. Use port 5173 for the existing local CORS configuration. Leave `VITE_API_URL` unset for this proxy setup.

Install dependencies in each application directory. The root package only declares test utilities; installing there does not install the backend or frontend.

### Run with Docker (Alternative)

Run from the repository root. Copy the template only if you have not already created `backend/config.env`:

```bash
cp backend/.env.example backend/config.env
# Edit backend/config.env with your values (JWT secret, email credentials, etc.)
docker compose up --build
```

In PowerShell, the copy command is `Copy-Item backend/.env.example backend/config.env`. Keep `PORT=3000` to match the port mapping. Compose sets `NODE_ENV=production` and uses `mongodb://mongo:27017/crm?replicaSet=rs0`. Its MongoDB healthcheck initializes a single-node replica set and waits for a primary. `mongo` is the service hostname inside Docker; host-side clients need `directConnection=true` or their own locally advertised replica set. MongoDB is published only on loopback.

The Dockerfile installs production dependencies and runs `node server.js` directly. The standalone entry point opens an HTTP listener with production error handling and no development watcher. This starts only the backend (`http://localhost:3000`) and MongoDB (host port `27017`); start the frontend separately using step 3. Node.js and MongoDB are not needed on the host for the two containers, but Node.js is needed for the frontend. Stop any native backend or MongoDB using those ports first.

Stop the containers with `docker compose down`. MongoDB data remains in the named `mongo-data` volume.

### 4. Run Tests

See [Testing](#-testing) below before running integration tests: the existing test helper drops the database it connects to.

### Startup scripts and Vercel

| Command or entry point         | What it currently does                                                                                                                                                                 |
| ------------------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `npm start` in `backend/`      | Runs `nodemon server.js` for local development.                                                                                                                                        |
| `node server.js` in `backend/` | Runs a persistent HTTP server in every environment; this is the Docker command too.                                                                                                    |
| `npm run start:prod`           | Runs `node server.js` without a development watcher. Set `NODE_ENV=production` in the environment or private config.env for production error responses.                                |
| Vercel's `backend/vercel.json` | Uses `@vercel/node` to load the Express app exported by `server.js`; Vercel supplies the HTTP listener. Configure environment variables in Vercel rather than committing `config.env`. |

Direct execution opens the standalone listener. Importing the entry point (Vercel) continues to export the Express app without a second HTTP server.

---

## 📡 API Overview

All endpoints are prefixed with `/api/v1`. Every mutation endpoint is protected by Zod schema validation.

| Resource       | Endpoints                                                    | Auth Required     |
| -------------- | ------------------------------------------------------------ | ----------------- |
| **Auth**       | `register`, `login`, `forgotPassword`, `resetPassword`, `me` | Partial           |
| **Users**      | CRUD + activate/deactivate                                   | Yes (Owner/Admin) |
| **Contacts**   | CRUD + reassign                                              | Yes               |
| **Deals**      | CRUD + stage change + reassign                               | Yes               |
| **Tasks**      | CRUD + status change + reassign                              | Yes               |
| **Activities** | CRUD with entity linking                                     | Yes               |
| **Dashboard**  | Stats + pipeline breakdown                                   | Yes               |

> See [`backend/README.md`](./backend/README.md) for the full API documentation with all endpoints, parameters, and query options.

---

## 🔒 Security

| Measure                        | Purpose                                        |
| ------------------------------ | ---------------------------------------------- |
| **Helmet**                     | Secure HTTP headers                            |
| **Rate Limiting**              | 300 requests/hour per IP                       |
| **XSS Protection**             | Input sanitization via xss-clean               |
| **NoSQL Injection Prevention** | Query sanitization via express-mongo-sanitize  |
| **HPP**                        | HTTP parameter pollution protection            |
| **bcrypt**                     | Password hashing (12 salt rounds)              |
| **httpOnly Cookies**           | Secure JWT storage                             |
| **CORS**                       | Origin whitelist with credentials support      |
| **Zod Validation**             | Schema-based input validation on all endpoints |

---

## 🧪 Testing

The backend includes an automated test suite using **Jest** and **Supertest**:

- **Integration tests** — Auth flow, Contacts CRUD, Deals CRUD, Tasks CRUD
- **Unit tests** — API features (filter/sort/paginate), error classes, query builder

From `CRM/backend`, after `npm ci`, run database-free unit tests with:

```bash
npm test -- __tests__/unit
```

Integration tests require a disposable **local MongoDB replica set**. The runner refuses application `DATABASE` and requires `TEST_DATABASE` to point explicitly to a local database named `crm-test`. It deletes test collections and drops this database at teardown. JWT values are supplied by the test helper; no application secrets are needed.

```bash
cd backend
TEST_DATABASE='mongodb://127.0.0.1:27017/crm-test?replicaSet=rs0' npm test
```

PowerShell: `$env:TEST_DATABASE = 'mongodb://127.0.0.1:27017/crm-test?replicaSet=rs0'; npm test`.

For MongoDB exposed by Compose, use `mongodb://127.0.0.1:27017/crm-test?replicaSet=rs0&directConnection=true` from the host. Unit tests can run without MongoDB: `npm test -- __tests__/unit`. Supertest loads the app directly; no separate server is needed. GitHub Actions starts MongoDB 7 as a real replica set and a separate standalone compatibility fixture, runs the full backend suite (including an isolated SMTP/TLS password-reset flow) on pushes and pull requests, then builds the backend image and verifies Compose health, registration, authentication, contacts and deals. See the [backend test and production-readiness instructions](backend/README.md#testing) for local fixture requirements and safe production checks.

---

## 🌐 Deployment

**Live:** [crm-c7zo.vercel.app](https://crm-c7zo.vercel.app/)

Both services are deployed independently on **Vercel**:

- **Backend** — Deployed as a serverless function (`@vercel/node`)
- **Frontend** — Deployed as a static SPA with client-side routing rewrites

---

## 📄 License

ISC

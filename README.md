# mindjam – Event Ticket Booking System    https://github.com/ARCYBORG-005/KATA-EVENT-BOOKING-SYSTEM.git

**mindjam** is a full-stack event ticket booking platform that enables users to discover, browse, and book tickets for upcoming events while providing administrators with complete event and analytics management. The system implements a React + Vite + Tailwind frontend, a Node.js + Express + TypeScript backend, and PostgreSQL with transactional booking operations.

---

## Project Overview

### Core Features

#### User Features
- **Authentication**: Register and sign in with JWT; normal users receive `user` role, admin account seeded via environment config
- **Event Browsing**: View upcoming events with filtering by name, venue, category, date range, and price range
- **Booking**: Reserve tickets with payment method (UPI, card, netbanking, wallet); price captured at checkout time
- **Booking Management**: View own bookings and cancel before event start; cancelled tickets restore seat availability
- **Demo Mode**: Frontend operates offline with in-browser mock data when backend is unavailable

#### Administrator Features
- **Event CRUD**: Create, edit, and cancel upcoming events (only UPCOMING events can be modified)
- **Seat Management**: Add seats to existing events; seats cannot be added after event starts
- **Category Management**: Add and manage event categories with validated naming
- **Refund Processing**: Cancel events and process refunds for all paid bookings with transactional consistency
- **Analytics Dashboard**: View KPIs including tickets sold, revenue, occupancy rate, cancellation rate, and sales trends by category and date

### Business Rules
- Event codes must be unique
- Ticket quantities must be positive whole numbers
- An event cannot be booked after it starts or after it is cancelled
- Booking price is captured from the event at checkout time
- Concurrent bookings use PostgreSQL row-level transactions and conditional seat updates
- Only the booking owner can cancel a booking
- Cancelled bookings restore the reserved seats to the event
- New registrations receive the `user` role; only the seeded admin account receives `admin`
- Refunds set booking `refund_status` to `REFUND_PENDING`, then `REFUNDED` or `REFUND_FAILED`

### Technology Stack

| Area | Technology |
|---|---|
| **Frontend** | React 18, Vite 5, Tailwind CSS 3 |
| **Backend** | Node.js, Express 4, TypeScript |
| **Database** | PostgreSQL 16 |
| **Authentication** | JSON Web Tokens, bcrypt |
| **Testing** | Jest (backend), Vitest (frontend) |
| **Containerisation** | Docker Compose |
| **HTTP** | RESTful API with `/api` prefix |

---

## Prerequisites

- **Node.js** 18 or newer
- **npm** 10 or newer
- **PostgreSQL** 14 or newer, or Docker Desktop
- A terminal with Git

---

## Environment Configuration

### Backend

Create `backend/.env` with the following variables:

```dotenv
PORT=4000
DATABASE_URL=postgres://mindjam:mindjam@localhost:5432/mindjam
TEST_DATABASE_URL=postgres://mindjam:mindjam@localhost:5432/mindjam_test
JWT_SECRET=replace-with-a-long-random-secret
ADMIN_EMAIL=admin@stubly.dev
ADMIN_PASSWORD=admin123
CORS_ORIGIN=http://localhost:5173
BCRYPT_ROUNDS=12
```

> **Important**: The `DATABASE_URL` expects a PostgreSQL database named `mindjam` with user `mindjam` and password `mindjam`. The `TEST_DATABASE_URL` points to `mindjam_test`.

### Frontend

Create `frontend/.env` if you want the frontend to use the real API:

```dotenv
VITE_API_URL=http://localhost:4000/api
```

If `VITE_API_URL` is omitted, the frontend uses in-browser mock data (`src/mockApi.js`) for local UI testing without a running backend.

---

## Quick Start

### Option 1: With PostgreSQL (Local)

#### 1. Set up the database

```sql
CREATE USER mindjam WITH PASSWORD 'mindjam';
CREATE DATABASE mindjam OWNER mindjam;
CREATE DATABASE mindjam_test OWNER mindjam;
```

#### 2. Install and seed the backend

```bash
cd backend
npm install
npm run seed          # Creates admin account and demo events
npm run dev           # Starts the API at http://localhost:4000/api
```

#### 3. Start the frontend

```bash
cd frontend
npm install
npm run dev           # Starts the Vite dev server at http://localhost:5173
```

### Option 2: With Docker Compose

> **Note**: The existing `docker-compose.yml` uses `stubly` for PostgreSQL user/database, while `backend/.env` uses `mindjam`. Align both before using Docker.

1. Update `backend/.env` and `backend/docker-compose.yml` to use `mindjam` consistently
2. Run:

```bash
cd backend
docker compose up -d
npm install
npm run seed
npm run dev
```

3. In another terminal:

```bash
cd frontend
npm install
npm run dev
```

---

## Default Accounts

- **Admin**: `admin@stubly.dev` / `admin123` (seeded at startup; credentials configurable via `backend/.env`)
- **Normal users**: Created through registration; change seed credentials in `backend/.env` before production use

---

## Available Scripts

### Backend

| Script | Description |
|---|---|
| `npm run dev` | Start the API with `ts-node-dev` (with auto-reload) |
| `npm run build` | Compile TypeScript to `dist/` |
| `npm start` | Run the compiled API from `dist/` |
| `npm run seed` | Create or update the admin and demo events |
| `npm test` | Run Jest with coverage (requires test database) |

### Frontend

| Script | Description |
|---|---|
| `npm run dev` | Start the Vite development server |
| `npm run build` | Create a production build |
| `npm run preview` | Preview the production build |

---

## Testing

### Backend Tests

The test suite requires the test database configured by `TEST_DATABASE_URL` in `backend/.env`:

```bash
cd backend
npm test
```

Coverage reports are written to `backend/coverage/`. All 62 tests pass (5 test suites).

### Frontend Tests

```bash
cd frontend
npm run test
```

---

## API Overview

All endpoints are prefixed with `/api`. Protected endpoints require `Authorization: Bearer <token>`.

| Method | Endpoint | Access |
|---|---|---|
| POST | `/auth/register` | Public |
| POST | `/auth/login` | Public |
| GET | `/events` | Authenticated |
| GET | `/events/search` | Authenticated |
| POST | `/events` | Admin |
| PUT | `/events/:id` | Admin |
| DELETE | `/events/:id` | Admin |
| POST | `/events/:id/cancel` | Admin |
| POST | `/events/:id/add-seats` | Admin |
| GET | `/events/:id/bookings` | Admin |
| POST | `/events/:id/book` | Authenticated |
| GET | `/bookings/me` | Authenticated |
| POST | `/bookings/:id/cancel` | Authenticated owner |
| GET | `/categories` | Authenticated |
| POST | `/categories` | Admin |
| GET | `/admin/analytics` | Admin |

### Event Search Params

- `name`, `venue`, `category`, `dateFrom`, `dateTo`, `minPrice`, `maxPrice`

### Example Booking Request

```json
{
  "tickets": 2,
  "paymentMethod": "upi"
}
```

### Supported Payment Methods

`upi`, `card`, `netbanking`, `wallet`

### Example Error Response

```json
{
  "message": "Invalid email or password"
}
```

---

## Project Structure

```
mindjam/
├── backend/              # Node.js + Express + TypeScript API
│   ├── src/
│   │   ├── auth.ts       # Authentication & authorization (JWT, bcrypt)
│   │   ├── events.ts     # Event CRUD, search, cancel, add-seats
│   │   ├── bookings.ts   # Booking, cancellation, transactional seat updates
│   │   ├── analytics.ts  # Admin analytics dashboard (KPIs, occupancy, trends)
│   │   ├── payments.ts   # Payment simulation, refund processing
│   │   ├── Categories.ts # Category management with name validation
│   │   ├── db.ts         # PostgreSQL schema, migrations, conditional ALTER idempotents
│   │   ├── seed.ts       # Admin seeding and demo event population
│   │   ├── app.ts        # Express configuration (helmet, CORS, rate limiting, error handlers)
│   │   └── server.ts     # App entry point (migrate + seed + listen)
│   ├── tests/            # Jest + Supertest test suites (62 tests, 5 suites)
│   ├── .env              # Backend environment variables
│   ├── docker-compose.yml # Docker Compose configuration
│   └── db/
│       └── init.sql      # Database initialisation (mindjam_test creation)
│
├── frontend/             # React + Vite + Tailwind SPA
│   ├── src/
│   │   ├── components/   # React UI components (AuthForm, Events, EventCard, Dashboard, etc.)
│   │   ├── api.js        # API client with real/mock API selection via VITE_API_URL
│   │   ├── mockApi.js    # In-browser mock data (localStorage-based)
│   │   ├── App.jsx       # Main application shell
│   │   ├── main.jsx      # Entry point
│   │   ├── index.css     # Tailwind base styles
│   │   └── utils.js      # Utility functions
│   ├── .env              # Frontend environment (VITE_API_URL)
│   ├── vite.config.js    # Vite configuration
│   └── tailwind.config.js # Tailwind customisation (colours, fonts)
│
└── README.md             # This file
```


Admin login: `admin@stubly.dev` / `admin123`. Registering creates a normal user.
Set `VITE_API_URL` once your real backend is running.


PASS tests/edgecases.test.ts
PASS tests/api.test.ts
PASS tests/Lifecycle.test.ts
  ΓùÅ Console

    console.log
      [SIMULATED] Refund succeeded for payment PAY-6C1F75EC57, amount 200, ref 
REF-242C982D

      at log (src/payments.ts:40:13)

    console.log
      [SIMULATED] Refund succeeded for payment PAY-2AA88D3923, amount 100, ref 
REF-AE0BE866

      at log (src/payments.ts:40:13)

PASS tests/payments.test.ts
PASS tests/analytics.test.ts
---------------|---------|----------|---------|---------|---------------------
File           | % Stmts | % Branch | % Funcs | % Lines | Uncovered Line #s   
---------------|---------|----------|---------|---------|---------------------
All files      |   92.58 |    74.59 |      94 |   94.19 |                     
 Categories.ts |   36.36 |        0 |       0 |      40 | 13-14,19-30         
 analytics.ts  |     100 |    66.66 |     100 |     100 | 6,62                
 app.ts        |   93.75 |    33.33 |     100 |   96.55 | 40                  
 auth.ts       |   97.56 |    83.87 |     100 |   97.05 | 43                  
 bookings.ts   |   98.27 |    91.66 |     100 |     100 | 85                  
 db.ts         |     100 |      100 |     100 |     100 |                     
 errors.ts     |     100 |      100 |     100 |     100 |                     
 events.ts     |   95.55 |    86.36 |     100 |     100 | 49,54,81,93,108,138 
 payments.ts   |   91.17 |     62.5 |     100 |      90 | 38,82-86            
---------------|---------|----------|---------|---------|---------------------

Test Suites: 5 passed, 5 total
Tests:       62 passed, 62 total
Snapshots:   0 total
Time:        12.616 s, estimated 16 s
Ran all test suites.

## My AI Usage

### Tools used
- **Claude (Anthropic)** was my main assistant for planning, code generation, debugging and tests.
- [Add any other tool you really used, such as Copilot or ChatGPT. Delete this line if none.]

### How I used them
- **Planning:** I gave Claude the assessment PDF and discussed the design. We chose Node.js/TypeScript with Express, PostgreSQL and React with Tailwind. We designed booking as one conditional `UPDATE` inside a transaction, so two users can never take the same last ticket.
- **First drafts:** Claude generated the initial backend (auth, events, bookings), the database schema, the React frontend, the admin analytics dashboard, a simulated payment step, a QR-code ticket and the Jest/Supertest test suite.
- **Debugging:** I pasted terminal output and test failures into the chat and asked for explanations and fixes. Examples are a PostgreSQL permission and login error, a rate limiter that blocked the tests, and a regression where started events could still be booked.
- **What I did myself:  i directed the AI to use specific libraries and ui designs ,  Real world logic ,interactive ui  features 

### What I checked and what went wrong
- AI output was not accepted blindly. The test suite caught real problems: started events could still be booked after a status-based change, and the login rate limit blocked the tests. iIanalysed the logic and asked ai about real world secenarios what will happen and based on real world secnario I changed the logic for event cancellation by admin, updating event, addd seats etc
- The payment step is simulated

### Reflection
AI made me much faster, especially on boilerplate, test setup and unfamiliar areas such as database transactions and concurrency. The cost was that I had to verify everything: generated code can contain wrong assumptions, and I only trust behaviour that a test or my own run has confirmed. 
### Transparency
Commits where AI helped include a `Co-authored-by` trailer. My unedited chat history is in the `prompts/` folder.

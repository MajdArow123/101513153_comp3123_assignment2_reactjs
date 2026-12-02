# Employee Management App (COMP3123 Assignment 2)

**Author:** Mjd Arow — 101513153

A full-stack MERN application where users sign up, log in and manage **their own** employee
records: list, add, view, edit, delete, search by department/position, and upload a profile
picture for each employee. The secure Express API from Assignment 1 was updated for the React
frontend (search, picture upload, CORS), and the whole system runs with **Docker Compose**.

---

## Table of contents

1. [Project](#1-project)
2. [Installation and running](#2-installation-and-running)
3. [Configuration (environment variables)](#3-configuration-environment-variables)
4. [API](#4-api)
5. [Authentication and authorization](#5-authentication-and-authorization)
6. [Security](#6-security)
7. [Frontend](#7-frontend)
8. [Logging and health check](#8-logging-and-health-check)
9. [Testing](#9-testing)
10. [Test accounts](#10-test-accounts)
11. [Known limitations](#11-known-limitations)

---

## 1. Project

### Purpose

Each user manages a private list of employees. The backend makes sure a user can never read,
change, delete or search another user's employees, even by typing an id into the URL or calling
the API directly. The frontend only ever shows what the backend returns.

### Tech stack

| Layer | Technology | Used for |
|---|---|---|
| Frontend | **React 19** + **Vite** | UI. Built with Vite instead of create-react-app (faster dev server and builds; CRA is no longer maintained) |
| | **Material UI (MUI)** | Components, theme, responsive layout |
| | **react-router-dom 7** | Routes and protected routes |
| | **Axios** | HTTP client with interceptors |
| | **TanStack Query** | Server data: caching, loading/error states, refetching after changes |
| Backend | **Node.js** + **Express 5** | REST API |
| | **MongoDB** + **Mongoose** | Database (`comp3123_assignment2`) and schemas |
| | **jsonwebtoken**, **bcryptjs** | JWT authentication, password hashing |
| | **helmet**, **cors**, **express-rate-limit**, **express-validator** | Security headers, CORS whitelist, rate limits, input validation |
| | **Multer** | Profile picture upload |
| | **winston** + **morgan** | Logging |
| Deployment | **Docker Compose** | mongo, mongo-express, backend, frontend (nginx) |

### Architecture

```
                    your computer (host)                      │  Docker network (internal)
                                                              │
 ┌───────────┐  GET pages   ┌──────────────────────────────┐  │
 │           │ ───────────> │ frontend  nginx :80          │  │
 │           │              │ published as localhost:3000  │  │
 │  Browser  │              └──────────────────────────────┘  │
 │ (React    │                                                │
 │  app runs │  REST + JWT  ┌──────────────────────────────┐  │  mongodb://mongo:27017
 │  here)    │ ───────────> │ backend  Express :5000       │ ─┼─────────────┐
 │           │  /uploads    │ published as localhost:5000  │  │             v
 │           │              └──────────────────────────────┘  │  ┌──────────────────────┐
 │           │                                                │  │ mongo :27017         │
 │           │  DB viewer   ┌──────────────────────────────┐  │  │ NOT published        │
 │           │ ───────────> │ mongo-express :8081          │ ─┼─>│ (internal only)      │
 └───────────┘              └──────────────────────────────┘  │  └──────────────────────┘
```

1. nginx sends the built React files to the browser. From then on, the React code runs **in the browser**.
2. React calls the API at `http://localhost:5000/api/v1/...` with Axios, sending the JWT in the
   `Authorization` header. Pictures are loaded from `http://localhost:5000/uploads/...`.
3. Only the backend talks to MongoDB, using the Compose **service name** `mongo`. The database
   port is not published, so the browser (or anything else on your computer) can't reach it.

### Project structure

```
101513153_comp3123_assignment2_reactjs/
├── docker-compose.yml           # the 4 services, volumes and health checks
├── .env.example                 # mongo-express login (used by docker-compose.yml)
├── README.md
├── postman/
│   ├── COMP3123_Assignment2.postman_collection.json
│   └── fixtures/                # test images: valid.png, valid-replacement.png, fake.png, too-big.jpg
├── backend/
│   ├── Dockerfile  .dockerignore  .env.example  package.json  server.js
│   ├── logs/                    # app.log + error.log (git-ignored, .gitkeep only)
│   ├── uploads/                 # profile pictures (git-ignored, .gitkeep only)
│   └── src/
│       ├── app.js               # middleware order + routes
│       ├── config/              # env.js (validates env vars), db.js
│       ├── routes/              # health, user, employee
│       ├── validators/          # express-validator rules
│       ├── middleware/          # auth, upload (Multer), rate limiters, validate, errorHandler, ...
│       ├── controllers/         # HTTP layer: read request -> call service -> send response
│       ├── services/            # business logic, ownership checks
│       ├── models/              # User, Employee
│       └── utils/               # logger (with redaction), AppError, escapeRegex, uploadFiles, ...
└── frontend/
    ├── Dockerfile  .dockerignore  nginx.conf  .env.example  index.html  vite.config.js
    ├── public/                  # favicon, placeholder-avatar.svg
    └── src/
        ├── main.jsx  App.jsx  theme.js
        ├── api/                 # axiosClient.js (interceptors), auth.api.js, employees.api.js
        ├── context/             # AuthContext (session), NotificationContext (toasts)
        ├── hooks/               # useEmployees (TanStack Query), useDebounce, usePageTitle
        ├── components/          # NavBar, ProtectedRoute, EmployeeTable, EmployeeForm, ImagePicker, ...
        ├── pages/               # Login, Signup, EmployeeList, Add, Details, Edit, NotFound
        └── utils/               # errors.js, validation.js, session.js, format.js, imageUrl.js
```

Backend request flow: `route -> rate limiter -> auth -> (upload) -> validators -> validate -> controller -> service -> model`.
Any error at any step goes to `errorHandler`, so every error response has the same shape.

---

## 2. Installation and running

### Requirements

- **Docker Desktop** (for the Docker option), or
- **Node.js 22+** and a MongoDB instance (for running without Docker)
- Optional: **Postman** or **newman** for the API tests

### 2.1 Clone the repository

```bash
git clone https://github.com/MajdArow123/101513153_comp3123_assignment2_reactjs.git
cd 101513153_comp3123_assignment2_reactjs
```

### 2.2 Configure environment variables

There are three `.env` files. Each one has a committed `.env.example` template; the real
`.env` files are git-ignored.

```bash
cp .env.example .env                    # mongo-express login (Docker only)
cp backend/.env.example backend/.env    # backend settings and JWT secret
cp frontend/.env.example frontend/.env  # backend URL for the React app (only for npm run dev)
```

Then edit them:

- **`.env`**: choose a password for mongo-express (`ME_PASSWORD`).
- **`backend/.env`**: set `JWT_SECRET` to a long random string. You can generate one with:
  ```bash
  node -e "console.log(require('crypto').randomBytes(48).toString('hex'))"
  ```
  With Docker you don't need to change anything else: `docker-compose.yml` overrides
  `MONGODB_URI`, `DB_NAME`, `PORT`, `CORS_ORIGIN` and `NODE_ENV`.
- **`frontend/.env`**: the default `VITE_API_URL=http://localhost:5000` works for local
  development. (Docker sets this value itself at build time.)

All variables are explained in [Configuration](#3-configuration-environment-variables).

### 2.3 Run with Docker Compose (recommended)

```bash
docker compose up --build
```

The first build takes a few minutes. When `docker compose ps` shows the backend as **(healthy)**, open:

| What | URL |
|---|---|
| React app | http://localhost:3000 |
| API health check | http://localhost:5000/health |
| mongo-express (database viewer) | http://localhost:8081 (login from the root `.env`) |

Useful commands:

```bash
docker compose ps           # status and health of each service
docker compose logs backend # backend console output
docker compose down         # stop (data and pictures are kept in volumes)
docker compose down -v      # stop AND delete the database and uploaded pictures
```

**Volumes:** `mongo-data` keeps the database and `uploads-data` keeps the profile pictures, so both
survive `docker compose down` and rebuilds. `backend/logs` is mounted from your computer, so the log
files are visible there.

### 2.4 Running without Docker

1. **Start MongoDB.** The easiest way is a single MongoDB container, reachable only from your own computer:
   ```bash
   docker run -d --name a2-dev-mongo -p 127.0.0.1:27017:27017 -v a2-dev-mongo-data:/data/db mongo:7
   ```
   (Later, start it again with `docker start a2-dev-mongo`.) A locally installed MongoDB or a
   MongoDB Atlas connection string also works.
2. **Backend.** In `backend/.env`, set `MONGODB_URI=mongodb://localhost:27017/comp3123_assignment2`
   and `CORS_ORIGIN=http://localhost:3000`, then:
   ```bash
   cd backend
   npm install
   npm run dev      # or: npm start
   ```
   The API runs on http://localhost:5000. Check http://localhost:5000/health shows `"database": "connected"`.
3. **Frontend** (in a second terminal):
   ```bash
   cd frontend
   npm install
   npm run dev
   ```
   Open http://localhost:3000.

Stop the Docker stack first (`docker compose down`) if it is running, because it uses the same ports.

### 2.5 Run the API tests

See [Testing](#9-testing) for the Postman / newman instructions.

---

## 3. Configuration (environment variables)

No real secrets are shown here. Values in the "Example" column are placeholders or defaults.

### Root `.env` (read by `docker-compose.yml`)

| Variable | Example | Description |
|---|---|---|
| `ME_USERNAME` | `admin` | mongo-express login name. Compose refuses to start if it is missing. |
| `ME_PASSWORD` | `replace_with_a_strong_password` | mongo-express login password. Compose refuses to start if it is missing. |

### `backend/.env`

| Variable | Required | Example / default | Description |
|---|---|---|---|
| `MONGODB_URI` | **yes** | `mongodb://localhost:27017/comp3123_assignment2` | MongoDB connection string. In Docker: `mongodb://mongo:27017/comp3123_assignment2` (set in `docker-compose.yml`). |
| `DB_NAME` | no | `comp3123_assignment2` | Database name. Defaults to the required name. |
| `JWT_SECRET` | **yes** | `replace_with_a_long_random_secret` | Secret used to sign JWTs. Use a long random string. |
| `JWT_EXPIRES_IN` | no | `1h` | How long a login token is valid (e.g. `30m`, `1h`). |
| `CORS_ORIGIN` | **yes** | `http://localhost:3000` | Frontend origin(s) allowed to call the API, comma-separated. `*` is refused at startup. |
| `PORT` | no | `5000` | Port the API listens on. |
| `NODE_ENV` | no | `development` | `production` hides error details from responses. Docker sets `production`. |
| `UPLOAD_MAX_MB` | no | `2` | Maximum profile picture size in MB. |
| `AUTH_RATE_LIMIT_MAX` | no | `5` | Max signup / login requests per window per IP. |
| `AUTH_RATE_LIMIT_WINDOW_MIN` | no | `15` | Signup / login window, in minutes. |
| `API_RATE_LIMIT_MAX` | no | `100` | Max requests to `/api/*` per window per IP. |
| `API_RATE_LIMIT_WINDOW_MIN` | no | `15` | API window, in minutes. |

If `MONGODB_URI`, `JWT_SECRET` or `CORS_ORIGIN` is missing, the backend **refuses to start** with
`Missing required environment variable(s): ...`.

### `frontend/.env`

| Variable | Example | Description |
|---|---|---|
| `VITE_API_URL` | `http://localhost:5000` | Backend address **as the browser sees it** (no `/api/v1`, no trailing slash). |

`VITE_*` variables are copied into the JavaScript bundle at build time and are visible to anyone who
opens the app, so the frontend never contains secrets. In Docker the value is passed as a build
argument. It is `http://localhost:5000` and **not** `http://backend:5000`, because the React code
runs in the browser on your computer, which can't resolve Compose service names. Only
container-to-container traffic (backend → mongo) uses service names.

---

## 4. API

Base URL: `http://localhost:5000`. All responses are JSON in one of two shapes:

```json
{ "status": true, "message": "Employee created successfully", "data": { } }
{ "status": false, "message": "Validation failed", "errors": [ { "field": "email", "message": "Email format is invalid" } ] }
```

(`errors` only appears for field-level problems; `DELETE` returns 204 with no body.)

### Endpoints

| # | Method | Path | Auth | Success | Possible errors |
|---|---|---|---|---|---|
| 1 | POST | `/api/v1/user/signup` | – | **201** | 400, 409, 429 |
| 2 | POST | `/api/v1/user/login` | – | **200** | 400, 401, 429 |
| 3 | GET | `/api/v1/emp/employees` | JWT | **200** | 401, 429 |
| 4 | POST | `/api/v1/emp/employees` (JSON or multipart) | JWT | **201** | 400, 401, 429 |
| 5 | GET | `/api/v1/emp/employees/{eid}` | JWT | **200** | 400, 401, 403, 404 |
| 6 | PUT | `/api/v1/emp/employees/{eid}` (JSON or multipart) | JWT | **200** | 400, 401, 403, 404 |
| 7 | DELETE | `/api/v1/emp/employees?eid={id}` | JWT | **204** | 400, 401, 403, 404 |
| 8 | GET | `/api/v1/emp/employees/search?department=&position=` | JWT | **200** | 400, 401 |
| – | GET | `/health` | – | 200 | – |
| – | GET | `/uploads/{file}` | – | 200 | 404 |

- **400**: validation failed, invalid id, unknown fields, wrong file type or size.
- **401**: no token, malformed header, invalid or expired token, or wrong login.
- **403**: the employee belongs to another user. **404**: no employee with that id.
- **409**: username or email already registered. **429**: rate limit exceeded (with a `Retry-After` header).
- **500**: unexpected server error (no details are sent in production).

### Signup and login

```http
POST /api/v1/user/signup
Content-Type: application/json

{ "username": "alice_test", "email": "alice@example.com", "password": "Test1234!" }
```

`201` returns the user (never the password). Login takes `password` plus **exactly one** of
`username` or `email`:

```http
POST /api/v1/user/login
Content-Type: application/json

{ "username": "alice_test", "password": "Test1234!" }
```

```json
{
  "status": true,
  "message": "Login successful",
  "data": {
    "token": "<JWT>",
    "tokenType": "Bearer",
    "expiresIn": "1h",
    "user": { "_id": "...", "username": "alice_test", "email": "alice@example.com" }
  }
}
```

A wrong username **or** password gives the same `401 Invalid credentials`.

### Employee object

```json
{
  "_id": "6b06f1ebda2ea794c1c9f9a5",
  "first_name": "Jane",
  "last_name": "Doe",
  "email": "jane.doe@example.com",
  "position": "Software Developer",
  "department": "Engineering",
  "salary": 75000,
  "date_of_joining": "2024-01-15T00:00:00.000Z",
  "profile_picture": "/uploads/612454ac-9371-4a04-8199-cded4726f7a3.png",
  "user": "6b06f1e5da2ea794c1c9f99f",
  "created_at": "2026-11-25T14:20:11.000Z",
  "updated_at": "2026-11-25T14:20:11.000Z"
}
```

`profile_picture` is `null` when there is no picture. The frontend shows it as
`http://localhost:5000` + the path (or a placeholder avatar). All GET endpoints (list, single, search)
return it.

**Field rules:** all 7 fields are required on create. `first_name` / `last_name` ≤ 50 characters,
`position` / `department` ≤ 100, a valid `email`, `salary` a number > 0, and `date_of_joining` a real
ISO date (`2024-01-15`; `2024-02-30` is rejected). On update every field is optional, but at least
one field **or** a new picture is required. Unknown fields are rejected, and the owner (`user`) can
never be set or changed by the client.

### Search (new)

```http
GET /api/v1/emp/employees/search?department=eng&position=dev
Authorization: Bearer <JWT>
```

```json
{
  "status": true,
  "message": "Search completed successfully",
  "data": [
    { "_id": "...", "first_name": "Liam", "position": "Developer", "department": "Engineering", "...": "..." }
  ]
}
```

- `department`, `position`, or both. Matching is **case-insensitive** and **partial**
  (`eng` matches `Engineering`). With both, an employee must match both.
- Only the **logged-in user's** employees are searched: the query always includes `user: <id from the JWT>`.
- The search text is **escaped** before it is used in a regular expression, so `.*` or `(` are searched
  as plain text and can't change the query.
- Each term is trimmed and at most 100 characters. No term at all, a repeated parameter
  (`?department=a&department=b`) or any other query parameter gives `400`.
- No matches gives `200` with `"data": []`.
- The route is defined **before** `/employees/{eid}`, so `search` is never treated as an id.

### Profile picture upload (new)

`POST` and `PUT` accept `multipart/form-data`: the normal employee fields as text, plus an optional
file in the field **`profile_picture`**.

```bash
curl -X POST http://localhost:5000/api/v1/emp/employees \
  -H "Authorization: Bearer <JWT>" \
  -F first_name=Jane -F last_name=Doe -F email=jane.doe@example.com \
  -F position="Software Developer" -F department=Engineering \
  -F salary=75000 -F date_of_joining=2024-01-15 \
  -F profile_picture=@postman/fixtures/valid.png
```

The response is the employee with `"profile_picture": "/uploads/<uuid>.png"`. A `PUT` with only a
picture is allowed and replaces it.

Upload rules:

| Rule | Result if broken |
|---|---|
| Only **JPEG, PNG or WebP**. The declared type is checked first, then the file's **first bytes** ("magic bytes") after saving, so a text file renamed to `.png` is rejected. | `400 Profile picture must be a JPEG, PNG or WebP image` |
| Maximum **2 MB** (`UPLOAD_MAX_MB`) | `400 Profile picture must be 2 MB or smaller` |
| Exactly one file, in the field `profile_picture` | `400 Only one file, in the field 'profile_picture', is allowed` |
| A text field called `profile_picture` (trying to set the path) | `400 Unknown fields are not allowed` |

- The stored name is a random **UUID** plus an extension chosen from the file type. The original file
  name is never used, so there is no path traversal and no executable upload.
- If any later step fails (validation, ownership, database), the uploaded file is deleted.
- Replacing a picture deletes the old file. Deleting an employee deletes their picture.
- Ownership still applies: you can't upload or replace a picture for another user's employee (403).
- Files are served by `express.static` at `/uploads/...`, with hidden files and folder listings disabled.

---

## 5. Authentication and authorization

### Signup, login and JWT

1. **Signup:** the backend validates the input, hashes the password with bcrypt (12 rounds) in the
   User model's `pre('save')` hook, and saves the user. The hash is never returned.
2. **Login:** the backend finds the user by username or email and compares the password with
   bcrypt. On success it signs a **JWT** (HS256, payload `{ sub: <userId> }`, expires after
   `JWT_EXPIRES_IN`, default 1 hour).
3. **Protected requests:** the client sends `Authorization: Bearer <token>`. The `auth` middleware
   verifies the signature and expiry (algorithm pinned to HS256) and sets `req.user.id` **from the token only**.

### How the frontend stores and sends the token

- After login, `AuthContext` saves the token and the user in **localStorage** (keys `token` and
  `user`) and in React state, so the session survives a page refresh.
- On startup the app reads localStorage and drops the session immediately if the token's `exp` has passed.
- A **request interceptor** in `src/api/axiosClient.js` adds `Authorization: Bearer <token>` to every API call.
- A **response interceptor** watches for `401`. Any 401 except on login/signup (an expired, invalid or
  tampered token) logs the user out, clears the cached data and redirects to `/login` with
  "Your session has expired, please log in again".
- **Logout** clears localStorage, the React state and the TanStack Query cache, then redirects to
  `/login` with `replace`, so the Back button can't show protected data.

**Trade-off:** localStorage can be read by JavaScript, so a successful XSS attack could steal the token.
An **httpOnly cookie** would be safer against XSS (but then CSRF protection is needed). localStorage was
chosen because the spec allows it and it keeps the flow simple. The risk is reduced because React
escapes all rendered text, the app never injects raw HTML, and tokens expire after 1 hour.

### How a user can only access their own employees

Ownership is enforced **on the server**; the frontend is never trusted.

- The owner id always comes from the verified JWT (`req.user.id`). A user id in the body, URL or
  query string is ignored or rejected.
- **Create:** `user` is set to `req.user.id`.
- **List and search:** every query includes `{ user: req.user.id }`.
- **Get / update / delete by id:** invalid id → **400**, unknown id → **404**, someone else's
  employee → **403** (and the attempt is logged). The update and delete also use the filter
  `{ _id: eid, user: req.user.id }`, so even the database write can only touch the caller's own document.
- The `user` field is immutable in the schema, and a `PUT` that includes it gets 400.

In the UI, opening another user's employee (`/employees/<B's id>` or `/employees/<B's id>/edit`)
shows the same "Employee not found" screen for 400, 403 and 404, so it doesn't reveal whether that
employee exists.

---

## 6. Security

| Measure | Details |
|---|---|
| **Password hashing** | bcrypt with 12 salt rounds. Passwords are 8–72 characters with a letter and a number (72 is bcrypt's input limit). The hash has `select: false` and is removed from JSON. Login runs a bcrypt comparison even for unknown users, so the response time doesn't reveal which usernames exist. |
| **JWT** | Signed with `JWT_SECRET`, algorithm pinned to HS256 (blocks `alg: none` tricks), 1-hour expiry, user id taken only from the token. |
| **Helmet** | Security headers on every response (`X-Content-Type-Options: nosniff`, `Content-Security-Policy`, `X-Frame-Options`, HSTS, no `X-Powered-By`). `Cross-Origin-Resource-Policy` is set to `cross-origin` so the React app on port 3000 can display pictures served from port 5000. |
| **Rate limiting** | Signup and login: 5 requests / 15 min per IP each. All `/api` routes: 100 / 15 min per IP. `429` responses include `Retry-After`, which the UI turns into "try again in N minutes". |
| **Input validation** | express-validator on every body, URL parameter and query string; unknown fields are rejected; strings are trimmed; JSON bodies are limited to 10 KB. Submitted values are never echoed back in errors. |
| **Search safety** | Search text is regex-escaped and always combined with the owner filter. |
| **CORS** | Only the origins in `CORS_ORIGIN` (`http://localhost:3000`) are allowed; a wildcard is refused at startup. Allowed methods and headers are listed explicitly, and `Retry-After` / `RateLimit` are exposed so the frontend can read them. |
| **File uploads** | JPEG/PNG/WebP only (type + magic bytes), 2 MB max, one file, UUID file names, failed uploads deleted, old pictures cleaned up. |
| **Environment variables** | All secrets live in git-ignored `.env` files; only `.env.example` templates are committed. The backend refuses to start without its required variables. |
| **Error responses** | One JSON shape; no stack traces or internal details in production. |
| **Docker** | The backend container runs as the unprivileged `node` user, with no `.env` or dev dependencies in the image. MongoDB is **not published** to the host. mongo-express requires a login. |

---

## 7. Frontend

### Routes

| Path | Page | Access |
|---|---|---|
| `/login` | Login (username **or** email + password) | Logged-out only (a logged-in user is redirected to `/employees`) |
| `/signup` | Signup (username, email, password, confirm password) | Logged-out only |
| `/employees` | Employee list with search (`?department=&position=` in the URL) | Logged in |
| `/employees/add` | Add employee (with picture) | Logged in |
| `/employees/:id` | Employee details | Logged in |
| `/employees/:id/edit` | Edit employee (pre-filled, picture can be replaced) | Logged in |
| `/` | Redirects to `/employees` | – |
| `*` | Page not found | – |

`ProtectedRoute` redirects logged-out users to `/login` and remembers where they were going, so they
return there after logging in. `PublicOnlyRoute` does the opposite for `/login` and `/signup`.

### Main components

| Component | Role |
|---|---|
| `NavBar` | Links depend on the login state; collapses into a menu under 900 px; Logout button |
| `EmployeeTable` | Table on wide screens, cards on small screens; View / Edit / Delete buttons with aria-labels; skeleton rows while loading |
| `SearchBar` | Department and position fields, Search (or Enter) and Clear |
| `EmployeeForm` | Shared by Add and Edit: controlled fields, client validation that matches the backend, server field errors shown under each field, sends `FormData` |
| `ImagePicker` | Choose a picture, check its type and size in the browser, preview it with `URL.createObjectURL`, show backend rejection messages |
| `EmployeeAvatar` | Shows the picture, or a placeholder if there is none or it fails to load |
| `ConfirmDialog` | Delete confirmation; focus starts on Cancel |
| `StatusViews`, `EmployeeNotFound`, `ErrorBoundary` | Empty, error and "not found / no access" screens |

### State and session management

- **Session:** `AuthContext` (React Context) holds the token and user, saved in localStorage.
- **Server data:** **TanStack Query** caches the list (`['employees']`), search results
  (`['employees','search',params]`) and single employees (`['employee', id]`). After a create, update
  or delete, the affected queries are refreshed automatically. Search keeps the previous results on
  screen while the next ones load.
- **Search** is debounced (400 ms, or immediately on Enter) and always calls the backend search API;
  the list is never filtered in the browser.
- **Notifications:** `NotificationContext` shows success and error toasts.

### Axios configuration (`src/api/axiosClient.js`)

- `baseURL` = `VITE_API_URL` + `/api/v1`, with a 15-second timeout.
- Request interceptor: adds the Bearer token.
- Response interceptor: a 401 (except on login/signup) triggers logout with a "session expired" message.
- `src/utils/errors.js` turns every failure into a friendly message: network down, timeout, 400 (with
  field errors), 401, 403/404, 409, 413, 429 (with the minutes from `Retry-After`), 503 and 5xx.
  Raw error objects and stack traces are never shown.

### UX and accessibility

Responsive from 375 px phones to desktop, loading skeletons, empty and error states with retry,
toasts, a page title per route, labelled inputs, error messages announced to screen readers, a
"Skip to main content" link, and visible keyboard focus.

---

## 8. Logging and health check

### Logs

- **Where:** `backend/logs/app.log` (everything) and `backend/logs/error.log` (errors only), as JSON
  lines, plus the console. In Docker the folder is mounted from the host, so the files appear in
  `backend/logs/` on your computer.
- **What is logged:** server start and database connection; every request (method, path, status,
  response time, IP); signups, logins and failed logins (with the internal reason); authentication
  failures (missing / invalid / expired token); validation failures (field names only); authorization
  failures (403); rate-limit hits; CORS requests from disallowed origins; employee create / update /
  delete / search (ids and counts, no personal data); and errors (stack traces in the log file only).
- **What is never logged:** passwords, JWTs, the `Authorization` header, `JWT_SECRET`, the MongoDB URI
  and request bodies. The logger redacts any field named like `password`, `token`, `secret`,
  `authorization` or `mongodb_uri`, and any text that looks like a JWT, a Bearer token or a
  `mongodb://` URI, replacing it with `[REDACTED]`.

Example entries:

```json
{"level":"info","message":"Login successful","loginBy":"username","userId":"6b06f1e5da2ea794c1c9f99f","timestamp":"..."}
{"level":"warn","message":"Authorization failed: user does not own this employee","action":"read","employeeId":"...","userId":"...","timestamp":"..."}
{"level":"warn","message":"Rate limit exceeded","limiter":"login","ip":"::1","method":"POST","path":"/api/v1/user/login","timestamp":"..."}
```

### Health check

`GET http://localhost:5000/health` (not rate limited)

```json
{
  "status": "ok",
  "uptime": 15,
  "timestamp": "2026-11-27T18:38:23.805Z",
  "environment": "production",
  "database": "connected"
}
```

`status` is `"degraded"` when the API is running but MongoDB isn't connected. The Docker health check
treats only `"status":"ok"` as healthy, and the frontend container waits for it before starting.

---

## 9. Testing

### Postman / newman

The collection `postman/COMP3123_Assignment2.postman_collection.json` has 66 requests with test
scripts, covering success and failure cases. Run the folders in order:

1. **Health**
2. **Signup**: Users A and B, duplicates (409), invalid email, weak password, missing fields
3. **Login**: by username, by email, wrong password (401)
4. **Employees (User A)**: full CRUD, validation errors, invalid ids
5. **Cross-user ownership**: User B can't read, update or delete User A's employee (403)
6. **Search**: by department, position and both; case-insensitive; no matches (`[]`); regex characters are literal; no parameters / unknown parameter (400); no JWT (401); User B can't see A's employees
7. **Profile pictures**: upload, picture URL served and returned by GET; text file renamed `.png`, file over 2 MB and two files rejected; replace (old file deleted); User B can't replace A's picture; deleting the employee deletes the picture
8. **CORS**: preflight from the frontend origin and from another origin; rate-limit headers readable by the frontend
9. **Rate limiting (run last)**: 429 with `Retry-After`

`{{baseUrl}}` is `http://localhost:5000` for both `npm run dev` and Docker. Usernames are generated
per run, so the collection can be run repeatedly.

A full run sends more requests than the default rate limits allow, so start the backend with higher
limits for testing, and restart it before each run (the counters are kept in memory):

```bash
# without Docker
cd backend && AUTH_RATE_LIMIT_MAX=20 API_RATE_LIMIT_MAX=300 npm start

# with Docker: put the two values in backend/.env, then
docker compose up -d --force-recreate backend
```

Run it from the terminal with newman (from the repository root):

```bash
npx newman run postman/COMP3123_Assignment2.postman_collection.json --working-dir postman
```

`--working-dir postman` lets newman find the test images in `postman/fixtures`. In the Postman app,
if a file shows as missing, re-select it in the request's Body → form-data tab (or set
Settings → General → Working directory to the `postman` folder).

### Two-user security test (through the UI)

1. Sign up **User A** and **User B** (see [Test accounts](#10-test-accounts)) and add a few employees for each.
2. Log in as **A**: the list shows only A's employees, and a search (e.g. by a department both users
   have) returns only A's employees.
3. Copy the id of one of **B's** employees (from B's session or mongo-express) and, as A, open
   `/employees/<B's id>` and `/employees/<B's id>/edit`: both show **"Employee not found"**, and A
   has no way to delete it.
4. Repeat steps 2–3 logged in as **B**.

Other UI checks: logged-out visit to `/employees` redirects to `/login`; editing the token in
DevTools → Application → localStorage and then clicking anything shows "session expired"; six wrong
logins show "Too many attempts…"; picture upload success with preview, a `.pdf`/`.txt` rejected, and
a file over 2 MB rejected.

---

## 10. Test accounts

Fake accounts used for testing and screenshots. On a fresh database, create them through the
Signup page first.

| User | Username | Email | Password |
|---|---|---|---|
| User A | `alice_test` | `alice@example.com` | `Test1234!` |
| User B | `bob_test` | `bob@example.com` | `Test1234!` |

---

## 11. Known limitations

- **Token in localStorage:** readable by JavaScript, so an XSS bug could expose it (see the
  trade-off in section 5). There is no refresh token: after 1 hour the user logs in again, and a
  token can't be revoked before it expires (logout only removes it from the browser).
- **In-memory rate limiter:** counters reset when the backend restarts, and several backend
  instances would each keep their own counts (a shared store such as Redis would fix this).
- **Pictures on local disk:** stored in the `uploads-data` volume on one machine. Scaling to several
  servers or a cloud host would need shared or cloud storage (e.g. Cloudinary or S3).
- **Fixed origins in Docker:** `CORS_ORIGIN` and `VITE_API_URL` are set for `localhost`. Opening the
  app as `http://127.0.0.1:3000` or from another device needs those two values changed and the
  frontend rebuilt.
- **Local-only HTTP:** the Docker setup is for local use. A real deployment would put HTTPS in front
  of the frontend, the API and mongo-express (or leave mongo-express out).
- **No pagination:** the list and search return all of a user's employees, which is fine for the
  small data sets in this assignment.
- **Bundle size:** `vite build` warns that the JavaScript bundle is over 500 KB (mostly MUI). It
  still loads quickly locally; code-splitting the routes would reduce it.

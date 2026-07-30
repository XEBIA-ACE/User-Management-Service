# AGENTS.md — User Management Service

## 1. Stack

| Technology | Role |
|---|---|
| **Node.js 20 LTS** | Runtime environment |
| **Express 4.x** | HTTP server and routing framework |
| **jsonwebtoken** | JWT creation, signing, and verification |
| **bcryptjs** | Password hashing and comparison |
| **mysql2** | MySQL driver with promise support |
| **AWS RDS (MySQL 8.x)** | Managed relational database |
| **Sequelize 6.x** | ORM for schema definition, migrations, and queries |
| **express-validator** | Request body/param validation middleware |
| **helmet** | HTTP security headers |
| **cors** | Cross-origin resource sharing middleware |
| **morgan** | HTTP request logging |
| **dotenv** | Environment variable loading |
| **Winston** | Structured application logging |
| **Jest** | Unit and integration test runner |
| **Supertest** | HTTP integration testing against Express app |
| **nodemon** | Development auto-reload |
| **ESLint + Prettier** | Code style enforcement |

---

## 2. Project Structure

```
user-management-service/
├── src/
│   ├── config/
│   │   ├── database.js          # Sequelize instance, RDS connection config
│   │   ├── jwt.js               # JWT secret, expiry constants, sign/verify helpers
│   │   └── app.js               # Express app factory (no listen call)
│   ├── controllers/
│   │   └── auth.controller.js   # Route handler functions: register, login, logout, verify
│   ├── middleware/
│   │   ├── authenticate.js      # JWT verification middleware, attaches req.user
│   │   ├── errorHandler.js      # Centralised error handler, maps errors to HTTP codes
│   │   └── validate.js          # express-validator result checker middleware
│   ├── models/
│   │   └── user.model.js        # Sequelize User model: id, email, passwordHash, isVerified, createdAt, updatedAt
│   ├── repositories/
│   │   └── user.repository.js   # All DB queries: findByEmail, findById, create, updateVerified
│   ├── routes/
│   │   └── auth.routes.js       # Express Router: POST /register, POST /login, POST /logout, GET /verify
│   ├── services/
│   │   └── auth.service.js      # Business logic: enforces email uniqueness, hashes passwords, issues tokens
│   ├── utils/
│   │   ├── logger.js            # Winston logger instance
│   │   └── apiResponse.js       # Standardised JSON response helpers: success(), error()
│   └── server.js                # Entry point: loads env, calls app.listen
├── migrations/
│   └── 20240101000000-create-users.js  # Sequelize migration for users table
├── seeders/                     # Optional Sequelize seeders for dev/test data
├── tests/
│   ├── unit/
│   │   ├── services/
│   │   │   └── auth.service.test.js
│   │   ├── middleware/
│   │   │   └── authenticate.test.js
│   │   └── utils/
│   │       └── apiResponse.test.js
│   ├── integration/
│   │   └── auth.routes.test.js  # Supertest against full Express app with test DB
│   └── helpers/
│       └── testDb.js            # Test DB setup/teardown utilities
├── .env.example                 # Template for required environment variables
├── .env.test                    # Environment overrides for test runs
├── .eslintrc.js                 # ESLint config (eslint:recommended + prettier)
├── .prettierrc                  # Prettier config
├── .gitignore
├── docker-compose.yml           # Local dev: app + MySQL container
├── docker-compose.test.yml      # CI: app + isolated MySQL test container
├── Dockerfile
├── jest.config.js
├── package.json
├── tasks.md                     # Agent-generated task checklist (created before coding)
└── AGENTS.md                    # This file
```

---

## 3. Required Workflow

The agent **must** follow these steps in order. Do not skip or reorder them.

### Step 1 — Read Specifications
- Read all story/spec files provided in the repository before writing any code.
- Identify all acceptance criteria, edge cases, and constraints.
- Note every API endpoint, request schema, and expected response code.

### Step 2 — Create `tasks.md`
- Create `tasks.md` in the project root before writing any implementation code.
- Break the work into atomic, checkable tasks grouped by layer (config → models → repositories → services → controllers → routes → middleware → tests → Docker → CI).
- Mark each task `[ ]` unchecked. Check off `[x]` as each is completed.
- Example format:
  ```markdown
  ## Tasks
  ### Config
  - [ ] Create src/config/database.js with Sequelize + RDS config
  - [ ] Create src/config/jwt.js with sign/verify helpers
  ### Models
  - [ ] Define User Sequelize model with required fields
  ...
  ```

### Step 3 — Scaffold Configuration First
- Implement `src/config/database.js`, `src/config/jwt.js`, and `src/config/app.js`.
- Load all secrets exclusively from `process.env`; never hardcode credentials.
- Verify Sequelize can connect before proceeding.

### Step 4 — Implement Layer by Layer (bottom-up)
Follow this strict order:
1. `migrations/` — define the users table schema
2. `src/models/` — Sequelize model
3. `src/repositories/` — raw DB access functions
4. `src/services/` — business logic consuming repositories
5. `src/controllers/` — thin handlers calling services
6. `src/middleware/` — validation, authentication, error handling
7. `src/routes/` — wire controllers and middleware to Express Router
8. `src/config/app.js` — mount routes, apply global middleware
9. `src/server.js` — call `app.listen`

### Step 5 — Write Tests Alongside Each Layer
- Write unit tests for every service and utility function immediately after implementing that file.
- Write integration tests for routes after all layers are complete.
- All tests must pass before moving to Docker/CI steps.

### Step 6 — Docker and CI Configuration
- Write `Dockerfile` and `docker-compose.yml`.
- Confirm `docker-compose up` starts a working local environment.
- Write the CI pipeline file (`.github/workflows/ci.yml`).

### Step 7 — Validate
- Run `npm run lint` — zero errors.
- Run `npm test -- --coverage` — coverage must meet 90% threshold.
- Run `docker-compose -f docker-compose.test.yml up --abort-on-container-exit` — all tests pass in container.
- Update `tasks.md` to mark all tasks complete.

---

## 4. Coding Conventions

### General
- Use **ES Modules** (`"type": "module"` in `package.json`) with named exports.
- All async functions must use `async/await`; no raw Promise chains.
- Never use `var`; use `const` by default, `let` only when reassignment is required.
- Maximum function length: **30 lines**. Extract helpers if exceeded.
- No `console.log`; use the Winston logger from `src/utils/logger.js`.

### Naming
| Construct | Convention | Example |
|---|---|---|
| Files | `kebab-case` | `auth.service.js` |
| Classes | `PascalCase` | `UserRepository` |
| Functions/variables | `camelCase` | `findByEmail` |
| Constants/env keys | `UPPER_SNAKE_CASE` | `JWT_SECRET` |
| Database columns | `snake_case` | `password_hash` |
| Sequelize model fields | `camelCase` (mapped via `field:`) | `passwordHash` |

### Architecture Patterns
- **Repository pattern**: controllers and services must never import Sequelize models directly — only repositories may.
- **Service layer**: all business rules (uniqueness check, password hashing, token issuance) live exclusively in `auth.service.js`.
- **Controller thinness**: controllers only call one service method, then call `apiResponse.success()` or pass errors to `next(err)`.
- **Centralised error handling**: all errors must be thrown as instances of a typed `AppError` class and caught by `errorHandler.js` middleware.
- **No business logic in routes**: routes only apply middleware chains and delegate to controllers.

### Security
- Hash passwords with `bcryptjs` using a minimum salt rounds value of **12**.
- Sign JWTs with `RS256` algorithm using a private key loaded from `process.env.JWT_PRIVATE_KEY`.
- Set JWT access token expiry to **15 minutes**; refresh token expiry to **7 days**.
- Always use parameterised queries via Sequelize; never interpolate user input into SQL strings.
- Apply `helmet()` and `cors()` as the first two global middleware in `app.js`.

### HTTP Response Standards
- Use `src/utils/apiResponse.js` for all responses:
  ```js
  // Success
  { "status": "success", "data": { ... } }
  // Error
  { "status": "error", "message": "...", "code": "ERROR_CODE" }
  ```
- HTTP status codes: `201` for resource creation, `200` for all other successes, `400` for validation errors, `401` for auth failures, `409` for conflicts (duplicate email), `500` for unhandled server errors.

---

## 5. Testing

### Framework Setup (`jest.config.js`)
```js
export default {
  testEnvironment: 'node',
  transform: {},                      // ESM — no Babel transform needed
  coverageProvider: 'v8',
  collectCoverageFrom: ['src/**/*.js'],
  coverageThreshold: {
    global: {
      lines: 90,
      functions: 90,
      branches: 90,
      statements: 90,
    },
  },
  testMatch: ['**/tests/**/*.test.js'],
  setupFilesAfterFramework: ['./tests/helpers/testDb.js'],
};
```

### Unit Tests (`tests/unit/`)
- Mock all repository calls using `jest.mock()` — unit tests must never touch a real database.
- Mock `bcryptjs` and `jsonwebtoken` where testing service logic that uses them.
- Each test file must include tests for: happy path, input validation failure, and all named error conditions.
- Required unit test files:
  - `auth.service.test.js` — covers `register`, `login`, `logout`, `verifyToken`
  - `authenticate.test.js` — covers valid token, expired token, missing token, tampered token
  - `apiResponse.test.js` — covers `success()` and `error()` shape

### Integration Tests (`tests/integration/`)
- Use **Supertest** to make real HTTP requests against the Express app.
- Point to a dedicated test MySQL database via `.env.test`.
- Run `sequelize.sync({ force: true })` in `beforeAll` and `sequelize.close()` in `afterAll`.
- Required integration test scenarios for `auth.routes.test.js`:
  - `POST /register` — success (201), duplicate email (409), missing fields (400), weak password (400)
  - `POST /login` — success (200 + token), wrong password (401), unknown email (401)
  - `POST /logout` — success with valid token (200), missing token (401)
  - `GET /verify` — valid token (200), expired token (401), tampered token (401)

### Running Tests
```bash
# All tests with coverage
npm test -- --coverage

# Unit tests only
npm run test:unit

# Integration tests only
npm run test:integration

# Watch mode during development
npm run test:watch
```

Add these scripts to `package.json`:
```json
"scripts": {
  "test": "node --experimental-vm-modules node_modules/.bin/jest",
  "test:unit": "jest tests/unit",
  "test:integration": "jest tests/integration",
  "test:watch": "jest --watch",
  "test:coverage": "jest --coverage"
}
```

---

## 6. Docker & CI

### `Dockerfile`
```dockerfile
# ---- Build Stage ----
FROM node:20-alpine AS builder
WORKDIR /app
COPY package*.json ./
RUN npm ci --omit=dev

# ---- Runtime Stage ----
FROM node:20-alpine AS runtime
WORKDIR /app
ENV NODE_ENV=production
COPY --from=builder /app/node_modules ./node_modules
COPY src ./src
COPY migrations ./migrations
COPY package.json ./
RUN addgroup -S appgroup && adduser -S appuser -G appgroup
USER appuser
EXPOSE 3000
CMD ["node", "src/server.js"]
```

### `docker-compose.yml` (Local Development)
```yaml
version: '3.9'
services:
  app:
    build: .
    ports:
      - "3000:3000"
    environment:
      NODE_ENV: development
      DB_HOST: mysql
      DB_PORT: 3306
      DB_NAME: user_management
      DB_USER: appuser
      DB_PASSWORD: apppassword
      JWT_PRIVATE_KEY: ${JWT_PRIVATE_KEY}
      JWT_PUBLIC_KEY: ${JWT_PUBLIC_KEY}
    depends_on:
      mysql:
        condition: service_healthy
    volumes:
      - ./src:/app/src   # hot-reload in dev only

  mysql:
    image: mysql:8.0
    environment:
      MYSQL_DATABASE: user_management
      MYSQL_USER: appuser
      MYSQL_PASSWORD: apppassword
      MYSQL_ROOT_PASSWORD: rootpassword
    ports:
      - "3306:3306"
    healthcheck:
      test: ["CMD", "mysqladmin", "ping", "-h", "localhost"]
      interval: 10s
      timeout: 5s
      retries: 5
    volumes:
      - mysql_data:/var/lib/mysql

volumes:
  mysql_data:
```

### `docker-compose.test.yml` (CI Integration Tests)
```yaml
version: '3.9'
services:
  app-test:
    build: .
    environment:
      NODE_ENV: test
      DB_HOST: mysql-test
      DB_PORT: 3306
      DB_NAME: user_management_test
      DB_USER: testuser
      DB_PASSWORD: testpassword
    command: npm test -- --coverage --forceExit
    depends_on:
      mysql-test:
        condition: service_healthy

  mysql-test:
    image: mysql:8.0
    environment:
      MYSQL_DATABASE: user_management_test
      MYSQL_USER: testuser
      MYSQL_PASSWORD: testpassword
      MYSQL_ROOT_PASSWORD: rootpassword
    healthcheck:
      test: ["CMD", "mysqladmin", "ping", "-h", "localhost"]
      interval: 10s
      timeout: 5s
      retries: 5
```

### `.github/workflows/ci.yml`
```yaml
name: CI

on:
  push:
    branches: [main, develop]
  pull_request:
    branches: [main]

jobs:
  lint:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: '20'
          cache: 'npm'
      - run: npm ci
      - run: npm run lint

  test:
    runs-on: ubuntu-latest
    needs: lint
    services:
      mysql:
        image: mysql:8.0
        env:
          MYSQL_DATABASE: user_management_test
          MYSQL_USER: testuser
          MYSQL_PASSWORD: testpassword
          MYSQL_ROOT_PASSWORD: rootpassword
        ports:
          - 3306:3306
        options: >-
          --health-cmd="mysqladmin ping -h localhost"
          --health-interval=10s
          --health-timeout=5s
          --health-retries=5
    steps:
      - uses: actions/checkout
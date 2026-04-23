# Building a Node.js, TypeScript & MySQL Boilerplate API

Welcome to this step-by-step tutorial! Instead of just cloning a repository, we are going to build a fully functional authentication API from scratch. By writing the code yourself, you will understand how all the pieces—TypeScript, Express, Sequelize (MySQL), and JWTs—fit together.

> **Note:** `config.json` is excluded from this repository (via `.gitignore`) because it contains sensitive credentials (database password, JWT secret, SMTP credentials). You must create your own `config.json` locally — see [Part 2](#part-2-configuration--database-setup) for the template.

---

## What We Are Building

We will create an API that handles:

- **User Registration & Email Verification** — Users sign up and must click a link sent to their email.
- **Authentication** — Login system using short-lived JWTs and long-lived Refresh Tokens.
- **Role-Based Access Control (RBAC)** — Admin and User roles.
- **Account Management** — Forgot password, reset password, and basic CRUD operations.
- **Swagger API documentation route**

---

## Overview

There are no users registered in the Node.js boilerplate API by default. In order to authenticate you must first register and verify an account. The API sends a verification email after registration with a token to verify the account.

Email SMTP settings must be set in the `config.json` file for email to work correctly. You can create a free test account in one click at [https://ethereal.email/](https://ethereal.email/) and copy the options below the title **Nodemailer configuration**.

The first account registered is assigned to the **Admin** role and subsequent accounts are assigned to the regular **User** role. Admins have full access to CRUD routes for managing all accounts, while regular users can only modify their own account.

### JWT Authentication with Refresh Tokens

Authentication is implemented with JWT access tokens and refresh tokens. On successful authentication the API returns:

- A short-lived **JWT access token** that expires after **15 minutes**
- A **refresh token** that expires after **7 days** in an HTTP Only cookie

The JWT is used for accessing secure routes and the refresh token is used for generating new JWT access tokens when (or just before) they expire. HTTP Only cookies are used for increased security because they are not accessible to client-side JavaScript, which prevents XSS (cross site scripting). The refresh token can only be used to fetch a new JWT token from the `/accounts/refresh-token` route, which prevents CSRF (cross site request forgery).

### Refresh Token Rotation

As an added security measure in the `refreshToken()` method of the account service, each time a refresh token is used to generate a new JWT token, the refresh token is revoked and replaced by a new one. This technique is known as **Refresh Token Rotation** and increases security by reducing the lifetime of refresh tokens. When a refresh token is rotated the new token is saved in the `replacedByToken` property of the revoked token to create an audit trail in the MySQL database.

---

## Part 1: Project Setup

First, initialize a new Node.js project and install the necessary dependencies. Open your terminal and run:

### Install Dependencies

We need production dependencies (Express, Sequelize, JWT, etc.) and development dependencies (TypeScript, type definitions, nodemon).

```bash
npm install express body-parser cookie-parser cors express-jwt jsonwebtoken bcryptjs sequelize mysql2 nodemailer joi yamljs swagger-ui-express

npm install --save-dev typescript ts-node nodemon @types/express @types/body-parser @types/cookie-parser @types/cors @types/bcryptjs @types/jsonwebtoken @types/nodemailer @types/yamljs @types/swagger-ui-express
```

### Initialize TypeScript

Create a `tsconfig.json` file to tell TypeScript how to compile our code:

```json
{
  "compilerOptions": {
    "target": "es2018",
    "module": "commonjs",
    "lib": ["es2018"],
    "outDir": "./dist",
    "rootDir": "./",
    "strict": false,
    "esModuleInterop": true,
    "resolveJsonModule": true,
    "skipLibCheck": true,
    "forceConsistentCasingInFileNames": true
  },
  "include": ["**/*.ts"],
  "exclude": ["node_modules"]
}
```

### Update Package.json Scripts

In your `package.json`, add these scripts to run the server:

```json
"scripts": {
  "start": "ts-node ./server.ts",
  "start:dev": "nodemon --exec ts-node ./server.ts"
}
```

---

## Part 2: Configuration & Database Setup

Create a `config.json` file in the root directory. This holds our database credentials, JWT secret, and email settings.

```json
{
  "database": {
    "host": "localhost",
    "port": 3306,
    "user": "root",
    "password": "root",
    "database": "node_mysql_api"
  },
  "secret": "SUPER_SECRET_KEY_REPLACE_ME_IN_PRODUCTION",
  "emailFrom": "info@my-node-api.com",
  "smtpOptions": {
    "host": "smtp.ethereal.email",
    "port": 587,
    "auth": {
      "user": "your_ethereal_user",
      "pass": "your_ethereal_password"
    }
  }
}
```

> **Important:** This file is **not committed to Git** (it's in `.gitignore`). Each developer must create their own `config.json` locally with their own credentials.

> **Tip:** You can generate fake SMTP credentials for testing at [Ethereal Email](https://ethereal.email/).

---

## Part 3: Helper Utilities

Create a folder named `_helpers` and add the following files.

### 1. Database Connection (`_helpers/db.ts`)

This file connects to MySQL and initializes our Sequelize models.

The MySQL database wrapper connects to MySQL using Sequelize and the MySQL2 client, and exports an object containing all database model objects (currently `Account` and `RefreshToken`).

The `initialize()` function runs once on API startup and:

1. Connects to MySQL and creates the database if it doesn't already exist.
2. Connects to the database with the Sequelize ORM.
3. Initializes the `Account` and `RefreshToken` models.
4. Defines the one-to-many relationship between accounts and refresh tokens, with cascade delete.
5. Calls `await sequelize.sync()` to auto-create tables if they don't exist. See [Sequelize model synchronization](https://sequelize.org/master/manual/model-basics.html#model-synchronization) for more info.

### 2. Email Sender (`_helpers/send-email.ts`)

A simple wrapper around Nodemailer. The send email helper simplifies sending emails from anywhere in the application. It is used by the account service to send account verification and password reset emails.

### 3. Roles / Enum (`_helpers/role.ts`)

The role object defines all the roles in the application, used like an enum to avoid passing roles around as plain strings — so instead of `'Admin'` and `'User'` we use `Role.Admin` and `Role.User`.

### 4. Swagger API Docs Route Handler (`_helpers/swagger.ts`)

The Swagger docs route handler uses the `swagger-ui-express` module to serve auto-generated Swagger UI documentation based on the `swagger.yaml` file from the `/api-docs` path. The route handler is bound to `/api-docs` in `server.ts`.

For more info see [swagger-ui-express on npm](https://www.npmjs.com/package/swagger-ui-express).

---

## Part 4: Middleware (`_middleware`)

Create a folder named `_middleware` for logic that intercepts requests.

### 1. Global Error Handler (`_middleware/error-handler.ts`)

The global error handler catches all errors and removes the need for duplicated error handling code throughout the application. It's configured as middleware in `server.ts`.

By convention, errors of type `string` are treated as custom (app-specific) errors. If a custom error ends with the words `'not found'` a 404 response is returned, otherwise a 400 response is returned. Errors are caught in the accounts controller and passed to `next(err)`, which forwards them here.

### 2. Request Validation (`_middleware/validate-request.ts`)

Validates the body of a request against a Joi schema object. Used by schema middleware functions in controllers to validate the request for a specific route (e.g. `authenticateSchema` in the accounts controller).

### 3. Authorization (`_middleware/authorize.ts`)

The `authorize` middleware can be added to any route to restrict access to authenticated users with specified roles. If the `roles` parameter is omitted (i.e. `authorize()`) the route is accessible to all authenticated users regardless of role.

The `authorize` function returns an array of two middleware functions:

1. **`jwt({ ... })`** — Authenticates the request by validating the JWT access token in the `Authorization` header. On success, attaches an `auth` object to `req` containing the JWT payload (including `req.auth.id`).
2. **Authorization check** — Verifies the authenticated account still exists and has the required role. Also attaches `req.auth.role` and the `ownsToken` method for use in controller functions.

> **Note:** This project uses `express-jwt` v7+, which places the decoded token on `req.auth` instead of `req.user`.

If either step fails, a `401 Unauthorized` response is returned.

---

## Part 5: The Accounts Module

Create an `accounts` folder. This is where our business logic lives.

### 1. Account Model (`accounts/account.model.ts`)

Uses Sequelize to define the schema for the `accounts` table. Fields with `DataTypes.VIRTUAL` are not persisted to the database — they are convenience properties computed from other fields (e.g. `isVerified`).

The `defaultScope` excludes the password hash from query results by default. The `withHash` scope can be used when the password hash is needed (e.g. during login).

### 2. Refresh Token Model (`accounts/refresh-token.model.ts`)

Uses Sequelize to define the schema for the `refreshTokens` table. The `DataTypes.VIRTUAL` properties (`isExpired`, `isActive`) are computed convenience properties that don't get persisted to MySQL.

The one-to-many relationship between accounts and refresh tokens is defined in `_helpers/db.ts`.

### 3. Account Service (`accounts/accounts.service.ts`)

Contains the core business logic for:

- Account sign up & email verification
- Authentication with JWT & refresh tokens
- Forgot password & reset password
- CRUD operations for account management

The service encapsulates all interaction with the Sequelize models and exposes a simple set of methods used by the accounts controller.

### 4. Accounts Controller (`accounts/accounts.controller.ts`)

Defines all `/accounts` routes. Route definitions are grouped at the top of the file, with implementation functions below.

- Routes requiring authorization include the `authorize()` middleware, optionally with a role (e.g. `authorize(Role.Admin)`).
- Routes `revokeToken`, `getById`, `update`, and `_delete` include an extra authorization check to prevent non-admin users from accessing other accounts.
- Routes requiring schema validation include a `<route>Schema` middleware function using [Joi](https://www.npmjs.com/package/joi).

The controller is bound to the `/accounts` path in `server.ts`.

---

## Part 6: Bringing It Together in `server.ts`

Create `server.ts` in the root of your project. This initializes the Express app and hooks up routes and middleware.

```typescript
import express from 'express';
import bodyParser from 'body-parser';
import cookieParser from 'cookie-parser';
import cors from 'cors';
import errorHandler from './_middleware/error-handler';
import accountsController from './accounts/accounts.controller';
import swaggerDocs from './_helpers/swagger';

const app = express();

app.use(bodyParser.urlencoded({ extended: false }));
app.use(bodyParser.json());
app.use(cookieParser());
app.use(cors({ origin: (origin, callback) => callback(null, true), credentials: true }));

app.use('/accounts', accountsController);
app.use('/api-docs', swaggerDocs);
app.use(errorHandler);

const port = process.env.NODE_ENV === 'production' ? (process.env.PORT || 80) : 4000;
app.listen(port, () => console.log('Server listening on port ' + port));
```

Once your server is running, open Swagger UI at:

```
http://localhost:4000/api-docs
```

### Running the Application

```bash
npm run start:dev
```

---

## Part 7: Test the API with Postman

While Swagger UI is great for quick tests, Postman is the industry standard for testing APIs.

### How to Register a New Account

1. Open a new request tab (click the `+` button).
2. Set the method to **POST**.
3. Enter the URL: `http://localhost:4000/accounts/register`
4. Go to the **Body** tab → select **raw** → set format to **JSON**.
5. Enter the request body:

```json
{
  "title": "Mr",
  "firstName": "John",
  "lastName": "Doe",
  "email": "[email]",
  "password": "your-password",
  "confirmPassword": "your-password",
  "acceptTerms": true
}
```

6. Click **Send**. You should receive a `200 OK` with a `registration successful` message.

---

### How to Verify an Account

1. Open a new **POST** request.
2. URL: `http://localhost:4000/accounts/verify-email`
3. Body (raw JSON) — use the token from the verification email:

```json
{
  "token": "your-verification-token"
}
```

4. Click **Send**. You should receive a `200 OK` with a `verification successful` message.

---

### How to Access an Account if You Forgot the Password

1. Open a new **POST** request.
2. URL: `http://localhost:4000/accounts/forgot-password`
3. Body (raw JSON):

```json
{
  "email": "[email]"
}
```

4. Click **Send**. You should receive `"Please check your email for password reset instructions"`.

---

### How to Reset the Password

1. Open a new **POST** request.
2. URL: `http://localhost:4000/accounts/reset-password`
3. Body (raw JSON) — use the token from the reset email:

```json
{
  "token": "your-reset-token",
  "password": "new-password",
  "confirmPassword": "new-password"
}
```

4. Click **Send**. You should receive `"Password reset successful, you can now login"`.

---

### How to Authenticate

1. Open a new **POST** request.
2. URL: `http://localhost:4000/accounts/authenticate`
3. Body (raw JSON):

```json
{
  "email": "[email]",
  "password": "your-password"
}
```

4. Click **Send**. You should receive a `200 OK` with user details, a JWT token in the response body, and a refresh token in the response cookies.
5. **Copy the JWT token** — you'll need it for authenticated requests.

---

### How to Get All Accounts (Admin only)

1. Open a new **GET** request.
2. URL: `http://localhost:4000/accounts`
3. Go to the **Authorization** tab → set type to **Bearer Token** → paste your JWT token.
4. Click **Send**. You should receive a `200 OK` with a JSON array of all accounts.

---

### How to Update an Account

1. Open a new **PUT** request.
2. URL: `http://localhost:4000/accounts/1` (replace `1` with the account ID)
3. Set **Bearer Token** authorization with your JWT.
4. Body (raw JSON) — include only the fields you want to update:

```json
{
  "firstName": "Jane",
  "lastName": "Smith"
}
```

5. Click **Send**. You should receive a `200 OK` with the updated account details.

---

### How to Use a Refresh Token to Get a New JWT

1. Open a new **POST** request.
2. URL: `http://localhost:4000/accounts/refresh-token`
3. Either let Postman send the `refreshToken` cookie automatically (set during authenticate), **or** pass the token explicitly in the body:

```json
{
  "token": "your-refresh-token-hex-string"
}
```

4. Click **Send**. You should receive a new JWT token in the response body and a new refresh token cookie.

> **Note:** Each refresh token can only be used **once**. After use it is revoked and replaced by a new one (Refresh Token Rotation). Always use the latest token from the Cookies tab.

---

### How to Revoke a Refresh Token

1. Open a new **POST** request.
2. URL: `http://localhost:4000/accounts/revoke-token`
3. Set **Bearer Token** authorization with your JWT (the `eyJ...` token from authenticate).
4. Body (raw JSON) — use the refresh token hex string from the Cookies tab, **not** the JWT:

```json
{
  "token": "the-refresh-token-hex-string-from-cookies"
}
```

5. Click **Send**. You should receive `"Token revoked"`.

> **Important:** The `token` in the body must be the **refresh token** (long hex string from the `refreshToken` cookie), not the JWT access token. The JWT goes in the Authorization header only.

> **Note:** You can also revoke the refresh token cookie by sending the same request with an empty body `{}`.

---

### How to Delete an Account

1. Open a new **DELETE** request.
2. URL: `http://localhost:4000/accounts/1` (replace `1` with the account ID)
3. Set **Bearer Token** authorization with your JWT.
4. Click **Send**. You should receive `"Account deleted successfully"`.

---

## Check MySQL via CLI

You can inspect the database directly using the MySQL CLI:

```bash
mysql -u root -p
```

Then run:

```sql
USE node_mysql_api;
SHOW TABLES;
SELECT * FROM accounts;
SELECT * FROM refreshTokens;
```

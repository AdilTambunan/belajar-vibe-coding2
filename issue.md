# Project Setup: ElysiaJS + Drizzle + MySQL

## Objective
Set up a new backend project using Bun as the runtime, ElysiaJS as the web framework, Drizzle ORM for database interactions, and MySQL as the database.

## Tech Stack
*   **Runtime:** Bun
*   **Framework:** ElysiaJS
*   **ORM:** Drizzle
*   **Database:** MySQL

## High-Level Tasks

### 1. Project Initialization
*   Initialize a new Bun project in the current directory.
*   Install ElysiaJS core dependencies.
*   Set up the basic entry point (e.g., `src/index.ts`) with a simple Elysia server running on a specified port.

### 2. Database & ORM Setup
*   Install Drizzle ORM and the necessary MySQL driver.
*   Install Drizzle Kit as a development dependency to handle database migrations.
*   Create a Drizzle configuration file (`drizzle.config.ts`).
*   Set up the database connection logic in a dedicated module (e.g., `src/db/index.ts`).
*   Define an initial, sample database schema (e.g., `src/db/schema.ts`) with at least one basic table (e.g., `users`).

### 3. Environment Configuration
*   Set up a `.env` file to store the MySQL database connection string (e.g., `DATABASE_URL`).
*   Ensure the `.env` file is included in `.gitignore`.

### 4. Scripts Configuration
*   Add the necessary scripts to `package.json` for:
    *   Running the development server (with watch/hot-reload enabled).
    *   Generating database migrations via Drizzle Kit.
    *   Pushing/Applying database migrations to the MySQL instance.
    *   (Optional) Opening Drizzle Studio for database management.

### 5. API Verification
*   Create a basic GET route (e.g., `/`) to verify the Elysia server is running correctly.
*   Create a basic route that interacts with the database (e.g., fetching or inserting data) using Drizzle to ensure the database connection and ORM setup are fully functional.

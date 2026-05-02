# Payload CMS - Documentation Summary

## Overview

Payload is a Next.js-native headless CMS and app framework. It installs directly into your Next.js `/app` folder and provides an admin panel, REST API, GraphQL API, and Local API out of the box. It is fully open-source and self-hostable.

## Installation Methods

### Quickstart (new project)
```bash
pnpx create-payload-app@latest
# or with a template:
pnpx create-payload-app@latest -t website
```

### Add to existing Next.js app
```bash
pnpm i payload @payloadcms/next
pnpm i @payloadcms/richtext-lexical sharp graphql
# Choose ONE database adapter:
pnpm i @payloadcms/db-mongodb      # MongoDB
pnpm i @payloadcms/db-postgres     # PostgreSQL
pnpm i @payloadcms/db-sqlite       # SQLite
```

### One-click cloud deployments
- **Vercel**: Deploy with Next.js + Neon DB + Vercel Blob
- **Cloudflare**: Deploy with Workers + R2 + D1

## Prerequisites / Software Requirements

- Node.js 20.9.0+
- Package manager: pnpm (preferred), npm, or yarn 2+
- Next.js (supported version ranges):
  - `15.2.9` – `15.2.x`
  - `15.3.9` – `15.3.x`
  - `15.4.11` – `15.4.x`
  - `16.2.2`+
- A database: MongoDB, PostgreSQL, or SQLite

## Required Environment Variables

| Variable | Description |
|---|---|
| `PAYLOAD_SECRET` | Secret key for Payload (must be long and complex in production) |
| `DATABASE_URL` | Connection URL for your database |
| `SERVER_URL` | The server URL (e.g. `http://localhost:3000`) |
| `PAYLOAD_CONFIG_PATH` | Path to payload config (needed in Docker builds) |

Client-side env vars must be prefixed with `NEXT_PUBLIC_` to be exposed to the browser.

### Example `.env`
```plaintext
PAYLOAD_SECRET=your-very-long-secret-key
DATABASE_URL=mongodb://localhost:27017/my-database
SERVER_URL=http://localhost:3000
```

## Default Ports

| Service | Default Port |
|---|---|
| Payload / Next.js app | **3000** |
| MongoDB (if local) | 27017 |
| PostgreSQL (if local) | 5432 |

- Admin panel: `http://localhost:3000/admin`
- REST API: `http://localhost:3000/api`
- GraphQL: `http://localhost:3000/api/graphql`
- GraphQL Playground: `http://localhost:3000/api/graphql-playground`

## Database Setup

### MongoDB
```ts
import { mongooseAdapter } from '@payloadcms/db-mongodb'
db: mongooseAdapter({ url: process.env.DATABASE_URL })
```

### PostgreSQL (with Drizzle)
```ts
import { postgresAdapter } from '@payloadcms/db-postgres'
db: postgresAdapter({ pool: { connectionString: process.env.DATABASE_URL } })
```

### SQLite (with Drizzle)
```ts
import { sqliteAdapter } from '@payloadcms/db-sqlite'
db: sqliteAdapter({ client: { url: process.env.DATABASE_URL } })
```

Payload runs migrations automatically when using Postgres/SQLite adapters.

## Docker Setup

### docker-compose.yml (development with MongoDB)
```yaml
version: '3'
services:
  payload:
    image: node:24-alpine
    ports:
      - '3000:3000'
    volumes:
      - .:/home/node/app
      - node_modules:/home/node/app/node_modules
    working_dir: /home/node/app/
    command: sh -c "corepack enable && corepack prepare pnpm@latest --activate && pnpm install && pnpm dev"
    depends_on:
      - mongo
    env_file:
      - .env

  mongo:
    image: mongo:latest
    ports:
      - '27017:27017'
    command: --storageEngine=wiredTiger
    volumes:
      - data:/data/db

volumes:
  data:
  node_modules:
```

### Production Dockerfile
Multi-stage build using `node:24-alpine`. Requires `output: 'standalone'` in `next.config.js`. Key env vars at runtime: `PAYLOAD_SECRET`, `DATABASE_URL`, `PAYLOAD_CONFIG_PATH`. Exposes port **3000**.

## Notable Prerequisites / Notes

- Payload is Next.js native — it runs inside the `/app` directory, not as a standalone server
- No Docker image is officially published; you build your own using the provided Dockerfile template
- File uploads require persistent storage or a cloud storage adapter (S3, GCS, Azure Blob, Vercel Blob, Uploadthing)
- The `PAYLOAD_SECRET` must be a long, unguessable string in production
- For production builds without a DB connection, use `next build --experimental-build-mode compile`
- Supported databases: MongoDB, PostgreSQL, SQLite (and cloud variants like Neon, Vercel Postgres, AWS DocumentDB, Azure CosmosDB)

## Key Packages

| Package | Purpose |
|---|---|
| `payload` | Core business logic, Local API |
| `@payloadcms/next` | Admin panel, REST API, GraphQL HTTP layer |
| `@payloadcms/db-mongodb` | MongoDB adapter |
| `@payloadcms/db-postgres` | PostgreSQL adapter |
| `@payloadcms/db-sqlite` | SQLite adapter |
| `@payloadcms/richtext-lexical` | Rich text editor (optional) |
| `@payloadcms/ui` | UI component library for custom admin extensions |

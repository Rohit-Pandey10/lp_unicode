# lp_unicode

A two-part Node.js backend learning portfolio covering core asynchronous JavaScript patterns and a production-style Express + MongoDB REST API.

## Projects

| Directory | Description | Stack | Docs |
|---|---|---|---|
| `task1/` | Order-processing system across 4 progressive stages: synchronous engine, array data analysis, callbacks/promises, and `async/await` with custom errors | Node.js (CommonJS), `node:test` | [task1/README.md](./task1/README.md) |
| `lp_backend/` | Authentication & auction management REST API with JWT access/refresh tokens, RBAC (`Buyer`, `Seller`, `Admin`), Cloudinary media uploads, Nodemailer notifications, and Morgan + Pino logging | Node.js (ESM), Express 5, MongoDB / Mongoose, Multer, Cloudinary | [lp_backend/README.md](./lp_backend/README.md) |

## Quick Start

### 1. Order Processing System (`task1/`)

No external dependencies required (uses Node.js built-ins):

```bash
cd task1
npm test     # Run the 21 unit & integration tests (node --test)
npm start    # Run the end-to-end demo
```

### 2. Authentication & Auction API (`lp_backend/`)

Requires Node.js and a MongoDB instance (plus SMTP & Cloudinary credentials for email and image uploads):

```bash
cd lp_backend
npm install
cp .env.example .env   # Fill in MONGO_URI, JWT secrets, SMTP, and Cloudinary values
npm run dev            # Start with nodemon (or `npm start` for production)
```

Verify the server is running:

```bash
curl http://localhost:5000/health
```

## License

[MIT](./LICENSE) © 2026 Rohit Pandey

# Deployment

The application is deployed to **Render** using two separate services. Both services deploy from the `main` branch. The database is hosted on MongoDB Atlas.

## Service overview

| Component | Hosting | Production URL |
| --- | --- | --- |
| Frontend | Render Static Site | https://maintenance-request-frontend.onrender.com |
| Backend | Render Web Service | https://maintenance-request-backend.onrender.com |
| Database | MongoDB Atlas | — |

The backend Web Service is deployed in the Frankfurt region and uses Render's Free web-service plan.

## Frontend configuration

Build command:

```bash
cd frontend && npm ci && npm run build
```

Publish directory:

```text
frontend/dist
```

Production environment variable:

```env
VITE_REACT_APP_BETTER_AUTH_URL=https://maintenance-request-backend.onrender.com
```

## Backend configuration

Build command:

```bash
cd backend && npm ci && npm run build
```

Start command:

```bash
cd backend && npm start
```

Production environment variables:

```env
MONGODB_URI=your_mongodb_connection_string
FRONTEND_URL=your_frontend_url
BETTER_AUTH_URL=your_backend_url
BETTER_AUTH_SECRET=your_secret_key
```

Render provides the runtime `PORT` environment variable automatically.

## Local and production configuration

For local development, see [[Getting Started]].

Do not commit production secrets, `.env` files, MongoDB credentials, or Better Auth secrets to the repository.

# Getting Started

This page explains how to run the application locally.

## Requirements

Install or arrange access to:

- Node.js
- npm
- A MongoDB database

The frontend and backend have separate `package.json` files and dependencies.

## 1. Clone the repository

```bash
git clone https://github.com/Laurean-parhaimmat/maintenance-request-app.git
cd maintenance-request-app
```

## 2. Set up the backend

Open a terminal and run:

```bash
cd backend
npm install
```

Create a `.env` file inside the `backend` directory:

```env
MONGODB_URI=your_mongodb_connection_string
FRONTEND_URL=http://localhost:5173
BETTER_AUTH_URL=http://localhost:5000
BETTER_AUTH_SECRET=your_secret_key
PORT=5000
```

Do not commit `.env` files or secret values to GitHub.

Start the backend development server:

```bash
npm run dev
```

The backend uses port `5000` by default:

`http://localhost:5000`

To build the backend:

```bash
npm run build
```

To start the compiled backend:

```bash
npm start
```

## 3. Set up the frontend

Open a second terminal from the repository root:

```bash
cd frontend
npm install
```

Create a `.env` file inside the `frontend` directory:

```env
VITE_REACT_APP_BETTER_AUTH_URL=http://localhost:5000
```

Start the frontend development server:

```bash
npm run dev
```

Vite uses this address by default:

`http://localhost:5173`

## 4. Run the application

Keep both development servers running:

- Backend: `http://localhost:5000`
- Frontend: `http://localhost:5173`

The frontend communicates with the backend API. It does not connect directly to MongoDB.

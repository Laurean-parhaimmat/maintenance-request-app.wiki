# Development and Testing

## Project structure

```text
maintenance-request-app/
├── backend/
│   ├── config/
│   ├── constants/
│   ├── middleware/
│   ├── models/
│   ├── routes/
│   ├── validation/
│   ├── auth.ts
│   └── server.ts
├── frontend/
│   ├── public/
│   └── src/
│       ├── components/
│       ├── lib/
│       ├── pages/
│       ├── styles/
│       ├── tests/
│       ├── types/
│       └── utils/
├── .gitignore
└── README.md
```

The frontend and backend each have their own `package.json`, lockfile, and TypeScript configuration.

## Frontend tests

Frontend tests use:

- Vitest
- jsdom
- Testing Library

Run the tests:

```bash
cd frontend
npm test
```

## Build and lint commands

Build the frontend:

```bash
cd frontend
npm run build
```

Run the frontend linter:

```bash
cd frontend
npm run lint
```

Build the backend:

```bash
cd backend
npm run build
```

The current repository does not define a backend test script.

## Code quality tools

The frontend stack includes Oxlint. See [[Technology Stack]] for the complete technology list.

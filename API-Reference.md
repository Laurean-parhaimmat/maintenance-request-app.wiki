# API Reference

## Backend base URL

Production backend:

`https://maintenance-request-backend.onrender.com`

All maintenance request endpoints require an authenticated Better Auth session.

## Authentication endpoints

Better Auth endpoints are mounted under:

`/api/auth/*`

Examples:

| Method | Endpoint | Purpose |
| --- | --- | --- |
| `POST` | `/api/auth/sign-up/email` | Register using email and password |
| `POST` | `/api/auth/sign-in/email` | Log in using email and password |
| `GET` | `/api/auth/get-session` | Get the current session |

Authentication requests are handled by Better Auth.

## Maintenance request endpoints

| Method | Endpoint | Access | Description |
| --- | --- | --- | --- |
| `POST` | `/api/maintenance` | Authenticated user | Create a maintenance request |
| `GET` | `/api/maintenance` | Authenticated user | Get accessible maintenance requests |
| `GET` | `/api/maintenance/:id` | Owner or admin | Get one maintenance request |
| `PATCH` | `/api/maintenance/:id` | Owner | Update a maintenance request |
| `PATCH` | `/api/maintenance/:id/status` | Admin only | Update request status |
| `DELETE` | `/api/maintenance/:id` | Owner or admin | Delete a maintenance request |

## Role-based API behavior

### `GET /api/maintenance`

- A regular user receives only requests associated with their user ID.
- An administrator receives all maintenance requests.

### `GET /api/maintenance/:id`

- A regular user can access only their own request.
- An administrator can access any request.

### `PATCH /api/maintenance/:id`

- A regular user can update their own request.
- An administrator is explicitly blocked from this endpoint.

### `PATCH /api/maintenance/:id/status`

- Only administrators can update the request status.

### `DELETE /api/maintenance/:id`

- A regular user can delete their own request.
- An administrator can delete any request.

For the request statuses and categories, see [[Request Lifecycle and Categories]].

# Authentication and Security

## Authentication

Authentication is handled by **Better Auth** using email and password authentication.

The backend uses:

- Better Auth
- Better Auth MongoDB Adapter
- Better Auth Admin Plugin
- Session-based authentication

Authentication endpoints are mounted under `/api/auth/*`.

## Roles and permissions

The application currently uses two roles:

| Role | Access |
| --- | --- |
| `user` | Can access their own maintenance requests |
| `admin` | Can access all maintenance requests and update their status |

New users are automatically assigned the `user` role.

The `role` field is configured with `input: false`. This prevents users from assigning themselves the `admin` role through normal registration. Administrative privileges must be assigned separately.

## Backend authorization

Protected maintenance request routes verify the active Better Auth session before allowing access.

The backend also performs role and ownership checks. Authorization does not rely only on frontend controls.

## Authentication cookies

The production frontend and backend are deployed on separate Render origins. Better Auth cookies are configured with:

```ts
SameSite=None
Secure=true
HttpOnly=true
```

The backend restricts trusted origins and CORS requests to the configured frontend URL.

## Security measures

The application currently includes:

- Better Auth session-based authentication
- Email and password authentication
- Role-based authorization
- Backend session verification for protected API routes
- Ownership checks for user-specific requests
- Administrator-only status updates
- Prevention of self-assigned administrator roles during registration
- Backend Zod validation and strict request schemas
- CORS restricted to the configured frontend origin
- Credentialed CORS requests
- `HttpOnly`, `Secure`, and `SameSite=None` authentication cookies
- Authentication secrets and MongoDB credentials stored in environment variables, outside the source code

See [[Deployment]] for production environment variables.

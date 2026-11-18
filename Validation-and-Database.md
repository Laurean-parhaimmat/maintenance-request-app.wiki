# Validation and Database

## Validation overview

The project uses **Zod on both the frontend and backend**, for different purposes.

### Frontend validation

The Login and Registration forms use:

- Zod
- React Hook Form
- `zodResolver`

The Login form validates:

- Required email
- Valid email format
- Required password
- Password length between 8 and 30 characters

The Registration form validates:

- Required name
- Name length between 3 and 40 characters
- Required and valid email
- Password length between 8 and 30 characters
- Password confirmation
- Matching passwords

The maintenance request form currently uses standard HTML form validation, such as `required`.

### Backend validation

The backend uses Zod to validate maintenance request API data, including:

- Creating and updating requests
- Updating request status
- Maintenance request IDs
- Allowed categories and statuses
- Unexpected fields

Current validation limits:

| Field | Validation |
| --- | --- |
| `title` | Required, maximum 150 characters |
| `description` | Required, maximum 5000 characters |
| `buildingAddress` | Required, maximum 200 characters |
| `apartmentNumber` | Required, maximum 20 characters |
| `category` | Must be one of the supported categories |
| `status` | Must be one of the supported statuses |
| Request ID | Must be a 24-character hexadecimal MongoDB-style ID |

The update schema also requires at least one field to be provided.

The backend validates incoming data independently of frontend validation. Invalid input returns an HTTP error response instead of being written to the database.

## Database

The deployed application uses **MongoDB Atlas**.

Maintenance requests are stored in the `maintenance_requests` collection. Each request contains:

- User ID
- Title
- Description
- Category
- Building address
- Apartment number
- Status
- Creation timestamp
- Update timestamp

Each request is associated with the authenticated user who created it.

Mongoose is used for maintenance request data. Better Auth uses its MongoDB adapter for authentication-related data.

The frontend does not connect directly to MongoDB. Application data is accessed through the backend API.

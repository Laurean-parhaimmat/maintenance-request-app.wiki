# Features and User Guide

The application has two roles: **resident (`user`)** and **administrator (`admin`)**.

## Resident features

Residents can:

- Register a new account and log in
- Create maintenance requests
- View their own maintenance requests
- Search requests
- Filter requests by status
- Sort requests by creation date
- View request details
- Track the status of submitted requests

New accounts are automatically assigned the `user` role.

### Resident editing and deletion

The current frontend does not provide controls for editing or deleting maintenance requests. The backend API does support these operations for requests owned by the authenticated user.

## Administrator features

Administrators can:

- Log in using an administrator account
- View maintenance requests from all users
- Search and filter requests
- Sort requests by creation date
- View request statistics by status
- View individual request details
- Change maintenance request status

Administrators cannot edit the content of a maintenance request through the admin interface. The backend blocks administrators from using the general request update endpoint. Status changes use a dedicated endpoint.

The backend API also allows administrators to delete maintenance requests, although this is not currently exposed as a frontend control.

## Related pages

- [[Request Lifecycle and Categories]]
- [[Authentication and Security]]
- [[API Reference]]

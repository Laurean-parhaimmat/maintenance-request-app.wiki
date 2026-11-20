# Maintenance Request Application Wiki

Welcome to the documentation for the **Maintenance Request Application**.

The application allows residents to report and track maintenance issues, while maintenance administrators can view requests from all residents and manage their status.

## Wiki pages

- [[Getting Started]] — prerequisites and local setup
- [[Features and User Guide]] — resident and administrator functionality
- [[Request Lifecycle and Categories]] — statuses and maintenance categories
- [[Authentication and Security]] — sessions, roles, cookies, and security controls
- [[Validation and Database]] — input validation and data storage
- [[API Reference]] — authentication and maintenance request endpoints
- [[Development and Testing]] — project structure, scripts, and code quality
- [[Deployment]] — production services and configuration
- [[Technology Stack]] — technologies used in the application
- [[Utilization of AI]] - AI tools used in the development of the application

## Live application

[Open the Maintenance Request Application](https://maintenance-request-frontend.onrender.com/)

The frontend is deployed as a Render Static Site. The backend is deployed separately as a Render Web Service, and the database is hosted on MongoDB Atlas.

### MVP and its functions

In the current MVP version of the application you can:

- Register a user into the app
- Log into the app
- Create a maintenance request
- View your own maintenance requests with additional search, filtering and sorting
- Select your maintenance request to view its details
- Test the session functionality by closing and reopening the app
- Log out

> **Language:** The current MVP supports Finnish only. The application interface is entirely in Finnish.

> **Admin access:** The MVP does not provide an admin role.

## Application overview

The application supports this basic workflow:

1. A resident registers and logs in.
2. The resident creates a maintenance request.
3. The resident views and tracks their own requests.
4. An administrator views requests from all residents.
5. The administrator updates a request's status until it is resolved.

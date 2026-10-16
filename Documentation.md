# Maintenance Request Application — Project Wiki

## 1. Project Overview

### 1.1 Introduction

The Maintenance Request Application is a web-based service designed to simplify the reporting and management of maintenance issues in residential buildings.

The application provides residents with a way to report problems and track their progress. Maintenance staff can view requests submitted by residents, manage the request queue, and update request statuses as issues are processed and resolved.

The application supports two primary user roles:

- **Resident / User:** Can create maintenance requests and view their own requests.
- **Maintenance Staff / Administrator:** Can view and manage maintenance requests submitted by all residents.

The project is developed by a six-member student team as part of a web development course. Development work is organised into smaller features and tasks, with GitHub Issues and GitHub Projects used for task management, planning, and progress tracking.

The primary objective is to deliver a functional web application with a clear user interface, role-based access, persistent data storage, and a straightforward maintenance request workflow.

### 1.2 Problem Statement

Residents need a convenient way to report maintenance issues and understand the current status of their requests. At the same time, maintenance staff need a centralised overview of incoming requests and their progress.

Without a shared system, requests can be difficult to track, communication may become fragmented, and residents may lack visibility into whether their issues are being handled.

The Maintenance Request Application addresses these challenges by providing a central location for submitting, viewing, and processing maintenance requests.

### 1.3 Project Objectives

The main objectives are to:

- Provide a simple interface for submitting maintenance requests.
- Allow residents to track the status of their own requests.
- Provide maintenance staff with an overview of all submitted requests.
- Support a consistent workflow from submission to completion.
- Implement role-based access and request ownership restrictions.
- Store user and request information persistently.
- Practise collaborative software development using Git, GitHub Issues, pull requests, and project planning tools.
- Develop an application that is understandable, maintainable, and extensible.

### 1.4 Guiding Principles

The application follows these principles:

- **Simplicity:** Focus on the essential functionality needed to manage maintenance requests.
- **Usability:** Make the main actions clear and easy to understand.
- **Security:** Ensure users can access only the information and functionality permitted by their roles.
- **Consistency:** Use consistent status names, interface elements, and workflows.
- **Maintainability:** Keep the codebase structured and understandable.
- **Incremental development:** Complete and validate the core functionality before expanding the scope.

---

## 2. Project Scope

### 2.1 Minimum Viable Product

The Minimum Viable Product (MVP) focuses on the essential maintenance request lifecycle.

The planned core functionality includes:

- Login page.
- Resident and maintenance staff roles.
- Home page with role-specific content.
- Maintenance request creation form.
- Request details page.
- Request categories.
- Request status management.
- Request filtering.
- Status counts for maintenance staff.
- Persistent storage of users and maintenance requests.
- Backend validation and role-based access control.

The MVP should support the complete workflow from creating a request to marking it as completed.

### 2.2 Core Request Categories

Residents can categorise maintenance requests using the following options:

- Electricity
- Water
- Heating
- Doors/Locks
- Other

These categories provide a basic way to classify incoming maintenance issues.

### 2.3 Scope Boundaries

The initial version prioritises the core request management workflow.

The following are not guaranteed MVP features and should be considered separately if the team decides to expand the application:

- Email, SMS, or push notifications.
- Image and file attachments.
- Comments and conversations.
- Assignment of requests to individual maintenance workers.
- Priority levels and deadlines.
- Advanced analytics and reporting.
- External property management system integrations.
- Native mobile applications.
- Automated AI-based request classification.
- AI-generated maintenance recommendations.
- Detailed audit history.
- Multiple organisations with separate administration.

These features can be added later if time, requirements, and project priorities allow.

---

## 3. User Roles and Permissions

### 3.1 Resident / User

Residents use the application to report issues and follow their progress.

Residents can:

- Log in to the application.
- View their own maintenance requests.
- Filter their requests by status.
- Open individual requests to view their details.
- Create new maintenance requests.
- View the current status of their requests.

Residents must not be able to view other residents' requests or perform maintenance-only actions.

### 3.2 Maintenance Staff / Administrator

Maintenance staff use the application to manage incoming maintenance requests.

Maintenance staff can:

- Log in to the application.
- View maintenance requests submitted by all residents.
- View the number of requests in each status.
- Filter requests by status.
- Open individual requests to view their details.
- Start processing new requests.
- Mark in-progress requests as completed.

Maintenance staff permissions must be enforced by the backend.

### 3.3 Role Comparison

| Feature | Resident / User | Maintenance Staff |
|---|---|---|
| Log in | Yes | Yes |
| Create maintenance requests | Yes | Not part of the core maintenance workflow |
| View own requests | Yes | Included in the overall request view |
| View other residents' requests | No | Yes |
| Filter requests by status | Yes | Yes |
| View request details | Own requests only | All requests |
| View status counts for all requests | No | Yes |
| Start processing a request | No | Yes |
| Mark a request as completed | No | Yes |

### 3.4 Authentication and Authorization

Authentication and authorization are separate responsibilities.

- **Authentication** verifies the identity of a user.
- **Authorization** determines which actions and data the authenticated user can access.

The frontend can display different interfaces based on the user's role, but the backend must independently verify permissions before returning protected data or modifying a request.

---

## 4. Application Features

### 4.1 Login

The Login page allows residents and maintenance staff to access the application.

Expected behaviour:

- Display the login form.
- Validate required fields.
- Authenticate the user.
- Display an appropriate error message if authentication fails.
- Redirect an authenticated user to the Home page.
- Make the authenticated user's identity and role available to the application.

The exact authentication implementation depends on the final technical design.

### 4.2 Home Page

The Home page is the main dashboard after login.

Its contents depend on the user's role.

**Resident view:**

- Displays the resident's own maintenance requests.
- Shows the current status of each request.
- Provides status filtering.
- Provides access to request details.
- Provides navigation to create a new request.

**Maintenance staff view:**

- Displays maintenance requests from all residents.
- Shows the number of requests in each status.
- Provides status filtering.
- Provides access to request details.
- Provides access to maintenance actions.

The Home page should handle loading, empty, and error states so users can understand what is happening when requests are being retrieved or when no results are available.

### 4.3 New Maintenance Request

The New Maintenance Request page provides a form for submitting a maintenance issue.

The form contains:

| Field | Description |
|---|---|
| Category | Type of maintenance issue |
| Title | Short summary of the issue |
| Description | Detailed explanation of the issue |
| Building address | Address of the affected building |
| Apartment number | Apartment associated with the issue |

Expected behaviour:

- Validate required input.
- Display useful validation messages.
- Submit the request to the backend.
- Associate the request with the authenticated user.
- Set the initial status to `New`.
- Record the creation date.
- Provide feedback after submission.

The server must determine the request owner's identity from the authenticated session or identity context rather than trusting a user ID supplied by the client.

### 4.4 Request Details

The Request Details page displays information about an individual maintenance request.

The information includes:

- Request title.
- Description.
- Category.
- Building address.
- Apartment number.
- Current status.
- Creation date.

Maintenance staff can additionally see the status actions available for the selected request.

Residents can view the details of their own requests but cannot perform maintenance-only status changes.

The application must handle requests that do not exist or that the current user is not authorised to access.

### 4.5 Status Filtering

The Home page supports the following filters:

- **All:** Displays all requests the user is authorised to see.
- **New:** Displays requests awaiting processing.
- **In Progress:** Displays requests currently being handled.
- **Completed:** Displays completed requests.

The default filter is `All`.

Filtering changes which requests are displayed. It must not modify the status of any request.

### 4.6 Request Status Counts

Maintenance staff can see how many requests exist in each status.

The counts should reflect the underlying request data and the selected scope of the maintenance dashboard.

Status counts help maintenance staff understand the current workload without opening every request individually.

### 4.7 Request Status Management

Maintenance staff can update the status of a request using the following actions:

- **Start Processing:** Changes the status from `New` to `In Progress`.
- **Mark as Completed:** Changes the status from `In Progress` to `Completed`.

The interface should display only the actions appropriate for the current status.

The backend must validate every status change and reject invalid transitions.

---

## 5. Request Lifecycle

### 5.1 Status Definitions

| Status | Description |
|---|---|
| `New` | The request has been submitted and is awaiting processing. |
| `In Progress` | Maintenance staff have started working on the issue. |
| `Completed` | The issue has been resolved and the request is considered complete. |

### 5.2 Workflow

The maintenance request lifecycle is:

**New Maintenance Request → New → In Progress → Completed**

The process follows these steps:

1. A resident submits a maintenance request.
2. The application validates and stores the request.
3. The request receives the initial status `New`.
4. Maintenance staff review the request.
5. A maintenance worker starts processing the request, changing the status to `In Progress`.
6. Once the issue has been resolved, maintenance staff change the status to `Completed`.
7. The resident can view the updated status.

### 5.3 Status Transition Rules

The initial workflow is forward-only.

| Current Status | Action | New Status | Authorised Role |
|---|---|---|---|
| No existing request | Submit request | `New` | Resident |
| `New` | Start Processing | `In Progress` | Maintenance Staff |
| `In Progress` | Mark as Completed | `Completed` | Maintenance Staff |

Reopening completed requests, cancelling requests, or returning requests to earlier statuses are not part of the initial workflow unless explicitly implemented later.

---

## 6. Functional Requirements

The following requirements describe the intended behaviour of the MVP.

| ID | Requirement | Priority |
|---|---|---|
| FR-01 | The application provides a login page. | Must |
| FR-02 | The application identifies the authenticated user's role. | Must |
| FR-03 | Residents can create maintenance requests. | Must |
| FR-04 | Requests contain the required descriptive and location fields. | Must |
| FR-05 | New requests automatically receive the status `New`. | Must |
| FR-06 | Every request is associated with its creator. | Must |
| FR-07 | Residents can view only their own requests. | Must |
| FR-08 | Maintenance staff can view all maintenance requests. | Must |
| FR-09 | Both roles can filter visible requests by status. | Must |
| FR-10 | The default filter is `All`. | Must |
| FR-11 | Maintenance staff can start processing new requests. | Must |
| FR-12 | Maintenance staff can mark in-progress requests as completed. | Must |
| FR-13 | Users can open requests and view their details. | Must |
| FR-14 | Maintenance staff can view request counts by status. | Must |
| FR-15 | The application records when a request was created. | Must |
| FR-16 | The backend enforces role and ownership permissions. | Must |
| FR-17 | The application provides validation and error feedback. | Should |
| FR-18 | The interface handles empty and loading states. | Should |
| FR-19 | The request list is presented consistently and clearly. | Should |

**Must** requirements are essential for the agreed MVP. **Should** requirements are desirable and should be prioritised according to available time and project needs.

Changes to requirements should be reflected in the relevant GitHub Issues and project documentation.

---

## 7. Non-Functional Requirements

### 7.1 Usability

- Navigation should be clear and predictable.
- Forms should identify required fields.
- Request statuses should be easy to distinguish.
- Feedback should be provided after important actions.
- The interface should handle empty lists and errors clearly.

### 7.2 Maintainability

- Frontend and backend responsibilities should be separated.
- Code should be organised into understandable modules and components.
- Naming conventions should be consistent.
- Dependencies should be managed through the project's package configuration.
- Changes should be reviewed before merging into the main branch.
- Technical documentation should be updated when relevant behaviour changes.

### 7.3 Reliability

- Successful requests should be persisted in the database.
- Failed operations should not be reported as successful.
- Request ownership must be preserved.
- Status transitions must be validated.
- The frontend should handle backend failures gracefully.

### 7.4 Compatibility

The application is intended to run in modern web browsers.

The team should verify the application in the browsers and screen sizes available during development and improve responsive behaviour where necessary.

---

## 8. Application Architecture

### 8.1 Overview

The application uses a separated frontend and backend structure.

The frontend provides the user interface, while the backend handles API requests, application rules, authorisation, and database operations.

The conceptual architecture is:

```text
+-----------------------------+
|          Web Browser        |
|                             |
|      React + Vite           |
|       Frontend              |
+--------------+--------------+
               |
               | HTTP API requests
               |
+--------------v--------------+
|          Backend            |
|                             |
|       Node.js / Express     |
|                             |
| Authentication              |
| Authorization               |
| Validation                  |
| Request Management          |
+--------------+--------------+
               |
               | Database operations
               |
+--------------v--------------+
|           Database (MongoDB)|
|                             |
|            user             |
|     maintenance_request     |
+-----------------------------+
```

This diagram describes the intended architecture. The exact implementation may evolve as development progresses.

### 8.2 Frontend

The frontend uses React and Vite.

Its responsibilities include:

- Rendering pages and reusable components.
- Collecting user input.
- Displaying requests and request details.
- Handling filters and interface state.
- Calling the backend API.
- Showing loading, empty, success, and error states.
- Displaying role-appropriate actions.

The frontend must not be treated as the security boundary. Hiding an action does not prevent a user from calling a backend endpoint directly.

### 8.3 Backend

The backend is organised separately from the frontend and uses Node.js, with Express as the intended API framework and MongoDB as database.

Its responsibilities include:

- Handling API requests.
- Authenticating users according to the selected authentication design.
- Enforcing role-based permissions.
- Restricting resident access to their own requests.
- Validating request data.
- Creating and retrieving maintenance requests.
- Applying valid status changes.
- Interacting with the database.
- Returning appropriate responses and errors.

Exact endpoint paths and response schemas should be documented once the API contract is finalised.

### 8.4 Database

The application requires persistent storage for user accounts and maintenance requests.

The initial conceptual data model contains two main entities:

- `user`
- `maintenance_request`

The actual database engine, schema, and configuration should be documented once they have been confirmed in the implementation.

### 8.5 Repository Structure

The repository has been organised into separate frontend and backend directories.

```text
repository/
├── frontend/
│   ├── src/
│   │   ├── main.jsx
│   │   ├── App.jsx
│   │   └── ...
│   ├── package.json
│   └── ...
├── backend/
│   ├── server.js
│   ├── package.json
│   └── ...
├── .gitignore
└── README.md
```

This is a representative structure based on the repository organisation during development. The actual structure may change.

---

## 9. Database Design

### 9.1 User Entity

The `user` entity stores account information and the role required for access control.

Potential fields include:

| Field | Description |
|---|---|
| `id` | Unique user identifier |
| `username` or `email` | Login identifier, depending on the implementation |
| `password_hash` or external identity reference | Authentication information, depending on the authentication design |
| `role` | Resident or maintenance staff |

The final schema depends on the chosen authentication method.

If the application stores passwords, they must be hashed using an appropriate password-hashing algorithm. Plain-text password storage is not acceptable.

### 9.2 Maintenance Request Entity

The `maintenance_request` entity stores submitted maintenance issues.

| Field | Description |
|---|---|
| `id` | Unique request identifier |
| `user_id` | Identifier of the user who created the request |
| `title` | Short request summary |
| `description` | Detailed issue description |
| `category` | Maintenance category |
| `building_address` | Address of the affected building |
| `apartment_number` | Apartment associated with the request |
| `status` | Current request status |
| `created_at` | Request creation timestamp |

Additional fields, such as `updated_at`, may be added if required by the implementation.

### 9.3 Entity Relationship

One user can create multiple maintenance requests. Each request belongs to one user.

```text
user
----
id (PK)
role
...

        1
        |
        |
        N

maintenance_request
-------------------
id (PK)
user_id (FK -> user.id)
title
description
category
building_address
apartment_number
status
created_at
```

### 9.4 Data Integrity Rules

- Every maintenance request must belong to a valid user.
- Each request must have a valid category.
- Each request must have a valid status.
- Newly created requests must start with `New`.
- Residents must not be able to change request ownership.
- Status transitions must follow the defined workflow.
- Validation must be performed on the backend, even when frontend validation is also implemented.

---

## 10. API and Application Logic

The frontend communicates with the backend through HTTP API requests.

The API contract should define the request paths, methods, expected input, response structures, and error behaviour.

### 10.1 Expected API Capabilities

The application requires API functionality for:

- User authentication.
- Retrieving the current user's identity and role.
- Creating a maintenance request.
- Retrieving requests permitted for the current user.
- Retrieving details of an individual request.
- Updating a request's status.
- Returning status counts for the maintenance overview, where applicable.

These are logical capabilities rather than a final list of implemented endpoints.

### 10.2 Validation

The backend should validate:

- Required fields.
- Allowed request categories.
- Allowed status values.
- Request identifiers.
- User permissions.
- Allowed status transitions.

Invalid input should result in a clear and appropriate error response.

### 10.3 Error Handling

The application should handle common errors, including:

- Invalid login credentials.
- Missing or invalid form fields.
- Requests that do not exist.
- Unauthorised access attempts.
- Failed database operations.
- Backend or network errors.

Error messages should help users understand what happened without exposing sensitive implementation details.

---

## 11. Security and Privacy

Maintenance requests may contain information about residents and their homes. The application should minimise unnecessary access to personal data.

### 11.1 Access Control

- Protected functionality requires authentication.
- Residents can access only their own requests.
- Maintenance staff can access all requests according to their role.
- Only authorised maintenance staff can change request statuses.
- Permissions must be enforced on the backend.

### 11.2 Input Validation

All incoming request data must be validated before processing or storage.

Frontend validation improves usability, but it does not replace backend validation.

### 11.3 Credentials and Configuration

- Do not commit passwords, API keys, tokens, or other secrets.
- Use environment variables for environment-specific configuration where appropriate.
- Exclude local environment files from version control.
- Provide example configuration using placeholder values when useful.
- Never store passwords in plain text.

### 11.4 Privacy

- Return only the information needed by the current user.
- Avoid logging sensitive data unnecessarily.
- Use synthetic or authorised test data during development.
- Do not upload real resident information to AI tools unless the use is explicitly permitted and complies with applicable policies.
- Use HTTPS in deployed environments handling real user data.

The final implementation should be reviewed against the actual authentication method and deployment environment.

---

## 12. Development Workflow

The project is developed collaboratively by a six-member student team.

GitHub Issues are used to describe work, while GitHub Projects provides an overview of progress, priorities, iterations, and dependencies.

### 12.1 Standard Workflow

1. Review the project board.
2. Select an issue or feature to work on.
3. Read the goal, scope, and acceptance criteria.
4. Identify dependencies and clarify unclear requirements.
5. Create a feature branch from the current main branch.
6. Implement the change locally.
7. Run relevant checks and test the behaviour.
8. Review the changes.
9. Commit the changes with a clear message.
10. Open a pull request.
11. Address review feedback.
12. Merge the pull request when the change is ready.
13. Update the issue and project board.

### 12.2 Issue Structure

A useful issue should include:

- **Goal:** What outcome should be achieved?
- **Scope:** What is included in the task?
- **Acceptance criteria:** How will completion be verified?
- **Dependencies:** What other tasks or decisions are required?
- **Testing:** What behaviour should be checked?

Issues should remain focused on a specific feature or task. Larger features can be represented by parent issues or epics.

### 12.3 Feature Breakdown

For example, the Home Page & Request Overview feature can be divided into smaller tasks:

```text
Home Page & Request Overview
├── Load requests based on the user's role
├── Display request information and status
├── Implement status filters
├── Display maintenance status counts
├── Handle loading and empty states
└── Handle API errors
```

This approach makes work easier to assign, implement, review, and track.

---

## 13. Git and Repository Practices

### 13.1 Branching Strategy

The team uses feature branches rather than committing feature work directly to `main`.

Branch names should be descriptive and consistent.

Branch names are divided to three logical naming styles:
feature/<description-here>
fix/<description-here>
task/<description-here>

### 13.2 Pull Requests

Pull requests allow the team to review changes before merging them into the main branch.

A pull request should:

- Explain what changed and why.
- Reference the related issue where possible.
- Summarise testing performed.
- Identify known limitations.
- Avoid unrelated changes.
- Be checked for secrets and accidental generated files.

The team should avoid merging changes that have not been reviewed or that break the application.

### 13.3 Commit Messages

Commit messages should be concise and describe the change.

Examples:

```text
feat: add request status filters
fix: restrict resident requests to owner
docs: document project architecture
```

The exact convention is less important than maintaining a consistent approach.

### 13.4 `.gitignore`

Generated files, local dependencies, and secrets should not be committed.

The repository's `.gitignore` should account for files and directories such as:

```gitignore
node_modules/
.env
.env.*
!.env.example
dist/
```

These entries are examples and should be adapted to the actual project. The team should review the existing `.gitignore` before modifying it.

---

## 14. Project Planning and Team Collaboration

### 14.1 GitHub Projects

GitHub Projects is used to manage and visualise the project's work.

Relevant project fields may include:

- **Status:** Current state of an issue.
- **Iteration:** Sprint or time period in which the work is planned.
- **Priority:** Relative importance of the task.
- **Assignee:** Person responsible for progressing the issue.
- **Parent issue:** Larger feature or epic associated with the task.
- **Milestone:** Important target date or project outcome.

The exact field names and workflow options should follow the team's current GitHub Projects configuration.

### 14.2 Iterations and Sprint Goals

The team works in short iterations and reviews progress during sprint reviews.

A sprint goal should describe a demonstrable result.

Example:

> Deliver a functional Home page that displays the correct maintenance requests for each role and supports status filtering.

### 14.3 Team Coordination

To reduce integration issues and duplicated work, the team should:

- Keep issue ownership clear.
- Agree on API contracts before implementing dependent frontend and backend features.
- Communicate changes to shared data structures.
- Integrate changes regularly.
- Record important technical decisions.
- Raise blockers early.
- Review progress against sprint goals.

### 14.4 Documentation

The project documentation should be maintained as the implementation evolves.

This wiki provides the overall product and development context. Individual GitHub Issues should contain task-specific requirements, while pull requests should explain the implementation changes and testing performed.

---

## 15. Testing and Quality Assurance

Testing is necessary to verify that the application works as intended and that role restrictions cannot be bypassed.

### 15.1 Core Test Cases

| ID | Test | Expected Result |
|---|---|---|
| TC-01 | Log in as a resident | The resident reaches the appropriate Home page. |
| TC-02 | Log in as maintenance staff | The maintenance user reaches the appropriate Home page. |
| TC-03 | Submit a valid maintenance request | The request is stored with status `New`. |
| TC-04 | Submit a request with missing required data | The application rejects the invalid input and provides feedback. |
| TC-05 | View requests as a resident | Only the resident's own requests are displayed. |
| TC-06 | View requests as maintenance staff | Requests from all residents are available. |
| TC-07 | Select each status filter | Only matching authorised requests are displayed. |
| TC-08 | Open a request | The correct details and current status are displayed. |
| TC-09 | Start processing a new request | The status changes to `In Progress`. |
| TC-10 | Complete an in-progress request | The status changes to `Completed`. |
| TC-11 | Attempt a maintenance action as a resident | The backend denies the action. |
| TC-12 | Attempt to access another resident's request | The backend denies access. |
| TC-13 | Filter a list with no matching requests | A useful empty state is displayed. |
| TC-14 | Simulate a backend failure | The interface displays an appropriate error. |
| TC-15 | Attempt an invalid status transition | The backend rejects the transition. |

### 15.2 Manual Testing

Team members should test features in the browser and verify the related backend behaviour.

Testing should cover more than whether a page renders. It should also verify data persistence, user permissions, status transitions, and error handling.

### 15.3 Code Review

Reviewers should check that:

- The implementation meets the issue's acceptance criteria.
- Role and ownership checks are enforced on the backend.
- Error handling is appropriate.
- The change does not introduce unnecessary complexity.
- No secrets or unintended generated files have been added.
- Existing functionality continues to work.

### 15.4 Testing Evidence

Where practical, issues and pull requests should record the checks performed.

Screenshots may help demonstrate user interface changes, while automated test results or API responses may help verify backend behaviour.

Tests must not be described as passed unless they have actually been executed.

---

## 16. Risks and Mitigation

| Risk | Potential Impact | Mitigation |
|---|---|---|
| Unclear frontend/backend API contract | Integration problems and delays | Agree on request formats, fields, and response structures early |
| Scope expansion | Core features remain incomplete | Prioritise MVP requirements and move optional features to the backlog |
| Merge conflicts | Delayed integration or regressions | Use focused feature branches and pull requests |
| Different local environments | Application behaves differently between developers' machines | Document setup and manage dependencies consistently |
| Incomplete access control | Unauthorised access to residents' data | Enforce backend permissions and test negative cases |
| Late database changes | Broken data access or application behaviour | Coordinate schema changes and update dependent code |
| Insufficient testing | Defects reach the main branch | Define acceptance criteria and test the main user journeys |
| Incorrect AI-generated code | Bugs, vulnerabilities, or unnecessary complexity | Review, understand, and test AI-assisted changes |
| Uneven workload distribution | Tasks become blocked or delayed | Make task ownership visible and review progress regularly |
| Poor documentation maintenance | Documentation becomes inconsistent with the application | Update the wiki when requirements and implementation change |

Risks should be reviewed during the project, and new risks should be added when identified.

---

## 17. AI-Assisted Development

### 17.1 Overview

AI tools have been used as supporting tools during the planning, development, and documentation of the Maintenance Request Application.

The tools used include:

- **ChatGPT**
- **Codex CLI**

AI is used to support the development process, not to replace the team's responsibility for the quality, correctness, security, or maintainability of the application.

### 17.2 AI Tools

#### ChatGPT

ChatGPT has been used as a conversational assistant for activities such as:

- Discussing application requirements and scope.
- Exploring possible features and implementation approaches.
- Clarifying technical concepts.
- Understanding Git and GitHub workflows.
- Structuring development tasks and acceptance criteria.
- Drafting and improving documentation.
- Exploring testing scenarios and potential edge cases.
- Troubleshooting technical issues.

#### Codex CLI

Codex CLI has been used as an AI-assisted coding tool in the development environment.

It can support development tasks involving project files, code changes, implementation ideas, and troubleshooting. Any proposed or generated changes must be reviewed by the team before they are accepted into the codebase.

### 17.3 Areas of AI Assistance

AI assistance has been used or considered for the following activities during the project:

- **Requirements analysis:** Clarifying the application's purpose, user roles, expected behaviour, and functional requirements.
- **Feature planning:** Breaking larger features into smaller tasks that can be tracked through GitHub Issues and GitHub Projects.
- **Documentation:** Drafting and structuring project documentation, issue descriptions, README content, and this wiki.
- **Technical explanations:** Explaining programming concepts, framework behaviour, API design, and Git commands.
- **Implementation support:** Exploring possible frontend, backend, API, and data-handling implementations.
- **Code generation:** Using AI to generate code as a starting point for implementation.
- **Debugging:** Analysing error messages and exploring possible causes and solutions.
- **Code improvement:** Considering alternative implementations and improvements to readability, structure, and maintainability.
- **Testing support:** Identifying potential test cases, edge cases, validation scenarios, and access-control checks.
- **Development workflow:** Exploring branching strategies, pull request practices, and ways to organise collaborative work.

This list describes the areas in which AI assistance may be used; it does not imply that every item was used for every feature or every change.

### 17.4 AI-Assisted Code Generation

AI tools have also been used to generate code for development tasks.

Generated code may serve as an initial implementation, an example, or a proposed solution to a specific problem. It must be evaluated before being incorporated into the application.

The review process should consider:

- Whether the code satisfies the actual requirement.
- Whether it fits the existing project architecture.
- Whether it uses the correct libraries and APIs.
- Whether it introduces unnecessary dependencies.
- Whether it handles errors and invalid input.
- Whether it respects role and data-access restrictions.
- Whether the team understands how the code works.
- Whether it has been tested in the application.

AI-generated code is not considered correct simply because it appears plausible or compiles successfully.

### 17.5 AI-Assisted Development Workflow

A responsible workflow for AI-assisted development is:

1. Define the task and its acceptance criteria.
2. Provide the AI tool with the relevant technical context without exposing secrets or unnecessary personal data.
3. Review the suggested explanation, code, or changes.
4. Compare the proposal with the existing implementation and project requirements.
5. Modify the proposal as needed.
6. Run the application and relevant tests.
7. Review the final code changes.
8. Commit the changes only when the team understands and accepts them.

When Codex CLI modifies files, the team should inspect the resulting diff and verify that unrelated files or functionality have not been changed unintentionally.

### 17.6 Limitations and Risks of AI

AI tools can produce incorrect or incomplete results.

Potential limitations include:

- Incorrect assumptions about the project.
- Code that uses APIs or library versions incorrectly.
- Solutions that compile but do not behave as expected.
- Incomplete error handling.
- Security vulnerabilities.
- Incorrect authorisation logic.
- Unnecessary complexity or dependencies.
- Documentation that describes planned behaviour as if it were already implemented.

AI suggestions must therefore be checked against the actual codebase, requirements, official documentation where appropriate, and test results.

### 17.7 Human Responsibility

The development team remains responsible for:

- Understanding the code merged into the repository.
- Making final design and implementation decisions.
- Verifying application behaviour.
- Reviewing security and privacy considerations.
- Testing AI-assisted changes.
- Ensuring that documentation accurately reflects the application.
- Following the educational institution's rules for AI use and disclosure.

AI tools assist the development process, but responsibility for the delivered software remains with the team.

### 17.8 Data Protection

The team must not submit passwords, access tokens, API keys, real resident details, private production data, or other confidential information to AI tools.

Synthetic examples or anonymised data should be used when discussing implementation problems.

Before using AI with third-party or organisational data, the team must ensure that such use is permitted and complies with relevant policies.

### 17.9 Transparency and Disclosure

AI use should be described accurately and proportionately in project documentation and any required course submissions.

If the educational institution provides specific rules for documenting AI use, those rules take precedence over this general description.

This section should be updated if the tools or the ways they are used change during development.

---

## 18. Potential Future Enhancements

The following ideas could extend the application beyond its core functionality. They are proposals rather than confirmed MVP requirements.

### 18.1 Search and Sorting

Add search and sorting options to help maintenance staff manage larger request lists.

Possible capabilities include:

- Search by title or description.
- Filter by category.
- Sort by creation date.
- Sort by status.
- Filter by building address.
- Combine multiple filters.

### 18.2 Comments and Communication

Allow residents and maintenance staff to exchange comments related to a request.

This could provide a central communication history and reduce the need for separate communication channels.

Access to comments would need to follow the same role and ownership rules as the associated request.

---

## 19. Definition of Done

A task can be considered complete when the applicable criteria have been met:

- The implementation satisfies the issue's acceptance criteria.
- The feature works for the relevant user roles.
- Required backend authorisation checks are implemented.
- Input validation and error handling are included where relevant.
- The feature has been tested in the application or through suitable automated checks.
- Existing functionality has not been unintentionally broken.
- Code changes have been reviewed through a pull request.
- No secrets, credentials, or unintended generated files have been included.
- Relevant documentation has been updated.
- The associated GitHub Issue and Project status have been updated.

Not every criterion applies to every task. Any exceptions should be considered and documented by the team.

---

## 20. Glossary

| Term | Definition |
|---|---|
| **Maintenance Request** | A report submitted by a resident about an issue requiring maintenance. |
| **Resident / User** | A person who can submit and track their own maintenance requests. |
| **Maintenance Staff** | A user authorised to view and process maintenance requests. |
| **Authentication** | The process of verifying a user's identity. |
| **Authorization** | The process of determining what an authenticated user can access or modify. |
| **Role-Based Access Control (RBAC)** | An access-control approach in which permissions depend on a user's role. |
| **API** | An interface through which the frontend communicates with the backend. |
| **Frontend** | The browser-facing part of the application. |
| **Backend** | The server-side part of the application that handles business logic, permissions, and data access. |
| **Database** | Persistent storage for application data. |
| **MVP** | Minimum Viable Product: the smallest version that delivers the core intended functionality. |
| **Git** | A version control system used to track changes to source code. |
| **Feature Branch** | A separate branch used to implement a specific feature or change. |
| **Pull Request (PR)** | A proposal to merge changes from one branch into another, normally after review. |
| **GitHub Issue** | A record used to track a task, feature, bug, or other piece of work. |
| **GitHub Projects** | A planning and tracking tool for organising issues and monitoring progress. |
| **Iteration / Sprint** | A defined period in which a team plans and completes work. |
| **Codex CLI** | An AI-assisted coding tool used from the command line. |
| **AI-Assisted Development** | The use of AI tools to support tasks such as planning, coding, troubleshooting, testing, and documentation. |

---

## 21. Document Maintenance

This wiki is a living document and is updated as the project evolves. This wiki is generated by AI to fasten development but is proofread and modified manually by the team so the information inside of it matches the team's goals.
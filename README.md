# Task Manager API

A simple Node.js + Express backend demo for managing tasks with CRUD operations.

## Setup and Run

1. Install dependencies:
   ```bash
   npm install
   ```
2. Start the server:
   ```bash
   npm start
   ```
3. Open the frontend in your browser:
   ```
   http://localhost:3000
   ```

## Features

- In-memory task storage using a simple JavaScript array
- CRUD operations for tasks
- Unique numeric `id` for each task
- Basic validation for title, description, and completed status
- Static frontend page available at `/` for interacting with the API
- CORS support for cross-origin requests

## API Endpoints

- `GET /tasks` - List all tasks
- `GET /tasks/:id` - Get task by ID
- `POST /tasks` - Create a new task
- `PUT /tasks/:id` - Update an existing task
- `DELETE /tasks/:id` - Delete a task

## Example cURL

Create a task:
```bash
curl -X POST http://localhost:3000/tasks \
  -H "Content-Type: application/json" \
  -d '{"title":"Test task","description":"Demo task","completed":false}'
```

Update a task:
```bash
curl -X PUT http://localhost:3000/tasks/1 \
  -H "Content-Type: application/json" \
  -d '{"completed":true}'
```

Delete a task:
```bash
curl -X DELETE http://localhost:3000/tasks/1
```

## Approach and Design Decisions

- Used Express.js for the server because it is lightweight and easy to wire up REST endpoints.
- Stored tasks in an in-memory array to satisfy the demo requirement without adding database complexity.
- Generated unique numeric IDs using a simple incrementing counter (`nextId`) to keep each task identifiable.
- Added input validation on create/update endpoints to ensure correct types and prevent invalid task states.
- Served a static HTML frontend at `/` so the API can be tested from a browser without extra tooling.
- Added CORS headers so the API can be accessed from other origins if needed.

## Repository Link

This workspace is local, so there is no remote repository link available from this environment.

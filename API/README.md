# APIs

This prototype runs entirely in the browser and does not use any external APIs.
Data (users, assignments, submissions) is stored in the browser's localStorage.

## Planned REST endpoints (future backend: Flask/Django + MySQL)
- POST /api/login
- GET  /api/assignments
- POST /api/assignments
- POST /api/assignments/{id}/submit
- PUT  /api/submissions/{id}/grade
- GET  /api/reports

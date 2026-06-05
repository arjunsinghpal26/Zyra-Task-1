Counselor Student Action Center

A mini full-stack application that helps counselors quickly understand a student's priorities, pending tasks, unread messages, and urgency level.

Tech Stack

Frontend

- React
- TypeScript
- Vite

Backend

- Node.js
- Express.js
- TypeScript

---

Features

Student Action Center Dashboard

- Student profile summary
- Task list
- Unread messages count
- Priority/Urgency badges
- Update task status
- Loading and error states

---

Backend APIs

GET /students/:id/action-center

Returns:

- Student information
- Tasks
- Unread messages count
- Priority indicators

PATCH /tasks/:taskId/status

Request Body:

{
  "status": "completed"
}

Response:

{
  "success": true,
  "message": "Task status updated successfully"
}

---

Project Structure

project-root/
│
├── backend/
│   ├── src/
│   │   ├── routes/
│   │   ├── controllers/
│   │   ├── services/
│   │   ├── data/
│   │   ├── middleware/
│   │   └── server.ts
│   │
│   └── package.json
│
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   ├── pages/
│   │   ├── services/
│   │   ├── types/
│   │   └── App.tsx
│   │
│   └── package.json
│
└── README.md

---

Setup Instructions

Clone Repository

git clone <repository-url>
cd counselor-student-action-center

Backend Setup

cd backend
npm install
npm run dev

Backend URL:

http://localhost:5000

Frontend Setup

cd frontend
npm install
npm run dev

Frontend URL:

http://localhost:5173

---

Mock Data

The application uses the exact mock dataset provided in the assessment.

Requirements followed:

- Original IDs preserved
- Original structure preserved
- Data stored in backend layer

---

Priority Logic

Condition| Priority
Overdue tasks| High
Due within 24 hours| Medium
Remaining tasks| Low

Additional urgency may be calculated using:

- Number of pending tasks
- Number of unread messages
- Overdue deadlines

---

Error Handling

Frontend

- API failure messages
- Loading indicators
- Empty state handling

Backend

- Proper HTTP status codes
- Validation checks
- Centralized error responses

---

API Contract

GET /students/:id/action-center

Response Example

{
  "student": {
    "id": "1",
    "name": "John Doe"
  },
  "unreadMessages": 4,
  "tasks": [
    {
      "id": "101",
      "title": "Submit Documents",
      "status": "pending",
      "priority": "high"
    }
  ]
}

PATCH /tasks/:taskId/status

Request

{
  "status": "completed"
}

Response

{
  "success": true
}

---

Architecture Notes

The application follows a layered architecture.

Backend

- Routes handle API endpoints
- Controllers process requests
- Services contain business logic
- Data layer stores mock data
- Middleware handles validation and errors

Frontend

- Reusable React components
- API service layer
- Type-safe interfaces
- Efficient state management

This architecture improves maintainability, scalability, and testing.

---

Bonus Assessment (Task 2)

Production Improvements

Request Logging

Logs:

- HTTP Method
- URL
- Status Code
- Response Time

Example:

GET /students/1/action-center 200 15ms

Error Middleware with Request IDs

Example Response:

{
  "requestId": "req_123456",
  "message": "Internal Server Error"
}

Benefits:

- Easier debugging
- Better observability
- Request tracing

Integration Test

Implemented for:

GET /students/:id/action-center

Validates:

- Response status
- Response structure
- Returned data

Frontend Test

Implemented for:

- Task rendering
- Task status updates

---

Performance Decisions & Tradeoffs

Decisions

- In-memory mock data
- Lightweight Express backend
- Modular React architecture
- Optimistic UI updates

Tradeoffs

- No persistent database
- Data resets after server restart
- Suitable for assessment/demo environments

Future production improvements:

- PostgreSQL/MongoDB
- Authentication & Authorization
- Caching layer
- Monitoring & Logging platform

---

Running Tests

Backend:

npm test

This is the **FastAPI backend** of the MYDY LMS client.  
It provides endpoints for authentication, semesters, courses, documents, and attendance data.

---

## API Access

Once the client is running, the API can be accessed at:

- **API Base URL:** [http://localhost:8000/api](http://localhost:8000/api)
- **Swagger UI / API Docs:** [http://localhost:8000/docs](http://localhost:8000/docs)

---

## Endpoints Overview

### 1. System

- `GET /api/v1/` – Root endpoint with basic API info
- `GET /api/v1/health` – Health check

### 2. Authentication

- `POST /api/v1/auth/login` – Login with email and password
- `GET /api/v1/auth/profile` – Get logged-in user profile
- `GET /api/v1/auth/validate-session` – Check active login session
- `DELETE /api/v1/auth/logout` – Logout current user

### 4. Semesters

- `GET /api/v1/sem/` – List all semesters
- `GET /api/v1/sem/{sem_no}/course` – Courses in a semester

### 5. Courses

- `GET /api/v1/course/{course_id}/docs` – Course contents

### 6. Documents

- `GET /api/v1/course/{course_id}/doc` – Document metadata, view, or download

### 7. Attendance

- `GET /api/v1/attendance/overall` – Overall attendance for all courses
- `GET /api/v1/attendance/course/{alt_id}` – Attendance for a specific course

---

## Notes

- Authentication tokens are stored locally (`.env`) after a successful login.
- Network layer caching for faster subsequent access.
- All endpoints return structured JSON with `status`, `data`, and `errors`.
- Documents can be viewed inline or downloaded.
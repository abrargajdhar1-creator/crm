# Studio CRM — Interior Design Operations & Project Monitoring

A full-stack MERN (MongoDB, Express, React, Node.js) CRM built for interior design companies to monitor employee operations and track project status.

## What it does

**Two roles: Admin and Employee.**

Admins can:
- Create and manage projects (client info, site address, deadline, priority, project type)
- Assign one or more employees to each project, and designate a project lead
- Break projects into tasks and assign tasks to specific employees
- Add and deactivate employee accounts
- View a studio-wide dashboard: total projects, active team size, overdue projects, team workload (active projects + open tasks per employee), and a live activity feed
- Update any project or task status, and view everyone's activity log

Employees can:
- See only the projects and tasks assigned to them
- Update the status of their own projects and tasks (e.g. "In Progress" → "Review")
- Log daily activity — notes, hours worked, clock in/out — tied to a project, so admins can monitor what's happening day to day
- View their own personal dashboard and activity history

## Tech stack

- **Frontend:** React 18 (Vite), React Router, Tailwind CSS, Axios
- **Backend:** Node.js, Express, MongoDB with Mongoose, JWT authentication, bcrypt password hashing
- **Architecture:** REST API with role-based access control middleware

## Project structure

```
interior-crm/
├── backend/
│   ├── config/db.js              MongoDB connection
│   ├── models/                   User, Project, Task, ActivityLog
│   ├── controllers/               Business logic per resource
│   ├── routes/                    Express routers
│   ├── middleware/                auth (JWT + role checks), error handling
│   ├── utils/seed.js              Sample data seeder
│   ├── server.js                  App entry point
│   └── .env.example
└── frontend/
    ├── src/
    │   ├── api/axios.js           Axios instance with auth interceptor
    │   ├── context/AuthContext.jsx
    │   ├── components/            Layout, Modal, Avatar, StatusSwatch, etc.
    │   ├── pages/                 Login, Setup, Dashboard, Projects, ProjectDetail, Tasks, Employees, Activity
    │   └── utils/format.js
    └── .env.example
```

## Setup instructions

### Prerequisites
- Node.js 18+ installed
- A MongoDB database — either install MongoDB locally, or create a free cluster at [MongoDB Atlas](https://www.mongodb.com/cloud/atlas)

### 1. Backend setup

```bash
cd backend
npm install
cp .env.example .env
```

Open `.env` and set your values:
```
MONGO_URI=mongodb://localhost:27017/interior_crm
PORT=5000
JWT_SECRET=replace_this_with_a_long_random_secret_key
JWT_EXPIRE=7d
CLIENT_URL=http://localhost:3000
NODE_ENV=development
```

If you're using MongoDB Atlas, `MONGO_URI` will look like:
`mongodb+srv://<username>:<password>@<cluster>.mongodb.net/interior_crm`

**(Optional) Seed sample data** — creates 1 admin, 3 employees, 4 projects, and some tasks/activity so you can explore the app immediately:
```bash
npm run seed
```
This prints login credentials at the end (admin@example.com / admin123, etc.).

**Start the backend:**
```bash
npm run dev
```
The API runs on `http://localhost:5000`. Visit `http://localhost:5000/api/health` to confirm it's running.

### 2. Frontend setup

In a new terminal:
```bash
cd frontend
npm install
cp .env.example .env
```

The default `.env` already points to `http://localhost:5000/api`, which matches the backend default.

**Start the frontend:**
```bash
npm run dev
```
Visit `http://localhost:3000`.

### 3. First login

If you ran the seed script, log in with `admin@example.com` / `admin123`.

If you didn't seed, go to `/setup` on the frontend — this creates the **first** admin account for your studio. After that first admin exists, the public setup page is automatically disabled; new employees can only be added by an admin from the "Employees" page inside the app.

## How the access control works

- **JWT-based auth.** On login, the backend issues a signed token; the frontend stores it and attaches it to every API request.
- **Role checks happen on the backend**, not just hidden in the UI — so even if someone tampers with the frontend, the API independently enforces:
  - Only admins can create/delete projects, create/delete tasks, add/remove employees.
  - Employees can only view projects and tasks they're assigned to, and can only change a project/task's *status* field, not other fields.
  - Activity logs are scoped to the logged-in employee unless the viewer is an admin.

## Extending it

Some natural next steps if you want to grow this further:
- **File uploads** for design mockups/site photos per project (would need a storage layer like AWS S3 or Cloudinary, since this build doesn't include one).
- **Budget/invoice tracking** — the Project model can be extended with cost fields and a Payment/Invoice model.
- **Email notifications** when a deadline is approaching or a task is reassigned.
- **Client portal** — a third role with read-only access to their own project's status.
- **Calendar view** of deadlines across all projects.

## Notes on the seeded demo data

The seed script intentionally creates one overdue project ("Gupta Office Renovation") so you can see how the dashboard surfaces overdue items to admins.

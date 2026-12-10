<div align="center">

# Task Manager

**Organize your work. Prioritize what matters. Track your progress.**

A full-stack personal productivity application with a responsive React dashboard,<br>
JWT-authenticated REST APIs, and user-scoped task management.

[![React](https://img.shields.io/badge/React-19-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)](https://react.dev/)
[![Django](https://img.shields.io/badge/Django-6.0-092E20?style=for-the-badge&logo=django&logoColor=white)](https://www.djangoproject.com/)
[![DRF](https://img.shields.io/badge/REST_Framework-3.16-A30000?style=for-the-badge)](https://www.django-rest-framework.org/)
[![Tailwind](https://img.shields.io/badge/Tailwind_CSS-3-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)](https://tailwindcss.com/)

[![Vite](https://img.shields.io/badge/Vite-7-646CFF?style=flat-square&logo=vite&logoColor=white)](https://vite.dev/)
[![SQLite](https://img.shields.io/badge/SQLite-Database-003B57?style=flat-square&logo=sqlite&logoColor=white)](https://www.sqlite.org/)
[![JWT](https://img.shields.io/badge/Auth-JWT-111827?style=flat-square&logo=jsonwebtokens)](https://jwt.io/)
[![Swagger](https://img.shields.io/badge/API-Swagger-85EA2D?style=flat-square&logo=swagger&logoColor=black)](https://swagger.io/)

[**Explore Application**](https://task-managerr-psi.vercel.app/) &nbsp; · &nbsp; [**API Documentation**](https://task-manager-t2yi.onrender.com/swagger/) &nbsp; · &nbsp; [**Getting Started**](#getting-started)

</div>

---

## Overview

Task Manager is a full-stack web application that brings personal task organization, prioritization and progress tracking into one workspace. Users can register, sign in and manage their own tasks through a responsive dashboard backed by a Django REST API.

Developed as a full-stack software development internship assignment, the project demonstrates the complete application lifecycle: relational data modeling, authentication, RESTful API development, frontend integration and cloud deployment troubleshooting.

| **Personal workspace** | **Task lifecycle** | **Progress insights** |
| :--- | :--- | :--- |
| Account registration and JWT login | Create, edit, delete and update status | Task counts and completion percentage |
| User-specific task access | Priority levels and optional due dates | Instant search and status filters |

## Contents

- [Features](#features)
- [System architecture](#system-architecture)
- [Technology stack](#technology-stack)
- [Data model](#data-model)
- [API reference](#api-reference)
- [Repository structure](#repository-structure)
- [Getting started](#getting-started)
- [Deployment](#deployment)
- [Engineering notes](#engineering-notes)
- [Validation and roadmap](#validation-and-roadmap)

## Features

| Capability | Implementation |
| :--- | :--- |
| **Account management** | Registration and username/password login using Django's user model and SimpleJWT |
| **Personal task access** | Authenticated API endpoints scoped to the requesting user |
| **Task management** | Create, retrieve, edit and delete tasks through a DRF model viewset |
| **Priority and deadlines** | Low, medium and high priorities with optional due dates |
| **Status management** | Pending, in progress and completed, with inline status updates |
| **Search and filtering** | Case-insensitive title/description search and status filters on the client |
| **Dashboard analytics** | Total, completed, in-progress, pending and open high-priority task counts |
| **Progress tracking** | Completion percentage and a visual progress bar |
| **Responsive interface** | Tailwind CSS layouts, reusable components and Lucide icons |
| **API documentation** | Interactive Swagger UI and ReDoc generated with drf-yasg |

### Task workflow

```mermaid
flowchart LR
    A[Create task] --> B[Pending]
    B --> C[In progress]
    C --> D[Completed]
    B --> D
    D -. Reopen .-> B
    C -. Return .-> B
    classDef start fill:#312e81,stroke:#818cf8,color:#fff;
    classDef pending fill:#fef3c7,stroke:#d97706,color:#78350f;
    classDef active fill:#dbeafe,stroke:#2563eb,color:#1e3a8a;
    classDef done fill:#dcfce7,stroke:#16a34a,color:#14532d;
    class A start;
    class B pending;
    class C active;
    class D done;
```

The diagram illustrates a typical workflow; the application does not enforce a fixed sequence of status transitions.

### Dashboard insights

| Metric | Definition |
| :--- | :--- |
| Total tasks | All tasks belonging to the signed-in user |
| Completed | Tasks with status `completed` |
| In progress | Tasks with status `in_progress` |
| Pending | Tasks with status `pending` |
| High priority | High-priority tasks that are not completed |
| Completion rate | Completed tasks / total tasks × 100, rounded to the nearest integer; 0% for an empty list |

Statistics are derived from the complete task collection in React, not from a separate analytics endpoint. Search and status filters affect the list rather than the summary metrics.

## System architecture

```mermaid
flowchart TB
    U([User]) --> R[React application]
    subgraph FE[Frontend · Vite]
        R --> RT[React Router]
        RT --> AUTH[Login / Register]
        RT --> D[Protected dashboard]
        D --> F[Task form and list]
        D --> S[Statistics]
        AUTH --> AX[Axios API client]
        F --> AX
        LS[(Browser localStorage)] -. Access token .-> AX
        AUTH --> LS
    end
    AX <-->|HTTPS / JSON / Bearer JWT| API
    subgraph BE[Backend · Django REST Framework]
        API[REST API] --> J[SimpleJWT authentication]
        J --> T[TaskViewSet]
        API --> REG[Registration view]
        T --> SER[TaskSerializer]
        SER --> ORM[Django ORM]
        REG --> ORM
        API --- DOC[Swagger / ReDoc]
    end
    ORM <--> DB[(SQLite)]
    classDef frontend fill:#eef2ff,stroke:#6366f1,color:#312e81;
    classDef backend fill:#ecfdf5,stroke:#059669,color:#064e3b;
    classDef storage fill:#f1f5f9,stroke:#64748b,color:#0f172a;
    class R,RT,AUTH,D,F,S,AX frontend;
    class API,J,T,REG,SER,ORM,DOC backend;
    class LS,DB storage;
```

### Authentication and task access

```mermaid
sequenceDiagram
    actor User
    participant React as React frontend
    participant API as Django REST API
    participant DB as SQLite
    User->>React: Submit login form
    React->>API: POST /api/auth/login/
    API->>DB: Verify user credentials
    DB-->>API: User record
    API-->>React: Access and refresh tokens
    Note over React: Store access token in localStorage
    React->>API: GET /api/tasks/ with Bearer access token
    API->>API: Validate JWT and identify user
    API->>DB: Query tasks for this user
    DB-->>API: User-owned task records
    API-->>React: JSON task list
    React-->>User: Render dashboard and statistics
```

The backend filters task queries by the authenticated user and assigns ownership during creation. The task serializer treats the owner field as read-only. This makes server-side ownership enforcement independent of the frontend route guard.

## Technology stack

| Layer | Technologies |
| :--- | :--- |
| Frontend | React 19.2, JavaScript, React Router DOM 7 |
| UI | Tailwind CSS 3.4, Lucide React |
| API client | Axios 1.13 with request interceptor |
| Build tooling | Vite 7.2, ESLint 9, PostCSS |
| Backend | Python, Django 6.0.1, Django REST Framework 3.16.1 |
| Authentication | SimpleJWT 5.5.1, Django authentication |
| Database | SQLite (active); optional MySQL configuration stub |
| API documentation | drf-yasg 1.21.12, Swagger UI, ReDoc |
| Deployment | Vercel frontend, Render backend, Gunicorn 23 |

## Data model

```mermaid
erDiagram
    USER ||--o{ TASK : owns
    USER {
        int id PK
        string username
        string email
        string password
    }
    TASK {
        int id PK
        string title
        text description
        string category
        string priority
        string status
        date due_date
        int user_id FK
        datetime created_at
        datetime updated_at
    }
```

The user entity is Django's built-in authentication model; the password field represents a stored hash, not plaintext.

| Task field | Type / constraints |
| :--- | :--- |
| `title` | Required string, maximum 200 characters |
| `description` | Optional text |
| `category` | Optional string, maximum 100 characters; API-level field, not currently in the task form |
| `priority` | `low`, `medium`, `high`; default `medium` |
| `status` | `pending`, `in_progress`, `completed`; default `pending` |
| `due_date` | Optional date (`YYYY-MM-DD`) or `null` |
| `user` | Foreign key to the owner, assigned by the server |
| `created_at`, `updated_at` | Automatically managed timestamps |

Deleting a user cascades to their tasks through the model relationship.

## API reference

Base URL for local development: `http://127.0.0.1:8000/api`

### Authentication

| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `POST` | `/api/auth/register/` | Register a user |
| `POST` | `/api/auth/login/` | Obtain a JWT access/refresh token pair |

### Tasks

All task endpoints require an `Authorization: Bearer <access_token>` header.

| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `GET` | `/api/tasks/` | List the authenticated user's tasks |
| `POST` | `/api/tasks/` | Create a task |
| `GET` | `/api/tasks/{id}/` | Retrieve a task |
| `PUT` | `/api/tasks/{id}/` | Update a task (implemented as a partial update) |
| `PATCH` | `/api/tasks/{id}/` | Update selected fields |
| `DELETE` | `/api/tasks/{id}/` | Delete a task |

### Interactive documentation

| Resource | Local URL |
| :--- | :--- |
| Swagger UI | [localhost:8000/swagger/](http://127.0.0.1:8000/swagger/) |
| ReDoc | [localhost:8000/redoc/](http://127.0.0.1:8000/redoc/) |
| Django admin | [localhost:8000/admin/](http://127.0.0.1:8000/admin/) |

<details>
<summary><b>Example API requests</b></summary>

The following examples use a POSIX shell (or Git Bash on Windows). Replace example credentials and the token with your own local test values.

**Register**

```bash
curl -X POST http://127.0.0.1:8000/api/auth/register/ \
  -H 'Content-Type: application/json' \
  -d '{"username":"demo_user","email":"demo@example.com","password":"ExampleOnly-123!"}'
```

**Login**

```bash
curl -X POST http://127.0.0.1:8000/api/auth/login/ \
  -H 'Content-Type: application/json' \
  -d '{"username":"demo_user","password":"ExampleOnly-123!"}'
```

**Create a task**

```bash
curl -X POST http://127.0.0.1:8000/api/tasks/ \
  -H 'Authorization: Bearer YOUR_ACCESS_TOKEN' \
  -H 'Content-Type: application/json' \
  -d '{"title":"Review API documentation","priority":"high","status":"pending","due_date":null}'
```

**Update the task status** (replace `1` with the returned task ID)

```bash
curl -X PATCH http://127.0.0.1:8000/api/tasks/1/ \
  -H 'Authorization: Bearer YOUR_ACCESS_TOKEN' \
  -H 'Content-Type: application/json' \
  -d '{"status":"completed"}'
```

</details>

## Repository structure

Selected source files and directories:

```text
Task_Manager/
├── backend/
│   ├── backend/
│   │   ├── settings.py          # Django, database, JWT and CORS settings
│   │   ├── urls.py              # API and documentation routes
│   │   └── wsgi.py              # WSGI application
│   ├── tasks/
│   │   ├── models.py            # Task entity and ownership
│   │   ├── serializers.py       # Task representation and validation
│   │   ├── views.py             # User-scoped CRUD operations
│   │   ├── urls.py              # DRF router
│   │   └── tests.py             # Test scaffold
│   ├── users/
│   │   ├── serializers.py       # Account creation
│   │   ├── views.py             # Registration endpoint
│   │   ├── urls.py              # Authentication routes
│   │   └── tests.py             # Test scaffold
│   ├── manage.py
│   └── requirements.txt
├── task-manager-frontend/
│   ├── src/
│   │   ├── api/axios.js         # API base URL and JWT interceptor
│   │   ├── components/
│   │   │   ├── TaskCard.jsx
│   │   │   ├── TaskForm.jsx
│   │   │   ├── TaskList.jsx
│   │   │   └── Statistics.jsx
│   │   ├── pages/
│   │   │   ├── Login.jsx
│   │   │   ├── Register.jsx
│   │   │   └── Dashboard.jsx
│   │   ├── routes/ProtectedRoute.jsx
│   │   └── App.jsx
│   ├── package.json
│   ├── vite.config.js
│   └── vercel.json              # SPA route rewrites
├── .gitignore
└── README.md
```

## Getting started

### Prerequisites

- Python 3.12 or 3.13, with pip (Django 6 requires Python 3.12+)
- Node.js 22.12+ and npm (compatible with Vite 7)
- Git
- No external database is required for the default SQLite configuration.

### 1. Clone the repository

```bash
git clone https://github.com/dhruvjindal007/Task_Manager.git
cd Task_Manager
```

### 2. Start the backend

<details open>
<summary><b>Windows (PowerShell)</b></summary>

```powershell
cd backend
python -m venv venv
.\venv\Scripts\python.exe -m pip install -r requirements.txt
$env:DEBUG = "True"
.\venv\Scripts\python.exe manage.py migrate
.\venv\Scripts\python.exe manage.py runserver
```

</details>

<details>
<summary><b>Linux / macOS</b></summary>

```bash
cd backend
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
export DEBUG=True
python manage.py migrate
python manage.py runserver
```

</details>

The backend runs at `http://127.0.0.1:8000`. Optionally run `manage.py createsuperuser` with the same Python interpreter to access Django admin. A superuser is not required for normal registration and login.

### 3. Connect the frontend to the local backend

> [!IMPORTANT]
> The current Axios client points to the hosted Render API. Starting Django locally does **not** automatically switch the frontend to localhost.

Open `task-manager-frontend/src/api/axios.js` and change the Axios `baseURL` to `http://127.0.0.1:8000/api` for local-only development. Keep the existing request interceptor.

A recommended improvement (not yet implemented) is to replace the hard-coded URL with:

```js
baseURL: import.meta.env.VITE_API_URL || 'http://127.0.0.1:8000/api',
```

Then a frontend `.env.local` file can contain `VITE_API_URL=http://127.0.0.1:8000/api`. Creating this file alone has no effect until the Axios change is made.

### 4. Start the frontend

In a second terminal opened at the repository root:

```bash
cd task-manager-frontend
npm install
npm run dev
```

Open [http://localhost:5173](http://localhost:5173) (or the URL printed by Vite).

| Frontend route | Purpose |
| :--- | :--- |
| `/login` | Sign in |
| `/register` | Create an account |
| `/dashboard` | Protected task workspace |
| `/` | Redirect to login or dashboard |

### 5. Verify the workflow

Register a new local account, sign in, create a task, change its status, and confirm that it persists after a page refresh. Create a second account to check that tasks do not appear in the other user's workspace.

## Deployment

The source configuration references a Vercel-hosted frontend and Render-hosted Django API. These are configured addresses, not a guarantee that the services are currently online.

| Service | Configured address |
| :--- | :--- |
| Frontend | [Vercel application](https://task-managerr-psi.vercel.app/) |
| Backend | [Render API documentation](https://task-manager-t2yi.onrender.com/swagger/) |

### Backend — Render

Set the root directory to `backend` and use Python 3.12 or 3.13.

**Build command**

```bash
pip install -r requirements.txt
```

**Start command**

```bash
python manage.py migrate && gunicorn backend.wsgi:application
```

Set `SECRET_KEY` to a unique production secret and `DEBUG=False` in the service environment. Review `ALLOWED_HOSTS`, restrict CORS to trusted frontend origins, and configure HTTPS and static-file serving for admin and API documentation. See [Django's deployment checklist](https://docs.djangoproject.com/en/6.0/howto/deployment/checklist/).

> [!WARNING]
> SQLite on an ephemeral hosting filesystem is not durable across deploys or restarts. For persistent production data, use a supported managed database or persistent storage. The commented MySQL configuration is a starting point, not an active production database setup.

### Frontend — Vercel

| Setting | Value |
| :--- | :--- |
| Root directory | `task-manager-frontend` |
| Framework | Vite |
| Install | `npm install` |
| Build | `npm run build` |
| Output | `dist` |

The existing `vercel.json` rewrites client-side routes to `index.html`, allowing React Router to handle direct navigation. Ensure the Axios API URL points to the deployed backend before building. If the recommended environment-based configuration has been implemented, set `VITE_API_URL` to the hosted API base URL in Vercel.

## Engineering notes

### Solving a deployment migration failure

During the original Render deployment, registration returned HTTP 500 because the database schema had not been initialized. The deployment logs indicated missing authentication tables. The original project documentation records that the issue was resolved by adding migrations to the service startup command.

```mermaid
flowchart LR
    A[Deploy backend] --> B[Apply migrations]
    B --> C[Start Gunicorn]
    C --> D[Serve REST API]
```

This is a practical example of resolving a deployment-time dependency between database schema initialization and application startup. For a larger deployment, prefer a dedicated migration/release step rather than running migrations independently from multiple application instances.

### Current implementation boundaries

- Access tokens are stored in `localStorage` with a configured one-hour lifetime. The login API issues a refresh token, but no refresh endpoint or automatic refresh flow is currently wired up.
- The frontend route guard checks token presence; API authentication and ownership filtering are the actual access-control boundary.
- CORS currently permits all origins. Restrict it before production use, and use an explicit production secret rather than the development fallback.
- The category field is supported by the API, but the current task form does not expose it.
- Search, filtering and statistics operate in the browser after fetching the task list; pagination and server-side search are not implemented.
- The registration UI validates password length and confirmation, but the registration serializer does not explicitly invoke Django's password validators. Add server-side password validation for production.

## Validation and roadmap

### Development checks

From `backend`, using the configured Python environment:

```bash
python manage.py check
python manage.py test
```

From `task-manager-frontend`:

```bash
npm run lint
npm run build
```

The backend test modules currently contain scaffolding rather than implemented test cases. The commands above are development checks, not a claim of test coverage or passing CI.

### Planned improvements

- [ ] Backend task statistics endpoint and user profile API
- [ ] Server-side search, filtering and pagination
- [ ] Email reminders for upcoming deadlines
- [ ] JWT refresh flow and improved token storage strategy
- [ ] Server-side password validation and stricter deployment settings
- [ ] Automated tests for authentication, ownership isolation and CRUD
- [ ] Durable production database and environment-based API configuration

---

<div align="center">

**Developed by [Dhruv Jindal](https://github.com/dhruvjindal007)**

Full-stack development · REST API design · Personal productivity

[Source code](https://github.com/dhruvjindal007/Task_Manager) &nbsp; · &nbsp; [Report an issue](https://github.com/dhruvjindal007/Task_Manager/issues) &nbsp; · &nbsp; [Back to top](#task-manager)

</div>

# System Architecture — CareerConnect

## 1. High-Level Architecture
CareerConnect follows a modular **three-tier client–server architecture** with an external Generative AI integration and automated CI/CD quality gates:

```text
+-----------------------------------+
|      Frontend (React + Vite)      |
|  Role-Based UI • Context • API    |
|        http://localhost:5173      |
+-----------------+-----------------+
                  | REST API (JSON / JWT / CORS)
                  v
+-----------------------------------+       +-------------------------+
|    Backend (Node.js + Express)    | <---> |  External AI Provider   |
|  Routes -> Services / Queries     |       |   (Kilo API Client)     |
|  Auth Middleware (JWT + RBAC)     |       +-------------------------+
|        http://localhost:3000      |
+-----------------+-----------------+
                  | Mongoose ODM
                  v
+-----------------------------------+
|      Database (MongoDB Atlas)     |
|  Users • Resumes • JobPostings •  |
|  Applications • Notifications     |
+-----------------------------------+
```

---

## 2. Technology Stack

<img width="944" height="286" alt="image" src="https://github.com/user-attachments/assets/a26ef8d7-a29d-46d7-99cd-f377fd71b3ad" />

---

## 3. Repository & Codebase Structure
The repository separates frontend, backend, automated tests, CI workflows, and Agile documentation:

```text
CareerConnect/
├── .github/workflows/          # Automated CI pipeline (lint, unit/integration tests, coverage, SonarCloud)
├── client/                     # React + Vite frontend
│   └── src/
│       ├── api/                # Modular API clients (applicationApi, jobManagementApi, favoriteApi, chatApi, recommendationApi)
│       ├── components/         # UI components & co-located Jest component tests
│       ├── context/            # AuthContext (session & role state management)
│       └── utils/              # Shared helpers (e.g., dateUtils.js)
├── server/                     # Node.js + Express backend
│   ├── src/
│   │   ├── config/             # MongoDB Atlas connection (db.js)
│   │   ├── middleware/         # JWT verification & role authorization (auth.js, requireRole.js)
│   │   ├── models/             # Mongoose schemas (User, Resume, JobPosting, Application, Notification)
│   │   ├── queries/            # Modular database access & search builders (userQueries, resumeQueries, jobQueries, jobSearch, applicationqueries, favoriteQueries, notificationQueries)
│   │   ├── routes/             # Express REST endpoints (auth, resumes, jobs, applications, notifications, chat/AI)
│   │   ├── services/           # Business & AI services (applicationReminderService, chatService, recommendationService, resumeFeedbackService, kiloClient, aiResponseUtils)
│   │   └── utils/              # Parsing & formatting utilities (documentText, parseJsonResponse, stripJsonCodeFence)
│   └── tests/                  # End-to-end API & MongoDB integration test suites
└── AI_Log/ & docs/             # Individual AI usage logs, meeting minutes, and sprint deliverables
```

### Key Architectural Decisions
- **Dedicated `queries/` Layer:** Database queries and MongoDB aggregations (such as `$lookup` applicant counts and `jobSearch.js`) are separated from Express routes to eliminate duplication and enable isolated unit testing.
- **Dedicated `services/` Layer:** External AI calls (`kiloClient.js`) and reminder scheduling (`applicationReminderService.js`) are isolated from route handlers so AI outages or notification failures never crash core platform workflows.
- **Non-Blocking Notifications & Deduplication:** Notifications are dispatched via `createNotificationSafe`, ensuring a notification error is logged without failing application submissions or status updates. A 1-minute time-bucketed deduplication window prevents accidental double-click duplicates while still allowing repeated status transitions (e.g., `Interview` → `Offered` → `Interview`).

---

## 4. Database Design (MongoDB & Mongoose)
The system uses five core Mongoose collections in MongoDB Atlas:

1. **`User` (`models/User.js`)**
   - Stores credentials (`email` normalized/unique, `bcrypt`-hashed `password`), `role` (`job_seeker` or `recruiter`), and profile fields (`name`, `location`, `bio`).
   - **Embedded Profile Picture (`profilePicture`):** Stored directly inside the `User` document with `select: false` on binary image bytes so standard user queries stay lightweight.
   - **Saved Jobs (`savedJobs`):** Stores an array of `JobPosting` ObjectId references managed via atomic `$addToSet` and `$pull` operations.

2. **`Resume` (`models/Resume.js`)**
   - Stores job seeker resume files (`user` ref, `originalName`, `contentType`, `size`, binary `data`) in a dedicated collection so candidates can save multiple resumes and select which one to attach per application. Recruiter accounts are blocked from storing or managing resumes.

3. **`JobPosting` (`models/JobPosting.js`)**
   - Stores `title`, `company`, `location`, `category`, `description`, `requirements`, `postedBy` (`User` ref), `isArchived` (boolean), and optional `dueDate`.

4. **`Application` (`models/Application.js`)**
   - Links `job` (`JobPosting` ref) and `applicant` (`User` ref) with a unique compound index preventing duplicate active applications.
   - Tracks `status` (`Applied`, `Under Review`, `Interview`, `Offered`, `Rejected`, `Offer Declined`, `Cancelled`), `statusHistory`, resume metadata, and scheduled `interviewDate`.

5. **`Notification` (`models/Notification.js`)**
   - Stores `recipient` (`User` ref), `type` (`APPLICATION_SUBMITTED`, `APPLICATION_STATUS`, `INTERVIEW_INVITATION`, `APPLICATION_WITHDRAWN`, `REMINDER`, `SYSTEM`), `title`, `message`, `relatedJob`, `relatedApplication`, `dedupeKey`, `isRead`, and timestamps.

---

## 5. Security, Testing & CI/CD Architecture
- **Authentication & Authorization:** Stateless JWT tokens protect private routes (`requireAuth`). Role guards (`requireRole`) separate Job Seeker and Recruiter capabilities, and ownership checks (`findOwnedJobPosting`) return `403 Forbidden` if a recruiter attempts to modify another recruiter's posting or candidates.
- **Input Validation & Security Hardening:** Strict MongoDB ObjectId validation (`$eq` / `String()` casting), regex escaping with length limits, and log sanitization eliminate NoSQL injection, ReDoS, and log injection vulnerabilities flagged by SonarCloud.
- **Automated CI Pipeline (`.github/workflows/test-pipeline.yaml`):** Every Pull Request automatically executes:
  - **Linting:** Client and server ESLint with `--max-warnings 0`.
  - **Unit & Integration Tests:** Full Jest suites across frontend components, backend queries/services, and MongoDB integration tests.
  - **Static Analysis & Quality Gate:** SonarQube Cloud scans for bugs, vulnerabilities, security hotspots, code smells, duplication, and code coverage.
- **Environment Configuration:** Backend secrets (`MONGO_URI`, `JWT_SECRET`, and AI API keys) are stored locally in `server/.env` (excluded via `.gitignore`), and frontend API configuration uses `VITE_API_URL`.
# Student Portal Management System — Frontend Dashboard

A single-file HTML/CSS/JS dashboard for a Student Portal, paired with the
DevOps tooling used to plan, build, test, and ship it.

## Files

- `index.html` — the dashboard itself. Four tabs:
  - **Portal** — stat cards, student records table, enrollment & grade charts, notifications
  - **CI/CD Pipeline** — GitHub Actions Plan → Source → Execute → Evidence stages, recent runs, `deploy.yml`
  - **API Tests** — Postman collection requests, assertions, pass/fail metrics
  - **Sprint Board** — Jira-style board mapping user stories to dashboard features
- `.github/workflows/deploy.yml` — CI/CD pipeline, triggers on every push to `main`
- `postman/StudentPortal.postman_collection.json` — Postman collection (5 requests, 9 assertions)

## Demo Flow

1. **Open `index.html`** in a browser — Portal tab shows stat cards, the
   student records table, the enrollment-by-department bar chart, the
   grade-distribution doughnut, and notifications.
2. **Open GitHub** — show the repo with `main`/`dev` branches, then the
   Actions tab with a green run of `deploy.yml` (Plan → Source → Execute → Evidence).
   The Pipeline tab in the dashboard mirrors this view.
3. **Open Postman** — import `StudentPortal.postman_collection.json`, run the
   collection, and show the Test Results tab (pass rate, response times).
   The API Tests tab in the dashboard mirrors this view (8/9 assertions passing).
4. **Open Jira** — show the Sprint 14 board with stories in To Do / In
   Progress / Done. The Sprint Board tab mirrors this and links each story to
   the dashboard feature it delivers.

## Jira ↔ Feature Mapping

| Story | User Story | Status | Dashboard Feature |
|---|---|---|---|
| SP-100 | As a student, I want to view my grades dashboard | Done | Portal · Grade Distribution chart |
| SP-101 | As an admin, I want to manage enrollments | In Progress | Portal · Student Records table |
| SP-102 | As a user, I want to receive notifications | In Progress | Portal · Notifications |
| SP-103 | As a DevOps engineer, I want automated CI/CD on push to main | Done | CI/CD Pipeline tab |
| SP-104 | As an admin, I want to export student records as CSV | To Do | Portal · Student Records (planned) |
| SP-106 | As a QA engineer, I want automated API test coverage with metrics | Done | API Tests tab |
| SP-107 | As an admin, I want a CI status badge on the README | To Do | CI/CD Pipeline (planned) |

## CI/CD Pipeline Stages (PSEE)

| Stage | What it does |
|---|---|
| **Plan** | Checkout repo, install dependencies, prep environment |
| **Source** | Verify branch/commit metadata for traceability |
| **Execute** | Lint, build, run tests |
| **Evidence** | Upload build artifact, deploy to GitHub Pages, log run as deployment evidence |

## API Test Coverage (Postman)

| Method | Endpoint | Key Assertions |
|---|---|---|
| GET | `/students` | 200 OK, response is an array of student records |
| POST | `/enroll` | 201 Created, response has `enrollmentId` & `studentId` |
| GET | `/students/:id/grades` | 200 OK, has `grades` array, response time < 200ms (currently failing) |
| PUT | `/students/:id/profile` | 200 OK, updated email reflected |
| DELETE | `/records/:id` | 204 No Content, empty body |

**Result: 8/9 assertions passing.** The one failure (`GET /grades` response
time) is tracked as a follow-up item for the next sprint.

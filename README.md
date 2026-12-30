# CBT Examination Platform

A multi-organization computer-based examination platform built with a **FastAPI backend**, **Next.js administration portal**, and **PySide6 candidate desktop application**. It manages the examination lifecycle from organization setup and question authoring to workstation approval, candidate allocation, exam delivery, scoring, and result publication.

> **Project status:** Functional with automated test coverage. It is not certified for high-stakes examinations. Review [Known limitations and deployment considerations](#known-limitations-and-deployment-considerations) before production use.

## Contents

- [Problem statement](#problem-statement)
- [Solution](#solution)
- [Features](#key-features-and-functional-modules)
- [Roles and access](#user-roles-and-access-management)
- [Workflow](#complete-system-workflow)
- [Use case diagram](#use-case-diagram)
- [Entity diagram](#entity-relationship-diagram)
- [Engineering decisions](#engineering-challenges-and-technical-decisions)
- [Limitations](#known-limitations-and-deployment-considerations)
- [Technical architecture](#technical-architecture)
- [Technology stack](#technology-stack)
- [Installation and environment setup](#installation-and-environment-setup)
- [API documentation](#available-api-documentation)
- [Testing](#testing-and-verification)

## Problem statement

Institutions that conduct computer-based examinations must coordinate organizations, centers, laboratories, workstations, staff, candidates, question papers, schedules, seating plans, and examination results.

When these operations are managed through separate spreadsheets and manual processes, records can become inconsistent. Candidate allocations may conflict, workstation records may become outdated, examination changes may not be traceable, and interruptions during an exam can make answer recovery and result verification difficult.

A multi-organization examination platform also needs strict tenant isolation. Organization administrators, center staff, professors, and candidates must have access only to the data and operations permitted by their roles and responsibilities.

The platform addresses these requirements through a centralized backend, server-enforced authorization, approved workstation registration, server-managed examination attempts, and auditable administrative operations.

## Solution

The platform uses the **FastAPI backend as the authoritative system**. The Next.js portal and PySide6 desktop client consume backend APIs; they do not independently determine permissions, examination timing, allocations, or scores.

| Requirement | Implementation |
|---|---|
| Organization administration | Organization-scoped users, academic structure, settings, and module entitlements |
| Center operations | Centers, laboratories, rooms, workstations, and center-scoped staff access |
| Candidate management | Candidate records, academic progression, spreadsheet imports, and exam assignments |
| Question and exam management | Question bank, exam creation, review, approval, scheduling, and publication |
| Workstation control | Device registration, administrator approval, signed requests, and heartbeats |
| Seat allocation | Manual, random, and sequential allocation with preview and commit workflows |
| Examination delivery | Server-timed attempts, answer persistence, monitoring, recovery, and submission |
| Results and reporting | Automatic scoring, result publication, analytics, exports, and audit history |

## Key features and functional modules

### Administration portal

- Dashboard and organization management.
- Academic structure and academic progression.
- User, role, center, laboratory, room, and workstation management.
- Candidate management and spreadsheet-based bulk import.
- Question bank, question media, and language management.
- Examination creation, approval workflow, scheduling, and examination history.
- Workstation enrollment, device approval, and network discovery.
- Manual, random, and sequential candidate-to-PC allocation.
- Live attempt monitoring, reports, exports, and audit history.

### Backend API

- Organization- and center-scoped authorization.
- Question types: MCQ, true/false, assertion–reason, image-based, multiple select, match the following, numerical, short answer, code output, and programming.
- Negative marking, optional partial credit for matching, and a minimum score floor of zero.
- Exam rescheduling, postponement, soft deletion, restoration, publication, and candidate feedback.
- Candidate, student, workstation, and question spreadsheet imports with error reports.
- Server-managed attempt timing, answer persistence, scoring, and result publication.

### Candidate desktop application

- Organization-code and laboratory-based workstation enrollment.
- Device approval before candidate access.
- Scheduled candidate sign-in and examination instructions.
- Question navigation, answer review, and programming editor support.
- Encrypted local answer recovery and synchronization with the backend.
- Configurable in-exam restrictions and workstation-agent integration.

## User roles and access management

| Role | Access scope | Main permissions |
|---|---|---|
| `super_admin` | All organizations | Manage organizations, global administration, and all modules |
| `org_admin` | Assigned organization | Manage organization settings, users, academic structure, centers, candidates, exams, devices, and reports |
| `center_staff` | Assigned centers | Manage assigned-center operations, candidates, workstations, allocations, attempts, and reports |
| `professor` / `subject_teacher` | Authorized teaching scope | Manage questions, create exams, and access permitted examination and reporting functions |
| `candidate` | Own examination records | Sign in and attempt assigned examinations through the desktop client |

The portal may hide modules that a role cannot access, but menu visibility is not the security boundary. The backend validates role, organization scope, center assignment, and organization module entitlements for protected operations. Account state is checked on requests so that deactivation or role changes take effect without relying on client-side state.

## Complete system workflow

1. A super administrator creates an organization and its administrator account.
2. The organization administrator configures academic structure, centers, laboratories, rooms, workstations, and staff.
3. Candidates are created or imported into the organization.
4. A workstation registers using the organization code and selected laboratory. It remains pending until an administrator approves it.
5. A professor prepares an examination and adds the required questions and phases.
6. The examination follows the configured review and approval process before publication.
7. Publishing creates the candidate examination assignments.
8. Staff allocate candidates to approved workstations using manual, random, or sequential allocation.
9. During the entry window, a candidate signs in from the assigned workstation, accepts the examination terms, and starts the attempt.
10. Answers are synchronized with the backend. Authorized staff can monitor attempts and perform supported recovery operations.
11. The attempt is submitted or expires, the backend calculates the score, and authorized staff publish the results.

## Use case diagram

The following diagram shows the main actors and their interactions with the examination platform.

```mermaid
flowchart LR
    SuperAdmin[Super Administrator]
    OrgAdmin[Organization Administrator]
    CenterStaff[Center Staff]
    Professor[Professor / Subject Teacher]
    Candidate[Candidate]
    Agent[Workstation Agent]

    subgraph Platform[CBT Examination Platform]
        UC1([Manage organizations and settings])
        UC2([Manage users and access])
        UC3([Manage academic structure and centers])
        UC4([Manage candidates])
        UC5([Manage question bank])
        UC6([Create and review examinations])
        UC7([Approve and publish examinations])
        UC8([Register and approve workstations])
        UC9([Allocate candidates to PCs])
        UC10([Monitor examination attempts])
        UC11([Submit answers and complete exams])
        UC12([Score and publish results])
        UC13([View reports and audit history])
        UC14([Send signed device heartbeats])
    end

    SuperAdmin --> UC1
    SuperAdmin --> UC2
    SuperAdmin --> UC13

    OrgAdmin --> UC2
    OrgAdmin --> UC3
    OrgAdmin --> UC4
    OrgAdmin --> UC7
    OrgAdmin --> UC8
    OrgAdmin --> UC9
    OrgAdmin --> UC10
    OrgAdmin --> UC12
    OrgAdmin --> UC13

    CenterStaff --> UC3
    CenterStaff --> UC4
    CenterStaff --> UC8
    CenterStaff --> UC9
    CenterStaff --> UC10
    CenterStaff --> UC13

    Professor --> UC5
    Professor --> UC6
    Professor --> UC10
    Professor --> UC13

    Candidate --> UC11
    Agent --> UC8
    Agent --> UC14
```

## Entity relationship diagram

The diagram below is a **conceptual data model** of the platform's main business entities and relationships. It describes the logical relationships represented by the application; it is not a claim that every entity maps one-to-one to a physical database table.

```mermaid
erDiagram
    ORGANIZATION ||--o{ USER : has
    ORGANIZATION ||--o{ CENTER : operates
    ORGANIZATION ||--o{ CANDIDATE : registers
    CENTER ||--o{ USER_CENTER_ASSIGNMENT : grants_access
    USER ||--o{ USER_CENTER_ASSIGNMENT : receives
    CENTER ||--o{ LABORATORY : contains
    LABORATORY ||--o{ ROOM : contains
    ROOM ||--o{ WORKSTATION : contains
    WORKSTATION ||--o{ DEVICE_APPROVAL : has
    USER ||--o{ DEVICE_APPROVAL : reviews

    ORGANIZATION ||--o{ QUESTION : owns
    USER ||--o{ QUESTION : creates
    ORGANIZATION ||--o{ EXAMINATION : schedules
    USER ||--o{ EXAMINATION : creates
    EXAMINATION ||--o{ EXAM_QUESTION : includes
    QUESTION ||--o{ EXAM_QUESTION : selected_for

    CANDIDATE ||--o{ ALLOCATION : receives
    EXAMINATION ||--o{ ALLOCATION : uses
    WORKSTATION ||--o{ ALLOCATION : assigned_to

    CANDIDATE ||--o{ ATTEMPT : starts
    EXAMINATION ||--o{ ATTEMPT : contains
    WORKSTATION ||--o{ ATTEMPT : hosts
    ATTEMPT ||--o{ ANSWER : stores
    QUESTION ||--o{ ANSWER : answered_by
    ATTEMPT ||--o| RESULT : produces

    ORGANIZATION ||--o{ AUDIT_LOG : records
    USER ||--o{ AUDIT_LOG : performs

    ORGANIZATION {
        string organization_id PK
        string name
        string organization_code
        string status
    }
    USER {
        string user_id PK
        string organization_id FK
        string role
        string username
        string status
    }
    USER_CENTER_ASSIGNMENT {
        string assignment_id PK
        string user_id FK
        string center_id FK
    }
    CENTER {
        string center_id PK
        string organization_id FK
        string name
    }
    LABORATORY {
        string laboratory_id PK
        string center_id FK
        string name
    }
    ROOM {
        string room_id PK
        string laboratory_id FK
        string name
    }
    WORKSTATION {
        string workstation_id PK
        string room_id FK
        string device_status
        string approval_status
    }
    DEVICE_APPROVAL {
        string approval_id PK
        string workstation_id FK
        string reviewed_by FK
        string status
    }
    CANDIDATE {
        string candidate_id PK
        string organization_id FK
        string enrollment_number
        string status
    }
    QUESTION {
        string question_id PK
        string organization_id FK
        string created_by FK
        string question_type
    }
    EXAMINATION {
        string examination_id PK
        string organization_id FK
        string created_by FK
        string status
    }
    EXAM_QUESTION {
        string exam_question_id PK
        string examination_id FK
        string question_id FK
        int sequence_number
    }
    ALLOCATION {
        string allocation_id PK
        string candidate_id FK
        string examination_id FK
        string workstation_id FK
        string status
    }
    ATTEMPT {
        string attempt_id PK
        string candidate_id FK
        string examination_id FK
        string workstation_id FK
        string status
    }
    ANSWER {
        string answer_id PK
        string attempt_id FK
        string question_id FK
        string answer_payload
    }
    RESULT {
        string result_id PK
        string attempt_id FK
        float score
        string publication_status
    }
    AUDIT_LOG {
        string audit_id PK
        string organization_id FK
        string user_id FK
        string action
    }
```

## Technical architecture

```mermaid
flowchart LR
    Admin[Administrator / Professor] --> Portal[Next.js Admin Portal]
    Portal --> Proxy[Same-origin API Proxy]
    Candidate[Candidate] --> Desktop[PySide6 Desktop Client]
    Agent[Workstation Agent] --> API[FastAPI Backend]
    Desktop --> API
    Proxy --> API
    API --> Storage[(PostgreSQL / JSON Storage)]
    API --> Uploads[(Persistent Upload Storage)]
    API -. Optional .-> Runner[Code Runner Service]
```

The backend owns authorization, organization and center scope, examination state, timing, allocations, answer persistence, and scoring. The admin portal uses a same-origin server-side proxy; the candidate desktop connects to the backend over HTTPS and uses workstation device proofs.

### Repository layout

```text
<repository-root>/
├── README.md
├── CBT_System-main/
│   ├── app/                    # Backend application
│   ├── packages/               # Shared CBT packages
│   ├── services/               # API and optional code runner
│   ├── scripts/                # Setup, migrations, startup and maintenance
│   ├── database/               # Database schemas and migrations
│   ├── docs/                   # Backend documentation
│   └── requirements*.txt
├── CBT_Admin_system-main/
│   ├── app/                    # Next.js App Router
│   ├── lib/                    # API client, modules and shared utilities
│   └── package.json
└── student-desktop/
    ├── app/                     # PySide6 candidate application
    ├── deployment/              # Desktop and kiosk deployment assets
    ├── run_student.py
    ├── run_agent.py
    └── requirements*.txt
```

### Backend architecture

```text
services/backend_api/app/
  api/v1/         HTTP routers
  core/           Configuration, security, middleware, audit and rate limiting
  services/       Authentication, attempts, results and exam lifecycle
  data/           Query API, schema registry and unit of work
  repositories/   Repository contracts and storage adapters
  schemas/        Request and response models
packages/cbt_shared/   Shared models, password/JWT utilities and storage adapters
services/code_runner/  Optional isolated execution service
scripts/               Startup, migration, seeding, backup and export
```

The architecture is not fully layered yet. Some domains still keep workflow logic in their routers and access the storage layer directly.

### Admin portal architecture

- Next.js App Router with module routes and dedicated examination-history and settings routes.
- Server-side session resolution and protected navigation.
- Module registry for navigation, role access, and organization entitlements.
- Shared API client for JSON, file uploads, downloads, and API error handling.
- Data tables, dialog components, Tailwind CSS, and Framer Motion.
- Same-origin API proxy that attaches the backend token server-side.

## Technology stack

| Layer | Technologies |
|---|---|
| Backend | Python 3.11+, FastAPI, Uvicorn, Pydantic 2 |
| Database | PostgreSQL 16, psycopg 3; JSON storage for local development and tests |
| Migrations | Alembic through `scripts/migrate.py` |
| Authentication and cryptography | PyJWT, `cryptography`, Ed25519, PBKDF2-HMAC-SHA256 |
| Admin frontend | Next.js 15, React 19, TypeScript 5, Tailwind CSS 3 |
| Desktop | PySide6, keyring |
| Imports and media | openpyxl, Pillow |
| Infrastructure | Docker Compose, HAProxy 3 |
| Testing | pytest, pytest-qt, Node.js `node:test` |
| Packaging | PyInstaller, WiX, Inno Setup |

## Installation and environment setup

### Prerequisites

| Dependency | Version / requirement |
|---|---|
| Python | 3.11 or newer |
| Node.js | 20.9 or newer |
| npm | Bundled with Node.js |
| PostgreSQL | 16 for production deployments |
| Docker | Required for Compose and the optional code runner |

### Backend setup

```bash
cd CBT_System-main
python -m venv .venv

# macOS / Linux
source .venv/bin/activate

# Windows PowerShell
# .\.venv\Scripts\Activate.ps1

pip install -r requirements.txt -r requirements-dev.txt
python scripts/generate_secrets.py
```

Create `CBT_System-main/.env` for local development:

```dotenv
CBT_ENV=development
CBT_STORAGE_BACKEND=json
CBT_DATA_DIR=data
CBT_BOOTSTRAP_ADMIN_USERNAME=admin
CBT_BOOTSTRAP_ADMIN_PASSWORD=REPLACE_WITH_A_UNIQUE_14_CHARACTER_OR_LONGER_PASSWORD
```

Validate the configuration, initialize the JSON store, create the initial administrator, and start the API:

```bash
chmod 600 .env                         # macOS / Linux
python scripts/validate_environment.py
python scripts/initialize_json.py
python scripts/seed_admin.py
python scripts/start_backend.py
```

Backend URLs:

- Health: `http://127.0.0.1:8000/health`
- Swagger UI: `http://127.0.0.1:8000/docs` (development configuration)
- OpenAPI schema: `http://127.0.0.1:8000/openapi.json`

Use PostgreSQL for staging and production. The split deployment environment files and required variables are documented in `CBT_System-main/ENV_SETUP.md` and the matching `*.example` files. JSON storage supports only one API process.

### Admin portal setup

Configure the backend URL as a server-side environment variable. Do not expose the backend URL or authentication token through browser-facing `NEXT_PUBLIC_*` variables.

Example configuration (confirm the variable name against the deployment template and `lib/api.ts`):

```dotenv
BACKEND_API_URL=http://127.0.0.1:8000
```

Install dependencies and run the development server:

```bash
cd CBT_Admin_system-main
npm ci
npm run dev
```

Production build and start:

```bash
npm run build
npm run start
```

The development port is defined by the portal's project scripts/configuration.

### Candidate desktop setup

Create `student-desktop/.env`:

```dotenv
CBT_API_URL=http://127.0.0.1:8000
```

Use an HTTPS backend URL for remote environments.

```bash
cd student-desktop
python -m venv .venv

# macOS / Linux
source .venv/bin/activate

# Windows PowerShell
# .\.venv\Scripts\Activate.ps1

pip install -r requirements-dev.txt
python run_student.py
```

Start the optional workstation supervisor in a separate terminal:

```bash
python run_agent.py run
```

`CBT_REQUIRE_OS_KIOSK` defaults to `false`. Review `student-desktop/deployment/kiosk/` and test OS-level lockdown on the target lab hardware before an examination.

### Start the complete application

Run each component in a separate terminal:

**Terminal 1 — Backend**

```bash
cd CBT_System-main
source .venv/bin/activate          # Windows: .\.venv\Scripts\Activate.ps1
python scripts/validate_environment.py
python scripts/start_backend.py
```

**Terminal 2 — Admin portal**

```bash
cd CBT_Admin_system-main
npm run dev
```

**Terminal 3 — Candidate desktop**

```bash
cd student-desktop
source .venv/bin/activate          # Windows: .\.venv\Scripts\Activate.ps1
python run_student.py
```

## Production deployment

### PostgreSQL deployment

- Use PostgreSQL storage; JSON mode is for local development and tests only.
- Follow `CBT_System-main/ENV_SETUP.md` and the supplied `*.example` files.
- Configure unique secrets, encryption keys, and device-signing keys.
- Configure trusted hosts, exact CORS origins, and HTTPS endpoints.
- Run database migrations before starting API replicas.
- Store uploads on persistent storage and include the upload volume in backup and restore procedures.
- Keep the backend URL and authentication tokens on the server side of the admin portal.

### Docker Compose deployment

The Compose deployment expects `.env`, `.api.env`, and `.migration.env` as described in `ENV_SETUP.md`.

```bash
cd CBT_System-main
python -m scripts.deploy_compose
```

The deployment starts PostgreSQL, a one-time migration job, three API replicas, and HAProxy. The optional code runner is not included.

### Optional code runner

Requires Docker and a `CBT_RUNNER_TOKEN` value matching the backend configuration. Deploy the runner on a dedicated host.

```bash
cd CBT_System-main
docker build \
  -f services/code_runner/Dockerfile.runner \
  -t cbt-runner:local \
  services/code_runner
python scripts/start_code_runner.py
```

### Optional legacy Streamlit interface

The Next.js portal is the primary administration interface. The legacy Streamlit application is located in `CBT_System-main/apps/admin-web/`.

```bash
cd CBT_System-main
pip install "streamlit>=1.40,<2" "pandas>=2.2,<4" "requests>=2.32,<3"
streamlit run apps/admin-web/app.py
```

## Environment variable reference

Use `ENV_SETUP.md` and the matching `*.example` files as the source of truth for the complete configuration of each deployment profile.

| Variable | Component | Purpose |
|---|---|---|
| `CBT_ENV` | Backend | Runtime environment, such as `development` |
| `CBT_STORAGE_BACKEND` | Backend | Storage adapter: `json` locally, `postgres` for production |
| `CBT_DATA_DIR` | Backend | Local JSON data directory |
| `CBT_BOOTSTRAP_ADMIN_USERNAME` | Backend | Initial administrator username |
| `CBT_BOOTSTRAP_ADMIN_PASSWORD` | Backend | Initial administrator password |
| `CBT_DATA_ENCRYPTION_KEY` | Backend | Encryption key used to seal legacy device HMAC keys |
| `CBT_REQUIRE_EXAM_APPROVAL` | Backend | Enables approval for directly created examinations |
| `CBT_RUNNER_TOKEN` | Backend / runner | Shared authentication token for the optional code runner |
| `CBT_TEST_DATABASE_URL` | Backend tests | Disposable PostgreSQL database for integration tests |
| `CBT_API_URL` | Desktop | Backend API base URL |
| `CBT_REQUIRE_OS_KIOSK` | Desktop | Enables the configured OS kiosk requirement; defaults to `false` |
| `BACKEND_API_URL` | Admin portal | Server-side upstream backend URL for the API proxy; confirm against the deployment template |

**Environment security**

- Never commit `.env`, `.api.env`, `.migration.env`, private keys, tokens, or production credentials.
- Use unique, high-entropy secrets in every environment.
- Restrict environment-file permissions on Unix-like systems.
- Rotate any secret that has been exposed or committed.
- Use HTTPS for all remote API communication.

## Available API documentation

| Resource | URL / command |
|---|---|
| Health endpoint | `http://127.0.0.1:8000/health` |
| Swagger UI | `http://127.0.0.1:8000/docs` |
| OpenAPI JSON | `http://127.0.0.1:8000/openapi.json` |
| Export OpenAPI contract | `python scripts/export_openapi.py` |
| API implementation | `CBT_System-main/app/api/v1/` |
| API and deployment guides | `CBT_System-main/docs/` |

The current backend source exposes 198 OpenAPI paths. Regenerate the OpenAPI contract whenever API routes or schemas change.

## Testing and verification

### Backend tests

```bash
cd CBT_System-main
python -m pytest -q
```

### Admin portal tests and build checks

```bash
cd CBT_Admin_system-main
CBT_BACKEND_ROOT=../CBT_System-main npm test
npm run typecheck
npm run build
```

### Candidate desktop tests

```bash
cd student-desktop
QT_QPA_PLATFORM=offscreen python -m pytest -q
```

### PostgreSQL integration tests

The PostgreSQL tests are skipped unless `CBT_TEST_DATABASE_URL` points to a disposable test database.

```bash
cd CBT_System-main
CBT_TEST_DATABASE_URL=postgresql://<user>:<password>@127.0.0.1:5432/cbt_test \
  python -m pytest -q
```

Never point integration tests at production or a database containing real candidate data.

## Authentication and security architecture

| Control | Implementation |
|---|---|
| Password hashing | PBKDF2-HMAC-SHA256 with 600,000 iterations and a 12-character minimum policy |
| JWT sessions | 60-minute access token by default, 12-hour session limit, refresh rotation, and token-version revocation |
| Portal session | `HttpOnly`, `SameSite=Lax`, and `Secure` in production |
| API proxy | Server-side token attachment and cross-origin write rejection |
| Authorization | API-enforced role, organization, center, and module-entitlement checks |
| Login throttling | Rate limits by IP address and username |
| Workstation proof | Ed25519 signature with timestamp and nonce validation |
| Transport | HTTPS enforcement, trusted-host checks, exact-origin CORS, and security headers |
| Audit | Hash-linked audit records and sensitive-field redaction |
| Code execution | Optional Docker isolation with no network access, read-only filesystem, dropped capabilities, and resource limits |

Candidates use their enrollment number and birthdate (`DDMMYYYY`). Birthdate is not a strong standalone authentication factor; the backend checks it only after workstation and examination-window validation. Physical control and supervision of the examination lab remain part of the security model.

## Engineering challenges and technical decisions

### Server-side authorization

Role checks alone are insufficient for a multi-organization system. Protected requests also validate organization scope, center assignments, and module entitlements. The backend remains authoritative even when the frontend hides unavailable modules.

### Same-origin frontend integration

The admin portal uses a same-origin API proxy. The backend address and access token remain server-side, and the proxy validates paths, forwards concurrency headers, streams downloads, and retries once after refreshing an expired token.

### Revocable sessions

JWT sessions are checked against the stored account on requests. This introduces a database lookup, but logout, password changes, deactivation, and role changes can take effect immediately.

### Workstation identity

IP and MAC addresses are treated as inventory attributes rather than proof of identity. A workstation uses a private key held in the operating-system credential store and signs time-limited requests with a nonce.

### Allocation consistency

Allocation uses a preview-and-commit workflow. PostgreSQL advisory locks and unique indexes provide protection against concurrent allocation conflicts across API replicas.

### Recoverable examination attempts

The backend owns examination deadlines. The desktop uses a monotonic clock for display, stores unsent answers in encrypted local recovery storage, and synchronizes pending answers in order.

### Storage portability

A storage adapter supports JSON for local development and PostgreSQL for production. This keeps development setup lightweight, but JSON mode is limited to a single API process and relational capabilities are not fully used by all business routes.

### Data relationships in the UI

The portal displays human-readable names and labels while retaining internal identifiers for API relationships. Searchable selectors filter child records using the selected parent entity.

## Known limitations and deployment considerations

- The project is not certified for high-stakes examinations.
- The optional code runner image and container execution have not been verified.
- Docker Compose failover, load testing, and backup restoration have not been verified.
- Native installers have not been signed or notarized.
- OS kiosk behaviour must be configured and tested on actual lab hardware. Application-level restrictions cannot block every operating-system shortcut.
- Device signatures cover the method, path, timestamp, and nonce, not the request body; HTTPS is essential.
- The newer PostgreSQL schema includes row-level security, but current business routes do not yet use that schema. Do not treat its RLS policies as protection for current API traffic.
- JSON storage supports a single API process only.
- Uploads use local filesystem storage; multi-host deployments require shared persistent storage.
- Approval for directly created exams is opt-in by default, and the admin portal does not yet provide a review screen for that workflow.
- The platform does not currently provide multi-factor authentication, and the portal does not set a Content Security Policy.
- Simultaneous refresh operations from one session may invalidate one another; this behaviour has not been load-tested.

If environment files or secrets have ever been committed or shared, rotate them before deployment.

## Contributing

1. Create a focused branch for each change.
2. Preserve backend API contracts and server-side authorization rules.
3. Add tests for permitted and rejected behaviour.
4. Run the relevant backend, frontend, and desktop checks before submitting a pull request.
5. Update environment examples and documentation when configuration changes.
6. Never include real candidate data, credentials, tokens, or private keys in commits or pull requests.

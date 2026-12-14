# PLV BlockGo

PLV BlockGo is a full-stack academic grades and identity system for Pamantasan ng Lungsod ng Valenzuela. It combines a React portal, ASP.NET Core/PostgreSQL services, Node.js and Hyperledger Fabric services, encrypted IPFS documents, Docker/Kubernetes infrastructure, and GitHub Actions quality gates.

The system separates mutable academic operations from immutable ledger evidence:

- **PostgreSQL** stores account, workflow, sectioning, audit, and application state.
- **Hyperledger Fabric** stores the authoritative grade ledger and transaction history.
- **CouchDB** provides Fabric state-rich queries.
- **IPFS** stores grading-sheet and supporting document artifacts.
- **PostgreSQL and CouchDB data remain replaceable; ledger entries and Fabric history are not edited in place.**

## System overview

```mermaid
flowchart LR
    U[Browser<br/>Student / Faculty / Department Admin / Registrar / System Admin]
    FE[React frontend]
    NG[Nginx reverse proxy]
    GW[ASP.NET API gateway<br/>port 5000]
    AUTH[.NET Auth and Account service]
    ACADEMIC[.NET Academic service]
    GRADE[.NET Grade service]
    OPS[.NET Operations service]
    RT[.NET Realtime service]
    PG[(PostgreSQL)]
    MW[Node.js middleware gateway<br/>port 4000]
    FAB[Fabric SDK / X.509 identities]
    CC[Go chaincode CCaaS]
    FABRIC[(Hyperledger Fabric ledger)]
    COUCH[(CouchDB)]
    IPFS[(IPFS)]
    OBS[Prometheus / Loki / Alloy / Grafana]

    U --> FE
    FE --> NG
    NG --> GW
    GW --> AUTH
    GW --> ACADEMIC
    GW --> GRADE
    GW --> OPS
    GW --> RT
    AUTH --> PG
    ACADEMIC --> PG
    GRADE --> PG
    OPS --> PG
    RT --> PG
    GW --> MW
    MW --> FAB
    FAB --> CC
    CC --> FABRIC
    FABRIC --> COUCH
    GRADE --> IPFS
    OPS --> OBS
```

In local Docker deployments, Nginx serves the frontend and routes `/api/*` traffic to the application services and middleware. In Kubernetes, the `network/k8s/deploy-k8s.sh` deployment script creates the same service boundaries as Deployments, StatefulSets, Services, ingress, storage, secrets, and observability resources.

## Repository components

| Component | Technology | Purpose |
|---|---|---|
| [`frontend/`](frontend/) | React 19, React Router, SignalR, Tailwind-style CSS | Portals, role routing, forms, reports, chat, themes, and session recovery |
| [`client-app/`](client-app/) | ASP.NET Core 8 C#, Entity Framework-style data access | API gateway and microservices for auth, academics, grades, operations, monitoring, and realtime chat |
| [`middleware/`](middleware/) | Node.js 20, Express 5, Fabric SDK 2.2.20 | Password crypto, JWT/auth integration, Fabric identities, chaincode gateway, uploads, and settings |
| [`chaincode/`](chaincode/) | Go, Hyperledger Fabric Chaincode API | Grade records, ABAC/OBAC authorization, state transitions, history, and finalized corrections |
| [`network/`](network/) | Docker Compose, Kubernetes, Bash, GKE, Fabric CA | Local and production deployment, crypto material, peers, orderers, IPFS, PostgreSQL, and TLS |
| [`tests/`](tests/) | React, Jest, Node test, Go test, .NET test/check projects, k6 | Unit, integration, route, sectioning, API, load, and security testing |
| [`.github/workflows/`](.github/workflows/) | GitHub Actions | Development CI, heavy API testing, security gates, staging promotion, load tests, and production deployment |
| [`monitoring/`](monitoring/) | Prometheus, Loki, Alloy, Grafana | Metrics, logs, dashboards, alerts, and runtime evidence |
| [`security/`](security/) | Python and Trivy policy scripts | Secret, dependency, and changed-IaC security policy |

### Runtime services

The ASP.NET application is deployed as a gateway plus independently deployable services:

- **API gateway**: preserves public `/api/*` and `/chatHub` contracts.
- **Auth/account**: login, waitlist, accounts, enrollment, sections, and faculty assignment.
- **Academic**: curriculums, subjects, academic periods, student/department records.
- **Grade**: grade submission, review, finalization, corrections, exports, and ledger records.
- **Operations**: support tickets, bulk operations, settings, backup, and lifecycle operations.
- **Realtime**: SignalR chat and notifications.

Node middleware services separate gateway, auth, identity, ledger, upload, and settings responsibilities:

- `middleware/src/services/api-gateway.js`
- `middleware/src/services/auth-service.js`
- `middleware/src/services/fabric-identity-service.js`
- `middleware/src/services/ledger-service.js`
- `middleware/src/services/grade-upload-service.js`
- `middleware/src/services/settings-service.js`

## User roles and portal functions

```mermaid
mindmap
  root((BlockGo))
    Student
      Login and profile
      Current subjects
      Semester and historical grades
      GWA and failed-subject summary
      Blockchain transactions
      PDF exports
    Faculty
      Assigned sections
      Encoding and grading
      Grade submission
      Grading-sheet upload
      Section return/response
      Curriculum view
    Department Admin
      Curriculum build and review
      Student sectioning
      Faculty loading
      Department grade review
      Grade approval and return
      Template review
    Registrar
      Waitlist and enrollment
      Staff and account management
      Section and faculty assignment
      Curriculum approval
      Grade release and finalization
      Ledger, transcript, and audit
    System Admin
      Registrar account management
      Monitoring and alerts
      Grafana access
      CouchDB browser
      Security-event resolution
      Data lifecycle operations
```

### Registration and account approval

```mermaid
sequenceDiagram
    actor Applicant
    participant UI as React
    participant CSharp as ASP.NET
    participant PG as PostgreSQL
    participant Node as Node middleware
    participant Fabric as Fabric CA

    Applicant->>UI: Submit registration request
    UI->>CSharp: POST /api/Auth/request
    CSharp->>Node: Hash password
    Node-->>CSharp: bcrypt hash
    CSharp->>PG: Store pending account
    Registrar->>UI: Approve account
    UI->>CSharp: PUT /api/Auth/requests/approve/{type}/{id}
    CSharp->>PG: Update approved status
    CSharp->>Node: Register identity
    Node->>Fabric: Enroll X.509 certificate
    Fabric-->>Node: Certificate and private key
    Node-->>CSharp: Identity created
```

### Student sectioning and enrollment

```mermaid
flowchart TD
    A[Registrar imports or creates students] --> B[Select program, year, and section]
    B --> C[Department chair reviews department candidates]
    C --> D{Meets section requirements?}
    D -->|Yes| E[Enroll student]
    D -->|No| F[Return to unassigned or irregular workflow]
    E --> G[Assign curriculum and subjects]
    G --> H[Publish section state]
    H --> I[Faculty can view assigned section]
```

### Grade lifecycle

```mermaid
stateDiagram-v2
    [*] --> Issued: Faculty submits a section
    Issued --> Returned: Chairperson or registrar returns it
    Returned --> Corrected: Faculty edits and resubmits
    Corrected --> DepartmentApproved: Chairperson approves
    Issued --> DepartmentApproved: Chairperson approves
    DepartmentApproved --> Finalized: Registrar finalizes
    Finalized --> Finalized: CorrectFinalizedGrade creates a new version
```

The chaincode requires valid Fabric MSP and role attributes. Department administrators are scoped to their department; faculty are scoped to both department and assigned sections; registrars and students have the reader paths defined by the chaincode.

| Chaincode function | Who may invoke it | Effect |
|---|---|---|
| `InitLedger` | Controlled network setup | Creates genesis ledger data |
| `IssueGrade` | Faculty | Creates or replaces an issued grade record and transaction evidence |
| `ReturnGrade` | Chairperson or registrar, according to chaincode policy | Sets a grade to `Returned` with a reason |
| `ApproveGrade` | Department admin | Moves an issued/corrected grade to `DepartmentApproved` |
| `FinalizeRecord` | Registrar | Finalizes one department-approved record |
| `FinalizeApprovedGrades` | Registrar | Finalizes an approved batch in one Fabric transaction, up to the enforced batch limit |
| `CorrectFinalizedGrade` | Authorized registrar/department role under policy | Creates a versioned corrected copy of a finalized grade |
| `GetAllGrades` | Authorized reader | Queries ledger records within the caller's scope |
| `GetGradeHistory` | Authorized reader | Returns history for a logical record |
| `GetStudentTransactions` | Student, registrar, or authorized ledger reader | Returns the caller-allowed student transaction list |

### Grade submission and finalization

```mermaid
sequenceDiagram
    actor Faculty
    participant UI as React
    participant CSharp as Grade service
    participant PG as PostgreSQL
    participant Node as Ledger middleware
    participant Chain as Go chaincode
    actor Chair as Department Admin
    actor Registrar

    Faculty->>UI: Enter or upload grades
    UI->>CSharp: POST /api/Grade/submit-section
    CSharp->>PG: Store submitted section and snapshot
    CSharp->>Node: Submit grade transaction
    Node->>Chain: IssueGrade
    Chain-->>Node: Transaction ID and result
    Node-->>CSharp: Ledger result
    Chair->>UI: Review section
    UI->>CSharp: POST /api/Grade/approve
    CSharp->>PG: Mark department approved
    CSharp->>Node: ApproveGrade
    Node->>Chain: ApproveGrade
    Registrar->>UI: Finalize approved section
    UI->>CSharp: POST /api/Grade/finalize
    CSharp->>Node: FinalizeApprovedGrades
    Node->>Chain: FinalizeApprovedGrades
    Chain-->>UI: Finalized, immutable transaction
```

After finalization, the registrar-facing ledger can link the record to IPFS evidence and export PDF reports. A finalized correction uses optimistic grade-version checks instead of overwriting ledger history.

### IPFS grading-sheet flow

```mermaid
flowchart LR
    FILE[Grading sheet or report] --> ENC[AES-encrypted by middleware]
    ENC --> STORE[Upload to IPFS]
    STORE --> CID[Encrypted content identifier]
    CID --> PG[Store CID and workflow metadata]
    CID --> LEDGER[Reference CID in ledger record]
    AUTH[Authorized viewer] --> VERIFY[JWT and role check]
    VERIFY --> FETCH[Retrieve CID]
    FETCH --> DEC[AES-decrypt]
    DEC --> PDF[PDF or document response]
```

### Monitoring, chat, and support

```mermaid
sequenceDiagram
    participant UI as React
    participant CSharp as Operations / Gateway
    participant RT as SignalR
    participant OBS as Prometheus/Loki/Grafana
    participant PG as PostgreSQL

    UI->>CSharp: Authenticate and open support or monitoring
    CSharp->>PG: Read ticket, audit, or account state
    UI->>RT: Open chat or subscribe to notifications
    RT-->>UI: Live message and status updates
    UI->>CSharp: Resolve security event or read dashboard
    CSharp->>OBS: Proxy Grafana session/dashboard traffic
    OBS-->>UI: Metrics, logs, and alert data
```

## API and request routing

Nginx/Nginx Shield is the external entry point. The ASP.NET gateway preserves existing `/api/*` routes, while the middleware owns Fabric and cryptographic operations.

| Route | Primary destination | Example responsibility |
|---|---|---|
| `/api/Auth/*` | ASP.NET API gateway/auth service | Registration, waitlist, login, profile, enrollment, assignments |
| `/api/Student/*` | ASP.NET grade/academic/auth services | Student profile, subjects, grades, transactions, curriculum progress |
| `/api/Grade/*` | ASP.NET grade service + Node ledger | Submission, approval, finalization, corrections, exports |
| `/api/Curriculums/*` | ASP.NET academic service | Program and subject workflows |
| `/api/Sectioning/*` | ASP.NET auth/academic services | Section batches and assignments |
| `/api/SystemMonitoring/*` | ASP.NET operations service | Health, logs, ledger, CouchDB, Grafana, security events |
| `/api/support-tickets/*` | ASP.NET operations service | Ticket creation, attachments, specialists, updates |
| `/chatHub` and `/api/chatHub` | ASP.NET realtime service | SignalR chat and notification transport |
| `/api/fabric/*`, `/api/crypto/*`, `/api/ledger/*` | Node middleware | X.509 identities, bcrypt/JWT utilities, Fabric transactions |

Application traffic is authenticated with JWT. Role and organizational scope are enforced both in the C# application and in Fabric chaincode attributes.

## Deployment topology

### Local Docker deployment

```mermaid
flowchart TB
    subgraph EDGE[Edge]
        NGINX[Nginx Shield]
    end
    subgraph APP[Application containers]
        FE[frontend]
        GW[API gateway]
        AUTH[auth/account]
        ACAD[academic]
        GRADES[grade]
        OPS[operations]
        RT[realtime]
        MW[middleware services]
    end
    subgraph DATA[Data and ledger]
        PG[(PostgreSQL)]
        COUCH[(CouchDB)]
        IPFS[(IPFS)]
        CA[Fabric CAs]
        PEERS[Peers and orderers]
    end
    NGINX --> FE
    NGINX --> GW
    GW --> AUTH
    GW --> ACAD
    GW --> GRADES
    GW --> OPS
    GW --> RT
    GW --> MW
    AUTH --> PG
    ACAD --> PG
    GRADES --> PG
    OPS --> PG
    MW --> CA
    MW --> PEERS
    PEERS --> COUCH
```

The main local startup script is `network/full_deploy.sh`. Inspect Docker Compose, environment, backup, and cleanup scripts before using them against real data.

```bash
cd network
chmod +x full_deploy.sh
./full_deploy.sh
```

The deployment generates or imports Fabric crypto material, builds images, starts infrastructure and application containers, and validates service startup. Stop and cleanup scripts in `network/` are data-destructive; review them before execution.

### Kubernetes and GKE

```mermaid
flowchart LR
    GH[GitHub Actions] -->|OIDC| GCP[Google Cloud]
    GCP --> AR[Artifact Registry]
    GCP --> GKE[GKE cluster]
    GKE --> APP[BlockGo Deployments]
    GKE --> DATA[PostgreSQL / CouchDB / IPFS / Fabric]
    GKE --> OBS[Prometheus / Loki / Alloy / Grafana]
    USER[Users] --> ING[Ingress and TLS]
    ING --> APP
```

Production deployment is handled by `Production Deployment` in `.github/workflows/production.yml` through `network/k8s/deploy-k8s.sh production`.

## Required configuration

Create `network/.env` from the repository's deployment examples or protected release configuration. Do not commit real credentials.

| Variable | Used for |
|---|---|
| `JWT_SECRET` | JWT signing and verification |
| `INTERNAL_API_KEY` | Protected cross-service requests |
| `POSTGRES_PASS` | PostgreSQL application credential |
| `POSTGRES_REPL_PASS` | PostgreSQL replication credential |
| `COUCHDB_PASS` | CouchDB credential |
| `BOOTSTRAP_REGISTRAR_PASS` | Initial registrar Fabric CA enrollment |
| `BOOTSTRAP_SYSTEM_ADMIN_PASS` | Initial system-administrator credential |
| `FABRIC_CA_*_PASS` | Registrar, faculty, and department CA enrollment |
| `IPFS_ENCRYPTION_KEY` | Encrypted IPFS artifact operations |
| `VAULT_PASSWORD` | Protected network/configuration vault operations |
| `SMTP_HOST`, `SMTP_USER`, `SMTP_PASS`, `EMAIL_FROM` | Password recovery email |
| `GCP_*`, `GKE_*`, `PRODUCTION_*` | GitHub Actions variables and GKE deployment configuration |

Additional production variables are validated by the deployment workflows and `network/k8s/deploy-k8s.sh`.

## Initial local setup

### Prerequisites

- Linux or WSL2
- Docker and Docker Compose
- Node.js 20 and npm 10+
- .NET 8 SDK
- Go version declared in `chaincode/go.mod`
- Optional: k6 for load testing

### Frontend

```bash
cd frontend
npm ci
npm start
```

### Middleware

```bash
cd middleware
npm ci
npm start
```

### ASP.NET application

```bash
cd client-app
dotnet restore
dotnet run
```

Use Docker/Kubernetes or the provided network scripts for the complete Fabric network. The standalone commands above do not create the peers, CAs, channels, CouchDB, or IPFS dependencies.

## Tests

Run the smallest relevant component tests during development:

```bash
# Frontend
cd frontend
npm ci
npm test -- --watchAll=false
npm run build

# Node middleware
cd middleware
npm ci
npm test

# Go chaincode
cd chaincode
go test -race -count=1 ./...

# ASP.NET and integration projects
cd client-app
dotnet restore
dotnet build
```

The repository also contains dedicated test projects under `tests/`, route and container checks in CI, and `tests/LoadTests/k6-grade-submission.js` for the manual k6 load-test workflow.

## GitHub Actions workflows

```mermaid
flowchart LR
    DEV[Develop-and-Integration] --> DEVCI[Develop-and-Integration CI]
    DEVCI -->|test promotion PR| FEATURE[feature/api-endpoints-Testing]
    FEATURE --> HEAVY[Heavy integration + DAST + security]
    HEAVY -->|test promotion PR| STAGING[Staging-and-Testing]
    STAGING --> STAGE[Staging Quality Gate]
    STAGE -->|test promotion PR| MAIN[main]
    MAIN --> PROD[Production deployment]
```

| Workflow | Trigger | Main responsibilities |
|---|---|---|
| [`Develop-and-Integration`](.github/workflows/Dev-Ci.yml) | Push/PR to `Develop-and-Integration`, manual, reusable call | Frontend lint/tests/build/audit; middleware tests/build/audit; Go vet/race tests; .NET build/check/audit; Docker and Kubernetes manifest checks; promotion gate |
| [`Feature / API Endpoint Heavy Tests`](.github/workflows/feature%20and%20api-endpoints-Testing.yml) | Push/PR/schedule/manual or reusable call on feature branch | PostgreSQL integration, route/container tests, full frontend/middleware/chaincode/.NET tests, image scans/SBOM, static security, Schemathesis/ZAP/Nuclei/API security, promotion gate |
| [`DevSecOps Security Gates`](.github/workflows/security.yml) | Push/PR/schedule/manual or reusable call | actionlint and secret/IaC change checks, dependency review, optional CodeQL, Trivy dependency/secrets/IaC/SBOM, GitHub code-scanning uploads |
| [`Staging Quality Gate`](.github/workflows/staging.yml) | Push/PR/manual on `Staging-and-Testing` | Runs the full feature heavy-test workflow, requires success, then promotes the tested SHA to a staging-to-main PR |
| [`Production Deployment`](.github/workflows/production.yml) | Push to `main`, protected manual dispatch | Revalidates the exact release SHA, authenticates to GCP with OIDC, validates GKE inputs, builds/deploys applications and observability, runs smoke checks, preserves failure diagnostics |
| [`Promote Passed Branch`](.github/workflows/promote.yml) | Reusable workflow call | Allows only the three explicit promotion paths, verifies the tested SHA is still the branch head, opens/queues/merges promotion PR safely |
| [`Load Testing - Blockchain Bottleneck`](.github/workflows/load-testing.yml) | Manual dispatch | Runs k6 against the production `/api/health` and synthetic grade submission flow, uploads a 14-day result summary |
| [`TDD Full-Stack CI`](.github/workflows/tdd-full-stack-testing-endpoints.yaml) | Repository configuration/manual | Legacy full-stack endpoint workflow; currently disabled manually and not a replacement for the active promotion chain |

The production workflow requires GitHub Actions variables/secrets for GCP, GKE, Artifact Registry, public host/TLS, and an encrypted runtime environment payload. Promotion requires `PROMOTION_TOKEN`.

### CI/CD graphical view

```mermaid
sequenceDiagram
    actor Developer
    participant Commit as Branch commit
    participant CI as GitHub Actions
    participant Tests as Test/security jobs
    participant PR as Promotion PR
    participant GKE as GKE production

    Developer->>Commit: Push or open PR
    Commit->>CI: Trigger branch workflow
    CI->>Tests: Build, test, scan, audit
    Tests-->>CI: Job evidence and status
    alt Checks pass
        CI->>PR: Verify exact SHA and create promotion PR
        PR->>CI: Merge only after required gates
    else Check fails
        CI-->>Developer: Block promotion and report diagnostics
    end
    Commit->>GKE: Main push revalidates and deploys
    GKE-->>Developer: Rollout and smoke-check results
```

## Data protection and operational notes

- Store encryption keys and database passwords outside source control.
- Use TLS and Cloudflare Full (strict) for production external traffic.
- Rotate credentials when the repository secret or IAM policy changes.
- Back up PostgreSQL and Fabric/IPFS state with separate recovery procedures.
- Do not run cleanup or reset scripts on a shared or production environment.
- Preserve grade correction history and ledger transaction IDs for auditability.
- Treat container logs, exports, and grading sheets as sensitive records.

## Troubleshooting

```bash
# Container status
docker compose ps

# Application logs
docker compose logs --tail=200 middleware client-app frontend

# PostgreSQL backup
cd network && ./backup_postgres.sh

# Kubernetes workloads
kubectl get deployments,statefulsets,pods -n plv-fabric

# Kubernetes application rollout
kubectl rollout status deployment/middleware-api -n plv-fabric --timeout=10m
kubectl rollout status deployment/dotnet-api-gateway -n plv-fabric --timeout=10m
kubectl rollout status deployment/frontend -n plv-fabric --timeout=10m

# Fabric chaincode container log
docker logs registrar-chaincode
```

For a security or deployment failure, inspect the workflow artifact named `repository-security-*`, the job log, Kubernetes events/pods, and `security-results/` evidence before retrying.

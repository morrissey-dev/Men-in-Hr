# Men in HR Connect

**A digital platform for the Men in HR mentorship initiative at JKUAT.**

Men in HR Connect brings the programme's public information and its developing coordination tools into one place. It is being built progressively: from a professional programme website into a secure platform for managing cohorts, sessions, attendance, learning resources and participant engagement.

- **Live website:** [men-in-hr-connect.netlify.app](https://men-in-hr-connect.netlify.app/)
- **Repository:** [morrissey-dev/Men-in-Hr](https://github.com/morrissey-dev/Men-in-Hr)
- **Application version:** `0.8.0`

---

## About the initiative

Men in HR is a cohort-based mentorship initiative for male Human Resource students at Jomo Kenyatta University of Agriculture and Technology (JKUAT). It is designed to strengthen participants' personal development, professional identity, career readiness, leadership and understanding of the HR profession.

The programme combines facilitated discussions, practical activities, peer learning and engagement with HR practitioners. The platform is intended to support the programme before, during and after each cohort.

## What the platform provides

The repository contains the public website and the developing private programme-management workflows.

### Public website

- Programme overview, objectives and curriculum.
- Cohort programme information, sessions and speaker details.
- Events, contact and participation information.
- Privacy information and a student application experience.
- Responsive layouts for desktop and mobile devices.

### Coordinator workspace

The codebase includes a private administration area with:

- Email one-time-code sign-in for pre-provisioned administrators.
- Role-aware coordinator and owner permissions.
- Application review and cohort administration.
- A facilitator desk for preparing programme sessions.
- Session planning and facilitator follow-up tools.

### Attendance and session management

The main branch includes the attendance workflow implementation:

- Import an approved cohort roster from a Google Forms CSV export.
- Create and manage programme sessions.
- Upload Google Meet attendance-tracker CSV reports.
- Preview records and suggest exact, normalised-name matches.
- Review duplicate, ambiguous and unmatched participants before confirming an import.
- View participant attendance history, cohort summaries and unmatched-row reports.
- Export attendance information to CSV.

**Attendance is not collected directly from Google Meet.** The coordinator downloads a report from the attendance-tracker extension and uploads it for review. Missing records are not automatically treated as absences.

### Session library and member access

The codebase also contains gated foundations for:

- Private session recording uploads and controlled sharing.
- Reviewed session notes and AI-assisted draft transcripts, summaries and action items.
- Invitation-based participant access.
- Individual certificate assignment and downloads.

The website does not join or record live Google Meet calls. Recordings must be created through the organiser's approved meeting workflow and uploaded separately.

## Current implementation and release status

The public website is published. The private management capabilities in the repository are **not automatically active in production**.

| Area | Repository status | Live-use requirement |
| --- | --- | --- |
| Public programme website | Available | Confirm current hosting and site configuration |
| Student applications | Implemented; closed by default | Approved privacy, retention, anti-abuse and intake configuration |
| Administrator workspace | Implemented; disabled by default | Approved administrator provisioning and secure Netlify/Supabase configuration |
| Attendance and session workflow | Included in `main` | Review and apply the new migrations in staging, then complete end-to-end verification |
| Recordings, certificates and member portal | Implemented behind feature gates | Staging verification, access-control checks and approved privacy/retention procedures |
| AI-assisted session processing | Configurable implementation; disabled by default | Approved provider, server-side credentials and data-processing approval |

The original application, administration and facilitator-cloud database migrations are separate from the newer session-library and attendance migrations. The newer migrations must be reviewed and tested in an isolated staging project before any production database change.

All feature switches in [`.env.example`](.env.example) default to `false`. A successful build or automated test run does not, by itself, mean a feature is ready for real participant data.

## Technology stack

| Layer | Technologies |
| --- | --- |
| Frontend | React 18, TypeScript, Vite |
| Routing and interface | React Router, Lucide React |
| Backend | Netlify Functions |
| Database | Supabase PostgreSQL |
| Authentication | Supabase Auth |
| Private file storage | Supabase Storage |
| Resumable uploads | TUS client |
| Application abuse protection | Cloudflare Turnstile |
| Testing | Vitest, Node.js test runner |
| Hosting | Netlify |
| Source control and CI | GitHub, GitHub Actions |

## Architecture at a glance

1. The React application serves the public website and authenticated coordinator/member interfaces.
2. Netlify Functions provide server-side API routes for protected operations.
3. Supabase stores programme and application data, authenticates approved users and stores private media.
4. Server-side functions verify access tokens and permissions before accessing protected data.
5. Feature flags and database policies keep unfinished or unapproved workflows closed.

Private Supabase credentials and AI-provider credentials must remain on the server. Browser-visible `VITE_*` variables must contain public configuration only.

## Run locally

### Prerequisites

- Node.js 22 LTS.
- npm.
- Git.

### Installation

```bash
git clone https://github.com/morrissey-dev/Men-in-Hr.git
cd Men-in-Hr
npm ci
```

### Start the frontend

```bash
npm run dev
```

Vite serves the frontend locally, normally at [http://localhost:5173](http://localhost:5173).

**Note:** `npm run dev` starts Vite only. It does not run Netlify Functions or provide a live Supabase backend. To test the `/api/*` routes locally, install the Netlify CLI and use:

```bash
netlify dev
```

Use synthetic test data only. Do not use real participant records in local development.

## Configuration

Start with [`.env.example`](.env.example) to understand the available configuration variables. The exact values depend on the environment and the features being tested.

- Keep populated `.env` files out of Git.
- Store `SUPABASE_SECRET_KEY`, Turnstile secrets and AI-provider keys in server-side environment settings only.
- Never place a Supabase secret or AI key in a `VITE_*` variable.
- Keep application, administrator, attendance, media, member and AI feature flags disabled until the relevant approvals and staging checks are complete.
- Use a separate Supabase staging project for migration and integration testing.

See the [administrator setup guide](docs/admin-setup.md), [session library operator guide](docs/session-library-setup.md) and [deployment runbook](docs/deployment-runbook.md) for operational details.

## Database migrations

Database migrations are maintained in [`supabase/migrations/`](supabase/migrations/).

Before applying a migration:

1. Read the complete SQL and identify the tables, policies, grants, functions and constraints it changes.
2. Apply it to an isolated staging project first.
3. Verify row-level security (RLS) and confirm that unauthorised roles cannot read or modify private records.
4. Run the application integration tests with synthetic data.
5. Obtain explicit approval before changing the production database.

Do not run pending migrations against production merely to make a feature appear in the dashboard.

## Quality checks

Run the following commands before submitting a change:

```bash
npm run verify:release
npm run test:core
npm test
npm run build
```

| Command | Purpose |
| --- | --- |
| `npm run verify:release` | Checks release defaults, security-sensitive configuration and required project files |
| `npm run test:core` | Runs backend and workflow tests with Node's test runner |
| `npm test` | Runs frontend unit tests with Vitest |
| `npm run build` | Type-checks and builds the production frontend |

GitHub Actions runs the repository's automated verification workflow on supported pushes and pull requests. Passing CI does not replace staging, security, privacy or live integration testing.

## Project structure

```text
Men-in-Hr/
├── .github/workflows/     # GitHub Actions CI
├── docs/                  # Setup guides, design notes and runbooks
├── netlify/
│   ├── functions/         # Serverless API endpoints
│   └── lib/               # Server-side application logic
├── public/                # Static public assets
├── scripts/               # Release and staging verification scripts
├── src/
│   ├── components/        # Shared React components
│   ├── data/              # Programme content and curriculum
│   ├── lib/               # Frontend helpers and API clients
│   ├── pages/              # Public, admin and member pages
│   └── styles/             # Application styles
├── supabase/
│   └── migrations/        # PostgreSQL schema and security migrations
├── tests/                 # Automated tests
├── .env.example           # Safe configuration template
├── netlify.toml           # Netlify build and routing configuration
├── package.json
└── README.md
```

## Documentation

| Document | What it covers |
| --- | --- |
| [Attendance management design](docs/attendance-management-design.md) | Attendance data model, CSV workflow, matching and review rules |
| [Administrator setup](docs/admin-setup.md) | Admin authentication, roles and environment configuration |
| [Session library setup](docs/session-library-setup.md) | Attendance, private recordings, member access and AI workflow gates |
| [Deployment runbook](docs/deployment-runbook.md) | Build, deployment and verification procedures |
| [Go-live checklist](docs/go-live-checklist.md) | Approvals and checks required before enabling live intake |
| [Facilitation desk](docs/facilitation-desk.md) | Facilitator planning tools |
| [Session management](docs/session-management.md) | Session follow-up and facilitator workflow |

## Development workflow

Use a separate branch for each focused change. Suggested branch prefixes:

- `feat/` — new functionality.
- `fix/` — bug fixes.
- `docs/` — documentation changes.
- `chore/` — maintenance and tooling.

Before opening a pull request:

1. Sync with `main`.
2. Keep the change focused and explain why it is needed.
3. Run the quality checks listed above.
4. Update relevant documentation and tests.
5. Open a pull request for review.

Do not commit real participant data, meeting recordings, transcripts, certificates, credentials or populated environment files.

## Privacy and security

This platform may process student and programme information. Development and operation must follow the data-handling requirements approved by the responsible JKUAT HRSA authority.

- Collect and retain only information required for the programme.
- Restrict private records to authorised users.
- Enforce access on the server and through database policies; hiding a frontend page is not authorisation.
- Obtain the required approval before recording, uploading or processing meeting media.
- Keep AI processing disabled until the provider and data-processing arrangements are approved.
- Use synthetic records in tests and examples.

The go-live checklist and operator guides describe the current release gates. They do not replace institutional approval or a review of applicable data-protection obligations.

## Roadmap

- [x] Public programme website.
- [x] Student application workflow with closed-by-default intake.
- [x] Role-protected administrator foundations.
- [x] Facilitator planning and session-management tools.
- [x] Attendance CSV workflow and reporting implementation.
- [x] Private session-library and invitation-based member workflow foundations.
- [ ] Review and test the newer database migrations in staging.
- [ ] Complete end-to-end verification of attendance, media and member workflows.
- [ ] Resolve and verify production administrator configuration.
- [ ] Complete the required privacy, retention and operational approvals before enabling gated features.

## Project ownership

Men in HR Connect is maintained in the [`morrissey-dev/Men-in-Hr`](https://github.com/morrissey-dev/Men-in-Hr) repository to support the Men in HR mentorship initiative at JKUAT HRSA.

For programme information, use the [public website](https://men-in-hr-connect.netlify.app/).

## Licence

No licence file is currently included in this repository. Do not assume that public visibility grants permission to reuse, modify or redistribute the code. Contact the repository owner before doing so.

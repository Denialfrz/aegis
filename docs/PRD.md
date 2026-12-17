# AEGIS --- Product Requirements Document

> **Working title:** AEGIS\
> **Tagline:** Your life, under control.\
> **Document version:** 1.0\
> **Status:** Draft --- baseline for incremental development\
> **Product type:** Self-hosted personal management system\
> **Primary delivery:** Responsive web application / PWA

------------------------------------------------------------------------

## 1. Product overview

AEGIS is a private, self-hosted personal management system intended to
help one person organize everyday work and personal information in one
place. It begins with productivity workflows and is designed so that
knowledge management, personal finance, and personal insights can be
added as separate modules over time.

AEGIS is not intended to be generated as a complete application in one
pass. It will be developed incrementally, with each milestone producing
a working, testable, documented result that can be reviewed and tracked
through GitHub Issues, branches, commits, and Pull Requests.

### 1.1 Product vision

Provide a reliable personal digital workspace that gives the user a
clear overview of commitments, projects, and priorities while keeping
control of their data through self-hosting.

### 1.2 Product principles

1.  **Clarity over complexity** --- the interface should make the next
    useful action obvious.
2.  **Functionality over feature count** --- every visible control must
    work.
3.  **Privacy and ownership by default** --- core functionality must not
    depend on third-party cloud services.
4.  **Incremental delivery** --- each milestone must leave the project
    in a usable and verifiable state.
5.  **Modular architecture** --- modules should have clear boundaries
    without prematurely splitting into microservices.
6.  **Maintainability** --- code should be understandable, tested, and
    documented, not merely generated quickly.

------------------------------------------------------------------------

## 2. Goals and non-goals

### 2.1 Initial goals

The first release (MVP) must allow the user to:

-   Register or sign in to a personal account.
-   Create, view, update, archive, and delete projects.
-   Create, view, update, complete, reopen, and delete tasks.
-   Associate tasks with projects.
-   Set task priority, status, and due date.
-   View tasks in a Kanban board.
-   View dated tasks in a calendar.
-   See a useful dashboard containing current tasks, upcoming deadlines,
    and project progress.
-   Use the application on desktop and mobile screen sizes.
-   Keep data persistent in a self-hosted database.
-   Back up and restore application data using a documented process.

### 2.2 Longer-term direction

After the MVP is stable, AEGIS may grow to include:

-   Knowledge and notes management.
-   Personal finance tracking.
-   Personal insights and activity summaries.
-   Notifications and reminders.
-   Optional integrations and automation.

These are future modules, not MVP commitments.

### 2.3 Non-goals for the MVP

Do not implement these unless a later approved requirement explicitly
adds them:

-   Full accounting or tax software.
-   Bank account integrations or payment processing.
-   Team collaboration, chat, or enterprise permissions.
-   AI chatbot or AI-generated recommendations.
-   Complex workflow automation.
-   Subscription billing or multi-tenant SaaS infrastructure.
-   Native iOS or Android applications.
-   Microservices architecture.

------------------------------------------------------------------------

## 3. Target user and access model

### 3.1 Initial user

The initial deployment is primarily for one personal user.

### 3.2 Data ownership

Every user-owned record must be associated with an owner identifier.
Authorization checks must ensure that a user can only access their own
records. The initial UI may support one account, but the data model must
not rely on globally shared user data.

Do not build complex organization, role, or team features for the MVP.

------------------------------------------------------------------------

## 4. Scope and release strategy

Development is divided into milestones. Each milestone must be tracked
independently in GitHub.

  -----------------------------------------------------------------------
  Milestone               Outcome                 Exit condition
  ----------------------- ----------------------- -----------------------
  M0 --- Project          Repository,             Project can be cloned,
  foundation              documentation, local    configured, and started
                          development setup       using documented steps

  M1 --- Application      Frontend shell, backend Frontend and API run
  foundation              health endpoint,        locally; database
                          database connection,    connectivity is
                          migrations              verified

  M2 --- Authentication   Registration, login,    Authentication works
                          logout, current-user    and protected routes
                          endpoint                reject unauthenticated
                                                  requests

  M3 --- Projects         Project CRUD, archive,  User can manage
                          ownership checks        projects and data
                                                  persists after restart

  M4 --- Tasks            Task CRUD, status,      User can manage tasks
                          priority, due date,     and filter them
                          project association     

  M5 --- Productivity     Dashboard, Kanban,      Views display real
  views                   calendar                persisted data and
                                                  actions update the
                                                  backend

  M6 --- Hardening and    Security review, tests, MVP acceptance criteria
  release                 responsive polish,      pass and deployment is
                          backup/restore,         documented
                          deployment              
  -----------------------------------------------------------------------

Milestones may be split into smaller GitHub Issues. Do not start the
next milestone merely because code has been generated; complete the
current milestone's exit conditions first.

------------------------------------------------------------------------

## 5. Functional requirements

Priority definitions:

-   **P0:** Required for MVP.
-   **P1:** Important, but may follow the core workflow.
-   **P2:** Future enhancement.

### 5.1 Authentication

  -----------------------------------------------------------------------
  ID                      Priority                Requirement
  ----------------------- ----------------------- -----------------------
  AUTH-01                 P0                      A user can register an
                                                  account.

  AUTH-02                 P0                      A user can sign in with
                                                  valid credentials.

  AUTH-03                 P0                      A user can sign out.

  AUTH-04                 P0                      The API can return the
                                                  currently authenticated
                                                  user.

  AUTH-05                 P0                      Passwords are stored
                                                  using a modern password
                                                  hashing algorithm such
                                                  as Argon2id.

  AUTH-06                 P0                      Protected API routes
                                                  reject unauthenticated
                                                  requests.

  AUTH-07                 P0                      Users cannot read or
                                                  modify another user's
                                                  data.

  AUTH-08                 P1                      Login attempts are
                                                  rate-limited.

  AUTH-09                 P1                      Sessions can be revoked
                                                  and expire according to
                                                  documented policy.
  -----------------------------------------------------------------------

Use secure, HTTP-only cookies for browser sessions where appropriate.
Define CSRF protection based on the chosen cookie and request
architecture. Never store plaintext passwords or session secrets in the
repository.

### 5.2 Projects

  -----------------------------------------------------------------------
  ID                      Priority                Requirement
  ----------------------- ----------------------- -----------------------
  PROJ-01                 P0                      A user can create a
                                                  project with a name.

  PROJ-02                 P0                      A user can view their
                                                  projects.

  PROJ-03                 P0                      A user can update a
                                                  project's name,
                                                  description, status,
                                                  and optional deadline.

  PROJ-04                 P0                      A user can archive and
                                                  unarchive a project.

  PROJ-05                 P0                      A user can delete a
                                                  project with an
                                                  explicit confirmation
                                                  in the UI.

  PROJ-06                 P0                      A project displays its
                                                  related tasks and
                                                  progress.

  PROJ-07                 P0                      Project access is
                                                  restricted to its
                                                  owner.
  -----------------------------------------------------------------------

Deletion behavior for a project with existing tasks must be explicitly
decided and documented before implementation. The recommended MVP
behavior is to prevent accidental task loss and ask the user to confirm
the chosen outcome.

### 5.3 Tasks

  -----------------------------------------------------------------------
  ID                      Priority                Requirement
  ----------------------- ----------------------- -----------------------
  TASK-01                 P0                      A user can create a
                                                  task with a title.

  TASK-02                 P0                      A user can view their
                                                  tasks.

  TASK-03                 P0                      A user can update a
                                                  task's title and
                                                  description.

  TASK-04                 P0                      A task can have a
                                                  status: Todo, In
                                                  Progress, or Done.

  TASK-05                 P0                      A task can have a
                                                  priority: Low, Medium,
                                                  or High.

  TASK-06                 P0                      A task can have an
                                                  optional due date.

  TASK-07                 P0                      A task can optionally
                                                  belong to one project.

  TASK-08                 P0                      A user can mark a task
                                                  as complete and reopen
                                                  it.

  TASK-09                 P0                      A user can delete a
                                                  task with confirmation.

  TASK-10                 P1                      Tasks can be filtered
                                                  by status, priority,
                                                  project, and due date.

  TASK-11                 P1                      Tasks can be searched
                                                  by title.

  TASK-12                 P1                      Task ordering is stable
                                                  and persisted where the
                                                  UI allows manual
                                                  ordering.
  -----------------------------------------------------------------------

The API and database must prevent a task from being linked to a project
owned by another user.

### 5.4 Dashboard

  -----------------------------------------------------------------------
  ID                      Priority                Requirement
  ----------------------- ----------------------- -----------------------
  DASH-01                 P0                      Display a summary of
                                                  tasks due today or
                                                  overdue.

  DASH-02                 P0                      Display upcoming
                                                  deadlines.

  DASH-03                 P0                      Display active projects
                                                  and their progress.

  DASH-04                 P1                      Display recently
                                                  completed tasks.

  DASH-05                 P1                      Provide useful
                                                  navigation to the
                                                  underlying task or
                                                  project.
  -----------------------------------------------------------------------

Dashboard figures must be calculated from persisted application data. Do
not ship placeholder metrics or hardcoded sample statistics as if they
were real.

### 5.5 Kanban board

  -----------------------------------------------------------------------
  ID                      Priority                Requirement
  ----------------------- ----------------------- -----------------------
  KAN-01                  P0                      Display task columns
                                                  for Todo, In Progress,
                                                  and Done.

  KAN-02                  P0                      Display the user's
                                                  tasks in the correct
                                                  status column.

  KAN-03                  P0                      Allow a task's status
                                                  to be changed from the
                                                  board.

  KAN-04                  P0                      Persist status changes
                                                  through the API.

  KAN-05                  P1                      Support drag-and-drop
                                                  with
                                                  keyboard-accessible
                                                  alternatives.

  KAN-06                  P1                      Preserve manual
                                                  ordering if ordering is
                                                  implemented.
  -----------------------------------------------------------------------

### 5.6 Calendar

  ID       Priority   Requirement
  -------- ---------- -------------------------------------------------------
  CAL-01   P0         Display a monthly calendar.
  CAL-02   P0         Allow navigation between months.
  CAL-03   P0         Display tasks with due dates on the appropriate date.
  CAL-04   P0         Allow a user to open a task from the calendar.
  CAL-05   P1         Provide a clear indication of overdue tasks.

Define and test timezone behavior. Store timestamps in UTC where
applicable and handle date-only due dates consistently so that a task
does not shift to an unintended calendar day.

### 5.7 Settings

  ID       Priority   Requirement
  -------- ---------- ----------------------------------------------------
  SET-01   P1         A user can view and update basic profile settings.
  SET-02   P1         A user can choose a theme preference.
  SET-03   P1         A user can configure their timezone.

------------------------------------------------------------------------

## 6. Non-functional requirements

### 6.1 Security

-   Hash passwords with Argon2id or an equivalent modern password
    hashing implementation.
-   Use parameterized database queries.
-   Validate all untrusted input on the server.
-   Enforce authentication and ownership checks on every user-owned
    resource.
-   Use secure cookie settings in production.
-   Use HTTPS in remote deployments.
-   Avoid exposing secrets in logs, error responses, Git history, or
    client bundles.
-   Apply sensible request size limits and rate limits to sensitive
    endpoints.
-   Use explicit, reviewed database migrations.
-   Do not claim a security control is implemented until it has been
    verified.

### 6.2 Performance

-   Normal API operations should feel responsive under the expected
    single-user workload.
-   Use pagination for potentially large collections.
-   Add indexes for common filters and ownership lookups.
-   Avoid unnecessary database queries and frontend rerenders.
-   Treat sub-300 ms for common API requests as a target under normal
    local deployment conditions, not a universal guarantee.

### 6.3 Reliability and data integrity

-   Persist application data in PostgreSQL.
-   Include database health checks.
-   Document backup and restore procedures.
-   Ensure failed requests return consistent errors.
-   Avoid destructive migrations without an explicit review and backup
    plan.
-   Test important data relationships and deletion behavior.

### 6.4 Accessibility and usability

-   Support keyboard navigation for core workflows.
-   Use clear labels and accessible form errors.
-   Provide loading, empty, success, and error states.
-   Confirm destructive actions.
-   Ensure usable layouts on narrow mobile screens and desktop screens.
-   Do not use color alone to communicate task status or priority.

### 6.5 Privacy

-   Core functionality must work without external analytics or AI
    services.
-   Do not collect telemetry by default.
-   Keep personal data within the self-hosted deployment.
-   Document any future external integration and what data it sends.

------------------------------------------------------------------------

## 7. Technical architecture

### 7.1 Architecture style

Use a **modular monolith**. The backend is one deployable API with clear
internal module boundaries. Do not introduce microservices for the MVP.

### 7.2 Proposed stack

  Layer                   Technology
  ----------------------- ---------------------------------
  Frontend                React + TypeScript + Vite
  Styling                 Tailwind CSS
  Routing                 React Router
  Server state            TanStack Query
  Local UI state          Zustand only where needed
  Forms and validation    React Hook Form + Zod
  Backend                 Go
  HTTP router             Chi
  Database                PostgreSQL
  Database access         pgx + SQLC
  Password hashing        Argon2id
  Local orchestration     Docker Compose
  Reverse proxy / HTTPS   Caddy or Nginx
  API style               REST, versioned under `/api/v1`
  Delivery                Responsive web app / PWA

Treat this as the approved starting stack. Any proposed replacement must
include a concrete reason, trade-offs, and an explicit approval before
implementation.

### 7.3 High-level architecture

``` text
Browser / PWA
     |
     v
Frontend (React + TypeScript)
     |
     | HTTPS / JSON REST API
     v
Backend API (Go + Chi)
     |
     +-- Identity / Authentication
     +-- Users / Settings
     +-- Productivity
     |     +-- Tasks
     |     +-- Projects
     |     +-- Labels (later)
     +-- Dashboard
     +-- Calendar
     |
     v
PostgreSQL
```

### 7.4 Suggested repository structure

``` text
aegis/
├── frontend/
│   ├── src/
│   │   ├── app/
│   │   ├── components/
│   │   │   ├── ui/
│   │   │   ├── layout/
│   │   │   └── shared/
│   │   ├── features/
│   │   │   ├── auth/
│   │   │   ├── dashboard/
│   │   │   ├── tasks/
│   │   │   ├── projects/
│   │   │   ├── calendar/
│   │   │   └── settings/
│   │   ├── lib/
│   │   ├── services/
│   │   ├── stores/
│   │   └── types/
│   └── ...
├── backend/
│   ├── cmd/
│   │   └── api/
│   ├── internal/
│   │   ├── platform/
│   │   ├── identity/
│   │   ├── users/
│   │   ├── productivity/
│   │   │   ├── tasks/
│   │   │   └── projects/
│   │   ├── dashboard/
│   │   └── calendar/
│   ├── db/
│   │   ├── migrations/
│   │   └── queries/
│   └── ...
├── docs/
├── .github/
│   ├── ISSUE_TEMPLATE/
│   └── workflows/
├── docker-compose.yml
├── .env.example
├── .gitignore
├── AI_RULES.md
└── README.md
```

This is a proposed structure, not a requirement to create every
directory empty on day one. Add folders when the corresponding milestone
needs them.

------------------------------------------------------------------------

## 8. Data model --- initial proposal

Use UUID primary keys and explicit foreign keys. Use `TIMESTAMPTZ` for
timestamps and store timestamps in UTC.

### 8.1 Initial tables

-   `users` --- account identity and password hash.
-   `user_settings` --- timezone, theme, and user preferences.
-   `sessions` --- session identifiers, expiry, and revocation metadata.
-   `projects` --- owner, name, description, status, deadline, archive
    metadata.
-   `tasks` --- owner, optional project, title, description, status,
    priority, due date, ordering metadata.
-   `labels` --- owner-scoped task labels, if included in a later task
    milestone.
-   `task_labels` --- many-to-many association, if labels are
    implemented.
-   `notifications` --- future module; do not build until specified.

### 8.2 Data integrity rules

-   Every user-owned table must include an ownership path that can be
    validated.
-   A task's `user_id` and `project_id` relationship must prevent
    cross-user associations.
-   Add indexes for `user_id`, common status filters, due dates, and
    foreign keys as appropriate.
-   Define `ON DELETE` behavior intentionally for every relationship.
-   Avoid storing derived values if they can be reliably calculated; if
    caching is later necessary, define invalidation rules.

### 8.3 Decisions required before implementation

Record decisions in `docs/DECISIONS.md` before coding the relevant
behavior:

1.  What happens to tasks when their project is deleted?
2.  Are due dates date-only values or timestamps?
3.  What is the session lifetime and revocation policy?
4.  Is registration open, invitation-only, or disabled after initial
    setup?
5.  What is the initial deployment's account recovery strategy?

------------------------------------------------------------------------

## 9. API requirements

Base path: `/api/v1`

### 9.1 Authentication

-   `POST /auth/register`
-   `POST /auth/login`
-   `POST /auth/logout`
-   `GET /auth/me`

### 9.2 Tasks

-   `GET /tasks`
-   `POST /tasks`
-   `GET /tasks/{id}`
-   `PATCH /tasks/{id}`
-   `DELETE /tasks/{id}`
-   `POST /tasks/{id}/complete`
-   `POST /tasks/{id}/reopen`

### 9.3 Projects

-   `GET /projects`
-   `POST /projects`
-   `GET /projects/{id}`
-   `PATCH /projects/{id}`
-   `DELETE /projects/{id}`
-   `POST /projects/{id}/archive`
-   `POST /projects/{id}/unarchive`

### 9.4 Dashboard and calendar

-   `GET /dashboard/summary`
-   `GET /dashboard/upcoming`
-   `GET /dashboard/recent`
-   `GET /calendar/events?from=...&to=...`

### 9.5 Settings

-   `GET /settings`
-   `PATCH /settings`

### 9.6 API conventions

-   Use JSON request and response bodies.
-   Validate request payloads and query parameters.
-   Return consistent error structures with appropriate HTTP status
    codes.
-   Apply pagination to collection endpoints.
-   Enforce ownership checks at the backend, not only in the UI.
-   Document request and response schemas in OpenAPI before or alongside
    implementation.
-   Do not expose internal stack traces or sensitive database details to
    clients.

------------------------------------------------------------------------

## 10. UX and visual direction

### 10.1 Design intent

-   Minimal, calm, and information-dense without feeling crowded.
-   Neutral base palette with restrained accent colors.
-   Clear typography and spacing.
-   Consistent design tokens for color, spacing, radii, and typography.
-   Responsive navigation suitable for desktop and mobile.
-   Dark and light themes may be added as a staged enhancement.

### 10.2 Core application areas

-   Dashboard
-   Tasks
-   Projects
-   Kanban
-   Calendar
-   Settings

### 10.3 Interaction requirements

-   Every visible button and menu item must have a working action.
-   Forms must validate input and explain errors.
-   Destructive actions require confirmation.
-   Data-changing actions must show pending and success/error feedback.
-   Empty states should explain what the user can do next.
-   Never display fake metrics or fake activity as real user data.

------------------------------------------------------------------------

## 11. GitHub development workflow

GitHub is the project tracking and review system, not merely a place to
upload the finished source code.

### 11.1 Repository

Recommended repository name: `aegis` (working title; verify naming
conflicts before public launch).

Recommended initial visibility: Private while the project contains
unfinished work or sensitive configuration. It can be made public after
a secrets and documentation review.

### 11.2 Work tracking

Use:

-   **Milestones** for M0--M6.
-   **Issues** for individual requirements, bugs, and technical tasks.
-   **Labels** such as `frontend`, `backend`, `database`,
    `documentation`, `security`, `bug`, `enhancement`, and `blocked`.
-   **Pull Requests** for reviewing changes before merging.
-   **GitHub Actions** for automated checks.

Every implementation task should have an Issue with: - Problem /
purpose. - Scope. - Acceptance criteria. - Out-of-scope notes. -
Dependencies. - Test plan.

### 11.3 Branching and commits

Use `main` as the stable branch. Create a short-lived branch for each
Issue, for example:

-   `docs/initial-project-setup`
-   `feat/backend-health-endpoint`
-   `feat/user-registration`
-   `fix/task-date-timezone`

Use clear commit messages, preferably Conventional Commits:

-   `feat: add project creation endpoint`
-   `fix: validate task ownership`
-   `docs: define task deletion behavior`
-   `test: cover project access isolation`
-   `chore: configure frontend linting`

Do not commit directly to `main` for normal feature work.

### 11.4 Pull Request requirements

A PR should: - Link the GitHub Issue. - Explain what changed and why. -
List tests and checks actually run. - Mention migrations and
configuration changes. - Include screenshots for material UI changes. -
State known limitations. - Be small enough to review.

Do not merge a PR with failing required checks or unresolved critical
review comments.

------------------------------------------------------------------------

## 12. Testing and quality gates

### 12.1 Backend

-   Unit tests for business rules.
-   Integration tests for database operations.
-   API tests for request validation and response behavior.
-   Authentication and authorization tests.
-   Cross-user access isolation tests.
-   Migration tests where practical.

### 12.2 Frontend

-   Component tests for important UI behavior.
-   Form validation tests.
-   API state tests for loading, empty, success, and error states.
-   Navigation and responsive checks.
-   Accessibility checks for core workflows.

### 12.3 End-to-end MVP flow

The MVP must pass this basic flow:

1.  Start the application using documented local instructions.
2.  Register or sign in.
3.  Create a project.
4.  Create a task and associate it with that project.
5.  Change the task status from the Kanban board.
6.  Set a due date and verify it appears on the calendar.
7.  Complete the task.
8.  Verify dashboard and project progress reflect the change.
9.  Sign out and verify protected pages are no longer accessible.
10. Restart the application and verify data persists.

### 12.4 Definition of Done

A GitHub Issue is Done only when:

-   Its acceptance criteria are met.
-   The implementation matches the agreed architecture.
-   Relevant tests are added or updated.
-   Required checks pass.
-   No placeholder behavior is presented as completed functionality.
-   Documentation is updated where needed.
-   The PR has been reviewed and merged.
-   Known limitations are recorded.

A milestone is Done only when all of its required Issues are closed and
its exit condition is verified.

------------------------------------------------------------------------

## 13. Deployment and operations

### 13.1 Development environment

Develop locally first. Use Docker Compose for repeatable local
dependencies and application services. Do not expose an unfinished
development server publicly.

### 13.2 Self-hosted deployment

The intended deployment consists of:

-   Frontend static assets or frontend service.
-   Go API service.
-   PostgreSQL database.
-   Reverse proxy for routing and HTTPS.
-   Persistent database volume.
-   Health checks.
-   Environment-based configuration.

### 13.3 Operational requirements

-   Keep `.env` and production secrets out of Git.
-   Commit only `.env.example` with safe placeholder values.
-   Document setup, update, backup, and restore commands.
-   Test restore procedures, not only backup creation.
-   Use HTTPS for remote access.
-   Restrict database exposure to the internal Docker network.
-   Do not make remote access or public deployment a blocker for early
    local milestones.

------------------------------------------------------------------------

## 14. Risks and mitigations

  -----------------------------------------------------------------------
  Risk                                Mitigation
  ----------------------------------- -----------------------------------
  AI-generated code becomes           Use this PRD, `AI_RULES.md`,
  inconsistent                        Issues, small PRs, and review gates

  Scope expands too early             Keep future modules out of MVP and
                                      require explicit scope approval

  Generated code is not understood    Ask for explanations, inspect
                                      diffs, and implement one vertical
                                      slice at a time

  Security is assumed rather than     Add authorization tests and review
  tested                              session, cookie, and secret
                                      handling

  Database changes break existing     Use migrations, backups, and
  data                                explicit migration review

  UI looks complete but actions are   Verify every control against real
  fake                                API behavior

  Self-hosting adds deployment        Develop locally first; deploy only
  complexity                          after local quality gates pass
  -----------------------------------------------------------------------

------------------------------------------------------------------------

## 15. Open decisions

These must be resolved when their milestone is approaching, not all at
once:

-   Final product name and branding.
-   Public or private GitHub repository.
-   License choice, if the repository becomes public.
-   Registration policy for the self-hosted instance.
-   Project deletion behavior when tasks exist.
-   Date-only versus timestamp due-date semantics.
-   Session lifetime and account recovery.
-   Final reverse proxy choice.
-   Remote access method and domain configuration.

Do not add a license simply because a public repository is created.
Public visibility alone does not grant others permission to reuse the
code.

------------------------------------------------------------------------

## 16. MVP release acceptance

AEGIS MVP is ready for release when:

-   [ ] The app can be started from a clean checkout using documented
    instructions.
-   [ ] Authentication and protected routes work.
-   [ ] Project management works with persistent data.
-   [ ] Task management works with persistent data.
-   [ ] Task ownership and project ownership are enforced by the
    backend.
-   [ ] Dashboard values come from real data.
-   [ ] Kanban status changes persist.
-   [ ] Calendar dates display correctly for the configured timezone.
-   [ ] Core workflows are usable on desktop and mobile.
-   [ ] Required tests and build checks pass.
-   [ ] Backup and restore have been tested.
-   [ ] Production secrets are not present in the repository.
-   [ ] Deployment and operational instructions are documented.

------------------------------------------------------------------------

## 17. Change control

This PRD is the baseline. If implementation reveals a necessary change:

1.  Explain the problem and evidence.
2.  Describe the proposed change and alternatives.
3.  Identify affected requirements, architecture, data, and milestones.
4.  Update this PRD or an architecture decision record.
5.  Obtain explicit approval before implementing material scope or
    architecture changes.

The AI coding assistant must not silently rewrite requirements or expand
the MVP.
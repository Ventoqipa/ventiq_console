# Ventiq Console

Ventiq Console is the internal web control plane of the Ventiq advertising platform. It is used only by Ventoqipa staff (`SUPER_ADMIN`) to onboard customers and administer their accounts.

The customer-facing application is the separate **Ventiq Dashboard**. Both frontends consume the same **Ventiq API**. The Console must not grow into the Dashboard.

## Products

```mermaid
flowchart LR
  VA[Ventoqipa SUPER_ADMIN] --> Console[Ventiq Console]
  Console -->|onboarding and administration| API[Ventiq API]
  API --> DB[(PostgreSQL)]
  Dashboard[Ventiq Dashboard] --> API
  SDK[Ventiq SDK] --> API
```

| Product          | Who uses it           | This repository |
| ---------------- | --------------------- | --------------- |
| Ventiq Console   | Ventoqipa staff       | Yes             |
| Ventiq Dashboard | Customer admins       | No              |
| Ventiq API       | Console, Dashboard, SDK | No            |
| Ventiq SDK       | Customer applications | No              |

## Current scope

- Internal sign-in for `SUPER_ADMIN` users.
- Customers: list with search and status filter, create (a new customer starts in `PENDING` status), detail page, activate, suspend and delete (deleting a customer also deletes its users and projects).
- Tenant administrator: each customer has one `CLIENT_ADMIN`. It is created from the customer detail page (**Assign Client Admin**: full name, email, password of at least 12 characters, with a password generator) and can be suspended or deleted.
- Suspending a customer also suspends its administrator and its projects. Activating the customer restores them.
- Projects (global): list across customers with search, customer and status filters, and delete (a project must be suspended before it can be deleted).
- Overview: shows **sample data** (figures and chart are placeholders, not real earnings).

Clean Architecture is kept: dependencies point inward (Presentation and Infrastructure → Application → Domain).

```mermaid
flowchart LR
  P[Presentation] --> A[Application]
  I[Infrastructure] --> A
  A --> D[Domain]
  I -. implements .-> Ports[Application Ports]
  A --> Ports
```

## Known limitations

- The Overview figures are sample data. There are no real earnings yet; the Console does not use the AdMob connection or the stored reports that the API already exposes.
- Only Google AdMob is supported by the platform.
- No customer-facing features (projects configuration, platforms, SDK credentials, placements). They live in the Dashboard.
- The session lives in the browser tab only; there is no refresh token in the API.

## Next phase

- Real figures in the Overview once the AdMob connection is validated with a real account (planned for February 2027).
- Events and monitoring views, when the API provides them.

## Repository structure

```text
src/
  app/                  composition root, routing, providers
  domain/               product rules
  application/          use cases and ports
  infrastructure/       API client and browser adapters
  presentation/         internal administration UI
  shared/               truly shared UI, types and utilities
docs/
  architecture/
  adr/
  product/
.github/
  workflows/
```

See [Architecture](docs/architecture/ARCHITECTURE.md) and [Product Flow](docs/product/PRODUCT_FLOW.md).

## Manuals

In [docs/manuals](docs/manuals):

- Ventiq Console: Ventoqipa administrator manual (this application).
- Ventiq Dashboard: customer manual.
- Monetization guide for customers (Google AdMob account and app preparation).
- Advertising integration guide (concepts, Flutter integration and how Ventiq is built).

Each one is a PDF.

## Requirements

- Node.js 20 or newer
- npm

## Run locally

```bash
npm ci
cp .env.example .env.local
npm run dev
```

The dev server runs at `http://localhost:5173`. Sign in with a `SUPER_ADMIN` account (created in the API with `npm run bootstrap:super-admin`, see the API README).

## Configuration

| Variable            | Required | Example                    | Notes                               |
| ------------------- | -------- | -------------------------- | ----------------------------------- |
| `VITE_API_BASE_URL` | Yes      | `http://localhost:3000/v1` | Public API origin, including `/v1`. |

Production API: `https://ventiqapi-production.up.railway.app/v1`.

Anything prefixed with `VITE_` is embedded in the bundle and is public. Never put passwords, JWT secrets, provider credentials or SDK credentials in Vite variables. The API must allow the Console origin in `CORS_ORIGINS`.

## Quality commands

```bash
npm run lint
npm run typecheck
npm run test
npm run build
```

## Deploy (AWS Amplify Hosting)

The Console is a static single-page app. `amplify.yml` is in the repository.

1. Create an Amplify Hosting app and connect `Ventoqipa/ventiq_console`.
2. Use `main` as the production branch.
3. Set `VITE_API_BASE_URL` in **Hosting > Environment variables**.
4. Add the SPA rewrite so routes resolve to `index.html`:
   - Source: `</^[^.]+$|\.(?!(css|gif|ico|jpg|js|png|txt|svg|woff|woff2|ttf|map|json)$)([^.]+$)/>`
   - Target: `/index.html`
   - Type: `200 (Rewrite)`
5. Deploy. Production: https://main.dklxv6ce40gtq.amplifyapp.com/login/

Build output: `dist/`.

## How to continue the project

1. Start from a product problem or backlog item.
2. Identify the responsible layer.
3. Implement the smallest coherent vertical change.
4. Add or update tests.
5. Run lint, typecheck, tests and build.
6. Explain architectural trade-offs in the Pull Request. Add an ADR only when a meaningful decision requires one.

## Security principles

- No secrets in this repository or in `VITE_` variables.
- Ventoqipa creates and administers customer accounts here. Customer project, platform, credential and placement features belong to the Dashboard.
- Client-side authorization is a UX boundary only. The API enforces authorization and tenant isolation.
- Never commit credentials.

## License

MIT. Copyright 2026 Ventoqipa NGS.

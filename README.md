# OpenStack Lab Portal

**English** | [Español](README.es.md)

Portal for deploying CCDC-style practice labs on OpenStack. It runs as a web app and as an Electron desktop app, both using the same frontend.

The user flow is simple: **log in → pick a lab from the catalog → deploy → use → destroy**, without exposing Horizon or OpenStack credentials.

![Reference lab topology](lab-portal/topology.png)

## Architecture

```text
Web browser  or  Electron app
              │
              ▼
     Backend API (Express)          ← the only component that talks to OpenStack
              │
              ▼
  OpenStack: Keystone, Heat, Nova, Neutron, Glance
```

- **Electron only loads the UI.** It contains no OpenStack logic or credentials (`contextIsolation: true`, `nodeIntegration: false`, `sandbox: true`).
- **The backend owns all cloud access.** Credentials live in server-side environment variables.
- **Swappable providers** (`LAB_PROVIDER`):
  - `mock`: simulates deployments in memory; no OpenStack required. This is the default.
  - `openstack`: authenticates with Keystone and creates Heat stacks, or direct Nova servers when Heat is unavailable.

## Repository Layout

```text
.
├── AGENTS.md                              # Contributor and agent guidelines
├── openstack-lab-portal-instructions.md   # Product and architecture brief
└── lab-portal/
    ├── backend/
    │   ├── src/
    │   │   ├── server.js                  # Express API
    │   │   ├── users.js                   # Development users and sessions
    │   │   ├── catalog/labs.js            # Lab catalog and hardening guides
    │   │   └── providers/                 # MockLabProvider and OpenStackHeatProvider
    │   └── scripts/test.js                # Backend tests
    ├── frontend/                          # React 19 + Vite
    ├── electron/                          # main.cjs and preload.cjs
    ├── heat-templates/                    # Allowed Heat templates
    ├── kill_chain_checklist-Oct2026.md    # Source checklist for the hardening guides
    ├── .env.example                       # Example environment variables
    └── package.json                       # npm workspaces and scripts
```

## Requirements

- Node.js **22.12** or newer.
- npm.
- OpenStack is optional: with the `mock` provider everything runs locally.

## Quick Start

```bash
cd lab-portal
npm install
cp .env.example .env     # optional; defaults to LAB_PROVIDER=mock
npm run dev              # API on :3001 and web on :5173
```

Open `http://localhost:5173`. For the desktop app, in another terminal:

```bash
npm run dev:desktop
```

Development users are defined in `lab-portal/backend/src/users.js`.

## Scripts

Run all commands from `lab-portal/`.

| Command | What it does |
| --- | --- |
| `npm run dev` | Starts API and web together (`concurrently`) |
| `npm run dev:api` | Express API only, on port `3001` |
| `npm run dev:web` | Vite only, on port `5173` |
| `npm run dev:desktop` | Opens Electron loading the dev UI |
| `npm run start:api` | Starts the API (non-dev) |
| `npm test` | Runs the backend tests |
| `npm run build:web` | Builds the frontend into `frontend/dist/` |
| `npm run build:desktop` | Builds the web app and packages Electron into `dist-desktop/` |

The API and Vite listen on `0.0.0.0`, so they are reachable from other machines on the network at `http://<SERVER_IP>:5173`. Vite proxies `/api` to `http://127.0.0.1:3001`.

The packaged app loads the UI from `frontend/dist/` and calls the API at `LAB_API_URL` (default `http://127.0.0.1:3001`), so the API must be running (`npm run start:api`).

## Features

- **Lab catalog** split into tabs (Test, Linux, Windows).
- **Deployments** with a unique stack name: `lab-{username}-{slug}-{shortid}`.
- **Statuses**: `queued`, `creating`, `ready`, `stopped`, `resetting`, `deleting`, `deleted`, `failed`.
- **Lifecycle actions**: start, stop, reset, and destroy.
- **Per-machine hardening guides** (accounts and SSH, firewall, malware, system, application, patching), based on `kill_chain_checklist-Oct2026.md`.
- **noVNC console** when OpenStack provides one.
- **Resource summary** (vCPU, RAM, disk, instances).
- **Admin view** for deployments, users, and OpenStack health.

### Included Labs

| Lab | Platform | Heat template |
| --- | --- | --- |
| Debian 13 Smoke Test | Test | `single-cirros.yaml` |
| Wkst Ubuntu 24 | Linux | `mini-ccdc.yaml` (placeholder) |
| Ecom Ubuntu 24 | Linux | `single-linux.yaml` |
| Webmail Fedora 42 | Linux | `mini-ccdc.yaml` (placeholder) |
| Splunk | Linux | `single-cirros.yaml` |
| FTP Server 2022 | Windows | `mini-ccdc.yaml` (placeholder) |
| AD / DNS Server 2019 | Windows | `mini-ccdc.yaml` (placeholder) |
| Web Server 2019 | Windows | `mini-ccdc.yaml` (placeholder) |

`mini-ccdc.yaml` does not create machines yet. To actually deploy one of those labs, point it at a working template with `LAB_<SLUG>_HEAT_TEMPLATE` (for example, `LAB_CCDC_WKST_UBUNTU_24_HEAT_TEMPLATE=heat-templates/single-linux.yaml`).

## API

Every route except `health` and `login` requires the `Authorization: Bearer <token>` header.

```text
GET    /api/health
POST   /api/auth/login
POST   /api/auth/logout
GET    /api/me

GET    /api/labs
GET    /api/labs/:labId
GET    /api/resources

POST   /api/deployments                     { "labId": "..." }
GET    /api/deployments
GET    /api/deployments/:deploymentId
POST   /api/deployments/:deploymentId/start
POST   /api/deployments/:deploymentId/stop
POST   /api/deployments/:deploymentId/reset
DELETE /api/deployments/:deploymentId

GET    /api/admin/deployments               # admin role
GET    /api/admin/users                     # admin role
GET    /api/admin/openstack/health          # admin role
```

## Configuration

The backend reads `lab-portal/.env` on startup. Start from `.env.example`.

### General

```bash
PORT=3001
HOST=0.0.0.0
LAB_PROVIDER=mock                    # mock | openstack
CORS_ORIGIN=http://localhost:5173,http://127.0.0.1:5173
LAB_PORTAL_URL=http://127.0.0.1:5173 # URL loaded by Electron
LAB_API_URL=http://127.0.0.1:3001    # API used by Electron
```

`CORS_ORIGIN=*` is fine for development but must not be used in production.

### OpenStack Connection

Authenticating with a Keystone *application credential* is recommended:

```bash
LAB_PROVIDER=openstack
OS_AUTH_URL=http://<keystone>/identity/v3
OS_REGION_NAME=RegionOne
OS_INTERFACE=public
OS_PROJECT_ID=<project-id>
OS_APPLICATION_CREDENTIAL_ID=<id>
OS_APPLICATION_CREDENTIAL_SECRET=<secret>
```

Password authentication is also supported (`OS_USERNAME`, `OS_PASSWORD`, `OS_PROJECT_NAME`, `OS_USER_DOMAIN_NAME`, `OS_PROJECT_DOMAIN_NAME`).

### Deployment Mode

```bash
LAB_OPENSTACK_DEPLOYMENT_MODE=auto   # auto | heat | nova
```

- `auto`: tries Heat; if Keystone does not publish the *orchestration* service, single-VM labs that define `image`, `flavor`, and `network` are deployed directly with Nova.
- `heat`: Heat only. If Heat exists but is missing from the catalog, set `LAB_HEAT_ENDPOINT`.
- `nova`: Nova only. Use `LAB_NOVA_NETWORK` when the lab does not define a network.

### Template Parameters

Common values:

```bash
LAB_HEAT_IMAGE=<glance-image>
LAB_HEAT_FLAVOR=<nova-flavor>
LAB_HEAT_KEY_NAME=<keypair>
LAB_HEAT_EXTERNAL_NETWORK=<external-network>
LAB_HEAT_TIMEOUT_MINS=60
LAB_HEAT_DISABLE_ROLLBACK=false
LAB_STACK_POLL_INTERVAL_MS=5000
```

Each parameter is resolved in this order, from most to least specific:

1. `LAB_<SLUG>_HEAT_PARAMETERS` (JSON)
2. `LAB_HEAT_PARAMETERS` (global JSON)
3. `LAB_<SLUG>_PARAM_<PARAM>`, for example `LAB_CCDC_SPLUNK_PARAM_FLAVOR`
4. `LAB_<PLATFORM>_PARAM_<PARAM>`, for example `LAB_LINUX_PARAM_IMAGE`
5. Global aliases such as `LAB_HEAT_IMAGE` or `OS_IMAGE`
6. Defaults defined in the catalog

Example: the Ecom Ubuntu 24 lab expects the `ecom` image in Glance and the `ecom-3c-4g-50g` flavor:

```bash
openstack flavor create ecom-3c-4g-50g --vcpus 3 --ram 4096 --disk 50
```

`.env.example` includes more commented examples (a Debian 13 smoke test and Splunk on Oracle Linux 9).

## Testing

```bash
cd lab-portal
npm test
npm run build:web
```

The tests (`backend/scripts/test.js`) cover the mock provider, development auth, Heat parameter extraction, Keystone authentication, and the Nova fallback, using a stubbed `fetch`. No real cloud is required.

## Security

- Do not put OpenStack credentials, tokens, or Heat secrets in `frontend/` or `electron/`.
- Heat templates are loaded only from the server-side catalog, and the path must stay inside the repository. Users never send template paths.
- Each user sees only their own deployments; the `admin` role sees all of them.
- Keep `CORS_ORIGIN` narrow in production.
- `.env` and `.env.*` are in `.gitignore`. Keep secrets there or in a secret manager.
- The current users and sessions are **development only**: they live in memory and passwords are stored in plain text in `users.js`.

## Status and Next Steps

The project is at MVP stage (`v0.1.0`). Still to do:

1. Persist users and deployments in SQLite.
2. Real authentication and hashed passwords.
3. Automatic TTL cleanup and per-user limits.
4. A complete multi-VM `mini-ccdc.yaml` template (DMZ/internal networks, router, firewalls).
5. A stricter allowlist for Heat templates.
6. Guacamole/noVNC integration for SSH/RDP access from the portal.

More detail in [`lab-portal/README.md`](lab-portal/README.md) and [`openstack-lab-portal-instructions.md`](openstack-lab-portal-instructions.md).

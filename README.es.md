# OpenStack Lab Portal

[English](README.md) | **Español**

Portal para desplegar laboratorios de práctica (estilo CCDC) sobre OpenStack. Funciona como aplicación web y como aplicación de escritorio con Electron, usando el mismo frontend.

El flujo para el usuario es simple: **iniciar sesión → elegir un lab del catálogo → desplegar → usar → destruir**, sin exponer Horizon ni credenciales de OpenStack.

![Topología de referencia del laboratorio](lab-portal/topology.png)

## Arquitectura

```text
Navegador web  o  App Electron
              │
              ▼
     Backend API (Express)          ← única pieza que habla con OpenStack
              │
              ▼
  OpenStack: Keystone, Heat, Nova, Neutron, Glance
```

- **Electron solo carga la UI.** No contiene lógica ni credenciales de OpenStack (`contextIsolation: true`, `nodeIntegration: false`, `sandbox: true`).
- **El backend es dueño de todo el acceso a la nube.** Las credenciales viven en variables de entorno del servidor.
- **Proveedores intercambiables** (`LAB_PROVIDER`):
  - `mock`: simula despliegues en memoria; no requiere OpenStack. Es el valor por defecto.
  - `openstack`: se autentica en Keystone y crea stacks en Heat, o servidores directos en Nova si Heat no está disponible.

## Estructura del repositorio

```text
.
├── AGENTS.md                              # Guía para colaboradores y agentes
├── openstack-lab-portal-instructions.md   # Brief de producto y arquitectura
└── lab-portal/
    ├── backend/
    │   ├── src/
    │   │   ├── server.js                  # API Express
    │   │   ├── users.js                   # Usuarios y sesiones de desarrollo
    │   │   ├── catalog/labs.js            # Catálogo de labs y guías de hardening
    │   │   └── providers/                 # MockLabProvider y OpenStackHeatProvider
    │   └── scripts/test.js                # Pruebas del backend
    ├── frontend/                          # React 19 + Vite
    ├── electron/                          # main.cjs y preload.cjs
    ├── heat-templates/                    # Plantillas Heat permitidas
    ├── kill_chain_checklist-Oct2026.md    # Checklist base de las guías de hardening
    ├── .env.example                       # Variables de entorno de ejemplo
    └── package.json                       # Workspaces npm y scripts
```

## Requisitos

- Node.js **22.12** o superior.
- npm.
- OpenStack es opcional: con el proveedor `mock` todo funciona en local.

## Inicio rápido

```bash
cd lab-portal
npm install
cp .env.example .env     # opcional; por defecto usa LAB_PROVIDER=mock
npm run dev              # API en :3001 y web en :5173
```

Abre `http://localhost:5173`. Para la app de escritorio, en otra terminal:

```bash
npm run dev:desktop
```

Los usuarios de desarrollo están definidos en `lab-portal/backend/src/users.js`.

## Scripts

Todos se ejecutan desde `lab-portal/`.

| Comando | Qué hace |
| --- | --- |
| `npm run dev` | Levanta API y web juntos (`concurrently`) |
| `npm run dev:api` | Solo la API Express en el puerto `3001` |
| `npm run dev:web` | Solo Vite en el puerto `5173` |
| `npm run dev:desktop` | Abre Electron cargando la UI de desarrollo |
| `npm run start:api` | Inicia la API (modo no-dev) |
| `npm test` | Ejecuta las pruebas del backend |
| `npm run build:web` | Compila el frontend a `frontend/dist/` |
| `npm run build:desktop` | Compila la web y empaqueta Electron en `dist-desktop/` |

La API y Vite escuchan en `0.0.0.0`, así que son accesibles desde otras máquinas de la red en `http://<IP_DEL_SERVIDOR>:5173`. Vite redirige `/api` hacia `http://127.0.0.1:3001`.

La app empaquetada carga la UI desde `frontend/dist/` y llama a la API en `LAB_API_URL` (por defecto `http://127.0.0.1:3001`), así que la API debe estar corriendo (`npm run start:api`).

## Funcionalidades

- **Catálogo** de labs separado por pestañas (Linux, Windows, pruebas).
- **Despliegue** con nombre único de stack: `lab-{usuario}-{slug}-{idcorto}`.
- **Estados**: `queued`, `creating`, `ready`, `stopped`, `resetting`, `deleting`, `deleted`, `failed`.
- **Acciones del ciclo de vida**: start, stop, reset y destroy.
- **Guías de hardening** por máquina (cuentas y SSH, firewall, malware, sistema, aplicación, parches), basadas en `kill_chain_checklist-Oct2026.md`.
- **Consola noVNC** cuando OpenStack la proporciona.
- **Resumen de recursos** (vCPU, RAM, disco, instancias).
- **Vista de administración** para despliegues, usuarios y salud de OpenStack.

### Labs incluidos

| Lab | Plataforma | Plantilla Heat |
| --- | --- | --- |
| Debian 13 Smoke Test | Test | `single-cirros.yaml` |
| Wkst Ubuntu 24 | Linux | `mini-ccdc.yaml` (placeholder) |
| Ecom Ubuntu 24 | Linux | `single-linux.yaml` |
| Webmail Fedora 42 | Linux | `mini-ccdc.yaml` (placeholder) |
| Splunk | Linux | `single-cirros.yaml` |
| FTP Server 2022 | Windows | `mini-ccdc.yaml` (placeholder) |
| AD / DNS Server 2019 | Windows | `mini-ccdc.yaml` (placeholder) |
| Web Server 2019 | Windows | `mini-ccdc.yaml` (placeholder) |

`mini-ccdc.yaml` todavía no crea máquinas. Para desplegar alguno de esos labs de verdad, apúntalo a una plantilla funcional con `LAB_<SLUG>_HEAT_TEMPLATE` (por ejemplo, `LAB_CCDC_WKST_UBUNTU_24_HEAT_TEMPLATE=heat-templates/single-linux.yaml`).

## API

Todas las rutas, salvo `health` y `login`, requieren el header `Authorization: Bearer <token>`.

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

GET    /api/admin/deployments               # rol admin
GET    /api/admin/users                     # rol admin
GET    /api/admin/openstack/health          # rol admin
```

## Configuración

El backend lee `lab-portal/.env` al arrancar. Parte de `.env.example`.

### Generales

```bash
PORT=3001
HOST=0.0.0.0
LAB_PROVIDER=mock                    # mock | openstack
CORS_ORIGIN=http://localhost:5173,http://127.0.0.1:5173
LAB_PORTAL_URL=http://127.0.0.1:5173 # URL que carga Electron
LAB_API_URL=http://127.0.0.1:3001    # API que usa Electron
```

`CORS_ORIGIN=*` sirve para desarrollo, pero no debe usarse en producción.

### Conexión a OpenStack

Se recomienda autenticarse con una *application credential* de Keystone:

```bash
LAB_PROVIDER=openstack
OS_AUTH_URL=http://<keystone>/identity/v3
OS_REGION_NAME=RegionOne
OS_INTERFACE=public
OS_PROJECT_ID=<project-id>
OS_APPLICATION_CREDENTIAL_ID=<id>
OS_APPLICATION_CREDENTIAL_SECRET=<secret>
```

También se admite autenticación por contraseña (`OS_USERNAME`, `OS_PASSWORD`, `OS_PROJECT_NAME`, `OS_USER_DOMAIN_NAME`, `OS_PROJECT_DOMAIN_NAME`).

### Modo de despliegue

```bash
LAB_OPENSTACK_DEPLOYMENT_MODE=auto   # auto | heat | nova
```

- `auto`: intenta Heat; si Keystone no publica el servicio *orchestration*, despliega directamente con Nova los labs de una sola VM que definan `image`, `flavor` y `network`.
- `heat`: solo Heat. Si Heat existe pero no aparece en el catálogo, define `LAB_HEAT_ENDPOINT`.
- `nova`: solo Nova. Usa `LAB_NOVA_NETWORK` si el lab no define una red.

### Parámetros de las plantillas

Valores comunes:

```bash
LAB_HEAT_IMAGE=<imagen-glance>
LAB_HEAT_FLAVOR=<flavor-nova>
LAB_HEAT_KEY_NAME=<keypair>
LAB_HEAT_EXTERNAL_NETWORK=<red-externa>
LAB_HEAT_TIMEOUT_MINS=60
LAB_HEAT_DISABLE_ROLLBACK=false
LAB_STACK_POLL_INTERVAL_MS=5000
```

Cada parámetro se busca en este orden, de más a menos específico:

1. `LAB_<SLUG>_HEAT_PARAMETERS` (JSON)
2. `LAB_HEAT_PARAMETERS` (JSON global)
3. `LAB_<SLUG>_PARAM_<PARAM>`, por ejemplo `LAB_CCDC_SPLUNK_PARAM_FLAVOR`
4. `LAB_<PLATAFORMA>_PARAM_<PARAM>`, por ejemplo `LAB_LINUX_PARAM_IMAGE`
5. Alias globales como `LAB_HEAT_IMAGE` u `OS_IMAGE`
6. Valores por defecto definidos en el catálogo

Ejemplo: el lab Ecom Ubuntu 24 espera la imagen `ecom` en Glance y el flavor `ecom-3c-4g-50g`:

```bash
openstack flavor create ecom-3c-4g-50g --vcpus 3 --ram 4096 --disk 50
```

`.env.example` incluye más ejemplos comentados (smoke test con Debian 13 y Splunk sobre Oracle Linux 9).

## Pruebas

```bash
cd lab-portal
npm test
npm run build:web
```

Las pruebas (`backend/scripts/test.js`) cubren el proveedor mock, la autenticación de desarrollo, la extracción de parámetros Heat, la autenticación en Keystone y el fallback a Nova, usando un `fetch` simulado. No requieren una nube real.

## Seguridad

- No pongas credenciales de OpenStack, tokens ni secretos de Heat en `frontend/` ni en `electron/`.
- Las plantillas Heat solo se cargan desde el catálogo del servidor, y la ruta debe estar dentro del repositorio. El usuario nunca envía rutas de plantillas.
- Cada usuario solo ve sus propios despliegues; el rol `admin` ve todos.
- Mantén `CORS_ORIGIN` restringido en producción.
- `.env` y `.env.*` están en `.gitignore`. Guarda los secretos ahí o en un gestor de secretos.
- Los usuarios y sesiones actuales son **solo para desarrollo**: están en memoria y las contraseñas están en texto plano en `users.js`.

## Estado y próximos pasos

Proyecto en fase MVP (`v0.1.0`). Pendiente:

1. Persistir usuarios y despliegues en SQLite.
2. Autenticación real y contraseñas con hash.
3. Limpieza automática por TTL y límites por usuario.
4. Plantilla `mini-ccdc.yaml` multi-VM completa (redes DMZ/interna, router, firewalls).
5. Allowlist más estricta de plantillas Heat.
6. Integración con Guacamole/noVNC para acceso SSH/RDP desde el portal.

Más detalle en [`lab-portal/README.md`](lab-portal/README.md) y en [`openstack-lab-portal-instructions.md`](openstack-lab-portal-instructions.md).

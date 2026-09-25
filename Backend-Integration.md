# Backend Integration

## Flavors (build configurations)

| Flavor | Backend | Auth | Images sent |
|---|---|---|---|
| `dev` | local backend in `fake` adapter mode, `http://10.0.2.2:8000` | `Bearer test:<id>`, no Clerk | synthetic `MOCK:` markers only |
| `staging` | deployed service, `https://aeropass-lac.vercel.app` | Clerk sign-in | synthetic markers only; the camera runs, its frames are never sent |
| `prod` | deployed service | Clerk sign-in | real capture |

`tool/check_release_env.dart env/prod.env` (runs in CI) rejects test auth, plain HTTP, synthetic
capture and any happy-path flag — it's the gate that prevents a production build from shipping with
development shortcuts still on.

## Running the backend locally (`dev` flavor)

In the backend repository (`Jcarvajal0810/Aeropass`), start Postgres and then:

```bash
uv run alembic upgrade head
AEROPASS_ADAPTERS=fake uv run uvicorn aeropass.main:app --host 0.0.0.0 --port 8000
```

The Android emulator reaches it at `10.0.2.2:8000`. On `dev` and `staging`, screen 006 shows a
dev-only picker that chooses which mock result the synthetic selfie requests (approved, liveness
failure, no match, no response), so screens 009, 010 and 011 can be reached against a real backend.

## The "DEMO · simulated biometrics" banner

The deployed biometric provider is a mock that approves any image (spec 015, R-01). As long as
`BIOMETRIC_PROVIDER_MOCK` is `true` (the default in every flavor), every screen shows the banner and
nothing indicates the identity is actually verified or active. It can only be turned off with a real
`BIOMETRIC_PROVIDER_NAME` in the same environment file.

## Backend endpoints consumed by this app

The backend documents the full contract in detail — see the backend wiki, page
[API Reference](https://github.com/Jcarvajal0810/Aeropass/wiki/API-Reference). Summary of which
screen calls which endpoint:

| Backend endpoint | When the app calls it |
|---|---|
| `GET /v1/identity/me` | On app start, to decide which screen to route the passenger to |
| `POST /v1/identity` | After document capture (screen 003) |
| `POST /v1/biometrics/verifications` | After selfie capture (liveness screen, not yet implemented) |
| `POST /v1/passes` | On reaching the pass screen; repeated every `renovar_en_segundos` while the pass is visible |
| `GET /v1/passes/{credencial_id}` | Pass detail / history screen |

**Routing derived from `GET /v1/identity/me`** (the same contract documented by the backend):

| Backend response | Screen in this app |
|---|---|
| `404 PASAJERO_NO_REGISTRADO` | Welcome → Consent → Document capture |
| `estado = PENDIENTE_VERIFICACION` | Selfie / liveness |
| `estado = VERIFICADO` | Pass / QR |
| `estado = REQUIERE_REVISION_MANUAL` | Blocked / agent escalation |

## Authentication

- `staging` and `prod` sign in through Clerk's embedded widget, which asks for whatever the Clerk
  instance requires. The sign-in screen appears after consent, and "I already have an account" also
  opens it.
- Set `CLERK_PUBLISHABLE_KEY` in the environment file. **Only** the publishable key (`pk_…`) goes
  there: a secret key (`sk_…`) must never live in the app.
- The session is kept in memory until constitution amendment 1.5.0 (A3) allows persisting it — an
  app restart means signing in again.

## Running without a backend

The **`aeropass_app (dev, offline demo)`** launch configuration (`env/dev-offline.env`) wires every
port to a dev-only double under `lib/data/dev/`, letting you walk through the whole flow without a
backend. A release build rejects these flags. Document capture (003) still needs a physical device
or an emulator with a camera — it can't be exercised in a pure widget-test environment for its
camera-dependent routes.

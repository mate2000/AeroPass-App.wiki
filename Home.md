# AeroPass — Passenger App (Flutter)

AeroPass is a B2B airport digital-identity mobile app: the passenger registers **once**
(ID document + liveness selfie), receives a digital credential, and goes through security and
boarding with a **dynamic QR pass** instead of physical documents.

This repository is the **passenger's Flutter app** — the entire product surface the passenger sees.
It consumes the backend at
[Jcarvajal0810/Aeropass](https://github.com/Jcarvajal0810/Aeropass).

The project is built *spec-first* with [Spec Kit](https://github.com/github/spec-kit): every
feature starts as a spec in `specs/`, is planned against the project constitution, broken down into
tasks, and only then implemented. See [[Governance and Specs]] before adding a new feature.

## Quick links

| Resource | Link |
|---|---|
| Repository | [mate2000/AeroPass-App](https://github.com/mate2000/AeroPass-App) |
| Backend | [Jcarvajal0810/Aeropass](https://github.com/Jcarvajal0810/Aeropass) |
| Deployed backend | [aeropass-lac.vercel.app](https://aeropass-lac.vercel.app) |
| UI prototype (Figma) | [AeroPass Mobile App Design](https://www.figma.com/make/C9YKg6t6Xf27tEQMFFuAlU/AeroPass-Mobile-App-Design?fullscreen=1&t=HrkW3tckKKaBBB2F-1&code-node-id=0-6) |
| Project constitution | `.specify/memory/constitution.md` |

## Project status

Three onboarding screens are implemented end-to-end (domain/data/view layers, tests, and the
routes that wire them together):

| # | Feature | Spec |
|---|---|---|
| 001 | Welcome and entry point | `specs/001-bienvenida` |
| 002 | Informed-consent gate | `specs/002-consentimiento` |
| 003 | ID document capture | `specs/003-escanear-documento` |

Everything after document capture (data confirmation, selfie/liveness, retry guidance, agent
escalation, credential issuance, trips/pass, account/withdrawal) exists only as stub routes —
enough to navigate and demo the flow, but not real screens yet.

> **There is no production backend for this app yet.** Every network call (credential status,
> consent text/recording, document verification) points to a placeholder host and fails by design,
> unless run against the local backend or the staging deploy — see
> [[Configuration and Environments]].

## Wiki map

| Page | Content |
|---|---|
| [[Architecture]] | View → ViewModel → Repository → Service layers, state handling, DI |
| [[Project Structure]] | Organization of `lib/`, `test/`, `specs/` |
| [[Backend Integration]] | Flavors, endpoints consumed, authentication, demo mode |
| [[Screens and Flows]] | Map of onboarding screens and how they relate to backend states |
| [[Testing]] | Test strategy, repository contracts, TDD on trust-boundary code |
| [[Observability]] | Mobile Sentry: privacy, Session Replay, debug symbols |
| [[Configuration and Environments]] | `env/` files, flavors, launch configurations |
| [[Governance and Specs]] | Spec Kit flow, what the constitution governs |
| [[Known Limitations and Roadmap]] | Known release blockers and next steps |

# Screens and Flows

## UI prototype

The reference design for every screen is in Figma:
[AeroPass Mobile App Design](https://www.figma.com/make/C9YKg6t6Xf27tEQMFFuAlU/AeroPass-Mobile-App-Design?fullscreen=1&t=HrkW3tckKKaBBB2F-1&code-node-id=0-6).

> The repository's README flags as a known limitation that the current visual design uses Material 3
> defaults plus colors hand-picked from Figma screenshots — there is no generated design-token
> source yet. See [[Known Limitations and Roadmap]].

## Implementation status by screen

| # | Screen | Status | Spec |
|---|---|---|---|
| 001 | Welcome | ✅ Implemented (domain/data/view + tests + routing) | `specs/001-bienvenida` |
| 002 | Informed consent | ✅ Implemented | `specs/002-consentimiento` |
| 003 | ID document capture | ✅ Implemented | `specs/003-escanear-documento` |
| 004 | Data confirmation | 🚧 Stub route only | — |
| 005–006 | Selfie / liveness (incl. dev mock-result picker) | 🚧 Stub route only | — |
| 007 | Retry guidance | 🚧 Stub route only | — |
| 008 | Agent escalation | 🚧 Stub route only | — |
| 009 | Credential issuance | 🚧 Stub route only | — |
| 010 | Trips / pass (QR) | 🚧 Stub route only | — |
| 011 | Account / withdrawal | 🚧 Stub route only | — |

"Stub" means: enough to navigate and demo the full flow in a presentation, but without the real
domain/data/view logic behind it yet.

## Passenger flow (one-time enrollment + reuse)

This is the same flow described in the backend's domain-model sequence diagram (see the backend
wiki, page
[Domain Model](https://github.com/Jcarvajal0810/Aeropass/wiki/Domain-Model)), seen from the app's
side:

```mermaid
stateDiagram-v2
    [*] --> Welcome
    Welcome --> Consent
    Consent --> DocumentScan
    DocumentScan --> DataConfirmation
    DataConfirmation --> SelfieLiveness
    SelfieLiveness --> Approved: match OK
    SelfieLiveness --> Retry: liveness/match failure
    Retry --> SelfieLiveness: attempts remaining
    Retry --> AgentEscalation: no attempts left
    Approved --> CredentialQR
    CredentialQR --> [*]
    AgentEscalation --> [*]

    [*] --> PassQR: returning passenger (identity already active)
    PassQR --> [*]
```

- **Enrollment (first time)**: Welcome → Consent → Document scan → Data confirmation →
  Selfie/liveness → (Approved → Credential/QR) or (Retry → Agent escalation).
- **Reuse (subsequent trips)**: the app checks the identity status directly
  (`GET /v1/identity/me`) and, if already `VERIFICADO`, jumps straight to the Pass/QR screen —
  without asking for a document or selfie again. See [[Backend Integration]] for the exact
  contract.

## Mock-result picker (screen 006, dev/staging only)

On the `dev` and `staging` flavors, the selfie/liveness screen exposes a dev-only picker that
decides what result the submitted synthetic selfie should simulate: `approved`,
`liveness failure`, `no match` or `no response` (timeout). This lets you walk through screens 009,
010 and 011 (credential issuance, pass, and — on failure — retry/escalation) against a real backend
without depending on real biometrics. It maps 1:1 to the mock images the backend exposes (`ok.jpg`,
`spoof.jpg`, `other.jpg`, `timeout.jpg`) — see the backend wiki, page
[Local Development Guide](https://github.com/Jcarvajal0810/Aeropass/wiki/Local-Development-Guide).

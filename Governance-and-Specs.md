# Governance and Specs

## `.specify/memory/constitution.md` is binding

The project constitution governs, among other things:

- **Data minimization** — what is captured, how long it's retained, and why.
- **Verification-provider adapter boundary** — the real/mock biometric provider is swapped by
  configuration, never hardcoded in a screen or ViewModel (see
  [[Backend Integration]] → the "DEMO · simulated biometrics" banner).
- **Test-first on trust-boundary code** — see [[Testing]].
- **Accessibility.**
- **Architecture layers** — View → ViewModel → Repository → Service (see [[Architecture]]).
- **Mandatory code patterns** described in the constitution itself.

## Spec Kit flow

Every new feature must go through the Spec Kit flow, rather than being written by hand outside
`specs/`, so the "Constitution Check" gate actually runs against it:

```
/speckit-specify → /speckit-clarify → /speckit-plan → /speckit-tasks → /speckit-implement
```

| Step | What it produces |
|---|---|
| `/speckit-specify` | The feature spec, in `specs/<NNN-name>/spec.md` |
| `/speckit-clarify` | Resolves ambiguities before planning |
| `/speckit-plan` | The technical plan, checked against the constitution |
| `/speckit-tasks` | Breakdown into implementable tasks |
| `/speckit-implement` | The actual implementation, guided by the tasks above |

## `specs/` structure

One directory per feature, numbered sequentially (`001-bienvenida`,
`002-consentimiento`, `003-escanear-documento`, …, `015-integracion-backend`,
`015-observabilidad-sentry`), each with its own `spec.md`, `plan.md`, `tasks.md`,
`research.md` and `contracts/`. See [[Screens and Flows]] for each one's implementation status.

## Relationship with the backend's governance

The backend has its own constitution (`.specify/memory/constitution.md` in
`Jcarvajal0810/Aeropass`), independent of this repository's, but in the same spirit:
non-negotiable principles (SOLID, DRY, circuit breakers, observability behind hooks) checked on
every pull request — see the backend wiki, page
[Architecture](https://github.com/Jcarvajal0810/Aeropass/wiki/Architecture). Any contract change
between the two repos (a new field on a response, a new endpoint) should be reflected in both
constitutions/specs, not just in the code.

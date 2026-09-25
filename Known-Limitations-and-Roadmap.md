# Known Limitations and Roadmap

## Release blockers (tracked by spec 015)

From `specs/015-integracion-backend/quickstart.md`:

- The biometric provider is a **mock that approves any image** (R-01).
- Data retention has three proposed figures but **no deletion job**, so the retention copy on
  screen 02 can't be published yet (F-03).
- **Consent is recorded only on-device**, so it isn't auditable (DEC-02).
- **Withdrawal cannot delete what the server retains**.
- **Constitution amendment 1.5.0 isn't ratified** (blocks persisting the session).
- Sentry's `sendDefaultPii` **is still on**.
- The Clerk instance configuration **is unconfirmed**.

## Other known limitations

| Limitation | Detail |
|---|---|
| Online-only pass (DEC-01) | On a terminal with poor connectivity, a failed renewal leaves the passenger in the conventional lane |
| Capture quality heuristics | The blur/glare/framing thresholds from `specs/003-escanear-documento` are tuned only against synthetic fixtures, not real document photos |
| iOS native handler | The handler that routes to system settings when camera permission is permanently denied hasn't been built/verified — this repository's tooling is Windows-only for now |
| Visual design | Material 3 defaults + colors hand-picked from Figma screenshots; there is no generated design-token source yet (a constitution requirement, "Design fidelity" section) |

## How these limitations relate to the backend

Several of these limitations are, in fact, **pending decisions on the backend side**, not just in
this app:

| App limitation | Depends on |
|---|---|
| Mock biometric provider (R-01) | Configuring a real `BIOMETRIC_PROVIDER_NAME` — the backend already supports `mxface`/`vision`, see the backend wiki, [Local Development Guide](https://github.com/Jcarvajal0810/Aeropass/wiki/Local-Development-Guide) |
| Non-auditable consent (DEC-02) | Persisting it in the backend instead of only on-device |
| Withdrawal doesn't delete server data | A deletion endpoint in the backend (related to RN-09 and KR A2.6 of the observability plane — see the backend wiki, [Observability](https://github.com/Jcarvajal0810/Aeropass/wiki/Observability)) |
| Session not persisted (amendment 1.5.0) | Ratification of this repo's constitution amendment, not the backend's |

## Roadmap (what's next, per the declared scope in both repos)

1. **Complete the remaining onboarding screens** (004–011): data confirmation, real selfie/
   liveness, retry guidance, agent escalation, credential issuance, pass/QR, account.
2. **Close the spec-015 blockers** listed above before a real production release.
3. Integrate, once they exist, the components the backend explicitly leaves out of its own scope
   (see the backend wiki, [Architecture](https://github.com/Jcarvajal0810/Aeropass/wiki/Architecture)
   → scope): checkpoint validation, human agent console, airline/GDS integration. This app will
   likely need a screen or surface for the agent-escalation flow once that component exists.
4. Adopt a real design-token source instead of colors read by hand from Figma.

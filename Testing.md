# Testing

## Commands

```bash
flutter analyze                 # zero-warnings gate
flutter test                    # unit + widget + contract
flutter test --coverage         # generates coverage/lcov.info
```

## What's tested and how

| Type | Location | What it covers |
|---|---|---|
| **Repository contract** | `test/contract/` | Every port (`CredentialRepository`, `ConsentRepository`, `DocumentVerificationRepository`, `CaptureAttemptCounterRepository`) runs the **same** suite against its dev double and its real implementation — see `specs/*/contracts/` |
| **Unit** | `test/unit/` | ViewModel and domain logic, no Flutter |
| **Widget** | `test/widget/` | Full screens |
| **Architecture** | `test/architecture/` | `import_boundary_test.dart` enforces the View → ViewModel → Repository → Service direction |
| **Shared doubles** | `test/fakes/` | Fake implementations reused across suites |

## Test-first on trust-boundary code

Code that touches a trust boundary — **identity status, consent capture, verification results** —
follows strict TDD per the project constitution: the test exists and fails **before** the
implementation exists. This is stricter than the rest of the app's code, precisely because these
are the points where a silent bug would cost the most (letting an unverified person through, losing
or falsifying a recorded consent).

## Relationship with the backend's testing strategy

The backend defines an explicit unit test plan with an edge-case matrix, test doubles and CI
automation — see the backend wiki, page
[Testing Strategy](https://github.com/Jcarvajal0810/Aeropass/wiki/Testing-Strategy). The same
principles apply here on the client:

- The happy path isn't enough: every capture screen (document, selfie) must also be tested with
  invalid inputs (blurry photo, expired document returned by the backend, biometric provider
  timeout), not just the successful case.
- Repository contracts (`test/contract/`) play the same role for the frontend that test doubles
  (`MockBiometricProvider`) play for the backend: they let you simulate real backend responses
  (`DOCUMENTO_VENCIDO`, `LIMITE_EMISION_EXCEDIDO`, etc. — see the error table in the backend's API
  Reference) without depending on a real network or real biometric provider quota.

## Known testing limitation

The on-device quality heuristics for document capture (blur/glare/framing thresholds) are tuned
only against synthetic test fixtures, not real photographs of documents — see
`specs/003-escanear-documento` before trusting its accuracy targets, and
[[Known Limitations and Roadmap]].

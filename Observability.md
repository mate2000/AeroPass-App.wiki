# Observability

> Spec: `specs/015-observabilidad-sentry/`

## Why this implementation is the direct answer to the project's observability design

The project's architecture document identifies the **mobile app plane** as the most sensitive one
to instrument: the registration screens show the ID document, the passenger's photo, and
biographical data, so the *default* configuration of commercial monitoring tools (built for
mass-consumer apps with no sensitive data on screen) is explicitly incompatible with the project's
privacy commitment. See the backend wiki, page
[Observability](https://github.com/Jcarvajal0810/Aeropass/wiki/Observability), for the full table
of broad-capture risks vs. recommended configuration.

This app implements that recommendation with Sentry, including **Session Replay with masking**.

## Environment variables

| Variable | Meaning |
|---|---|
| `SENTRY_DSN` | Key for the `aeropass-app` project; empty disables Sentry |
| `SENTRY_ENVIRONMENT` | `dev`, `demo` or `prod`; the dashboard and alerts filter by this |
| `SENTRY_TRACES_SAMPLE_RATE`, `SENTRY_PROFILES_SAMPLE_RATE`, `SENTRY_REPLAY_SESSION_SAMPLE_RATE`, `SENTRY_REPLAY_ON_ERROR_SAMPLE_RATE` | Sampling in [0, 1]; defaults in prod are 0.2 / 0.2 / 0.1 / 1.0. Errors, crashes and funnel events are always sent in full |
| `SENTRY_ALERT_RULE_CONFIRMED` | `true` only while the Sentry alert on `failure_class:service` covers that environment (011 FR-006) |

With an empty `SENTRY_DSN`, Sentry is fully off. Environment files contain no secrets: the DSN is a
public client key.

## Privacy

- Every event, trace, breadcrumb, log and metric passes through
  `lib/data/services/sentry_privacy_filter.dart`.
- Funnel log attributes follow an allowlist
  (`contracts/telemetry-events.md`). A new analytics payload key fails
  `test/contract/telemetry_allowlist_contract_test.dart` until it's explicitly added to the
  contract — the same "test-enforced allowlist" pattern the backend uses with
  `telemetry_catalog.py` / `test_telemetry_allowlist.py`.
- **Before every release**: verify Session Replay masks the document, selfie, liveness,
  confirmation, credential and pass screens, QR included (`quickstart.md` §4).

## Debug symbols

For readable crash stack traces, build release with separate debug info and upload it with
`sentry_dart_plugin` (org and project come from `pubspec.yaml`; the token only from the environment
or a CI secret, **never** from the repository):

```bash
flutter build apk --release --obfuscate --split-debug-info=debug-info --dart-define-from-file=env/prod.env
SENTRY_AUTH_TOKEN=<token> dart run sentry_dart_plugin
```

## Launch configurations and their relationship to Sentry

| Configuration (`.vscode/launch.json`) | Backend | Sentry environment |
|---|---|---|
| `aeropass_app (dev, local backend)` | Local, debug mode | per `env/dev.env` |
| `aeropass_app (dev, offline demo)` | Dev doubles, no network | per `env/dev-offline.env` |
| `aeropass_app (staging)` | Deployed service, synthetic images | per `env/staging.env` |
| `aeropass_app (demo)` | Dev doubles | reported as `demo` (presentation data, see `specs/015-observabilidad-sentry/quickstart.md` §6) |
| `aeropass_app (prod)` | Deployed service, release mode | `env/prod.env` |

Setting `SENTRY_SEND_TEST_EVENT=true` in an environment file reports a test error on startup, to
verify wiring without waiting for a real error.

## Dashboard and alerts

Configured by hand in Sentry; their definitions and IDs are in
`specs/015-observabilidad-sentry/contracts/dashboard-and-alerts.md` — in the same spirit as the
backend's dashboard (see the backend's [[Observability]] wiki page, 15-minute-demo section), so both
Sentry projects (`aeropass-app` and `aeropass-back`) can be correlated by `SENTRY_ENVIRONMENT`
during a joint demo.

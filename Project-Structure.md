# Project Structure

```
lib/
├── app/              # composition root, go_router config, theme, splash
├── core/             # Result<T>, Command<T>, design tokens, shared utilities
├── domain/           # entities + abstract repository ports (no Flutter import)
├── data/             # port implementations: services (network/storage/camera) + repositories
│   └── dev/          # dev-only doubles, enabled via --dart-define flags, never in prod builds
├── features/         # one folder per screen/feature (feature-first)
│   └── enrollment/
├── l10n/             # ARB source + generated localization (es by default, detected from device locale)
test/
├── contract/         # repository port contract suites (double + real)
├── unit/             # ViewModel / domain logic
├── widget/            # full-screen tests
├── fakes/             # shared test doubles
└── architecture/      # import boundary compliance
specs/                 # Spec Kit: one directory per feature (spec/plan/tasks/research/contracts)
.specify/              # Spec Kit tooling + the project constitution
```

## Feature-first convention

Each screen/feature lives in its own folder under `features/`, with its View, ViewModel and (when
applicable) its own state types, instead of grouping by technical type (all Views together, all
ViewModels together). `lib/features/enrollment/` is the reference example — review how it's
organized there before creating a new screen.

## Repository ports with a double test contract

Each repository port (`CredentialRepository`, `ConsentRepository`,
`DocumentVerificationRepository`, `CaptureAttemptCounterRepository`) has a contract suite in
`test/contract/` that runs **against both a double and the real implementation**
(`data/dev/*` vs. `data/*`). This guarantees the double used in development/demo never diverges
from the real behavior expected by the ViewModels — see [[Testing]].

## Per-environment configuration

Build-time values (backend URL, Sentry DSN and environment, dev-only flags) live in files under
`env/`, one per launch configuration, read with `--dart-define-from-file` — see
[[Configuration and Environments]].

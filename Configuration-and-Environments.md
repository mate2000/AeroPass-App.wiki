# Configuration and Environments

## Requirements

Flutter (the pinned version is in `.fvmrc`; install [FVM](https://fvm.app/) or match that version
by hand) and Dart, already satisfied if `flutter --version` matches `.fvmrc`.

## Getting started

```bash
flutter pub get
dart run build_runner build --delete-conflicting-outputs   # generates *.freezed.dart, *.g.dart, l10n
flutter analyze                                              # must report zero warnings
flutter test                                                 # full suite, no device needed
```

## Running the app

Build-time values (backend URL, Sentry DSN and environment, dev-only flags) live in `env/` files,
one per launch configuration, read with `--dart-define-from-file`:

```bash
flutter run --dart-define-from-file=env/dev.env           # local backend (see Backend Integration)
flutter run --dart-define-from-file=env/staging.env       # deployed backend, synthetic images only
flutter run --dart-define-from-file=env/dev-offline.env   # dev doubles, no backend
flutter run --dart-define-from-file=env/demo.env          # dev doubles, Sentry `demo` environment
flutter run --release --dart-define-from-file=env/prod.env
```

## The three flavors

See [[Backend Integration]] for the full table (backend, auth, images sent per flavor) and for
`tool/check_release_env.dart`, the CI gate that keeps a `prod` build from shipping with test auth,
plain HTTP, synthetic capture, or shortcut flags.

## VS Code launch configurations

`.vscode/launch.json` defines five configurations, each pointing at its own `env/` file:

| Configuration | What it does |
|---|---|
| `aeropass_app (dev, local backend)` | Debug mode, against a local backend |
| `aeropass_app (dev, offline demo)` | Debug mode with dev doubles, no network |
| `aeropass_app (staging)` | Debug mode against the deployed service, synthetic images |
| `aeropass_app (demo)` | Debug mode with dev doubles, reported to Sentry as `demo` |
| `aeropass_app (prod)` | Release mode, against the deployed service |

## Authentication with Clerk

`staging` and `prod` sign in with Clerk's embedded widget. Set `CLERK_PUBLISHABLE_KEY` in the
corresponding environment file — only the publishable key (`pk_…`); a secret key (`sk_…`) must
never live in the app. See [[Backend Integration]] for details on the in-memory session and the
pending 1.5.0 amendment.

## Running without a backend

The **`aeropass_app (dev, offline demo)`** configuration (`env/dev-offline.env`) wires every port
to a double under `lib/data/dev/`, letting you walk through the whole flow without a backend. A
release build rejects its flags. Document capture (003) still needs a physical device or an
emulator with a camera.

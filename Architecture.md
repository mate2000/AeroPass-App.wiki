# Architecture

## Where this repository fits in AeroPass's overall architecture

The project's architecture document defines a **client layer** made up of the passenger's mobile app
and an airport operator admin panel. This repository implements **only the passenger's mobile app**;
the admin panel is out of its scope.

```mermaid
flowchart LR
    subgraph Client_Layer["Client layer (reference architecture)"]
        App["Passenger mobile app — this repo"]
        Panel["Operator admin panel — out of scope"]
    end
    App -->|"HTTPS + Bearer (Clerk)"| Backend["AeroPass Backend (FastAPI, Vercel)"]
```

See the backend wiki, page
[Architecture](https://github.com/Jcarvajal0810/Aeropass/wiki/Architecture), for the full reference
architecture and its translation to the real serverless stack.

## App layers

The app follows the
[official Flutter architecture guide](https://docs.flutter.dev/app-architecture), reinforced by the
project constitution (`.specify/memory/constitution.md`):

```
View → ViewModel → (Use-case) → Repository → Service
```

```mermaid
flowchart LR
    V[View] --> VM[ViewModel]
    VM --> UC["(Use-case)"]
    UC --> R[Repository]
    R --> S[Service]
    S -.-> API[("Backend API / secure storage / camera")]
```

| Layer | Responsibility | Rules |
|---|---|---|
| **View** | Widget composition only | No business logic, no direct repository/service calls |
| **ViewModel** | One per view; exposes state and `Command` objects for actions | No Flutter import; testable headless |
| **Repository** | Source of truth for a domain model | Returns `Result<T>`, never a DTO or an exception, across layer boundaries |
| **Service** | One per external data source (a REST endpoint, secure storage, the camera) | Stateless |

`test/architecture/import_boundary_test.dart` enforces, at test time, the
View → ViewModel → Repository → Service import direction (without needing a `custom_lint`
dependency for this single rule).

## State management and dependency composition

- **State**: `provider` with `ChangeNotifier` ViewModels.
- **Dependency composition**: happens **once**, in `lib/app/composition_root.dart`, and again at
  route boundaries in `lib/app/router.dart` (`go_router`) — **never** via a service locator.
- **Domain/state types**: sealed classes (`freezed`), not booleans. This avoids the anti-pattern of
  combined boolean flags (`isLoading && !hasError && ...`) to represent states that are actually
  mutually exclusive.

See `lib/features/enrollment/*` as the established pattern before adding a new screen.

## Why these decisions (rationale, not just description)

| Decision | What it prevents |
|---|---|
| `Result<T>` instead of exceptions crossing layers | A `try/catch` in the View hiding business errors the ViewModel should handle explicitly |
| ViewModel with no Flutter import | Presentation logic getting tied to the framework and becoming impossible to test without a `WidgetTester` |
| DI only in `composition_root.dart` and `router.dart` | Instances created "by hand" appearing mid-feature, making it hard to swap a real service for a test double |
| `freezed` (sealed classes) for state | Combinable boolean states that allow impossible combinations (e.g. "loading" and "error" at once) |
| Import boundary test | The layering rule eroding over time without anyone noticing in code review |

## Relationship with the backend

This app is purely a client: it contains no identity, biometrics or credential business logic —
that logic lives in the backend (see [[Backend Integration]] and the backend wiki, page
[Domain Model](https://github.com/Jcarvajal0810/Aeropass/wiki/Domain-Model)). The role of this
app's `Repository`/`Service` layer is exclusively to translate the backend's REST API into Dart
models and to handle network/storage/camera errors.

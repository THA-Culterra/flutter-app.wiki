This section documents the most important architecture decisions made for Culterra, explaining the context, chosen solution, status, and consequences. These decisions influence the system’s structure, quality attributes, and development process.

## ADR 1: Use Flutter for Cross-Platform Mobile and Web Development

**Context:**

The app targets multiple platforms (iOS, Android) and requires a unified codebase to minimise maintenance effort and speed up development. Team members have experience in Flutter and Dart.

**Decision:**

Adopt Flutter as the primary framework to build a single codebase supporting all target platforms.

**Status:**

Accepted

**Consequences:**

- Positive:
    - Accelerated development and easier feature parity across platforms.
    - Rich ecosystem and active community support.
    - Consistent UI/UX experience.
- Negative:
    - Flutter web support is still maturing, potential limitations on some browsers.
    - Larger app bundle size compared to native apps.
- Neutral:
    - Requires developers to learn Dart and Flutter paradigms.

## ADR 2: Use Firebase as Backend-as-a-Service

**Context:**

Culterra requires real-time cloud database, authentication, and hosting without maintaining custom backend infrastructure.

**Decision:**

Use Firebase (Firestore, Authentication, Hosting) for all backend services.

**Status:**

Accepted

**Consequences:**

- Positive:
    - Fully managed backend, reduces operational overhead.
    - Built-in support for authentication and realtime database.
    - Seamless Flutter integration.
- Negative:
    - Potential vendor lock-in.
    - Pricing depends on usage and could increase with scale.
- Neutral:
    - Limits on complex querying compared to relational databases.

## ADR 3: Adopt Provider for State Management

**Context:**

Need a scalable and maintainable solution for managing app state across screens and asynchronous data operations.

**Decision:**

Use Provider package for state management with `ChangeNotifier` to handle UI state and business logic separation.

**Status:**

Accepted

**Consequences:**

- Positive:
    - Simple integration with Flutter widgets.
    - Supports reactive UI updates and clean separation of concerns.
    - Easy to test business logic in isolation.
- Negative:
    - Requires discipline to avoid state overexposure or deeply nested providers.
- Neutral:
    - May be replaced in the future with more advanced solutions if needed.

## ADR 4: Use Repository Pattern to Abstract Firebase Access

**Context:**

To keep UI components decoupled from Firebase APIs and facilitate testing and future backend changes.

**Decision:**

Implement a `FirebaseRepository` class to handle all Firestore interactions and expose clean interfaces to UI.

**Status:**

Accepted

**Consequences:**

- Positive:
    - Improves modularity and testability.
    - Enables easier swapping of backend services if needed.
- Negative:
    - Additional layer of abstraction adds minor complexity.
- Neutral:
    - Requires maintenance alongside evolving Firebase SDK.

## ADR 5: Error Handling via Unified UI State Model

**Context:**

Need a consistent way to handle loading, success, and error states across asynchronous UI components.

**Decision:**

Define a UI state model (e.g., enum or sealed class) propagated via Provider to communicate loading, error, and success to UI widgets.

**Status:**

Accepted

**Consequences:**

- Positive:
    - Simplifies UI logic by centralizing error handling.
    - Improves user experience with consistent feedback.
- Negative:
    - UI state can become complex if many states are added without clear management.
- Neutral:
    - Compatible with Flutter’s reactive UI model.
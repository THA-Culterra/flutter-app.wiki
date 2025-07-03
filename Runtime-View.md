This section explains how the Culterra app behaves at runtime through key scenarios. It focuses on representative features that illustrate interaction between major building blocks, such as screen modules and the Firebase repository.

## 6.1 Scenario 1: App Launch and Home Navigation

**Goal:** When the user launches the app, the system determines whether to show onboarding, login, or the home screen, based on persistent app state and authentication status.

![Scenario 1.png](Documentation%202232a775ca6f8085a136d6f763e716dc/Scenario_1.png)

**Steps:**

1. User launches the app.
2. `main.dart` initialises Firebase and other dependencies.
3. `SplashScreen` is shown.
4. The app checks local preferences (via `SharedPreferences`) to determine:
    - Has the user completed the onboarding flow?
5. If not completed → navigate to `OnboardingScreen`.
6. If onboarding is completed → proceed to login check.
7. The app checks whether the user is already authenticated (e.g., using `FirebaseAuth`).
8. If the user is **not logged in** → navigate to `LoginScreen`.
9. If the user is **logged in** → navigate to `HomeScreen`.

**Involved Components:**

- `/main.dart`
- `/screens/Splash/`
- `/screens/Onboarding/`
- `/screens/Login/`
- `/screens/Home/`
- Local preferences under `core/`
- Firebase Authentication

**Architectural Notes:**

- The app follows a clean startup flow:
    - Preference-driven onboarding routing
    - Authentication-based login routing
- Login status is checked through `FirebaseAuth.currentUser`
- UI transitions are handled via centralised routing logic using `Navigator`

## 6.2 Scenario 2: Exploring a Country via the Interactive Map

**Goal:** A user taps on a country in the world map and views detailed cultural information if it’s available.

![Scenario 2.png](Documentation%202232a775ca6f8085a136d6f763e716dc/Scenario_2.png)

**Steps:**

1. User navigates to `MapScreen` from `HomeScreen`.
2. `MapScreen` loads a list of country codes for which cultural data exists (e.g., `['EG', 'DE', 'KR']`).
3. The map is rendered with countries that have data **highlighted** (e.g., with full opacity).
4. User taps a highlighted country (e.g., `"EG"` for Egypt).
5. App navigates to `CountryScreen` and passes the country ID (`'EG'`).
6. `CountryScreen` calls `FirebaseRepository.getCountryById('EG')`.
7. JSON data is fetched from Firestore, decoded into models (from `/screens/Data/`).
8. Structured cultural content is displayed in UI categories.

**Involved Components:**

- `/screens/Home/`
- `/screens/Map/`
- `/screens/Country/`
- `/services/firebase_repository/`
- `/screens/Data/` (models only)
- `/screens/Widgets/` (for UI components)

**Architectural Notes:**

- Runtime interaction spans three major feature modules.
- Firestore access is abstracted via a repository for cleaner logic.
- Two-letter ISO codes are used for country lookup and identification.

## 6.3 Scenario 3: Handling Firestore Access Failure

**Goal:** Gracefully handle data-fetching failures using a UI-driven state mechanism managed via Provider.

![Scenario 3.png](Documentation%202232a775ca6f8085a136d6f763e716dc/Scenario_3.png)

**Steps:**

1. The user selects a country on the map.
2. The `CountryScreen` accesses a `ChangeNotifier` that manages the country’s UI state.
3. Upon country selection, the notifier:
    - Sets `uiState = Loading`
    - Calls `FirebaseRepository.getCountryById('EG')`
4. If the Firestore request is successful:
    - The notifier parses the JSON and sets `uiState = Success(data)`
5. If the Firestore request fails (e.g., no internet or document not found):
    - The exception is caught inside the repository
    - The notifier updates the state to `uiState = Error(message)`
6. `CountryScreen` listens to `uiState` via `Consumer`, and conditionally renders:
    - Loading indicator if `Loading`
    - Country details if `Success`
    - Error widget or retry option if `Error`

**Involved Components:**

- `/screens/Country/` (UI screen)
- `CountryViewModel` (or similar `ChangeNotifier`)
- `uiState` enum or sealed class (e.g., `Loading`, `Success(Model)`, `Error(Code)`)
- `FirebaseRepository`
- Provider package

**Architectural Notes:**

- Business logic (data fetching, state management) is isolated in the ViewModel.
- UI layer is reactive and declarative, observing only the relevant parts of state.
- Promotes maintainability and testability of both logic and UI.
- Allows consistent error handling and user experience across screens.

## 6.4 Scenario 4: Rendering Cultural Data by Category

**Goal:** Display country-specific cultural information grouped by categories like food, behavior, language, etc.

**Steps:**

1. After successfully fetching a country’s JSON, the data is parsed into models from `/screens/Data/`.
2. Categories are extracted (e.g., `"Food"`, `"Cinema"`, `"Music"`).
3. `CountryScreen` iterates over these categories and builds UI using reusable widgets from `Widgets/`.
4. Each section displays data in card-like or expandable elements.
5. User scrolls to explore each category of cultural insight.

**Involved Components:**

- `/screens/Country/`
- `/screens/Data/` (data model classes)
- `/screens/Widgets/` (for display components)

**Architectural Notes:**

- Data models are cleanly separated from UI.
- Widgets are reusable and easy to maintain.
- New categories can be added without changing existing logic.
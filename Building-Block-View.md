This section presents the static decomposition of the Culterra mobile application into its main building blocks. It helps understand how the app is structured logically and modularly, without getting into the details of specific implementation files.


## 5.1 Level 1: Whitebox Overall System

### Diagram (Textual Overview)

![SourceCode Architecture.png](Documentation%202232a775ca6f8085a136d6f763e716dc/SourceCode_Architecture.png)

The project is structured using a **feature-based folder layout** inside `/lib/screens`, which promotes clarity, modularity, and ease of team collaboration. Each feature (e.g., country view, login, onboarding) has its own folder, making development and maintenance manageable. Cross-feature reusable components are kept in a dedicated `Widgets` folder, while shared logic/resources live in `core/`.


### Contained Building Blocks (Black Boxes)

| Name | Responsibility | Interfaces | Code Location |
| --- | --- | --- | --- |
| `screens/Country` | Displays cultural content of selected countries | Reads from Firebase via service layer | `/lib/screens/Country` |
| `screens/Data` | Displays list of available country data | Country list loading and filtering | `/lib/screens/Data` |
| `screens/Home` | Home page with entry navigation | Navigation controller | `/lib/screens/Home` |
| `screens/Login` | User login interface (if used) | User auth handling (if applicable) | `/lib/screens/Login` |
| `screens/Onboarding` | First-time user onboarding flow | Local storage/config checks | `/lib/screens/Onboarding` |
| `screens/Profile` | User profile display | Reads static user data (non-auth) | `/lib/screens/Profile` |
| `screens/Splash` | App splash screen with initial loading logic | Triggers onboarding or home | `/lib/screens/Splash` |
| `screens/Widgets` | Reusable UI widgets (e.g. buttons, cards, components) | Imported across all other screens | `/lib/screens/Widgets` |
| `core/` | App-wide constants, assets, configurations, helpers | Used globally | `/lib/core` |


## 5.2 Level 2: Whiteboxes of Key Components

### 5.2.1 Whitebox: `screens/Country`

| **Purpose/Responsibility** | Presents the cultural information of a selected country. Organizes content into categories (e.g. food, behavior). |
| --- | --- |
| **Interface(s)** | - Accepts country ID as input from map or list screen- Reads data from Firestore- Displays UI elements |
| **Directory** | `/lib/screens/Country` |
| **Quality Characteristics** | Clear structure by category; scalable for additional cultural topics |


### 5.2.2 Whitebox: `screens/Data`

| **Purpose/Responsibility** | Displays a list of countries and metadata, acts as data selection point for user navigation. |
| --- | --- |
| **Interface(s)** | - Queries Firestore for all countries- Handles user selection- Navigates to Country screen |
| **Directory** | `/lib/screens/Data` |
| **Open Issues** | Future performance optimizations may be needed for a large number of countries |


### 5.2.3 Whitebox: `core/`

| **Purpose/Responsibility** | Contains assets, constants, configuration files, helper functions, etc., shared across the application. |
| --- | --- |
| **Interface(s)** | - Provides constants to all screens- Supplies helper methods and asset references |
| **Directory** | `/lib/core` |
| **Performance** | Not performance-critical but ensures consistency and maintainability |
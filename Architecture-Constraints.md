# 2. Architecture Constraints

This section outlines the constraints that shaped the design and development of the Culterra mobile application. These constraints stem from technical choices, institutional requirements, and team organization.

| Type | Constraint | Explanation |
| --- | --- | --- |
| **Technical** | Mobile app must be built with **Flutter** | Flutter enables efficient cross-platform development (Android & iOS) and aligns with the team's existing skillset. |
| **Technical** | **Firebase Firestore** is the required backend | Chosen for its scalability, real-time syncing, and ease of integration with Flutter. No custom backend is used. |
| **Organizational** | **No external APIs** for cultural data | All cultural content must be manually collected from real contributors (e.g. locals, international students) to ensure authenticity. |
| **Organizational** | Must follow **arc42 documentation** | Required by the supervising professor for academic evaluation and architectural clarity. |
| **Team Structure** | Team members are **developers with specific organizational roles** (e.g., UI/UX, documentation, architecture) | Responsibilities were distributed internally, enabling agility and shared ownership. |
| **Development Environment** | Mixed platforms: **MacBooks (Apple Silicon)**and **Windows devices** | Required cross-platform compatibility in tooling and emulator use. iOS builds were handled on macOS; Android on both. |
| **Version Control** | **Git with GitHub**, using feature-branch workflow | Ensured collaboration, versioning, and clean merge practices. |
| **Language** | App must support **English** as the primary language. internationalization is a feature. | Ensures accessibility for a global user base. Multilingual support may be added in future releases. |
| **Time Constraint** | Development limited to a **single academic semester** | Architecture had to be simple, focused, and deliverable within the timeframe. No long-term features were prioritized. |

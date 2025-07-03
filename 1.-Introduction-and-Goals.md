# 1. Introduction and Goals

Culterra is a mobile application built to promote intercultural understanding by enabling users to explore and learn about cultures from around the world. The app presents cultural information per country based on original contributions from locals and international students, with data stored in Firebase Firestore. A key feature is an interactive world map that allows users to visually navigate and select countries to discover more about their cultural profiles.

The architectural focus is on ensuring a flexible, maintainable, and scalable structure that supports content integrity and a smooth user experience. Since the app uses custom-sourced cultural data and avoids generic third-party APIs, preserving the quality and organization of that data is essential.

---

## 1.1 Requirements Overview

| Functional Requirement | Description |
| --- | --- |
| Cultural Profiles | Provide unique cultural content (e.g., customs, traditions, food, behaviors) for each country, written or verified by real locals or international students. |
| Interactive World Map | Allow users to browse a world map and select countries to access their respective cultural content. |
| Country Search & Filter | Let users search and filter countries by region, name, or cultural category. |
| Contribution Tracking | Track how many users contributed to each culture, and display this to show the community's engagement. |

**Driving Forces:**

- Delivering trustworthy and rich cultural content.
- Presenting content in a visual, engaging format through a map interface.
- Building an application based on real-world insights, not aggregated statistics.
- Enabling flexible future updates to cultural content and visual presentation.

**Requirements Source:**

- Defined by the core Culterra team (THA project).
- Based on discussions with international students and internal user testing sessions.

---

## 1.2 Quality Goals

| Priority | Quality Goal | Scenario Example |
| --- | --- | --- |
| 1 | Data Integrity | Content added to Firestore should follow a consistent schema and structure to ensure accuracy and trustworthiness. |
| 2 | Usability | Users must be able to select a country on the map and quickly find cultural content without requiring a tutorial. |
| 3 | Modifiability | Adding a new cultural dimension (e.g., festivals or etiquette) should only require adding data and minimal UI adjustment. |
| 4 | Scalability | The system must handle dozens of countries and thousands of user contributions without performance degradation. |
| 5 | Maintainability | Developers should be able to understand and update the codebase (especially Firestore schema and map integration) with ease. |

---

## 1.3 Stakeholders

| Role | Name/Group | Expectation on Architecture |
| --- | --- | --- |
| Product Owner | Samy Mehdid (Project Lead) | Clear separation of concerns, scalable structure, easy addition of content and features. |
| Developers | All Team Members | Well-structured project folders, reusable components, easy integration with Firestore. |
| End Users | Travel lovers & culture enthusiasts | Quick access to high-quality, culturally rich content through an intuitive UI. |
| Cultural Contributors | Locals and international students | Assurance their contributions are respected, structured, and visible in the app. |
| Academic Supervisor | Prof. Dr. Jens Lauterbach | Clean documentation aligned with arc42, good architectural reasoning, traceability of decisions. |

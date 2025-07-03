This section describes the technical infrastructure on which Culterra is developed and executed, including development environments, runtime environments (mobile/web), and backend services like Firebase. Although the system is not distributed across multiple servers, it relies on cloud infrastructure (Firebase) for storage and data access.

## 7.1 Infrastructure Level 1

### Infrastructure Overview Diagram

![Infastructure Overview-2.png](Documentation%202232a775ca6f8085a136d6f763e716dc/Infastructure_Overview-2.png)

### Motivation

- Culterra is designed as a **cross-platform Flutter application** targeting mobile (iOS, Android) and web platforms.
- It is backed by **Firebase** as a backend-as-a-service, providing hosting, Firestore (NoSQL database), and authentication.
- The development team uses a mix of **macOS and Windows** machines, connected via GitHub.
- No custom servers or distributed hardware are involved.

### Quality and Performance Features

- **Scalability:** Firebase automatically handles scaling and performance.
- **Cross-platform compatibility:** Flutter enables uniform UI/UX across iOS, Android, and Web.
- **Responsiveness:** Data is loaded asynchronously using Provider-based state management.
- **Low latency:** Direct access to Firestore ensures quick data access, assuming network availability.

### Mapping of Software Building Blocks

| Building Block | Infrastructure Element |
| --- | --- |
| `/lib/screens/*` | Runs on user device (mobile/web) |
| `/lib/services/firebase_repo/` | Communicates with Firebase backend |
| Firebase Firestore | Hosted by Google Cloud |
| Authentication logic | Handled by Firebase Auth service |
| Developer source code | Developed locally on macOS/Windows |
| GitHub Repository | Shared code and CI/CD |

## 7.2 Infrastructure Level 2

Since the infrastructure is not deeply layered or distributed, there is **no need for Level 2 diagrams** at this point. However, if in the future the app adopts multiple backend services (AI modules and Gamification server), this section can be expanded to reflect them.
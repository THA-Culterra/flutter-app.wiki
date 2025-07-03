# 3. Context and Scope

The Culterra system enables users to explore cultural information through a mobile app, where the data is sourced directly from international students and locals. The system also provides a way for contributors to submit cultural insights, which are stored in Firebase Firestore.

Culterra interacts with human users on the front end and Firebase on the backend. No third-party APIs or external IT systems are involved.

## 3.1 Business Context

This view shows how Culterra, as a black box, interacts with external stakeholders in terms of domain-specific input and output.

### Business Context Table

**System: Culterra Mobile App**

| Communication Partner | Inputs to System | Outputs from System |
| --- | --- | --- |
| End Users (App Users) | Country selection, filter queries, map interactions | Cultural data per country, metadata (e.g., contributor count) |
| Cultural Contributors | Submitted cultural content via interviews/questionnaires | Display of their contributions in the app |
| Project Team (Internal) | Manual insertion or update of country data in Firestore | Immediate availability of updated data in the app |
| University Supervisor | Feedback or corrections for documentation or content review | Architecture insights, documentation access |

> Note: Contributors don’t interact directly with the app in the current version but provide data via internal structured interviews or forms.
> 

### Explanation

All cultural data is gathered manually through collaboration with contributors (primarily international students) and inserted into Firebase by the team. Therefore, the system does not process direct external data inputs other than user navigation and app interactions.

## 3.2 Technical Context

Culterra operates as a mobile Flutter application that interacts with Firebase services over the internet. The Firebase suite used includes Firestore (database) and Firebase Storage (optional for media), with no third-party API dependencies.

### Technical Context Diagram

![Technical Context diagram.png](Documentation%202232a775ca6f8085a136d6f763e716dc/Technical_Context_diagram.png)

### Technical Mapping Table

| Data Type | Channel/Medium | Direction | Notes |
| --- | --- | --- | --- |
| Country cultural data | HTTPS (Firebase Firestore SDK) | Read | Pulled when a user selects a country |
| Contributor inputs (internally) | Firebase Console or CSV import | Write | Uploaded by project team manually |
| User interactions (UI input) | Device touch input, gestures | Local → Cloud | Used to filter and request cultural data |
| Static map and app assets | Local asset storage | Local only | Bundled with the app at build time |

> No external APIs, webhooks, or third-party authentication services are used.
> 
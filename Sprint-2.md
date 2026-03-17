# Sprint 2 – App Implementation

## 1. Introduction

In Sprint 2, we focused on implementing the core mobile application features of **Wheels**, together with the analytics support required to answer selected business questions.  
This sprint includes the implementation of views, architectural decisions, analytics pipeline design, and mobile functionalities related to sensing, context-awareness, smart behavior, authentication, and external services.

---

## 2. Implemented Business Questions

In this sprint, we implemented the following business questions selected from Sprint 1. These questions are integrated into the analytics system and directly support product improvement and user experience optimization.


**Implementation summary:**  
We use device location and geocoding services to infer meaningful places and support ride publication and recommendation features.

> **Note:** If any business question was adjusted after feedback from Sprint 1, the changes should be explicitly documented here, as requested by the deliverable. :contentReference[oaicite:2]{index=2}

---

## 3. Analytics Pipeline

The analytics pipeline was designed to capture mobile events, transform them into useful behavioral information, and support the implemented business questions.

### 3.1 Pipeline Overview

The pipeline starts in the mobile app, where relevant events are captured, such as:
- app usage timestamps
- ride creation events
- ride cancellation events
- booking confirmations
- payment attempts
- location-based publishing suggestions
- notification interactions

These events are then sent to backend/cloud services, stored, processed, and later used to answer business questions and support smart/context-aware features.

### 3.2 Analytics Pipeline Diagram

![Analytics Pipeline](PLACEHOLDER_ANALYTICS_PIPELINE_IMAGE)

### 3.3 Pipeline Rationale

We designed the analytics pipeline to support both operational app functionality and data-driven improvements.  
This pipeline allows us to:
- collect events directly from the mobile interface,
- centralize them in cloud services,
- process them to identify patterns,
- and use the results to improve user experience through reminders, suggestions, and adaptive behavior.

This design was chosen because it keeps analytics integrated with the application flow while remaining scalable and easy to maintain.

---

## 4. Architectural Design

The architecture of Wheels was designed to support modularity, maintainability, and scalability.  
The application follows a **feature-based modular structure** combined with a **layered design inspired by Clean Architecture**, where each feature is divided into:
- **presentation**
- **domain**
- **data**

This separation allows us to isolate UI logic, business logic, and data access responsibilities.

---

### 4.1 General Architecture Diagram

![Architecture diagram](https://github.com/user-attachments/assets/3be692b7-5678-4a0d-9348-b36d8ab5643a)

#### Rationale

Wheels follows a **client-cloud architecture**.  
The mobile app is developed in Flutter and communicates with cloud-based backend services. Firebase is used to simplify backend operations such as authentication, database access, cloud functions, notifications, and analytics integration.

This architecture was selected because:
- it accelerates development,
- reduces backend complexity,
- supports mobile scalability,
- and allows seamless integration with authentication, payments, notifications, and analytics services.

---

### 4.2 Components Diagram

![Components diagram](https://github.com/user-attachments/assets/359cecfb-91ef-4db2-bb21-ec80690a16d8)

#### Rationale

The application is organized by **features**, such as authentication, rides, payments, reviews, notifications, trust, profile, and chat.  
Each feature is internally divided into:
- **presentation layer**
- **domain layer**
- **data layer**

In addition, the application includes shared global modules such as:
- `app`
- `router`
- `shared`
- `theme`

This modular approach improves:
- maintainability,
- team collaboration,
- feature isolation,
- and future extensibility.

---

## 5. Architectural Patterns and Tactics

The architecture includes the following patterns and tactics.

### 5.1 Architectural Style
- **Feature-Based Modularization**
- **Layered Architecture inspired by Clean Architecture**

### 5.2 Design Patterns Used
The following design patterns were implemented where appropriate:


---

### 5.3 Quality Tactics
The following tactics support important quality attributes:

- **Modifiability:** feature separation and layered design make changes easier.
- **Scalability:** Firebase services support growth without a custom server-heavy setup.
- **Reusability:** shared widgets, theme, and common utilities reduce duplication.
- **Security:** authentication and device/session controls protect user access.
- **Availability:** cloud services and local handling mechanisms support continuity during failures or connectivity issues.

---

## 6. Implemented Features

The following features were implemented in Sprint 2.

### 6.1 Authentication Features
- Institutional login
- Session persistence
- New device detection
- Security alerts
- Role-based behavior
- Passenger/Driver switch

### 6.2 Sensor-Based Features
- GPS ride tracking
- Origin autocomplete when publishing a ride
- Detection of relevant places such as home or university

### 6.3 Type 2 Features
- Search and ranking by relevance
- Cancellation/confirmation reminders
- Notifications at habitual usage hours

### 6.4 Context-Aware Features
- Low-battery tracking mode
- Payment flow handling during internet loss
- Session recovery and continuity after app closure or device changes

### 6.5 Smart Features
- Intelligent ranking of ride results
- Reliability score and penalties
- Badges and rewards for frequent drivers

### 6.6 External Services
- Maps / geocoding API
- Payment gateway
- Push notification service

---

## 7. Mapping Between Required Functionalities and Implemented Features

The deliverable requires at least one implemented functionality per platform for: sensor usage, type 2 question support, context-aware behavior, smart feature, authentication, and external service. :contentReference[oaicite:3]{index=3}

| Required Category | Implemented Feature |
|---|---|
| Sensor | GPS ride tracking / origin autocomplete |
| Type 2 | Cancellation reminders / relevance ranking / habitual-hour notifications |
| Context aware | Internet-loss handling in payment / session recovery |
| Smart | Reliability score and penalties |
| Authentication | Institutional login / new device detection |
| External service | Payment gateway / maps API / push notifications |

---

## 8. Implemented Views

The sprint also includes the implementation of the main views required for the supported features.

### Views implemented
- Login view
- Ride search view
- Ride publishing view
- Booking/payment view
- Notifications view
- Profile view
- Driver/passenger switch view
- Trust/reliability view

> Each team member should be able to explain at least one implemented view during the Viva. :contentReference[oaicite:4]{index=4}

---

## 9. Implementation Notes

The implementation follows the designed architecture and reuses the same structural rules across features:
- presentation handles UI and interaction,
- domain handles business logic and use cases,
- data handles repositories and external/cloud access.

This consistency improves clarity in the codebase and supports future extension of the app.

---

## 10. Team Distribution for Viva Voce

---

## 11. Conclusion

Sprint 2 allowed us to transform the conceptual work from Sprint 1 into an implemented mobile solution.  
We designed and implemented the analytics pipeline, selected and answered business questions, defined a modular architecture, and developed the required features and views needed for the Viva Voce.

The result is a structured, extensible, and data-driven implementation of Wheels that connects user experience, analytics, and architecture in a coherent way.

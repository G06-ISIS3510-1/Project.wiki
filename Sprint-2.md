# Sprint 2 – App Implementation

## Introduction

In Sprint 2, we focused on implementing the core mobile application features of **Wheels**, together with the analytics support required to answer selected business questions.  
This sprint includes the implementation of views, architectural decisions, analytics pipeline design, and mobile functionalities related to sensing, context-awareness, smart behavior, authentication, and external services.

---

## 1. Implemented Business Questions

In this sprint, we implemented the following business questions selected from Sprint 1. These questions are integrated into the analytics system and directly support product improvement and user experience optimization.


### Headline

| № | Business question | Type | Implementation View | Responsible |
| :--- | :--- | :--- | :--- | :--- |
| 1 | Q1. How many new users our app has each week? | Type 1 | Analytics Dashboard |Jorge|
| 2 | Q4. Which time is the user using the app more frequently? | Type 2 | Analytics Dashboard, App | Martín |
| 3 | Q6. How frequently does a user cancels his/her rides? | Type 2 | Analytics Dashboard, App | Andrés |
| 4 | Q10. What percentage of users use the rating system after a ride? | Type 3| Analytics Dashboard | Mauricio |
| 5 | Q12. Which drivers complete the most amount of rides? | Type 4 | Analytics Dashboard |Raul|
| 6 | Q13. Which are the most frequent destinations of a user? | Type * (2 and 4) | Analytics Dashboard |Samara|


---

## 2. Analytics Pipeline

The analytics pipeline was designed to capture mobile events, transform them into useful behavioral information, and support the implemented business questions.

### 2.1 Pipeline Overview
The analytics pipeline is designed to capture high-impact mobile events, transforming raw user behavior into actionable insights that power the app’s smart features. 

The architecture follows a streamlined **6-stage flow**:

1. **Data Sources:** Real-time tracking of user interactions (searches, views, bookings, and cancellations).
2. **Firebase Analytics:** Ingestion and logging of specific events (`search_performed`, `ride_booked`).
3. **Cloud Firestore:** Centralized persistence of users, rides, and event logs.
4. **Cloud Functions:** Serverless processing to identify patterns and calculate metrics (top routes, peak hours).
5. **Aggregated Insights:** Synthesis of processed data into high-level business logic.
6. **App & Dashboard:** Value delivery via smart recommendations and usage metrics.

---

### 2.2 Analytics Pipeline Diagram

<img width="1024" height="559" alt="image" src="https://github.com/user-attachments/assets/55a9ba7d-449b-42b1-a232-fdeb921883a5" />

### 2.3 Pipeline Rationale

The architecture was chosen to bridge the gap between **raw operational data** and **actionable business intelligence**. By decoupling the storage, transformation, and visualization phases, we achieve three key objectives:

* **Automated Extraction:** Using a **Power Query extension**, data is pulled directly from **Cloud Firestore**, eliminating manual exports and ensuring data consistency.
* **Efficient Transformation:** **Power Query** acts as the processing engine, filtering and cleaning raw event logs into structured datasets optimized for analysis.
* **Seamless Visualization:** The processed data is pushed to **Looker Studio**, allowing for real-time monitoring of usage metrics and behavior insights through dynamic dashboards.

## Execution Flow

1.  **Data Ingestion:** User interactions (searches, bookings) are stored as raw documents in **Cloud Firestore**.
2.  **Extraction:** The **Power Query extension** connects to Firestore to retrieve the required collections.
3.  **Transformation:** Data is filtered and shaped within **Power Query** to isolate key metrics like top routes and peak hours.
4.  **Loading:** The refined dataset is connected to **Looker Studio**.
5.  **Visualization:** Final dashboards display aggregated insights and behavior metrics for stakeholders.


## Key Benefits

* **Data Integrity:** Direct extraction from Firestore reduces the risk of human error during data handling.
* **Resource Efficiency:** Using Power Query for filtering ensures that only relevant data is processed, reducing overhead in the final reporting layer.
* **Enhanced Decision Making:** **Looker Studio** provides a high-level view of app performance, turning raw logs into strategic behavior insights.
* **Low Maintenance:** The pipeline leverages existing BI tools, avoiding the need for complex custom backend processing code.
* **Scalability:** The workflow supports increasing data volumes by utilizing the native processing power of the Looker and Power Query ecosystems.

---

## 3. Architectural Design

The architecture of Wheels was designed to support modularity, maintainability, and scalability.  
The application follows a **feature-based modular structure** combined with a **layered design inspired by Clean Architecture**, where each feature is divided into:
- **presentation**
- **domain**
- **data**

This separation allows us to isolate UI logic, business logic, and data access responsibilities.

---

### 3.1 General Architecture Diagram

The architectural Style used was inspired by Layered Architecture in Clean Architecture

<img width="3300" alt="General arch" src="https://github.com/user-attachments/assets/bc98ed22-9200-4131-8f90-83acf4d39754" />

#### Rationale

This diagram represents the architecture of the Wheels app following a clean architecture approach, where responsibilities are clearly separated into layers to improve maintainability and scalability. 

- The presentation layer handles user interaction.
- The domain layer contains the core business logic.
- The data layer manages communication with external services and data sources. 

This separation ensures that changes in the UI or backend services do not directly affect the core logic of the application.

The mobile app, developed using Flutter and Kotlin, communicates with cloud-based backend services through the data layer. 

- Firebase is used as the main backend solution, providing services such as authentication, database management (Cloud Firestore), and support for notifications and analytics, which simplifies development by avoiding the need to build a custom backend. 
- Third-party platforms like Mercado Pago are integrated for handling payments, while map services are planned for future integration to support route visualization and navigation features.

This architecture was selected because it accelerates development by leveraging managed services, reduces backend complexity by outsourcing infrastructure concerns to Firebase, supports scalability as the number of users grows, and enables seamless integration of key functionalities such as authentication, payments, notifications, and analytics, all while maintaining a clean and modular structure.

### 3.2 Low-level Architecture Diagram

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

### 3.3 Components Diagram
<img width="1814" height="1243" alt="image" src="https://github.com/user-attachments/assets/c72a66cc-01a0-4aaa-9fb3-875cb6900f5c" />

#### Rationale
The Wheels Components Diagram illustrates the modular organization of the system and how the mobile client functionalities integrate with cloud services and external providers. This design is based on the following architectural pillars:

Modular Decoupling via Interfaces: The mobile application is partitioned into independent logical components (Authentication, Rides, Payments, etc.). Each component exposes provided interfaces (such as Login, Search, Book) that define user entry points, while relying on required interfaces to communicate with the backend. This ensures that business logic remains isolated from infrastructure concerns.

Firebase Ecosystem Integration: The architecture leverages a dependency model toward managed services to accelerate development and guarantee high availability:
 - Auth & Cloud Firestore: Manage identity and real-time data persistence.
 - Cloud Functions: Act as the serverless logic engine, processing asynchronous events such as payment validation or reliability score calculations.
 - Firebase Analytics: Centralizes event ingestion to feed the data pipeline described in previous sections.

External Services Abstraction: The system delegates specialized tasks to third-party platforms via specific connectors:
 - Maps / Geocoding: Handles route management and geospatial positioning.
 - Payment Gateway (Mercado Pago): Processes secure financial transactions, ensuring PCI-DSS compliance without increasing the complexity of the app's core.

Scalability & Maintainability: By separating components by responsibility (Single Responsibility Principle at the component level), it is possible to update or replace the logic of a single module (e.g., switching map providers or the analytics engine) with minimal impact on the rest of the mobile ecosystem.

---


### 3.4 Design Patterns Used

To keep the application consistent and easy to maintain across platforms, we followed a shared high-level approach based on **clean architecture combined with a feature-based structure**. The development was divided between Kotlin and Flutter, aiming to provide the same core functionalities on both platforms. When platform-specific differences appeared, we selected design patterns that reduce coupling, improve testability, and make future changes safer and easier to implement.

To accelerate development and ensure reliability, we rely on third-party managed services. In particular, Firebase is used to handle key backend functionalities such as authentication, database management (Firestore), storage, and analytics through well-established and scalable SDKs. This allows the team to focus on building the core features of the app rather than managing infrastructure.

Wuth this approach, the mobile clients focus on user interaction and core logic, while Firebase supports identity, data management, and analytics, resulting in a clean separation of responsibilities and a solid foundation for future growth.

Each diagram includes its rationale, showing how the clients handle the UI while Firebase manages authentication, data, and analytics, ensuring clear separation, consistency, and scalability.

#### 3.4.1 Design patterns in Flutter
##### 3.4.1.1 Martín Del Gordo - Provider pattern
<img width="1081" alt="provider_pattern" src="https://github.com/user-attachments/assets/b4458a8d-c9a0-48e7-bc47-f5402ec9a3a8" />

The implemented design follows the Provider pattern using Riverpod as the state management solution for the analytics feature. This pattern decouples the presentation layer from the data and business logic, ensuring that UI components do not directly interact with Firebase services. Instead, the AdminDashboard consumes reactive providers such as `adminUsersProvider` and `engagementSummaryProvider`, which act as intermediaries between the interface and the data source.

In this implementation, providers are responsible for exposing reactive state derived from Firestore, while the core business logic is encapsulated in the `EngagementService`. This service handles tasks such as tracking user activity, computing engagement metrics over the last 30 days, and preparing the data used for visualization. By centralizing this logic, the system avoids duplicating responsibilities across the UI and maintains a clear separation of concerns.

The Provider pattern also enables a reactive data flow within the application. When changes occur in Firestore, the corresponding providers emit updated state, triggering automatic UI rebuilds. This allows components like the admin analytics dashboard and its bar chart to stay synchronized with real-time data without manual refresh logic.

Overall, this approach improves maintainability, scalability, and testability. Changes to data sources or business rules can be implemented within the service layer without affecting the UI, and additional features—such as personalized notifications based on engagement patterns—can be integrated seamlessly on top of the existing architecture.

##### 3.4.1.2 Jorge Bustamante - Observer pattern
<img width="1081" alt="observer_pattern" src="https://github.com/user-attachments/assets/0f7b2d5c-b90b-4695-ba66-fa00e9702971" />

(It’s a bit of a deep dive, please feel free to zoom in for a closer look)


I used the Observer pattern in the payments feature because the payment result is not known immediately after the user interacts with Mercado Pago. Even if Mercado Pago redirects the app to a success, pending, or failure URL, that redirect is not the final source of truth. The real confirmed result comes later from the backend, after Mercado Pago sends webhook events and the backend updates Firestore. Because of that, the frontend needs a way to react automatically whenever the payment state changes in the database.

That is why the app subscribes to Firestore payment updates through `snapshots()` and keeps the `PaymentNotifier` listening to those changes. In this design, Firestore acts as the observed subject, `PaymentNotifier` acts as the observer that receives updates, and the UI observes the notifier state through Riverpod. When the payment document changes, the notifier maps the backend status into UI state and the screen rebuilds automatically. This makes the flow reactive, consistent, and safer than relying only on browser redirects.

I used this approach in the payments feature because payments are asynchronous by nature and require backend validation. The Observer pattern fits very well here: it keeps the UI synchronized with real payment confirmation, reduces manual refresh logic, and ensures the app reflects the final backend-approved status. In short, it improves reliability, user experience, and architectural clarity by separating payment processing from payment state observation.

---

#####  3.4.1.2 Raúl - Observer Design Pattern
<img width="1648" alt="image" src="https://github.com/user-attachments/assets/1f0239a5-1ce6-4108-9f07-5fe67ace3e9c" />

#### Overview
Instead of manually orchestrating UI updates across the application, a centralized controller (`ThemeController`) maintains the state and notifies all subscribed components whenever a change occurs.

#### Rationale
The application requires global UI updates without tightly coupling components. By using the Observer Pattern:
* **Single Source of Truth:** `ThemeController` manages the state.
* **Multiple Observers:** Various components listen to this state simultaneously.
* **Automatic Propagation:** When the state changes, all observers update instantly.

#### Execution Flow

1.  **User Action:** User interacts with the UI (e.g., selects a theme in the `AppNavigationDrawer`).
2.  **State Update:** The `setPreference(...)` method is executed within the controller.
3.  **Notification:** `ThemeController` updates the internal state and calls `notifyListeners()`.
4.  **Reactivity:** Riverpod detects the change and marks dependent widgets (like the root widget) for a rebuild.
5.  **Re-render:** `MaterialApp` receives the new `themeMode` and Flutter applies the visual changes globally.

#### Key Benefits

* **Reactive UI:** Seamless, real-time updates across the entire application without manual refreshes.
* **Low Coupling:** UI components remain independent of the internal logic of theme management.
* **Centralized State:** Provides a single point of control, making the code easier to debug and maintain.
* **Scalability:** The structure can be easily extended to manage other global states like localization or user sessions.
* **Clean Architecture:** Ensures a clear separation between business logic and UI presentation.

---

#### 3.4.2 Design patterns in Kotlin
##### 3.4.2.1 Andrés Neira - Repository pattern
<img src="https://github.com/user-attachments/assets/f4236b9c-19e6-4168-adf1-892c6ec47c1b" width="100%" />

This feature implements a driver reliability scoring system using a backend-driven, event-based architecture. The Android application does not calculate the score directly; instead, it interacts with Firebase through a repository layer that abstracts data access and exposes reactive streams to the UI. This ensures that the UI remains decoupled from backend implementation details and can simply observe score changes via a Flow-based interface.

All business logic related to trust and reliability is executed in Firebase using Cloud Functions. These functions are triggered by changes in Firestore documents, particularly in the rides and bookings collections. For example, when a ride is marked as completed or a booking is canceled by the driver, a corresponding Cloud Function is triggered. Each function updates the driver’s aggregated trust metrics and recalculates the reliability score accordingly.

The scoring model follows a simple and explainable rule-based approach. Each driver starts with a base score of 100. The score increases slightly when the driver successfully completes rides, reinforcing reliable behavior. Conversely, the score decreases when the driver cancels a ride, with penalties that depend on how close the cancellation occurs to the scheduled departure time. Late cancellations incur higher penalties, reflecting their greater impact on passengers. The final score is always clamped between 0 and 100 to maintain consistency.

The system separates raw operational data, aggregated metrics, and derived scores into different Firestore collections. Operational data (such as rides and bookings) represents the source of truth. Aggregated metrics (trustMetrics) store counters such as completed rides and late cancellations, while derived scores (trustScores) store the final reliability score and related metadata. This separation allows the scoring logic to evolve independently without modifying historical data.

From an architectural perspective, this design combines the Repository pattern on the client side with an event-driven (Observer-like) model in the backend. The repository hides Firebase-specific details and exposes stable operations to the ViewModels, while Cloud Functions react to system events and enforce business rules centrally. This approach ensures consistency, prevents client-side manipulation, and supports future extensions such as additional metrics, penalties, or more advanced scoring strategies.

##### 3.4.2.2 Samara Martínez - Adapter pattern
<img width="1380" alt="image" src="https://github.com/user-attachments/assets/71074daa-9491-46c2-9826-531ca41345a3" />

The implemented design follows the Adapter pattern for the maps and geocoding feature. This pattern decouples the rides feature from the specific implementation details of the external Google Maps API, ensuring that the application does not directly depend on provider-specific request formats, response structures, or method names. Instead, the RideFeature interacts with the abstract interface IGeocodingService, which acts as an intermediary between the application logic and the external geocoding provider.

In this implementation, the GoogleMapsAdapter is responsible for translating the operations required by the application into calls to the GoogleMapsClient. While the internal interface defines simple and domain-oriented operations such as obtaining coordinates from an address, resolving an address from latitude and longitude, and retrieving autocomplete suggestions, the adapter converts these requests into the concrete API calls expected by Google Maps. It also transforms the external responses into internal models such as Coordinates and PlaceResult, allowing the rest of the system to work with consistent application-level objects rather than raw provider responses.

The Adapter pattern also improves flexibility in the architecture. Since the rides feature depends only on the IGeocodingService interface, the external provider can be replaced in the future without requiring changes in the presentation or business layers. For example, the system could later incorporate another provider such as Mapbox or Here Maps by implementing a new adapter that conforms to the same interface. This reduces coupling and makes the integration easier to extend and maintain over time.

Overall, this approach improves maintainability, scalability, and testability. Changes in the Google Maps API or in the response formats can be isolated within the adapter layer without affecting the rest of the application. At the same time, the abstraction provided by the interface makes it easier to test the rides feature using mocks or alternative implementations, while keeping a clear separation between business logic and external service integration.

##### 3.4.2.3 Mauricio Urrego - Observer pattern

<img width="1012" alt="Design Pattern" src="https://github.com/user-attachments/assets/97d7236a-77a1-4ae0-9898-75eda2c3d434" />

We used the Observer pattern for the Peak Usage Time feature, which aims to identify when users most frequently open the app and use that information to improve engagement. Every time the user opens the app, an `AppOpened` event is published through the `EventBus`. Multiple subscribers react to this same event: `UsageTracker` records the hour and updates the preferred usage time, `AnalyticsObserver` sends the data to the analytics backend for dashboard visualization, and `NotificationObserver` uses the computed preferred hour to schedule a daily notification. This allows the system to both track behavior and act on it without duplicating logic or tightly coupling components.

This pattern is especially suitable for this feature because a single user action (opening the app) needs to trigger multiple independent processes: data collection, analytics reporting, and user re-engagement through notifications. By using the Observer pattern, we ensure that each responsibility is handled by a separate component, making the implementation cleaner and easier to extend. For example, if we later want to add another behavior—like suggesting rides at peak hours—we can simply introduce a new subscriber without modifying the existing system.


---

### 3.5 Quality Tactics
The following tactics support important quality attributes:

- **Modifiability:** feature separation and layered design make changes easier.
- **Scalability:** Firebase services support growth without a custom server-heavy setup.
- **Reusability:** shared widgets, theme, and common utilities reduce duplication.
- **Security:** authentication and device/session controls protect user access.
- **Availability:** cloud services and local handling mechanisms support continuity during failures or connectivity issues.

---

## 4. Implemented Features

Flutter implemented features:

| id | Feature | View | Description | Requirements met |
|----|--------|------|------------|------------------|
| 1 | User Authentication | LoginView / Onboarding | Allows users to securely authenticate using institutional login and manage persistent sessions. | e. User authentication |
| 2 | Role-Based Behavior & Switch | Profile / Settings Screen | Enables users to switch between passenger and driver roles dynamically, adapting the app behavior accordingly. | e. User authentication |
| 3 | Payment Gateway Integration | Payment Flow | Integrates an external payment system to process ride payments securely between users. | f. External services |
| 4 | Origin Autocomplete | Create Ride Screen | Uses device location to automatically suggest the current origin when publishing a ride, reducing user effort. | a. Sensor-based functionality |
| 5 | Habit-Based Notifications | Notification System | Sends notifications based on user usage patterns, increasing engagement and improving ride matching probability. | b. Type 2 functionality |
| 6 | Intelligent Ride Ranking | Search Results Screen | Ranks ride results based on user behavior and contextual relevance, improving decision-making efficiency. | d. Smart feature |
| 7 | Context-Aware Dark Mode (Time-Based) | App Theme / Global UI | Automatically switches between light and dark mode depending on the time of day, improving usability and comfort. | c. Context-aware functionality |

---

Kotlin implemented features:
| id | Feature | View | Description | Requirements met |
|----|--------|------|------------|------------------|
| 1 | User Authentication | LoginView / Onboarding | Allows users to securely authenticate using institutional login and maintain session persistence. | e. User authentication |
| 2 | Maps & Geocoding API Integration | Create Ride / Active Ride / Search | Uses external map services to display routes, calculate distances, and convert addresses into coordinates. | f. External services |
| 3 | Origin Autocomplete | Create Ride Screen | Uses device GPS to automatically suggest the current location as ride origin when publishing a ride. | a. Sensor-based functionality |
| 4 | Habit-Based Notifications | Notification System | Sends notifications based on user behavior patterns and usage times to improve engagement. | b. Type 2 functionality |
| 5 | Driver Reliability Score & Penalties | Profile Screen / Ride Cards | Computes a backend-driven reliability score for drivers based on completed rides and late cancellations, applying penalties and rewards. | d. Smart feature |
| 6 | Context-Aware Dark Mode (Time-Based) | App Theme / Global UI | Automatically adjusts the app theme based on time of day to improve user experience and accessibility. | c. Context-aware functionality |

---
### 4.2 Mapping Between Required Functionalities and Implemented Features

| Required Category | Implemented Feature |
|---|---|
| Sensor | GPS ride tracking / origin autocomplete |
| Type 2 | Cancellation reminders / relevance ranking / habitual-hour notifications |
| Context aware | Internet-loss handling in payment / session recovery |
| Smart | Reliability score and penalties |
| Authentication | Institutional login / new device detection |
| External service | Payment gateway / maps API / push notifications |

---

## 5. Implemented Views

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

---

## 6. Ethics Video

[Link](https://youtu.be/33DPaCLGWgQ)
---

## 7. Contribution table

Our team prioritized an equitable distribution of work; however, because many tasks were collaborative, standard activity metrics like commit counts or pull requests do not accurately reflect individual effort. Discrepancies in coding styles such as variations in commit size, task granularity, and time spent on pair programming or peer reviews, mean that raw data fails to capture the full scope of each member's contributions.

| Member | Contributions table |
| :--- | :--- |
| Mauricio | • Implemented the Quick Payment, Profile, Trust & Fairness and Reviews & Ratings views in Kotlin.<br>• Designed the General Architecture Diagram and edited the ethics video.<br>• Implemented the Observer pattern in Kotlin in the Time Usage feature.<br>• Implemented Dark Mode (Context feature) and the Time Usage feature (Type 2).<br>• Implemented the BQ: “Q10. What percentage of users use the rating system after a ride?” |
| Raul | • Implemented the Quick Payment Screen, Register Screen, Profile Screen, Trust & Fairness Screen, and Reviews Screen.<br>• Implemented the Register (auth) feature.<br>• Implemented the Dark Mode feature (Context).<br>• Created the data pipeline diagram and section. |
| Martín | • Implemented the Login, Register, Forgot Password, Dashboard/Home, and Notifications views in Flutter.<br>• Implemented the Provider pattern using Riverpod for the feature that sends notifications based on user usage patterns.<br>• Implemented a Type 2 Business Question feature and an external services feature (Maps API) in Flutter.<br>• Implemented the BQ: “Q4. Which time is the user using the app more frequently?” |
| Andrés | • Implemented the Create Ride, Find/Search Ride, Active Ride Management, and Group Coordination (Chat overlay) views in Kotlin using Jetpack Compose.<br>• Implemented the Driver Reliability Score smart feature, including backend-driven trust metrics and scoring logic using Firebase Cloud Functions.<br>• Implemented the smart feature for origin autocompletion when publishing a ride using location context.<br>• Implemented the BQ: “Q6. How frequently does a user cancel his/her rides?”<br>• Implemented the Repository pattern to abstract Firebase interactions and expose reactive data flows to the UI. |
| Jorge | • Implemented the Type 1 Business Question feature in Flutter using the Observer pattern in the Payments module with Riverpod and Firestore snapshots.<br>• Integrated Mercado Pago payments as an external service through backend Cloud Functions, with checkout inside the app and backend/Firestore as the source of truth.<br>• Implemented the Create Ride flow in Flutter and connected it to Firebase/Firestore, removing mock data and enabling real ride creation.<br>• Connected the passenger flow so users can view real rides and apply to them from the app.<br>• Integrated the Chat view at the navigation and UI-flow level with rides.<br>• Implemented pickup-location autocomplete in Create Ride using GPS/location sensor context.<br>• Implemented the Login/Auth integration and connected user session data to the app UI.<br>• Designed general architecture diagram and deep architecture diagram. |
| Samara | • Implemented the login, create user and forgot password views in Kotlin.<br>• Designed the General components Diagram <br>• Implemented the Adapter pattern in Kotlin in the Geocoding and Maps Api feature.<br>• Implemented User Authentication and the Geocoding and Maps Api feature.<br>• Implemented the BQ: “Q13. Which are the most frequent destinations of a user?” |

---


## Conclusion

Sprint 2 allowed us to transform the conceptual work from Sprint 1 into an implemented mobile solution.  
We designed and implemented the analytics pipeline, selected and answered business questions, defined a modular architecture, and developed the required features and views needed for the Viva Voce.

The result is a structured, extensible, and data-driven implementation of Wheels that connects user experience, analytics, and architecture in a coherent way.

# Sprint 3 – Strategies

This wiki documents our progress for Sprint 3, where the team has focused on making the application more reliable. Within this documentation, we provide the strategies to handle offline synchronization, local storage, and performance optimization through multi-threading and caching. It also shows the new business questions implemented by each member.

---

## 9.a List of implemented features (IF) Sprint 2 and 3

### Kotlin

| № | Feature                              | Description                                                                                                                                     |
| - | ------------------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------- |
| 1 | Habit-Based Notifications            | Sends notifications based on user behavior patterns and usage times to improve engagement. This is a Type 2 functionality.                      |
| 2 | Context-Aware Dark Mode (Time-Based) | Automatically adjusts the app theme based on time of day (Flutter) or based on the light (Kotlin) to improve user experience and accessibility. |
| 3 | Role Change authentication           | Enables users to switch between passenger and driver roles dynamically, adapting the app behavior accordingly.                                  |
| 4 | Add Review and Rating                | Allows users to provide ratings and feedback for their drivers after a trip (Kotlin).                                                           |

### Flutter

| № | Feature                                 | Description                                                                                                                       |
| - | --------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------- |
| 1 | Trust and Fairness Score Calculation    | Calculates the Trust & Fairness score based on the information of cancellations, punctuality, and others, stored in the database. |
| 2 | Register and login                      | Allows new users to register in the application and then login with the information provided.                                     |
| 3 |	Payment Gateway Integration | Integrates an external payment system to process ride payments securely between users. (f. External services) |
| 4 |   Intelligent Ride Ranking    | Ranks ride results based on user behavior and contextual relevance, improving decision-making efficiency. (Smart Feature) |

---

## 9.b Business Questions

| № | BQ                                                               | Type   | Responsible |
| - | ---------------------------------------------------------------- | ------ | ----------- |
| 1 | How are rides distributed through the day?                       | Type 1 | Martin      |
| 2 | How are passengers engaging with the post-ride feedback feature? | Type 3 | Mauricio    |
| 3 | How are the amount of rides distributed along the day?           | Type 4 | Raul        |
| 4 | How many rides are performed per day?                            | Type 1 | Jorge       |

---

## 9.c Eventual Connectivity

### Eventual Connectivity Scenarios

### Eventual Connectivity Scenarios

| № | Scenario                               | Event Description                                                                                                                                                        | System Response                                                                                                                                               | Group Member |
| - | -------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------ |
| 1 | No connectivity on user score          | Saves the data so that when the user has no connection but needs to know his/her score, the application can show a partial score and inform that it may not be accurate. | **Online First:** Retrieves from Firestore; if unavailable, computes locally from cached data.                                                                | Raul         |
| 2 | No connectivity on ride search  | The user attempts to search for rides without internet connection.                                                    | **Online-first with fallback**: If there is no connection, the system restores the last saved search and allows retry when connectivity is restored.                                   | Jorge        |
| 3 | No connectivity on ride details | The user opens ride details without connection.                                                                       | **Offline-first for reading / Online-first for actions**: The system displays locally available ride details, while critical actions (e.g., applying or payment) require connectivity. | Jorge        |
| 4 | No connectivity on dashboard    | The user opens the dashboard without internet connection.                                                             | **Offline-first for initial reading / Online-first for refresh**: The system displays locally available dashboard data and updates it when the connection is restored.                 | Jorge        |
| 5 | No connectivity during payment  | The connection drops during the payment process.                                                                      | The system preserves the payment state locally and synchronizes with the backend once the connection is restored.                                                                      | Jorge        |
| 6 | No connectivity on ride creation       | The driver fills out the CreateRideScreen form and tries to publish a ride while the device has no internet connection.                                                | **Offline-first for writing:** Saves the ride locally as a pending draft, shows a `Pending sync` status, and uploads it automatically when connectivity returns. | Martin       |
| 7 | No connectivity on active ride status  | The driver opens ActiveRideScreen and attempts to start or complete a ride while the connection is unavailable or unstable.                                            | **Optimistic update with deferred sync:** Applies the state change locally, marks it as pending synchronization, and pushes the final update to Firestore once the connection is restored. | Martin       |
| 8 | No connectivity on wallet summary      | The user opens WalletScreen without internet connection and needs to review their latest available balance and recent wallet information.                              | **Online-first with cached fallback:** Loads the most recent wallet snapshot stored on device, displays it as cached data, and refreshes automatically when connectivity returns. | Martin       |
| 9 | No connectivity on withdrawal request  | The user fills the WithdrawalRequestScreen while offline and attempts to submit a withdrawal request.                                                                   | **Draft offline, commit online:** Stores the withdrawal form locally as a draft, informs the user that submission requires internet, and allows retry once the device reconnects. | Martin       |


---

### Eventual Connectivity Diagrams

#### Scenario 1

<img width="1024" height="190" alt="image" src="https://github.com/user-attachments/assets/25661653-fe1b-4182-9e74-e0eddddfb472" />

---

## 9.d Local Storage

Local storage strategies were implemented to ensure data availability in offline scenarios and to improve performance through caching and persistence mechanisms.

## 9.d Local Storage

Local storage strategies were implemented to ensure data availability in offline scenarios and to improve performance through caching and persistence mechanisms.

| № | Platform | Strategy              | Storage           | Description                                                                                                                                                                 | Group Member |
| - | -------- | --------------------- | ----------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------ |
| 1 | Flutter  | Dark Mode preferences | SharedPreferences | Saves user theme preferences locally.                                                                                                                                       | Raul         |
| 2 | Flutter  | Search Cache          | SharedPreferences | Stores last successful search using versioned JSON snapshot (`rides_search_cache_v1`) for offline restoration.                                                            | Jorge        |
| 3 | Flutter  | Dashboard Snapshot    | Hive              | Stores dashboard data locally with structured snapshot and offline-first access.                                                                                            | Jorge        |
| 4 | Flutter  | Ride Creation Draft   | Hive              | Stores the latest CreateRideScreen form locally as a draft so the driver can recover unsent ride data and retry publishing when connectivity is restored.                | Martin       |
| 5 | Flutter  | Wallet Snapshot       | Hive              | Stores the latest wallet summary locally so WalletScreen can still display cached balance and recent wallet information when the network is unavailable.                  | Martin       |
| 6 | Flutter  | Withdrawal Draft      | SharedPreferences | Saves the latest WithdrawalRequestScreen form input locally so the user can recover the request data and submit it later when connectivity becomes available again.       | Martin       |


---

## 9.e Multi-threading

Multi-threading strategies were applied to improve performance and avoid blocking the UI during heavy operations.

## 9.e Multi-threading

Multi-threading strategies were applied to improve performance and avoid blocking the UI during heavy operations.

| № | Platform | Strategy                           | Description                                                                                                             | Responsible |
| - | -------- | ---------------------------------- | ----------------------------------------------------------------------------------------------------------------------- | ----------- |
| 1 | Flutter  | Concurrency in user score calculation | Executes trust score computation in a background isolate to prevent UI blocking.                                      | Raul        |
| 2 | Flutter  | Background JSON Processing         | Used `compute()` to move JSON encoding/decoding off the main thread in search caching.                                | Jorge       |
| 3 | Flutter  | Parallel loading in Dashboard      | Loads active ride and wallet summary concurrently using `Future.wait`.                                                 | Jorge       |
| 4 | Flutter  | Ride draft serialization           | Uses `compute()` to serialize and restore CreateRideScreen draft payloads in the background when saving local drafts. | Martin      |
| 5 | Flutter  | Parallel loading in Active Ride    | Loads ride details, ride applications, and payment-related state concurrently using `Future.wait` to reduce waiting time in ActiveRideScreen. | Martin      |


---

## 9.f Caching

## 9.f Caching

Caching mechanisms were implemented to reduce latency, improve responsiveness, and minimize unnecessary network requests.

| № | Platform | Strategy                | Data Structure    | Description                                                                                                            | Responsible |
| - | -------- | ----------------------- | ----------------- | ---------------------------------------------------------------------------------------------------------------------- | ----------- |
| 1 | Flutter  | Caching in user reviews | Map<String, List> | Stores reviews per user to avoid redundant network calls.                                                             | Raul        |
| 2 | Flutter  | Search Cache            | JSON snapshot     | Caches last search results locally for offline fallback.                                                              | Jorge       |
| 3 | Flutter  | Payment State Cache     | SharedPreferences | Stores payment verification state to handle connectivity issues.                                                      | Jorge       |
| 4 | Flutter  | Ride Creation Draft Cache | JSON snapshot   | Caches the latest CreateRideScreen draft locally so form progress is preserved and can be restored after interruptions or offline sessions. | Martin      |
| 5 | Flutter  | Wallet Summary Cache    | Hive object       | Caches the latest wallet summary snapshot to reduce repeated reads and provide a fast fallback when connectivity is limited. | Martin      |


---

## Ethics Video

[Link](https://youtu.be/33DPaCLGWgQ)

---

## Repo links

---

## Contribution table

Our team prioritized an equitable distribution of work; however, because many tasks were collaborative, standard activity metrics like commit counts or pull requests do not accurately reflect individual effort.

| Member           | Contributions table                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            |
| :--------------- | :--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Raul Insuasty    | • Implemented the eventual connectivity strategy for the Trust and Fairness score calculation.<br>• Implemented a local storage strategy for dark mode preferences in Flutter.<br>• Implemented a multithreading strategy for score calculation.<br>• Implemented a caching strategy to improve reviews retrieval performance.                                                                                                                                                                                                                                                                                                                 |
| Jorge Bustamante | • Implemented restoration of last search with offline-first strategy using SharedPreferences.<br>• Designed and implemented eventual connectivity strategies across RidesSearch, RideDetails, Dashboard, and Payment screens.<br>• Implemented caching using LRU memory cache + Hive and SharedPreferences.<br>• Implemented concurrency using Future.wait and compute() for performance optimization.<br>• Implemented reactive payment status using StreamProvider and deep links.<br>• Implemented ride history using SQLite with offline-first strategy.<br>• Implemented dashboard snapshot with offline-first access and online refresh. |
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
| 3 | Restoration of Last Search              | Persists the last successful search in RidesSearchScreen using SharedPreferences with an offline-first strategy.                  |
| 4 | Dashboard Snapshot with Offline Support | Implements a local snapshot of dashboard data using Hive with offline-first reading and online-first refreshing.                  |
| 5 | Reactive Payment Status                 | Implements real-time payment updates using StreamProvider and deep link handling.                                                 |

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

| № | Scenario                        | Event Description                                                                                                                                                        | System Response                                                                                                                      | Group Member |
| - | ------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------ | ------------ |
| 1 | No connectivity on login        | The user is trying to log in with any third-party method in the app but has no internet connection (Wi-Fi or mobile)                                                     | **Network only**: The system does not allow login and informs the user to try again when a connection is available.                  | Jorge        |
| 2 | No connectivity on user score   | Saves the data so that when the user has no connection but needs to know his/her score, the application can show a partial score and inform that it may not be accurate. | **Online First:** Retrieves from Firestore; if unavailable, computes locally from cached data.                                       | Raul         |
| 3 | No connectivity on ride search  | The user attempts to search for rides without internet connection.                                                                                                       | **Online-first with fallback:** Restores the last cached search from SharedPreferences and allows retry when connection is restored. | Jorge        |
| 4 | No connectivity on ride details | The user opens ride details without connection.                                                                                                                          | **Offline-first for reading:** Loads from cache (LRU + Hive), while critical actions require connection.                             | Jorge        |
| 5 | No connectivity during payment  | The connection drops during payment verification.                                                                                                                        | Persists payment state in SharedPreferences and synchronizes once connection is restored.                                            | Jorge        |

---

### Eventual Connectivity Diagrams

#### Scenario 1

<img height="300" alt="image" src="https://github.com/user-attachments/assets/757286a7-6f9a-4380-a2cf-71f508bedebe" />

#### Scenario 2

<img width="1024" height="190" alt="image" src="https://github.com/user-attachments/assets/25661653-fe1b-4182-9e74-e0eddddfb472" />

---

## 9.d Local Storage

Local storage strategies were implemented to ensure data availability in offline scenarios and to improve performance through caching and persistence mechanisms.

| № | Platform | Strategy              | Storage           | Description                                                                                                                                                                                          | Group Member |
| - | -------- | --------------------- | ----------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------ |
| 1 | Flutter  | Ride History in DB    | DB - SQLite       | Implemented ride history using SQLite as local cache, with offline-first strategy for reading and online-first for refreshing. Used batch insert and ConflictAlgorithm.replace to handle duplicates. | Jorge        |
| 2 | Flutter  | Dark Mode preferences | SharedPreferences | Saves user theme preferences locally.                                                                                                                                                                | Raul         |
| 3 | Flutter  | Search Cache          | SharedPreferences | Stores last successful search using versioned JSON snapshot (`rides_search_cache_v1`) for offline restoration.                                                                                       | Jorge        |
| 4 | Flutter  | Dashboard Snapshot    | Hive              | Stores dashboard data locally with structured snapshot and offline-first access.                                                                                                                     | Jorge        |

---

## 9.e Multi-threading

Multi-threading strategies were applied to improve performance and avoid blocking the UI during heavy operations.

| № | Platform | Strategy                                           | Description                                                                          | Responsible |
| - | -------- | -------------------------------------------------- | ------------------------------------------------------------------------------------ | ----------- |
| 1 | Flutter  | Concurrency in RideDetailsScreen and PaymentScreen | Used Future.wait to load ride, application, and payment data in parallel.            | Jorge       |
| 2 | Flutter  | Concurrency in user score calculation              | Executes trust score computation in a background isolate to prevent UI blocking.     | Raul        |
| 3 | Flutter  | Background JSON Processing                         | Used compute() to move JSON encoding/decoding off the main thread in search caching. | Jorge       |
| 4 | Flutter  | Parallel loading in Dashboard                      | Loads active ride and wallet summary concurrently using Future.wait.                 | Jorge       |

---

## 9.f Caching

Caching mechanisms were implemented to reduce latency, improve responsiveness, and minimize unnecessary network requests.

| № | Platform | Strategy                                         | Data Structure            | Description                                                          | Responsible |
| - | -------- | ------------------------------------------------ | ------------------------- | -------------------------------------------------------------------- | ----------- |
| 1 | Flutter  | Caching in RideDetailsScreen and DashboardScreen | LRU memory cache + Hive   | Multi-level caching strategy: memory, local DB, and network refresh. | Jorge       |
| 2 | Flutter  | Caching in user reviews                          | Map<String, List<Review>> | Stores reviews per user to avoid redundant network calls.            | Raul        |
| 3 | Flutter  | Search Cache                                     | JSON snapshot             | Caches last search results locally for offline fallback.             | Jorge       |
| 4 | Flutter  | Payment State Cache                              | SharedPreferences         | Stores payment verification state to handle connectivity issues.     | Jorge       |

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
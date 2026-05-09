# Sprint 3 – Strategies

This wiki documents our progress for Sprint 3, where the team focused on making the application more reliable. Within this documentation, we provide the strategies used to handle offline behavior, local persistence, asynchronous processing, and caching. It also shows the new business questions implemented by each member.

> **Note:** To avoid double counting, each implemented feature is listed only once under its main technical category.

---

## 9.a List of implemented features (IF) Sprint 2 and 3

### Kotlin

| № | Feature                              | Description                                                                                                                                     |
| - | ------------------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------- |
| 1 | Habit-Based Notifications            | Sends notifications based on user behavior patterns and usage times to improve engagement. This is a Type 2 functionality.                      |
| 2 | Context-Aware Dark Mode (Time-Based) | Automatically adjusts the app theme based on time of day (Flutter) or based on the light (Kotlin) to improve user experience and accessibility. |
| 3 | Role Change authentication           | Enables users to switch between passenger and driver roles dynamically, adapting the app behavior accordingly.                                  |
| 4 | Add Review and Rating                | Allows users to provide ratings and feedback for their drivers after a trip (Kotlin).                                                           | 5 | Context-Aware Nearby recomendation rides| Displays nearby rides dynamically based on the user’s real-time location.                      |
| 6 | Frequent Destinations | Identifies and shows the user’s most frequently visited destinations using stored analytics. This is a Type 2 functionality. |
| 7 | Forgot Password (Authentication)         | Enables users to securely recover their account password through an external authentication service.                                |
| 8 | External Navigation Integration               | Connects the app with external navigation providers like Google Maps or Waze for route guidance.                                                           |
| 9 | Institutional Login + Session Persistence | Allows secure authentication using Uniandes institutional accounts with Firebase Auth, maintaining session restoration and persistent login state across app restarts. |
| 10 | Driver Reliability Score (Smart Feature) | Calculates and displays a driver trust score based on completed rides and late cancellations. The score is backend-driven using Firebase Cloud Functions and exposed reactively to the app. |
| 11 | Origin Autocomplete + Current Location Suggestion | Improves Create Ride by allowing users to autocomplete their origin using text suggestions and quickly select their current GPS location. This is the main sensor-based functionality. |
| 12 | Create Ride | Allows drivers to publish rides by defining origin, destination, departure time, available seats, and additional ride details. |
| 13 | Ride Search and Booking | Allows passengers to search available rides, filter options, and reserve/book rides directly from the app. |

### Flutter

| № | Feature                              | Description                                                                                                                       |
| - | ------------------------------------ | --------------------------------------------------------------------------------------------------------------------------------- |
| 1 | Trust and Fairness Score Calculation | Calculates the Trust & Fairness score based on cancellations, punctuality, and other information stored in the database.          |
| 2 | Register and login                   | Allows new users to register in the application and then login with the information provided.                                      |
| 3 | Payment Gateway Integration          | Integrates an external payment system to process ride payments securely between users. (External services)                         |
| 4 | Resilient Ride Search Restoration    | Restores the last successful ride search with filters and results when connectivity is unavailable, improving offline usability.   |

---

## 9.b Business Questions

| № | BQ                                                               | Type   | Responsible |
| - | ---------------------------------------------------------------- | ------ | ----------- |
| 1 | How are rides distributed through the day?                       | Type 1 | Martin      |
| 2 | How are passengers engaging with the post-ride feedback feature? | Type 3 | Mauricio    |
| 3 | How are the amount of rides distributed along the day?           | Type 4 | Raul        |
| 4 | How many rides are performed per day?                            | Type 1 | Jorge       |
| 5 | How often do passengers use the Rides Near Me feature in a week? | Type 3 | Samara      |
| 6 | How long does a ride stay open after being published before it is completed or canceled? | Type 3 | Andrés |
---

## 9.c Eventual Connectivity

Eventual connectivity strategies were implemented to keep the application useful when the network is unavailable or unstable. Each scenario defines what happens when the remote source cannot be reached and how the app behaves until connectivity is restored.

| № | Scenario                              | Event Description                                                                                                                                                        | System Response                                                                                                                                                                      | Group Member |
| - | ------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------ |
| 1 | No connectivity on user score         | Saves the data so that when the user has no connection but needs to know his/her score, the application can show a partial score and inform that it may not be accurate. | **Online First:** Retrieves from Firestore; if unavailable, shows a message and caches when the connection is available again.                                                                                       | Raul         |
| 2 | No connectivity on register screen         | The user has no connection when trying to register in the app. | **Always Online:** It is mandatory to have a connection, however the data from the user is stored so that the user can register faster when he/she has a connection.                                                                                       | Raul         |
| 3 | No connectivity on reviews screen         | The user enters the reviews screen and looses connection | **Online First:** Retrieves from Firestore; if unavailable, shows a message and caches when a connection is available.                                                                                       | Raul         |
| 4 | No connectivity on ride search        | The user attempts to search for rides without internet connection.                                                                                                       | **Online-first with fallback:** The system blocks the remote search, restores the last successful local search, and allows retry when connectivity is restored.                      | Jorge        |
| 5 | No connectivity on ride details       | The user opens ride details without connection.                                                                                                                         | **Offline-first for reading / Online-first for actions:** The system displays locally available ride details, while critical actions such as applying or payment require connection. | Jorge        |
| 6 | No connectivity on dashboard          | The user opens the dashboard without internet connection.                                                                                                               | **Offline-first for initial reading / Online-first for refresh:** The system displays the latest available dashboard snapshot and updates it when the network is restored.           | Jorge        |
| 7 | No connectivity during payment        | The connection drops during or immediately after the payment process.                                                                                                    | **Online-first for final validation:** The system marks the payment as pending verification and reconciles the final state with Firestore/backend when connectivity returns.          | Jorge        |
| 8 | No connectivity on ride creation      | The driver fills out the CreateRideScreen form and tries to publish a ride while the device has no internet connection.                                                  | **Offline-first for writing:** Saves the ride locally as a pending draft, shows a `Pending sync` status, and uploads it automatically when connectivity returns.                     | Martin       |
| 9 | No connectivity on active ride status | The driver opens ActiveRideScreen and attempts to start or complete a ride while the connection is unavailable or unstable.                                              | **Optimistic update with deferred sync:** Applies the state change locally, marks it as pending synchronization, and pushes the final update to Firestore once connectivity returns. | Martin       |
| 10 | No connectivity on wallet summary     | The user opens WalletScreen without internet connection and needs to review their latest available balance and recent wallet information.                                | **Online-first with cached fallback:** Loads the most recent wallet snapshot stored on device, displays it as cached data, and refreshes automatically when connectivity returns.    | Martin       |
| 11 | No connectivity on withdrawal request | The user fills the WithdrawalRequestScreen while offline and attempts to submit a withdrawal request.                                                                     | **Draft offline, commit online:** Stores the withdrawal form locally as a draft, informs the user that submission requires internet, and allows retry once the device reconnects.    | Martin       |
| 12  | No connectivity on role change               | The user attempts to switch between driver and passenger roles from the Profile screen without internet connection.   | **Network only**: The system blocks the role change and informs the user that the action requires an active connection.                                     | Mauricio     |
| 13  | Reviews and ratings navigation               | The user opens a driver’s reviews, leaves the screen, and returns again.                                              | **Cache then network**: Displays cached reviews immediately and refreshes them from the network when available.                                             | Mauricio     |
| 14  | No connectivity on profile metrics           | The user opens the Profile screen to view metrics such as Trust, number of rides, rating, and points.                 | **Online-first with local fallback**: Attempts to fetch updated metrics from the network; if unavailable, displays the last stored local data.              | Mauricio     |
| 15 | No connectivity on habit-based notifications | The app collects user activity data (e.g., app usage, login times) while offline.                                     | **Local storage then sync**: Stores data locally and sends it to the backend once connectivity is restored.  | Mauricio     |
| 16 | Opening "Rides Near Me" without stable connectivity | The user opens the "Rides Near Me" feature to view nearby rides based on their current location. | **Cache then network**: Displays cached near rides immediately and updates them from the network when connection is available. | Samara |
| 17 | Viewing frequent destinations without connectivity | The user opens the frequent destinations view to check their most visited locations. | **Cached on network response**: Fetches updated data when online and stores it locally; if offline, displays the last stored results. | Samara |
| 18 | Tracking usage of "Rides Near Me" while offline | The system records how often the user interacts with the "Rides Near Me" feature during the week. | **Offline-first (local storage then sync)**: Stores usage events locally when offline and synchronizes them with the backend once connection is restored. | Samara |
| 19 | No connectivity during password recovery | The user attempts to recover their password from the authentication screen without internet connection. | **Network-only**: Blocks the request and informs the user that an internet connection is required to proceed. | Samara |
| 20 | No connectivity when opening external navigation | The user tries to open navigation in an external provider like Google Maps or Waze. | **Persistent state + retry**: Stores the destination locally and allows the user to retry navigation once connection is restored. | Samara |
| 21 | No connectivity on ride cancellation and trust score update | The driver cancels a ride while the device has no internet connection or the connection becomes unstable right after confirming the cancellation. This is critical because cancellations affect other students, trust score penalties, and cancellation analytics (BQ6). | **Offline-first command queue with deferred backend sync**: The app stores the cancellation locally as a `PENDING` action, immediately reflects the intent in the UI, and synchronizes it automatically when connectivity returns using background retry. Once the cancellation reaches Firestore, Cloud Functions recalculate the Driver Reliability Score and generate the analytics event in `analytics_ride_cancellations`. The client does not calculate the trust score offline; it waits for the backend-generated update and then consumes the new `trustScores/{userId}` snapshot. | Andrés |
---

### Eventual Connectivity Diagrams

#### Scenario 1

<img width="1024" alt="image" src="https://github.com/user-attachments/assets/25661653-fe1b-4182-9e74-e0eddddfb472" />

#### Scenario 2

<img width="1024" alt="image" src="https://github.com/user-attachments/assets/5d251f64-fceb-4b3d-ad8b-2f3900e75dd4" />

#### Scenario 3

<img width="1024"  alt="image" src="https://github.com/user-attachments/assets/bc4c3de6-a47e-49e8-8a7c-c2193811338f" />

#### Scenario 4

<img width="1024"  alt="image" src="https://github.com/user-attachments/assets/e06f8257-b8df-4fe2-bef7-04f70c0c405c" />

#### Scenario 5

<img width="1024" alt="image" src="https://github.com/user-attachments/assets/13e3dd7f-6090-4987-afbf-891fed28154f" />

#### Scenario 10

<img width="1024" alt="Scenario 10" src="https://github.com/user-attachments/assets/6ab7756c-2e19-4e99-b6a8-4940a1e231a2" />

#### Scenario 11

<img width="1024" alt="Scenario 11" src="https://github.com/user-attachments/assets/46a05bba-29e4-49a5-bac4-af1fc9ee4b37" />


#### Scenario 12

<img width="1024" alt="Scenario 12" src="https://github.com/user-attachments/assets/ac6a5604-8c2c-4690-abec-73c2a6691ffe" />

#### Scenario 13

<img width="1024" alt="Scenario 13" src="https://github.com/user-attachments/assets/b2f9b7f6-8ee7-4ba7-9d3f-26b821154e86" />

#### Scenario 14

<img width="1024" alt="image" src="https://github.com/user-attachments/assets/3946a024-59a0-419a-a32a-7aa9fe729df8" />

#### Scenario 15

<img width="1024" alt="image" src="https://github.com/user-attachments/assets/14e27126-8329-4e35-ba35-34e96695ba1d" />

#### Scenario 16

<img width="1024" alt="image" src="https://github.com/user-attachments/assets/de6b6d99-d228-488a-a3ba-08f2c005d893" />


#### Scenario 17

<img width="1024" alt="image" src="https://github.com/user-attachments/assets/3c442ee6-42e8-4652-9908-d626a979e79e" />


#### Scenario 18

<img width="1024" alt="image" src="https://github.com/user-attachments/assets/68f30c15-4855-43cd-8386-6fb3e6285d6d" />


#### Scenario 19

<img width="1024" alt="Estrategia" src="https://github.com/user-attachments/assets/657a57fb-d98f-41d1-a630-7e06ac94a2dd" />



---

## 9.d Local Storage

Local storage strategies were implemented to persist specific data on the device. These entries are listed here only when local persistence is the main purpose of the feature.

| № | Platform | Strategy                           | Storage           | Description                                                                                                                                                                        | Group Member |
| - | -------- | ---------------------------------- | ----------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------ |
| 1 | Flutter / Kotlin  | Dark Mode preferences              | SharedPreferences | Saves user theme preferences locally.                                                                                                                                              | Raul (Flutter) / Mauricio (Kotlin) |
| 2 | Flutter  | Last Ride Search Restoration       | SharedPreferences | Stores the last successful ride search as a versioned JSON snapshot under `rides_search_cache_v1`, including filters, timestamp, and complete serialized results.                  | Jorge        |
| 3 | Flutter  | Payment Verification Pending State | SharedPreferences | Stores a temporary versioned payment verification state using a composed key with `rideId` and `passengerId`, allowing uncertain checkout results to be reconciled later.          | Jorge        |
| 4 | Flutter  | Ride History Local Database        | SQLite            | Stores ride history locally with a relational schema, allowing ordered queries by user, role, date, ride status, and preventing duplicates through `UNIQUE(rideId, userId)`.        | Jorge        |
| 5 | Flutter  | Ride Creation Draft                | Hive              | Stores the latest CreateRideScreen form locally as a draft so the driver can recover unsent ride data and retry publishing when connectivity is restored.                          | Martin       |
| 6 | Flutter  | Wallet Snapshot                    | Hive              | Stores the latest wallet summary locally so WalletScreen can still display cached balance and recent wallet information when the network is unavailable.                           | Martin       |
| 7 | Kotlin  | Profile Metrics       | App-specific local storage | Stores user metrics such as Trust score, number of rides, rating, and points locally to provide quick access and fallback when offline.                                                              | Mauricio     |
| 8 | Kotlin | Frequent Destinations Analytics Snapshot | App-specific local storage | Stores frequent destinations using a structured list (List<DestinationFrequency>) or JSON representation, enabling reuse of analytics results without network dependency. | Samara |
| 9 | Kotlin | Weekly Usage Event Queue | App-specific local storage | Stores Near Rides usage events using a list-based event queue (List<UsageEvent>), allowing offline tracking and later synchronization with the backend. | Samara |
| 10 | Kotlin | Navigation Intent State Persistence | App-specific local storage | Stores the last selected destination using a key-value structure (e.g., SharedPreferences), preserving navigation context for retry scenarios. | Samara |
| 11 | Kotlin | Pending Ride Cancellation Queue | Room (local database) | Stores ride cancellation actions as structured pending commands with fields such as `rideId`, `driverId`, `scheduledStartAt`, `status (PENDING / SYNCED / FAILED)`, and retry metadata. This prevents critical cancellations from being lost when the device is offline and allows automatic synchronization when connectivity returns. Once synced, backend Cloud Functions generate the trust score penalty and analytics event (BQ6). | Andrés |

---

## 9.e Multi-threading and Asynchronous Processing

Multi-threading and asynchronous processing strategies were applied to improve performance, avoid blocking the UI, and load independent data sources in parallel.

| № | Platform | Strategy                                  | Description                                                                                                                                                         | Responsible |
| - | -------- | ----------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------- |
| 1 | Flutter / Kotlin | Concurrency in user score calculation     | Executes trust score computation in a background isolate to prevent UI blocking.                                                                                    | Raul        |
| 2 | Flutter  | Background JSON Processing                | Uses `compute()` to move JSON encoding/decoding of the ride search snapshot off the main isolate, preventing UI blocking when parsing large serialized results.     | Jorge       |
| 3 | Flutter  | Parallel loading in Dashboard             | Loads independent dashboard data concurrently using `Future.wait`, while guarded futures prevent one failed source from blocking the whole screen.                  | Jorge       |
| 4 | Flutter  | Parallel bootstrap in Ride Details/Payment | Loads ride, application, and payment record concurrently using `Future.wait` and guarded futures, allowing the UI to render partial valid data when one source fails. | Jorge       |
| 5 | Flutter  | Parallel loading in Active Ride           | Loads ride details, ride applications, and payment-related state concurrently using `Future.wait` to reduce waiting time in ActiveRideScreen.                       | Martin      |
| 6 | Kotlin   | Multithreading in Habit-Based Notifications | Implemented multiple coroutines using Dispatchers.IO for data access and synchronization, Dispatchers.Default for behavior pattern analysis, and Dispatchers.Main for triggering notifications. This ensures non-blocking execution and efficient background processing. | Mauricio    |
| 7 | Kotlin | Nearby Rides Async Data Loader | Implementation of Kotlin coroutines to handle location retrieval and backend requests asynchronously (Dispatchers.IO), ensuring the UI thread is not blocked and providing a smooth user experience. | Samara |
| 8 | Kotlin | Reactive trust score observation and deferred backend synchronization | Uses Kotlin Coroutines with `Dispatchers.IO`, `Flow`, and `callbackFlow` to observe trust score updates and process ride cancellation asynchronously without blocking the UI. When a driver cancels a ride, the repository updates Firestore on a background thread, waits for Cloud Functions to recompute the trust score, and then emits the updated `trustScores/{userId}` snapshot reactively to the ViewModel and UI. This ensures backend-driven consistency while keeping the interface responsive. | Andrés |
---

## 9.f Caching

Caching mechanisms were implemented to reduce latency, improve responsiveness, and minimize unnecessary network requests. These entries are listed here only when caching is the main purpose of the feature.

| № | Platform | Strategy                  | Data Structure              | Description                                                                                                                                           | Responsible |
| - | -------- | ------------------------- | --------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------- | ----------- |
| 1 | Flutter  | Caching in user reviews   | HashMap<String, List>       | Stores reviews per user to avoid redundant network calls.                                                                                            | Raul        |
| 2 | Flutter  | Ride Details Cache        | LRU memory cache + Hive     | Caches ride details by `rideId` for fast access and offline reading, with invalidation by version, expiration, and `rideId` mismatch.                | Jorge       |
| 3 | Flutter  | Ride Creation Draft Cache | Serialized JSON snapshot    | Caches the latest CreateRideScreen draft locally so form progress is preserved and can be restored after interruptions or offline sessions.          | Martin      |
| 4 | Flutter  | Wallet Summary Cache      | Key-value snapshot / HashMap | Caches the latest wallet summary snapshot to reduce repeated reads and provide a fast fallback when connectivity is limited.                         | Martin      |
| 5 | Kotlin   | Recently Used Users and Reviews Cache            | LRU using ArrayMap<K, E> | Stores recently accessed users and their reviews using an LRU strategy to improve access time and reduce repeated data fetching. | Mauricio    |
| 6 | Kotlin | Nearby Rides Context Cache | LRU (in-memory) | Stores recent nearby rides using an LRU cache (LruCache<Key, List<Ride>>), keeping the most recently used results and evicting older ones when capacity is exceeded. | Samara |
| 7 | Kotlin | Trust Score Snapshot Cache | Last-value cache + Firestore snapshot invalidation | Stores the latest observed `DriverTrustScore` locally to provide fast rendering in Profile and Active Ride screens without waiting for a new network fetch. The cache is updated reactively through Firestore `addSnapshotListener` wrapped in `Flow`, and invalidated automatically when a newer `trustScores/{userId}` snapshot arrives. Firestore remains the source of truth; the cache only improves responsiveness and offline continuity. | Andrés |

---

## Ethics Video

[Link](https://youtu.be/_AOxj0L-j-o)

---

## Repo links

* [Kotlin](https://github.com/G06-ISIS3510-1/Kotlin/tree/main) (main branch)
* [Flutter](https://github.com/G06-ISIS3510-1/Flutter)


---

## Contribution table

Our team prioritized an equitable distribution of work; however, because many tasks were collaborative, standard activity metrics like commit counts or pull requests do not accurately reflect individual effort.

| Member           | Contributions table |
| :--------------- | :------------------ |
| Raul Insuasty    | • Implemented the eventual connectivity strategy for the Trust and Fairness score calculation.<br>• Implemented a local storage strategy for dark mode preferences in Flutter.<br>• Implemented a multithreading strategy for score calculation.<br>• Implemented a caching strategy to improve reviews retrieval performance. |
| Jorge Bustamante | • Implemented resilient ride search restoration using a versioned SharedPreferences snapshot.<br>• Implemented eventual connectivity strategies for RidesSearchScreen, RideDetailsScreen, DashboardScreen, and PaymentScreen.<br>• Implemented local persistence for payment verification pending states using SharedPreferences.<br>• Implemented ride history persistence using SQLite with offline-first reading and online refresh.<br>• Implemented background JSON processing with `compute()` to avoid blocking the UI thread.<br>• Implemented concurrent data loading with `Future.wait` in DashboardScreen, RideDetailsScreen, and PaymentScreen.<br>• Implemented RideDetails caching using LRU memory cache and Hive with validation rules. |
| Martin           | • Implemented offline ride creation draft handling in CreateRideScreen.<br>• Implemented eventual connectivity for active ride status changes.<br>• Implemented wallet summary local persistence and cached fallback.<br>• Implemented withdrawal request draft handling when the device is offline.<br>• Implemented parallel loading in ActiveRideScreen. |
| Mauricio | • Implemented the Add Review and Rating feature in Kotlin, allowing users to provide feedback after a trip.<br>• Implemented eventual connectivity strategies for role change, reviews navigation, profile metrics, and habit-based notifications.<br>• Implemented local storage for profile metrics and dark mode preferences using app-specific storage to support offline access.<br>• Implemented multithreading in Habit-Based Notifications using coroutines with Dispatchers.IO, Default, and Main for efficient background processing.<br>• Implemented caching of recently used users and reviews using an LRU strategy with ArrayMap.<br> • Edited and contributed to the Ethics Video. |
| Samara | • Implemented eventual connectivity strategies across key features, including nearby rides CAS, frequent destinations, weekly usage tracking, external navigation, and authentication flows. <br> • Implemented local storage mechanisms to persist frequent destinations data, user interaction events , navigation state, and cached nearby rides results for offline usage. <br> • Implemented multithreading using Kotlin Coroutines (Dispatchers.IO and Main) to handle location retrieval, network requests, and background processing without blocking the UI thread. <br> • Implemented an LRU caching strategy for nearby rides to improve performance and minimize redundant network calls. <br> • Implemented offline event tracking to measure how often users interact with the “Rides Near Me” feature, storing events locally and synchronizing them with the backend when connectivity is restored. |
| Andrés | <br>•  Implemented eventual connectivity strategy for ride cancellation and trust score update using an offline-first command queue with deferred backend synchronization.<br>• Implemented local storage strategy for pending ride cancellation actions using a Room-based pending queue with retry states (`PENDING`, `SYNCED`, `FAILED`).<br>• Implemented multithreading strategy using Kotlin Coroutines, `Flow`, and `Dispatchers.IO` for reactive trust score observation and asynchronous backend synchronization.<br>• Implemented caching strategy for the latest trust score snapshot using Firestore reactive listeners with local rendering continuity and snapshot invalidation. |

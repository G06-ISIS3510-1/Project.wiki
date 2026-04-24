# Sprint 3 – Deliverables for Jorge Bustamante

## Implemented Features

### 1. **Restoration of Last Search in RidesSearchScreen**
- Implemented persistence of the last successful search using **SharedPreferences**.
- Data structure: snapshot JSON versioned under the key `rides_search_cache_v1`, with applied filters and serialized results.
- **Offline-first** strategy: maintains the last search when there's no connection and shows consistent results.

### 2. **Eventual Connectivity Strategy in RidesSearchScreen**
- **Online-first** with fallback:
  - If there's connection, perform a live search.
  - If there's no connection, block remote queries and restore the last locally saved search.
  - When the connection is restored, the user can retry to get fresh data.

### 3. **Local Caching in RideDetailsScreen**
- Migrated storage for ride details to a hybrid approach with **LRU memory cache + Hive**.
- Data stored in **Hive** for better handling of complex objects.
- Three-level access strategy: memory, Hive, and network for refresh.

### 4. **Eventual Connectivity Strategy in RideDetailsScreen**
- **Online-first** for critical actions like applying to a ride or proceeding to payment.
- **Offline-first** for reading cached details.

### 5. **Dashboard with Eventual Connectivity and Local Snapshot**
- Implemented a structured snapshot for the dashboard with **offline-first** strategy for reading and **online-first** for refreshing.
- Used **Hive** to store the snapshot and **LRU** for in-memory caching.

### 6. **Concurrency in DashboardScreen**
- Used **Future.wait** to load the active ride and wallet summary in parallel, optimizing load time.

### 7. **Reactive Payment Status in PaymentScreen**
- Implemented reactive observation of payment status using **StreamProvider.family** and a subscription to **AppLinks.uriLinkStream** to receive the deep link from Mercado Pago checkout.

### 8. **Optimized JSON Encoding and Decoding in RidesSearchLocalDataSource**
- Moved **JSON encoding and decoding** for search cache out of the main thread using **compute()**, improving performance.

### 9. **Concurrency and Caching in RideDetailsScreen and PaymentScreen**
- Extended the concurrency pattern with **Future.wait** to load the ride, application, and payment record in parallel.
- Caching strategies using Hive and memory LRU.

### 10. **Eventual Connectivity in PaymentScreen**
- Persisted the payment verification state with a versioned model in **SharedPreferences** to handle connection drops during the payment flow and sync with the backend.

### 11. **Ride History with SQLite**
- Implemented ride history using **SQLite** as local cache, with **offline-first** strategy for reading and **online-first** for refreshing.
- Used **batch insert** and **ConflictAlgorithm.replace** to handle duplicates.

---

## Implemented Strategies

### **Eventual Connectivity**
- **RidesSearchScreen**: **Online-first** with fallback to cached data if there's no connection.
- **RideDetailsScreen**: **Offline-first** for reading and **online-first** for critical actions (applying to a ride, payment).
- **DashboardScreen**: **Offline-first** for initial reading and **online-first** for data refresh.
- **PaymentScreen**: Used a persistent payment verification state in **SharedPreferences** to handle connection drops during checkout.

### **Caching**
- Used **LRU memory cache + Hive** for **RideDetailsScreen** and **DashboardScreen**.
- **SharedPreferences** for search cache in **RidesSearchScreen** and **PaymentScreen**.

### **Local Storage**
- **SharedPreferences** for small and specific data (e.g., search cache, payment verification).
- **Hive** for more complex objects like ride details and dashboard snapshot.

### **Concurrency**
- **Future.wait** for parallel loading in **DashboardScreen**, **RideDetailsScreen**, and **PaymentScreen**.
- Used **StreamProvider.family** to handle reactive payment status and deep link retrieval.

---

## Business Questions (BQ)
- Implemented the BQ: **"How many rides are performed per day?"** as a **Type 1** BQ.

---

## Feature Summary
- Last search restoration
- Eventual connectivity and local caching in multiple screens
- Concurrency in data loading
- Local storage strategies using **SharedPreferences** and **Hive**
- Reactive payment status in PaymentScreen
- Ride history with **SQLite**

This documentation must be complete to be eligible for the oral exam.
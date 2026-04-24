# Sprint 3 – Strategies

This wiki documents our progress for Sprint 3, where the team has focused on making the application more reliable. Within this documentation, we provide the strategies to handle offline synchronization, local storage, and performance optimization through multi-threading and caching. It also shows the new business questions implemented by each member.

---


## 9.a List of implemented features (IF) Sprint 2 and 3

### Kotlin

| № | Feature | Description |
------- | ------- | -------- |
| 1 | Habit-Based Notifications | Sends notifications based on user behavior patterns and usage times to improve engagement. This is a Type 2 functionality. |
| 2 | 	Context-Aware Dark Mode (Time-Based) | Automatically adjusts the app theme based on time of day (Flutter) or based on the light (Kotlin) to improve user experience and accessibility. |
| 3 | Role Change authentication | Enables users to switch between passenger and driver roles dynamically, adapting the app behavior accordingly. |
| 4 | Add Review and Rating | Allows users to provide ratings and feedback for their drivers after a trip (Kotlin). |


### Flutter

| № | Feature | Description |
------- | ------- | -------- |
| 1 | Trust and Fairness Score Calculation | Calculates the Trust & Fairness score based on the information of cancellations, punctuality, and others, stored in the database.|
| 2 | Register and login | Allows new users to register in the application and then login with the information provided.|


## 9.b Business Questions

| № | BQ | Type | Responsible |
------- | ------- | -------- |-------- |
| 1 | How are passengers engaging with the post-ride feedback feature? | Type 3 | Mauricio |
| 2 | How are the amount of rides distributed along the day? | Type 4 | Raul |


## 9.c Eventual Connectivity 

### Eventual Connectivity Scenarios
| № | Scenario | Event Description | System Response | Group Member |
------- | ------- | -------- |-------- | -------- |
| 1 | No connectivity on login | The user is trying to log in with any third-party method in the app but has no internet connection (Wi-Fi or mobile) | **Network only**: The system does not allow login and informs the user to try again when a connection is available.| Jorge |
| 2 | No conectivity on user score | Saves the data so that when the user has no connection but needs to know his/her score, the application can show the user a partial score and inform that the score may not be so accurate because of lack of connection. | **Online First:** Because the app searches for the scores in the firestore database, however if no internet connection is achieved, then it calculates based on saved information. | Raul |


### Eventual Connectivity Diagrams

#### Scenario 1

<img height="300" alt="image" src="https://github.com/user-attachments/assets/757286a7-6f9a-4380-a2cf-71f508bedebe" />

#### Scenario 2

<img width="1024" height="190" alt="image" src="https://github.com/user-attachments/assets/25661653-fe1b-4182-9e74-e0eddddfb472" />


## 9.d Local Storage 

Some description

| № | Platform | Strategy |  Storage | Description | Group Member |
------- | ------- | -------- |-------- | ------- | ------- |
| 1 | Flutter | Ride History in DB | DB - SQLite | Implemented ride history using SQLite as local cache, with offline-first strategy for reading and online-first for refreshing. Used batch insert and ConflictAlgorithm.replace to handle duplicates. | Jorge |
| 2 | Flutter | Dark Mode preferences | Shared Preferences | Saves the dark mode so that the application remembers the preferences of a user. | Raul|

## 9.e Multi-threading

Some description

| № | Platform | Strategy | Description | Respondible |
------- | ------- | -------- | -------- | -------- |
| 1 | Flutter | Concurrency in RideDetailsScreen and PaymentScreen | Extended the concurrency pattern with Future.wait to load the ride, application, and payment record in parallel. We use X asyncronous function and 3 Y isolates | Jorge |
| 2 | Flutter | Concurrency in the user score calculation | The app can implement multithreading for the user trust score calculation. Since this process may involve reading multiple records, such as completed rides, payments, ratings, cancellations, and account age, the computation can be executed in a background thread or isolate. This prevents the UI from freezing while the score is calculated. | Raul |

## 9.f Caching

Some description

| № | Platform | Strategy |  Data Structure | Description | Responsible |
------- | ------- | -------- |-------- | ------- | ------- |
| 1 | Flutter | Caching in RideDetailsScreen and DashboardScreen. in DB | LRU memory cache + Hive | Used LRU memory cache + Hive for RideDetailsScreen and DashboardScreen. | Jorge |
| 2 | Flutter | Caching in user reviews | Map<String, List<Review>> | The app will use a caching strategy based on a Map<String, List<Review>>, where the key is the user ID and the value is the list of reviews associated with that user. This allows the app to quickly verify whether the reviews for a given user have already been loaded before making a new request to the server. | Raul |

---

## Ethics Video

[Link](https://youtu.be/33DPaCLGWgQ)


## Repo links

## Contribution table

Our team prioritized an equitable distribution of work; however, because many tasks were collaborative, standard activity metrics like commit counts or pull requests do not accurately reflect individual effort. Discrepancies in coding styles such as variations in commit size, task granularity, and time spent on pair programming or peer reviews, mean that raw data fails to capture the full scope of each member's contributions.

| Member | Contributions table |
| :--- | :--- |
| Raul Insuasty | - Implemented the eventual connectivity strategy for the Trust and Fairness score calculation. - Implemented a local storage strategy for the dark mode preferences in flutter. - Implemented a multithreading strategy for score calculation. - Implemented a chaching strategy to make the reviews retrieval faster.|

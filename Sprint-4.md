# Sprint 4 – App Implementation, BQs, Micro-optimization

This wiki documents Sprint 4 of the Wheels project. It builds on Sprint 2 (initial implementation) and Sprint 3 (reliability strategies), and covers the new features, new business questions, new views, micro-optimization work, and the consolidated value proposition.

Below, you can find an index with the main sections, and between brackets, the mapping to the task enumeration in the deliverable description:

* [0. Team and Platform Distribution](https://github.com/G06-ISIS3510-1/Project/wiki/Sprint-4#0-team-and-platform-distribution)
* [1. Value Proposition](https://github.com/G06-ISIS3510-1/Project/wiki/Sprint-4#1-value-proposition-max-10-pts) [Deliverable task: 2]
* [2. Sprint 4 — New Features](https://github.com/G06-ISIS3510-1/Project/wiki/Sprint-4#2-sprint-4--new-features-max-80-pts) [Deliverable task: 4]
* [3. Sprint 4 — New Views](https://github.com/G06-ISIS3510-1/Project/wiki/Sprint-4#3-sprint-4--new-views-max-15-pts) [Deliverable task: 5]
* [4. Sprint 4 — New Business Questions](https://github.com/G06-ISIS3510-1/Project/wiki/Sprint-4#4-sprint-4--new-business-questions-max-20-pts) [Deliverable task: 6]
* [5. Micro-optimizations](https://github.com/G06-ISIS3510-1/Project/wiki/Sprint-4#5-micro-optimization-max-40-pts) [Deliverable task: 3]
* [6. Consolidated list of functionalities and design details](https://github.com/G06-ISIS3510-1/Project/wiki/Sprint-4#6-consolidated-list-of-functionalities-and-design-details-s2--s3--s4) [Deliverable task: 7]
    * [6.1 Consolidated list of features](https://github.com/G06-ISIS3510-1/Project/wiki/Sprint-4#61-consolidated-list-of-features)
    * [6.2 Consolidated Business Questions](https://github.com/G06-ISIS3510-1/Project/wiki/Sprint-4#62-consolidated-business-questions-s2--s3--s4)
    * [6.3 Consolidated Eventual Connectivity Strategies](https://github.com/G06-ISIS3510-1/Project/wiki/Sprint-4#63-consolidated-eventual-connectivity-strategies)
    * [6.4 Consolidated Local Storage Strategies](https://github.com/G06-ISIS3510-1/Project/wiki/Sprint-4#64-consolidated-local-storage-strategies)
    * [6.5 Consolidated Multi-threading](https://github.com/G06-ISIS3510-1/Project/wiki/Sprint-4#65-consolidated-multi-threading-and-asynchronous-processing)
    * [6.6 Consolidated Caching Strategies](https://github.com/G06-ISIS3510-1/Project/wiki/Sprint-4#66-consolidated-caching-strategies)
* [7. Ethics Video](https://github.com/G06-ISIS3510-1/Project/wiki/Sprint-4#7-ethics-video-max-46-pts)
* [8. Repo Links](https://github.com/G06-ISIS3510-1/Project/wiki/Sprint-4#8-repo-links)
* [9. Contribution Table](https://github.com/G06-ISIS3510-1/Project/wiki/Sprint-4#9-contribution-table-sprint-4)

## 0. Team and Platform Distribution

Each Flutter member ships **one Sprint 4 feature** that covers **all four strategy columns** (multi-threading, local storage, caching, eventual connectivity) and delivers **two new views**. The Kotlin team mirrors this structure for their three features.

| Member | Platform | Sprint 4 feature | Views (S4, ×2) | New BQ (S4) | Micro-optimization target |
| --- | --- | --- | --- | --- | --- |
| Jorge Bustamante | Flutter | **Help Center & FAQ** | `HelpCenterScreen`, `HelpArticleScreen` | BQ-J4 (Type 3) — % of help sessions resolved without contacting support | `HelpCenterScreen` list rendering |
| Martín Del Gordo | Flutter | **Saved Destinations & Trip Planner** | `SavedDestinationsScreen`, `SavedDestinationDetailScreen` | BQ-M4 (Type 4) — Most-saved destinations across users | `RidesSearchScreen` rendering during scroll and filter changes |
| Raúl Insuasty | Flutter | **Smart Notifications & Inbox** | `NotificationInboxScreen`, `NotificationPreferencesScreen` | BQ-R4 (Type 3) — Notification open-rate within 1 h by category | `ReviewsScreen` image-heavy lists |
| Mauricio Urrego | Kotlin | **Persistent Notification Center & Management** | `NotificationsInboxScreen`, `NotificationDetailScreen` | BQ-O2 (Type 3) — Which features are drivers spending more time on? | Driver reviews aggregation optimization in `RideReviewModels.kt` |
| Samara Martínez | Kotlin | Favorite Drivers for Passengers | `FavoriteDriversActivity`, `FavoriteDriverDetailActivity` | BQ-K4-2 (Type 4) — Which drivers are saved most often as favorites by passengers? | `RidesNearMeActivity` nearby rides list rendering optimization |
| Andrés Neira | Kotlin | **Offline Ride Continuity & Draft Synchronization** | `CreateRideDraftsScreen`, `PendingRideSyncScreen` | BQ-K4-3 (Type 3) — What percentage of Create Ride drafts are eventually published successfully after being created offline? | `CreateRideScreen` draft autosave persistence optimization |

**Coverage matrix per feature.** Each row below collects ≥1 strategy in every column:

| Member / Feature | Multi-threading | Local Storage | Caching | EvC |
| --- | --- | --- | --- | --- |
| **Jorge — Help Center & FAQ** | `Isolate.spawn` for fuzzy search index + `Stream` for live FAQ updates + `Future.wait` + `async/await` | Hive (articles + bookmarks) + SharedPreferences (last query) | `MemoryLruCache<String, HelpArticle>` cap = 30 + `cached_network_image` for article images | Full offline browse once seeded, queued feedback + bookmarks reconciled on reconnect |
| **Martín — Saved Destinations** | `Isolate.spawn` for haversine distance batch + `Stream` from sqflite watch + `Future.wait` + `compute()` for JSON batches | SQLite (`saved_destinations`) + SharedPreferences (last quick-pick) | `LinkedHashMap<String, double>` cap = 64 LRU for distances + `cached_network_image` for thumbnails | Offline-first writes (`pending_sync=1`), `SavedDestinationsSyncWorker` flushes on reconnect |
| **Raúl — Smart Notifications** | Firestore `Stream` + `Isolate.spawn` for categorization + `Future.wait` + `async/await` | Hive (`notifications_inbox_box_v1`) + SharedPreferences (preferences/quiet hours) | `MemoryLruCache<String, NotificationDetail>` cap = 50 + `cached_network_image` for avatars | Offline browse from Hive, queued mark-read/archive, reconcile on reconnect |
| **Mauricio — Notification Center & Management** | Kotlin Coroutines + `StateFlow` for reactive inbox updates + background synchronization with `WorkManager` | Room persistence for inbox state, dismissed notifications, and read status + DataStore for notification settings | Repository-level notification snapshot caching + bitmap caching for notification thumbnails | Offline-first inbox access, queued delete/read operations, automatic sync reconciliation when connectivity is restored |
| Samara — Favorite Drivers for Passengers | Kotlin Coroutines with Dispatchers.IO + Dispatchers.Main for favorite-driver loading and synchronization | Room (favorite_drivers) + SharedPreferences | LruCache<String, FavoriteDriver> cap = 30 + Glide image cache for driver avatars | Offline-first writes (pending_sync=1), FavoriteDriverSyncWorker flushes pending favorite actions on reconnect |
| **Andrés — Offline Ride Continuity & Draft Synchronization** | Kotlin Coroutines + `Flow`/`StateFlow` for draft autosave and pending sync observation + `Dispatchers.IO` for Room/Firebase work | Room (`create_ride_drafts`, `pending_ride_publishes`, `pending_ride_actions`) + DataStore for restored auth/session continuity | `LruCache<String, CachedDriverRides>` cap = 16 for driver rides fallback + available ride cache refined as query/snapshot fallback | Offline-first Create Ride drafts, deferred publish queue, queued start/end/cancel/delete ride actions, and automatic reconciliation when connectivity returns |
---

## 1. Value Proposition (max 10 pts)

Wheels is a campus-first ride-sharing platform for Uniandes that turns daily commuting between students into a safer, cheaper, and more predictable experience. The value proposition crystallized after the Sprint 2/3 implementation work and is grounded in four pillars that map directly to features and business questions already shipped:

1. **Trusted community over open marketplace.** Through institutional login and the backend-driven Driver Reliability Score (S2, S3), the app filters interactions to verified peers and penalizes unreliable behavior automatically. BQs Q6 (cancellations), Q10 (post-ride rating adoption), and the Sprint 3 BQ on ride open-time give us measurable trust signals.
2. **Resilient by design.** Sprint 3 added eventual-connectivity strategies on every critical screen (search, details, dashboard, payment, create-ride, active-ride, wallet, withdrawal). Users can plan and recover work even on the unreliable Uniandes mobile networks — competitors in this niche generally fail closed.
3. **Insight-driven product loop.** A single analytics pipeline (Firestore → Power Query → Looker Studio) powers all BQs in a unified dashboard. This lets us tune ranking, notifications, and reliability scoring with live behavioral evidence instead of guesswork (S2 BQs answer "who", S3 BQs answer "when/how often", S4 BQs answer "what users prefer and what monetizes").
4. **Sticky engagement and reduced churn.** Sprint 4 adds three engagement multipliers — *Help Center & FAQ* (Jorge) so onboarding friction stops at the first article instead of at a support ticket, *Saved Destinations* (Martín) so frequent routes become one-tap actions, and *Smart Notifications & Inbox* (Raúl) so users don't lose context across sessions. Together they raise repeat-use without raising operational cost.

**Revenue model (planned, not yet billed):** transactional commission on completed paid rides (already routed via Mercado Pago), and a future *Wheels Pro* tier for drivers that unlocks deeper earnings analytics and notification targeting. Collected data so far (rides, cancellations, ratings, search queries, saved destinations, notification open events, help-session resolution) is the moat that keeps the loop honest.

---

## 2. Sprint 4 — New Features (max 80 pts)

Each Flutter feature below exercises **all four** strategy columns (Multi-threading, Local Storage, Caching, EvC) and ships **two new views**.

### 2.1 Flutter (Jorge, Martín, Raúl)

#### Feature F-S4-1 — Help Center & FAQ (Jorge)

**New views (×2).**
- `lib/features/help/presentation/screens/help_center_screen.dart` — search bar (debounced 300 ms), category grid (Account, Payments, Rides, Safety, Drivers), "Recently viewed" strip, "Most helpful" list, and an explicit "Contact support" CTA.
- `lib/features/help/presentation/screens/help_article_screen.dart` — article body with embedded images, "was this helpful?" feedback row, "Related articles" list, and a back-to-search action.

**What it does and why it is new.** No FAQ existed before Sprint 4. The Help Center reduces support load and acts as the entry point for BQ-J4 (proportion of help sessions that resolve without escalating to "contact support"). It is fully offline-readable once seeded.

##### Multi-threading strategy

- **`Isolate.spawn`** builds a fuzzy search index over all cached articles on first launch (or when the article corpus changes); subsequent searches dispatch the query into the isolate and receive a ranked list of `articleId`s. The isolate exchanges `SendPort`/`ReceivePort` messages with the UI isolate; only the resulting score-sorted ids cross the boundary.
- **`Stream<List<HelpArticle>>`** subscribed to Firestore `help_articles` for live FAQ updates and editorial fixes.
- **`Future.wait`** loads in parallel: cached articles (Hive), user bookmarks (Hive), categories (Hive), and last search query (SharedPreferences).
- **`async/await` + per-source handler** wraps individual article fetches and feedback submissions, surfacing error/loading state to the UI without coupling sources.

##### Local storage strategy 

- **Hive box `help_articles_box_v1`** stores the article corpus (titles, slugs, bodies in Markdown, category, last-updated timestamp, image URLs). Indexed in-memory by category and slug.
- **Hive box `help_bookmarks_box_v1`** stores user bookmarks (article id, savedAt, `pending_sync` flag).
- **Hive list `pending_help_feedback`** queues offline "was this helpful?" votes.
- **SharedPreferences key `help_last_query:<userId>`** stores the last typed query so the user resumes where they left off.

##### Caching strategy 

- **`MemoryLruCache<String, HelpArticle>`** from `lib/shared/cache/memory_lru_cache.dart` with `capacity = 30`. Justification: a help session typically visits 3–8 articles; 30 keeps the entire session hot across back-navigations and any related-article taps without bloating memory. `get()` promotes to most-recent; `put()` evicts least-recent when over capacity. Invalidation: any Firestore update for an article id evicts the entry; on re-read the fresh body is re-cached.
- **`cached_network_image`** for embedded article images with `memCacheWidth: 800` and a `placeholder` widget for graceful loading.

##### Eventual connectivity strategy

- Once the article corpus is seeded into Hive, the entire Help Center is **fully browsable offline** (search, read, related articles, bookmarks).
- "Was this helpful?" votes and new bookmarks are written to local Hive immediately and queued into `pending_help_feedback` / `pending_help_bookmarks`; `HelpFeedbackSyncWorker` flushes them on reconnect with retry-with-backoff.
- Article updates from the Firestore stream merge into Hive only when online; offline reads stay on the last known good version.

##### Files to create

- `lib/features/help/domain/entities/help_article.dart`
- `lib/features/help/domain/entities/help_category.dart`
- `lib/features/help/domain/entities/help_feedback.dart`
- `lib/features/help/data/models/help_article_model.dart`
- `lib/features/help/data/datasources/help_local_datasource.dart` (Hive)
- `lib/features/help/data/datasources/help_remote_datasource.dart` (Firestore)
- `lib/features/help/data/datasources/help_preferences_local_datasource.dart` (SharedPreferences)
- `lib/features/help/data/cache/help_articles_lru_cache.dart`
- `lib/features/help/data/isolates/help_search_index_isolate.dart`
- `lib/features/help/data/sync/help_feedback_sync_worker.dart`
- `lib/features/help/data/seed/help_articles_seed.dart` (initial corpus of ~20 markdown articles)
- `lib/features/help/data/repositories/help_repository_impl.dart`
- `lib/features/help/presentation/providers/help_providers.dart`
- `lib/features/help/presentation/screens/help_center_screen.dart`
- `lib/features/help/presentation/screens/help_article_screen.dart`
- `lib/features/help/presentation/widgets/help_category_card.dart`
- `lib/features/help/presentation/widgets/help_article_tile.dart`
- Register Hive boxes in `lib/shared/storage/app_hive.dart`
- Add `cached_network_image` to `pubspec.yaml`
- Add routes in `lib/router/app_routes.dart` + `app_router.dart`

---

#### Feature F-S4-2 — Saved Destinations & Trip Planner (Martín)

**New views (×2).**
- `lib/features/saved_destinations/presentation/screens/saved_destinations_screen.dart` — CRUD list of favorite destinations sorted by recency / use count; quick-add from current location; swipe-to-delete.
- `lib/features/saved_destinations/presentation/screens/saved_destination_detail_screen.dart` — single destination view with usage stats (last 5 visits, total ride count, average price), a small route preview from current location, and an action button that prefills `CreateRideScreen` / `RidesSearchScreen` with the destination.

**What it does and why it is new.** Sprint 3's "Last Ride Search Restoration" stored only the most recent search. This is a managed collection per user, persisted across sessions with full CRUD, offline-first writes, and a deferred sync to Firestore. Powers BQ-M4.

##### Multi-threading strategy

- **`Isolate.spawn`** for haversine-distance batch: when the user opens the list, distances from current location to every saved destination are computed in an isolate (cheap per item, but the list can grow + we want to keep the UI buttery on scroll).
- **`Stream<List<SavedDestination>>`** exposed by the local repository via a `StreamController` re-emitting on every SQLite write.
- **`Future.wait`** bootstraps in parallel: SQLite read, current GPS location, last quick-pick from SharedPreferences.
- **`compute()`** is used for JSON encoding/decoding of sync batches when flushing pending writes to Firestore (off the UI isolate).

##### Local storage strategy

- **SQLite (`sqflite`)** table `saved_destinations` with relational schema:
  - columns `(id INTEGER PK, user_id TEXT, name TEXT, address TEXT, lat REAL, lng REAL, created_at INTEGER, last_used_at INTEGER, use_count INTEGER, remote_id TEXT, pending_sync INTEGER DEFAULT 0)`;
  - indexes on `(user_id, last_used_at DESC)` and `(user_id, use_count DESC)` for the two list orderings;
  - `UNIQUE(user_id, address)` prevents duplicates per user.
- **SharedPreferences key `saved_destinations_last_pick:<userId>`** stores the most-recently picked destination id for one-tap prefill on `CreateRideScreen` / `RidesSearchScreen`.

##### Caching strategy

- **`LinkedHashMap<String, double>` capped at 64 entries** acting as an LRU for computed haversine distances keyed by `<destinationId>:<locationBucketLatLng>` (location bucketed to ~100 m grid so small GPS jitter does not invalidate the cache). Justification: most users have ≤ 20 saved destinations × ~3 typical campus locations = ~60 hot entries; 64 covers that with low memory footprint. LRU eviction on `put` when size > 64. Invalidation when the user moves into a new 100 m bucket or when a destination's lat/lng changes.
- **`cached_network_image`** for destination thumbnails (Google Places photo or user-uploaded image) with `memCacheWidth/Height` matched to the tile size.

##### Eventual connectivity strategy

- Offline-first writes: add/edit/delete update SQLite immediately and set `pending_sync = 1`.
- `SavedDestinationsSyncWorker` listens to `connectivityStatusProvider`. On reconnect, it streams pending rows to `users/{uid}/saved_destinations` on Firestore and writes back the `remote_id`.
- Reads are always local — no skew if the user opens the screen offline.
- Conflict policy: last-write-wins by `last_used_at`. A destination deleted offline but updated remotely is reconciled to the latest `last_used_at`.

##### Files to create

- `lib/features/saved_destinations/domain/entities/saved_destination.dart`
- `lib/features/saved_destinations/data/models/saved_destination_model.dart`
- `lib/features/saved_destinations/data/datasources/saved_destinations_local_datasource.dart` (sqflite)
- `lib/features/saved_destinations/data/datasources/saved_destinations_remote_datasource.dart`
- `lib/features/saved_destinations/data/sync/saved_destinations_sync_worker.dart`
- `lib/features/saved_destinations/data/isolates/distance_batch_isolate.dart`
- `lib/features/saved_destinations/data/cache/saved_destinations_distance_cache.dart`
- `lib/features/saved_destinations/data/repositories/saved_destinations_repository_impl.dart`
- `lib/features/saved_destinations/presentation/providers/saved_destinations_providers.dart`
- `lib/features/saved_destinations/presentation/screens/saved_destinations_screen.dart`
- `lib/features/saved_destinations/presentation/screens/saved_destination_detail_screen.dart`
- `lib/features/saved_destinations/presentation/widgets/saved_destination_tile.dart`
- `lib/features/saved_destinations/presentation/widgets/saved_destinations_chip.dart` (reused in CreateRide / Search)
- Integrate `SavedDestinationsChip` in `create_ride_screen.dart` and `rides_search_screen.dart`
- Add routes in router

---

#### Feature F-S4-3 — Smart Notifications & Inbox (Raúl)

**New views (×2).**
- `lib/features/notifications/presentation/screens/notification_inbox_screen.dart` — categorized list, filter chips per category (ride, payment, system, promo), swipe-to-mark-read, badge count, infinite scroll.
- `lib/features/notifications/presentation/screens/notification_preferences_screen.dart` — user controls per-category opt-in/opt-out, quiet-hours (do-not-disturb time window), push vs in-app delivery toggle.

**What it does and why it is new.** Sprint 2 sent push notifications based on usage habits. Sprint 3 only scaffolded a `notifications_remote_datasource` without a real inbox UI. Sprint 4 ships an end-to-end inbox: persistent history, user-managed preferences, queued offline actions, and analytics events that feed BQ-R4.

##### Multi-threading strategy

- **`Stream<NotificationEvent>`** subscribed to a Firestore `users/{uid}/notifications` collection via `snapshots()`. Live updates flow into the inbox state via Riverpod `StreamProvider`.
- **`Isolate.spawn`** runs a dedicated isolate to *categorize and group* the inbox once the local Hive history exceeds 200 entries (sort-by-recency, group-by-category, compute unread counts). The isolate exchanges `SendPort`/`ReceivePort` messages with the UI isolate; only the resulting `InboxView` DTOs cross the boundary.
- **`Future.wait`** is used for the bootstrap pass that loads in parallel: cached inbox, preferences (SharedPreferences), and the first remote snapshot.
- **`async/await` + per-source handler** wraps each individual mutation (mark-as-read, archive, snooze) and surfaces error/loading state to the UI without coupling sources.

##### Local storage strategy

- **Hive box `notifications_inbox_box_v1`** stores the durable inbox history (last 200 notifications, each a versioned JSON snapshot with `id`, `category`, `title`, `body`, `senderId`, `senderAvatarUrl`, `deliveredAt`, `readAt`, `archivedAt`).
- **Hive list `pending_notification_actions`** stores queued offline actions (`mark_read`, `archive`, `snooze`) that flush on reconnection.
- **SharedPreferences key `notification_preferences:<userId>`** stores per-category toggles, quiet-hours range, and push/in-app preference flags.

##### Caching strategy

- **`MemoryLruCache<String, NotificationDetail>`** from `lib/shared/cache/memory_lru_cache.dart` with `capacity = 50`. Justification: average active user has 10–30 unread notifications; 50 keeps the typical recent set hot for back-navigation without bloating memory. `get()` promotes to most-recent, `put()` evicts least-recent over capacity. Invalidation: any `markAsRead`/`archive` updates the entry in place; remote pushes invalidate by `notificationId`.
- **`cached_network_image`** for sender avatars with `memCacheWidth: 96` / `memCacheHeight: 96` (matches list-tile render size).

##### Eventual connectivity strategy

- Offline-first read: inbox is fully browsable from Hive even when offline.
- `markAsRead`, `archive`, and `snooze` are written to Hive immediately and queued in `pending_notification_actions`.
- `NotificationActionsSyncWorker` listens to `connectivityStatusProvider` and flushes the queue on reconnect (idempotent, retries with exponential backoff).
- On reconnect, the live `Stream` resumes and reconciles any notifications that arrived during the offline window.

##### Files to create

- `lib/features/notifications/domain/entities/notification_detail.dart`
- `lib/features/notifications/domain/entities/notification_preferences.dart`
- `lib/features/notifications/data/models/notification_detail_model.dart`
- `lib/features/notifications/data/models/notification_preferences_model.dart`
- `lib/features/notifications/data/datasources/notifications_local_datasource.dart` (Hive)
- `lib/features/notifications/data/datasources/notification_preferences_local_datasource.dart` (SharedPreferences)
- `lib/features/notifications/data/cache/notifications_lru_cache.dart`
- `lib/features/notifications/data/isolates/notifications_categorize_isolate.dart`
- `lib/features/notifications/data/sync/notification_actions_sync_worker.dart`
- Update `lib/features/notifications/data/repositories/notifications_repository_impl.dart`
- `lib/features/notifications/presentation/providers/notifications_inbox_providers.dart`
- `lib/features/notifications/presentation/screens/notification_inbox_screen.dart`
- `lib/features/notifications/presentation/screens/notification_preferences_screen.dart`
- `lib/features/notifications/presentation/widgets/notification_list_tile.dart`
- `lib/features/notifications/presentation/widgets/notification_category_filter_bar.dart`
- Register Hive boxes
- Add routes in router

---

### 2.2 Kotlin
#### Feature K-S4-1 — Favorite Drivers for Passengers (Samara)

**New views (×2).**

* `FavoriteDriversActivity` — displays the passenger’s saved favorite drivers with sorting options by rating / recent interactions, quick-access actions, trust score badges, and remove-from-favorites functionality.
* `FavoriteDriverDetailActivity` — displays detailed driver information including profile image, trust score, completed rides, average rating, preferred routes, recent ride history, and a quick-booking shortcut for rides created by that driver.

**What it does and why it is new.** Unlike Sprint 3’s Nearby Rides and Frequent Destinations features, which focused on location and destination patterns, this feature introduces persistent passenger-driver preference relationships. Passengers can now save trusted drivers as favorites and quickly reconnect with them in future rides, improving trust, ride continuity, and user retention. The feature also powers BQ-K4-2 by tracking which drivers are most frequently favorited across the platform.

##### Multi-threading strategy

* **Kotlin Coroutines with `Dispatchers.IO`** load favorite drivers from Room and synchronize pending favorite actions with Firestore asynchronously.
* **`Dispatchers.Main`** updates RecyclerView state and UI components without blocking rendering.
* **Parallel asynchronous loading** retrieves local favorite drivers, cached driver profiles, and remote synchronization state simultaneously using coroutines.
* **Background synchronization** runs independently through `FavoriteDriverSyncWorker` to avoid blocking user interaction while favorite actions are uploaded.

##### Local storage strategy

* **Room Database (`favorite_drivers`)** stores:

  * `driverId`
  * `driverName`
  * `rating`
  * `trustScore`
  * `completedRides`
  * `savedAt`
  * `pendingSync`
* Indexed locally by `savedAt DESC` and `rating DESC` to support fast sorting and retrieval.
* **SharedPreferences** stores:

  * favorite driver sorting preference,
  * last opened favorite driver,
  * selected filter state.

##### Caching strategy

* **`LruCache<String, FavoriteDriver>`** with `capacity = 30` stores recently opened favorite driver profiles in memory to reduce repeated database reads and improve detail screen loading performance.
* **Glide image caching** is used for driver profile images and avatars with automatic memory and disk caching.
* Cache invalidation occurs automatically when a driver’s rating or trust score changes.

##### Eventual connectivity strategy

* Favorite actions performed offline are stored locally in Room with `pendingSync = true`.
* The UI updates immediately even without internet connectivity, preserving the favorite state locally.
* `FavoriteDriverSyncWorker` automatically synchronizes pending favorite actions once connectivity returns.
* Reads always prioritize local Room data to maintain offline continuity.
* Conflict resolution uses the latest modification timestamp when local and remote favorite states differ.

##### Files to create

* `FavoriteDriver.kt`
* `FavoriteDriverEntity.kt`
* `FavoriteDriverDao.kt`
* `FavoriteDriverDatabase.kt`
* `FavoriteDriverRepository.kt`
* `FavoriteDriverRepositoryImpl.kt`
* `FavoriteDriverRemoteDataSource.kt`
* `FavoriteDriverLocalDataSource.kt`
* `FavoriteDriverCache.kt`
* `FavoriteDriverSyncWorker.kt`
* `FavoriteDriversViewModel.kt`
* `FavoriteDriversActivity.kt`
* `FavoriteDriverDetailActivity.kt`
* `FavoriteDriverAdapter.kt`

---

#### Feature F-S4-2 — Notification Center & Management (Mauricio)

**New views (×2).**

* `app/src/main/java/com/wheels/app/features/notifications/presentation/ui/NotificationsInboxScreen.kt` — persistent notification inbox with grouped notifications, unread indicators, swipe-to-delete, and pull-to-refresh synchronization.
* `app/src/main/java/com/wheels/app/features/notifications/presentation/ui/NotificationDetailScreen.kt` — detailed notification view with contextual ride/payment information and notification state management.

**What it does and why it is new.** Previous sprints only supported transient push notifications without a persistent in-app history. Sprint 4 introduces a complete notification center for Kotlin Android: durable inbox storage, offline interaction support, queued synchronization actions, and notification analytics tied to BQ-R2 ("Which features are drivers spending more time on?"). Drivers can now revisit, manage, and clear notifications even after the original push notification disappears.

##### Multi-threading strategy

* **Kotlin Coroutines + `StateFlow`** power reactive inbox updates between the repository, ViewModel, and UI layers. Notification state changes propagate automatically to Compose screens without manual refreshes.
* **`Dispatchers.IO`** is used for Room database operations, remote synchronization, and notification deletion tasks so expensive operations never block the main UI thread.
* **`WorkManager` background workers** periodically synchronize notification states and flush queued offline operations even when the app is minimized or temporarily closed.
* **Structured concurrency with `viewModelScope.launch`** isolates inbox operations (`markAsRead`, `deleteNotification`, `refreshInbox`) and exposes loading/error states independently to the UI.

##### Local storage strategy

* **Room database `notifications_table`** stores persistent inbox history, notification metadata, read state, timestamps, and cached notification content for offline browsing.
* **Room table `pending_notification_actions`** stores deferred operations such as delete and mark-as-read actions while offline.
* **Proto DataStore `notification_preferences.pb`** stores notification preferences including muted categories, inbox filters, and notification behavior configuration.

##### Caching strategy

* **Repository-level in-memory cache** stores the latest notification snapshots to reduce repeated Room queries during rapid inbox navigation and screen recompositions.
* **Image caching** caches notification thumbnails and sender avatars using memory and disk caching layers optimized for Android image loading.
* **ViewModel state retention** keeps recently loaded notification details alive across configuration changes and short navigation cycles to reduce redundant fetches.

##### Eventual connectivity strategy

* Offline-first inbox browsing allows users to access previously synchronized notifications without connectivity.
* Delete and mark-as-read operations are applied locally first and inserted into `pending_notification_actions`.
* `NotificationSyncWorker` retries queued operations automatically once connectivity is restored using `WorkManager` retry policies.
* When the device reconnects, remote notification state is reconciled with local Room state to prevent duplicate or inconsistent inbox entries.

#### Feature A-S4-3 — Offline Ride Continuity & Draft Synchronization (Andrés)

**New views (×2).**

* `CreateRideDraftsScreen` — displays locally persisted Create Ride drafts, synchronization status (`Pending`, `Synced`, `Failed`), retry actions, and quick draft restoration into the Create Ride flow.
* `PendingRideSyncScreen` — displays pending ride operations waiting for synchronization (`publish`, `cancel`, `start`, `complete`, `delete`) with retry metadata, timestamps, connectivity indicators, and synchronization history.

**What it does and why it is new.** Previous sprints introduced Create Ride, Active Ride Management, trust score synchronization, and passenger ride flows, but all of them still depended heavily on stable connectivity. Sprint 4 introduces resilient offline ride continuity through deferred synchronization, local persistence, cache fallback, and background reconciliation. Drivers can now continue interacting with critical ride flows even under unstable connectivity conditions without losing operational state. The feature also supports BQ-A4 by tracking how often drivers use the “Use current location” functionality when creating rides.

##### Multi-threading strategy

* **Kotlin Coroutines + `Flow` / `StateFlow`** propagate draft updates, pending synchronization queues, and connectivity-aware repository state reactively across the ViewModel and Compose layers.
* **`Dispatchers.IO`** executes Room operations, Firebase synchronization, draft persistence, and cache updates asynchronously to avoid blocking the main thread.
* **Debounced persistence pipelines** implemented with `MutableSharedFlow`, `debounce()`, `distinctUntilChanged()`, and `collectLatest()` reduce unnecessary Room writes during transient typing interactions in Create Ride.
* **Background synchronization workers** process pending ride actions independently from the UI lifecycle and retry failed synchronization tasks when connectivity returns.

##### Local storage strategy

* **Room database `create_ride_drafts`** stores locally persisted Create Ride drafts including:
  * `driverId`
  * `origin`
  * `destination`
  * `description`
  * `availableSeats`
  * `departureAt`
  * `usedCurrentLocationOrigin`
  * `usedCurrentLocationDestination`
  * `updatedAtMillis`
* **Room database `pending_ride_publishes`** stores deferred ride publication operations with:
  * synchronization status,
  * retry counters,
  * error metadata,
  * timestamps.
* **Room database `pending_ride_actions`** stores offline operational actions including:
  * `START`
  * `COMPLETE`
  * `CANCEL`
  * `DELETE`
* **DataStore** stores lightweight session continuity metadata and active role restoration state to preserve protected navigation continuity while offline.

##### Caching strategy

* **`LruCache<String, CachedDriverRides>`** with `capacity = 16` stores recently accessed driver rides in memory to reduce repeated Firestore queries and improve offline fallback behavior.
* **Available rides in-memory cache** stores recently observed passenger ride snapshots to provide connectivity-aware fallback during temporary disconnections.
* Cache entries use timestamp-based invalidation and are refreshed automatically after successful Firestore synchronization.
* The caching strategy follows the **temporal locality principle**, prioritizing recently accessed ride data while automatically evicting colder entries when memory limits are reached.

##### Eventual connectivity strategy

* Create Ride drafts are persisted locally immediately and survive:
  * process death,
  * app restart,
  * temporary offline states.
* Ride publish operations performed without connectivity are inserted into `pending_ride_publishes` and marked as `PENDING`.
* Active ride operations (`cancel`, `start`, `complete`, `delete`) are applied optimistically in the UI and stored locally inside `pending_ride_actions`.
* Synchronization workers automatically retry pending operations once connectivity returns.
* Firestore and Cloud Functions remain the authoritative backend source of truth:
  * trust score updates,
  * cancellation analytics,
  * and synchronization reconciliation occur only after backend confirmation.
* Conflict resolution prioritizes the latest synchronized operation timestamp.

##### Files to create

* `CreateRideDraft.kt`
* `CreateRideDraftEntity.kt`
* `PendingRidePublish.kt`
* `PendingRidePublishEntity.kt`
* `PendingRideAction.kt`
* `PendingRideActionEntity.kt`
* `RideOfflineDao.kt`
* `RideOfflineDatabase.kt`
* `RideOfflineRepository.kt`
* `RideOfflineRepositoryImpl.kt`
* `AvailableRidesLocalCache.kt`
* `DriverRidesLocalCache.kt`
* `AuthSessionLocalStore.kt`
* `RidePublishSyncWorker.kt`
* `RideActionSyncWorker.kt`
* `CreateRideDraftsViewModel.kt`
* `PendingRideSyncViewModel.kt`
* `CreateRideDraftsScreen.kt`
* `PendingRideSyncScreen.kt`
---

## 3. Sprint 4 — New Views (max 15 pts)

| ID | Platform | View | Member |
| --- | --- | --- | --- |
| V-S4-1 | Flutter | `HelpCenterScreen` | Jorge |
| V-S4-2 | Flutter | `HelpArticleScreen` | Jorge |
| V-S4-3 | Flutter | `SavedDestinationsScreen` | Martín |
| V-S4-4 | Flutter | `SavedDestinationDetailScreen` | Martín |
| V-S4-5 | Flutter | `NotificationInboxScreen` | Raúl |
| V-S4-6 | Flutter | `NotificationPreferencesScreen` | Raúl |
| V-S4-7 | Kotlin | `NotificationInboxScreen` | Mauricio |
| V-S4-8 | Kotlin | `NotificationPreferencesScreen` | Mauricio |
| V-S4-9 | Kotlin | `FavoriteDriversActivity`| Samara |
| V-S4-10 | Kotlin | `FavoriteDriverDetailActivity` | Samara (or her second view) |
| V-S4-11 | Kotlin | `CreateRideDraftsScreen` | Andrés |
| V-S4-12 | Kotlin | `PendingRideSyncScreen` | Andrés |

> Spec requires `views_in_platform_a + views_in_platform_b = X` where X ≥ 6. We are overdelivering on the Flutter side (6 views from 3 members) to maximize the BQ/feature points.

---

## 4. Sprint 4 — New Business Questions (max 20 pts)

All Sprint 4 BQs are powered by the same analytics pipeline used in Sprint 2/3 (Firestore → Power Query → Looker Studio) and visualized in the **same single Looker Studio dashboard**.

| ID | BQ | Type | Member | Implementation view (App side) | Data source |
| --- | --- | --- | --- | --- | --- |
| **BQ-J4** | **What proportion of Help Center sessions resolve without escalating to "contact support"?** | **3** | Jorge | `HelpCenterScreen` footer banner ("This week: 81% solved without support") + Looker tile | `help_events` collection: `help_session_started`, `help_article_viewed`, `help_contact_support_clicked` |
| BQ-M4 | Which destinations do users most frequently save as favorites? | 4 | Martín | `SavedDestinationsScreen` "Trending on campus" section + Looker tile (bar) | `users/{uid}/saved_destinations` collection group, grouped by normalized address |
| BQ-R4 | What proportion of in-app notifications are opened by users within 1 hour of delivery, segmented by category and time-of-day? | 3 | Raúl | `NotificationInboxScreen` header strip ("Open-rate this week: 64%") + Looker tile (stacked bar by category × hour-bucket) | `notification_events` collection: `notification_sent` and `notification_opened` events |
| BQ-O4 | Which features are drivers spending more time on?| 3| Mauricio | N/A | Users behavior and clicks |
| BQ-K4-2 | Which drivers are saved most often as favorites by passengers? | 4 | Samara | FavoriteDriversActivity “Most Favorited Drivers” section + Looker tile (ranking chart by number of favorites) | favorite_driver_events collection grouped by driverId |
| BQ-K4-3 | What percentage of Create Ride drafts are eventually published successfully after being created offline? | 3 | Andrés | `PendingRideSyncScreen` synchronization summary card + Looker tile (published vs failed vs pending drafts) | `pending_ride_publish_events` collection: `draftCreated`, `publishRetried`, `publishSucceeded`, `publishFailed`, `syncedAt` |

**Why BQ-J4 is Type 3.** Type 3 questions in our wiki are explicitly engagement/proportion/time-window metrics (e.g., S2-Q10: "What percentage of users rate after a ride?", S3-Andrés: "How long does a ride stay open before being completed/cancelled?"). BQ-J4 is a clean proportion (`1 − contact_support_clicks / help_sessions_started`) with a clear weekly aggregation.

**No overlap with prior sprints.**
- Sprint 2 BQs: new users/week (Jorge), peak usage time (Martín), cancellation rate (Andrés), rating adoption (Mauricio), top drivers (Raúl), frequent destinations of a single user (Samara).
- Sprint 3 BQs: ride distribution by time/day (Martín, Raúl), feedback engagement (Mauricio), rides per day (Jorge), Rides-Near-Me usage frequency (Samara), open-time of rides (Andrés).
- Sprint 4 BQs touch new entities (help articles, saved destinations, notifications) and ask new aggregations.

---

## 5. Micro-optimization (max 40 pts)

Each Flutter member picks one existing screen (S2/S3), profiles it **before** any change, applies a focused optimization, profiles it **again**, and includes both screenshots + code snippets in this section. Use **Flutter DevTools → Performance** (and **Memory** when relevant) on a release build, on a real Android device.

## 5.1 Jorge — `HelpCenterScreen` list rendering

**Device:** Samsung Galaxy S20 FE, Android 13, 120 Hz display (frame budget = 8.33 ms). **Build:** `flutter run --profile`. **Engine:** Impeller.

### Hypothesis

`_HelpBrowseView` was one monolithic `ConsumerWidget` that watched three providers in a single `build()` and emitted a single `ListView` of mixed children: category grid + recently-viewed horizontal strip + most-helpful list + BQ-J4 banner + contact-support CTA. Whenever any one of those providers re-emitted, the entire view rebuilt and repainted together, even though only one section had actually changed.

The list-based screens (`_HelpCategoryListing`, `_HelpSearchResults`) used `ListView.separated` without per-tile `RepaintBoundary`, so scroll repaints cascaded across every visible tile.

### Fix

- Split `_HelpBrowseView` into independent `Consumer` sections — `_CategoryGridSection`, `_RecentlyViewedSection`, `_MostHelpfulSection`, `_ContactSupportSection`. Each is wrapped in `RepaintBoundary`, so a change in one section never invalidates the others' layers.
- Wrap every `HelpArticleTile` and `HelpCategoryCard` in `RepaintBoundary` inside the long lists. Combined with `addRepaintBoundaries: false` on the parent `ListView`, this puts the boundary at exactly the right granularity — one per tile, no double-wrapping.
- Bump `cacheExtent` to 600 px on the affected `ListView`s so off-screen tiles finish their first build before they become visible.
- Set `addAutomaticKeepAlives: false` because the tiles are stateless and do not need keep-alive state across off-screen / on-screen transitions.

### Before / after on the worst-case frame

| Scenario | Raster — before | Raster — after | Δ |
| --- | --- | --- | --- |
| **Browse view** | **28.2 ms** (frame 656, "Raster Jank Detected", 3.4× over 8.33 ms budget) | **8.5 ms** (frame 656, "no jank detected", 1.02× budget) | **−70 %** |
| **Category listing** | **9.6 ms** (frame 1520, "Raster Jank Detected", 1.15× budget) | **2.5 ms** (frame 3543, "no jank detected", 0.30× budget) | **−74 %** |

Both worst-case frames went from being explicitly flagged with "Raster Jank Detected" by Flutter DevTools to "No suggestions for this frame - no jank detected". The browse-view scroll, which previously had a visible 28 ms spike, now sits within the 120 Hz budget for every frame in the captured 5-second window.

### Evidence

### Browse view scroll — before / after

<table>
<tr>
<th>Before</th>
</tr>
<tr>
<td>
<img width="100%" alt="browse-frame-chart-before" src="https://github.com/user-attachments/assets/bc2c3407-83f6-4302-9546-64c66bb6020e" />
<p><b>Frame timeline.</b> Visible 28 ms raster spike at frame 656.</p>
</td>
</tr>
<tr>
<td>
<img width="100%" alt="browse-frame-analysis-before" src="https://github.com/user-attachments/assets/4128347e-0a97-48fb-ab47-96b61da5d6c7" />
<p><b>Frame 656 detail.</b> Raster <b>28.2 ms</b> — "Raster Jank Detected".</p>
</td>
</tr>
</table>

<br/>

<table>
<tr>
<th>After</th>
</tr>
<tr>
<td>
<img width="100%" alt="browse-frame-chart-after" src="https://github.com/user-attachments/assets/6b07c8fc-acb1-4bc3-af81-4fc6cacadcee" />
<p><b>Frame timeline (Same scroll as before).</b> No spikes; every frame within the 8.3 ms budget.</p>
</td>
</tr>
<tr>
<td>
<img width="100%" alt="browse-frame-analysis-after" src="https://github.com/user-attachments/assets/aef578ab-8bb3-431e-8ac7-3114a1206806" />
<p><b>Frame 656 detail.</b> Raster <b>8.5 ms</b> — "No suggestions for this frame - no jank detected".</p>
</td>
</tr>
</table>

### Category listing scroll — before / after

<table>
<tr>
<th>Before</th>
</tr>
<tr>
<td>
<img width="100%" alt="category-frame-chart-before" src="https://github.com/user-attachments/assets/d8e95d82-bbc5-4d48-aa99-f85320dac9c5" />
<p><b>Frame timeline.</b> Several jank spikes during the 5-second scroll.</p>
</td>
</tr>
<tr>
<td>
<img width="100%" alt="category-frame-analysis-before" src="https://github.com/user-attachments/assets/459165cb-46db-4cc7-ac93-fedc73ddccfb" />
<p><b>Frame 1520 detail.</b> Raster <b>9.6 ms</b> — "Raster Jank Detected".</p>
</td>
</tr>
</table>

<br/>

<table>
<tr>
<th>After</th>
</tr>
<tr>
<td>
<img width="100%" alt="category-frame-chart-after" src="https://github.com/user-attachments/assets/d16073e0-278a-448f-be72-e580c48a9d4a" />
<p><b>Frame timeline (Same scroll).</b> Bars are flat; raster stays well under budget.</p>
</td>
</tr>
<tr>
<td>
<img width="100%" alt="category-frame-analysis-after" src="https://github.com/user-attachments/assets/91582a67-35c7-4896-8a1a-f11e59da549c" />
<p><b>Frame 3543 detail.</b> Raster <b>2.5 ms</b> — "No suggestions for this frame - no jank detected".</p>
</td>
</tr>
</table>

### Code diff (representative snippet — full diff in branch `feature/help-microopt-#143`)

```dart
// before
class _HelpBrowseView extends ConsumerWidget {
  Widget build(BuildContext context, WidgetRef ref) {
    final counts         = ref.watch(helpCategoryCountsProvider);
    final recentlyViewed = ref.watch(helpRecentlyViewedArticlesProvider);
    final mostHelpful    = ref.watch(helpMostHelpfulProvider);
    return ListView(children: [ /* one big tree with 4 sections */ ]);
  }
}

// after
class _HelpBrowseView extends StatelessWidget {
  Widget build(BuildContext context) {
    return ListView(
      cacheExtent: 600,
      addAutomaticKeepAlives: false,
      children: [
        RepaintBoundary(child: _CategoryGridSection(...)),    // watches counts only
        RepaintBoundary(child: _RecentlyViewedSection(...)),  // watches recent only
        RepaintBoundary(child: _MostHelpfulSection(...)),     // watches most-helpful only
        RepaintBoundary(child: HelpResolutionRateBanner()),   // BQ-J4 banner
        RepaintBoundary(child: _ContactSupportSection(...)),
      ],
    );
  }
}

// per-tile guard in long lists
ListView.separated(
  cacheExtent: 600,
  addAutomaticKeepAlives: false,
  addRepaintBoundaries: false,
  itemBuilder: (_, i) => RepaintBoundary(child: HelpArticleTile(...)),
  ...
)
```

### Why this works

- A `RepaintBoundary` introduces a separate compositor layer. When the parent rebuilds but the boundary's subtree did not change, Flutter reuses the cached layer instead of repainting it — that is where the 28.2 ms → 8.5 ms gain on the browse view comes from.
- Splitting the monolithic `ConsumerWidget` into per-section `Consumer`s shrinks the build scope. The dirty section is the only one whose `build()` runs; the rest stays clean.
- `addRepaintBoundaries: false` removes Flutter's default per-child `RepaintBoundary`, which would have nested redundantly inside our explicit one and added pointless layers.
- `cacheExtent: 600` pre-builds tiles roughly one screen-height ahead of the viewport so scroll never blocks on layout for a newly visible tile.

## 5.2 Martín — `RidesSearchScreen` rendering during scroll and filter changes

**Device:** Pixel 7 API 35 emulator, Android 15.  
**Build:** `flutter run --profile`  
**Engine:** Impeller

### Hypothesis

`RidesSearchScreen` was rendering ride results eagerly inside a single scrollable layout. The screen combined the gradient header, search form, sort chips, Smart Match banner, and the full results list in one scroll tree. Inside the results section, all ride cards were emitted at once using a `Column + for`, so off-screen cards were still being built and painted during scroll.

Because each ride card is visually rich, containing avatar, rating row, verification badge, large fare text, route container, and metrics, this eager rendering increased raster cost during scroll and filter changes. The baseline capture in Flutter DevTools confirmed that the bottleneck was primarily in rasterization rather than in Dart-side UI work.

### Fix

- Replaced eager result rendering (`Column + for`) with lazy sliver-based rendering using `CustomScrollView` + `SliverList.builder`.
- Removed the older eager scroll composition so the results list is now built only as needed by the viewport.
- Wrapped visually independent sections in `RepaintBoundary`:
  - `AppGradientHeader`
  - search card
  - sort bar
  - Smart Match notice
  - cached-results notice
  - section title
  - each `_RideResultCard`
- Increased `cacheExtent` to `720` so nearby cards can finish building slightly ahead of the viewport during fast scroll.

### Before / after on the worst-case frame

| Scenario | Raster — before | Raster — after | Δ |
| --- | --- | --- | --- |
| **Scroll + filter interaction** | **22.5 ms** (frame 1647, `Raster Jank Detected`) | **21.8 ms** (frame 2615, `Raster Jank Detected`) | **−3.1%** |

### Qualitative improvement

Although the worst-case raster frame remained above budget, the timeline became noticeably more stable after the change:

- fewer red jank bars across the recorded interaction
- smoother scroll during repeated filter changes
- average FPS improved from **59 FPS** to **60 FPS**

This means the optimization did not fully eliminate raster jank, but it **reduced the frequency of spikes and stabilized the overall interaction**.

### Evidence

#### Before

- **Frame timeline.** Multiple jank spikes appeared during scroll and filter changes, with repeated red bars across the captured interaction.
- **Frame 1647 detail.** Raster **22.5 ms** — `Raster Jank Detected`.

#### After

- **Frame timeline.** The interaction became more stable, with fewer red bars and a steadier frame distribution.
- **Frame 2615 detail.** Raster **21.8 ms** — `Raster Jank Detected`.

### Code diff (representative snippet)

```dart
// before
Widget _buildResultsSection(List<RidesEntity> results, ...) {
  return Column(
    children: [
      _sectionTitle('Available Drivers', '${results.length} rides'),
      for (var index = 0; index < results.length; index++) ...[
        _RideResultCard(...),
        const SizedBox(height: AppSpacing.m),
      ],
    ],
  );
}

// after
Widget _buildResultsSection(
  List<RidesEntity> results, {
  bool isCached = false,
  required bool isOnline,
}) {
  return SliverMainAxisGroup(
    slivers: [
      SliverToBoxAdapter(
        child: RepaintBoundary(
          child: _sectionTitle('Available Drivers', '${results.length} rides'),
        ),
      ),
      SliverList.builder(
        itemCount: results.length,
        itemBuilder: (context, index) {
          final ride = results[index];
          return Padding(
            padding: const EdgeInsets.only(bottom: AppSpacing.m),
            child: RepaintBoundary(
              child: _RideResultCard(
                ride: ride,
                isBestMatch: _sort == RideSortOption.smartMatch && index == 0,
                onTap: () => context.go(AppRoutes.rideDetailsById(ride.id)),
              ),
            ),
          );
        },
      ),
    ],
  );
}
// after: main scroll structure
return Scaffold(
  backgroundColor: palette.background,
  bottomNavigationBar: AppBottomNav(
    currentTab: AppBottomNavTab.middle,
    role: role,
  ),
  body: SafeArea(
    child: Align(
      alignment: Alignment.topCenter,
      child: ConstrainedBox(
        constraints: const BoxConstraints(maxWidth: 430),
        child: CustomScrollView(
          cacheExtent: 720,
          slivers: [
            SliverToBoxAdapter(
              child: RepaintBoundary(
                child: AppGradientHeader(...),
              ),
            ),
            SliverPadding(
              padding: const EdgeInsets.all(AppSpacing.m),
              sliver: SliverMainAxisGroup(
                slivers: [
                  SliverToBoxAdapter(
                    child: RepaintBoundary(child: _searchCard()),
                  ),
                  SliverToBoxAdapter(
                    child: RepaintBoundary(child: _sortBar(...)),
                  ),
                  SliverToBoxAdapter(
                    child: RepaintBoundary(child: _smartMatchNotice()),
                  ),
                  resultsSection,
                ],
              ),
            ),
          ],
        ),
      ),
    ),
  ),
);
```
### Why this works

- `SliverList.builder` renders ride cards lazily, so off-screen results are no longer built and painted eagerly during every interaction.
- `RepaintBoundary` isolates expensive visual subtrees into separate compositor layers. When nearby UI changes, Flutter can reuse those layers instead of repainting the whole scroll region.
- Moving to `CustomScrollView` avoids composing the full results list inside a single eager scroll layout, which better matches the rendering model of a long, card-heavy screen.
- Increasing `cacheExtent` slightly reduces the chance that a newly visible card blocks scroll while it is being built right at the edge of the viewport.

### Result summary

- worst raster frame: **22.5 ms -> 21.8 ms**
- delta: **-0.7 ms**
- improvement: **-3.1%**
- average FPS: **59 -> 60**
- timeline stability improved
- jank frequency decreased during the profiled interaction

Even though the worst frame remained above budget, the screen now scrolls more consistently and does less unnecessary rendering work during result display.
### Evidence

### Scroll + filter interaction — before / after

<table>
<tr>
<th>Before</th>
</tr>
<tr>
<td>
<img width="100%" alt="rides-search-frame-chart-before" src="https://github.com/user-attachments/assets/80bd5fed-9d48-4e99-8faa-3663ed560aae" />
<p><b>Frame timeline.</b> Multiple jank spikes during scroll and filter changes.</p>
</td>
</tr>
<tr>
<td>
<img width="100%" alt="rides-search-frame-analysis-before" src="https://github.com/user-attachments/assets/736bf2f5-faed-4a2e-99c2-8f3374f9af84" />
<p><b>Frame 1647 detail.</b> Raster <b>22.5 ms</b> — "Raster Jank Detected".</p>
</td>
</tr>
</table>

<br/>

<table>
<tr>
<th>After</th>
</tr>
<tr>
<td>
<img width="100%" alt="rides-search-frame-chart-after" src="https://github.com/user-attachments/assets/6453deb5-3bbf-4b19-9272-ff1488a57680" />
<p><b>Frame timeline.</b> Fewer jank spikes and a more stable interaction after the optimization.</p>
</td>
</tr>
<tr>
<td>
<img width="100%" alt="rides-search-frame-analysis-after" src="https://github.com/user-attachments/assets/88c3bac3-32e3-419a-8587-2709ec1d02d7" />
<p><b>Frame 2615 detail.</b> Raster <b>21.8 ms</b> — "Raster Jank Detected".</p>
</td>
</tr>
</table>


## 5.3 Raúl — ReviewsScreen image-heavy list

**Device:** Pixel 7 API 35 emulator, Android 15  
**Build:** `flutter run --profile`  
**Engine:** Impeller  

### Hypothesis

`ReviewsScreen` renders a review list containing user avatars, rating widgets, comment text, and metadata inside a scrollable layout. The screen was decoding profile images at larger-than-needed resolutions while multiple review tiles were repainting during scroll interactions.

Because avatars are image-heavy widgets and every review tile contains several visual elements (avatar, stars, username, review text, timestamps, etc.), scrolling generated unnecessary raster workload and memory pressure. Flutter DevTools profiling suggested that the main bottleneck was rasterizer activity caused by oversized image decoding and repeated repainting of static widgets.

---

## Fix

Applied the following optimizations:

- Replaced standard avatar loading with `cached_network_image`.
- Added explicit:
  - `memCacheWidth: 96`
  - `memCacheHeight: 96`

  matching the rendered avatar size to avoid decoding unnecessarily large bitmaps.

- Wrapped each review tile in a `RepaintBoundary` to isolate repaint operations.
- Memoized the static star-rating widget using `const` widgets whenever possible.

---

## Baseline profiling

### Scenario
Scroll interaction on a reviews list containing approximately 30 entries with avatars enabled.

### Metrics captured
- Flutter DevTools Performance timeline
- Raster thread activity
- Memory snapshot before optimization

### Observed behavior
- Raster spikes during fast scroll
- Increased bitmap memory usage
- Frequent repaint activity affecting smoothness

---

## Post-change profiling

### Observed improvements

- Lower raster workload during scroll
- Reduced memory consumption from avatar decoding
- More stable frame timeline
- Fewer repaint operations on unchanged review cards

---

## Representative implementation

### Before

```dart
CircleAvatar(
  radius: 24,
  backgroundImage: NetworkImage(user.avatarUrl),
)
```

### After

```dart
CachedNetworkImage(
  imageUrl: user.avatarUrl,
  memCacheWidth: 96,
  memCacheHeight: 96,
  imageBuilder: (context, imageProvider) {
    return CircleAvatar(
      radius: 24,
      backgroundImage: imageProvider,
    );
  },
)
```

---

## Repaint isolation

```dart
RepaintBoundary(
  child: ReviewTile(review: review),
)
```

---

## Memoized rating widget

```dart
const Icon(
  Icons.star,
  size: 16,
  color: Colors.amber,
)
```

---

## Why this works

### `cached_network_image`
The package caches network images and avoids repeatedly downloading or decoding the same avatars during scrolling.

### `memCacheWidth` / `memCacheHeight`
Flutter decodes the image closer to the actual rendered size instead of loading the full-resolution bitmap into memory. This significantly reduces memory usage and raster cost.

### `RepaintBoundary`
Separates each review tile into its own compositing layer so Flutter does not repaint the entire scroll region when only small portions change.

### `const` widgets
Static widgets such as rating stars become compile-time constants and are reused instead of rebuilt repeatedly during scrolling.

---

## Result summary

| Metric | Before | After |
|---|---|---|
| Raster stability | Frequent spikes | More stable |
| Memory usage | Higher bitmap memory | Reduced |
| Scroll smoothness | Occasional jank | Smoother interaction |
| Avatar decoding | Full-size decode | Size-constrained decode |

---

## Evidence

### Before
- Multiple raster spikes during rapid scrolling
- Large avatar bitmaps visible in memory snapshot
- Frequent repaint activity in review list

### After
- More stable frame timeline
- Reduced bitmap memory footprint
- Fewer repaint operations during scroll


## 5.4 Mauricio — Driver review summary aggregation optimization

**Device:** Samsung Galaxy A05, Android 14, 4 GB RAM, Octa-Core CPU (2.4 GHz / 1.9 GHz), 5000 mAh battery, 128 GB storage.
**Build:** Android Studio profiling build (`System Trace`).
**Profiler:** Android Studio `System Trace`.
**Test duration:** 30 seconds per capture.

### Hypothesis

The reviews feature recalculates driver review summaries every time review data is refreshed while users navigate between driver review screens. The previous implementation repeatedly traversed the same collections multiple times for each driver:

* `groupBy` created intermediate collections
* `filter` created another temporary list for rated reviews
* multiple `count` calls rescanned the same reviews for each star bucket
* `sumOf` performed an additional traversal for averages

This produced unnecessary CPU work during repeated navigation between review screens, especially when users continuously opened and closed different driver reviews.

Because the reviews screen recomputes summaries while the UI is active, reducing repeated collection traversals should slightly reduce CPU utilization spikes during real-world navigation flows.

### Fix

The optimization focused on reducing repeated computations during driver review summary generation. The previous implementation relied heavily on Kotlin collection operations such as `groupBy`, `filter`, `count`, and `sumOf`, which made the code concise but caused the same review lists to be traversed multiple times for every driver. During rapid navigation between review screens, these repeated traversals generated unnecessary CPU work. The new implementation replaces the multi-pass aggregation approach with a single-pass accumulator strategy that updates all required statistics during one traversal of the reviews list.

* Replace repeated collection traversals with a single-pass aggregation loop.
* Store intermediate statistics in lightweight per-driver accumulators.
* Update review totals, averages, and star breakdowns during the same iteration instead of rescanning lists multiple times.

### Test scenario

| Scenario                                                                                       | Duration   | Profiler                      | Background apps             | Battery | Metrics observed     |
| ---------------------------------------------------------------------------------------------- | ---------- | ----------------------------- | --------------------------- | ------- | -------------------- |
| Open driver reviews → close reviews → navigate back → open another driver's reviews repeatedly | 30 seconds | Android Studio `System Trace` | Spotify, WhatsApp, LinkedIn | 72%     | CPU, memory, battery |

### Before / after profiling summary

| Metric                | Before               | After                 | Observation                                 |
| --------------------- | -------------------- | --------------------- | ------------------------------------------- |
| **CPU spikes**        | More frequent spikes | Slightly fewer spikes | Less repeated computation during navigation |
| **Maximum CPU spike** | ~34%                 | ~23%                  | Lower peak utilization                      |
| **Memory usage**      | Stable               | Stable                | No meaningful change                        |
| **Battery graph**     | Nearly identical     | Nearly identical      | Optimization mainly impacts CPU work        |

The optimization mainly affected CPU behavior during repeated review navigation. The "before" trace showed more frequent spikes and a higher peak utilization, while the "after" trace appeared flatter and more stable under the same conditions.

Memory and battery remained almost identical in both captures, which is expected because this optimization reduces repeated computations rather than significantly changing allocations or background processing.

### Evidence

### Reviews navigation profiling — before / after

<table>
<tr>
<th>Before</th>
</tr>

<tr>
<td>
<img width="100%" alt="reviews-profile-before" src="https://github.com/user-attachments/assets/fbddbf4e-d2cc-4c78-b368-2493ca8701c5" />

<p>
<b>System Trace — before optimization.</b>
CPU activity shows more frequent spikes while repeatedly navigating between driver reviews. Peak utilization reached approximately <b>34%</b>, with visible bursts during repeated screen transitions.
</p>
</td>
</tr>
</table>

<br/>

<table>
<tr>
<th>After</th>
</tr>

<tr>
<td>
<img width="100%" alt="reviews-profile-after" src="https://github.com/user-attachments/assets/f4544785-07ba-409b-b579-7d6ad287d736" />

<p>
<b>System Trace — after optimization.</b>
CPU utilization appears flatter and slightly more stable during the same navigation flow. Peak utilization dropped to approximately <b>23%</b>, with fewer aggressive spikes while exploring reviews.
</p>
</td>
</tr>
</table>


### Code diff (representative snippet)

**File:** `app/src/main/java/com/wheels/app/features/reviews/domain/model/RideReviewModels.kt`

#### Before

The original implementation prioritized readability through chained collection operations, but this came at the cost of repeated scans over the same data. For every driver, the code created temporary collections and recomputed statistics independently. Although each individual operation was relatively small, together they increased CPU activity during repeated recomputation while users navigated between driver review screens.

```kotlin id="c1a9x2"
fun calculateDriverReviewSummary(
    reviews: List<RideReview>
): Map<String, DriverReviewSummary> {

    return reviews
        .groupBy { it.driverId }
        .mapValues { entry ->

            val ratedReviews =
                entry.value.filter { it.hasRating }

            val breakdown =
                (5 downTo 1).associateWith { star ->
                    ratedReviews.count { it.stars == star }
                }

            val averageRating =
                ratedReviews.sumOf { it.stars }
                    .toDouble() / ratedReviews.size

            DriverReviewSummary(
                ...
            )
        }
}
```

#### After

The optimized implementation performs all aggregation work during a single traversal of the reviews list. Instead of repeatedly filtering and recounting data, the code maintains a lightweight accumulator object for each driver and updates all metrics immediately as reviews are processed. This removes unnecessary collection traversals and reduces temporary allocations while preserving identical application behavior and output values.


```kotlin id="z8k4m1"
fun calculateDriverReviewSummary(
    reviews: List<RideReview>
): Map<String, DriverReviewSummary> {

    data class DriverReviewAccumulator(
        var reviewCount: Int = 0,
        var ratedReviewCount: Int = 0,
        var ratingTotal: Int = 0,
        val starCounts: IntArray = IntArray(6)
    )

    val accumulators =
        linkedMapOf<String, DriverReviewAccumulator>()

    for (review in reviews) {

        val accumulator =
            accumulators.getOrPut(review.driverId) {
                DriverReviewAccumulator()
            }

        accumulator.reviewCount += 1

        if (review.hasRating) {
            accumulator.ratedReviewCount += 1
            accumulator.ratingTotal += review.stars
            accumulator.starCounts[review.stars] += 1
        }
    }

    return accumulators.mapValues { ... }
}
```

### Why this works

* The old implementation repeatedly traversed the same collections for filtering, counting, and averaging. Although each operation individually was inexpensive, together they multiplied the amount of work done during summary recomputation.
* The optimized version performs aggregation during a single traversal of the reviews list, reducing repeated iteration overhead.
* The accumulator approach also reduces temporary collection creation (`groupBy`, filtered lists, repeated counting passes), which helps keep CPU activity more stable during rapid navigation.
* Because the optimization targets computation efficiency rather than rendering or caching, the impact is primarily visible in CPU traces instead of memory or battery usage.
* The optimization preserves identical application behavior while making the review summary recomputation path cheaper under repeated UI interactions.

## 5.5 Samara — `HomeScreen` / `FrequentDestinationsSection`

**Device:** Android Studio Emulator, Android 15.  
**Build:** Android Studio profiling build (`Track Memory Consumption` + `System Trace`).  
**Profiler:** Android Studio Profiler (`System Trace` + `Java/Kotlin Allocations`).  
**Test duration:** 30 seconds per capture.

### Hypothesis

`FrequentDestinationsSection` formatted the “Last updated” timestamp directly inside the composable using:

```kotlin
DateFormat.getDateTimeInstance().format(Date(timestamp))
```

This formatting logic executed repeatedly during `HomeScreen` recompositions while users scrolled or returned to the Home screen. Because `Date`, `DateFormat`, and related formatting objects were recreated during recomposition, the profiler showed repeated temporary allocations and unnecessary UI-thread work.

The repeated formatting itself was not extremely expensive, but it occurred inside a frequently recomposed composable path, making it a good candidate for micro-optimization.

### Fix

The optimization moved timestamp formatting outside the composable and into `HomeViewModel`.

Instead of formatting the timestamp during every recomposition:
- the formatted label is computed once when destination insights are collected;
- the ViewModel exposes a precomputed string:
  `destinationInsightsLastUpdatedLabel`;
- `HomeScreen` now only renders the already formatted text.

This removes repeated date-formatting work from the composable recomposition path.

### Test scenario

| Scenario | Duration | Profiler | Interaction |
| --- | --- | --- | --- |
| Open Home → scroll Frequent Destinations → return to Home repeatedly | 30 seconds | Android Studio `System Trace` + `Java/Kotlin Allocations` | Continuous recomposition and navigation |

### Before / after profiling summary

| Metric | Before | After | Observation |
| --- | --- | --- | --- |
| **CPU spike during interaction** | ~72% | ~56% | Lower UI-thread activity |
| **Recorded allocations** | 505,583 | 458,409 | Fewer temporary allocations |
| **`Date` allocations** | 246 | 2 | Significant reduction |
| **`DateTimePrintContext` allocations** | 44 | 0 | Removed from recomposition path |
| **`SimpleDateFormat` allocations** | Present | Nearly eliminated | Reduced formatting overhead |
| **UI recomposition work** | Higher | Lower | More stable Home interactions |

The optimization reduced unnecessary object creation during recompositions and slightly stabilized UI-thread activity while navigating and scrolling through the Home screen.

### Evidence

### System Trace — before / after

<table>
<tr>
<th>Before</th>
</tr>

<tr>
<td>

<img width="100%" alt="Captura de pantalla 2026-05-22 182719" src="https://github.com/user-attachments/assets/618ff512-23f2-4b8a-99fb-fbecc82a1fc7" />


<p>
<b>System Trace — before optimization.</b>
CPU activity reached approximately <b>72%</b> during repeated Home interactions and recompositions.
</p>
</td>
</tr>
</table>

<br/>

<table>
<tr>
<th>After</th>
</tr>

<tr>
<td>

<img width="100%" alt="Captura de pantalla 2026-05-22 182755" src="https://github.com/user-attachments/assets/31e16a69-b45c-4b1d-9405-0f87fbc1a2ed" />

<p>
<b>System Trace — after optimization.</b>
CPU activity became more stable, with peak utilization reduced to approximately <b>56%</b>.
</p>
</td>
</tr>
</table>

### Memory allocations — before / after

<table>
<tr>
<th>Before</th>
</tr>

<tr>
<td>

<img width="100%" alt="Captura de pantalla 2026-05-22 005411" src="https://github.com/user-attachments/assets/e5928989-b090-4b86-a959-a075381f0bf5" />

<p>
<b>Memory allocations — before optimization.</b>
Repeated `Date`, `DateTimePrintContext`, `LocalDateTime`, and `SimpleDateFormat` allocations appeared during recompositions.
</p>
</td>
</tr>
</table>

<br/>

<table>
<tr>
<th>After</th>
</tr>

<tr>
<td>

<img width="100%" alt="Captura de pantalla 2026-05-22 013709" src="https://github.com/user-attachments/assets/fb3fdd1d-9c28-4742-aad9-dafa242a3ac6" />

<p>
<b>Memory allocations — after optimization.</b>
Date-formatting allocations were almost completely removed from the recomposition path, reducing temporary allocation pressure.
</p>
</td>
</tr>
</table>

### Code diff (representative snippet)

**Files modified:**  
- `app/src/main/java/com/wheels/app/features/home/presentation/ui/HomeScreen.kt`
- `app/src/main/java/com/wheels/app/features/home/presentation/viewmodel/HomeViewModel.kt`

---

#### Before — `HomeScreen.kt`

The composable formatted the timestamp directly during recomposition:

```kotlin
lastUpdatedMillis?.let {
    Spacer(modifier = Modifier.height(4.dp))
    Text(
        text = "Last updated: ${DateFormat.getDateTimeInstance().format(Date(it))}",
        style = MaterialTheme.typography.bodySmall,
        color = TextSecondary
    )
}
```

This required additional imports inside `HomeScreen.kt`:

```kotlin
import java.text.DateFormat
import java.util.Date
```

---

#### After — `HomeScreen.kt`

`FrequentDestinationsSection` now receives a precomputed label:

```kotlin
@Composable
private fun FrequentDestinationsSection(
    destinations: List<FrequentDestinationUiModel>,
    trackedBookings: Int,
    lastUpdatedLabel: String?
) {
```

The composable now only renders the already formatted string:

```kotlin
lastUpdatedLabel?.let {
    Spacer(modifier = Modifier.height(4.dp))
    Text(
        text = it,
        style = MaterialTheme.typography.bodySmall,
        color = TextSecondary
    )
}
```

---

#### After — `HomeViewModel.kt`

The formatted label is computed once when destination insights are collected:

```kotlin
.collect { insights ->
    val lastUpdatedLabel =
        insights?.lastUpdatedMillis?.let(::formatLastUpdatedLabel)

    _uiState.value = _uiState.value.copy(
        destinationInsights = insights?.topDestinations.orEmpty().map {
            FrequentDestinationUiModel(
                destinationName = it.destinationName,
                bookingCount = it.bookingCount,
                rank = it.rank
            )
        },
        trackedDestinationBookings = insights?.totalBookingTracked ?: 0,
        destinationInsightsLastUpdatedLabel = lastUpdatedLabel
    )
}
```

The formatting logic was moved into a helper method inside `HomeViewModel.kt`:

```kotlin
private fun formatLastUpdatedLabel(timestampMillis: Long): String {
    return "Last updated: ${
        DateFormat
            .getDateTimeInstance()
            .format(Date(timestampMillis))
    }"
}
```

The UI state now stores the precomputed label:

```kotlin
data class HomeUiState(
    val destinationInsights: List<FrequentDestinationUiModel> = emptyList(),
    val trackedDestinationBookings: Int = 0,
    val destinationInsightsLastUpdatedLabel: String? = null
)
```

### Why this works

- Compose recompositions should avoid unnecessary object creation inside composable functions.
- Formatting dates inside recomposition paths repeatedly allocates temporary objects such as `Date`, `DateFormat`, and formatter contexts.
- Moving formatting work into the ViewModel ensures the formatted value is computed only when the underlying data changes.
- The UI now performs less work during recomposition, reducing temporary allocation pressure and slightly lowering CPU usage during Home interactions.
- Although this is a micro-optimization, it improves recomposition efficiency while preserving identical UI behavior.

---

## 5.6 Andrés — `CreateRideViewModel` draft autosave optimization

**Device:** Samsung Galaxy S20 FE, Android 13, 120 Hz display (frame budget = 8.33 ms). **Build:** `flutter run --profile`. **Engine:** Impeller. 
**Build:** Debug profiling session.  
**Profiler:** Android Studio CPU Profiler — System Trace.

### Hypothesis

The `Create Ride` form persisted the local draft almost immediately on every text mutation performed by the user while typing in the form fields.

This behavior generated:
- repeated Room persistence operations,
- unnecessary coroutine scheduling,
- excessive I/O activity on `Dispatchers.IO`,
- and dense CPU bursts during transient typing interactions.

The problem became visible especially when rapidly editing:
- origin,
- destination,
- and description fields.

Since intermediate typing states do not provide meaningful persistence value, persisting every keystroke created unnecessary computational work.

### Fix

A debounced autosave pipeline was introduced using:
- `MutableSharedFlow`
- `debounce()`
- `distinctUntilChanged()`
- `collectLatest()`

The optimization groups transient typing events before persisting them to Room.

Main improvements:
- Draft persistence is no longer triggered on every keystroke.
- Consecutive transient states are grouped using `debounce`.
- Redundant persistence operations are prevented using `distinctUntilChanged`.
- Obsolete intermediate persistence requests are canceled using `collectLatest`.

This preserves the same functional behavior while significantly reducing unnecessary persistence frequency and I/O churn.

### Before / after on the worst-case CPU bursts

| Scenario | CPU Usage — before | CPU Usage — after | Δ |
| --- | --- | --- | --- |
| **Origin typing** | **47.7 %** | **26.8 %** | **−43.8 %** |
| **Destination typing** | **54 %** | **25 %** | **−53.7 %** |
| **Description typing** | **50.3 %** | **44.6 %** | **−11.3 %** |

The profiler traces showed that before the optimization, the form generated dense CPU bursts associated with repeated Room persistence operations while the user was typing.

After introducing the debounced persistence pipeline:
- CPU bursts became less frequent,
- persistence operations were grouped,
- coroutine and I/O churn decreased,
- and the typing interaction became computationally lighter.

### Evidence

### Create Ride typing — before optimization

<table>
<tr>
<th>Origin field — before</th>
</tr>
<tr>
<td>


<img width="642" height="157" alt="PicoOriginAntes" src="https://github.com/user-attachments/assets/0bfa194b-362e-4fc5-859e-5c5ce75316ca" />


<p><b>CPU burst during typing.</b> Immediate persistence operations triggered repeatedly while editing the origin field.</p>

</td>
</tr>
</table>

<br/>

<table>
<tr>
<th>Destination field — before</th>
</tr>
<tr>
<td>

<img width="642" height="157" alt="PicoDestinationAntes" src="https://github.com/user-attachments/assets/a06a92dc-7e14-4bb5-9e47-ad67e3c23486" />


<p><b>CPU burst during typing.</b> Repeated persistence activity generated dense CPU spikes while editing the destination field.</p>

</td>
</tr>
</table>

<br/>

<table>
<tr>
<th>Description field — before</th>
</tr>
<tr>
<td>


<img width="642" height="157" alt="PicoDescriptionAntes" src="https://github.com/user-attachments/assets/2bc122a3-3cc2-44a2-95fa-9448290b9125" />


<p><b>CPU burst during typing.</b> Continuous draft persistence generated repeated coroutine and Room activity during text input.</p>

</td>
</tr>
</table>

---

### Create Ride typing — after optimization

<table>
<tr>
<th>Origin field — after</th>
</tr>
<tr>
<td>

<img width="642" height="157" alt="PicoOriginDespues" src="https://github.com/user-attachments/assets/1ad8b78e-22e3-4136-a193-5b5057893fb1" />


<p><b>Reduced persistence frequency.</b> Debounced autosave grouped transient typing events before persistence.</p>

</td>
</tr>
</table>

<br/>

<table>
<tr>
<th>Destination field — after</th>
</tr>
<tr>
<td>

<img width="642" height="157" alt="PicoDestinationDespues" src="https://github.com/user-attachments/assets/e0350534-a5fc-470a-b771-2bcd306a3075" />


<p><b>Lower CPU activity.</b> Persistence work became less frequent after introducing the debounced autosave pipeline.</p>

</td>
</tr>
</table>

<br/>

<table>
<tr>
<th>Description field — after</th>
</tr>
<tr>
<td>

<img width="642" height="157" alt="PicoDescriptionDespues" src="https://github.com/user-attachments/assets/533b2ba0-d28a-4d7c-88ec-81341656ce02" />


<p><b>Grouped persistence operations.</b> The optimization reduced unnecessary Room writes during typing interactions.</p>

</td>
</tr>
</table>

---

### Code diff (representative snippet)

```kotlin
private val createRideDraftPersistenceRequests =
    MutableSharedFlow<CreateRideDraftPersistenceRequest>(
        extraBufferCapacity = 1,
        onBufferOverflow = BufferOverflow.DROP_OLDEST
    )

private fun observeCreateRideDraftPersistence() {
    viewModelScope.launch {
        createRideDraftPersistenceRequests
            .debounce(CREATE_RIDE_DRAFT_AUTOSAVE_DEBOUNCE_MS)
            .distinctUntilChanged()
            .collectLatest { request ->
                val draft = request.draft
                if (draft == null || draft.isEmpty) {
                    rideRepository.clearCreateRideDraft(request.driverId)
                } else {
                    rideRepository.saveCreateRideDraft(draft)
                }
            }
    }
}
```

### Why this works
- debounce() groups high-frequency transient typing events before persisting them, avoiding unnecessary writes for intermediate states that immediately become obsolete.
- distinctUntilChanged() prevents redundant persistence operations when the draft content has not meaningfully changed.
- collectLatest() cancels outdated persistence requests whenever newer typing input arrives, ensuring that only the latest stable draft state is persisted.
- The optimization reduces unnecessary work on Dispatchers.IO, minimizing Room persistence churn and coroutine scheduling overhead.
- The functional behavior remains identical: the draft is still persisted automatically, but persistence is now computationally efficient instead of occurring on nearly every keystroke.

---

## 6. Consolidated list of functionalities and design details (S2 + S3 + S4)

### 6.1 Consolidated list of features

#### Flutter

| № | Sprint | Feature | Description |
| - | --- | --- | --- |
| 1 | S2 | Trust and Fairness Score Calculation | Computes trust score from cancellations, punctuality, and other ride behavior signals stored in the backend. |
| 2 | S2 | Register and login | Allows users to register and authenticate in the application. |
| 3 | S2 | Payment Gateway Integration (Mercado Pago) | Integrates an external payment system to process ride payments securely between users. |
| 4 | S2 | Role-Based Behavior & Switch | Enables users to switch dynamically between passenger and driver roles, adapting the app behavior accordingly. |
| 5 | S2 | Origin Autocomplete + Current Location Suggestion | Suggests the user’s current location and helps autocomplete the ride origin when creating or planning a ride. |
| 6 | S2 | Habit-Based Notifications | Sends notifications based on user behavior patterns and preferred usage times. |
| 7 | S2 | Intelligent Ride Ranking | Ranks ride search results using contextual relevance and user-related signals to improve decision making. |
| 8 | S2 | Context-Aware Dark Mode (Time-Based) | Automatically adjusts the app theme based on time-of-day context. |
| 9 | S3 | Resilient Ride Search Restoration | Restores the last successful ride search with filters and results when connectivity is unavailable. |
| 10 | S3 | Add Review and Rating | Allows users to rate drivers and leave post-ride feedback after completing a trip. |
| 11 | S3 | Frequent Destinations | Identifies and displays the user’s most frequent destinations using stored analytics data. |
| 12 | S3 | External Navigation Integration | Connects the app with external navigation providers such as Google Maps or Waze for route guidance. |
| 13 | S3 | Institutional Login + Session Persistence | Supports secure institutional authentication with persistent session restoration across app restarts. |
| 14 | **S4** | **Help Center & FAQ (Jorge)** | **Fully offline-readable knowledge base with isolate-based fuzzy search, Firestore `Stream` for live article updates, LRU article cache, and `cached_network_image` for article images.** |
| 15 | **S4** | **Saved Destinations & Trip Planner (Martín)** | **SQLite-backed favorite destinations with offline-first writes, deferred Firestore sync, isolate-based distance batch, LRU distance cache, and detail screen.** |
| 16 | **S4** | **Smart Notifications & Inbox (Raúl)** | **Persistent inbox + preferences screen with `Isolate.spawn` categorization, Firestore `Stream` live updates, Hive + SharedPreferences storage, LRU detail cache, and `cached_network_image` avatars.** |

#### Kotlin

| № | Sprint | Feature | Description |
| - | --- | --- | --- |
| 1 | S2 | Habit-Based Notifications | Notifications based on user behavior. |
| 2 | S2/S3 | Context-Aware Dark Mode | Theme switches by light sensor (Kotlin). |
| 3 | S2 | Role Change authentication | Passenger/driver dynamic switch. |
| 4 | S3 | Add Review and Rating | Driver rating after a trip. |
| 5 | S2/S3 | Context-Aware Nearby recommendation rides | Real-time location-based recommendations. |
| 6 | S3 | Frequent Destinations | Most-visited destinations from analytics. |
| 7 | S3 | Forgot Password | External auth for password recovery. |
| 8 | S3 | External Navigation Integration | Google Maps / Waze handoff. |
| 9 | S3 | Institutional Login + Session Persistence | Firebase Auth with session restoration. |
| 10 | S2/S3 | Driver Reliability Score | Cloud Functions-based trust score. |
| 11 | S3 | Origin Autocomplete + Current Location | Sensor-based origin suggestion. |
| 12 | S3 | Create Ride | Driver publishes a ride. |
| 13 | S3 | Ride Search and Booking | Passenger searches and books rides. |
| 14 | S4 | Notification Center & Management | Persistent in-app notification inbox with offline synchronization, deletion management, and notification detail views. |
| 15 | S4 | Favorite Drivers for Passengers| Allows passengers to save trusted drivers as favorites |
| 16 | **S4** | **Offline Ride Continuity & Draft Synchronization** | **Introduces resilient offline ride flows through Room-backed Create Ride drafts, deferred synchronization queues, LruCache-based ride fallback, DataStore session continuity, debounced autosave persistence, and automatic reconciliation of pending ride actions when connectivity returns.** |

---

### 6.2 Consolidated Business Questions (S2 + S3 + S4)

| № | Sprint | BQ | Type | Responsible |
| - | --- | --- | --- | --- |
| 1 | S2 | Q1. How many new users per week? | 1 | Jorge |
| 2 | S2 | Q4. When is the user most active in the app? | 2 | Martín |
| 3 | S2 | Q6. How frequently does a user cancel rides? | 2 | Andrés |
| 4 | S2 | Q10. What percentage of users rate after a ride? | 3 | Mauricio |
| 5 | S2 | Q12. Which drivers complete the most rides? | 4 | Raúl |
| 6 | S2 | Q13. Most frequent destinations of a user? | 2 + 4 | Samara |
| 7 | S3 | How are rides distributed through the day? | 1 | Martín |
| 8 | S3 | How are passengers engaging with post-ride feedback? | 3 | Mauricio |
| 9 | S3 | How are rides distributed along the day? | 4 | Raúl |
| 10 | S3 | How many rides are performed per day? | 1 | Jorge |
| 11 | S3 | How often do passengers use "Rides Near Me" weekly? | 3 | Samara |
| **12** | **S3** | **How often do drivers use the “Use current location” feature when creating a ride?** | **3** | **Andrés** |
| **13** | **S4** | **BQ-J4. What proportion of Help Center sessions resolve without escalating to support?** | **3** | **Jorge** |
| **14** | **S4** | **BQ-M4. Which destinations are most frequently saved as favorites across users?** | **4** | **Martín** |
| **15** | **S4** | **BQ-R4. What proportion of in-app notifications are opened within 1 h, by category and time-of-day?** | **3** | **Raúl** |
| **16** | **S4** | **BQ-O4. Which features are drivers spending more time on?** | **4** | **Mauricio** |
| **17** | **S4** | **BQ-S4. Which drivers are saved most often as favorites by passengers?** | **4** | **Samara** |
| **18** | **S4** | **BQ-A4. What percentage of Create Ride drafts are eventually published successfully after being created offline?** | **3** | **Andrés** |

---

### 6.3 Consolidated Eventual Connectivity Strategies

All Sprint 4 features add their own EvC strategy. You can check the full Sprint 3 EvC list [here](https://github.com/G06-ISIS3510-1/Project/wiki/Sprint-3#9c-eventual-connectivity).

| № | Sprint | Scenario | System response | Member |
| - | --- | --- | --- | --- |
| **22** | **S4** | **No connectivity on Help Center** | **Full offline browsing from Hive corpus; search runs entirely in the local isolate index; "was this helpful?" votes and bookmarks queued and flushed by `HelpFeedbackSyncWorker` on reconnect.** | **Jorge** |
| **23** | **S4** | **No connectivity on Help Article** | **Read from Hive; embedded images shown from `cached_network_image` cache, or placeholder if not yet cached.** | **Jorge** |
| **24** | **S4** | **No connectivity on Saved Destinations CRUD** | **Offline-first writes to SQLite with `pending_sync = 1`; deferred Firestore sync flushed by `SavedDestinationsSyncWorker` on reconnect (last-write-wins on `last_used_at`).** | **Martín** |
| **25** | **S4** | **No connectivity on Saved Destination Detail** | **Stats are computed from local SQLite + cached ride history; live route preview falls back to a static thumbnail.** | **Martín** |
| **26** | **S4** | **No connectivity on Notification Inbox** | **Offline-first read from Hive; `markAsRead` / `archive` / `snooze` queued in `pending_notification_actions` and flushed by `NotificationActionsSyncWorker` on reconnect; live `Stream` resumes on reconnect.** | **Raúl** |
| **27** | **S4** | **No connectivity on Notification Preferences** | **Reads from SharedPreferences (always local); writes update SharedPreferences immediately and are queued for Firestore mirror sync.** | **Raúl** |
| **28** | **S4** | **No connectivity on Notification Center** | **Offline inbox browsing from Room persistence; delete/read operations queued locally and synchronized by `NotificationSyncWorker` when connectivity is restored.** | **Mauricio** |
| **29** | **S4** | **No connectivity while saving favorite drivers** | **Offline-first with deferred synchronization: favorite driver actions are stored locally in Room and synchronized automatically when connectivity returns.** | Samara |
| **30** | **S4** | **No connectivity during Create Ride draft publishing and ride management actions** | **Offline-first Create Ride persistence with deferred synchronization: drafts are stored locally in Room, ride publish operations are queued in `pending_ride_publishes`, and operational actions (`start`, `complete`, `cancel`, `delete`) are stored in `pending_ride_actions`. The UI applies optimistic updates immediately while `RidePublishSyncWorker` and `RideActionSyncWorker` automatically retry synchronization when connectivity returns.** | **Andrés** |

---

### 6.4 Consolidated Local Storage Strategies

You can check the full Sprint 3 local storage strategies list [here](https://github.com/G06-ISIS3510-1/Project/wiki/Sprint-3#9d-local-storage).

| № | Sprint | Platform | Strategy | Storage | Member |
| - | --- | --- | --- | --- | --- |
| **12** | **S4** | **Flutter** | **Help articles offline corpus** | **Hive (`help_articles_box_v1`)** | **Jorge** |
| **13** | **S4** | **Flutter** | **Help bookmarks** | **Hive (`help_bookmarks_box_v1`)** | **Jorge** |
| **14** | **S4** | **Flutter** | **Help last query** | **SharedPreferences (`help_last_query:<userId>`)** | **Jorge** |
| **15** | **S4** | **Flutter** | **Saved Destinations relational store** | **SQLite (`saved_destinations` table, indexed by user + last_used)** | **Martín** |
| **16** | **S4** | **Flutter** | **Saved Destinations quick-pick** | **SharedPreferences (`saved_destinations_last_pick:<userId>`)** | **Martín** |
| **17** | **S4** | **Flutter** | **Notification inbox durable store** | **Hive (`notifications_inbox_box_v1`)** | **Raúl** |
| **18** | **S4** | **Flutter** | **Notification preferences (per category + quiet hours)** | **SharedPreferences (`notification_preferences:<userId>`)** | **Raúl** |
| **19** | **S4** | **Flutter** | **Notification pending actions queue (mark-read / archive / snooze)** | **Hive list (`pending_notification_actions`)** | **Raúl** |
| **20** | **S4** | **Kotlin** | **Persistent notification inbox storage** | **Room (`notifications_table`) + DataStore (`notification_preferences.pb`)** | **Mauricio** |
| **21** | **S4** | **Kotlin** | **Favorite drivers persistence** | **Room (favorite_drivers) + SharedPreferences** | Samara |
| **22** | **S4** | **Kotlin** | **Offline ride drafts and deferred synchronization queues** | **Room (`create_ride_drafts`, `pending_ride_publishes`, `pending_ride_actions`) + DataStore (`auth_session.preferences_pb`)** | **Andrés** |

---

### 6.5 Consolidated Multi-threading and Asynchronous Processing

You can check the full Sprint 3 Multi-threading strategies list [here](https://github.com/G06-ISIS3510-1/Project/wiki/Sprint-3#9e-multi-threading-and-asynchronous-processing)

| № | Sprint | Platform | Strategy | Member |
| - | --- | --- | --- | --- |
| **9** | **S4** | **Flutter** | **Help Center: `Isolate.spawn` for fuzzy-search index build and ranked query execution** | **Jorge** |
| **10** | **S4** | **Flutter** | **Help Center: `Stream<List<HelpArticle>>` from Firestore for live FAQ updates** | **Jorge** |
| **11** | **S4** | **Flutter** | **Help Center: `Future.wait` for cached articles + bookmarks + categories + last query; `async/await` + handler for article fetch and feedback submit** | **Jorge** |
| **12** | **S4** | **Flutter** | **Saved Destinations: `Isolate.spawn` for haversine-distance batch across all destinations** | **Martín** |
| **13** | **S4** | **Flutter** | **Saved Destinations: `Stream<List<SavedDestination>>` exposed by the local repository on every SQLite write** | **Martín** |
| **14** | **S4** | **Flutter** | **Saved Destinations: `Future.wait` for SQLite + GPS + SharedPreferences bootstrap; `compute()` for sync-batch JSON encoding** | **Martín** |
| **15** | **S4** | **Flutter** | **Notifications: `Stream<NotificationEvent>` from Firestore `snapshots()` for live inbox updates** | **Raúl** |
| **16** | **S4** | **Flutter** | **Notifications: `Isolate.spawn` for inbox categorization / grouping / unread counts when inbox > 200 entries** | **Raúl** |
| **17** | **S4** | **Flutter** | **Notifications: `Future.wait` for bootstrap + `async/await` + per-source handler for individual mutations** | **Raúl** |
| **18** | **S4** | **Kotlin** | **Notification Center: Kotlin Coroutines + `StateFlow` + `WorkManager` for reactive inbox synchronization and deferred background operations** | **Mauricio** |
| **19** | **S4** | **Kotlin** | **Favorite drivers async loading using Kotlin Coroutines with `Dispatchers.IO` to read Room data and `Dispatchers.Main` to update the UI without blocking the main thread** | **Samara** |
| **20** | **S4** | **Kotlin** | **Favorite drivers deferred synchronization using Kotlin Coroutines with `Dispatchers.IO` to upload pending favorite-driver actions to Firestore when connectivity returns** | **Samara** |
| **21** | **S4** | **Kotlin** | **Offline Ride Continuity: Kotlin Coroutines + `Flow` / `StateFlow` + `Dispatchers.IO` for reactive draft autosave, Room persistence, and connectivity-aware synchronization of pending ride operations** | **Andrés** |
| **22** | **S4** | **Kotlin** | **Create Ride autosave optimization: `MutableSharedFlow` + `debounce()` + `distinctUntilChanged()` + `collectLatest()` to reduce unnecessary Room writes and coroutine/I/O churn during typing interactions** | **Andrés** |

---

### 6.6. Consolidated Caching Strategies

You can check the full Sprint 3 Caching strategies list [here](https://github.com/G06-ISIS3510-1/Project/wiki/Sprint-3#9f-caching)


| № | Sprint | Platform | Strategy | Data Structure | Member |
| - | --- | --- | --- | --- | --- |
| **8** | **S4** | **Flutter** | **Help article LRU cache** | **`MemoryLruCache<String, HelpArticle>` capacity 30, LRU eviction, invalidation on Firestore update** | **Jorge** |
| **9** | **S4** | **Flutter** | **Help article image cache** | **`cached_network_image` with `memCacheWidth: 800`** | **Jorge** |
| **10** | **S4** | **Flutter** | **Saved Destinations distance cache** | **`LinkedHashMap<String, double>` cap = 64 LRU keyed by `<destinationId>:<bucketLatLng>` with ~100 m grid** | **Martín** |
| **11** | **S4** | **Flutter** | **Saved Destinations thumbnail cache** | **`cached_network_image` with `memCacheWidth/Height` matched to render size** | **Martín** |
| **12** | **S4** | **Flutter** | **Notification detail LRU cache** | **`MemoryLruCache<String, NotificationDetail>` capacity 50, LRU eviction, invalidation on read/archive actions** | **Raúl** |
| **13** | **S4** | **Flutter** | **Notification avatar image cache** | **`cached_network_image` with `memCacheWidth/Height` matched to render size** | **Raúl** |
| **14** | **S4** | **Kotlin** | **Notification inbox snapshot cache** | **Repository in-memory cache + disk image caching for notification media** | **Mauricio** |
| **15** | **S4** | **Kotlin** | **Favorite drivers cache** | **`LruCache<String, FavoriteDriver>` capacity 30 with LRU eviction and Glide image cache for driver avatars** | **Samara** |
| **16** | **S4** | **Kotlin** | **Driver rides and available rides connectivity-aware cache** | **`LruCache<String, CachedDriverRides>` capacity 16 for driver rides + in-memory available rides snapshot cache with timestamp invalidation and cache fallback under unstable connectivity** | **Andrés** |

---

## 7. Ethics Video (max 46 pts)

[Link](https://www.youtube.com/watch?v=RUV8xNUl4G0)

---

## 8. Repo Links

- Flutter: https://github.com/G06-ISIS3510-1/Flutter
- Kotlin: https://github.com/G06-ISIS3510-1/Kotlin

---

## 9. Contribution Table (Sprint 4)

| Member | Sprint 4 contributions |
| :--- | :--- |
| Jorge Bustamante | • Designed Sprint 4 plan and Wiki structure.<br>• Implemented **Help Center & FAQ** with Hive corpus + bookmarks + last-query SharedPreferences, `Isolate.spawn` fuzzy-search index, Firestore `Stream` for live article updates, LRU article cache (cap = 30), and `cached_network_image` for embedded images.<br>• Implemented BQ-J4 (Type 3 — proportion of help sessions resolved without contacting support) end-to-end through the analytics pipeline.<br>• Delivered two new views: `HelpCenterScreen`, `HelpArticleScreen`.<br>• Micro-optimized `HelpCenterScreen` list rendering |
| Martín Del Gordo | • Implemented **Saved Destinations & Trip Planner** with SQLite + SharedPreferences storage, offline-first writes, deferred Firestore sync, `Isolate.spawn` distance batch, LRU distance cache (cap = 64), `cached_network_image` thumbnails, and `Stream`-based reactive list.<br>• Implemented BQ-M4 (Type 4 — top saved destinations) via the analytics pipeline.<br>• Delivered two new views: `SavedDestinationsScreen`, `SavedDestinationDetailScreen`.<br>• Micro-optimized `RidesSearchScreen` rendering during scroll and filter changes |
| Raúl Insuasty | • Implemented **Smart Notifications & Inbox** feature with `Isolate.spawn` categorization, Firestore `Stream` live updates, Hive history + SharedPreferences preferences, LRU detail cache (cap = 50), and `cached_network_image` avatars.<br>• Implemented BQ-R4 (Type 3 — notification open-rate within 1 h by category and time-of-day) end-to-end through the analytics pipeline.<br>• Delivered two new views: `NotificationInboxScreen`, `NotificationPreferencesScreen`.<br>• Micro-optimized `ReviewsScreen` images (`memCacheWidth/Height`, `RepaintBoundary`, `const` stars). |
| Mauricio | • Implemented **Notification Center & Management** in Kotlin with Room persistence, Proto DataStore preferences, and caching.<br>• Implemented offline inbox browsing, deferred notification actions, and reconnect synchronization with `WorkManager`.<br>• Implemented asynchronous inbox updates using Kotlin Coroutines, `StateFlow`, and `Dispatchers.IO`.<br>• Delivered `NotificationsInboxScreen` and `NotificationDetailScreen`.<br>• Micro-optimized driver review summary aggregation using a single-pass accumulator strategy to reduce CPU spikes during review navigation profiling.<br>• Edited the Sprint 4 ethics video. |
| Samara | • Implemented **Favorite Drivers for Passengers** feature in Kotlin with Room persistence, deferred synchronization, `LruCache` caching, and Glide image caching.<br>• Implemented eventual connectivity strategies for offline favorite-driver persistence and automatic synchronization on reconnect.<br>• Implemented local storage using Room for favorite-driver persistence.<br>• Implemented asynchronous loading and synchronization using Kotlin Coroutines with `Dispatchers.IO` and `Dispatchers.Main`.<br>• Implemented BQ-K4-2 (Type 4 — most favorited drivers by passengers) through the analytics pipeline.<br>• Delivered two new views: `FavoriteDriversActivity`, `FavoriteDriverDetailActivity`.<br>• Micro-optimized `RidesNearMeActivity` using `DiffUtil`, Glide thumbnail resizing, and cached nearby rides loading to improve RecyclerView rendering performance. |
| Andrés | • Implemented **Offline Ride Continuity & Draft Synchronization** in Kotlin with Room-backed Create Ride drafts, pending synchronization queues, DataStore session continuity, and connectivity-aware ride persistence.<br>• Implemented eventual connectivity strategies for offline Create Ride publishing, deferred synchronization of ride actions (`start`, `complete`, `cancel`, `delete`), optimistic UI updates, and automatic reconciliation on reconnect.<br>• Implemented local persistence using Room (`create_ride_drafts`, `pending_ride_publishes`, `pending_ride_actions`) and DataStore (`auth_session.preferences_pb`) to support offline continuity and synchronization recovery.<br>• Implemented asynchronous draft persistence and synchronization using Kotlin Coroutines<br>• Delivered two new views: `CreateRideDraftsScreen`, `PendingRideSyncScreen`.<br>• Micro-optimized `CreateRideScreen` draft autosave persistence by reducing unnecessary Room writes and coroutine/I/O churn during typing interactions using a debounced persistence pipeline validated with Android Studio CPU profiling before/after analysis. |
# Implemented Business Questions
| Code | Business Question | Type | Rationale | By Whom? | Implemented in |
|------|-------------------|------|------------|-----------|----------------|
| Q4 | What is the average traveler rating for a host or activity in the last 3 months? | Type 2 | The business question turns user feedback into measurable insight, helping improve recommendation algorithms and highlight top-rated hosts or activities. | Ignacio Chaparro | The app as a feature |
| Q15 | What accessibility features does each experience offer (wheelchair access, elevator, etc.)? | Type 2 | This question enhances inclusivity and usability by allowing travelers to identify suitable experiences, improving satisfaction for users with accessibility needs. | Juan Diego Osorio | The app as a feature |
| Q6 | What languages and payment options does each host support for travelers? | Type 2 | Practical detail that matters for smooth interaction. This improves daily user experience because travelers can filter for hosts they can communicate with and pay easily. | Santiago Arenas | The app as a feature |
| Q5 | How many travelers have booked this experience in the past week, and what is the current availability? | Type 2 | The data business question is a direct improvement of the user's experience with the app, and processes data collected by the app into useful information. | Tomás Bedoya C. | The app as a feature |
| Q16 | What is the distribution of devices where our app is installed on? | Type 1 | The business question involves gathering data from internal sources, i.e. app telemetry across the user base devices', that allows the development team to have a better understanding of the average resources the app has to run in an average user's phone. This information can then be used directly by the development team to guide future decision making. | Andrés Felipe Gómez García | The Analytics Pipeline |

# Implemented Features
## Flutter

### a. List view for Experiences
### b. Detail view for Experiences
### c. Filters & Searching for Experiences
### d. Organized experiences based on user location
### e. AI chatbot for recommendations
### f. Interactive map
### g. Filters for interactive map
### h. CRUD for experiences
### i. Photo upload for creating experience and User Profile
### j. Location suggestion for creating experience
### k. Login and Register with Firebase Auth
### l. Login and Register with Google
### m. Host profile detail
### n. Currency conversion

## Kotlin
### a. Login with Firebase Auth.
### b. Home view with scrollable feed of experiences.
### c. Experience filters by department and available dates (conjunctive).
### d. Average experience rating calculation based on past three months (BQ4).
### e. Map Navigation with the displaying of the closest experiences to the user's location

# Eventual Connectivity Strategies
## Flutter
Our app is designed with an **offline-first architecture**, ensuring users can keep interacting with their data even without a stable internet connection. Each feature has a defined strategy for handling different connectivity scenarios — from caching and local persistence to background synchronization. The table below summarizes how we manage online and offline behavior across key components, balancing usability, data consistency, and seamless transitions between offline and online states.

| Feature | Connectivity Scenario | Connectivity Strategy |
|----------|------------------------|------------------------|
| a. List view for Experiences | User opens app without internet; last synced list should display | **3-tier offline-first**: Firebase cache → SQLite DB → Server. Returns cached/local data immediately. |
| b. Detail view for Experiences | User tries to open a detail page offline; cached details should load if previously viewed | **Same 3-tier strategy**: Checks Firebase cache, then SQLite, returns cached data if available. |
| c. Filters & Searching for Experiences | User applies filters while offline; search fails gracefully with cached subset | **Client-side filtering**: Filters applied to cached `_allExperiences` list. Shows "No cached data" message if empty. |
| d. Organized experiences based on user location | User location retrieved but network lost; local cache used for nearby results | **Location-based sorting on cached data**: Location retrieved via device GPS, sorting applied to local experience list. |
| e. AI chatbot for recommendations | User tries to chat offline; chatbot unavailable, suggest reconnecting | **Requires network**: NVIDIA API calls fail without internet. No offline fallback implemented. |
| f. Interactive map | User opens map offline; cached tiles or "no internet" overlay shown | **Google Maps SDK handles caching**: Previously viewed map tiles cached by `google_maps_flutter`. |
| g. Filters for interactive map | User adjusts filters while offline; display cached filtered subset | **Same as (c)**: Client-side filtering on cached experience data. |
| h. CRUD for experiences | User edits or creates experience offline; changes queued until reconnect | **isDirty flag system**: Local DB tracks unsynced changes with an `isDirty` field for later sync. |
| i. Photo upload for creating experience | User uploads photo offline; upload queued until network restored | **Queued upload system**: We save the photo locally and queue the upload in `PendingOperationsService`; once we reconnect, media is uploaded and URLs are updated in Firestore. |
| j. Location suggestion for creating experience | User types location offline; autocomplete unavailable | **Requires network**: Google Places API autocomplete unavailable offline. Falls back to manual entry. |
| k. Login and Register with Firebase Auth | User attempts to log in or register offline; prompt reconnect message | **Requires network**: Firebase Auth operations fail with error message shown via SnackBar. |
| l. Login and Register with Google | User initiates Google sign-in offline; redirect fails gracefully | **Requires network**: Google Sign-In redirect fails, caught by try-catch with error SnackBar. |
| m. Host profile detail | User views host profile offline; show last cached data if available | **3-tier strategy for users**: Similar to experiences, checks cache → SQLite → server for host data. |
| n. Currency conversion | User accesses any view on the app that shows the price | **Cache-based conversions**: We use locally stored exchange rates and user preferences for currency display. |
| o. Eventual Connectivity Strategy | App needs to handle all offline operations and resync automatically once reconnected | **Unified background sync system**: We use a singleton `ExperienceService` to monitor connectivity, queue operations via `PendingOperationsService`, store payloads and assets safely, and trigger a full sync pipeline once the network is back. The UI reacts to network state and informs users if actions were completed or queued. |

## Kotlin
### Login

Login in the app is managed thorugh the Firestore Authenticator SDK. The first time a user tries to log in, FirebaseAuth calls the database to check if the credentials are correct with the function FirebaseAuth.signInWithEmailAndPassword(...). If connection works properly, a FirebaseUser is obtained and the user is logged in. To persist the session and allow offline logins, the user is persisted in the device's disk. Firebase Auth, when a login is succesfull, stores the session information required automatically, as well as the authentication status. This info includes the refresh token and the user's metadata. Login scenarios without connectivity would go as follow. With the data stored, if the session status is logged in, the profile can be rebuild using the user data stored, and the access token can be refreshed when connection is reset. In that sense, the app uses a cache then network approach

| Scenario Name | First login in the abscense of internet |  
|---------------|---------------------------------|  
| Quality attributes |Eventual connectivity, resilience|  
| App status and context | A user, while the app is running correctly, is trying to log in for the first time.|  
| Changes in context |Internet connection is lost|  
| Systemic reaction |The app checks if the user is logged in (fun currentUser(): FirebaseUser? = auth.currentUser), and finds no user logged. It checks if the firebase server can be accessed to check the user info an log in. When it can't, it notifies the user that login cannot be done due to lack of internet connection. |  

| Scenario Name | Login in the abscense of internet after a previous login |  
|---------------|---------------------------------|  
| Quality attributes |Eventual connectivity, resilience|  
| App status and context | A user, while the app is running correctly, is trying to log in after he has already done so without logging out after.|  
| Changes in context |Internet connection is lost|  
| Systemic reaction |The app checks if the user is logged in logged in (fun currentUser(): FirebaseUser? = auth.currentUser). The authentication status finds a user currently logged in, and rebuilds the user with the information stored in disk to allow the login automatically. The app waits until connection is reestablished to refresh credentials, but it does so without the user noticing.|  

### Home page
The homepage handles many functionalities, so the eventual connectivity strategies take into account several things. In a convenctional situation with connection, the app builds a firestore query (built by FirestoreExperiencesRepository) and displays what it gets. In case the server is unreachable for any reason, or the request takes to long to answer, a request is made to the local cache in local storage, where the Firestore SDK stores document snapshots of the last experiences it loaded. These experiences are displayed in the feed, allowing the user to explore experiences even without internet connection. Since the local cache can recieve the same tipe of requests as the remote database, courtesy of the Firestore SDK, all implemented filters can be applied over the locally stored experiences. For the calculation of ratings, to avoid unresponsiveness, all experiences are loaded with no rating in a no-connection environment, and the ratings are filled up later by a secondary thread. The main scenarios describable are as follow:

| Scenario Name | Feed loading for the first time with critical connection failure |  
|---------------|---------------------------------|  
| Quality attributes |Eventual connectivity, resilience, availability|  
| App status and context | The user is logging into the app, which is working normally without previously stored data. The user logs in succesfully. |  
| Changes in context | Internet connection is lost just after the user logs in, but before experiences manage to be loaded.|  
| Systemic reaction | The app detects the imposibility to reach the remote server, then checks to see if there are any experiences stored, and when it finds there are not, displays a message telling the user that experiences cannot be loaded at the moment due to errors in connection, and encourages him to try again later. The app is also checking every 15 seconds if connection can be stablished, and if it can, loads the experiences automatically.|  

| Scenario Name | Feed loading with no connection and stored data |  
|---------------|---------------------------------|  
| Quality attributes |Eventual connectivity, resilience, availability|  
| App status and context | The opens the app which has an already authenticated user due to a previous login. The app is working normally. |  
| Changes in context | Internet connection is lost|  
| Systemic reaction | The app detects the imposibility to reach the remote server, then checks to see if there are any experiences stored, finds stored experiences in the firestore SDK cache, and loads them into the feed. All further requests, like filtering and rating calculation, are done to the cache as they would be done to the remote database. It gets the experience images from the Coil cache.|

### Interactive Map

When the map opens **online**, it fetches the nearest experiences, renders them, and quietly persists the results for later use. If the user is **offline but has cached data**, the map renders from local storage without blocking UI. If the user is **offline with no local data**, the map shows a single concise dialog (“No connection. Please try again when the connection is restored.”) and remains usable. While the map is visible, **movement-based updates** keep results fresh: **online**, the app auto-refreshes from the network after a fixed distance (≈250 m) and a minimum interval (≈10 s); **offline**, it recomputes nearest experiences locally without network calls. In all cases, the **my-location marker** is updated whenever a refresh or local recompute occurs.

**Behavior summary**
- **Online:** fetch nearest experiences → render → persist locally.  
- **Offline (with local data):** render from local cache (IDs bucket (Key/Value) → Room (Relational db); else nearest-from-Room).  
- **Offline (no local data):** show one concise dialog (“No connection. Please try again when the connection is restored.”) and keep the map usable.  
- **Movement:** while the map is visible, if connected and the user moves beyond a fixed distance (e.g., 250 m) with a minimum interval (e.g., 10 s), refresh automatically. Offline movement recomputes nearest **locally** (no network).  
- **User location marker:** recentered/updated on every refresh or local recompute.

| Scenario Name | Open map (online) |
|---|---|
| **Quality attributes** | Eventual connectivity, freshness |
| **App status & context** | Map opened with internet |
| **Systemic reaction** | Fetch nearest → render → persist, then continue normally |

| Scenario Name | Open map (offline, local data available) |
|---|---|
| **Quality attributes** | Availability, resilience |
| **App status & context** | No internet; app has prior data |
| **Systemic reaction** | Load from local cache; no blocking messages |

| Scenario Name | Open map (offline, no local data) |
|---|---|
| **Quality attributes** | Transparency |
| **App status & context** | No internet; first use/empty cache |
| **Systemic reaction** | Show one concise dialog, then keep app usable |

| Scenario Name | Movement-based update (online) |
|---|---|
| **Quality attributes** | Freshness, efficiency |
| **App status & context** | Map visible; internet available |
| **Systemic reaction** | If moved ≥ threshold and interval met → auto-refresh remote and update markers/location |

| Scenario Name | Movement-based update (offline) |
|---|---|
| **Quality attributes** | Continuity |
| **App status & context** | Map visible; no internet |
| **Systemic reaction** | Recompute nearest **locally** and update markers/location; no remote calls |

# Local Storage Strategies
## Flutter

Implements a multi-layered local storage architecture for offline-first functionality.

### SQLite Database (Drift ORM)

The app uses **Drift** (a type-safe SQLite wrapper) for structured data persistence.

### Database Tables

**Experiences Table** - Stores cultural experience data:

**Users Table** - Stores user/host profiles: 

### Key Features

- **Location**: `<AppDocumentsDirectory>/travel_connect.sqlite`
- **Sync tracking**: `isDirty` flag marks unsynced changes, `lastSyncedAt` tracks sync time  
- **JSON storage**: Complex fields (categories, languages, images) stored as JSON strings

### CRUD Operations

```dart
// Query all experiences
Future<List<Experience>> getAllExperiences()

// Batch upsert for sync
Future<void> upsertExperiences(List<ExperiencesCompanion> experienceList)

// Get unsynced records
Future<List<Experience>> getDirtyExperiences()

// Mark as synced
Future<void> markExperienceSynced(String id)
``` 

### Local File Storage for Media

### LocalMediaService

Manages photo/video storage on device file system.

**Platform-specific paths:**
- **Android**: `/storage/emulated/0/Pictures/Travel Connect/`
- **iOS**: `<AppDocuments>/Travel Connect/`
- **Other**: `<AppDocuments>/Travel Connect/` (fallback) 

### Photo Upload Flow

Two-step process ensures offline access:

1. **Save locally first** - Copy to device storage
2. **Upload to Firebase** - Cloud backup (requires network)

Files named: `photo_{timestamp}.jpg`

### Media Management Features

- View all media: `getAllLocalMedia()` [12](#4-11) 
- Filter by type: `getLocalImages()`, `getLocalVideos()`
- Storage tracking: `getMediaDirectorySize()`<cite />
- Bulk operations: `clearAllLocalMedia()`<cite />

UI screen for management: [14](#4-13) 

### Data Conversion Layer

`DatabaseConverters` transforms between Firestore, Drift, and domain models:

- **Firestore → Drift**: `experienceToCompanion()` 
- **Drift → Domain**: `experienceFromDrift()`

### 3-Tier Offline-First Strategy

Integration with service layer:

1. **Firebase Cache** (in-memory, fastest)  
2. **SQLite Database** (persistent, offline) 
3. **Firebase Server** (network, authoritative) 

Background sync operations:

### Storage Summary

| Type | Technology | Location | Purpose |
|------|-----------|----------|---------|
| Structured data | SQLite (Drift) | App documents | Experiences, users, sync queue |
| Media files | File system | Pictures/Travel Connect | Photos/videos offline access |
| Cloud backup | Firebase Storage | `gs://travelappbd-8e204` | Remote media storage |

## Kotlin

### Login
The Firebase Auth SDK persists the last authenticated session in the app's local storage. It uses a key:value system written on an xml file.

### Home Feed
The experiences are stored by the Firestore SDK in local memory using an SQLite based system.

### Interactive Map and BQ16

The interactive map is designed to keep working smoothly with or without internet. When the device is online, the app fetches the nearest experiences from Firestore and renders them immediately. In the same flow, it persists a compact snapshot of those results locally so that the next time the user opens the map—or if they temporarily lose connectivity—there is meaningful data ready to display. When the device is offline, the map reads from this local state and still feels responsive; once the connection returns, the map converges to the server truth.

We use three complementary local storage layers, each with a clear role. Room (SQLite) is our single source of truth for structured experience data required by the map (identifiers, coordinates, titles, host details, rating summaries). On every successful remote fetch, we upsert only a bounded set of experiences into Room so that queries remain fast and the on-device footprint stays small. MMKV provides a tiny key/value “nearest bucket” index, persisted as files in app storage, that maps a coarse location grid (latitude/longitude rounded to two decimals) to the top experience IDs near that grid. This index lets the map bootstrap a nearby list instantly—even when offline—by resolving those IDs back through Room. Finally, DataStore (Preferences) records a few policy knobs and “anchors,” such as the last refresh time and last refresh location; this makes the refresh behavior explicit, inspectable, and stable across app restarts.

The online flow is straightforward. Opening the map or moving a meaningful distance triggers a nearest-experiences query to Firestore. The UI renders the results, and in the background the app upserts a limited subset into Room, writes the top IDs for the current grid to MMKV, and updates the DataStore anchors (last refresh timestamp and location). These anchors guide the refresh logic so we don’t refetch too frequently or on tiny movements. The offline flow follows a similar path but never touches the network: the app first consults the MMKV bucket for the current grid, resolves those IDs through Room, and renders them if present. If the bucket is empty, it falls back to a nearest computation directly over Room using a simple haversine distance. If there is no local data at all (for example, first run with no connectivity), the map remains usable and shows a single concise dialog explaining that there is no connection and to try again later; the app does not crash and the user can continue navigating the UI.

Movement-based updates are simple and conservative. While online, the map refreshes only if both a minimum distance from the last refresh has been exceeded (about a few hundred meters) and a minimum time interval has elapsed (on the order of seconds), which protects the device from unnecessary work and network calls. While offline, the app still updates the user’s location marker and can recompute the nearest list from Room when the same distance threshold is exceeded, so the visible markers remain relevant to where the user actually is even without connectivity. In both cases, the user’s marker is kept in sync with the last known location; the refresh behavior is driven by the DataStore policy values so it remains predictable and easy to reason about.

To keep storage bounded, Room only retains a capped number of experiences per refresh, MMKV buckets store short lists of IDs per grid, and DataStore holds a handful of scalar values. All writes occur on background threads; UI updates are delivered back to the main thread to keep the map smooth. Error handling is intentionally minimal and user-friendly: if a remote call fails while nominally online, the app immediately falls back to the offline path; if there is no local data, a single dialog is shown and then dismissed, and the app clears the error state so it won’t loop.

In practice, this design delivers fast first paint from local data, resilience during connection drops, and automatic convergence once the network returns. Room provides reliable structured queries, MMKV gives instant “what’s near me” bootstrapping from a tiny file-backed index (satisfying the local files requirement), and DataStore cleanly separates the refresh policy and anchors from business logic. The result is a simple, auditable, and robust eventual connectivity strategy tailored to the map feature and Business Question 16.

# Caching Strategies

## Flutter

Implemented a **three-tier offline-first caching strategy** across all data services to ensure the app works reliably offline while minimizing battery drain and network usage.

### Three-Tier Data Retrieval Strategy

#### Tier 1: Firebase Cache (In-Memory)
The fastest layer, Firebase's built-in in-memory cache is checked first using `Source.cache`.  
When cache hits occur, the data is immediately returned and a background sync to the local database is triggered via `_syncCacheToLocalDB()`:

```dart
// STEP 1: Try Firebase Cache first (fastest, in-memory)
if (!forceRefresh) {
  final cacheSnapshot = await _firestore
      .collection('experiences')
      .get(const GetOptions(source: Source.cache));
  if (cacheSnapshot.docs.isNotEmpty) {
    experiences = cacheSnapshot.docs
        .map((doc) => models.Experience.fromFirestore(doc))
        .toList();
    _syncCacheToLocalDB(experiences);
    return experiences;
  }
}
````

#### Tier 2: Local SQLite Database (Persistent Offline Storage)

If the Firebase cache misses, the app falls back to the local Drift/SQLite database for persistent offline access.
When local data is found, it's returned immediately while a background server refresh is initiated to update the data without blocking the UI:

```dart
// STEP 2: Try Local SQLite Database (offline persistence)
final localExperiences = await _database.getAllExperiences();
if (localExperiences.isNotEmpty) {
  experiences = localExperiences
      .map((e) => DatabaseConverters.experienceFromDrift(e))
      .toList();
  _refreshFromServerInBackground();
  return experiences;
}
```

#### Tier 3: Firebase Server (Network)

Only when both cache and local database are empty does the app fetch from the Firebase server.
Fetched data is synced to the local database for future offline use:

```dart
// STEP 3: Try Firebase Server (requires network)
final serverSnapshot = await _firestore.collection('experiences').get();
if (serverSnapshot.docs.isNotEmpty) {
  experiences = serverSnapshot.docs
      .map((doc) => models.Experience.fromFirestore(doc))
      .toList();
  await _syncServerToLocalDB(experiences);
}
```

### Service Implementations

#### ExperienceService

Implements the three-tier strategy for all experience-related queries:

* `getExperiences()` - All experiences
* `getExperiencesByHost(String hostId)` - Host-specific experiences
* `getExperienceById(String id)` - Single experience lookup

#### HostService

Uses the same three-tier pattern for user/host data:

```dart
// Get host/user by ID with offline-first strategy
Future<Host?> getHostById(String id) async {
  // 1. Firebase cache
  final cacheDoc = await _firestore
      .collection('users')
      .doc(id)
      .get(const GetOptions(source: Source.cache));
  if (cacheDoc.exists) return Host.fromFirestore(cacheDoc);

  // 2. Local DB
  final localUser = await _database.getUserById(id);
  if (localUser != null) return DatabaseConverters.hostFromDrift(localUser);

  // 3. Firebase server
  final serverDoc = await _firestore.collection('users').doc(id).get();
  if (serverDoc.exists) {
    final host = Host.fromFirestore(serverDoc);
    await _database.upsertUser(DatabaseConverters.hostToCompanion(host));
    return host;
  }
  return null;
}
```

### Image Caching with CachedNetworkImage

Images use the `cached_network_image` package for automatic disk and memory caching.
This ensures minimal network calls and smooth UX in both online and offline modes.

#### Usage Example in ExperienceCard

```dart
CachedNetworkImage(
  imageUrl: experience.images.first,
  fit: BoxFit.cover,
  placeholder: (context, url) =>
      const Center(child: CircularProgressIndicator()),
  errorWidget: (context, url, error) =>
      const Icon(Icons.broken_image, color: Colors.grey),
),
```

#### Usage Example in HostScreen

```dart
CircleAvatar(
  radius: 40,
  backgroundImage: host.photoURL != null && host.photoURL!.isNotEmpty
      ? CachedNetworkImageProvider(host.photoURL!)
      : null,
  child: host.photoURL == null || host.photoURL!.isEmpty
      ? Text(host.name[0].toUpperCase())
      : null,
),
```

### Key Design Principles

1. **No Periodic Polling** – The app never polls Firebase on a timer, preserving battery life.
2. **Fire-and-Forget Background Sync** – Background refreshes do not block the UI.
3. **Graceful Degradation** – Each tier falls through to the next if unavailable, ensuring data availability.
4. **Force Refresh Support** – The `forceRefresh` parameter bypasses cache tiers to fetch the latest data from the server.


## Kotlin

### Image caching with Coil

Coil's standard image caching system is used to store the image responses to http requests. The standard flow of Coil is triggered by the following code in the ExperienceAdapter file:

holder.photo.load(item.imageUrl.ifBlank { null }) {
    crossfade(true)
    placeholder(R.drawable.ic_image_placeholder)
    error(R.drawable.ic_image_placeholder)
}

Aside from the image itself, Coil caches the complete URL, as well as query parametters, transformations, and more. This allows the app to query images to coil and obtain the image file even without internet connection.

# Multi-Threading Strategies
## Flutter
Uses Flutter's asynchronous programming model with several concurrency patterns for responsive performance.

## Async/Await Pattern

All database and network operations use Dart's `async`/`await` for non-blocking execution.

### Database Operations

**Drift database operations are async and isolate-safe:** 

```dart
// All queries return Futures
Future<List<Experience>> getAllExperiences()
Future<Experience?> getExperienceById(String id)
Future<void> upsertExperiences(List<ExperiencesCompanion> experienceList)
``` 

### Network Operations

**Firebase operations are inherently async:** 

```dart
final cacheSnapshot = await _firestore
    .collection('experiences')
    .get(const GetOptions(source: Source.cache));
``` 

## Fire-and-Forget Background Operations

The app uses **unawaited background sync** to avoid blocking the UI thread.

### Background Sync Methods

**Cache to Local DB sync (non-blocking):** 

```dart
void _syncCacheToLocalDB(List<models.Experience> experiences) {
  // Fire and forget - don't await
  _database.upsertExperiences(companions);
}
```

**Background server refresh:** 

```dart
void _refreshFromServerInBackground() {
  // Runs without blocking UI
  _firestore.collection('experiences').get().then((snapshot) {
    _syncServerToLocalDB(experiences);
  });
}
```

These methods are called without `await`, allowing the UI to remain responsive while data syncs in the background.

## Stream-Based Reactive Updates

**Real-time data streams for live updates:** 

```dart
Stream<List<models.Experience>> watchMyExperiences() {
  return _firestore
      .collection('experiences')
      .where('hostId', isEqualTo: _auth.currentUser?.uid)
      .snapshots()
      .map((snapshot) => snapshot.docs
          .map((doc) => models.Experience.fromFirestore(doc))
          .toList());
}
```

Used in UI with `StreamBuilder` for automatic updates: 

```dart
FutureBuilder<Host?>(
  future: _hostService.getCurrentUserHost(),
  builder: (context, snapshot) {
    if (snapshot.connectionState == ConnectionState.waiting) {
      return const Center(child: CircularProgressIndicator());
    }
    // ...
  }
)
```

## Connectivity Monitoring with Streams

**Continuous network state monitoring:** 

```dart
_connectivitySubscription = _connectivity.onConnectivityChanged.listen(
  (List<ConnectivityResult> results) {
    bool wasOnline = _isOnline;
    _isOnline = !results.contains(ConnectivityResult.none);
    
    if (!wasOnline && _isOnline) {
      fetchExperiences(forceRefresh: true);
    }
  }
);
```

The subscription runs on a separate stream, automatically triggering UI updates via `notifyListeners()`. 

## Location Services Background Processing

**GPS location retrieval runs asynchronously:** 

```dart
Future<void> _initializeLocation() async {
  try {
    bool serviceEnabled = await _location.serviceEnabled();
    if (!serviceEnabled) {
      serviceEnabled = await _location.requestService();
    }
    
    PermissionStatus permissionGranted = await _location.hasPermission();
    if (permissionGranted == PermissionStatus.denied) {
      permissionGranted = await _location.requestPermission();
    }
    
    if (permissionGranted == PermissionStatus.granted) {
      _currentLocation = await _location.getLocation();
    }
  } catch (e) {
    debugPrint('Error initializing location: $e');
  }
}
```

Location operations don't block the main thread, allowing UI to render while permissions are requested. 

## File I/O Operations

**Photo storage operations are async:** 

```dart
Future<void> _saveAndUploadMedia(XFile mediaFile, {required bool isVideo}) async {
  // Platform-specific directory resolution
  Directory? picturesDir;
  if (Platform.isAndroid) {
    final externalDirs = await getExternalStorageDirectories(
        type: StorageDirectory.pictures);
    // ...
  }
  
  // Async file copy
  final File localFile = await File(mediaFile.path).copy(localPath);
  
  // Async Firebase upload
  final uploadTask = await ref.putFile(localFile, SettableMetadata(...));
}
```

File operations run asynchronously to prevent UI freezing during large file operations. 
## Threading Model Summary

| Pattern | Implementation | Purpose |
|---------|---------------|---------|
| **Async/Await** | All DB/network calls | Non-blocking I/O operations |
| **Fire-and-Forget** | Background sync methods | UI-responsive data updates |
| **Streams** | Firebase snapshots, connectivity | Real-time reactive updates |
| **Futures** | Single async operations | One-time async tasks |
| **Isolate-Ready** | Drift database | Can run on background isolates |

## Kotlin

### Async & Concurrency (Kotlin Coroutines) in Login and Home Feed

This page documents where and how the app uses **multithreading/concurrency** via **Kotlin coroutines** in the **login flow** and the **home feed loading**. All snippets are taken from the project and can be used as reference.

### Login flow

#### `AuthViewModel` — launching a coroutine for sign-in

```kotlin
class AuthViewModel(
    private val auth: FirebaseAuth = FirebaseAuth.getInstance()
) : ViewModel() {

    private val _state = MutableStateFlow<AuthUiState>(AuthUiState.Idle)
    val state: StateFlow<AuthUiState> = _state

    fun login(email: String, password: String) {
        viewModelScope.launch {
            _state.value = AuthUiState.Loading
            try {
                val result = auth.signInWithEmailAndPassword(email, password).await()
                val user = result.user ?: throw IllegalStateException("No user")
                _state.value = AuthUiState.Success(user)
            } catch (t: Throwable) {
                _state.value = AuthUiState.Error(t)
            }
        }
    }
}
```

**Explanation:**
`viewModelScope.launch { ... }` starts a coroutine tied to the `ViewModel` lifecycle, ensuring work is cancelled automatically when the `ViewModel` is cleared. The Firebase `Task` is converted into a suspending call with `await()`, so network I/O does not block the UI thread. The result (success/error) is emitted through a `StateFlow`, which the UI observes reactively.

---

#### `LoginFragment` — collecting state with lifecycle-aware coroutines

```kotlin
override fun onViewCreated(view: View, savedInstanceState: Bundle?) {
    super.onViewCreated(view, savedInstanceState)

    // Observe auth state asynchronously
    viewLifecycleOwner.lifecycleScope.launch {
        viewModel.state.collectLatest { s ->
            when (s) {
                is AuthUiState.Loading -> showLoading()
                is AuthUiState.Success -> navigateToHome()
                is AuthUiState.Error -> showLoginErrorBanner(s.throwable)
                AuthUiState.Idle -> Unit
            }
        }
    }

    binding.btnLogin.setOnClickListener {
        viewModel.login(
            binding.etEmail.text.toString(),
            binding.etPassword.text.toString()
        )
    }
}
```

**Explanation:**
`lifecycleScope.launch` runs a coroutine bound to the Fragment lifecycle. `collectLatest` updates the UI whenever the `StateFlow` emits. This pattern is non-blocking and lifecycle-safe: work is cancelled when the view is destroyed, preventing leaks or outdated UI updates.

---

### Home feed loading

#### `HomeViewModel.loadFeed` — network fetch with timeout + non-blocking background refinement

```kotlin
fun loadFeed(
    limit: Int = 20,
    department: String? = null,
    startAtMs: Long? = null,
    endAtMs: Long? = null
) {
    viewModelScope.launch {
        _state.value = _state.value.copy(loading = true, error = null)

        // ... resolve mode & params ...

        try {
            // 1) Fetch DTOs with a hard timeout (non-blocking)
            val dtoList: List<ExperienceDtoMap> = withTimeoutOrNull(5_000L) {
                when (mode) {
                    Mode.FILTERED -> repo.getFilteredFeed(
                        limit = limit, excludeHostEmails = exclude,
                        department = department, startAtMs = startAtMs,
                        endAtMs = endAtMs, onlyActive = true
                    )
                    Mode.RANDOM -> repo.getRandomFeed(
                        limit = limit, excludeHostIds = exclude, onlyActive = true
                    )
                }
            } ?: throw IOException("network timeout")

            // 2) Publish immediately (ratings as N/A) to avoid blocking the UI
            val uiNa = dtoList.map { it.toUiWithRating(null) }
            _state.value = _state.value.copy(loading = false, items = uiNa, error = null)

            // 3) Compute recent ratings from local cache in the background with a short timeout
            viewModelScope.launch {
                val threeMonthsMs = 90L * 24 * 60 * 60 * 1000
                val sinceMs = System.currentTimeMillis() - threeMonthsMs
                val updated: List<Experience>? = withTimeoutOrNull(2_000L) {
                    val recents = recentAveragesFromCache(dtoList.map { it.id }, sinceMs)
                    dtoList.map { dto -> dto.toUiWithRating(recents[dto.id]) }
                }
                if (updated != null && updated.isNotEmpty()) {
                    _state.value = _state.value.copy(items = updated)
                }
            }
        } catch (e: Throwable) {
            // error path (banner + optional auto-retry)
        }
    }
}
```

**Explanation:**
The feed load runs in a coroutine (`viewModelScope.launch`). `withTimeoutOrNull(5_000L)` imposes a **hard deadline** for the network fetch, ensuring the UI never “hangs.” Immediately after fetching, the UI is updated (fast feedback). A second coroutine refines ratings from the **local cache** within **2s**—this background step is **non-blocking** and updates the list when ready.

---

#### Auto-retry loop — periodic background work without blocking a thread

```kotlin
private var autoRetryJob: Job? = null

private fun startAutoRetry() {
    if (autoRetryJob?.isActive == true) return
    val params = lastLoadParams ?: return

    autoRetryJob = viewModelScope.launch {
        while (_bannerMessage.value != null) {
            delay(15_000L) // suspends coroutine; no thread is blocked
            runCatching {
                val dtoList: List<ExperienceDtoMap> = withTimeoutOrNull(5_000L) {
                    when (params.mode) {
                        Mode.FILTERED -> repo.getFilteredFeed(/*...*/)
                        Mode.RANDOM   -> repo.getRandomFeed(/*...*/)
                    }
                } ?: emptyList()

                val uiNa = dtoList.map { it.toUiWithRating(null) }
                val updated: List<Experience>? = withTimeoutOrNull(2_000L) {
                    val threeMonthsMs = 90L * 24 * 60 * 60 * 1000
                    val sinceMs = System.currentTimeMillis() - threeMonthsMs
                    val recents = recentAveragesFromCache(dtoList.map { it.id }, sinceMs)
                    dtoList.map { dto -> dto.toUiWithRating(recents[dto.id]) }
                }
                updated ?: uiNa
            }.onSuccess { uiList ->
                if (uiList.isNotEmpty()) {
                    _state.value = _state.value.copy(loading = false, items = uiList, error = null)
                    _bannerMessage.value = null
                    stopAutoRetry()
                }
            }
        }
    }
}
```

**Explanation:**
This is a structured, coroutine-based “timer.” `delay(15_000L)` suspends the coroutine without blocking any thread. Each attempt uses the same 5s fetch timeout and 2s refinement timeout. Once data arrives, state is updated and the job cancels itself, keeping resource usage low and logic predictable.

---

#### Immediate retry on connectivity restoration — one-shot coroutine

```kotlin
fun triggerImmediateRetry() {
    val params = lastLoadParams ?: return
    viewModelScope.launch {
        runCatching {
            val dtoList: List<ExperienceDtoMap> = withTimeoutOrNull(5_000L) {
                when (params.mode) {
                    Mode.FILTERED -> repo.getFilteredFeed(/*...*/)
                    Mode.RANDOM   -> repo.getRandomFeed(/*...*/)
                }
            } ?: emptyList()

            val uiNa = dtoList.map { it.toUiWithRating(null) }
            val updated: List<Experience>? = withTimeoutOrNull(2_000L) {
                val threeMonthsMs = 90L * 24 * 60 * 60 * 1000
                val sinceMs = System.currentTimeMillis() - threeMonthsMs
                val recents = recentAveragesFromCache(dtoList.map { it.id }, sinceMs)
                dtoList.map { dto -> dto.toUiWithRating(recents[dto.id]) }
            }
            updated ?: uiNa
        }.onSuccess { uiList ->
            if (uiList.isNotEmpty()) {
                _state.value = _state.value.copy(loading = false, items = uiList, error = null)
                _bannerMessage.value = null
                stopAutoRetry()
            }
        }
    }
}
```

**Explanation:**
When the OS notifies the app that the network is available, this **single coroutine** re-loads the feed immediately using the same timeouts. It updates the UI as soon as results are ready and disables any pending auto-retry loop.

---

#### `HomeFragment` — collecting state & banner with lifecycle coroutines

```kotlin
override fun onViewCreated(view: View, savedInstanceState: Bundle?) {
    super.onViewCreated(view, savedInstanceState)

    vm.loadFeed(limit = 20)

    // Collect main UI state
    viewLifecycleOwner.lifecycleScope.launch {
        vm.state.collectLatest { st ->
            binding.progress.isVisible = st.loading
            adapter.submitList(st.items)

            // If we finished loading with empty items AND no connectivity, start auto-retry
            if (!st.loading && st.items.isEmpty() && !isDeviceOnline(requireContext())) {
                vm.ensureAutoRetryIfEmpty()
            }
        }
    }

    // Collect banner message state
    viewLifecycleOwner.lifecycleScope.launch {
        vm.bannerMessage.collectLatest { msg ->
            if (msg.isNullOrEmpty()) dismissBanner() else showGradientBanner(msg)
        }
    }
}
```

**Explanation:**
Two independent, lifecycle-aware coroutines `collectLatest` the `ViewModel` flows: one updates the list and progress indicator; the other shows/hides the center banner. This keeps UI updates responsive and resilient to configuration changes or navigation.

---

### Why coroutines here?

* **Main-safety:** Network and disk operations do not block the main thread.
* **Structured concurrency:** `viewModelScope` and `lifecycleScope` give clear ownership and automatic cancellation.
* **Deterministic timeouts:** `withTimeoutOrNull` protects the UX from indefinite waits.
* **Reactive UI:** `StateFlow` + `collectLatest` gives predictable, lifecycle-aware UI updates without manual thread handling.

### Interactive Map

The map feature uses Kotlin coroutines to keep all heavy work off the UI thread while rendering stays smooth. Remote “nearest experiences” are fetched on background threads (`withContext(Dispatchers.IO)`), and after results are shown, persistence to Room + MMKV and DataStore anchor updates run in parallel via a secondary `launch(Dispatchers.IO)` so the UI isn’t blocked. Location updates arrive through a `LocationCallback` on the main looper, but refresh decisions are throttled by simple guards (distance ≥ threshold, min interval elapsed) and any recomputation or I/O runs on `Dispatchers.IO`. UI updates (marker rendering, snackbars, dialogs) remain on the main thread. State flows from the ViewModel are collected with `lifecycleScope.collectLatest`, so if a new result arrives the previous UI update is canceled safely. Overall, structured concurrency (scoped to the fragment lifecycle) plus clear thread boundaries (UI on Main, I/O on IO) prevent jank and race conditions while supporting online/ offline refresh and background persistence.


# Ethics Video

[Link to the video](https://youtu.be/Ks6ZsJTZecc)

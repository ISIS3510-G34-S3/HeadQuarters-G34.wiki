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

# Ethics Video

[Link to the video](https://youtu.be/Ks6ZsJTZecc)

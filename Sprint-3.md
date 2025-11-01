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


# Local Storage Strategies
## Flutter

Implements a multi-layered local storage architecture for offline-first functionality.

### SQLite Database (Drift ORM)

The app uses **Drift** (a type-safe SQLite wrapper) for structured data persistence.

## Database Tables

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

## Local File Storage for Media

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

## Data Conversion Layer

`DatabaseConverters` transforms between Firestore, Drift, and domain models:

- **Firestore → Drift**: `experienceToCompanion()` 
- **Drift → Domain**: `experienceFromDrift()`

## 3-Tier Offline-First Strategy

Integration with service layer:

1. **Firebase Cache** (in-memory, fastest)  
2. **SQLite Database** (persistent, offline) 
3. **Firebase Server** (network, authoritative) 

Background sync operations:

## Storage Summary

| Type | Technology | Location | Purpose |
|------|-----------|----------|---------|
| Structured data | SQLite (Drift) | App documents | Experiences, users, sync queue |
| Media files | File system | Pictures/Travel Connect | Photos/videos offline access |
| Cloud backup | Firebase Storage | `gs://travelappbd-8e204` | Remote media storage |




## Kotlin

# Caching Strategies
## Flutter

Implemented a **three-tier offline-first caching strategy** across all data services to ensure the app works reliably offline while minimizing battery drain and network usage.

### Three-Tier Data Retrieval Strategy

#### Tier 1: Firebase Cache (In-Memory)
The fastest layer, Firebase's built-in in-memory cache is checked first using `Source.cache`.

When cache hits occur, the data is immediately returned and a background sync to the local database is triggered via `_syncCacheToLocalDB()`. 

#### Tier 2: Local SQLite Database (Persistent Offline Storage)
If Firebase cache misses, the app falls back to the local Drift/SQLite database for persistent offline access.

When local data is found, it's returned immediately while a background server refresh is initiated via `_refreshFromServerInBackground()` to update the data without blocking the UI.

#### Tier 3: Firebase Server (Network)
Only when both cache and local database are empty does the app fetch from the Firebase server.

Server data is synced to the local database via `_syncServerToLocalDB()` for future offline access.

### Service Implementations

#### ExperienceService
Implements the three-tier strategy for all experience-related queries:
- `getExperiences()` - All experiences
- `getExperiencesByHost(String hostId)` - Host-specific experiences
- `getExperienceById(String id)` - Single experience lookup

#### HostService
Uses the same three-tier pattern for user/host data:

### Image Caching with CachedNetworkImage

Images use the `cached_network_image` package for automatic disk and memory caching.

#### Usage in ExperienceCard

#### Usage in ExperienceDetailScreen

Photo Gallery: `detail_screen.dart:184-199`

App Bar Header: `detail_screen.dart:787-813`

Fullscreen Viewer: `detail_screen.dart:1187-1199`

#### Usage in HostScreen
Profile photos also use `CachedNetworkImageProvider`:

### Key Design Principles

1. **No Periodic Polling**: The app never polls Firebase on a timer, saving battery life

2. **Fire-and-Forget Background Sync**: Background refreshes don't block UI rendering 

3. **Graceful Degradation**: Each tier falls through to the next if unavailable, ensuring the app always returns data when possible

4. **Force Refresh Support**: The `forceRefresh` parameter bypasses cache tiers to fetch fresh data from the server [19](#0-18) 

### Citations

**File:** lib/services/experience_service.dart (L21-22)
```dart
  Future<List<models.Experience>> getExperiences(
      {bool forceRefresh = false}) async {
```

**File:** lib/services/experience_service.dart (L25-44)
```dart
    // STEP 1: Try Firebase Cache first (fastest, in-memory)
    if (!forceRefresh) {
      try {
        final cacheSnapshot = await _firestore
            .collection('experiences')
            .get(const GetOptions(source: Source.cache));
        if (cacheSnapshot.docs.isNotEmpty) {
          experiences = cacheSnapshot.docs
              .map((doc) => models.Experience.fromFirestore(doc))
              .toList();
          print(
              '✓ Loaded ${experiences.length} experiences from Firebase cache');

          // Cache hit - also ensure local DB is synced in background
          _syncCacheToLocalDB(experiences);
          return experiences;
        }
      } catch (e) {
        print('Firebase cache miss or error: $e');
      }
```

**File:** lib/services/experience_service.dart (L47-68)
```dart
    // STEP 2: Try Local SQLite Database (offline persistence)
    try {
      final localExperiences = await _database.getAllExperiences();
      if (localExperiences.isNotEmpty) {
        experiences = localExperiences
            .map((e) => DatabaseConverters.experienceFromDrift(e))
            .toList();
        print('✓ Loaded ${experiences.length} experiences from local database');

        // We have local data - try to refresh from server in background
        if (!forceRefresh) {
          _refreshFromServerInBackground();
        }

        // Return local data immediately
        if (!forceRefresh && experiences.isNotEmpty) {
          return experiences;
        }
      }
    } catch (e) {
      print('Local database error: $e');
    }
```

**File:** lib/services/experience_service.dart (L70-92)
```dart
    // STEP 3: Try Firebase Server (requires network)
    try {
      final serverSnapshot = await _firestore.collection('experiences').get();
      if (serverSnapshot.docs.isNotEmpty) {
        experiences = serverSnapshot.docs
            .map((doc) => models.Experience.fromFirestore(doc))
            .toList();
        print(
            '✓ Loaded ${experiences.length} experiences from Firebase server');

        // Update local database with server data
        await _syncServerToLocalDB(experiences);
      }
    } catch (e) {
      print('Firebase server error: $e');
      // If we already have local data, return it even if server fails
      if (experiences.isNotEmpty) {
        return experiences;
      }
    }

    return experiences;
  }
```

**File:** lib/services/experience_service.dart (L95-105)
```dart
  Future<void> _syncCacheToLocalDB(List<models.Experience> experiences) async {
    try {
      final companions = experiences
          .map((e) => DatabaseConverters.experienceToCompanion(e))
          .toList();
      await _database.upsertExperiences(companions);
      print('✓ Synced ${experiences.length} experiences to local database');
    } catch (e) {
      print('Error syncing cache to local DB: $e');
    }
  }
```

**File:** lib/services/experience_service.dart (L108-119)
```dart
  Future<void> _syncServerToLocalDB(List<models.Experience> experiences) async {
    try {
      final companions = experiences
          .map((e) => DatabaseConverters.experienceToCompanion(e))
          .toList();
      await _database.upsertExperiences(companions);
      print(
          '✓ Synced ${experiences.length} experiences from server to local database');
    } catch (e) {
      print('Error syncing server to local DB: $e');
    }
  }
```

**File:** lib/services/experience_service.dart (L122-134)
```dart
  void _refreshFromServerInBackground() {
    // Fire and forget - don't await, don't block
    _firestore.collection('experiences').get().then((snapshot) {
      if (snapshot.docs.isNotEmpty) {
        final experiences = snapshot.docs
            .map((doc) => models.Experience.fromFirestore(doc))
            .toList();
        _syncServerToLocalDB(experiences);
      }
    }).catchError((e) {
      print('Background refresh failed: $e');
    });
  }
```

**File:** lib/services/experience_service.dart (L137-138)
```dart
  Future<List<models.Experience>> getExperiencesByHost(String hostId,
      {bool forceRefresh = false}) async {
```

**File:** lib/services/experience_service.dart (L241-242)
```dart
  Future<models.Experience?> getExperienceById(String id) async {
    models.Experience? experience;
```

**File:** lib/services/host_service.dart (L12-62)
```dart
  /// Get host/user by ID with offline-first strategy
  Future<Host?> getHostById(String id) async {
    Host? host;

    // STEP 1: Try Firebase cache
    try {
      DocumentSnapshot doc = await _firestore
          .collection('users')
          .doc(id)
          .get(const GetOptions(source: Source.cache));
      if (doc.exists) {
        host = Host.fromFirestore(doc);
        print('✓ Got host $id from Firebase cache');
        return host;
      }
    } catch (e) {
      print('Could not get host $id from cache: $e');
    }

    // STEP 2: Try local database
    try {
      final localUser = await _database.getUserById(id);
      if (localUser != null) {
        host = DatabaseConverters.hostFromDrift(localUser);
        print('✓ Got host $id from local database');
        return host;
      }
    } catch (e) {
      print('Could not get host $id from local DB: $e');
    }

    // STEP 3: Try Firebase server
    try {
      DocumentSnapshot doc = await _firestore.collection('users').doc(id).get();
      if (doc.exists) {
        host = Host.fromFirestore(doc);
        print('✓ Got host $id from Firebase server');

        // Update local database
        await _database.upsertUser(
          DatabaseConverters.hostToCompanion(host),
        );

        return host;
      }
    } catch (e) {
      print('Error getting host from server: $e');
    }

    return null;
  }
```

**File:** lib/widgets/experience_card.dart (L76-87)
```dart
              child: CachedNetworkImage(
                imageUrl: experience.images.first,
                fit: BoxFit.cover,
                placeholder: (context, url) => Container(
                  color: AppColors.peach.withOpacity(0.3),
                  child: const Center(child: CircularProgressIndicator()),
                ),
                errorWidget: (context, url, error) => Container(
                  color: AppColors.peach.withOpacity(0.3),
                  child: const Icon(Icons.broken_image, color: AppColors.textSecondary),
                ),
              ),
```

**File:** lib/features/experience/detail_screen.dart (L184-199)
```dart
                  child: CachedNetworkImage(
                    imageUrl: mediaUrl,
                    fit: BoxFit.cover,
                    placeholder: (context, url) => Container(
                      color: AppColors.peach.withOpacity(0.3),
                      child: const Center(child: CircularProgressIndicator()),
                    ),
                    errorWidget: (context, url, error) => Container(
                      color: AppColors.peach.withOpacity(0.3),
                      child: const Icon(
                        Icons.broken_image,
                        size: 48,
                        color: AppColors.textSecondary,
                      ),
                    ),
                  ),
```

**File:** lib/features/experience/detail_screen.dart (L787-813)
```dart
              CachedNetworkImage(
                imageUrl: experience.images.first,
                fit: BoxFit.cover,
                placeholder: (context, url) =>
                    Container(color: AppColors.peach.withOpacity(0.3)),
                errorWidget: (context, url, error) => Container(
                  color: AppColors.peach.withOpacity(0.3),
                  child: const Column(
                    mainAxisAlignment: MainAxisAlignment.center,
                    children: [
                      Icon(
                        Icons.photo_camera_outlined,
                        size: 48,
                        color: AppColors.oliveGold,
                      ),
                      SizedBox(height: 8),
                      Text(
                        'Image Unavailable',
                        style: TextStyle(
                          color: AppColors.oliveGold,
                          fontSize: 16,
                        ),
                      ),
                    ],
                  ),
                ),
              )
```

**File:** lib/features/experience/detail_screen.dart (L1187-1199)
```dart
              child: CachedNetworkImage(
                imageUrl: widget.images[index],
                fit: BoxFit.contain,
                placeholder: (context, url) =>
                    const Center(child: CircularProgressIndicator()),
                errorWidget: (context, url, error) => const Center(
                  child: Icon(
                    Icons.broken_image,
                    size: 64,
                    color: Colors.white54,
                  ),
                ),
              ),
```

**File:** lib/features/profile/host_screen.dart (L127-140)
```dart
              child: CircleAvatar(
                radius: 40,
                backgroundColor: AppColors.peach.withOpacity(0.3),
                backgroundImage: host.photoURL != null && host.photoURL!.isNotEmpty
                    ? CachedNetworkImageProvider(host.photoURL!)
                    : null,
                child: host.photoURL == null || host.photoURL!.isEmpty
                    ? Text(
                        host.name.isNotEmpty ? host.name[0].toUpperCase() : '?',
                        style: AppTypography.displaySmall
                            .copyWith(color: AppColors.oliveGold),
                      )
                    : null,
              ),
```


## Kotlin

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

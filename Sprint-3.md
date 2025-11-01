# Implemented Business Questions
| Code| Business Question | Type | Rationale | By Whom? | Implemented in |
|-----|-------------------|------|-----------|----------|----------------|
|Q4| What is the average traveler rating for a host or activity in the last 3 months? | | | Ignacio Chaparro | The app as a feature |
|Q15|What accessibility features does each experience offer (wheelchair access, elevator, etc.)?| | |Juan Diego Osorio| The app as a feature |
|Q6|What languages and payment options does each host support for travelers? | Type 2 |Practical detail that matters for smooth interaction. This improves daily user experience because travelers can filter for hosts they can communicate with and pay easily. |Santiago Arenas| The app as a feature |
|Q5|How many travelers have booked this experience in the past week, and what is the current availability?| Type 2 | The data business question is a direct improvement of the user's experience with the app, and processes data collected by the app into useful information. | Tomás Bedoya C.| The app as a feature |
|Q16| What is the distribution of devices where our app is installed on? | Type 1 | The business question involves gathering data from internal sources, i.e. app telemetry across the user base devices', that allows the development team to have a better understanding of the average resources the app has to run in an average user's phone. This information can then be used directly by the development team to guide future decision making.  | Andrés Felipe Gómez García | The Analytics Pipeline |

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
You're asking about the offline connectivity strategies for various features in the TravelConnect Flutter app, specifically how each feature handles scenarios where the user has limited or no internet connectivity.

Let me complete the table based on the codebase's offline-first architecture:

| Feature | Connectivity Scenario | Connectivity Strategy |
|----------|------------------------|------------------------|
| a. List view for Experiences | User opens app without internet; last synced list should display | **3-tier offline-first**: Firebase cache → SQLite DB → Server. Returns cached/local data immediately.|
| b. Detail view for Experiences | User tries to open a detail page offline; cached details should load if previously viewed | **Same 3-tier strategy**: Checks Firebase cache, then SQLite, returns cached data if available. |
| c. Filters & Searching for Experiences | User applies filters while offline; search fails gracefully with cached subset | **Client-side filtering**: Filters applied to cached `_allExperiences` list. Shows "No cached data" message if empty.  |
| d. Organized experiences based on user location | User location retrieved but network lost; local cache used for nearby results | **Location-based sorting on cached data**: Location retrieved via device GPS, sorting applied to local experience list.   |
| e. AI chatbot for recommendations | User tries to chat offline; chatbot unavailable, suggest reconnecting | **Requires network**: NVIDIA API calls fail without internet. No offline fallback implemented. |
| f. Interactive map | User opens map offline; cached tiles or "no internet" overlay shown | **Google Maps SDK handles caching**: Previously viewed map tiles cached by `google_maps_flutter`. |
| g. Filters for interactive map | User adjusts filters while offline; display cached filtered subset | **Same as (c)**: Client-side filtering on cached experience data.<cite /> |
| h. CRUD for experiences | User edits or creates experience offline; changes queued until reconnect | **isDirty flag system**: Local DB tracks unsynced changes with `isDirty` field for later sync.  |
| i. Photo upload for creating experience | User uploads photo offline; upload queued until network restored | **Requires network**: Firebase Storage uploads fail offline. No queue mechanism visible in code. |
| j. Location suggestion for creating experience | User types location offline; autocomplete unavailable | **Requires network**: Google Places API autocomplete unavailable offline. |
| k. Login and Register with Firebase Auth | User attempts to log in or register offline; prompt reconnect message | **Requires network**: Firebase Auth operations fail with error message shown via SnackBar.   |
| l. Login and Register with Google | User initiates Google sign-in offline; redirect fails gracefully | **Requires network**: Google Sign-In redirect fails, caught by try-catch with error SnackBar.   |
| m. Host profile detail | User views host profile offline; show last cached data if available | **3-tier strategy for users**: Similar to experiences, checks cache → SQLite → server for host data. |
| n. Currency conversion | User accesses any view on the app that shows the price | Cache based conversions are used and UserPreferences store the preferred currency of the user. |


## Kotlin
### Login

Login in the app is managed thorugh the Firestore Authenticator SDK. The first time a user tries to log in, FirebaseAuth calls the database to check if the credentials are correct with the function FirebaseAuth.signInWithEmailAndPassword(...). If connection works properly, a FirebaseUser is obtained and the user is logged in. To persist the session and allow offline logins, the user is persisted in the device's disk. Firebase Auth, when a login is succesfull, stores the session information required automatically, as well as the authentication status. This info includes the refresh token and the user's metadata. Login scenarios without connectivity would go as follow. With the data stored, if the session status is logged in, the profile can be rebuild using the user data stored, and the access token can be refreshed when connection is reset. This is handled by the Firebase Auth SDK aswell.

| Scenario Name | First login in the abscense of internet |  
|---------------|---------------------------------|  
| Quality attributes |Eventual connectivity, resilience|  
| App status and context | A user, while the app is running correctly, is trying to log in for the first time.|  
| Changes in context |Internet connection is lost|  
| Systemic reaction |The app checks if the user is logged in logged in (fun currentUser(): FirebaseUser? = auth.currentUser), and finds no user logged. It checks if the firebase server can be accessed to check the user info an log in. When it can't, it notifies the user that login cannot be done due to lack of internet connection. |  

| Scenario Name | Login in the abscense of internet after a previous login |  
|---------------|---------------------------------|  
| Quality attributes |Eventual connectivity, resilience|  
| App status and context | A user, while the app is running correctly, is trying to log in after he has already done so without logging out after.|  
| Changes in context |Internet connection is lost|  
| Systemic reaction |The app checks if the user is logged in logged in (fun currentUser(): FirebaseUser? = auth.currentUser). The authentication status finds a user currently logged in, and rebuilds the user with the information stored in disk to allow the login automatically. The app waits until connection is reestablished to refresh credentials, but it does so without the user noticing.|  

### Login


# Local Storage Strategies
## Flutter

## Kotlin

# Caching Strategies
## Flutter
For flutter we use a **Cache, falling back to network** strategy.

```dart
  Future<List<Experience>> getExperiences({bool forceRefresh = false}) async {
    List<Experience> experiences = [];

    // 1. Get from cache first, if not forcing a refresh.
    if (!forceRefresh) {
      try {
        final cacheSnapshot = await _firestore
            .collection('experiences')
            .get(const GetOptions(source: Source.cache));
        if (cacheSnapshot.docs.isNotEmpty) {
          experiences = cacheSnapshot.docs
              .map((doc) => Experience.fromFirestore(doc))
              .toList();
        }
      } catch (e) {
        // Cache might be empty or fail, which is fine.
        print('Could not fetch from cache: $e');
      }
    }

    // 2. Then, try to get from server.
    // This will update the cache for next time.
    try {
      final serverSnapshot = await _firestore.collection('experiences').get();
      if (serverSnapshot.docs.isNotEmpty) {
        experiences = serverSnapshot.docs
            .map((doc) => Experience.fromFirestore(doc))
            .toList();
      }
    } catch (e) {
      print('Could not fetch from server: $e');
      // If server fails, we will rely on the cached data (if any).
    }

    return experiences;
  }
```
and we also use the same strategy for the images in the app using **CachedNetworkImage** in the detail experience and in the experience card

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

## Kotlin

# Multi-Threading Strategies
## Flutter

## Kotlin

# Ethics Video

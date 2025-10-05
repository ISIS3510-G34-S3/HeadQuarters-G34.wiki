# 1. Business Questions to Implement

| Code| Business Question | Type | Rationale | By Whom? | Implemented in |
|-----|-------------------|------|-----------|----------|----------------|
|Q3|Which local hosts are available in the region a traveler plans to visit during specific dates?|Type 2|The feature is a quality of life improver for the users, allowing them to filter experiences within a specific time frame. This makes the searching of experiences much easier and convenient, which makes the app more appealing to use as a whole.|Tomás Bedoya C.| The app as a feature |
|Q7|Which app features (e.g., messaging hosts, filtering by sustainability, calendar booking) are used least often and may need redesign or removal?|Type 3|This question is about evaluating feature usage to help decide if something should be improved or removed, directly relating to feature analysis.|Andrés Felipe Gómez García| The Analytics Pipeline |
|Q9|How does the host verification feature affect the number of bookings compared to unverified hosts?|Type 3|It’s Type 3 because it measures how a specific feature (verification) influences user behavior (bookings) to inform product or design decisions for example, whether to improve, promote, or modify that feature.|Juan Diego Osorio| The Analytics Pipeline|
|Q11|Which regions in Colombia show the highest concentration of authentic experience bookings and how could this aggregated data be shared with regional tourism boards?|Type 4| This question is about using geospatial data analysis to identify key market trends and exploring strategic partnerships exclusively with national Colombian entities, such as regional tourism boards.  | Ignacio Chaparro | The Analytics Pipeline |
|Q12|Which regions in Colombia have the greatest concentrations of experience offers, what are most of these offers typically like, and how could this information be useful to public entities?|Type 4| It’s Type 4 because the value comes from analyzing and sharing aggregated data externally, rather than directly enhancing the app’s internal features, user experience, or technical performance. |Santiago Arenas| The Analytics Pipeline|

# 2. Analytics Pipeline

<img width="931" height="137" alt="image" src="https://github.com/user-attachments/assets/5dda2ce7-b5f9-4ef6-841f-d1bd13ee11ed" />

## 2.1. Data Source Layer
The data source layer will be the database of the app directly. In this case, we are using a documental Firestore Database with the following top level collections:
* users
* experiences
* bookings
* feature_usage_monthly

In particular, feature_usage_monthly exists specifically to support Q7.

The collection definitions are as follows.

### `users`

**Doc ID:** `{uid}`

**Fields**

* `name` *(string)*: full name.
* `photoUrl` *(string)*: profile image URL.
* `role` *(string: `"host" | "traveler" | "admin"`)*: access level.
* `verified` *(boolean)*: host verification status.
* `verifiedAt` *(timestamp)*: when verification was granted.
* `languages` *(array<string>)*: languages the user speaks (e.g., `["es","en"]`).
* `department` *(string)*: Colombian departamento name (e.g., `"Meta"`).
* `createdAt` *(timestamp)*
* `updatedAt` *(timestamp)*

---

### `experiences`

**Doc ID:** `{expId}`

**Fields**

* `hostId` *(string)*: owner’s `users/{uid}`.
* `title` *(string)*
* `summary` *(string)*
* `categories` *(array<string>)*: e.g., `["nature","agro-tourism"]`.
* `priceCOP` *(number)*: price in COP.
* `groupSizeMax` *(number)*: maximum group size.
* `location` *(geopoint)*: latitude/longitude.
* `department` *(string)*: Colombian departamento (e.g., `"Meta"`).
* `hostVerified` *(boolean)*: snapshot of host’s verification.
* `avgRating` *(number)*: average rating (0–5).
* `duration` *(number)*: duration of the experience in hours.
* `reviewsCount` *(number)*: total reviews.
* `languages` *(array<string>)*: languages supported during the experience.
* `images` *(array<string>)*: URLs for the images from the experience.
* `skillsToTeach` *(array<string>)*: the skills you are going to teach in your experience.
* `skillsToLearn` *(array<string>)*: the skills you are going to learn in your experience.
* `paymentOptions` *(array<string>)*: e.g., `["cash","card"]`.
* `isActive` *(boolean)*: listing visibility.
* `createdAt` *(timestamp)*
* `updatedAt` *(timestamp)*

---

### `experiences/{expId}/availability` (subcollection)

**Doc ID:** `{slotId}`

**Fields**

* `start` *(timestamp)*: slot start (UTC).
* `end` *(timestamp)*: slot end (UTC).
* `capacityTotal` *(number)*: seats offered for the slot.
* `capacityRemaining` *(number)*: seats currently available.

---

### `experiences/{expId}/reviews` (subcollection)

**Doc ID:** `{reviewId}`

**Fields**

* `travelerId` *(string)*: reviewer’s `users/{uid}`.
* `rating` *(number)*: integer 1–5.
* `text` *(string)*: review content.
* `createdAt` *(timestamp)*: when the review was created.

---

### `bookings`

**Doc ID:** `{bookingId}`

**Fields**

* `expId` *(string)*: `experiences/{expId}`.
* `hostId` *(string)*: host’s `users/{uid}`.
* `travelerId` *(string)*:  traveler’s `users/{uid}`.
* `slotId` *(string)*: `experiences/{expId}/availability/{slotId}`.
* `peopleCount` *(number)*: number of travelers on the booking.
* `amountCOP` *(number)*: total charge in COP.
* `createdAt` *(timestamp)*: booking creation time.

---

### `feature_usage_monthly`

**Doc ID:** `{featureKey}_{YYYY-MM}` (e.g., `map_feature_2025-10`)

**Fields**

* `featureKey` *(string)*: identifier of the feature (e.g., `"map_feature"`).
* `date` *(string)*: year-month in `"YYYY-MM"`.
* `count` *(number)*: monthly usage counter.

## 2.2. Data Ingestion and Integration Layer
These layer is implemented in Python. It pulls the required data from firestore, normalizes it, and creates join-ready tables. It is run in Python scripts and supported by the Firestore Admin SDK and batch readers for the top-level collections.

## 2.3. Data Storage Layer
This layer uses a  Postgres database to store integrated aggregates received by the previous layer that the computation layer can access.

## 2.4. Data Computation Layer
This layer loads and refreshes dimensions and runs compact SQL aggregations targeted at serving the dashboards in which the BQs will be answered. It uses SQL views/materialized views that Streamlit can query directly.

### Business Question 7
The computation layer for the business question “Which app features are used least often and may need redesign or removal?” reads the pre‑aggregated monthly counters from the warehouse table `fact_feature_usage_monthly(feature_key, yyyymm, count)` and exposes a small, testable function API. Specifically, a helper builds the PostgreSQL DSN from `.env` and opens a read‑only connection using `psycopg`; one query lists distinct available months (ordered desc), and a second query retrieves, for a selected `yyyymm`, all rows `(feature_key, yyyymm, count)` sorted by `count ASC, feature_key ASC`. This guarantees the result is already ordered from least to most used and requires no in‑memory sorting. The layer returns a tidy Pandas DataFrame that the presentation layer can consume directly.


## 2.5. Presentation Dashboard
Information will be displayed in dashboards done with Streamlit.

### Business Question 7
The presentation layer for this business question is implemented as a Streamlit page that consumes the computation layer’s tidy DataFrame for a selected month and renders an ordered bar chart. The page first queries the computation API to list available `yyyymm` values and defaults to the most recent month. A `selectbox` lets the analyst switch months; on change, the page re-runs the single SQL-backed read via the computation layer and receives rows `(feature_key, yyyymm, count)` already sorted by ascending `count`, ensuring the visualization highlights least‑used features first without post‑processing. The chart is built with Matplotlib and labels the x‑axis with `feature_key` and the y‑axis with monthly `count`, preserving the ascending order for a left‑to‑right scan from least to most used. An expandable data grid shows the raw rows for auditability, and a short caption surfaces the least‑used feature with its share of the month’s total usage. This design keeps the page reactive (Streamlit’s reruns on widget change), minimal in state (no client caching), and faithful to the storage contract (the page never mutates data; it only reads the pre-aggregated counters).

![bq7](https://github.com/user-attachments/assets/29b204f6-f5e9-42e5-8ede-c708e0554dd7)

# 3. Architecture Design
## 3.1. Components Diagram
![](https://github.com/user-attachments/assets/717be900-298d-4c74-9ce6-89bbb329c1c3)


[Link to diagram](https://lucid.app/lucidchart/f76dc88e-5ac5-487c-8511-b2a900edd5a9/edit?viewport_loc=-902%2C-420%2C2917%2C1399%2C0_0&invitationId=inv_9dbc47bf-4528-4098-a247-99f89ddc4dca)

This component diagram represents the high-level system architecture for the mobile application, showing how the different software modules interact with each other and with external services.

At the top, the Kotlin Application and Flutter Application components act as the two client interfaces. Both connect through a unified Data Access interface to the backend hosted on Firebase, which serves as the main data layer. Within Firebase, the Firestore Auth component manages user authentication and security, while Firestore DB handles the storage and retrieval of application data such as profiles, experiences, and bookings.

From the database, data is also exported or synchronized to an Analytics DB, where processed information is stored for analytical purposes. This data then feeds into the Analytics Dashboard, which provides insights such as usage statistics, booking trends, and regional engagement metrics.

Overall, this diagram emphasizes modularity, showing how clients interact seamlessly with Firebase’s managed services, while analytics remain decoupled for scalability and maintainability.

## 3.2. Deployment Diagram
![](https://github.com/user-attachments/assets/e7685dcd-8462-431b-a3f6-88dc20c2abfa)

[Link to Diagram](https://lucid.app/lucidchart/eb0a1c5a-6f28-4e28-9b1d-a0b82152cb28/edit?viewport_loc=-656%2C-176%2C3326%2C1546%2C0_0&invitationId=inv_283e62e3-4a86-47db-80dd-344362668896)

This **deployment diagram** shows how the system’s components are distributed across hardware and network nodes, illustrating the physical architecture and runtime interactions between the main parts of the application.

At the top right, the **Mobile Device** node represents the client-side environment containing the **Kotlin App** and the **Flutter App**. Both applications interact with the **Google Maps API** over **HTTPS** to provide geolocation-based features such as map visualization and experience discovery.

The mobile apps communicate with **Firebase**, represented as a **Database** node. Inside Firebase, two deployed components, **Auth** and **DB**, manage authentication and persistent data storage. All communication between the mobile clients and Firebase occurs over **TCP/IP**, ensuring secure and efficient synchronization of user data, experience listings, and bookings.

Firebase is also connected to an **Analytics Pipeline** hosted on a separate **Server** node. This pipeline consists of a **Postgres Database** (storing analytical data) and a **Python Execution environment** (handling data processing, aggregation, and analytics tasks). These two components communicate internally via **TCP/IP** to exchange and process data from Firebase.

Finally, the processed analytics results are served to the **Web Browser** node, where a **Streamlit Dashboard** is deployed as the visualization interface. This dashboard connects to the **Analytics Pipeline** over **TCP/IP** and provides visual insights such as user activity, booking trends, and regional tourism impact.

In summary, this deployment architecture integrates mobile clients, a cloud database (Firebase), an analytics backend, and a web-based dashboard, combining scalability, real-time synchronization, and accessibility across different platforms.


## 3.3. Flutter
### 3.3.1 MVVM

The MVVM (Model-View-ViewModel) pattern is a software design pattern that separates an application's user interface (UI) from its business and data logic, promoting cleaner code, easier maintenance, and improved testability. It consists of three main components: the Model for data and business logic, the View for the UI, and the ViewModel as a mediator. 

#### Model

lib/models/experience.dart defines the domain model and mapping from Firestore.
```dart
class Experience {
  final String id;
  final String title;
  final String summary;
  final String hostId;
  final bool hostVerified;
  final GeoPoint location;
  final String department;
  final double avgRating;
  final int reviewsCount;
  final int duration;
  final List<String> skillsToLearn;
  final List<String> skillsToTeach;
  final List<String> categories;
  final List<String> languages;
  final DateTime createdAt;
  final int priceCOP;
  final int groupSizeMax;
  final List<String> paymentOptions;
  final List<String> images;
  final bool isActive;
factory Experience.fromFirestore(DocumentSnapshot doc) {
  Map<String, dynamic> data = doc.data() as Map<String, dynamic>;

  return Experience(
    id: doc.id,
    title: data['title'] ?? '',
    summary: data['summary'] ?? '',
    hostId: data['hostId'] ?? '',
    hostVerified: data['hostVerified'] ?? false,
    location: data['location'] as GeoPoint,
```

#### ViewModel

Business/state logic (fetching, filtering, UI state) is inside the View’s State class '_DiscoverScreenState'.
```dart
class _DiscoverScreenState extends State<DiscoverScreen> {
  final _searchController = TextEditingController();
  List<Experience> _allExperiences = [];
  List<Experience> _filteredExperiences = [];
  String _searchQuery = '';
  List<String> _selectedCategories = [];
  List<String> _selectedRegions = [];
  List<String> _selectedLanguages = [];
  double _minPrice = 0;
  double _maxPrice = double.infinity;
  final ExperienceService _experienceService = ExperienceService();
  bool _isLoading = true;
Future<void> _fetchExperiences() async {
  try {
    final experiences = await _experienceService.getExperiences();
    setState(() {
      _allExperiences = experiences;
      _filterExperiences(); // This will also handle initial sorting
      _isLoading = false;
    });
  } catch (e) {
void _filterExperiences() {
  List<Experience> experiences = _allExperiences;

  // Filter by search query
  if (_searchQuery.isNotEmpty) {
    experiences = experiences
        .where((exp) =>
            exp.title.toLowerCase().contains(_searchQuery.toLowerCase()) ||
            exp.summary.toLowerCase().contains(_searchQuery.toLowerCase()))
        .toList();
  }
  // ... category/region/price/language filters + distance sort ...
  setState(() {
    _filteredExperiences = experiences;
  });
}
```
Detail screen also fetches data directly in its State.
```dart
Future<void> _fetchExperience() async {
  try {
    final experience =
        await _experienceService.getExperienceById(widget.experienceId);
    setState(() {
      _experience = experience;
      _isLoading = false;
    });
  } catch (e) {
    setState(() {
      _isLoading = false;
    });
    // Handle error
  }
}
```
Repository/data source used by the View logic:
```dart
class ExperienceService {
  final FirebaseFirestore _firestore = FirebaseFirestore.instance;

  Future<List<Experience>> getExperiences() async {
    try {
      QuerySnapshot snapshot = await _firestore.collection('experiences').get();
      return snapshot.docs.map((doc) => Experience.fromFirestore(doc)).toList();
    } catch (e) {
      print(e);
      return [];
    }
  }
  Future<Experience?> getExperienceById(String id) async {
    try {
      DocumentSnapshot doc =
          await _firestore.collection('experiences').doc(id).get();
      if (doc.exists) {
        return Experience.fromFirestore(doc);
      }
    } catch (e) {
      print(e);
    }
    return null;
  }
}
```
#### View

Widgets/screens compose UI and render data; e.g., DiscoverScreen and its build:

```dart
@override
Widget build(BuildContext context) {
  return Scaffold(
    appBar: AppBar(
      title: Text(
        'Discover',
        style: AppTypography.titleMedium.copyWith(
          color: AppColors.white,
        ),
      ),
      backgroundColor: AppColors.forestGreen,
      elevation: 0,
      automaticallyImplyLeading: false,
    ),
    body: Column(
      children: [
        // Search and filters section
        _buildSearchSection(),

        // Experience list
        Expanded(
          child: _isLoading
              ? const Center(child: CircularProgressIndicator())
              : _buildExperienceList(),
        ),
      ],
    ),
  );
}
```
Detail view UI rendering:
```dart
@override
Widget build(BuildContext context) {
  if (_isLoading) {
    return Scaffold(
      appBar: AppBar(),
      body: const Center(child: CircularProgressIndicator()),
    );
  }

  if (_experience == null) {
    return Scaffold(
      appBar: AppBar(
        title: const Text('Experience Not Found'),
      ),
      body: const Center(
        child: Text('Experience not found'),
      ),
    );
  }
```
### Why here
We isolate data concerns with a clear **Model** (`lib/models/experience.dart`) and a **repository-style service** (`lib/services/experience_service.dart`), while our **Views** (`DiscoverScreen`, `ExperienceDetailScreen`) manage UI state and invoke the service. This mirrors MVVM’s separation, although we have not yet implemented a dedicated ViewModel class.

### Benefits in our app
- **Decoupling:** Firestore specifics are confined to `ExperienceService` and model mapping, rather than being scattered across widgets.  
- **Consistency:** We have a single place to transform backend data into app models, allowing our Views to focus purely on rendering and user interactions.  
- **Reusability:** The same service and model feed multiple Views (Discover, Map, Detail) without duplicating fetch or mapping logic.  
- **Refactor-ready:** Our current structure provides an easy path to extract the existing View state logic into true ViewModels in the future if needed.

### 3.3.2 Adapter Pattern

The Adapter is a structural pattern that lets classes with incompatible interfaces work together by wrapping one object with another that presents the interface the client expects. It translates method calls and/or data formats from the “adaptee” to the “target” interface, without changing either side. 

Data adapter (Firestore DocumentSnapshot → Experience model)
```dart
factory Experience.fromFirestore(DocumentSnapshot doc) {
  Map<String, dynamic> data = doc.data() as Map<String, dynamic>;

  return Experience(
    id: doc.id,
    title: data['title'] ?? '',
    summary: data['summary'] ?? '',
    hostId: data['hostId'] ?? '',
    hostVerified: data['hostVerified'] ?? false,
    location: data['location'] as GeoPoint,
    department: data['department'] ?? '',
    avgRating: (data['avgRating'] as num?)?.toDouble() ?? 0.0,
    reviewsCount: data['reviewsCount'] ?? 0,
    duration: data['duration'] ?? 0,
    skillsToLearn: List<String>.from(data['skillsToLearn'] ?? []),
    skillsToTeach: List<String>.from(data['skillsToTeach'] ?? []),
    categories: List<String>.from(data['categories'] ?? []),
    languages: List<String>.from(data['languages'] ?? []),
    createdAt: (data['createdAt'] as Timestamp?)?.toDate() ?? DateTime.now(),
    priceCOP: data['priceCOP'] ?? 0,
    groupSizeMax: data['groupSizeMax'] ?? 0,
    paymentOptions: List<String>.from(data['paymentOptions'] ?? []),
    images: List<String>.from(data['images'] ?? []),
    isActive: data['isActive'] ?? false,
  );
}```
Service adapter (Firestore SDK → app-facing methods returning models)
```dart
Future<List<Experience>> getExperiences() async {
  try {
    QuerySnapshot snapshot = await _firestore.collection('experiences').get();
    return snapshot.docs.map((doc) => Experience.fromFirestore(doc)).toList();
  } catch (e) {
    print(e);
    return [];
  }
}
Future<Experience?> getExperienceById(String id) async {
  try {
    DocumentSnapshot doc =
        await _firestore.collection('experiences').doc(id).get();
    if (doc.exists) {
      return Experience.fromFirestore(doc);
    }
  } catch (e) {
    print(e);
  }
  return null;
}
```
API adapter (domain model Experience → Google Maps Marker)
```dart
Set<Marker> _createMarkersFromExperiences(List<Experience> experiences) {
  final Set<Marker> newMarkers = {};
  for (final experience in experiences) {
    newMarkers.add(
      Marker(
        markerId: MarkerId(experience.id),
        position: LatLng(
            experience.location.latitude, experience.location.longitude),
        infoWindow: InfoWindow(
          title: experience.title,
          snippet: '${experience.avgRating}⭐',
        ),
        icon: experience.avgRating >= 4.8
            ? BitmapDescriptor.defaultMarkerWithHue(BitmapDescriptor.hueGreen)
            : BitmapDescriptor.defaultMarkerWithHue(
                BitmapDescriptor.hueOrange),
        onTap: () => _selectExperience(experience),
      ),
    );
  }
  return newMarkers;
}
```
### Why here
We adapt external APIs and data to match our app’s expected structures.  
- **Firestore DocumentSnapshot → Experience** via `Experience.fromFirestore` (data adapter).  
- **Firestore SDK → app-facing methods** in `ExperienceService` (service adapter).  
- **Experience → Google Maps Marker** in `MapScreen` (UI adapter).

### Benefits in our app
- **SDK isolation:** Any changes in Firestore or Maps APIs are localized to specific adapter spots, ensuring that our UI and models remain stable.  
- **Type safety and clarity:** We maintain a strongly typed `Experience` model across the app, preventing raw maps from leaking into the UI.  
- **Single responsibility:** Our mapping and translation logic is centralized, which reduces duplication and potential bugs.

### 3.3.3 Repository Pattern

Is a design pattern that provides an abstraction layer between the application's business logic (domain model) and the data access layer, acting like an in-memory collection of domain objects.

The repository role is fulfilled by ExperienceService: it abstracts Firestore and exposes app-friendly methods that return domain models (Experience). Views never touch DocumentSnapshot or Firestore collections directly.

```dart
import 'package:cloud_firestore/cloud_firestore.dart';
import 'package:travel_connect/models/experience.dart';

class ExperienceService {
  final FirebaseFirestore _firestore = FirebaseFirestore.instance;
Future<List<Experience>> getExperiences() async {
  try {
    QuerySnapshot snapshot = await _firestore.collection('experiences').get();
    return snapshot.docs.map((doc) => Experience.fromFirestore(doc)).toList();
  } catch (e) {
    print(e);
    return [];
  }
}
Future<Experience?> getExperienceById(String id) async {
  try {
    DocumentSnapshot doc =
        await _firestore.collection('experiences').doc(id).get();
    if (doc.exists) {
      return Experience.fromFirestore(doc);
    }
  } catch (e) {
    print(e);
  }
  return null;
}
```
The repository returns the domain model by delegating conversion to the Model factory, keeping mapping centralized and consistent:
```dart
factory Experience.fromFirestore(DocumentSnapshot doc) {
  Map<String, dynamic> data = doc.data() as Map<String, dynamic>;

  return Experience(
    id: doc.id,
    title: data['title'] ?? '',
    summary: data['summary'] ?? '',
    hostId: data['hostId'] ?? '',
    hostVerified: data['hostVerified'] ?? false,
    location: data['location'] as GeoPoint,
    department: data['department'] ?? '',
    avgRating: (data['avgRating'] as num?)?.toDouble() ?? 0.0,
    reviewsCount: data['reviewsCount'] ?? 0,
    duration: data['duration'] ?? 0,
    skillsToLearn: List<String>.from(data['skillsToLearn'] ?? []),
    skillsToTeach: List<String>.from(data['skillsToTeach'] ?? []),
    categories: List<String>.from(data['categories'] ?? []),
    languages: List<String>.from(data['languages'] ?? []),
    createdAt: (data['createdAt'] as Timestamp?)?.toDate() ?? DateTime.now(),
    priceCOP: data['priceCOP'] ?? 0,
    groupSizeMax: data['groupSizeMax'] ?? 0,
    paymentOptions: List<String>.from(data['paymentOptions'] ?? []),
    images: List<String>.from(data['images'] ?? []),
    isActive: data['isActive'] ?? false,
  );
}
```
Views consume the repository instead of Firestore:

```dart
Future<void> _fetchExperiences() async {
  try {
    final experiences = await _experienceService.getExper
```
In map_screen.dart we have:
```dart
Future<void> _fetchExperiencesAndCreateMarkers() async {
  try {
    final experiences = await _experienceService.getExperiences();
    final newMarkers = _createMarkersFromExperiences(experiences);
    if (mounted) {
```
and in detail_screen.dart we have:
```dart
Future<void> _fetchExperience() async {
  try {
    final experience =
        await _experienceService.getExperienceById(widget.experienceId);
    setState(() {
      _experience = experience;
      _isLoading = false;
    });
```
### Why

We need a single entry point to data that hides Firestore specifics from the UI and returns strongly-typed `Experience` objects used across the Discover, Map, and Detail screens.

### Benefits

- **Decoupling and SDK isolation:** Firestore API usage is fully contained within `ExperienceService`, so our screens do not depend on Firestore types.  
- **Consistent mapping:** We use one canonical conversion path through `Experience.fromFirestore`, preventing divergent data parsing in different views.  
- **Reuse across features:** The same repository feeds `DiscoverScreen`, `MapScreen`, and `ExperienceDetailScreen` without duplicating fetching logic.  
- **Easier to evolve:** We can modify queries (filters, ordering, pagination) or adjust error handling directly in the service without changing the views.  
- **Testability:** Our screens are driven by the repository API and can easily be tested with mock or fake data sources, keeping the UI code simple and isolated.


## 3.4. Kotlin

### MVVM (Model–View–ViewModel)

**Goal:** keep UI logic out of UI components, expose reactive UI state, and survive configuration changes.

#### View – `MapFragmentMap`

* Renders the map and the info card.
* Subscribes to a `StateFlow` of `MapUiStateMap` from the ViewModel.
* Triggers use-cases (e.g., `fetchNearest(lat, lng)`).
* Handles Android permissions and map interactions.

```kotlin
// MapFragmentMap.kt (excerpt)
private val viewModelMap: MapViewModelMap by viewModels {
    MapVmFactoryMap(ServiceLocator.experiencesRepository)
}

override fun onViewCreated(view: View, savedInstanceState: Bundle?) {
    // ...
    viewLifecycleOwner.lifecycleScope.launch {
        viewModelMap.state.collectLatest { st ->
            binding.progressMap.isVisible = st.isLoading
            renderMarkers(st.items)
            if (selectedId != null && st.items.none { it.id == selectedId }) hideInfo()
            st.error?.let { msg ->
                Snackbar.make(requireView(), msg, Snackbar.LENGTH_LONG).show()
                viewModelMap.clearError()
            }
        }
    }
    // ...
}
```

#### ViewModel – `MapViewModelMap`

* Holds UI state in a **single source of truth** (`StateFlow`).
* Calls the repository from a coroutine (`viewModelScope`) and maps results to UI state.
* No Android UI references here.

```kotlin
// MapViewModelMap.kt (excerpt)
data class MapUiStateMap(
    val isLoading: Boolean = false,
    val error: String? = null,
    val items: List<ExperienceDtoMap> = emptyList()
)

class MapViewModelMap(
    private val repo: ExperiencesRepository
) : ViewModel() {

    private val _state = MutableStateFlow(MapUiStateMap())
    val state: StateFlow<MapUiStateMap> = _state

    fun fetchNearest(lat: Double, lng: Double, topK: Int = 20) {
        _state.value = _state.value.copy(isLoading = true, error = null)
        viewModelScope.launch {
            try {
                val list = repo.getNearest(lat, lng, topK)
                _state.value = _state.value.copy(isLoading = false, items = list)
            } catch (e: Exception) {
                _state.value = _state.value.copy(isLoading = false, error = e.message)
            }
        }
    }
}

class MapVmFactoryMap(
    private val repo: ExperiencesRepository
) : ViewModelProvider.Factory {
    @Suppress("UNCHECKED_CAST")
    override fun <T : ViewModel> create(modelClass: Class<T>): T {
        require(modelClass.isAssignableFrom(MapViewModelMap::class.java))
        return MapViewModelMap(repo) as T
    }
}
```

#### Model/DTO – `ExperienceDtoMap`

* UI-friendly data structure (already mapped from Firestore types to Kotlin types).

```kotlin
// data/map/ExperienceDtoMap.kt (excerpt)
data class ExperienceDtoMap(
    val id: String,
    val title: String? = null,
    val department: String? = null,
    val avgRating: Double? = null,
    val reviewsCount: Int? = null,
    val hostVerified: Boolean? = null,
    val latitude: Double? = null,
    val longitude: Double? = null,
    val hostId: String? = null,
    val hostName: String? = null,
    val skillsToLearn: List<String> = emptyList(),
    val skillsToTeach: List<String> = emptyList()
)
```

**Why MVVM here works well**

* Fragment only renders and handles user gestures; business/data logic lives in the ViewModel/Repository.
* StateFlow provides **lifecycle-aware, reactive** updates and easy testing.

### Repository Pattern

**Goal:** abstract data sources (Firestore today; future sources tomorrow) behind a stable interface. The ViewModel depends on **an interface**, not a concrete backend.

#### Repository Interface – `ExperiencesRepository`

```kotlin
// data/experiences/ExperiencesRepository.kt
interface ExperiencesRepository {
    suspend fun getNearest(lat: Double, lng: Double, topK: Int): List<ExperienceDtoMap>
}
```

#### Firestore Implementation – `FirestoreExperiencesRepository`

* Hides Firestore specifics (queries, `GeoPoint`, field names).
* Maps documents to `ExperienceDtoMap`.
* Performs client-side **haversine** sorting by distance (given schema without geohash).
* Handles optional fields safely.

```kotlin
// data/experiences/FirestoreExperiencesRepository.kt (excerpt)
class FirestoreExperiencesRepository(
    private val db: FirebaseFirestore
) : ExperiencesRepository {

    override suspend fun getNearest(lat: Double, lng: Double, topK: Int): List<ExperienceDtoMap> {
        val snap = db.collection("experiences")
            .whereEqualTo("isActive", true)
            .get()
            .await()

        val items = snap.documents.mapNotNull { doc ->
            val id = doc.id
            val geo = doc.getGeoPoint("location")
            val latitude = geo?.latitude ?: doc.getDouble("latitude")
            val longitude = geo?.longitude ?: doc.getDouble("longitude")
            if (latitude == null || longitude == null) return@mapNotNull null

            val skillsToLearn = (doc.get("skillsToLearn") as? List<*>)?.filterIsInstance<String>().orEmpty()
            val skillsToTeach = (doc.get("skillsToTeach") as? List<*>)?.filterIsInstance<String>().orEmpty()

            ExperienceDtoMap(
                id = id,
                title = doc.getString("title"),
                department = doc.getString("department"),
                avgRating = doc.getDouble("avgRating"),
                reviewsCount = (doc.getLong("reviewsCount") ?: 0L).toInt(),
                hostVerified = doc.getBoolean("hostVerified"),
                latitude = latitude,
                longitude = longitude,
                hostId = doc.getString("hostId"),
                // hostName can be filled in here if you also join users, or lazily in the VM/UI
                hostName = null,
                skillsToLearn = skillsToLearn,
                skillsToTeach = skillsToTeach
            )
        }

        return items
            .sortedBy { dto -> haversineKm(lat, lng, dto.latitude ?: 0.0, dto.longitude ?: 0.0) }
            .take(topK)
    }

    private fun haversineKm(lat1: Double, lon1: Double, lat2: Double, lon2: Double): Double {
        val R = 6371.0
        val dLat = Math.toRadians(lat2 - lat1)
        val dLon = Math.toRadians(lon2 - lon1)
        val a = kotlin.math.sin(dLat / 2).pow(2.0) +
                kotlin.math.cos(Math.toRadians(lat1)) *
                kotlin.math.cos(Math.toRadians(lat2)) *
                kotlin.math.sin(dLon / 2).pow(2.0)
        val c = 2 * kotlin.math.atan2(kotlin.math.sqrt(a), kotlin.math.sqrt(1 - a))
        return R * c
    }
}
```

**Why the Repository matters**

* **Substitutability:** switch Firestore for REST/Room/Mock without touching UI/VM.
* **Testability:** inject a fake repository for unit/UI tests.
* **Consistency:** centralize mapping and error handling.

### Dependency Injection (Service Locator)

**Goal:** provide app-wide singletons (Firestore and repositories) from one place, and enable **test overrides** without a DI framework.

```kotlin
// core/ServiceLocator.kt (excerpt)
object ServiceLocator {
    val firestore: FirebaseFirestore by lazy { FirebaseFirestore.getInstance() }

    @Volatile private var _overrideRepo: ExperiencesRepository? = null
    @Volatile private var _realRepo: ExperiencesRepository? = null

    val experiencesRepository: ExperiencesRepository
        get() = _overrideRepo ?: synchronized(this) {
            _overrideRepo ?: (_realRepo ?: FirestoreExperiencesRepository(firestore).also {
                _realRepo = it
            })
        }

    // Test hooks
    fun overrideExperiencesRepositoryForTests(fake: ExperiencesRepository) { _overrideRepo = fake }
    fun clearOverrides() { _overrideRepo = null }
    fun resetRealRepository() { _realRepo = null }
}
```
* The `MapFragmentMap` requests an instance through the `ViewModel` factory:

  ```kotlin
  private val viewModelMap: MapViewModelMap by viewModels {
      MapVmFactoryMap(ServiceLocator.experiencesRepository)
  }
  ```

**Why this DI approach works here**

* Extremely small footprint; no external frameworks required.
* Central place to configure Firebase and repositories.
* Enables **swappable** implementations and easier testing.

# 4. Implemented Features
## Flutter
### a.  **Functionality using a phone sensor.**
We implemented an interactive map that displays the user's real-time position. This feature directly utilizes the phone's GPS sensor to acquire the user's current geographical coordinates, using this data to center the map and calculate distances to various experiences, making it a sensor-driven functionality.

### b.  **Functionality that answers Type 2 questions.**
Our application includes a multi-faceted filtering system. This feature answers complex "Type 2" questions by allowing users to simultaneously apply constraints across different attributes like **categories, language, region, and price range. Instead of just finding one thing, the user can construct a detailed query to find experiences that meet a specific combination of criteria.

### c.  **Functionality that is context-aware.**
The app features the ability to sort experiences by Haversine distance. This is a fundamentally context-aware feature because it uses the user's immediate geographical context—their live location—to dynamically reorder the list of experiences. The app is "aware" of where the user is and adapts the presentation of information to be most relevant to their current situation, showing the closest options first.

### d.  **Functionality that is considered a smart feature.**
We developed a personalized "For You" recommendation feed. This is a smart feature because it goes beyond simple sorting by creating a predictive model based on user behavior. It analyzes the user's past interactions—such as liked experiences, frequently viewed categories, and search history—and combines this data with their current context (like time of day and location) to proactively suggest experiences they are most likely to enjoy.

### e.  **Functionality that allows user authentication.**
User access and personalization are secured through an authentication system built with Firebase Authentication. This allows users to create accounts and sign in securely using trusted providers, specifically through their **Google accounts**, ensuring a safe and seamless user experience.

### f.  **Functionality that uses external services.**
The interactive map relies on the Google Maps Platform API as a critical external service. Distinct from authentication, this API integration is essential for fetching map tiles, displaying markers for each experience, and enabling map-based navigation and exploration. This connection to a backend service is fundamental for the feature's core operation.

## Kotlin
1. To fulfill the **sensor**, **smart feature**, and **external services** requirements, we implemented an interactive map that centers on the user’s current location (using the device’s location sensor) and dynamically loads nearby experiences from Firebase Firestore, an external storage service. The feature is “smart” because it requests runtime permissions, obtains the user’s coordinates, ranks experiences by distance (haversine), and updates markers and an info card with real data (title, rating, department, host/verification, skills to learn/teach) as the user pans/zooms, alloqing the user to have a convenient way of browsing through nearby experiences. It integrates external services end-to-end: Firestore for data storage/querying, Google Play Services for location, and OSMDroid/OpenStreetMap tiles for rendering the map.

2. For the authentication functionality, we implemented a convenctional profile system for personalized experiences. The user has to log into  the app, which store's the user's personal information localy to display the content corresponding to his progile. The Log in feature takes advantage of the Firebase Authenticator tools, taking into account that out backend services are also provided by a Firestore Database. This facilitates the handling of information, for both authentication and information services are provided by the same backend entity.

3. For the functionality that answers a Type 2 question, we implemented the main feed feature. With this feature, we are able to answer our Q3: Which local hosts are available in the region a traveler plans to visit during specific dates? Since the experience exploration provided by the main feed can have personalized filters applied to it, we answer this question directly with the experiences displayed to the user after he or she applies a region filter combined with a date-interval filter. In the end, this functionality is essential to make this feature, one of our apps' main features, convenient and useful to use.

# 5. Ethics Video

https://www.canva.com/design/DAG04dFF62s/ZpVsTCh4zCp4UOzHTwwZLw/edit?utm_content=DAG04dFF62s&utm_campaign=designshare&utm_medium=link2&utm_source=sharebutton


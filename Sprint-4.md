# Value Proposition
TravelConnect delivers a fully offline-capable cultural experience platform for Colombia that combines enterprise-grade reliability with AI-powered discovery, enabling users to seamlessly discover, share, and book local cultural experiences regardless of connectivity constraints. 

# Implemented Business Questions

| Code | Business Question | Type | Rationale | By Whom? | Implemented in | Sprint |
|------|-------------------|------|------------|-----------|--------------|--------|
| Q5 | How many travelers have booked this experience in the past week? | Type 2 | This informs the user whether an experience is popular. It helps the traveler decide when and what to book. | Ignacio Chaparro | The app as a feature | Sprint 4|
| Q18 | How many chats were started, as an indicator of engagement with the messaging feature? | Type 3 | This question is a Type 3 (Features Analysis) because it directly measures the adoption and usage of the specific "Messaging" capability. By tracking "number of chats started," you are quantifying user intent and discovery-validating that users not only find the feature but actively choose to initiate communication with hosts as part of their booking journey. This metric serves as a key performance indicator (KPI) for the feature's success, distinguishing between broad user engagement (many unique conversations) and mere volume (a few long chats). | Juan Diego Osorio | Analytics Pipeline | Sprint 4|
| Q19 | Which experiences match the traveler’s past booking patterns and interests the most? | Type 2 | This question enhances the user experience by allowing the app to surface personalized, highly relevant experiences based on the traveler’s own browsing history, interests, and past activity. The result is presented directly to the user as a question to the chatbot where they ask what it would recommend for them and it will choose from the possible based on the user's past bookings | Santiago Arenas | The app as a feature | Sprint 4|
| Q2 | What is the average time on different devices for loading and displaying 10 experiences when the user opens the interactive map? | Type 1 | It is a question regarding app telemetry directly. | Tomás Bedoya C. | Analytics Pipeline | Sprint 4|
| Q17 | What are the most common “skills to learn” in the experiences of the top 5 departments with the highest number of experiences? | Type 4 | This question analyzes aggregated internal data (skills-to-learn tags and experience counts by department) to produce market-demand insights that can be monetized through third parties. Specifically, identifying which skills dominate in the departments with the largest experience supply can be packaged as anonymized market-intelligence reports for external training/education partners, helping them decide what offerings to promote or develop in those regions. Because the primary purpose is generating business value via third-party partnerships rather than directly improving the end-user experience, it fits Type 4. | Andrés Felipe Gómez García | The analytics pipeline | Sprint 4|
|Q3|Which local hosts are available in the region a traveler plans to visit during specific dates?|Type 2|The feature is a quality of life improver for the users, allowing them to filter experiences within a specific time frame. This makes the searching of experiences much easier and convenient, which makes the app more appealing to use as a whole.|Tomás Bedoya C.| The app as a feature | Sprint 2|
|Q7|Which app features (e.g., messaging hosts, filtering by sustainability, calendar booking) are used least often and may need redesign or removal?|Type 3|This question is about evaluating feature usage to help decide if something should be improved or removed, directly relating to feature analysis.|Andrés Felipe Gómez García| The Analytics Pipeline | Sprint 2|
|Q9|How does the host verification feature affect the number of bookings compared to unverified hosts?|Type 3|It’s Type 3 because it measures how a specific feature (verification) influences user behavior (bookings) to inform product or design decisions for example, whether to improve, promote, or modify that feature.|Juan Diego Osorio| The Analytics Pipeline| Sprint 2|
|Q11|Which regions in Colombia show the highest concentration of authentic experience bookings and how could this aggregated data be shared with regional tourism boards?|Type 4| This question is about using geospatial data analysis to identify key market trends and exploring strategic partnerships exclusively with national Colombian entities, such as regional tourism boards.  | Ignacio Chaparro | The Analytics Pipeline | Sprint 2|
|Q12|Which regions in Colombia have the greatest concentrations of experience offers, what are most of these offers typically like, and how could this information be useful to public entities?|Type 4| It’s Type 4 because the value comes from analyzing and sharing aggregated data externally, rather than directly enhancing the app’s internal features, user experience, or technical performance. |Santiago Arenas| The Analytics Pipeline| Sprint 2|
| Q4 | What is the average traveler rating for a host or activity in the last 3 months? | Type 2 | The business question turns user feedback into measurable insight, helping improve recommendation algorithms and highlight top-rated hosts or activities. | Ignacio Chaparro (Flutter) / Tomás Bedoya C. (Kotlin) | The app as a feature | Sprint 3|
| Q15 | What accessibility features does each experience offer (wheelchair access, elevator, etc.)? | Type 2 | This question enhances inclusivity and usability by allowing travelers to identify suitable experiences, improving satisfaction for users with accessibility needs. | Juan Diego Osorio | The app as a feature | Sprint 3|
| Q6 | What languages and payment options does each host support for travelers? | Type 2 | Practical detail that matters for smooth interaction. This improves daily user experience because travelers can filter for hosts they can communicate with and pay easily. | Santiago Arenas | The app as a feature | Sprint 3 |
| Q16 | What is the distribution of devices where our app is installed on? | Type 1 | The business question involves gathering data from internal sources, i.e. app telemetry across the user base devices', that allows the development team to have a better understanding of the average resources the app has to run in an average user's phone. This information can then be used directly by the development team to guide future decision making. | Andrés Felipe Gómez García | The Analytics Pipeline | Sprint 3 |

# Micro Optimization Strategies
## Flutter

### Scenarios

| Scenario Name | Description & Objective | Sequence of Activities (Steps) |
| :--- | :--- | :--- |
| **1. Discover Screen Loading & Scrolling** | **Objective:** To evaluate the initial load time of the feed and scrolling performance (FPS) with heavy image content.<br><br>This tests how the app handles fetching data from Firestore/Cache and rendering multiple `ExperienceCard` widgets with images. | 1. Launch the app (or restart it).<br>2. Navigate to the "Discover" tab.<br>3. Wait for the list of experiences to load (observe load time).<br>4. Scroll down rapidly through the list of experiences.<br>5. Pull to refresh the list to trigger a data reload. |
| **2. Experience Creation & Media Upload** | **Objective:** To analyze memory usage and thread blocking during image selection and form submission.<br><br>This focuses on the `CreateExperienceScreen`, specifically how the app handles image processing and the transition to background uploading. | 1. Navigate to the "Create Experience" screen.<br>2. Fill in the required text fields (Title, Description, Price).<br>3. Tap "Add Photo" and select 3+ high-resolution images from the gallery.<br>4. Tap "Save" to submit the form.<br>5. Observe UI responsiveness during the save operation and navigation back. |
| **3. Search Input Efficiency** | **Objective:** To significantly reduce the CPU workload and UI thread saturation during user interactions with the search bar. By implementing a debounce mechanism, we aim to decouple the rapid keystroke events from the expensive filtering and rebuilding logic. This will ensure that the application only processes the search query once the user has paused typing, thereby smoothing out animations, reducing battery consumption, and eliminating frame drops (jank) during the input phase." |1. Navigate to the "Discover" screen.<br>2. Tap on the "Search experiences..." input field.<br>3. Rapidly type a search term (e.g., "tatacoa") without pausing.<br>4. Wait for the filtered results to update.<br>5. Clear the text and type another term rapidly to trigger another search terms again, observing keyboard responsiveness and list updates.

### Perfomance Evaluation

### **1. Discover Screen Loading & Scrolling**

- **i. CPU rendering analysis**
![Untitled](https://github.com/user-attachments/assets/2816ccd4-b95e-4046-91bd-674179f5fd79)

Key Observations:

Frame Rendering Dominance: The majority of CPU time is spent in the rendering pipeline (drawFrame, PlatformDispatcher_drawFrame, WidgetsBinding.drawFrame)

Deep Call Stacks: The chart shows very deep call hierarchies going through:

BuildOwner.buildScope
BuildScope._flushDirtyElements
Element.rebuild
StatefulElement.performRebuild
ComponentElement.performRebuild
Painting Overhead: Significant time spent in RenderObject._paintWithContext, PaintingContext.repaintCompositedChild, and related painting operations

Microtask Loop Activity: The right side shows _startMicrotaskLoop and _beginFrame repeatedly, suggesting continuous rebuilds

- **iii. Memory management**

![Untitled](https://github.com/user-attachments/assets/e6efbcce-22b6-4ac2-908e-0a4e6d8891a9)
The memory profile shows:

High Baseline Memory: ~128 MB total allocation
Memory Spikes: Three notable pink triangular spikes indicating garbage collection events
Steady Blue Allocations: Continuous small allocations (blue dots) throughout the timeline
Top Memory Consumers:
Experience class: 30 instances, 2.8 KB
GeneratedColumn: 25 instances, 2.0 KB
GeoPoint: 31 instances, 1.0 KB
CachedNetworkImage: 6 instances, 0.8 KB
The console shows: "Building experience list with 15 items"

Based on the memory classes and typical Flutter patterns, here are likely culprits:
```dart
// PROBLEMATIC CODE - in discover_screen.dart
class DiscoverScreen extends StatefulWidget {
  @override
  _DiscoverScreenState createState() => _DiscoverScreenState();
}

class _DiscoverScreenState extends State<DiscoverScreen> {
  @override
  Widget build(BuildContext context) {
    return StreamBuilder<List<Experience>>(
      stream: experienceStream, // Rebuilds on every emission
      builder: (context, snapshot) {
        if (!snapshot.hasData) return CircularProgressIndicator();
        
        // This rebuilds ALL 15 Experience widgets every time
        return ListView.builder(
          itemCount: snapshot.data!.length,
          itemBuilder: (context, index) {
            return ExperienceCard(
              experience: snapshot.data![index],
              // No key! Flutter can't track which widgets changed
            );
          },
        );
      },
    );
  }
}
```

```dart
// PROBLEMATIC CODE - in experience_card.dart
class ExperienceCard extends StatelessWidget {
  final Experience experience;
  
  @override
  Widget build(BuildContext context) {
    return Card(
      child: Column(
        children: [
          // Loading images repeatedly without proper caching
          CachedNetworkImage(
            imageUrl: experience.imageUrl,
            // Missing: cacheKey, memCacheWidth, memCacheHeight
            // Each rebuild fetches/decodes the image again
            fit: BoxFit.cover,
          ),
          // More widgets...
        ],
      ),
    );
  }
}
```

After Optimization:
The Discover screen was suffering from excessive CPU usage and memory consumption due to continuous widget rebuilds, unoptimized image loading, and multiple active Firestore streams. Key optimizations include: 
1. Wrapping each `ExperienceCard` in a `RepaintBoundary` to isolate repaints and prevent cascade rendering, 
2. Adding memory constraints to `CachedNetworkImage` with `memCacheWidth: 600, memCacheHeight: 400` to reduce the 128MB memory baseline, 
3. Replacing `StreamBuilder` with a `StatefulWidget` that fetches booking counts once using `.first` instead of maintaining 15+ continuous Firestore subscriptions (eliminating the microtask loop activity), 
4. Optimizing `ListView.builder` with `addAutomaticKeepAlives: true, cacheExtent: 500.0` to keep rendered items alive and reduce rebuild frequency, 5. Pre-calculating distances once per experience instead of redundantly during sort comparisons (O(n²) → O(n)), 
6. Debouncing connectivity changes with a 500ms timer to prevent rapid rebuilds, 
7. Adding `==` operator and `hashCode` to the `Experience` model to enable proper change detection, and 
8. Caching the lowercase search query to avoid repeated string operations. These changes target the deep `Element.rebuild` cycles and `RenderObject._paintWithContext` spans visible in the flame chart, expected to reduce CPU usage by 40-60%, memory by 20-30%, and achieve smooth 60fps scrolling.

```dart
class ExperienceCard extends StatelessWidget {
  const ExperienceCard({
    super.key,
    required this.experience,
    required this.onTap,
  });

  final Experience experience;
  final VoidCallback onTap;

  @override
  Widget build(BuildContext context) {
    return RepaintBoundary(
      child: Card(
        elevation: 2,
        shape: RoundedRectangleBorder(
          borderRadius: BorderRadius.circular(12),
        ),
        child: InkWell(
          onTap: onTap,
          borderRadius: BorderRadius.circular(12),
          child: Column(
            crossAxisAlignment: CrossAxisAlignment.start,
            children: [
              _buildImageSection(),
              Padding(
                padding: const EdgeInsets.all(16),
                child: Column(
                  crossAxisAlignment: CrossAxisAlignment.start,
                  children: [
                    _buildTitleSection(),
                    const SizedBox(height: 8),
                    _buildLocationSection(),
                    const SizedBox(height: 12),
                    Row(
                      mainAxisAlignment: MainAxisAlignment.spaceBetween,
                      crossAxisAlignment: CrossAxisAlignment.end,
                      children: [
                        CurrencyPrice(
                          priceInCOP: experience.priceCOP,
                          style: AppTypography.titleMedium.copyWith(
                            color: AppColors.forestGreen,
                          ),
                          compact: true,
                        ),
                        _BookingCountBadge(experienceId: experience.id),
                      ],
                    ),
                  ],
                ),
              ),
            ],
          ),
        ),
      ),
    );
  }
}
```

```dart
Widget _buildImageSection() {
  return Container(
    height: 180,
    width: double.infinity,
    decoration: const BoxDecoration(
      borderRadius: BorderRadius.vertical(top: Radius.circular(12)),
    ),
    child: experience.images.isNotEmpty
        ? ClipRRect(
            borderRadius: const BorderRadius.vertical(top: Radius.circular(12)),
            child: CachedNetworkImage(
              imageUrl: experience.images.first,
              fit: BoxFit.cover,
              height: 180,
              width: double.infinity,
              memCacheWidth: 600,
              memCacheHeight: 400,
              maxWidthDiskCache: 600,
              maxHeightDiskCache: 400,
              placeholder: (context, url) => Container(
                color: AppColors.peach.withOpacity(0.3),
                child: const Center(
                  child: CircularProgressIndicator(),
                ),
              ),
              errorWidget: (context, url, error) => Container(
                color: AppColors.peach.withOpacity(0.3),
                child: const Center(
                  child: Icon(Icons.error),
                ),
              ),
            ),
          )
        : Container(
            decoration: BoxDecoration(
              color: AppColors.peach.withOpacity(0.3),
              borderRadius: const BorderRadius.vertical(top: Radius.circular(12)),
            ),
            child: const Center(
              child: Icon(Icons.photo_camera_outlined, size: 32),
            ),
          ),
  );
}
```
<img width="1307" height="892" alt="image" src="https://github.com/user-attachments/assets/3f44990e-2a71-4a0e-924f-30dbbdcaa6e4" />

<img width="1307" height="892" alt="image" src="https://github.com/user-attachments/assets/836a64ca-e483-411e-ba21-2582b591a24e" />





### **2. Experience Creation & Media Upload**

Currently, the application handles multiple image uploads in a strictly sequential manner. As seen in the `_uploadLocalImages` method within `experience_service.dart`, the code iterates through the list of image paths using a standard for loop. Crucially, the await keyword inside the loop forces the application to pause and wait for each individual image to completely finish uploading and retrieving its download URL before it even begins processing the next one. This creates a "waterfall" effect where the total wait time is the sum of all individual upload times. For a user uploading 5 photos, if each takes 2 seconds, they are forced to wait 10 seconds, which degrades the user experience.

```dart
Future<List<String>> _uploadLocalImages(List<String> localPaths) async {
    // ...rest of the code

    for (final localPath in localPaths) {
      try {
        final file = File(localPath);
        if (!await file.exists()) {
          print('⚠️ Local image not found: $localPath');
          continue;
        }

        final String uid = user.uid;
        final String timestamp = DateTime.now().millisecondsSinceEpoch.toString();
        final String extension = localPath.split('.').last;
        final String fileName = 'photo_$timestamp.$extension';

        final bytes = await file.readAsBytes();
        final ref = storage.ref().child('experiences/$uid/$fileName');
        final uploadTask = await ref.putData(
          bytes,
          SettableMetadata(contentType: 'image/jpeg'),
        );
        final String downloadUrl = await uploadTask.ref.getDownloadURL();
        downloadUrls.add(downloadUrl);
        print('✓ Uploaded: $fileName');
      } catch (e) {
        print('❌ Failed to upload image $localPath: $e');
        // Continue with next image
      }
    }

    return downloadUrls;
  }
```
To resolve this bottleneck, we will implement Parallel Execution using `Future.wait`. Instead of awaiting each upload operation sequentially inside a loop, we can transform the list of file paths into a list of "Futures"—independent asynchronous tasks that start executing immediately. We then use the `Future.wait()` method to monitor all these tasks simultaneously.

- **i. CPU Usage & Call Stack**

<img width="1307" height="892" alt="image" src="https://github.com/user-attachments/assets/01dbd666-592f-4e3b-818b-667ddbdf0045" />

The CPU Flame Chart provides a detailed breakdown of the call stack depth and execution duration on the main thread. The width of each bar corresponds to the time a specific function takes to execute. This chart is critical for diagnosing why the frames are being dropped. The wide, dominant bars in the chart likely correspond to the image compression algorithms and the logic handling the sequential uploads. Even if network requests are asynchronous, the orchestration of a sequential loop (waiting for one to finish before starting the next) and the processing of large image data can introduce significant CPU overhead. This confirms that the bottleneck is not just network latency, but the inefficient, serial execution of resource-intensive tasks which prevents the CPU from yielding back to the UI loop frequently enough.

- **ii. Frame Rendering & Jank**

<img width="1919" height="918" alt="image" src="https://github.com/user-attachments/assets/03eafb4e-eb73-4b83-b96b-9fe6f10a2dcf" />

This timeline visualizes the performance of the UI (Dart) and Raster (GPU) threads for each frame rendered. The vertical bars represent the time taken to build and draw a single frame; bars crossing the horizontal threshold indicate frames that took longer than 16ms to render, resulting in visible "jank" or stuttering. In the context of creating an experience, the significant spikes observed align with the user tapping "Save". These dropped frames are a direct consequence of the main thread being overwhelmed. The primary causes are the sequential photo upload process, which keeps the application busy managing one network request after another, and the overhead associated with compressing high-resolution images. When these heavy operations compete for resources on the main thread, the UI cannot update smoothly, leading to a frozen or unresponsive interface.

### **3. Search Input Efficiency**
Code Location: lib/features/explore/discover_screen.dart
```dart
Widget _buildSearchSection() {
    return Container(
      color: AppColors.white,
      padding: const EdgeInsets.all(16),
      child: Column(
        children: [
          // Search field
          TextFormField(
            controller: _searchController,
            decoration: InputDecoration(
              hintText: 'Search experiences...',
              prefixIcon: const Icon(Icons.search),
              suffixIcon: _viewModel.searchQuery.isNotEmpty
                  ? IconButton(
                      icon: const Icon(Icons.clear),
                      onPressed: () {
                        _searchController.clear();
                        _viewModel.clearSearch();
                      },
                    )
                  : null,
              border: OutlineInputBorder(
                borderRadius: BorderRadius.circular(12),
                borderSide: const BorderSide(color: AppColors.divider),
              ),
              enabledBorder: OutlineInputBorder(
                borderRadius: BorderRadius.circular(12),
                borderSide: const BorderSide(color: AppColors.divider),
              ),
              focusedBorder: OutlineInputBorder(
                borderRadius: BorderRadius.circular(12),
                borderSide:
                    const BorderSide(color: AppColors.forestGreen, width: 2),
              ),
            ),
            onChanged: (value) => _viewModel.updateSearchQuery(value),
          ),
```
Currently, our search implementation listens to the onChanged callback of the TextFormField. This triggers the _viewModel.updateSearchQuery(value) method immediately upon every single keystroke. When a user types a word, the application instantly attempts to filter the entire list of experiences and calls notifyListeners(). This forces the DiscoverScreen widget tree to perform a full rebuild for every character entered, regardless of how fast the user is typing.

To optimize this we will implement a Timer within the _DiscoverScreenState. This timer will act as a delay mechanism (debounce) inside the onChanged callback of the search field. Instead of immediately executing the search logic on every keystroke, we will reset the timer each time a character is typed. The expensive search filter and UI update will only be triggered if the timer completes its countdown (e.g., 500ms) without interruption, effectively grouping multiple keystrokes into a single processing event.


- **i. CPU Usage & Call Stack**

<img width="1364" height="566" alt="image" src="https://github.com/user-attachments/assets/da8bb237-237d-4be6-8617-87d8ebcc4c8a" />

Looking at our first CPU Flame Chart, we can clearly observe the performance impact of this implementation. The graph shows a 'wall of blue'—a dense, unbroken block of CPU activity—spanning the entire 1.2 seconds of the typing session.
What stands out are the repetitive 'mountain' shapes appearing at intervals (e.g., at 432ms and 576ms). Each of these spikes represents a complete _drawFrame cycle: rebuilding widgets, calculating layout, and painting pixels. Because there is no debounce logic, the main thread is completely saturated. It never gets a chance to idle, as it is forced to process a new search filter and UI rebuild for every single letter we typed. This saturation explains why the typing animation can feel jittery on lower-end devices; the CPU is simply too busy processing unnecessary updates.

- **ii. Frame Rendering & Jank**

<img width="1361" height="592" alt="image" src="https://github.com/user-attachments/assets/e4606241-3ecb-4b55-b5dc-2a61c9d462bd" />

Our second graph, the Timeline Events view, confirms the findings from the flame chart but highlights the impact on frame rendering. In the top 'Flutter frames' bar, we see numerous red bars. These indicate 'Jank' or slow frames that took longer than 16ms to render (dropping below 60 FPS).
Specifically, looking at the event track for 1.ui (the UI thread), we see a chaotic pattern of Animator::BeginFrame and BUILD events packed tightly together. The LAYOUT (root) and BUILD blocks are being triggered repeatedly in rapid succession. Instead of a smooth, rhythmic heartbeat of frames, we see a frantic attempt by the engine to keep up with the input. This confirms that our current code is doing approximately 6 to 8 times the necessary work for a single search query, wasting battery and processing power.
### Micro-Optimization Impementations

### **1. Discover Screen Loading & Scrolling**

### **2. Experience Creation & Media Upload**

After analyzing the profiling data and identifying the sequential upload loop as a primary bottleneck, we decided to implement a parallel image uploading strategy. This is the result of the micro-optimization:

```dart
Future<List<String>> _uploadLocalImages(List<String> localPaths) async {
    //...rest of the code

    final uploadFutures = localPaths.asMap().entries.map((entry) async {
      final index = entry.key;
      final localPath = entry.value;
      try {
        final file = File(localPath);
        if (!await file.exists()) {
          print('⚠️ Local image not found: $localPath');
          return null;
        }

        final String uid = user.uid;
        final String timestamp =
            DateTime.now().millisecondsSinceEpoch.toString();
        final String extension = localPath.split('.').last;
        // Add index to ensure uniqueness even if timestamp is identical
        final String fileName = 'photo_${timestamp}_$index.$extension';

        final bytes = await file.readAsBytes();
        final ref = storage.ref().child('experiences/$uid/$fileName');
        final uploadTask = await ref.putData(
          bytes,
          SettableMetadata(contentType: 'image/jpeg'),
        );
        final String downloadUrl = await uploadTask.ref.getDownloadURL();
        print('✓ Uploaded: $fileName');
        return downloadUrl;
      } catch (e) {
        print('❌ Failed to upload image $localPath: $e');
        return null;
      }
    });

    final results = await Future.wait(uploadFutures);
    return results.whereType<String>().toList();
  }
```
The optimized version of `_uploadLocalImages` fundamentally changes the execution model from sequential to parallel. By leveraging Dart's `Future.wait`, the application now initiates all image upload tasks simultaneously. This is achieved by mapping the list of file paths to a list of asynchronous Future objects, each representing an independent upload operation.

The code also introduces a naming convention `(photo_${timestamp}_$index.$extension)` to prevent filename collisions that could occur when multiple files are processed at the exact same millisecond.

### **3. Search Input Efficiency**
```dart
// ... inside _DiscoverScreenState ...
Timer? _debounce;
...
// ... inside _buildSearchSection ...
TextFormField(
            controller: _searchController,
            decoration: InputDecoration(
              hintText: 'Search experiences...',
              prefixIcon: const Icon(Icons.search),
              suffixIcon: _viewModel.searchQuery.isNotEmpty
                  ? IconButton(
                      icon: const Icon(Icons.clear),
                      onPressed: () {
                        _searchController.clear();
                        _viewModel.clearSearch();
                      },
                    )
                  : null,
              border: OutlineInputBorder(
                borderRadius: BorderRadius.circular(12),
                borderSide: const BorderSide(color: AppColors.divider),
              ),
              enabledBorder: OutlineInputBorder(
                borderRadius: BorderRadius.circular(12),
                borderSide: const BorderSide(color: AppColors.divider),
              ),
              focusedBorder: OutlineInputBorder(
                borderRadius: BorderRadius.circular(12),
                borderSide:
                    const BorderSide(color: AppColors.forestGreen, width: 2),
              ),
            ),
            onChanged: (value) {
              if (_debounce?.isActive ?? false) _debounce!.cancel();
              _debounce = Timer(const Duration(milliseconds: 500), () {
                _viewModel.updateSearchQuery(value);
              });
            },
          ),
```
We have introduced a Timer mechanism to the onChanged callback. Now, instead of immediately triggering the search logic, every keystroke cancels any pending timer and starts a new 500ms countdown. The resource-intensive _viewModel.updateSearchQuery(value) method is only executed once the user stops typing for half a second. This effectively batches the entire rapid typing sequence into a single processing event

- **i. CPU Usage & Call Stack**

<img width="1365" height="597" alt="image" src="https://github.com/user-attachments/assets/b5c4bf21-38ed-434f-97a0-0c303fdd19be" />

Comparing this new CPU Flame Chart to our previous baseline, the difference is dramatic. The 'wall of blue'—that solid block of continuous CPU activity—is completely gone.
Instead, we see large, empty gaps on the timeline. These gaps represent the CPU idling efficiently while the user is typing, waiting for the debounce timer. There is no dense forest of _drawFrame calls during the typing phase. We only see significant activity (the blue blocks) appearing after the typing has ceased, when the timer fires. This proves that we have successfully offloaded the CPU, reducing the workload by approximately 80-90% during the interaction.

- **ii. Frame Rendering & Jank**

<img width="1365" height="605" alt="image" src="https://github.com/user-attachments/assets/0998842d-2234-4f88-a120-5a6fe85361f9" />

The second graph, the Timeline Events view, confirms the smoother frame rendering. In the top 'Flutter frames' bar, the red 'Jank' bars have largely disappeared during the interaction period.
Looking at the 1.ui track, instead of the chaotic, overlapping BUILD events we saw before, we now see a clean, singular event sequence. The Animator::BeginFrame, BUILD, and PAINT cycle occurs only once at the end of the interaction (around the 12.3-second mark in the timeline). The GPU rasterizer thread (1.raster) also shows a corresponding single workload rather than a frantic series of draws. This clean timeline indicates that the app is maintaining a stable 60 FPS (or higher), providing a much smoother and more responsive user experience.

## Kotlin

# Functionalities

## Flutter

| Feature | Eventual Connectivity | Local Storage | Multi-threading | Caching | Sprint |
|---------|----------------------|---------------|-----------------|---------|---------|
| User Authentication | ✅ | ✅ | ❌ | ✅ | 2 |
| Experience Discovery | ✅ | ✅ | ❌ | ✅ (3-tier) | 2 |
| Interactive Map | ✅ | ✅ | ❌ | ✅ | 2 |
| Create Experiences | ✅ | ✅ | ✅ (image compression) | ✅ |3|
| Detailed Experience Views | ✅ | ✅ | ❌ | ✅ |3|
| User Profiles | ✅ | ✅ | ✅ (image compression) | ✅ |3|
| Profile Picture Upload | ✅ | ✅ | ✅ (isolates) | ✅ |4|
| Photo Galleries | ✅ | ✅ | ✅ (compression) | ✅ |4|
| Offline-First Architecture | ✅ | ✅ | ✅ (background sync) | ✅ (3-tier) |3|
| Smart Data Sync | ✅ | ✅ | ✅ (background) | ✅ |3|
| Multi-Currency Support | ✅ | ✅ | ❌ | ✅ |3|
| Local Media Storage | ✅ | ✅ | ✅ (compression) | ✅ | 3|
| Messaging |  ✅ | ✅ (created table Messages)| ✅ (Future (async) and Stream) | ✅ | 4|
| Chatbot | ✅ | ❌ |✅| ❌ | 2|
| Bookings | ✅ | ❌ |✅ (Future (async) and Stream) | ✅ | 4|


### Technical Implementation Details

#### Eventual Connectivity
Implemented through a pending operations queue that syncs when connectivity is restored. The app monitors connectivity changes and automatically syncs queued operations.

#### Local Storage
Uses SQLite via Drift ORM with two main tables: `Experiences` and `Users`. The database includes sync flags (`isDirty`, `lastSyncedAt`) for offline-first functionality .

#### Multi-threading
Image processing uses isolates for compression to prevent UI blocking. Profile picture service also uses multi-threaded compression.

#### Caching
Three-tier caching strategy: Firebase Cache (in-memory) → Local SQLite → Firebase Server. This ensures fast responses and offline functionality.


## Kotlin

### Scenarios

| Scenario Name | Description & Objective | Sequence of Activities (Steps) |
| :--- | :--- | :--- |
| **1. Go from Home View to another view** | **Objective:** To evaluate how much memory the change of view uses and holds, and see if it can be reduced. | 1. The user is in a loaded Home View 2. The user navigates to the Create Experience view. |

### 1. Go from Home View to another View

This micro-optimiozation involved the removal of useless code. A button to navigate from the homeview to the mapview was removed, as it was deemed redundant with the navigation bar.

Two pieces of code were removed:

```dart
// app/src/main/res/layout/fragment_home.xml

<Space
                android:layout_width="12dp"
                android:layout_height="1dp"/>

            <com.google.android.material.button.MaterialButton
                android:id="@+id/btn_map_view"
                style="@style/Widget.Material3.Button.OutlinedButton"
                android:layout_width="0dp"
                android:layout_height="44dp"
                android:layout_weight="1"
                android:text="Map View"
                android:textAllCaps="false"
                android:textColor="@color/foreground"
                app:icon="@drawable/ic_map_24"
                app:iconPadding="8dp"
                app:iconTint="@color/muted_foreground"
                app:strokeColor="@color/ash_gray"
                app:strokeWidth="1dp"
                app:backgroundTint="@android:color/white"/>

```
```dart
// app/src/main/java/com/example/kotlinview/ui/home/HomeFragment.kt

binding.btnMapView.setOnClickListener {
            Toast.makeText(requireContext(), "Map View (TODO)", Toast.LENGTH_SHORT).show()
        }

```

This resulted in a reduced increase of memory usage when changing views.

* Before change:
<img width="921" height="518" alt="image" src="https://github.com/user-attachments/assets/ff47d520-9363-4bfb-83c8-67a73b60aca6" />
<img width="921" height="518" alt="image" src="https://github.com/user-attachments/assets/6ad9e8c7-bdf4-48f0-b981-e2ed6d6f4ddd" />


* After change:
<img width="921" height="518" alt="image" src="https://github.com/user-attachments/assets/36c1f430-88a5-4736-b1aa-c9b05902e47e" />
<img width="921" height="518" alt="image" src="https://github.com/user-attachments/assets/859e73ab-7b80-460e-b10f-5288650e26f8" />

It can be seen that, before the code removal, there was an increase of 5MB in memory usage that persisted even after the change process was over. After the removal of code, the permanent inrease after the change was of 1.4MB

Additionally, the function was added to the HomeFragment.kt to break references and allow the GC collector to clean it up when it sees fit.

```dart
override fun onDestroyView() {
        super.onDestroyView()
        binding.rvExperiences.adapter = null
        _binding = null
    }
```

### Features present in the App
|Feature|Sprint it was implemented on|
|-------|----------------------------|
| Login | Sprint 2 and 3 |
| Create new account |Sprint 4|
|Home Page (Experience exploration feed)| Sprint 2 and 3 |
|Interactive Map that Shows Nearest Experiences|Sprint 2 and 3|
|Book Experience|Sprint 4|
|Update User Profile Information|Sprint 4|

### Implementation of New Views
|View|Implemendet by|
|-------|----------------------------|
| Book Experience | Tomás Bedoya C. |
| Create new account |Sprint 4|

### Technical Implementation Details

#### Eventual Connectivity
##### Book Experience

**Book Experience:** The EC strategy handles cases in which connectivity is unavailable when trying to confirm a filled-out booking. A connection error, a server failure or a timeout are detected in the confirmBooking() function in app/src/main/java/com/example/kotlinview/ui/booking/BookExperienceViewModel.kt; the exceptions are handled by the same coroutine that tries to send the data to Firestore (see Multi-threading for details).

If an exception is found, it is translated to a network error in the fallbacks of the createBooking() function in app/src/main/java/com/example/kotlinview/data/experiences/FirestoreExperiencesRepository.kt

```dart
override suspend fun createBooking(
       
//contents of the function...

            }
        } catch (e: FirebaseNetworkException) {
            BookingResult.Failure(BookingError.NETWORK)
        } catch (e: IOException) {
            BookingResult.Failure(BookingError.NETWORK)
        } catch (e: TimeoutCancellationException) {
            // 🔌 Si Firestore se queda colgado por no tener red, entramos aquí
            BookingResult.Failure(BookingError.NETWORK)
        } catch (e: Exception) {
            BookingResult.Failure(BookingError.UNKNOWN)
        }
    }
```

Then, in app/src/main/java/com/example/kotlinview/data/experiences/BookingRetryManager.kt, the enqueuePending() function writes the pending booking as a JSON and stores it in a simple cache implemented as a queue of JSONs in shared preferences. This is done by a coroutine, which can be viewed in detail ahead.

A message is then shown to the user communicating them that their booking couldn't be sent due to a connection error, but that it will be sent as soon as connection is reestablished. To do this, it retries sending the cached booking every 30 seconds (app/src/main/java/com/example/kotlinview/data/experiences/BookingRetryManager.kt):

```dart
 private fun startRetryLoop() {
        scope.launch {
            while (true) {
                try {
                    trySendPendingBookings()
                } catch (e: Exception) {
                    Log.e("BookingRetryManager", "Error in retry loop", e)
                }
                delay(30_000L) // 30 segundos
            }
        }
    }

    private suspend fun trySendPendingBookings() {
        val prefs = appContext.getSharedPreferences(PREFS_NAME, Context.MODE_PRIVATE)
        val current = prefs.getString(KEY_PENDING, "[]") ?: "[]"
        val array = JSONArray(current)

        if (array.length() == 0) return

        val remaining = JSONArray()
        Log.d("BookingRetryManager", "Found ${array.length()} pending bookings")

        for (i in 0 until array.length()) {
            val obj = array.getJSONObject(i)
            val pending = PendingBooking(
                experienceId = obj.getString("experienceId"),
                travelerEmail = obj.getString("travelerEmail"),
                startAtMs = obj.getLong("startAtMs"),
                endAtMs = obj.getLong("endAtMs"),
                peopleCount = obj.getInt("peopleCount"),
                amountCOP = obj.getLong("amountCOP")
            )

            val result = repo.createBooking(
                experienceId = pending.experienceId,
                travelerEmail = pending.travelerEmail,
                startAtMs = pending.startAtMs,
                endAtMs = pending.endAtMs,
                peopleCount = pending.peopleCount,
                amountCOP = pending.amountCOP
            )

            when (result) {
                is BookingResult.Success -> {
                    // Se envió correctamente: no lo agregamos a 'remaining'
                    Log.d("BookingRetryManager", "Pending booking sent successfully: $pending")
                }
                is BookingResult.Failure -> {
                    Log.d("BookingRetryManager", "Failed to send pending booking: reason=${result.reason}")
                    if (result.reason == BookingError.NETWORK) {
                        // Sigue fallando por red → lo dejamos pendiente
                        remaining.put(obj)
                    } else {
                        // Error lógico → se descarta silenciosamente
                    }
                }
            }
        }

        prefs.edit().putString(KEY_PENDING, remaining.toString()).apply()
        Log.d("BookingRetryManager", "Remaining pending bookings: ${remaining.length()}")
    }
```

This repeats until it succeeds in sending the booking to the server.

The process can be described as the following quality scenario:

| Scenario Name | Loss of connection while booking an experience |  
|---------------|---------------------------------|  
| Quality attributes |Eventual connectivity, resilience|  
| App status and context | A user, while the app is running correctly, is trying to book an experience.|  
| Changes in context |Internet connection is lost while the user is filling-out the required fields|  
| Systemic reaction |The app tries to send the booking to Firestore. It either finds that there's no connection, recieves an error from the database, or timeouts after 8 seconds. In any case, it falls back to caching the booking locally and notifying the user that the booking couldn't be sent due to a problem, but will be sent as soon as it can. The app will aim to send the booking every 30 seconds until it manages to.|  


##### Update User Profile

**Update User Profile:** The eventual connectivity (EC) strategy covers two moments: **(1)** reading the profile when offline, and **(2)** editing/saving profile changes while offline (or when the network fails mid-save). The implementation is **local-first**: the Profile screen renders from locally persisted state, and **pending edits** are queued locally and later synchronized automatically when connectivity is restored.

---

###### 1) Offline-safe reads (local-first rendering)

The profile UI reads from a local **Preferences DataStore** (“`profile_store`”) via `ProfileStore` (implemented in `ProfileDataStore.kt`). The repository exposes a `profileFlow` that maps the locally stored profile into the UI model, including whether there is pending work to sync.

File: `app/src/main/java/com/example/kotlinview/data/profile/FirebaseProfileRepository.kt`

```kotlin
override val profileFlow: Flow<LocalProfile?> =
    store.stateFlow().map { st ->
        val c = st.cached ?: return@map null
        LocalProfile(
            name = c.name,
            email = c.email,
            createdAtMs = c.createdAtMs,
            about = c.about,
            languages = c.languages,
            avgHostRating = c.avgHostRating,
            photoCachePath = c.photoCachePath,
            photoUrlRemote = c.photoUrlRemote,
            pendingPhotoPath = st.pendingPhotoPath,
            hasPendingSync = st.hasPendingSync
        )
    }
````

A profile is considered "pending sync" if there is either a pending patch (name/about/languages) or a pending photo:

File: `app/src/main/java/com/example/kotlinview/data/local/datastore/ProfileDataStore.kt`

```kotlin
data class ProfileLocalState(
    val cached: CachedProfile? = null,
    val pendingPatch: PendingPatch = PendingPatch(),
    val pendingPhotoPath: String? = null
) {
    val hasPendingSync: Boolean = !pendingPatch.isEmpty() || !pendingPhotoPath.isNullOrBlank()
}
```

In the ViewModel, the UI state uses `hasPendingSync` to decide whether to show the "Pending sync" indicator:

File: `app/src/main/java/com/example/kotlinview/ui/profile/ProfileViewModel.kt`

```kotlin
val pendingSync = p?.hasPendingSync == true
pendingSync = pendingSync
```

---

###### 2) Offline edits: optimistic local update + conditional remote write vs queued sync

When a user saves edits (name/about/languages), the repository first applies an **optimistic update** locally so the UI instantly displays the new data (even offline). Then it chooses between a direct remote write vs the pending queue:

* **If online and there is no pending work:** it attempts to update Firestore directly.
* **If offline, or there is already pending work, or the remote update fails:** it persists a **pending patch** in DataStore and enqueues a WorkManager sync that will run as soon as the device has connectivity.

File: `app/src/main/java/com/example/kotlinview/data/profile/FirebaseProfileRepository.kt`

```kotlin
override suspend fun saveEdits(name: String, about: String, languages: List<String>) {
    val email = auth.currentUser?.email ?: return

    // 1) Optimistic local update (always)
    store.updateCachedFields(
        docIdEmail = email,
        name = name,
        about = about,
        languages = languages
    )

    val st = store.readState()
    val online = com.example.kotlinview.core.NetworkUtil.isOnline(appContext)
    val alreadyPending = st.hasPendingSync

    // 2) Try direct remote write only when online and there is no pending work
    val remoteOk = if (online && !alreadyPending) {
        runCatching {
            db.collection("users").document(email)
                .update(mapOf(
                    "name" to name,
                    "about" to about,
                    "languages" to languages
                ))
                .await()
        }.isSuccess
    } else {
        false
    }

    // 3) Offline OR already pending OR remote failed -> persist pending patch and enqueue worker
    if (!remoteOk) {
        store.mergePendingPatch(
            com.example.kotlinview.data.local.datastore.PendingPatch(
                name = name,
                about = about,
                languages = languages
            )
        )
        enqueueSync()
    }
}
```

**UI behavior:** since the local cache is updated immediately, the profile shows the **new** data right away. If the device is offline (or the remote update failed), the UI indicates that changes are pending synchronization.

---

###### 3) Automatic retry when connectivity returns (WorkManager + network constraint)

Queued work is executed using `WorkManager` with a **network connectivity constraint**, so it runs automatically when the device regains connection (even if the app was closed and reopened).

File: `app/src/main/java/com/example/kotlinview/data/profile/FirebaseProfileRepository.kt`

```kotlin
private fun enqueueSync() {
    val req = OneTimeWorkRequestBuilder<ProfileSyncWorker>()
        .setConstraints(
            Constraints.Builder()
                .setRequiredNetworkType(NetworkType.CONNECTED)
                .build()
        )
        .build()

    WorkManager.getInstance(appContext)
        .enqueueUniqueWork("profile_sync", ExistingWorkPolicy.KEEP, req)
}
```

The worker delegates the sync logic to the repository:

File: `app/src/main/java/com/example/kotlinview/data/profile/sync/ProfileSyncWorker.kt`

```kotlin
class ProfileSyncWorker(
    appContext: Context,
    params: WorkerParameters
) : CoroutineWorker(appContext, params) {

    override suspend fun doWork(): Result {
        return try {
            val repo = ServiceLocator.provideProfileRepository(applicationContext)
            repo.syncPendingNow()
            Result.success()
        } catch (_: Exception) {
            Result.retry()
        }
    }
}
```

This guarantees eventual delivery: pending edits are retried automatically until they succeed.

---

###### 4) Refresh while online (keeps pending changes consistent)

When the user opens the profile while online, the app refreshes from Firestore and updates the local cache. If the server state matches what was pending locally, the app clears the pending marker (so the UI stops showing "Pending sync").

File: `app/src/main/java/com/example/kotlinview/data/profile/FirebaseProfileRepository.kt` (inside `refreshFromRemote()`)

```kotlin
val matches =
    (pending.name == null || pending.name == remoteName) &&
        (pending.about == null || pending.about == remoteAbout) &&
        (pending.languages == null || pending.languages!!.toSet() == remoteLanguages.toSet())

if (matches) {
    store.clearPendingPatch()
}
```

---

###### Quality scenario

| Scenario Name          | Loss of connection while updating profile                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                |
| ---------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Quality attributes     | Eventual connectivity, resilience                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        |
| App status and context | A logged-in user is editing profile fields (name/about/languages and/or profile photo).                                                                                                                                                                                                                                                                                                                                                                                                                                                                  |
| Changes in context     | Internet connection is lost (or unstable) when the user taps Save.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |
| Systemic reaction      | The app writes the new profile values to local storage immediately (optimistic local update) so the new values are rendered instantly. If online and there is no pending work, it attempts a direct Firestore update; otherwise it persists the changes as pending in DataStore and schedules a WorkManager job constrained to `NetworkType.CONNECTED`. When connectivity is restored, WorkManager runs `ProfileSyncWorker`, which calls `syncPendingNow()` to push pending changes to Firestore and clears pending state once synchronization succeeds. |

#### Local Storage

##### Update User Profile

**Update User Profile:** Local storage is used to (1) keep an offline-readable snapshot of the profile fields displayed in the Profile view, and (2) guarantee that edits (including profile picture changes) survive connectivity changes and app restarts until they can be synced.

---

###### 1) Persistent offline snapshot for Profile UI (DataStore)

The displayed profile fields are persisted in a Preferences **DataStore** (`profile_store`) via `ProfileStore` (implemented in `ProfileDataStore.kt`), so the Profile screen can render even when there is no internet connection.

File: `app/src/main/java/com/example/kotlinview/data/local/datastore/ProfileDataStore.kt`

```kotlin
private val Context.profileDataStore by preferencesDataStore(name = "profile_store")

data class CachedProfile(
    val docIdEmail: String,
    val name: String,
    val email: String,
    val createdAtMs: Long,
    val about: String,
    val languages: List<String>,
    val avgHostRating: Double,
    val photoUrlRemote: String,
    val photoCachePath: String
)

data class ProfileLocalState(
    val cached: CachedProfile? = null,
    val pendingPatch: PendingPatch = PendingPatch(),
    val pendingPhotoPath: String? = null
) {
    val hasPendingSync: Boolean = !pendingPatch.isEmpty() || !pendingPhotoPath.isNullOrBlank()
}
````

This local snapshot is updated whenever the app refreshes from Firestore (it merges remote state with any local pending edits, then writes the result to the cache):

File: `app/src/main/java/com/example/kotlinview/data/profile/FirebaseProfileRepository.kt`

```kotlin
store.writeCachedProfile(
    CachedProfile(
        docIdEmail = email,
        name = nameToSave,
        email = remoteEmail,
        createdAtMs = createdAtMs,
        about = aboutToSave,
        languages = langsToSave,
        avgHostRating = remoteAvg,
        photoUrlRemote = remotePhotoUrl,
        photoCachePath = cachePath
    )
)
```

---

###### 2) Pending edits persist locally (survive app restarts)

When the user saves while offline (or when a remote update fails / there is already pending work), edits are stored locally as a **pending patch** in DataStore, so they are not lost if the app is closed.

File: `app/src/main/java/com/example/kotlinview/data/local/datastore/ProfileDataStore.kt`

```kotlin
data class PendingPatch(
    val name: String? = null,
    val about: String? = null,
    val languages: List<String>? = null
) {
    fun isEmpty(): Boolean = name == null && about == null && languages == null
}

suspend fun mergePendingPatch(newPatch: PendingPatch) {
    val current = readState().pendingPatch
    val merged = PendingPatch(
        name = newPatch.name ?: current.name,
        about = newPatch.about ?: current.about,
        languages = newPatch.languages ?: current.languages
    )
    ctx.profileDataStore.edit { p ->
        p[K.PENDING_PATCH_JSON] = encodePendingPatch(merged)
    }
}
```

The repository also performs an **optimistic local update** (so the UI updates immediately), then persists a pending patch if sync must be deferred:

File: `app/src/main/java/com/example/kotlinview/data/profile/FirebaseProfileRepository.kt`

```kotlin
// Optimistic local update (always)
store.updateCachedFields(
    docIdEmail = email,
    name = name,
    about = about,
    languages = languages
)

// Offline OR already pending OR remote failed -> persist pending patch
store.mergePendingPatch(
    PendingPatch(
        name = name,
        about = about,
        languages = languages
    )
)
```

---

###### 3) Offline profile picture guarantee (file-based local storage)

To guarantee the avatar displays offline, the feature stores the profile picture as real files under **internal app storage** (`filesDir`), not cache. Two files are maintained per user:

* `cached.jpg`: last successfully synced profile picture (stable offline display)
* `pending.jpg`: newly selected picture waiting to be uploaded (offline edits)

File: `app/src/main/java/com/example/kotlinview/data/profile/FirebaseProfileRepository.kt`

```kotlin
private fun cachePhotoFile(email: String): File {
    val dir = File(appContext.filesDir, "profile_pic/$email")
    dir.mkdirs()
    return File(dir, "cached.jpg")
}

private fun pendingPhotoFile(email: String): File {
    val dir = File(appContext.filesDir, "profile_pic/$email")
    dir.mkdirs()
    return File(dir, "pending.jpg")
}
```

When the user picks a new photo, the selected URI is copied into `pending.jpg` and the pending path is persisted in DataStore so it survives restarts:

File: `app/src/main/java/com/example/kotlinview/data/profile/FirebaseProfileRepository.kt`

```kotlin
val pendingFile = pendingPhotoFile(email)
copyUriToFile(appContext, contentUri, pendingFile)

// Save pending photo path so UI can show it immediately (offline-safe)
store.setPendingPhotoPath(pendingFile.absolutePath)
```

When sync succeeds, the feature promotes `pending.jpg` to `cached.jpg` and persists the cached path. It also clears the pending photo marker.

File: `app/src/main/java/com/example/kotlinview/data/profile/FirebaseProfileRepository.kt`

```kotlin
val cacheFile = cachePhotoFile(email)
src.copyTo(cacheFile, overwrite = true)
store.updateCachedFields(photoUrlRemote = downloadUrl, photoCachePath = cacheFile.absolutePath)

store.clearPendingPhotoPath()
```

---

###### 4) UI reads from local storage first (pending → cached → placeholder)

The Profile UI loads the avatar from local file paths (pending first, then cached) and only falls back to a drawable placeholder if no local file exists:

File: `app/src/main/java/com/example/kotlinview/ui/profile/ProfileFragment.kt`

```kotlin
val pendingPath = p.pendingPhotoPath
val cachedPath = p.photoCachePath

when {
    !pendingPath.isNullOrBlank() -> binding.avatar.load(File(pendingPath)) { crossfade(true) }
    cachedPath.isNotBlank() && File(cachedPath).exists() -> binding.avatar.load(File(cachedPath)) { crossfade(true) }
    else -> binding.avatar.setImageResource(R.drawable.ic_avatar_placeholder)
}
```

This ensures:

* Offline edits show immediately (from `pending.jpg`)
* Normal offline viewing shows the last synced avatar (from `cached.jpg`)
* A placeholder is always available if nothing has been cached yet

---

###### Quality scenario

| Scenario Name          | Offline profile data + photo survive app restart                                                                                                                                                                                                                                                                                                                 |
| ---------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Quality attributes     | Local storage, resilience, offline usability                                                                                                                                                                                                                                                                                                                     |
| App status and context | A user previously opened Profile with connectivity, then later edits Profile while offline (including changing the photo).                                                                                                                                                                                                                                       |
| Changes in context     | The user closes and reopens the app while still offline.                                                                                                                                                                                                                                                                                                         |
| Systemic reaction      | The Profile UI renders from `ProfileStore` (Preferences DataStore) using the cached snapshot. The avatar loads from `pendingPhotoPath` (if an offline photo was selected) or `photoCachePath` (last synced picture) stored under `filesDir`. The “pending sync” state persists because pending patch/photo metadata is stored in DataStore until sync completes. |

#### Multi-threading

##### Book Experience

**Book Experience:** Multithreading is used to handle dialogue with the remote firestore database. It is used with a coroutine executed with an IO dispatcher, to use I/O threads designed to do tasks that involve waiting for external resources concurrently, without blocking the main thread. 
The following coroutine, launched in app/src/main/java/com/example/kotlinview/ui/booking/BookExperienceViewModel.kt, sends a new booking to the firestore database and waits for validation or an error report:

```dart
viewModelScope.launch(Dispatchers.IO) {
            _state.value = BookExperienceUiState(
                saving = true,
                errorMessage = null,
                success = false
            )

            val result = repo.createBooking(
                experienceId = experienceId,
                travelerEmail = userEmail,
                startAtMs = startAtMs,
                endAtMs = endAtMs,
                peopleCount = peopleCount,
                amountCOP = totalAmount
            )

            _state.value = when (result) {
                is BookingResult.Success ->
                    BookExperienceUiState(saving = false, success = true)

                is BookingResult.Failure -> {
                    when (result.reason) {
                        BookingError.OVER_GROUP_SIZE ->
                            BookExperienceUiState(
                                saving = false,
                                errorMessage = "The selected number of travelers exceeds the maximum group size for this experience.",
                                success = false
                            )

                        BookingError.DATES_NOT_AVAILABLE ->
                            BookExperienceUiState(
                                saving = false,
                                errorMessage = "Those dates are not available. Please choose another date range.",
                                success = false
                            )

                        BookingError.NO_TRAVELER_ID ->
                            BookExperienceUiState(
                                saving = false,
                                errorMessage = "You must be logged in to book this experience.",
                                success = false
                            )

                        BookingError.NETWORK -> {
                            // Guardamos la booking en caché local para reintentar luego
                            val pending = PendingBooking(
                                experienceId = experienceId,
                                travelerEmail = userEmail,
                                startAtMs = startAtMs,
                                endAtMs = endAtMs,
                                peopleCount = peopleCount,
                                amountCOP = totalAmount
                            )
                            BookingRetryManager.enqueuePending(pending)

                            BookExperienceUiState(
                                saving = false,
                                errorMessage = "We couldn't reach the server. Your booking was saved and will be sent automatically when the connection is restored.",
                                success = false
                            )
                        }

                        BookingError.UNKNOWN ->
                            BookExperienceUiState(
                                saving = false,
                                errorMessage = "We couldn't create the booking. Please try again.",
                                success = false
                            )
                    }
                }
            }
        }
```
This coroutine, located in app/src/main/java/com/example/kotlinview/data/experiences/BookingRetryManager.kt, sends a booking that couldn't be sent to the database due to connection errors to a local cache implemented as a queue in Shared Preferences:

```dart
fun enqueuePending(booking: PendingBooking) {
            scope.launch {
                try {
                    val prefs = appContext.getSharedPreferences(PREFS_NAME, Context.MODE_PRIVATE)
                    val current = prefs.getString(KEY_PENDING, "[]") ?: "[]"
                    val array = JSONArray(current)

                    val obj = JSONObject().apply {
                        put("experienceId", booking.experienceId)
                        put("travelerEmail", booking.travelerEmail)
                        put("startAtMs", booking.startAtMs)
                        put("endAtMs", booking.endAtMs)
                        put("peopleCount", booking.peopleCount)
                        put("amountCOP", booking.amountCOP)
                    }

                    array.put(obj)
                    prefs.edit().putString(KEY_PENDING, array.toString()).apply()

                    Log.d("BookingRetryManager", "Enqueued pending booking: $obj")
                } catch (e: Exception) {
                    Log.e("BookingRetryManager", "Error enqueuing pending booking", e)
                }
            }
        }
```
It also runs in an I/O thread to do the process in parallel. The dispatcher is stablished in the scope of the object:

```dart
private val scope = CoroutineScope(SupervisorJob() + Dispatchers.IO)
```

##### Update User Profile

**Update User Profile:** Multithreading is used to keep the UI responsive while the feature performs remote operations (Firestore + Firebase Storage) and local I/O (DataStore + file reads/writes for the offline profile picture). The implementation uses **Kotlin coroutines** and **WorkManager** to ensure these tasks run off the main thread when needed.

---

###### 1) ViewModel uses coroutines to avoid blocking the UI thread

The Profile screen uses coroutines launched from `viewModelScope` to (a) continuously collect the locally cached profile and (b) trigger refresh/save operations without blocking UI rendering.

File: `app/src/main/java/com/example/kotlinview/ui/profile/ProfileViewModel.kt`

```kotlin
viewModelScope.launch {
    repo.profileFlow.collectLatest { p ->
        val current = _state.value
        val pendingSync = p?.hasPendingSync == true
        val showEmpty = hasAttemptedRefresh && p == null

        _state.value = current.copy(
            profile = p,
            showEmptyState = showEmpty,
            pendingSync = pendingSync
        )
    }
}
````

When the user saves edits or selects a new photo, the ViewModel launches coroutines and delegates the work to the repository:

```kotlin
viewModelScope.launch {
    runCatching { repo.saveEdits(name, about, languages) }
}

viewModelScope.launch {
    runCatching { repo.setPendingPhoto(uri) }
}
```

---

###### 2) Firestore/Storage calls are non-blocking via `await()` (suspension, not UI blocking)

Remote operations use Firebase Tasks bridged into coroutines with `await()`. This suspends the coroutine while Firebase executes the network work on its own threads, preventing UI freezes.

File: `app/src/main/java/com/example/kotlinview/data/profile/FirebaseProfileRepository.kt`

```kotlin
val doc = db.collection("users").document(email).get().await()

db.collection("users").document(email).update(patch).await()
```

For photo upload + URL retrieval:

```kotlin
ref.putFile(Uri.fromFile(src)).await()
val downloadUrl = ref.downloadUrl.await().toString()
```

---

###### 3) Explicit I/O dispatcher is used for file operations (download + file copy)

The feature performs local file I/O to guarantee the profile picture works offline. These operations are explicitly executed on `Dispatchers.IO` using `withContext`.

File: `app/src/main/java/com/example/kotlinview/data/profile/FirebaseProfileRepository.kt`

```kotlin
private suspend fun downloadToFile(url: String, outFile: File) = withContext(Dispatchers.IO) {
    runCatching {
        URL(url).openStream().use { input ->
            outFile.outputStream().use { output ->
                input.copyTo(output)
            }
        }
    }
}

private suspend fun copyUriToFile(ctx: Context, uri: Uri, to: File) = withContext(Dispatchers.IO) {
    ctx.contentResolver.openInputStream(uri)?.use { input ->
        to.outputStream().use { output -> input.copyTo(output) }
    }
}
```

This prevents potentially slow reads/writes from blocking the main thread.

---

###### 4) Background synchronization is executed via WorkManager + `CoroutineWorker` (off the UI lifecycle)

When changes are pending (offline edits or pending photo), the app schedules a WorkManager job. The worker runs in the background, independent of the Profile screen lifecycle, and explicitly switches to `Dispatchers.IO`.

File: `app/src/main/java/com/example/kotlinview/data/profile/sync/ProfileSyncWorker.kt`

```kotlin
override suspend fun doWork(): Result = withContext(Dispatchers.IO) {
    return@withContext try {
        ServiceLocator.init(applicationContext)
        val repo = ServiceLocator.provideProfileRepository(applicationContext)
        repo.syncPendingNow()
        Result.success()
    } catch (_: Throwable) {
        Result.retry()
    }
}
```

The repository enqueues the worker as **unique work** (so it doesn’t spawn parallel duplicates) and requires connectivity:

File: `app/src/main/java/com/example/kotlinview/data/profile/FirebaseProfileRepository.kt`

```kotlin
private fun enqueueSync() {
    val constraints = Constraints.Builder()
        .setRequiredNetworkType(NetworkType.CONNECTED)
        .build()

    val req = OneTimeWorkRequestBuilder<ProfileSyncWorker>()
        .setConstraints(constraints)
        .build()

    WorkManager.getInstance(appContext)
        .enqueueUniqueWork("profile_sync", ExistingWorkPolicy.KEEP, req)
}
```

---

###### Quality scenario

| Scenario Name          | Profile updates do not freeze the UI                                                                                                                                                                                                                           |
| ---------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Quality attributes     | Responsiveness, multithreading, resilience                                                                                                                                                                                                                     |
| App status and context | A user edits their profile (text and/or photo) and taps Save, possibly with unstable connectivity.                                                                                                                                                             |
| Changes in context     | The app must handle DataStore edits, file I/O (offline photo), and Firestore/Storage operations without blocking the UI.                                                                                                                                       |
| Systemic reaction      | The ViewModel triggers coroutines (`viewModelScope`). Remote calls use `await()` (suspension), file work runs on `Dispatchers.IO`, and background sync runs through WorkManager (`ProfileSyncWorker`) on `Dispatchers.IO`, keeping the main thread responsive. |
 

#### Caching

##### Book Experience

**Book Experience:** Experiences that couldn't be sent due to a connection error with the database are cached in UserPreferences as a JSON stack. This is handled by the enqueuePending() function seen above, which uses the prefs variable

```dart 
val prefs = appContext.getSharedPreferences(PREFS_NAME, Context.MODE_PRIVATE)
```

When the booking is succesfully sent, it is erased from the cache.

# Ethics Video

[Link to the video](https://youtu.be/WB37RzIXH3c)
# Value Proposition
TravelConnect delivers a fully offline-capable cultural experience platform for Colombia that combines enterprise-grade reliability with AI-powered discovery, enabling users to seamlessly discover, share, and book local cultural experiences regardless of connectivity constraints. 
# Micro Optimization Strategies

## Flutter

### Scenarios

| Scenario Name | Description & Objective | Sequence of Activities (Steps) |
| :--- | :--- | :--- |
| **1. Discover Screen Loading & Scrolling** | **Objective:** To evaluate the initial load time of the feed and scrolling performance (FPS) with heavy image content.<br><br>This tests how the app handles fetching data from Firestore/Cache and rendering multiple `ExperienceCard` widgets with images. | 1. Launch the app (or restart it).<br>2. Navigate to the "Discover" tab.<br>3. Wait for the list of experiences to load (observe load time).<br>4. Scroll down rapidly through the list of experiences.<br>5. Pull to refresh the list to trigger a data reload. |
| **2. Experience Creation & Media Upload** | **Objective:** To analyze memory usage and thread blocking during image selection and form submission.<br><br>This focuses on the `CreateExperienceScreen`, specifically how the app handles image processing and the transition to background uploading. | 1. Navigate to the "Create Experience" screen.<br>2. Fill in the required text fields (Title, Description, Price).<br>3. Tap "Add Photo" and select 3+ high-resolution images from the gallery.<br>4. Tap "Save" to submit the form.<br>5. Observe UI responsiveness during the save operation and navigation back. |
| **3. Booking Creation Flow** | **Objective:** To assess the responsiveness of the booking confirmation flow and database write latency.<br><br>This tests the delay between tapping "Confirm Booking" and receiving UI feedback, ensuring the main thread isn't blocked by the network request. | 1. Select an experience from the Discover list to open details.<br>2. Tap "Book Experience" to enter the booking screen.<br>3. Select a Date, Time, and Number of Guests.<br>4. Tap "Confirm Booking".<br>5. Verify the "Booking Confirmed" message appears and the app navigates back. |

### Perfomance Evaluation

### **1. Discover Screen Loading & Scrolling**

- **i. GPU rendering analysis**

- **ii. Overdrawing**

- **iii. Memory management**

- **iv. Threading**

### **2. Experience Creation & Media Upload**

- **i. GPU rendering analysis**

- **ii. Overdrawing**

- **iii. Memory management**

- **iv. Threading**

### **3. Booking Creation Flow**

- **i. GPU rendering analysis**

- **ii. Overdrawing**

- **iii. Memory management**

- **iv. Threading**

### Micro-Optimization Impementations

### **1. Discover Screen Loading & Scrolling**

### **2. Experience Creation & Media Upload**

### **3. Booking Creation Flow**


## Kotlin

# Business Questions

| Code | Business Question | Type | Rationale | By Whom? | Implemented in |
|------|-------------------|------|------------|-----------|----------------|
| Q5 | How many travelers have booked this experience in the past week? | Type 2 | This informs the user whether an experience is popular. It helps the traveler decide when and what to book. | Ignacio Chaparro | The app as a feature |
| Q |  |  |  | Juan Diego Osorio |  |
| Q |  |  |  | Santiago Arenas |  |
| Q2 | What is the average time on different devices for loading and displaying 10 experiences when the user opens the interactive map? | Type 1 | It is a question regarding app telemetry directly. | Tomás Bedoya C. | Analytics Pipeline |
| Q |  |  |  | Andrés Felipe Gómez García |  |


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
| Messaging |  ✅ | ❌ |❌| ✅ | 4|
| Chatbot | ✅ | ❌ |✅| ❌ | 2|
| Bookings | ✅ | ❌ |✅| ✅ | 4|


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

### Features present in the App
|Feature|Sprint it was implemented on|
|-------|----------------------------|
|Login|Sprint 2|
|Create new profile|Sprint 4|
|Home Page (Experience exploration feed)|Sprint 2|
|Experience map|Sprint 2|
|Book Experience|Sprint 4|
|Update User Info|Sprint 4|

b. Specify what are your BQs for this sprint (You should differentiate which
BQs correspond to Sprint 2, which to sprint 3 and which to sprint 4).

c. Specify what is your eventual connectivity strategy(ies).

d. Specify what is your local storage strategy(ies).

e. Specify what is your multi-threading strategy(ies).

f. Specify what is your caching strategy(ies)
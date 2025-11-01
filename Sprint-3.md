# Competences

| Item | Max points | Notes | Wiki / Viva Voce |
|-----------|-----------|-----------|-----------|
| He/she is able to explain local storage, EvC, caching, multithreading strategies implemented by any of the other team members working on the same platform | 20 |  | Viva Voce |
| Answer business questions relying on an analytic pipeline, which is connected to the mobile app | 10 |  | Viva Voce |
| Implement multi-threading/asynchronous strategies | 20 | Implement one of each type for each platform to get all points | Viva Voce |
| Implement strategies for managing local storage | 20 |  | Viva Voce |
| Implement strategies for eventual connectivity | 20 |  | Viva Voce |
| Implement strategies for caching | 20 |  | Viva Voce |
| Design solutions with eventual connectivity strategies and argue your choices. | 15 |  | Wiki |
| List all features | 0 | Mandatory | Wiki |
| Send APK of apps | 0 |  | Teams |

# Link to Firebase app distribution testers group

[Flutter app](https://appdistribution.firebase.dev/i/9c5b2680e27e4784)

# Link to Ethics Component Video
Youtube Video:

[https://youtu.be/zqVh5m_vzTc](https://youtu.be/zqVh5m_vzTc)

Canva Project:

[https://www.canva.com/design/DAG1z6ci-08/1oBpG_xL9CH_FJKT7cgDKA/edit?utm_content=DAG1z6ci-08&utm_campaign=designshare&utm_medium=link2&utm_source=sharebutton](https://www.canva.com/design/DAG1z6ci-08/1oBpG_xL9CH_FJKT7cgDKA/edit?utm_content=DAG1z6ci-08&utm_campaign=designshare&utm_medium=link2&utm_source=sharebutton)


# List of all features and design details implemented in sprint 3

# Flutter

## Daniel Triviño
### Features from Sprint 2
| Daniel | Description                          | Type of Feature                          |
|---------|--------------------------------------|-------------------------------------------|
|         | Smart search of users                | Smart feature / external service          |
|         | Observer pattern for validating forms| Pattern                                   |
|         | Avg engagement for new / old users   | Business Question w/ Firebase Analytics   |
|         | Upload and get profile picture       | External service                          |
|         | Create a project                     | External service                          |
|         | Get current user's profile           | External service                          |
|         | Get all users (for search view)      | External service                          |
|         | Log Out                              | (part of) Authentication                  |
|         | Navigation of App                    | General App component                     |
|         | Projects feed UI                     | General App component                     |
|         | Users feed UI                        | General App component                     |
|         | Create a project UI                  | General App component                     |


### Local Storage
+ **Save a Project**: When clicking on the save button of a project in the main feed, the project is saved to a local SQLite database. 
+ **See saved Projects**: On the main feed, it is possible to navigate to a view of the saved local projects.
+ **Delete a saved project**: It is possible to delete a saved project from the saved projects view. Deleting it removes it from the local DB and from the UI.
+ **Keep profile data in local storage**: The profile data of the user is always synced from the server into de local SQLite database. It is possible to see this data on the "My Profile View",
+ **Keep profile picture in local storage**: The profile picture is always kept on the app's local documents folder after being taken.
+ **Cache project image urls in shared preferences**: Download urls for project images are cached on shared preferences.
+ **Cache skill image icon urls in shared preferences**: Download urls for skill image icons are cached on shared preferences.

### Caching

+ **Cached images for projects**: The images for each project are stored in Firebase Storage. When they are pulled into the app, they are cached with the CachedNetworkImage widget.
	+ **Take picture for project**: In the create project view, it is now possible to select a photo from the gallery that will be sent to the server.
+ **Cached images for skill icons**: When Skills are pulled from firestore, they include a label and an icon name. This icon name is the name of an image in firebase storage. On the select skills view, for each icon name a download url is obtained from firebase storage. This is used to display a cached image using Cached Network Image.
+ **Cached profile banner image**: The profile banner image (the wide one at the top of the my-profile view) is obtained by getting and caching the download url and displaying the cached image using the cached network image widget.

### Concurrency
+ **Stream - Connectivity Stream**: 
	+ The Connectivity().onConnectivityChanged stream is used in a NotifierProvider in order to listen for connectivity state changes and try pending uploads of profile images. 
	+ On a diferent Notifier, the stream is listened to to refresh the user's profile data upon regaining connection.
+ **Stream - Firebase message stream**: The FirebaseMessaging.onMessage stream is listened to in a NotifierProvider in order to react to incoming notification messages. If the app is foregrounded, a bottom snackbar with the title of the notification will be shown. 
+ **Stream / Async generator - Firebase FCM token change stream**: The firebase messaging onTokenRefresh stream is listened to in a Stream Provider in order to react to changes of the FCM token. When a new token is detected, it is sent to the server so that notifications can arrive correctly to the app.
+ **Stream - Auth State changes for profile data**: The FirebaseAuthentication authStateChanges stream is listened to to refresh the user profile data so the profile view is up to date.
+ **Stream - Firebase document snapshot stream**: The document snapshots stream of the firestore entry for the current user's profile data is listened to keep the local storage version of the data up to date when possible.
+ **Async/Await Future - Get local profile picture**: When the profile view is built, the local path for the profile picture is obtained asynchronously
+ **Async/Await Future - Get remote profile picture**: If possible, when the profile view is built, the download url for the firebase storage object containing the profile picture is obtained asynchronously. 
+ **Async/Await Future - Save profile picture locally**: After taking it, the profile picture is saved asynchronously to the application documents directory.
+ **Async/Await Future - Save profile picture remotely:** After the image has been saved locally, it is saved asynchronously to the server using the firebase storage package.
+ **Async/await Future - Pick image for project**: An image for a project can be picked asynchronously from the gallery or filesystem using the Image Picker package. 
+ **Async/await Future - Save project to server**: A new project's data is uploaded to firestore asynchronously and its optional image is uploaded to firebase storage asynchronously. 
+ **Future W/out handler - Messaging ask for notification permissions and get FCM token**: Upon app startup, an async method without a handler is invoked. It first asks the user for permission to receive notifications and then obtains the FCM token. Finally, it uploads the FCM token to the server, storing it as an attribute of the user's document.
+ **Async / Await Futures - Pick image from gallery for profile banner**: The user can click on the banner on the top of its own profile page, pick a picture from the gallery and upload it to firebase storage. Then it obtains a download url asynchronously to display it.
+ **Future with Future chaining (pipelining) - getting a download url with timeout and saving to shared preferences**: A future with then and  timeout is used for getting the download urls of project images and skill image icon images.
```
final remoteUrl = await storage
          .ref()
          .child('project_images/$imgKey')
          .getDownloadURL()
          .then(
            (value) {
              shared.setString(imgKey, value);
              return value;
            },
          )
```
+ **Isolate (true flutter multithreading) - Use a separate thread to generate pdf files, compress them into a zip and save them to downloads**: In the my profile -> side drawer -> download files view, it is possible to click a button that spawns a new thread that creates a pdf for each project, zips them and saves them to downloads.

### Eventual Connectivity
+ **Local then remote -Maintain session, even offline**: Upon app startup, the firebase auth sdk is used to determine if a user session is cached. If so, the user is sent to the homepage. Else, it is sent to the login page.
+ **Local then remote - Always keep user profile data locally**: The user's profile data is always available locally in the SQLite database, and is updated whenever possible.
+ **Local, fallback to remote - Always keep user profile picture locally**: The user's profile picture is always kept locally. If not available, it falls back to the remote url. 
+ **Queue upload - Profile picture**: If a new profile picture is taken without internet connection, it is queued to be uploaded as soon as connection is regained. It is indicated by a little icon under the profile picture. 
+ **Local, fallback to remote - Project images**: In the main feed of the app, images for each project are obtained by checking the cache first and falling back to a network request.
+ **Local, fallback to remote - Skill icon Images**: In the select skills view of the app, images icons for each skill are obtained by checking the cache first and falling back to a network request.

### Business Question
+ How Often do users open the app through a notification?
	+ When a user A applies to a project created to a user B, a notification is sent to user B saying "Someone applied to your project!".
	+ The notification is sent by a firebase Function triggered by a change in firestore.
	+ For user B, if the app is foregrounded, it will show a snackbar. Else, a notification will arrive to the phone, from which the app can be opened.
	+ When the app is opened through the notification, a firebase analytics event is logged. 

## Mariana Ortega 
### Features from Sprint 2  

| No. | **Feature Description** | **Type of Feature** | **Technical/Analytical Contribution** | **View or Module Implemented In** |
|-----|--------------------------|---------------------|--------------------------------------|----------------------------------|
| 1 | **Login into the app** | Authentication / General App Component | Implemented secure login using **Firebase Authentication**, validating user credentials and updating `lastLoginAt` timestamp in Firestore. Supports analytic events for user engagement tracking. | Login Screen |
| 2 | **Sign up into the app** | Authentication / General App Component | Enables new account creation via **Firebase Authentication**, creating a Firestore document in the `users` collection with default fields and linking to analytics events (`signup`). | Sign Up Screen |
| 3 | **Creation of users and events in Firestore database** | External Service / Business Question | Integrated **Firebase Firestore** as an external cloud backend to store user profiles and analytics events (`login`, `signup`, `portfolio_update`). These events feed the analytic pipeline answering Type-2 questions. | FirebaseService (Facade) |
| 4 | **Credits view of the app** | General App Component | Designed and implemented a simple **Credits** screen displaying team and project information following the app’s visual identity. | Credits Screen |
| 5 | **Search view (UI)** | General App Component / Smart Feature | Implemented a **semantic search** system allowing project leaders to find students based on skills similarity. Uses fuzzy matching to rank users dynamically and runs ranking logic concurrently to maintain smooth UI. | Search Screen |
| 6 | **Analytic Pipeline (Events, Users, Analytics)** | Type-2 Business Question / External Service | Built an **Analytics Pipeline** using Firebase Analytics + Firestore. It records events, links them with authenticated users, and answers business questions such as: <br> *“How many students haven’t logged into the app in the last 30 days, and what majors do they belong to?”* | Analytics Dashboard / Login Screen |
| 7 | **Firebase Services integrated into a Façade pattern** | Design Pattern / Architectural | Implemented the **Façade pattern** (`firebase_service.dart`) to centralize Firebase interactions (Auth, Firestore, Analytics). This abstraction hides SDK complexity from UI components and enforces a clean architecture. | Service Layer |
| 8 | **Profile picture upload (Camera sensor)** | Sensor / Repository Pattern | Integrated device **camera** to let users upload a profile picture in the “My Profile” view. The image path is managed through a repository layer (`ProfileStorage`) decoupled from UI logic. | My Profile Screen |
| 9 | **Connectivity awareness** | Context-Aware / Observer Pattern | Implemented an observer system using connectivity checks to alert users when offline. Prevents actions like project creation when there’s no connection, ensuring reliable sync with Firestore. | Global (App Level) |
| 10 | **Event Logging System** | Smart Feature / Type-2 Analytics | Added centralized logging of user events into Firestore’s `events` collection (`uid`, `type`, `timestamp`). These logs enable behavioral analytics and time-based queries across users. | FirebaseService / Analytics Pipeline |
| 11 | **Business Question: “How many students haven’t logged into the app in the last 30 days, and what majors do they belong to?”** | Type-2 Business Question | Implemented analytic tracking for login events (`users.lastLoginAt`). Data stored in Firestore allows grouping inactive users by major and identifying low-engagement academic groups. | Analytics Dashboard / Login Screen |

### Local Storage  
- **Offline Project Creation (Outbox System):**  
  When creating a project without internet connection, the project data is saved locally using Hive/SQLite.  
  Once connectivity returns, the app automatically uploads the project to Firestore using a unique client-generated ID to prevent duplication.  
  This guarantees that users can still create projects offline and sync them seamlessly once online.  

- **Keep Profile Data Cached in Memory:**  
  Basic user data (name and photo) is cached for quick access across the app, so the same profiles are instantly available in **Search** and **Explore Users**.  

---

### Caching  
- **Shared Profile Snippet Cache (RAM + Disk):**  
  Implemented a shared cache for user profiles (`getProfileSnippetCacheFirst(uid)`), storing each user's name and photo for 5 minutes.  
  This cache is reused across the **Search** and **Feed** views, reducing Firestore calls and improving responsiveness.  
  Profile images are cached locally using `cached_network_image`, allowing avatars to load instantly even offline or after restarting the app.  

---

### Concurrency  
- **Background Search Ranking (Isolate):**  
  The filtering and ranking logic of user search is executed on a background isolate using `compute(...)`.  
  This keeps the UI smooth while typing or scrolling, even when processing large lists of users.  

---

### Eventual Connectivity Strategies  
- **Queued Uploads for Offline Projects:**  
  When a project is created offline, it’s added to a local upload queue.  
  Using `connectivity_plus`, the app automatically detects when the device reconnects and pushes pending uploads to Firestore.  
  The user sees a “Queued → Sent” state transition as confirmation of successful synchronization.  

---

### Business Question  
This Business Question focused on measuring **how long it takes users to see the first visible content (TTFC – Time To First Content)** in the main sections of the TalentBridge app — specifically **Projects**, **People**, and **Search**.  

To measure this, **Firebase Performance Monitoring** was integrated with **custom traces**:  
- `ttfc_projects` → measures how long it takes for projects to appear.  
- `ttfc_people` → measures how long it takes for users to load.  
- `nav_search` → tracks navigation and render time for the Search screen.  

Each trace starts when the screen begins loading and stops once the first frame is rendered.  
These metrics are displayed under **Custom Traces** in Firebase Performance, allowing performance comparisons and supporting optimization decisions.  

---

### Design Solutions with Eventual Connectivity Strategies and Argumentation  

The **eventual connectivity design** in TalentBridge is centered on **offline project creation** and **automatic synchronization** when the device reconnects.  
This feature ensures that users can work productively even without an internet connection and that all actions eventually sync with the backend.  

**Design rationale:**  
1. **User-Centric Resilience:** Many students use the app in low-connectivity environments; allowing project creation offline prevents frustration and workflow loss.  
2. **Data Reliability:** Each locally stored project is tagged with a unique client-generated ID to avoid duplicate uploads once synced.  
3. **Automated Sync:** The app uses the `connectivity_plus` listener to detect when the connection is restored and triggers the upload process automatically.  
4. **Feedback and Transparency:** A “Queued → Sent” state visually informs users that their project is stored safely and will be sent as soon as possible.  

This approach demonstrates a **robust eventual consistency model**, maintaining both **data integrity and user trust** even in unstable network conditions.  
It represents a practical and user-driven design choice that strengthens the app’s reliability during everyday use.

## David Fuquen
### Features from Sprint 2

| Description                                                                 | Type of feature              |
|------------------------------------------------------------------------------|-------------------------------|
| Taking picture with camera for profile                                       | Feature that uses a sensor    |
| Notifies the user when connectivity is lost                                  | Context aware feature         |
| Shows the real projects from the DB in the main feed                         | External service              |
| The user is able to apply to a project                                       | External service              |
| A project manager is able to accept the application of a user or student     | External service              |
| By using firebase and firestore, we are able to see the skills of accepted projects in any given period of time | Business Question |

### BQ for this Sprint
As allowed by the Professor, this is a new BQ, different from those stated in Sprint 1.

BQ: What Majors apply to the most amount of Projects for a given Semester?


### Local Storage

- Local Files: For changing the app icon from the standard Flutter Icon to our very own, personalized "Talent Bridge" icon, said icon is stored as a local file.
- Hive: This key-value DB is used to store the project applications that must be sent once connectivity is regained. This is part of the connectivity strategies.
- Relational DB: Possible majors for project creation are stored in an SQLite Relational DB. 

### Caching
- By using the CachedNetworkImag, the profile picture of the users are cached in the main feed.
- By using the CachedNetworkImag, the credit pictures are cached in the credits view.
- By using LRU Cache, the information of the Credits View is cached.

### Concurrency
- Isolates: By using Isolates, we are able to download all the CV's in a single .zip file.
- Future with handler + Future with async await: By using Future with handler + Future with async await, we are able to send multiple CV's to be stored in our firestore firebase.
- Future with handler: By using Future with handler, we are able to download any of the CVs from the Firebase Firestore.
- Stream: By using Stream, we are able to automatically respond to the connectivity state changes without manually polling the network status. This is part of the eventual connectivity strategy.
- Future: By using future, we are able to delete Project Applications from the Applications Queue. This is also part of the eventual connectivity strategies.

### Eventual connectivity strategies
- Main Feed: The user is able to see the projects in its main feed even without internet. This work was done hand by hand with Daniel Triviño. In my particular case, I contributing by caching the profile images of the project's creators so that the user can still see it even without internet connection. The actual information of the projects (skills, name, etc.) is handled by Firebase's caching.
- Sending Project Application funcionality: The eventual connectivity handling works through a combination of queueing and reactive monitoring. When a user submits a project application, the system first attempts an immediate upload via enqueueProjectApplyUpload(). If it fails (due to no internet), the application is stored in both the in-memory state and persisted to a Hive database for durability. A StreamSubscription continuously monitors connectivity changes using the connectivity_plus package. When the device regains internet connection, the stream automatically triggers processQueue(), which iterates through all pending applications and attempts to upload them. Successfully uploaded applications are removed from the queue, while failures halt processing (assuming connection was lost again). This approach ensures no data is lost during offline periods, and uploads resume automatically without user intervention once connectivity is restored.
- Sending CVs: When a user selects CVs via _pickAndUploadCVs(), instead of directly calling fb.uploadMultipleCVs(), the files would be enqueued into a Hive-persisted upload queue managed by a CVUploadNotifier (similar to ProjectApplyUploadNotifier). The notifier would store the local file paths, attempt immediate upload, and queue any failures due to connectivity issues. A StreamSubscription would monitor connectivity changes via connectivity_plus, and automatically trigger processQueue() when internet is restored. Each CV would be uploaded sequentially from the queue, with successful uploads removed from both the in-memory state and Hive storage. This ensures CVs are never lost due to temporary network issues and automatically sync when connectivity returns, providing the same resilient user experience as the project application feature.
- Credits View: By caching the images and information of the Credits View, the user is able to see it even after losing connection to internet. 
# Kotlin

## Maria Paula Murillo
---

## **Features from Sprint 2 and 3**

| # | Feature | Description |
|---|----------|--------------|
| 1 | *Search by Skills and Names* | Implements a dynamic search bar that parses comma- or space-separated input and supports both “any” (partial match) and “all” (strict match) modes to query student profiles. |
| 2 | *Offline Search* | Enables offline search by filtering cached student data from Room (`FeedStudentDao`), matching both skills and names without requiring connectivity. |
| 3 | *Student Feed (Online)* | Displays public student profiles retrieved from Firestore with reactive UI states (`loading`, `error`, `isOffline`). |
| 4 | *Student Feed (Offline)* | When no internet connection is available, the app loads the last cached student profiles from Room to ensure offline functionality. |
| 5 | *Automatic Refresh after Reconnection* | When connectivity is restored, the ViewModel automatically re-fetches data from Firestore if the last load was offline, ensuring up-to-date results. |
| 6 | *Firebase Analytics – Profile Click Events* | Logs custom events (`student_profile_click`) when a user opens another student’s profile, including sender UID, recipient UID, and avatar presence. |
| 7 | *Reactive Connectivity Dialog* | Displays a visual dialog when the user loses connectivity and dismisses it automatically once internet access is restored. |
| 8 | *Skill Progress Tracking in Search* | Shows per-term progress indicators for search queries using `FirestoreSearchRepository.TermSearchProgress` updates in real time. |

---

## **Local Storage**

- **FeedStudentEntity + FeedStudentDao + AppDatabase**: Implements persistent local storage for student profiles using Room to ensure offline access and reduced Firestore reads.  
- **Full Cache Sync (limit 200)**: When online, all student profiles are downloaded and stored locally for future offline sessions.  
- **Offline-first Initialization**: On app startup, if there is no connection, Room is used as the initial data source instead of Firestore.  
- **Local Query Execution**: Search queries executed offline use cached Room data to return relevant matches.  
- **Domain Model Mapping**: Cached entities are converted into domain-level `User` objects via a mapping extension (`toUser()`), maintaining data consistency.  

---

## **Caching**

- **ProfileMemoryCache (in-memory)**: Stores lightweight profile summaries (name, avatar) in memory using a `ConcurrentHashMap` with a 5-minute TTL for faster repeated lookups.  
- **Room Cache (persistent)**: Stores complete student profiles retrieved from Firestore for offline access.  
- **Network-first with Local Fallback**: Online results are preferred; if unavailable, the app automatically retrieves data from cache.  
- **Offline Query Matching**: Local cache queries match skills and names even when offline, ensuring relevant results.  
- **Background Cache Writes**: Firestore data is written to Room asynchronously using background coroutines to avoid UI delays.  

---

## **Concurrency**

- **Structured Coroutines (`viewModelScope`)**: All Firestore and Room operations run concurrently without blocking the main thread.  
- **Reactive Flows (`MutableStateFlow`)**: UI states (`uiState`, `students`, `loading`) emit live updates to Compose in real time.  
- **`Dispatchers.IO` for I/O-bound Work**: Heavy data operations execute on background threads for improved performance.  
- **Concurrent Search Flow**: Search input leverages `debounce(300)` and `flatMapLatest` to cancel outdated coroutines as the user types.  
- **Automatic Refresh after Connectivity Return**: When network connectivity is restored, a concurrent coroutine automatically triggers a data refresh.  
- **Parallel Connectivity and Cache Observation**: Network changes and cached data updates are observed simultaneously to keep the UI synchronized.  

---

## **Eventual Connectivity**

- **Reactive Connectivity Observer**: Uses `AndroidConnectivityObserver.observe()` to continuously monitor network changes and react to online/offline transitions.  
- **Online-first, Offline-fallback Strategy**: Displays Firestore data when connected and seamlessly falls back to cached Room data when offline.  
- **Automatic Re-synchronization**: If the last operation was offline, the app re-executes the same request automatically once internet access returns.  
- **Self-Healing Behavior**: Ensures the UI transitions smoothly from cached data to live Firestore data without user input.  
- **Event Logging Queue**: Firebase Analytics events are queued locally when offline and synchronized automatically once reconnected.  

---

### Business Question

+ (Type 3) Does having a profile picture incresses the profile detail view of an student? 

### Overview

To explore whether having a profile picture increases the number of profile detail views for a student, I instrumented the app with Firebase Analytics events. Each time a user clicked on a student profile, a custom event (student_profile_click) was logged, including metadata such as the sender UID, recipient UID, and a flag indicating whether the viewed profile had an avatar. This setup allowed us to collect reliable, real-time interaction data directly from user behavior rather than assumptions. By analyzing these events in Firebase, we could compare click frequencies between profiles with and without pictures, effectively quantifying how visual identity impacts engagement and discoverability within the Talent Bridge network.

### Implementation Summary

To implement this analysis, a new logging function logStudentProfileClick() was added to the AnalyticsManager. This function records a custom Firebase Analytics event named student_profile_click, including parameters such as the student’s UID (student_id), the viewer’s UID (viewer_id), the student’s name, and a boolean field (has_avatar) indicating whether the profile has a picture. This function is called inside the StudentCard component in both the LeaderFeedScreen and SearchScreen, triggering every time a user taps on a student profile. Each event is sent asynchronously through Firebase Analytics, ensuring minimal UI impact and enabling later segmentation and correlation of data (e.g., comparing click counts for profiles with and without avatars).

### Event Tracking Details

**Event name:**  
`student_profile_click`

**Parameters sent to Firebase Analytics:**

| Parameter | Description |
|------------|-------------|
| `viewer_id` | The UID of the user who clicked on another student’s profile. |
| `student_id` | The UID of the student whose profile was opened. |
| `student_name` | The display name of the student, included for readability in analytics reports. |
| `has_avatar` | Boolean (`true`/`false`) indicating whether the student has a profile picture. |
| `source_screen` | Identifies from which screen (`LeaderFeed`, `Search`, etc.) the profile was accessed. |


### Concurrency Implementation Summary

| # | Concurrency Type | Implementation | Description |
|---|------------------|----------------|--------------|
| 1 | **Structured Concurrency (Coroutines in ViewModels)** | `ProjectsViewModel`, `StudentsViewModel`, `SearchViewModel` | Used `viewModelScope.launch` to perform Firestore reads, Room caching, and network synchronization without blocking the main thread. All asynchronous operations are automatically canceled when the ViewModel is cleared. |
| 2 | **Flows for Reactive State Management** | `projects`, `students`, `loading`, `error`, `isOffline`, `termProgress` | State variables were implemented as `MutableStateFlow` and collected in the UI using `collectAsState()`, enabling real-time UI updates when data changes or connectivity transitions occur. |
| 3 | **Parallel Coroutines for Search and Sync** | `SearchViewModel` | Used multiple coroutines in parallel to handle simultaneous operations: Firestore search, local cache fallback, and progress tracking (`searchParallel`). This allows searches to continue smoothly even if the user types multiple terms quickly. |
| 4 | **Concurrent Observation of Connectivity and Cache** | `StudentsViewModel` | Runs two concurrent coroutines: one observes `AndroidConnectivityObserver` to detect network changes, while the other listens to local Room cache updates. When the connection is restored, both flows synchronize automatically, refreshing Firestore data without freezing the UI. |




SIIII


## Juan Diego Lozano


## Features from Sprint 2 and 3

| # | Feature | Description |
|---|----------|--------------|
| 1 | *Apply to a Project* | Allows a user to apply to a project directly from the feed. The app updates the project’s application list in Firestore and shows immediate UI feedback (“Applied”). |
| 2 | *Apply to a Project Offline* | If the user is offline, the application is queued locally in Room. When connectivity is restored, queued applications are automatically synchronized with Firestore. |
| 3 | *View Project Feed* | Displays all available projects retrieved from Firestore. Supports live updates and reactive UI states (loading, error, isOffline). |
| 4 | *View Project Feed Offline* | When the device has no internet connection, the app loads the last 5 cached projects from Room, ensuring the feed remains functional offline. |
| 5 | *View Student Feed* | Displays the public student profiles retrieved from Firestore, allowing users to explore potential collaborators. |
| 6 | *View Student Feed Offline* | When offline, the app loads the last 5 cached student profiles stored locally in Room, keeping the UI consistent. |
| 7 | *Save Projects as Favorites* | Users can save or unsave projects. Favorite projects are stored locally in Room and remain accessible offline. |
| 8 | *Take Profile Picture* | Integrates the device’s camera to capture a new profile picture and upload it to Firebase Storage. The image URL is updated in the user’s Firestore profile. |
| 9 | *Upload and Get Profile Picture* | Retrieves the user’s profile picture from Firebase Storage and displays it in the app. The image is stored locally to reduce load times. |
| 10 | *Get Current User’s Profile* | Fetches and displays the user’s personal data (name, major, contact info) from Firestore in the profile section. |
| 11 | *Connectivity Status Notification* | Uses a reactive connectivity observer to detect when the internet connection is lost or restored, notifying the user with a visual message. |
| 12 | *Business Question – Empty Fields in Profiles* | Identifies users with incomplete profiles by tracking which profile fields are empty. Helps evaluate data completeness in the user base. |
| 13 | *Business Question – Majors in Applied Projects* | Tracks which majors most frequently appear in projects receiving applications. Implemented via Firebase Analytics (project_application event). |

## Local Storage

- **FeedProjectEntity + FeedProjectDao + AppDatabase**: Implements persistent local storage using Room for the project feed. Keeps project data available offline and reduces Firestore reads.
- **FeedStudentEntity + FeedStudentDao**: Defines a local cache table for the student feed, ensuring that user profiles can be displayed when offline.
- **Save cached Projects (limit 5)**: When connected, all projects are fetched from Firestore, and only 5 are stored locally in Room for offline use.
- **Save cached Students (limit 5)**: When connected, all public users are downloaded, and only 5 are saved locally in Room for offline access.
- **Queue of pending Applications**: Applications submitted without an internet connection are stored locally in a queue. When connectivity is regained, they are automatically synchronized with Firestore.
- **Saved / Favorite Projects**: Projects marked as favorites are stored locally, remaining accessible even when offline.
- **Applied Projects cache (appliedProjectIds)**: Maintains an in-memory list (StateFlow) of applied project IDs to display real-time “Apply / Applied” states without requiring additional Firestore reads. Loaded at startup and updated reactively.

---

## Caching

- **Network First with fallback to cache (Projects and Students)**: The app tries to fetch data from Firestore when online (showing all projects/students) and falls back to cached data when offline. This improves responsiveness when connected and ensures offline availability.
- **Fallback to cache when offline**: If Firestore requests fail or no internet connection is available, cached data is displayed instead. Ensures usability under unstable network conditions.
- **Controlled refresh**: Synchronization occurs only when the connection transitions from offline → online, preventing redundant reads.
- **Cache of applied Projects**: Stores the applied project states in memory (StateFlow) to avoid multiple queries and provide instant feedback.
- **Refresh synchronization**: When reconnected, cached projects and students are updated from Firestore to keep the local database consistent.

---

## Concurrency

- **Coroutines in ViewModels**: `ProjectsViewModel` and `StudentsViewModel` use structured coroutines to execute data loading, caching, and connectivity observation in parallel without blocking the main thread.
- **Flows for reactive state management**: Both ViewModels use Flows (`projects`, `students`, `loading`, `error`, `isOffline`) to emit real-time updates to the UI.
- **Dispatchers.IO for I/O work**: All Firestore and Room operations are executed in background threads using `withContext(Dispatchers.IO)` to prevent UI blocking.
- **Concurrent coroutines for Apply / Unapply actions**: Application toggles run in independent coroutines, allowing smooth user interactions even with multiple asynchronous operations.
- **ConnectivityObserver stream**: Observes network changes and triggers data refresh and queue synchronization reactively.
- **Flow applicationEvent**: Emits “queued” and “synced” UI events in real time for user feedback.
- **Parallel observation of connectivity and cache**: Connectivity status and cached updates are observed concurrently to maintain synchronized UI states.

---

## Eventual Connectivity

- **Reactive Connectivity Observer**: Detects online/offline transitions and triggers controlled refresh operations only when necessary.
- **Network when online, Cache when offline policy**: The UI shows Firestore data when connected and local data when offline.
- **Queued Application Sync**: Offline applications are queued and uploaded automatically to Firestore when the connection is restored.
- **Network first, fallback to local (Projects and Students)**: Both feeds display Firestore data when online and cached data when offline.
- **Persistent scroll state (`rememberLazyListState`)**: Keeps the user’s scroll position across recompositions or connectivity changes to ensure UI stability.


### Business Question
+ (Type 4) By semester, which majors appear most frequently in the projects that receive applications?

### Overview
This Business Question analyzes the majors that appear most frequently in the projects receiving student applications over time.  
The goal is to identify which academic areas generate the highest level of engagement and participation in project applications.

### Implementation Summary
Firebase Analytics was integrated into the application to automatically track every time a user applies to a project.  
Each application triggers an Analytics event named `project_application`, which includes the relevant contextual information for later analysis.

This implementation allows the question *"Which majors appear most frequently in the projects that receive applications?"* to be answered by aggregating analytics data grouped by **major** and **time period** (semesters or 6-month windows).

### Event Tracking Details

**Event name:**  
`project_application`

**Parameters sent to Firebase Analytics:**
| Parameter | Description |
|------------|-------------|
| `major` | The major of the user who applied to the project. |
| `project_id` | The unique ID of the project. |
| `project_title` | The title of the project, sent for readability in analytics reports. |


## Manuela Lizcano
### Features from Sprint 2 and 3

| # | Feature | Description |
|---|----------|--------------|
| 1 | *Upload multiple CV for a student* | Allows attaching several resumes (e.g., EN/ES) and stores metadata; uploads are queued if offline. |
| 2 | *Delete a CV from a user* | Removes a selected resume and enqueues the delete to Firestore/Storage when connectivity returns. |
| 3 | *Pop up while working offline* | Shows an offline dialog informing edits are saved locally and will auto-sync on reconnect. |
| 4 | * Search of students based on their skills* | Multi-term reactive search (parallel per term) with LRU cache and case-insensitive matching. |
| 5 | *Get profile information of student with external service* | Fetches a student’s public profile from Firestore and refreshes the local cache when online. |
| 6 | *Get profile information of certain students based of certain students based on the skills* | Queries Firestore for students matching given skills and merges results across terms. |
| 7 | *(Type 2) On average, how many days have passes since students last updated their portfolios in the app?* | Firebase Analytics |
| 8 | (Type 3) Among the active weekly uses, which core features ("Create a project", "Apply project", "Edit a profile") are used less than twicea week?  | Firebase analytics |
| 9 | *Define sets of rules of external service* | Firestore |
| 10 | *Creation of UI* | Composable screens of the app |
| 11 | *Persistence of profile of students with strategies of Sprint 3* | Local storage, cache |
| 12 | *Persistence of CVs of students with strategies of Sprint 3* | Multithreating, local storage, cache  |



### Local Storage

- **Keep profile data in local storage:** All of the user profile is mirrored in DataStore as JSON. And there is a buffer for offline edits, in order so that the profile is always readable offline. 
- **Keep profile picture in local storage:** Avatars of photos are saved to app files and the local file URI, the new changes to upload are queued. 
- **Offline CV list and operations:** Thre resume of the studen is persisted with DataStore. The edits over the new CV or the deletes are enqueued in FIFO JSON queues in order to eventual sync. 
- **Verifie cold-start offline:** profile load from DataSotre without network. 




### Caching
- **Image cache:** Use of Coil (AsyncImage) provides automatic memory+disk caching for local file URIs and remore URLS, the photo of the user is showed instantly and stays cached offiline.
- **Management of profile:** All the data is persisted offlie, this uses the SparseArray, DataStore and Firestore, in order to maintain updated the profile data of the student.
- **Search results:** LRU in memory cache stores normalized queries in order to return instant results based on the skills search by the students in the search. 




### Concurrency

- **Flow Connectivity stream:** Exposes online/offline as a Flow this helps in order to coller to reach to changes
- **Async/Await for user photo:** All profile and photos of users are captures as local files and then offline, and this are switch back based on the state of the connectivity of the app. 
- **Parallel multi-term seach:** If there is a search of multiple terms, a single coroutine is created for each one of the terms. 
- **Coalesced request in search:** The search is normalized and searches are reuses in case of having the same normalized query. 
- **Bounded concurrent uploads (Semaphore):** Batch CV uploads run in parallel, this prevents UI janks, timeouts and improving storage usage. 



### Eventual connectivity strategies
- **Local then remote - Profile:** The profile of the student is fully usable offline using DataStore/SparseArrya and it refreshes from Firestore when online. 
- **Queue upload - User image:** If the photo is captured offiline, the photo is stored locally, flagged as pendient, and then this is uploaded to the firebase storage, when the connection is restablished in firestore is updated afterward. 
- **Repository of profile:** repository offline-first for the profile
- **Local then remote - CV - edit:** Rename/language changes and apply locally first and are queued using DataStore, and sync automatically when is reconnected. 
- **Local then remote - CV - delete:** Delete the CV using a queued for deleting with JSON, the delete is made in the Firestore and Firebase Storage when the connection is restablished. 


### Business Question
+ (Type 3) Among the active weekly uses, which core features ("Create a project", "Apply project", "Edit a profile") are used less than twicea week?

#### Overview
 + This Business Question analyzes the activiy of the users in the app. This BQ helps us analyse the functionalities in the app that generate the least maount of value for the users. 

#### Implementation Summary
 + Firebase Analytics was used in order to analyse the usage of the users. The strategy used to implement the BQ is based on events for each one of the functions, in order to register the level of usage of each one of the funcionalities. This information is later used to calculate relevant analytics and statistics that show contextual information of the app. 



# 6. Business questions

## Type 1 (2)
Using the data of the last 1
1. (Type 1) Using the data of the last 10 days, how long does the app take to open for users with Android phones with 3 GB RAM o less and which of the screens caused most often for the app to close? (not implemented) (M-H)
2. (Type 1) How long does the app take to show the first content on the Home screen, the Projects list, the People list, and the Search screen? (not implemented) (M , Largo) (Mariana) 


## Type 2 (4)

1. (Type 2) What proportion of students check their notifications daily versus weekly? (not implemented) (M, largo) (SP) (Daniel)
2. (Type 2) How many students haven’t logged into the app in the last 30 days, and what majors do they belong to? (Mariana done in SP2)
3. (Type 2) What is the average session length for first-time users versus returning users? (Daniel done in SP2)
4. (Type 2) On average, how many days have passes since students last updated their portfolios in the app? (Manuela done in SP2)

## Type 3 (4)

1. (Type 3) Which optional profile fields (LinkedIn link, GPA, skills tags) are left unfilled most often by students? (Juan Diego done in SP2)
2. (Type 3) Among the active weekly uses, which core features ("Create a project", "Apply project", "Edit a profile") are used less than twicea week?
3.  (Type 3) Which views of the mobile app represent 80% or more of the usage time weekly. (Maria Paula done in SP2)
4. (Type 3) Does having a profile picture incresses the profile detail view of an student? (not implemented) (M-H) (Maria paula SP3)


## Type 4 (2)

1. (Type 4) By semester, which majors appear most frequently in the projects that receive applications? (Juan Diego)
2. (Type 4)  Which project skills / topics led to the most accepted matches this semester? (David implemented in SP2)

## Type 5 (2)

1. (Type 5) What percentage of students experience loading times longer than 5 seconds when opening the dashboard? (not implemented) (Inviable) (David)
2. (Type 5) If we enable one-tap apply, do applications and matches increase without increasing errors or instability? (not implemented) (está muy ambigua ni se lo que pide)

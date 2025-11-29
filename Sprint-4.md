# Sprint 4 Wiki

## 1. Value Proposition
Propose and justify the value proposition of your app basing on your implemented features, implemented business questions, proposed revenue model, and collected data.

TalentBridge is an intelligent collaboration platform designed to connect students with the right academic and extracurricular projects through advanced skill-based matching. By combining semantic search, ranked filtering, and rich media profiles (including multiple CVs, banners, and cached images), the app allows students to showcase their talent while enabling project managers to quickly find qualified candidates. Its resilient architecture ensures that all key actions (creating projects, editing profiles, uploading CVs, and applying to opportunities) function even with unstable or intermittent internet connectivity, thanks to robust local caching, outbox queues, and automatic synchronization on reconnect.

Beyond facilitating collaboration, TalentBridge offers universities and project leaders a powerful analytics layer that transforms activity data into actionable insights. The platform tracks engagement patterns, skill demand trends, inactive users, feature usage frequency, and application behaviors across majors. These insights support informed academic decisions, optimize opportunity distribution, and strengthen institutional oversight. By merging reliable offline access, smart talent matching, and real-time engagement analytics, TalentBridge delivers a modern, data-driven solution for improving student collaboration and visibility.

As for proposed revenue, the app will remain free to ensure accessibility for both students and professors, while generating revenue through targeted ads and sponsorships from companies offering courses, internships, or tools relevant to students, as well as through voluntary donations from users and institutions who value the platform’s role in connecting talent with opportunities.




## 2 Micro-optimizations


### 2.1 Flutter Micro-optimizations:

- Remove unused resources. By applying dart fix, all unused imports are being eliminated. We did so by executing dart fix --apply. We also removed all unsued images and icons. A snippet of the result is shown below:


<div align="center">
  <img width="500" height="600" alt="analytics_pipeline_diagram" src="https://github.com/user-attachments/assets/a5b1298d-e774-4308-880d-b36cf30e3ecd" />
</div>

- SearchDebounceStabilization (CPU Debounce Optimization)
Micro-optimization designed and implemented within Search state (_onQueryChanged) to reduce redundant filtering and widget rebuilds triggered by rapid keystrokes. A 300 ms Timer.debounce was added to batch state updates, prevent CPU overuse, and avoid excessive event and rebuild execution while preserving existing caching and eventual connectivity support.

<div align="center">
<img width="516" height="480" alt="image" src="https://github.com/user-attachments/assets/1ab7fd6b-9e7a-45ab-a1c4-9c8d0319d1af" />
</div>

- RecentSearchResultsCache (Local Storage Fallback Optimization)
Micro-optimization designed and implemented using local storage (SharedPreferences) in SearchLocalCache. This adds resilience when Firestore returns empty results, enabling instant retrieval of the last non-empty search result batch across app sessions without altering backend query structure or thread orchestration logic.

<div align="center">
<img width="611" height="803" alt="image" src="https://github.com/user-attachments/assets/dbf368b8-8008-4e0f-a2a0-4d48ffc000cc" />
</div>

<div align="center">
<img width="473" height="710" alt="image" src="https://github.com/user-attachments/assets/e694efae-79dd-4081-95d8-9c010f75659e" />
</div>

- Proper use of lifecycle methods

In order to avoid memory and energy leaks that may affect performance, we cancel stream subscriptions and close Hive boxes once they are not longer necessary.

As shown in the image below, The ref.onDispose() callback ensures that when the CVUploadNotifier is no longer needed (e.g., when navigating away or the app closes), it cancels the connectivity stream subscription (_subscription?.cancel()) and closes the Hive box (_box?.close()). Without this cleanup, the stream would continue listening for connectivity changes indefinitely, consuming memory and potentially causing crashes, while the Hive box would remain open, holding onto resources unnecessarily.

<div align="center">
<img width="1000" height="800" alt="image" src="https://github.com/user-attachments/assets/35854b55-f9ae-4cfb-a611-dac9717e5872" />
</div>



### 2.2 Kotlin Micro-optimizations:

## 2.2.1 Profiling Before Micro-optimizations

This section documents the baseline performance of the *Talent Bridge* application before applying any micro-optimizations. Two main Android Studio Profiler tools were used:

- **Track Memory Consumption (Java/Kotlin Allocations)**
- **View Live Telemetry (real-time CPU, memory and thread activity)**

The goal of this profiling session is to identify memory usage patterns, CPU load behavior, and internal component activity to establish a measurable baseline for comparison after the optimization phase.

---

## Evidence – Profiling Screenshots

### **Track Memory Consumption Analysis**

#### **Memory Usage Timeline**
<p align="center">
  <img src="https://github.com/user-attachments/assets/cd898e26-e040-4f09-ba94-076d5ea97cf4" width="85%">
</p>

#### **Allocation Size Tree Visualization**
<p align="center">
  <img src="https://github.com/user-attachments/assets/7b90e6c5-b5f1-4cc3-8cfd-ea8e37b25424" width="85%">
</p>

---

### **View Live Telemetry Analysis**
<p align="center">
  <img src="https://github.com/user-attachments/assets/5c55ae09-5ea5-4412-8bdd-6ff07c484e1a" width="85%">
</p>

---

## A. Memory Profiling – Track Memory Consumption

Memory behavior aligns with what is typically expected in Jetpack Compose applications, where a significant portion of memory is used by internal UI tree structures. Several relevant insights were identified:

### 1. Total Memory Usage
- **Total Memory:** ~431–436 MB  
- **Java Heap:** ~27–37 MB  
- **Native Heap:** ~217–254 MB  
- **Graphics:** ~79–103 MB  

Native memory is the largest contributor to overall usage, primarily due to Compose’s rendering and graphics pipeline.

### 2. Classes With the Highest Allocation Counts
Most frequent allocations come from internal Compose structures:

- `SemanticsNode`
- `LayoutNode`
- `InnerNodeCoordinator`
- `MeasurePassDelegate`
- `MutableVector`
- `ArrayList` / `LinkedHashMap$Entry`

These patterns indicate:
- Frequent recompositions,
- Continuous layout measurement,
- Dynamic updates in Compose’s UI tree.

### 3. Allocation / Deallocation Behavior
- No evidence of memory leaks.
- Deallocations scale proportionally with allocations.
- Timeline shows recurring peaks—consistent with intensive UI interactions such as scrolling or screen changes.


---

## B. Live Telemetry – CPU & Thread Activity

Real-time telemetry helps illustrate how the app behaves under normal usage.

### 1. CPU Usage
- CPU fluctuates between **20% and 70%**, with short spikes approaching **100%**.
- Spikes align with:
  - UI transitions,
  - rendering phases,
  - asynchronous data operations.

Most active threads include:
- `MainActivity`,
- `FirestoreWorker`,
- Compose runtime threads (e.g., `FrameClock`, `Choreographer`).

### 2. Thread Activity
More than **90 active threads** were recorded. These include:
- rendering threads,
- background workers,
- GC and JIT compiler threads.

While normal for a reactive UI + Firestore app, this highlights potential areas for optimization in background operations.

### 3. Real-Time Memory Behavior
- The graph displays a typical “sawtooth” GC pattern—healthy memory cleanup cycles.
- Graphics memory (~100 MB) constitutes a major part of usage, reinforcing the rendering-intensive nature of the app.

---

## C. Baseline Conclusions

1. **No memory leaks detected**, but the app exhibits high allocation activity due to Compose’s rendering pipeline.
2. **Native and graphics memory dominate usage**, showing the UI layer is the main performance driver.
3. **CPU usage spikes** suggest possible inefficiencies during navigation, scrolling, and dynamic content updates.
4. **Compose internal structures produce most allocations**, expected but improvable via:
   - reducing unnecessary recompositions,
   - stabilizing state,
   - optimizing list rendering.
5. Overall, **the app is stable but has clear optimization opportunities**:
   - Improve recomposition efficiency,
   - Minimize heavy work on the main thread,
   - Optimize Firestore and ViewModel operations,
   - Reduce graphical overhead where possible.

This baseline will serve as the reference point for evaluating the effectiveness of the micro-optimizations applied in the next phase.


### 2.2.2 Micro-optimizations



### **FirestoreSearchRepository.kt – Code Before Micro-optimizations** ( Juan Diego Lozano)

#### **Part 1**
<p align="center">
  <img src="https://github.com/user-attachments/assets/4d2e3f8c-4306-43e7-98a0-12478939a6ab" width="70%">
</p>

#### **Part 2**
<p align="center">
  <img src="https://github.com/user-attachments/assets/d5d94702-aad0-48f9-9f4e-bdb0d83e41ed" width="70%">
</p>

#### **Part 3**
<p align="center">
  <img src="https://github.com/user-attachments/assets/4e24f9e1-52d6-4c15-ae6b-e687249e755c" width="70%">
</p>

#### **Part 4**
<p align="center">
  <img src="https://github.com/user-attachments/assets/9f4c4913-002d-4c31-89e3-51c4052b55f3" width="70%">
</p>

#### **Part 5**
<p align="center">
  <img src="https://github.com/user-attachments/assets/67fcd6c0-c4cd-4796-a574-7232498690d3" width="70%">
</p>

### **FirestoreSearchRepository.kt – Code After Micro-optimizations** ( Juan Diego Lozano )

#### **Part 1**
<p align="center">
  <img src="https://github.com/user-attachments/assets/5aa06ea1-2cf0-4f6c-be6f-4a9d7a687fc1" width="70%">
</p>

#### **Part 2**
<p align="center">
  <img src="https://github.com/user-attachments/assets/fefdcb00-8708-4a9c-811f-79f4df0975ea" width="70%">
</p>

#### **Part 3**
<p align="center">
  <img src="https://github.com/user-attachments/assets/493d2f91-77cc-4504-add6-6cbbc563b352" width="70%">
</p>

#### **Part 4**
<p align="center">
  <img src="https://github.com/user-attachments/assets/a5980096-e8ca-4134-88e8-351b47264729" width="70%">
</p>

#### **Part 5**
<p align="center">
  <img src="https://github.com/user-attachments/assets/4df44b81-f63e-4473-bb0c-23b9020ceefb" width="70%">
</p>

### **Optimizations Applied**

1. **Eliminated Object Instantiation Inside Loops**  
   Replaced chained functional operations (`map`, `filter`, `sortedWith`) with explicit loops using `ArrayList` with pre-allocated capacity.  
   This eliminates 4–5 intermediate collection allocations per search operation.

2. **Replaced Functional Operations with Basic Data Structures**  
   Converted operations like `asSequence().filter().map().sortedWith()` to basic `ArrayList` with explicit `for` loops, avoiding iterator overhead and intermediate collections.  
   **Impact:** ~60% reduction in memory allocations.

3. **Eliminated Unnecessary Set Conversions**  
   Removed `user.skills.toSet()` calls inside nested loops, replacing with direct linear search using early termination (`break`).  
   **Impact:** Eliminates hundreds of `Set` allocations in parallel searches.

4. **Pre-allocated Collection Capacity**  
   Pre-allocated `ArrayList` capacity based on known document sizes, reducing reallocation overhead and GC pressure.

5. **Removed Iterator Overhead**  
   Replaced functional operations with explicit `for` loops, eliminating iterator object allocations entirely.

6. **Early Loop Termination**  
   Added `break` statements to exit loops immediately when conditions are met, reducing average iteration count by ~50%.


### **ResumeStoreEdit.kt – Code Before Micro-optimizations** ( Manuela Lizcano )

#### **Part 1**
<p align="center">
  <img src="https://github.com/user-attachments/assets/fe4c1e8d-8618-4eff-895d-fb980fa2adaa" width="70%">
</p>

#### **Part 1**
<p align="center">
  <img src="https://github.com/user-attachments/assets/fe4c1e8d-8618-4eff-895d-fb980fa2adaa" width="70%">
</p>

#### **Part 2**
<p align="center">
  <img src="https://github.com/user-attachments/assets/f34b52fd-39ab-4b5d-a874-613dff83d65c" width="70%">
</p>

#### **Part 3**
<p align="center">
  <img src="https://github.com/user-attachments/assets/e55df52d-c2ee-4410-b9e1-019a4434f298" width="70%">
</p>

#### **Part 4**
<p align="center">
  <img src="https://github.com/user-attachments/assets/7885fb98-4c52-4584-b54f-2584bf7cc124" width="70%">
</p>


### **ResumeStoreEdit.kt – Code After Micro-optimizations** ( Manuela Lizcano )

#### **Part 1**
<p align="center">
  <img src="https://github.com/user-attachments/assets/b3695e02-3ff6-4d4d-a74e-f501f7e7c32b" width="70%">
</p>

#### **Part 2**
<p align="center">
  <img src="https://github.com/user-attachments/assets/b72aa7c6-7b04-42c1-a78f-fa9f20d8b576" width="70%">
</p>

#### **Part 3**
<p align="center">
  <img src="https://github.com/user-attachments/assets/42ef5f14-519c-4f61-b3bd-316a9cc9eb01" width="70%">
</p>

#### **Part 4**
<p align="center">
  <img src="https://github.com/user-attachments/assets/f50808fa-ecbe-4849-bc56-8cd1242735dd" width="70%">
</p>

### Performance Optimizations

1. **Eliminated unnecessary object instantiation in loops**
- In applyLocalEdit() it was eliminated String allocations in JSON cloning. The new approach uses an iterator to copy keys and values directly, removing intermediate strings and reducing allocations of resumes. 

2. **Replaced functional chain operations with explicit loops**
- In getPendingEdits(), replaced the mapNotNull chain with an explicit for loop and a pre-allocated ArrayList(queueArray.length()). This removes the iterator and intermediate list allocations produced by mapNotNull, reducing allocations per call. This was achieved with converting `(0 until queueArray.length()).mapNotNull { ... }` operations in `getPendingEdits()` and `getPendingDeletes()` to explicit `for` loops with pre-allocated `ArrayList(capacity)`.
- Impact: Reduced collection allocations by ~50%

3. **Pre-allocated collection capacity**
- In getPendingDeletes(), it was replaced mapNotNull with an explicit loop and a pre-allocated list. This avoids intermediate collections when reading the delete queue, reducing memory overhead. This was achieved with `ArrayList(queueArray.length())` with known capacity to minimize reallocation
- Impact: Reduced collection allocations by ~50%






- TODO
- TODO

## 3. BQ's answered in this Sprint

### 3.1 Daniel
TODO

### 3.2 David
What is the average time it takes for a Professor/Leader to change an application status from "Received" to "Accepted"?

### 3.3 Mariana
#### What is the percentage of search queries that return "0 results," and what are the specific keywords associated with those dead ends?

Designed and implemented **search analytics instrumentation in the Search (People) screen** to measure the rate and causes of failed searches. Every executed query is logged to a **flat Firestore collection named `search_logs`**, storing:  

- `query` → normalized search string,
- `resultsCount` → number of users returned,
- `createdAt` → server timestamp generated by Firestore,
- `project_id` → project being searched,
- `project_user_id` → creator of the referenced project,
- `authorId` & `authorName` → metadata of the comment/search author,
- `text` → raw query text for context.

When `resultsCount == 0`, the log is marked with **`zero_results: true`**, identifying dead-end searches. In parallel, the Search view emits a **GA4 Firebase Analytics event `search_people`**, including parameters for `query` and the boolean `zero_results` flag, enabling validation in the Firebase Console.  

For professors and evaluators, results can be inspected in two ways: (1) **Firebase Analytics → Realtime dashboards**, where `search_people` events (including `zero_results=true`) appear within seconds–minutes, and (2) **Firestore → `search_logs` history**, which persists permanently and syncs across sessions using Firestore’s **eventual connectivity mechanism** (offline logs sync when internet is restored).  

The implementation avoids nested schemas to keep future analytical queries simple. Zero-result rates can later be computed by aggregating: (# of logs where zero_results == true) / (total search logs) 


Finally, the approach ensures durability of analytics signals without disrupting navigation, cached suggestions, or Firestore structure.



<div align="center">
<img width="1000" height="600" alt="image" src="https://github.com/user-attachments/assets/c76fb4f6-df84-4343-a9af-15ce1dd88741" />
</div>

<div align="center">
<img width="378" height="710" alt="image" src="https://github.com/user-attachments/assets/1d779806-947b-4044-9f9e-d58fc11e1e52" />
</div>

### 3.4 Juan Diego

Saved vs. Applied: What is the conversion rate of the "Save for Later" bookmark feature? (i.e., Do students actually come back to apply, or is it a graveyard for projects?) 

### 3.5 Manuela
TODO

### 3.6 Maria Paula
TODO

## 4. List of all features (including those implemented in this Sprint)

### 4.1 Daniel
TODO

### 4.2 David

Previous implemented feaures:

| Description | Type of feature |
|-------------|------------------|
| Taking picture with camera for profile | Feature that uses a sensor |
| Notifies the user when connectivity is lost | Context aware feature • Eventual Connectivity |
| Shows the real projects from the DB in the main feed | External service • Caching • Eventual Connectivity |
| The user is able to apply to a project | External service • Eventual Connectivity • Local Storage • Concurrency |
| A project manager is able to accept the application of a user or student | External service |
| By using Firebase and Firestore, we are able to see the skills of accepted projects in any given period of time | Business Question |
| BQ: What Majors apply to the most amount of Projects for a given Semester? | Business Question |
| Local Files: App icon stored locally | Local Storage |
| Hive: Stores project applications to send when connectivity returns | Local Storage • Eventual Connectivity |
| Relational DB: Majors stored in SQLite | Local Storage |
| CachedNetworkImage for profile pictures in main feed | Caching |
| CachedNetworkImage for credit pictures | Caching |
| LRU Cache for credits view information | Caching |
| Isolates: Download all CVs in a single ZIP | Concurrency |
| Future (handler + async/await) to send multiple CVs to Firestore | Concurrency |
| Future with handler to download any CV | Concurrency |
| Stream to respond to connectivity changes | Concurrency • Eventual Connectivity |
| Future to delete project applications from queue | Concurrency • Eventual Connectivity |
| Main Feed works offline through Firebase caching + image caching | Eventual Connectivity • Caching |
| Sending project application with queue + Hive + stream monitoring | Eventual Connectivity • Local Storage • Concurrency |
| Sending CVs via queue + Hive + stream monitoring | Eventual Connectivity • Local Storage • Concurrency |
| Credits View cached to work offline | Eventual Connectivity • Caching |

Feature implemented for this Sprint:

In order to use Concurrency, Local Storage and Eventual connectivity, the new feature will allow the user to upload Portfolios into Firebase. It will use Hive (Local Storage) to create a queue of portfolios to send when connectivity is regained (Eventual Connectivity) for them to be sent asynchronously (Concurrency). 

### 4.3 Mariana
## Mariana Ortega 

| No. | Feature Description                                                                                                            | Type of Feature                                  | Technical/Analytical   Contribution                                                                                                                                                                                                                                              | View or Module Implemented   In                                                     |
|-----|--------------------------------------------------------------------------------------------------------------------------------|--------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------|
| 1   | Login into the app                                                                                                             | Authentication / General App Component           | Implemented secure login using Firebase Authentication, validating   user credentials and updating lastLoginAt timestamp in Firestore. Supports analytic events for user   engagement tracking.                                                                                  | Login Screen                                                                        |
| 2   | Sign up into the app                                                                                                           | Authentication / General App Component           | Enables new account creation via Firebase Authentication, creating a   Firestore document in the users collection with default fields and linking to analytics events   (signup).                                                                                                | Sign Up Screen                                                                      |
| 3   | Creation of users and events in Firestore   database                                                                           | External Service / Business Question             | Integrated Firebase   Firestore as an external cloud backend to store   user profiles and analytics events (login, signup,   portfolio_update).   These events feed the analytic pipeline answering Type-2 questions.                                                            | FirebaseService (Facade)                                                            |
| 4   | Credits view of the app                                                                                                        | General App Component                            | Designed and implemented a simple Credits screen displaying team and   project information following the app’s visual identity.                                                                                                                                                  | Credits Screen                                                                      |
| 5   | Search view (UI)                                                                                                               | General App Component / Smart Feature            | Implemented a semantic   search system allowing project leaders to find   students based on skills similarity. Uses fuzzy matching to rank users   dynamically and runs ranking logic concurrently to maintain smooth UI.                                                        | Search Screen                                                                       |
| 6   | Analytic Pipeline (Events, Users, Analytics)                                                                                   | Type-2 Business Question / External Service      | Built an Analytics   Pipeline using Firebase Analytics + Firestore. It   records events, links them with authenticated users, and answers business   questions such as:"How many students haven’t logged into the app in the   last 30 days, and what majors do they belong to?" | Analytics Dashboard / Login Screen                                                  |
| 7   | Firebase Services integrated into a Façade   pattern                                                                           | Design Pattern / Architectural                   | Implemented the Façade   pattern (firebase_service.dart) to centralize Firebase interactions (Auth, Firestore,   Analytics). This abstraction hides SDK complexity from UI components and   enforces a clean architecture.                                                       | Service Layer                                                                       |
| 8   | Event Logging System                                                                                                           | Smart Feature / Type-2 Analytics                 | Added centralized logging of user events   into Firestore’s events   collection (uid, type, timestamp). These logs enable behavioral analytics and time-based   queries across users.                                                                                            | FirebaseService / Analytics Pipeline                                                |
| 9   | Business Question: “How many students   haven’t logged into the app in the last 30 days, and what majors do they   belong to?” | Type-2 Business Question                         | Implemented analytic tracking for login   events (users.lastLoginAt).   Data stored in Firestore allows grouping inactive users by major and   identifying low-engagement academic groups.                                                                                       | Analytics Dashboard / Login Screen                                                  |
| 10  | Local Cache for User Profile Data                                                                                              | Eventual Connectivity Strategy / Local   Storage | Implements a "Local   then remote" strategy 1to ensure the User   Profile is available offline 2by saving the entire UserEntity as JSON 3in SharedPreferences4.                                                                                                                  |                                  UserLocalCache / UserProfile View                  |
| 11  | Local Cache for User Profile Pictures                                                                                          | Local Fallback Strategy / Caching                | Uses a "Local   fallback to remote" strategy with CachedNetworkImageProvider and SharedPreferences to cache the   profile picture URL and image                                                                                                                                  |                                                      UserPfpCached                  |
| 12  | Local Cache for Search Results                                                                                                 | Eventual Connectivity Strategy / Caching         | Stores the last search results (SearchUserSummary) in SharedPreferences10. Displays them as "Last   results (cached)" when Firestore is   unavailable                                                                                                                            |                                                      SearchLocalCache / Search View |
| 13  | Concurrency for Local Operations                                                                                               | Concurrency / Multithreading                     | Uses Future and async/await in saveUser(), getUser(),   and _load() (User PFP)   to perform I/O operations (like disk reads/writes from SharedPreferences) asynchronously,   preventing UI blocking                                                                              |                                                      UserLocalCache / UserPfpCached |
| 14  | Time to First Content (TTFC) Metric Tracking                                                                                   | Type-1 Business Question / Performance           | Implemented logic to measure the time it   takes for the first content to appear on the Home, Projects, People (Search),   and Profile screens.                                                                                                                                  |              Projects,   People (Search), Profile, Home Views                       |
| 15  | Offline Access to User and Search Views                                                                                        | Connectivity / UX                                | Enables offline access to UserProfile and Search   views by relying on the locally saved user data 18and cached search results/avatars 19 when there is no internet connection.                                                                                                  |                                  UserProfile   View / Search View                   |
| 16 | Commenting on a Project Post | **View / Functionality** | Implemented a project comment screen and persistent comment creation using a flat Firestore collection `comments` containing: `comment_id`, `authorId`, `authorName`, `createdAt`, `text`, `project_id`, `project_user_id`. | `ProjectCommentsPage` (inside search flow) |
| 17 | Real-time Comment Reading & Writing | **View / Functionality + Business Question Support** | Implemented Firestore filtered query `.where('project_id')`, comment submission via `.add()`, stream updates via `.snapshots(includeMetadataChanges: true)`, enabling dead-end logging through events. | `ProjectCommentsPage` |
| 18 | Local comment history persistence | **Local Storage** | Implemented `CommentsLocalHelper` for storing up to 200 most recent comments per project using SharedPreferences for fast reads without blocking. | `comments_local_helper.dart` |
| 19 | Cache of last valid non-empty People results | **Local Cache** | Cached only valid non-empty search result summaries using `SearchLocalCache.saveLastUserResults()` storing user identifiers and display names. | `search_local_cache.dart` |
| 20 | Dead-end monitoring for People search queries | **Business Question** | Injected zero-result detection in search logic, logged normalized queries with `resultsCount=0` and flagged `zero_results=true`, and dispatched analytics event `search_people` to GA4 for tracking dead ends and keywords. | `Search` → `_applySearch()` |
| 21 | Concurrency-safe async dispatch for comments | **Concurrency** | Implemented async Firestore comment writes using `Future.microtask(...)` inside `_sendComment()` to avoid UI blocking and preserve responsiveness. | `_sendComment()` |
| 22 | Firestore offline buffering & later sync for comments | **Eventual Connectivity** | Firestore writes persist offline when unavailable and sync later, preserving comments without requiring new indexes or breaking persistence logic. | Firestore comments backend |
| 23 | Debounce processing for heavy search + comments retrieval | **Micro-Optimization** | Implemented `Timer(Duration(milliseconds: 300))` debounce to delay full search execution until typing stabilizes, lowering CPU load and avoiding rebuild cost spikes. | `Search` → `_onQueryChanged()` |


### 4.4 Juan Diego
TODO

### 4.5 Manuela
TODO

### 4.6 Maria Paula
TODO



## 5. Link to Ethics Video

[Link to Youtube](https://youtu.be/TEDR1ohXACE)


[Link to Canva](https://www.canva.com/design/DAG51RMmFiQ/DBtsYqpTH4rGhBB0RWpJLA/view?utm_content=DAG51RMmFiQ&utm_campaign=designshare&utm_medium=link2&utm_source=uniquelinks&utlId=hc0e5787986)






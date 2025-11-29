# Sprint 4 Wiki

# Link to Firebase app distribution testers group

[ isis3510-14-KT—FL-Sprint4](https://appdistribution.firebase.dev/i/9c5b2680e27e4784)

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

Now, to try and visualize the impact these micro-optimizations had in the performance of the application, we will show a before and after of the Profiling.

Before implementing the micro-optimizations:

- GUI rendering and general App Performance

![1](https://github.com/user-attachments/assets/fc44e397-f00c-49a4-95ab-a729663ac00a)


- Memory allocation 

![2](https://github.com/user-attachments/assets/62a210ec-aee3-40e4-bf45-9305b05d6206)


- Build time when changing views

![3](https://github.com/user-attachments/assets/a41b4cea-e7fd-41e6-b2d2-6484618dbde1)


After implementing the micro-optimizations:

- GUI rendering and general App Performance

![4](https://github.com/user-attachments/assets/1352b9ad-e08f-4bb0-9ddf-3cc2978b20f3)

- Memory allocation 

![5](https://github.com/user-attachments/assets/4afc9583-ab9a-43d1-a7db-21c5dbd1ab99)


- Build time when changing views

![6](https://github.com/user-attachments/assets/08ffae37-7ae8-45a6-91fe-2faafd9732bd)


As we see in the images above, the micro-optimizations had a huge impact in the performance of our app, particularly in the GUI rendering and build time.


# 2.2 Kotlin Micro-optimizations:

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
   String allocations in JSON cloning were eliminated. The new approach uses an iterator to copy keys and values directly, removing intermediate strings and reducing allocations of resumes. 

2. **Replaced functional chain operations with explicit loops**
   Replaced the mapNotNull chain with an explicit for loop and a pre-allocated ArrayList(queueArray.length()). This removes the iterator and intermediate list allocations produced by mapNotNull, reducing allocations per call. This was achieved with converting `(0 until queueArray.length()).mapNotNull { ... }` operations in `getPendingEdits()` and `getPendingDeletes()` to explicit `for` loops with pre-allocated `ArrayList(capacity)`.
- Impact: Reduced collection allocations by ~50%

3. **Pre-allocated collection capacity**
   Replaced mapNotNull with an explicit loop and a pre-allocated list. This avoids intermediate collections when reading the delete queue, reducing memory overhead. This was achieved with `ArrayList(queueArray.length())` with known capacity to minimize reallocation
- Impact: Reduced collection allocations by ~50%


### **SearchViewModel.kt – Code Before Micro-optimizations** ( Manuela Lizcano )

#### **Part 1**
<p align="center">
  <img src="https://github.com/user-attachments/assets/99a9cc4f-1fc9-4655-b9cc-5c3e25a0bbdf" width="70%">
</p>

#### **Part 2**
<p align="center">
  <img src="https://github.com/user-attachments/assets/229d5d60-c5e5-4c94-aee6-4f91d48ad2d0" width="70%">
</p>

#### **Part 3**
<p align="center">
  <img src="https://github.com/user-attachments/assets/81e1818e-ebbb-4a57-b366-9ebdb2ae01a5" width="70%">
</p>

#### **Part 4**
<p align="center">
  <img src="https://github.com/user-attachments/assets/0fa2d177-a40a-4974-b8c5-15e382883c39" width="70%">
</p>


### **SearchViewModel.kt – Code After Micro-optimizations** ( Manuela Lizcano )


#### **Part 1**
<p align="center">
  <img src="https://github.com/user-attachments/assets/976a3e17-5942-4d1e-8b5a-869acd21a669" width="70%">
</p>

#### **Part 2**
<p align="center">
  <img src="https://github.com/user-attachments/assets/9a059bef-de02-4a26-91d0-5291c3417cf6" width="70%">
</p>

#### **Part 3**
<p align="center">
  <img src="https://github.com/user-attachments/assets/0b3ed197-f66f-4877-b429-871fcab693da" width="70%">
</p>

#### **Part 4**
<p align="center">
  <img src="https://github.com/user-attachments/assets/70193129-5e15-4824-9b04-4ce06433dbb9" width="70%">
</p>

### Performance Optimizations

1. **Input Parsing**
   It was replaced the split(Regex("[, ]+|,+")).map { it.trim() }.filter { it.isNotEmpty() } with a manual character-by-character loop that builds results in a pre-allocated ArrayList. This eliminated intermediate lists which ultimately helped to reduce the allocations. 

2. **Search term parsing**
  For parsing terms, replaced the Regex split chain with a single-pass parsing loop that trims and filters inline, writing directly to a pre-allocated list. This improves efficiency for each search operation.

3. **User list conversion**
  For user list conversion, replaced cachedEntities.map { it.toUser() } with an explicit loop using ArrayList<User>(cachedEntities.size). This pre-allocates capacity and avoids reallocations when converting entities to user objects.
-Impact: Reduced reallocation overhead by ~60%

4. **Search ranking**
  Created pre-allocated lists for ranking and results, optimized nested loops with early termination, and pre-computed displayName.lowercase() outside inner loops. This removes sequence iterator overhead and multiple intermediate collections, and reduces iterations by about 50% via early breaks.

5. **Search filtering**
   Replaced a sequence chain with an explicit loop, removing iterator overhead and intermediate collections.

### **studentFeedScreen.kt – Code Before Micro-optimizations** ( María Paula Murillo )

#### **Part 1** 
<p align="center">
  <img width="787" height="210" alt="image" src="https://github.com/user-attachments/assets/6da1659d-9be9-4203-a040-5f8fb577eb2b" />
</p>

#### **Part 2**
Did not existed before

#### **Part 3**
<p align="center">
  <img width="1060" height="586" alt="image" src="https://github.com/user-attachments/assets/e2098764-2da6-486c-8215-0af863653419" />
</p>

### **Part 4**
Did not existed before

### **Part 5**
Did not existed before


### **studentFeedScreen.kt – Code After Micro-optimizations** ( María Paula Murillo )

#### **Part 1** 
<p align="center">
<img width="1073" height="495" alt="image" src="https://github.com/user-attachments/assets/3b832316-8f85-4c6f-b01a-d36297b9d3c2" />
</p>

#### **Part 2** 
<p align="center">
<img width="947" height="507" alt="image" src="https://github.com/user-attachments/assets/bf2da4f1-edaf-4b03-b2bb-b39ae6599ebd" />
</p>

#### **Part 3** 
<p align="center">
<img width="1126" height="719" alt="image" src="https://github.com/user-attachments/assets/55926688-d0f1-4db5-8562-cdcaf0930b5c" />
</p>

#### **Part 4** 
<p align="center">
<img width="1102" height="547" alt="image" src="https://github.com/user-attachments/assets/5813c835-9a2d-4aaa-aaab-2a527a1e394e" />
</p>

#### **Part 5** 
<p align="center">
<img width="809" height="440" alt="image" src="https://github.com/user-attachments/assets/946d4c00-c3cf-4033-824a-7d52733b7c83" />
</p>

## Optimizations Applied

### Eliminated Repeated Flow Collection Inside Item Rendering
Removed the per-item collection of `appliedProjectIds` inside the `LazyColumn` item lambda and replaced it with a single `collectAsState()` call at the top-level composable.  
**Impact:** Avoids creating a new State/collector for every visible project card during recomposition, reducing allocation churn and unnecessary recompositions while scrolling.

### Precomputed Stable UI Models for Project Cards
Introduced a `ProjectCardUi` data class and a memoized `projectCards` list built with `remember(projects, savedIds, appliedIds)`.  
**Impact:** Moves string formatting (`prettySince`, `subtitle.orEmpty()`), boolean flag computation (`saved`, `applied`), and ID lookups out of the hot item-rendering path, so these values are calculated once per list update instead of on every recomposition.

### Eliminated Redundant Containment Checks Per Recomposition
Replaced repeated `savedList.map { it.id }.toSet()` and `appliedProjectIds.contains(...)` calls inside the item body with a single `savedIds` set and `appliedIds` set computed upstream and reused when building `projectCards`.  
**Impact:** Cuts down on per-item set/collection work, reducing CPU time and intermediate allocation overhead during list updates.

### Improved List Rendering Stability With Explicit Keys
Kept explicit stable keys (`key = { it.id }`) while switching the `items` block to use `projectCards` rather than the raw `projects` list.  
**Impact:** Ensures Compose can efficiently reuse LayoutNodes for project cards, minimizing churn in internal UI tree structures (`LayoutNode`, `SemanticsNode`) that were dominating allocation counts in the profiler.

### Reduced Work Inside the LazyColumn Lambda
Refactored the `LazyColumn items { ... }` block so it simply reads precomputed fields from `ProjectCardUi` and delegates actions to the ViewModel.  
**Impact:** The item lambda now performs minimal work (no date math, no list transformations, no set lookups), which lowers per-frame CPU usage during fast scrolling and reduces pressure on the Compose runtime.

## 2.2.3 Profiling After Micro-optimizations

#### **Memory Usage Timeline**
<p align="center">
  <img src="https://github.com/user-attachments/assets/0a7fe57b-5176-49fe-9243-6a7db16674cd" width="85%">
</p>

#### **Allocation Size Tree Visualization**
<p align="center">
  <img src="https://github.com/user-attachments/assets/30b34308-c764-4e4e-a88e-1ffd92250961" width="85%">
</p>

---

### **View Live Telemetry Analysis**
<p align="center">
  <img src="https://github.com/user-attachments/assets/f8119513-10b9-4c81-8ba0-70e03a9a1995" width="85%">
</p>

The profiling results collected after applying the micro-optimizations show clear and measurable improvements in CPU behavior, memory stability, and allocation pressure. Overall, the performance of the Talent Bridge application became more predictable, more efficient, and significantly less resource-intensive during intensive operations such as search, filtering, and Firestore data processing.

### CPU Behavior

-After the optimizations, CPU usage became substantially more stable. The CPU timeline now remains mostly within the 20–40% range, with far fewer spikes approaching 80–100%. This improvement indicates that expensive operations were successfully removed from critical paths—especially within loops previously using chained functional operations (map, filter, sortedWith).
The main application thread shows noticeably fewer activity blocks, meaning the UI thread is performing less work and avoiding unnecessary recompositions. This translates to smoother UI interactions, faster screen transitions, and reduced jank during operations involving large datasets.

### Memory Consumption

-Memory usage also shows meaningful improvement. Before optimization, total memory usage fluctuated between 431–568 MB, with significant portions attributed to native memory and graphics memory due to Compose rendering and object churn. After optimization, memory usage became more stable, and the baseline decreased by approximately 40–60 MB.
The memory graph now displays smoother curves and fewer abrupt jumps, which indicates that the application is generating fewer short-lived objects and placing less pressure on the garbage collector. Graphics memory also grew at a slower rate, reflecting reduced UI invalidations and recomposition cycles.

### Memory Allocations and Heap Analysis

The number of Java/Kotlin allocations dropped significantly. Previously, the profiler recorded large counts such as:

byte[]: 780k+ allocations

String: 80k+ allocations

Numerous Compose internal structures with 30k–40k+ allocations each

After optimization, the allocation timeline became much lighter, and the overall allocation volume was drastically reduced. This change is due from removing chained functional operations in performance-critical paths, eliminating repeated toSet() calls inside nested loops, pre-allocating ArrayList capacity to reduce resizing and using early termination (break) to avoid unnecessary iterations.

The allocation tree visualization confirms that fewer methods contribute disproportionately to memory churn, and heavy hotspots (especially from Compose and Firestore workloads) are now noticeably reduced.

### Stability of Runtime Behavior

Overall, the memory and CPU timelines after optimization show a much more stable runtime environment. The application maintains a consistent memory footprint and avoids aggressive garbage collection cycles. CPU load is smoother and remains within an optimal band during user interactions and search operations.
This improvement reflects a substantial reduction in object churn, iterator overhead, and unnecessary recomposition work in the UI layer. The optimizations successfully transformed the search and ranking workflows into more efficient, loop-based algorithms that minimize allocations and reduce computational cost.

### Conclusion

The micro-optimizations produced significant performance gains across CPU usage, memory stability, and allocation efficiency. The application now behaves more predictably under load, with reduced overhead in both the UI layer and repository logic. These results validate the effectiveness of replacing chained functional operations with low-allocation loops, pre-allocating data structures, eliminating repeated conversions, and reducing iteration costs through early termination.


## 3. BQ's answered in this Sprint

### 3.1 Daniel

¿What is the ratio of profile descriptions generated with AI or written manually with users?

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
What percentage of users who tap “Edit profile” successfully save their changes?

### 3.6 Maria Paula
How long does it take a user to mark a contact request as reviewed?

Using the contactRequest event in Firestore, implemented for the last sprint, we save the information for the creation of the petition and the review of it.

## 4. List of all features (including those implemented in this Sprint)

### 4.1 Daniel

**Features from sprint 4**

+ Generate description for user profile with Gen AI using Firebase AI logic sdk (gemini) 

**Features from Previous sprints**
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

In order to use Concurrency, Local Storage and Eventual connectivity, the new feature will allow the user to upload Portfolios into Firebase. It will use Hive (Local Storage) to store the many types of portfolios. The eventual connectivity strategy consists of dynamically enabling / disabling the feature with a good user ui message when the connectivity is enabled or disabled.  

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

## Features from Sprint 2, 3 and 4

| # | Feature | Description |
|---|---------|-------------|
| 1 | Apply to a Project | Allows a user to apply to a project directly from the feed. The app updates the project’s application list in Firestore and shows immediate UI feedback (“Applied”). |
| 2 | Apply to a Project Offline | If the user is offline, the application is queued locally in Room. When connectivity is restored, queued applications are automatically synchronized with Firestore. |
| 3 | View Project Feed | Displays all available projects retrieved from Firestore. Supports live updates and reactive UI states (loading, error, isOffline). |
| 4 | View Project Feed Offline | When the device has no internet connection, the app loads the last 5 cached projects from Room, ensuring the feed remains functional offline. |
| 5 | View Student Feed | Displays the public student profiles retrieved from Firestore, allowing users to explore potential collaborators. |
| 6 | View Student Feed Offline | When offline, the app loads the last 5 cached student profiles stored locally in Room, keeping the UI consistent. |
| 7 | Save Projects as Favorites | Users can save or unsave projects. Favorite projects are stored locally in Room and remain accessible offline. |
| 8 | Take Profile Picture | Integrates the device’s camera to capture a new profile picture and upload it to Firebase Storage. The image URL is updated in the user’s Firestore profile. |
| 9 | Upload and Get Profile Picture | Retrieves the user’s profile picture from Firebase Storage and displays it in the app. The image is stored locally to reduce load times. |
| 10 | Get Current User’s Profile | Fetches and displays the user’s personal data (name, major, contact info) from Firestore in the profile section. |
| 11 | Connectivity Status Notification | Uses a reactive connectivity observer to detect when the internet connection is lost or restored, notifying the user with a visual message. |
| 12 | Business Question – Empty Fields in Profiles | Identifies users with incomplete profiles by tracking which profile fields are empty. Helps evaluate data completeness in the user base. |
| 13 | Business Question – Majors in Applied Projects | Tracks which majors most frequently appear in projects receiving applications. Implemented via Firebase Analytics (`project_application` event). |
| 14 | Comment Functionality | Enables users to add and view comments on projects. Comments are stored in Firestore and can be refreshed in real time to foster discussion around each project. This was implemented using local storage.  |
| 15 | Business Question – Saved vs. Applied | “Saved vs. Applied: What is the conversion rate of the ‘Save for Later’ bookmark feature?” Measures how often students who bookmark a project later return to submit an application. |
| 16 | Comment Bottom Sheet | Implements a bottom-sheet UI for comments, displaying the comment list and an input field without leaving the current screen, improving usability and focus. |
| 17 | Micro-optimization | Applied a micro-optimization.  |


### 4.5 Manuela 


### Features from Sprint 2, 3 and 4

| # | Feature | Description |
|---|---------|-------------|
| 1 | Upload Multiple CVs for a Student | Allows attaching several resumes (e.g., EN/ES) per student and stores metadata; uploads are queued if offline. |
| 2 | Delete a CV from a User | Removes a selected resume and enqueues the delete to Firestore/Storage when connectivity returns. |
| 3 | Pop-up While Working Offline | Shows an offline dialog informing that edits are saved locally and will auto-sync on reconnect. |
| 4 | Search Students Based on Their Skills | Multi-term reactive search (parallel per term) with LRU cache and case-insensitive matching. |
| 5 | Get Profile Information of Student via External Service | Fetches a student’s public profile from Firestore and refreshes the local cache when online. |
| 6 | Get Profiles of Students Based on Skills | Queries Firestore for students matching given skills and merges results across terms. |
| 7 | (Type 2) Days Since Last Portfolio Update | On average, how many days have passed since students last updated their portfolios in the app? Implemented with Firebase Analytics. |
| 8 | (Type 3) Weekly Usage of Core Features | Among active weekly users, which core features ("Create a project", "Apply project", "Edit a profile") are used less than twice a week? Implemented with Firebase Analytics. |
| 9 | Define Sets of Rules for External Service | Defines and stores rule sets in Firestore to control how the external service behaves. |
| 10 | Creation of UI | Composable screens of the app using Jetpack Compose. |
| 11 | Persistence of Student Profiles with Sprint 3 Strategies | Local storage and cache strategies to persist profile data offline and keep it in sync when online. |
| 12 | Persistence of Student CVs with Sprint 3 Strategies | Multithreading, local storage, and caching strategies to persist CVs and synchronize them with Firestore/Storage. |
| 13 | Upload Portfolio | Allows students to upload a portfolio (e.g., PDF or URL) associated with their profile; supports offline queuing and later synchronization with Firestore/Storage. This was implemented using multithreating.  |
| 14 | Business Question – Editing profile | “What percentage of users who tap “Edit profile” successfully save their changes?" |
| 15 | Portfolio Bottom Sheet / Form | Bottom sheet or form to upload the portfolio and fill additional fields (title, description, URL, tags), improving the UX for adding portfolios. |
| 16 | Micro-optimization |  Applied a micro-optimization.  |


### 4.6 Maria Paula
| # | Feature | Description |
|---|---------|-------------|
| 1 | *Login into the app* | Authentication flow allowing users to log into the application. |
| 2 | *Sign up into the app* | User registration flow for account creation. |
| 3 | *Generation of sign-in and log-in events in Firestore* | Creates analytics and tracking events in Firestore documenting authentication behavior. |
| 4 | *Authentication with Singleton Pattern* | Implements authentication using a singleton architecture to ensure a single shared instance across the app. |
| 5 | *Screen View By Major* | Feature supporting Type 2 Business Question by filtering initiatives or users based on academic major. |
| 6 | *Log out and Credits Navigation* | Navigation logic enabling logout and access to credits screen. |
| 7 | *Student and Leader Feed – Initiative Detail UI* | Displays the combined student and leader feed with detailed initiative UI views. |
| 8 | *Offline Search* | Enables offline search by filtering cached student data from Room (`FeedStudentDao`), matching both skills and names without requiring connectivity. |
| 9 | *Student Feed (Offline)* | When no internet connection is available, the app loads the last cached student profiles from Room to ensure offline functionality. |
| 10 | *Automatic Refresh after Reconnection* | When connectivity is restored, the ViewModel automatically re-fetches data from Firestore if the last load was offline, ensuring up-to-date results. |
| 11 | *Firebase Analytics – Profile Click Events* | Logs custom events (`student_profile_click`) when a user opens another student’s profile, including sender UID, recipient UID, and avatar presence. |
| 12 | *Skill Progress Tracking in Search* | Shows per-term progress indicators for search queries using `FirestoreSearchRepository.TermSearchProgress` updates in real time. |
| 13 | *Skill Filtering in Leader Feed* | Implements a filter dropdown that allows filtering students by skills, compatible with both Firestore online data and offline cached Room data. |
| 14 | *Contact Center View* | A dedicated screen accessible from the user profile that displays contact requests in two tabs: "Received" and "Sent". Each request shows sender/recipient, email, status, and time elapsed. |
| 15 | *Contact Request Review System* | Allows users to mark received contact requests as reviewed. This updates the `reviewed` flag and `reviewTime` in Firestore with visible status updates. |
| 16 | *Offline Contact Review Queue* | When reviewing requests offline, changes are stored locally in Room and synced to Firestore once connectivity is restored, with user notifications. |
| 17 | *Micro-Optimizations in Student Feed* | Performance improvements: hoisting Flow collection, precomputing UI models (`ProjectCardUi`), eliminating redundant checks, and reducing recomposition for better performance. |




## 5. Link to Ethics Video

[Link to Youtube](https://youtu.be/TEDR1ohXACE)


[Link to Canva](https://www.canva.com/design/DAG51RMmFiQ/DBtsYqpTH4rGhBB0RWpJLA/view?utm_content=DAG51RMmFiQ&utm_campaign=designshare&utm_medium=link2&utm_source=uniquelinks&utlId=hc0e5787986)






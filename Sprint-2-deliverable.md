# Item 1
**1. [Max 0 points] Business questions (BQs).**
List all the business questions that you will implement, in this sprint, with their respective type (and rationale if necessary). The implemented BQ should be part of the list you made for the Sprint 1 deliverable. (This is evaluated in the Wiki). Remember it is mandatory that the BQs must be implemented in the analytics system.
Note 1: “If you received some feedback about it and you had to change some questions, please leave a comment about it.”
Note 2: “You have to do this in order to enable the presentation of the Viva-Voce.”

1. What proportion of students check their notifications daily versus weekly? (Type-2) (MARIANA)
* > Metric: # users who opened notifications ≥ 1 time on a given day ÷ total users who opened notifications that week. Complement = users who only opened notifications weekly.
* > Window: Last 7 days.
* > Needs events: notification_open.



2. How many students haven’t logged into the app in the last 30 days, and what majors do they belong to? (Type-2)
* > Metric: Count of users with now - lastLoginAt > 30 days, grouped by major.
* > Window: Rolling 30 days.
* > Needs events/data: login event (or maintain users.lastLoginAt). User profile with major.



3. What is the average session length for first-time users versus returning users? (Type-2)
* > Metric: Mean duration of (session_end - session_start) for each cohort.
* > Window: Last 14 days.
* > Needs events: session_start, session_end (or pair of app_foreground/app_background), User cohort flag (first-time vs returning).



4. On average, how many days have passed since students last updated their portfolios in the app? (Type-2)
* > Metric: Average of now - lastPortfolioUpdateAt per user.
* > Window: Last 30 days.
* > Needs events/data: portfolio_update event (or maintain users.lastPortfolioUpdateAt).


5. Which optional profile fields (LinkedIn link, GPA, skills tags) are left unfilled most often by students? (Type-3)
* > Metric: % of users with empty fields: linkedinUrl, gpa, or skills (each reported separately).
* > Window: Snapshot (updated weekly).
* > Needs data: Read from users/{uid}; no extra event if already persisted.


6. Which views of the mobile app represent 80% or more of the usage time weekly? (Type-3)
* > Metric:Sum of durationMs per screen, sorted descending; compute cumulative % until reaching ≥ 80%.
* > Window: Last 7 days.
* > Needs events: screen_view with durationMs (or derived from screen_enter/screen_leave).





# Item 2
**2. [Max 5 points] Analytics pipeline (AP).**
Describe and deliver a diagram of your design of your analytics stack/pipeline. (This is evaluated in the Wiki)

## Analytics Pipeline (AP)

During Sprint 2, we designed our **Analytics Pipeline (AP)** to collect, store, and analyze app usage data from both **Flutter** and **Kotlin** apps. This design allows us to answer our selected **Business Questions (BQs)** while relying on external services like **Firestore** and **Firebase Performance**.  

The pipeline balances **simplicity** (easy to implement within a sprint) and **scalability** (it can grow into BigQuery + dashboards later).



### Goal
The goal of our pipeline is to:
- Capture **reliable user and system events** in a structured way.
- Link these events with the **Firebase Authentication `uid`** so that every metric can be tied back to a user’s profile without logging personal information.  
- Store events in a **central repository (Firestore)** where they can be queried for metrics.  
- Use these events to compute answers to the BQs and present them in **visualizations** (charts, tables) in our deliverables.

This ensures that the data we collect is **actionable, consistent, and privacy-compliant**.


### Identity & Privacy
- Every event includes the **Firebase Auth `uid`** (unique user ID).  
- We do **not log PII** like names or emails, ensuring compliance with good privacy practices.  
- A separate `users/{uid}` document keeps academic-related fields (major, GPA, skills, etc.) that are necessary to answer some BQs.  

(This separation allows us to answer questions like *“How many inactive students per major?”* without exposing sensitive info)


### Event Taxonomy
We defined a minimal but complete set of events to answer our BQs. Each has:
- A **trigger** (when it fires).  
- **Fields** (what data it logs).  
- The **BQs** it supports.

| Event               | When it fires | Key fields | Used by BQs |
|---------------------|---------------|------------|-------------|
| `login`             | On user sign-in | `device{model,os}`, `appVersion` | Inactive 30d |
| `session_start`     | App foregrounds | `screen` (optional) | Avg session |
| `session_end`       | App backgrounds | `screen` (optional) | Avg session |
| `screen_view`       | When a screen is visible | `screen`, `durationMs` | Pareto 80% |
| `notification_open` | Notifications opened | `source` | Daily vs Weekly |
| `portfolio_update`  | Portfolio edited | `section` | Days since update |


### Storage Model
We store data in **Firestore**, which acts as our backend service and satisfies the requirement of using an **external service**.

- **`events` collection**:  
  - Each document = one event.  
  - Example: `{ uid, eventName, timestamp, fields }`.  
- **`users/{uid}` documents**:  
  - Persistent fields like major, skills, lastLoginAt, lastPortfolioUpdateAt.  
  - Updated whenever relevant events occur.  

This dual model (raw events + derived fields) allows both **historical analysis** (all raw events) and **fast queries** (read `users/{uid}` directly).


### Data Flow (Pipeline Diagram)

<img width="1459" height="355" alt="analytics_pipeline_diagram" src="https://github.com/user-attachments/assets/6c928e42-d70e-4094-9de9-5efcaeff1c95" />









# Item 3
**3. [Max 15 points] Architectural design (AD).**
You should provide a complete architecture design that shows us the Architecture design, architecture, and design patterns and tactics that you are going to use. To show these architecture design choices use as many diagrams as needed. Remember that all the artifacts should have a rationale that helps the reader understand the diagram. A diagram without rationale will not be valid. (This is evaluated in the Wiki)


## Architecture Style

We follow a **layered clean architecture** with **MVVM** as the main presentation pattern.  
Both apps (Flutter & Kotlin) share the **same Firebase backend**, which provides Authentication, Firestore (storage), and Analytics/Performance.  

To decouple UI from backend complexity, we use **Façade services** per platform, but both façades implement the **same API contract**.  


## Design Patterns (Final Catalog)

We implement **six design patterns** (one per teammate). Mariana owns the **Façade pattern** and implements it in both apps (Flutter & Kotlin), but it still counts as one pattern type.

| Pattern | Implementation (Flutter) | Implementation (Kotlin) | How we implement | Why it’s necessary |
|---|---|---|---|---|
| **Façade (FirebaseService)** | `lib/services/firebase_service.dart` | `core/data/firebase/FirebaseService.kt` | Wrap Firebase Auth + Firestore calls (`signIn`, `signOut`, `logEvent`, `updateLastLogin`, etc.) | Hides SDK complexity; same API across apps; UI/ViewModels never touch SDKs directly. |
| **MVVM** | `views/*` + `viewmodels/*` | `presentation/ui_screens/*` + `presentation/viewmodel/*` | ViewModels expose state; Views render it. | Separation of concerns; easier to test and debug. |
| **Use Case (Interactor)** | `lib/domain/usecases/*` | `core/domain/usecases/*` | Each business rule = small class (e.g., `LoginUser`, `LoadProjects`). | Keeps ViewModels thin; makes business logic reusable. |
| **Repository** | `lib/data/repositories/*` | `core/data/repositories/*` | Defines API to access Firestore data (`ProjectRepository`). | Stable boundary; can swap Firestore for mocks or cache later. |
| **DTO / Mapper** | `lib/data/dto/*`, `lib/data/mappers/*` | `core/data/dto/*`, `core/data/mappers/*` | Convert Firestore docs → domain models. | Avoids leaking JSON/SDK types into UI. |
| **Observer / DI** | `lib/services/event_logger.dart`, `lib/di/app_module.dart` | `core/analytics/EventLogger.kt`, `di/AppModule.kt` | Centralized logging of events; DI wires dependencies. | Guarantees telemetry consistency and testability. |



## Rationale for Each Pattern

- **Façade**: Without it, each app would have Firebase calls spread across UI/VMs. The façade centralizes access, ensures both apps log events the same way, and shields the rest of the code from SDK changes.  
- **MVVM**: Needed to keep UI simple. Flutter uses `ValueNotifier/Provider`; Kotlin uses `StateFlow`. This gives predictable, lifecycle-safe state.  
- **Use Cases**: If you let ViewModels hold business rules, they bloat quickly. Isolating rules (e.g., “login user”) means they can be reused or tested alone.  
- **Repository**: Prevents coupling domain to Firestore. Right now it just forwards calls, but later it can add caching or multiple sources.  
- **DTO/Mapper**: Firestore docs are just JSON. Mapping them ensures UI/Domain always deal with `Project`, not raw maps.  
- **Observer/DI**: Event logger guarantees analytics consistency (`screen_view`, `notification_open`). DI wiring (Hilt in Kotlin, simple provider in Flutter) keeps dependencies swappable for testing.  


## Minimal Folder Layout

### Flutter

* lib/
* views/ # UI screens
* viewmodels/ # MVVM state classes
* domain/ # use cases, entities
* data/ # repositories, dto, mappers
* services/
* firebase_service.dart # Façade
* event_logger.dart # Observer
* di/
* app_module.dart # DI wiring


### Kotlin
* presentation/
* ui_screens/
* viewmodel/ # MVVM state classes
* core/
* domain/
* usecases/
* entities/
* data/
* firebase/
* FirebaseService.kt # Façade
* repositories/
* dto/
* mappers/
* analytics/
* EventLogger.kt # Observer
* di/
* AppModule.kt # DI wiring

## Architecture Overview
<img width="1280" height="1010" alt="architecture_overview (1)" src="https://github.com/user-attachments/assets/470233f7-6097-468b-a961-3184d50e0c22" /> 
*Shows the layered architecture: Presentation → Domain → Data → Services → Backend.*


## Dual Façades, One Backend
<img width="1434" height="856" alt="dual_facades_backend" src="https://github.com/user-attachments/assets/10897c09-db6c-430d-974e-8877c022090e" />
*Both apps (Flutter and Kotlin) expose their own Façade, but connect to the same Firebase backend.*

## Pattern Responsibilities Across Layers
<img width="1434" height="1010" alt="pattern_responsibilities" src="https://github.com/user-attachments/assets/d3d85878-30ea-433a-a8d0-5105ed36f2b9" />
*Maps each design pattern to its layer and responsibility (Façade, MVVM, Use Cases, Repository, DTO/Mapper, Observer/DI).*


# Item 4
**4. [Max 0 points] List of implemented features (IF).**
List all the features implemented in this sprint. (This is evaluated in the Wiki) Note 1: You have to do this in order to enable the presentation of the Viva-Voce.”

# Item 5
**5. [Max 10 points] Viva Voce – Part 1 (AP and BQ).**
You should be able to justify and explain the implemented analytics pipeline and X business questions (BQ). (This is evaluated in the Viva-Voce) X = is equal to the number of members in the group. Each of you Should implement one BQ.

# Item 6
**6. [Max 15 points] Viva Voce – Part 2 (AD implementation and Arguments).**
Implement X architectural and design patterns in mobile applications. You should be able to justify your design choices by explaining the usage of styles and design patterns in the proposed solutions. (This is evaluated in the Viva-Voce)

X = is equal to the number of members in the group. Each of you should
implement at least one.

# Item 7
**7. [Max 15 points] Viva Voce – Part 3 (GUI).**
Implement X views per platform (following your UI/UX approved designs). You must code them and be able to justify and explain them. (This is evaluated in the Viva-Voce)
X = is equal to the number of members in the subgroup. Each of you should
implement at least one view.

# Item 8
**8. [Max 35 points] Viva Voce – Part4 (IF).**
You must be able to present and justify all the implemented features. (This is evaluated in the Viva-Voce) You should at least implement per platform:

## a. Feature with sensor
a. 1 functionality that uses at least one sensor in the phone.

## b. Feature with type 2 question
b. 1 functionality that answers type 2 questions.

## c. Context aware feature
c. 1 functionality that is context aware.

## d. Smart Feature
d. 1 functionality that is considered smart features.

## e. Feature that enables authentication
e. 1 functionality that allows users authentication.
It is done by the authentication of the firebase Console. 

## f. Feature that uses external service
f. 1 functionality that uses external services. (One functionality different form authentication should be connected to the backend)
This doen bythe analytics pipeline, and how do we gte the data from it, with firebsa
# Ethics component

[Link to canva](https://www.canva.com/design/DAGzMegUH8c/2IoPhs2m2Z5y3aVKSSQcDw/edit?utm_content=DAGzMegUH8c&utm_campaign=designshare&utm_medium=link2&utm_source=sharebutton)

[Link to Youtube Video](url)

# Evidence of agile workflow and gitflow (repository tools)
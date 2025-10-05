# Item 1
**1. [Max 0 points] Business questions (BQs).**
List all the business questions that you will implement, in this sprint, with their respective type (and rationale if necessary). The implemented BQ should be part of the list you made for the Sprint 1 deliverable. (This is evaluated in the Wiki). Remember it is mandatory that the BQs must be implemented in the analytics system.
Note 1: “If you received some feedback about it and you had to change some questions, please leave a comment about it.”
Note 2: “You have to do this in order to enable the presentation of the Viva-Voce.”

| No. | Business Question | Type | Rationale | View Implemented In |
|-----|--------------------|------|------------|----------------------|
| 1 | How many students haven’t logged into the app in the last 30 days, and what majors do they belong to? | Type-2 | Every time a user signs into the app, an event is stored in Firebase with the user ID and timestamp. By analyzing these login events, we can identify users who haven’t been active in the last 30 days and group them by their major. This is important because it helps us understand which academic groups are becoming less engaged with the platform, allowing us to design targeted communication or reactivation strategies. <br><br> **Metric:** Count of users with `now - lastLoginAt > 30 days`, grouped by major. <br> **Window:** Rolling 30 days. <br> **Needs events/data:** login event (or maintain `users.lastLoginAt`), user profile with major. | Analytics Dashboard/ Login Screen |
| 2 | What is the average session length for first-time users versus returning users? | Type-2 | Using login and logout timestamps (stored in Firebase), we can calculate each user’s session length and segment them into cohorts (first-time vs returning). This question is important because understanding session duration by cohort helps us evaluate the quality of user experience and engagement. If first-time users have short sessions, it may indicate usability issues or weak onboarding. <br><br> **Metric:** Mean duration of `(session_end - session_start)` for each cohort. <br> **Window:** Last 14 days. <br> **Needs events:** `session_start`, `session_end` (or app_foreground/app_background), user cohort flag (first-time vs returning). | Analytics Dashboard/ Sign Up |
| 3 | Which views of the mobile app represent 80% or more of the usage time weekly? | Type-3 | By tracking how long users spend on each view (e.g., Home, Profile, Chat, Portfolio), we can determine which parts of the app account for most of the total usage time. This is important because it helps us identify where users derive the most value and which views may need usability or engagement improvements. Understanding the 80/20 distribution of usage supports better product prioritization and design focus. <br><br> **Metric:** Share (%) of total active session time per view, highlighting those views contributing cumulatively to ≥80% of total usage time. <br> **Window:** Weekly. <br> **Needs events/data:** View enter/exit events (or `screen_view` events with timestamps). | Analytics Dashboard |
| 4 | On average, how many days have passed since students last updated their portfolios in the app? | Type-2 | Each time a user updates their portfolio, Firebase records the update time (`lastPortfolioUpdateAt`). Measuring the average time since the last update allows us to gauge how actively students maintain their professional profiles. This is important because frequent portfolio updates indicate strong engagement and app value perception, while long inactivity may signal disinterest or poor feature visibility. <br><br> **Metric:** Average of `now - lastPortfolioUpdateAt` per user. <br> **Window:** Last 30 days. <br> **Needs events/data:** `portfolio_update` event (or maintain `users.lastPortfolioUpdateAt`). | Profile / Portfolio View |
| 5 | Which optional profile fields (LinkedIn link, GPA, skills tags) are left unfilled most often by students? | Type-3 | By analyzing user profile data in Firebase, we can detect which optional fields are most frequently left empty. This question is important because it highlights which parts of the user profile may be confusing, undervalued, or not visible enough to users. These insights can guide improvements in onboarding flows, UI design, and user education. <br><br> **Metric:** % of users with empty fields: `linkedinUrl`, `gpa`, or `skills` (each reported separately). <br> **Window:** Snapshot (updated weekly). <br> **Needs data:** Read from `users/{uid}`; no extra event needed if persisted. | Analytics Dashboard |
| 6 | Which project topics led to the most accepted matches this semester? | Type-4 | By analyzing match acceptance events linked to project topics, we can identify which areas or themes generate the most successful connections between students and opportunities. This is important because it helps us understand user preferences, guide future project offerings, and align app content with student interests and demand trends. <br><br> **Metric:** Count of accepted matches grouped by project topic, sorted by highest acceptance rate. <br> **Window:** Current academic semester. <br> **Needs events/data:** `match_accepted` event (including project topic metadata) and project dataset. | Analytics Dashboard |







# Item 2
**2. [Max 5 points] Analytics pipeline (AP).**
Describe and deliver a diagram of your design of your analytics stack/pipeline. (This is evaluated in the Wiki)

## Analytics Pipeline (AP)

During Sprint 2, we designed our **Analytics Pipeline (AP)** to collect, store, and analyze app usage data from both **Flutter** and **Kotlin** apps. This design allows us to answer our selected **Business Questions (BQs)** while relying on external services. In particular, we used Google's Firebase. More specifically, **Firestore** and **Firebase Analytics**.  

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
| `login`             | On user log-in | `uid`, `ts` | Inactive 30d |
| `singup`     | On user sign-up | `uid`, `ts` | Avg session, Profile Field, Project Topics |


### FireBase Analytics

Firebase Analytics in this app works as a background service that automatically tracks key user interactions and app usage, such as screen views, login attempts, and sign-ups. Each time the user performs an important action—like creating an account or successfully logging in—the app can log custom events to Firebase Analytics using simple function calls. These events are stored and visualized in the Firebase console, allowing developers to analyze user behavior, monitor engagement, and understand how people navigate through the app. This helps improve future versions of the app by identifying which features are most used and where users may encounter friction. This tool is used for the 80% usage and portfolio BQs.

### Storage Model
We store data in **Firestore**, which acts as our backend service and satisfies the requirement of using an **external service**.

- **`events` collection**:  
  - Each document = one event.  
  - Example: `{ uid, eventName, timestamp, fields }`.  
- **`users/{uid}` documents**:  
  - Persistent fields like major, skills, lastLoginAt, lastPortfolioUpdateAt.  
  - Updated whenever relevant events occur.  

This dual model (raw events + derived fields) allows both **historical analysis** (all raw events) and **fast queries** (read `users/{uid}` directly).

### Visualization
We enabled the use of Firebase Analytics so that previously defined events could be easily seen in Firebase's built-in Dashboards and live visualizations. Apart from this, the informations stored in the Firestore allows us to create personalized visualizations. 

### Data Flow (Pipeline Diagram)

<img width="1459" height="355" alt="analytics_pipeline_diagram" src="https://github.com/user-attachments/assets/a384db5e-8caf-4b5c-afd2-4a797e3107bb" />


# Item 3
**3. [Max 15 points] Architectural design (AD).**
You should provide a complete architecture design that shows us the Architecture design, architecture, and design patterns and tactics that you are going to use. To show these architecture design choices use as many diagrams as needed. Remember that all the artifacts should have a rationale that helps the reader understand the diagram. A diagram without rationale will not be valid. (This is evaluated in the Wiki)


## Architecture Style

We follow a **layered clean architecture** with **MVVM** as the main presentation pattern.  
Both apps (Flutter & Kotlin) share the **same Firebase backend**, which provides Authentication, Firestore (storage), and Analytics/Performance.  

![arquitectura](https://github.com/user-attachments/assets/f76a0a38-a06f-4630-8705-6b0b22010b3f)

To decouple UI from backend complexity, we use **Façade services** per platform, but both façades implement the **same API contract**.  


## Design Patterns (Final Catalog)

We implement **six design patterns** (one per teammate). 

| Pattern | Implementation (Flutter) | Implementation (Kotlin) | How we implement | Why it’s necessary |
|---|---|---|---|---|
| **Façade (FirebaseService)** | `lib/services/firebase_service.dart` | `core/data/firebase/FirebaseService.kt` | Wrap Firebase Auth + Firestore calls (`signIn`, `signOut`, `logEvent`, `updateLastLogin`, etc.) | Hides SDK complexity; same API across apps; UI/ViewModels never touch SDKs directly. |
| **Use Case (Interactor) (Tactic)** | `lib/domain/usecases/*` | `core/domain/usecases/*` | Each business rule = small class (e.g., `LoginUser`, `LoadProjects`). | Keeps ViewModels thin; makes business logic reusable. |
| **Repository** | `lib/data/repositories/*` | `core/data/repositories/*` | Defines API to access Firestore data (`ProjectRepository`). | Stable boundary; can swap Firestore for mocks or cache later. |
| **DTO / Mapper** | `lib/data/dto/*`, `lib/data/mappers/*` | `core/data/dto/*`, `core/data/mappers/*` | Convert Firestore docs → domain models. | Avoids leaking JSON/SDK types into UI. |
| **Observer / DI** | `lib/services/event_logger.dart`, `lib/di/app_module.dart` | `core/analytics/EventLogger.kt`, `di/AppModule.kt` | Centralized logging of events; DI wires dependencies. | Guarantees telemetry consistency and testability. |
| Singleton | lib/common/session_manager.dart, lib/common/analytics_config.dart | core/common/SessionManager.kt, core/common/AnalyticsConfig.kt | Implemented as Kotlin object to expose a single global instance (e.g., SessionManager to manage the current session ID, AnalyticsConfig for schema and app version). | Provides a simple way to keep shared state/configuration consistent across the app without extra wiring. Ensures only one active session and centralizes configuration. |
## Rationale for Each Pattern

- **Façade**: Without it, each app would have Firebase calls spread across UI/VMs. The façade centralizes access, ensures both apps log events the same way, and shields the rest of the code from SDK changes.  
- **Use Cases**: If you let ViewModels hold business rules, they bloat quickly. Isolating rules (e.g., “login user”) means they can be reused or tested alone.  
- **Repository**: Prevents coupling domain to Firestore. Right now it just forwards calls, but later it can add caching or multiple sources.  
- **DTO/Mapper**: Firestore docs are just JSON. Mapping them ensures UI/Domain always deal with `Project`, not raw maps.  
- **Observer/DI**: Event logger guarantees analytics consistency (`screen_view`, `notification_open`). DI wiring (Hilt in Kotlin, simple provider in Flutter) keeps dependencies swappable for testing.  
- **Singleton**: Certain pieces of state or configuration (e.g., the current sessionId or analytics schema version) must be unique and globally accessible across the app. Using a Singleton ensures there is only one consistent source of truth, simplifies access without complex wiring, and avoids inconsistencies that could arise if multiple instances were created.


## Architecture Overview
<img width="800" height="600" alt="architecture_overview (2)" src="https://github.com/user-attachments/assets/353d35e0-80f3-4a1c-a967-ebdb98c340e2" />




## Dual Façades, One Backend
<img width="800" height="600" alt="dual_facades_backend" src="https://github.com/user-attachments/assets/10897c09-db6c-430d-974e-8877c022090e" />
*Both apps (Flutter and Kotlin) expose their own Façade, but connect to the same Firebase backend.*

## Pattern Responsibilities Across Layers
<img width="800" height="600" alt="pattern_responsibilities (1)" src="https://github.com/user-attachments/assets/3d424c3f-650a-4f88-a260-de4a97d9cbeb" />

*Maps each design pattern to its layer and responsibility (Façade, Use Cases, Repository, DTO/Mapper, Observer/DI).*

### Diagrams:

### Use Case (Interactor) tactic in Kotlin App:

<img width="500" height="500" alt="image" src="https://github.com/user-attachments/assets/07f5efe1-6005-43f7-9775-2468ce262aff" />
Use Cases encapsulate single business actions—GetProfileUseCase (fetch the current user profile), UpdateProfileUseCase (validate and persist edits), and UploadAvatarUseCase (upload a local image and return a public URL). This keeps the UI independent from Firebase/Storage, concentrates business rules in small, reusable classes, and leaves ViewModels thin, focused on orchestration and exposing ProfileUiState

### DTO / mappers in Kotlin App:

![DTO](https://github.com/user-attachments/assets/53e239b2-f4f6-44ab-a491-e67d5b718722)


The architectural pattern of Data Transfer Object (DTO) is a container of data shaped as the backend, in this case, as the data stored in Firestore. UserDTO is a mirror of the fields defined in the Firestore, this information is stored in the data layer and can reference backend. In this layer, there are no business rules. Finally, the User (Domain) is a model used in the UI, which contains the information with no Firebase relation, no nulls, and data normalized. The mapper is built between UserDTO and User as the translator. 

### Singleton / Auth in Kotlin App:

<img width="500" height="500" alt="DiagramaSingeltonFinal drawio" src="https://github.com/user-attachments/assets/b6fa76f6-7dae-4a41-a88b-9d6b6aec384f" />

The diagram illustrates the use of the Singleton pattern through the AuthManager class, which centralizes all Firebase authentication and database operations. By defining AuthManager as a singleton, the application ensures there is only one shared instance managing access to FirebaseAuth and FirebaseFirestore. This design promotes consistency, as all authentication and user-related actions (like registerUser() or logUserToFirestore()) are executed through the same instance. Both LoginScreen and CreateAccountScreen depend on this singleton, avoiding code duplication and maintaining a single source of truth for user authentication and data handling across the app.



### Observer for Context Awareness (Connectivity)

<img width="500" height="500" alt="image" src="https://github.com/user-attachments/assets/af3a447d-7c8e-4b60-b4b9-cabb064b361c" />

We applied the Observer pattern to make the app context-aware of connectivity without coupling the UI to Android APIs. A small domain interface, ConnectivityObserver, exposes isConnected: Flow<Boolean>. Its Android implementation, AndroidConnectivityObserver, wraps ConnectivityManager and emits true when the network is validated/available and false when it’s lost or unavailable. The ConnectivityViewModel converts that flow to a StateFlow, so Compose simply collects it and reacts (showing a snackbar/dialog) while remaining oblivious to platform details.


### Repository (Simplified)

<img width="500" height="500" alt="image" src="https://github.com/user-attachments/assets/0b703405-d72d-46a1-a09b-d4feda919308" />

The ProfileStorage class, which serves as a single access point for managing profile image data. Acting as a lightweight repository, ProfileStorage abstracts the data operations away from the MyProfile widget, providing a clear separation between the *presentation* and *data* layers. The repository stores the profile image path in a *static in-memory field*, meaning the data exists only during the app session and is lost when the app is closed.

The *presentation layer*, represented by the MyProfile StatefulWidget, interacts only with ProfileStorage to *read, **save, or **clear* the image path — without knowing where or how the data is stored. This encapsulation allows future scalability, such as replacing the in-memory storage with persistent storage (e.g., SharedPreferences, SQLite, or Firebase) without changing the UI logic. The repository is also used alongside external services like ImagePicker, which handles photo capture and selection, completing a simple yet effective separation of concerns.

# Item 4
**4. [Max 0 points] List of implemented features (IF).**
List all the features implemented in this sprint. (This is evaluated in the Wiki) Note 1: You have to do this in order to enable the presentation of the Viva-Voce.”


1. Functionality that allows users authentication -> Authentication is achieved using Firebase Authentication. 

2. Functionality that uses external services. (One functionality different form authentication should be connected to the backend) -> This is the same functionality as that exposed in the fourth numeral. We are getting the skills of the students and their information from the actual database. 

3. Functionality that uses at least one sensor in the phone -> In the `My Profile`view, the user is able to add a picture by using the phone's camera.

4. Functionality that is considered smart features -> Within the search for students, project leaders are able to search them based on their skills. That is, the user (project leader) is able to type in a set of skills in the search bar and as a result the list of students will be ordered based on the similarities between the expected skills and the actual skills from the students. In other words, we are able to filter the wanted skills based on semantical similarities.

5. Functionality that is context aware -> Whenever the phone loses internet connection, a layout appears so that the user is aware no information will be stored unless he reconnects back to the network. 

6. Functionality that answers type 2 questions -> When signing up and logging in, the timestamp of each action is uploaded to the Firebase services. With that, we are able to see "How many students haven’t logged into the app in the last 30 days, and what majors do they belong to?".




# **VIVA VOCE (Not Wiki)**


# Item 5
**5. [Max 10 points] Viva Voce – Part 1 (AP and BQ).**
You should be able to justify and explain the implemented analytics pipeline and X business questions (BQ). (This is evaluated in the Viva-Voce) X = is equal to the number of members in the group. Each of you Should implement one BQ.
(SAME AS ITEM 1 AND 2) 
1. What proportion of students check their notifications daily versus weekly? (Type-2) (
2. How many students haven’t logged into the app in the last 30 days, and what majors do they belong to? (Type-2)
3. What is the average session length for first-time users versus returning users? (Type-2)
4. On average, how many days have passed since students last updated their portfolios in the app? (Type-2) (Z)
5. Which optional profile fields (LinkedIn link, GPA, skills tags) are left unfilled most often by students? (Type-3) (A)
6. Which views of the mobile app represent 80% or more of the usage time weekly? (Type-3) 


# Item 6
**6. [Max 15 points] Viva Voce – Part 2 (AD implementation and Arguments).**
Implement X architectural and design patterns in mobile applications. You should be able to justify your design choices by explaining the usage of styles and design patterns in the proposed solutions. (This is evaluated in the Viva-Voce)

* Facade Flutter: 
* Facade Kotlin: 
* Use Cases:   
* Repository: 
* DTO/Mapper:
* Observer/DI: 



# Item 7
**7. [Max 15 points] Viva Voce – Part 3 (GUI).**
Implement X views per platform (following your UI/UX approved designs). You must code them and be able to justify and explain them. (This is evaluated in the Viva-Voce)
X = is equal to the number of members in the subgroup. Each of you should
implement at least one view.


# Item 8
**8. [Max 35 points] Viva Voce – Part4 (IF).**
You must be able to present and justify all the implemented features. (This is evaluated in the Viva-Voce) You should at least implement per platform:

## a. Feature with sensor

We implement the use of the camera for the profile photo of the user

## b. Feature with type 2 question  
b. 1 functionality that answers type 2 questions.



### **Feature Name:** Event Logging System  

#### **Purpose**
This feature automatically records key user actions — such as sign-ins, sign-ups, and portfolio updates — inside a Firestore collection called **`events`**.  
It enables the analysis of **how users interact with the application over time**, supporting *Type 2 business questions*, which aim to **understand user behavior and system-usage dynamics**.  

#### **Technical Description**
Each time a user performs an action (e.g., registering, logging in, updating their portfolio), the app triggers the function:

```dart
await _db.collection('events').add({
  'uid': uid,
  'type': type,
  'ts': FieldValue.serverTimestamp(),
  'meta': meta,
});
```




















## c. Context aware feature

We implement context awareness for network connectivity. 

## d. Smart Feature
d. 1 functionality that is considered smart features.

## e. Feature that enables authentication 
e. 1 functionality that allows users authentication.

### **Purpose**
The authentication feature enables **secure user access and session management** within the TalentBridge Flutter application.  
It allows users to create accounts and sign in using their **email and password**, handled entirely through **Firebase Authentication**.  
This ensures a simple, reliable, and scalable login system without the need to manage sensitive credentials manually.


### **Implementation**
The authentication workflow is managed by the **`FirebaseService`** class, which acts as the façade between the app and Firebase.  
It provides high-level methods such as:
- `signUp(email, password, displayName)` – registers a new user in Firebase Auth and creates a corresponding entry in the Firestore `users` collection with default fields.  
- `signIn(email, password)` – authenticates the user and updates their last login timestamp.  
- `signOut()` – securely ends the session.  

These methods are consumed by the **Login** and **Signup** views, forming part of the app’s **presentation layer**.  
Error handling is implemented through Firebase’s standardized exception codes, providing clear feedback to the user (e.g., invalid email, weak password, or existing account).


### **Security**
All credentials are managed by Firebase Authentication, ensuring compliance with Google’s **security and privacy standards**.  
Passwords are **hashed and stored securely**, and all communication between the app and Firebase occurs over **HTTPS**.  
Authentication sessions are validated using Firebase’s built-in **ID tokens**, which expire automatically and are refreshed securely.



### **Summary**
The authentication feature provides the foundation for user identity and access control within the application.  
By delegating authentication to Firebase, the system achieves:
- Strong data protection and privacy guarantees,  
- Reduced backend complexity, and  
- Seamless integration with Firestore and other Firebase services.  


## f. Feature that uses external service (FIRESTORE)
f. 1 functionality that uses external services. (One functionality different form authentication should be connected to the backend)

**External Service: Firebase Firestore**

### **Overview**

The app integrates **Firebase Firestore** as its main external cloud service.  
Firestore is a **NoSQL, real-time database** that provides automatic synchronization, offline support, and serverless scalability — eliminating the need for a traditional backend.

Firestore is used to:
- Store and manage user data (e.g., profiles, visibility, majors, etc.).
- Log user events for analytics.
- Support the analytic pipeline used to answer business questions.



### **What is Firestore**

**Firestore (Cloud Firestore)** is part of the **Google Firebase** ecosystem.  
It stores information in **collections** and **documents** following a JSON-like structure.

| Feature | Description |
|----------|-------------|
| **NoSQL Structure** | Data is stored in flexible documents and collections. |
| **Real-Time Sync** | Changes in Firestore instantly propagate to all clients. |
| **Offline Access** | Data is cached locally and synced automatically when online. |
| **Security Rules** | Permissions are managed with Firebase Authentication and Firestore Rules. |
| **Serverless Architecture** | Scales automatically depending on traffic and usage. |



### **Firestore in the App Architecture**

Firestore is connected to the app through a custom service layer (`firebase_service.dart`) that handles all interactions with the database.  
The architecture separates responsibilities as follows:

| Layer | Description | Firestore Role |
|--------|--------------|----------------|
| **Frontend (Flutter)** | Handles user interface and inputs (Login, Signup, Portfolio, etc.). | Triggers Firestore reads/writes. |
| **Service Layer** | The logic layer that connects Flutter with Firebase (`firebase_service.dart`). | Executes all CRUD operations and logs events. |
| **Backend (Firestore)** | Cloud database managed by Firebase. | Stores user profiles, activity logs, and analytical data. |



### **Data Model**

Two main collections are used in Firestore:

#### **`users` Collection**
Stores all user profiles with default values to prevent null errors.

```json
{
  "id": "uid",
  "displayName": "username",
  "email": "email@gmail.com",
  "headline": "",
  "major": "",
  "isPublic": true,
  "linkedin": "",
  "location": "",
  "mobileNumber": "",
  "photoUrl": "",
  "skillsOrTopics": [],
  "projects": [],
  "updatedPortfolio": "",
  "description": ""
}
```

#### **`events` Collection**

Tracks user activity and feeds the analytic pipeline. (login and sign up for the app)
```json
{
  "uid": "user_id",
  "type": "signup",
  "ts": "timestamp",
  "meta": {}
}
```


### Purpose in the Analytic Pipeline

Firestore serves as the data source for the analytic pipeline, which enables answering business questions about user behavior and engagement.

* users → provides demographic and academic data (e.g., majors, public profiles).

* events → provides dynamic data (e.g., logins, portfolio updates, signups).

This structured data supports metrics such as:

* Number of logins per week.

* Frequency of portfolio updates.

* Distribution of majors or skills among users.

* Percentage of public vs. private profiles.


### **Security**
Firestore is secured through Firebase Authentication and controlled by access rules.  
Each user can only access their own document in the `users` collection.  
The app also uses temporary public rules for testing, configured to expire automatically after a set date.  
All data is encrypted **in transit** and **at rest**, ensuring protection and ethical handling of user information.


### **Summary**
Firestore acts as the project’s **core external service**, linking the front-end Flutter application with a reliable, serverless backend.  
Its document-oriented model provides scalability, fast queries, and real-time updates.  
This allows the system to maintain consistent user data, support event tracking, and feed structured data into the analytics pipeline that enables business insight generation.

# Ethics component

[Link to canva](https://www.canva.com/design/DAGzMegUH8c/2IoPhs2m2Z5y3aVKSSQcDw/edit?utm_content=DAGzMegUH8c&utm_campaign=designshare&utm_medium=link2&utm_source=sharebutton)

[Link to Youtube Video](https://youtu.be/LdC0ncQuI_E?si=wlC80MofZtxUi_FS)

# Evidence of agile workflow and gitflow (repository tools)
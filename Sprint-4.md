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

- TODO
- TODO
- TODO

### 2.2 Kotlin Micro-optimizations:

##### 2.2.1 Profiling Before Micro-optimizations:
Analisis with track memory consumption: 
<img width="2932" height="1734" alt="image" src="https://github.com/user-attachments/assets/cd898e26-e040-4f09-ba94-076d5ea97cf4" />

<img width="2860" height="1732" alt="image" src="https://github.com/user-attachments/assets/7b90e6c5-b5f1-4cc3-8cfd-ea8e37b25424" />

Analisis with View Live Telemetry:


- TODO
- TODO
- TODO
- TODO

## 3. BQ's answered in this Sprint

### 3.1 Daniel
TODO

### 3.2 David
What is the average time it takes for a Professor/Leader to change an application status from "Received" to "Accepted"?

### 3.3 Mariana
## What is the percentage of search queries that return "0 results," and what are the specific keywords associated with those dead ends?


### 3.4 Juan Diego
TODO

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

### 4.4 Juan Diego
TODO

### 4.5 Manuela
TODO

### 4.6 Maria Paula
TODO



## 5. Link to Ethics Video
[Link to Canva](https://www.canva.com/design/DAG51RMmFiQ/DBtsYqpTH4rGhBB0RWpJLA/view?utm_content=DAG51RMmFiQ&utm_campaign=designshare&utm_medium=link2&utm_source=uniquelinks&utlId=hc0e5787986)

[Link to Youtube TODOOOOO](TODOOOOOOO!!)





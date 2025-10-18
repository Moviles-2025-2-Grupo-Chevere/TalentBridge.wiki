# What aspects should be considered when designing the eventual connectivity strategy?

## 1. Identify single points of failure (SPoF) in your app.

* Firebase Authentication: an Auth outage blocks sign-in.
* Firestore: Regional incident or missing/failed indexes block reads/writes.
* Dependency on Google Play Services (Android): Devices without updated services may degrade analytics/login.

## 2. What features will require an offline experience?

* Browse last-seen content: Cached Projects list, saved projects, Interested students list, and user Profile.
* Analytics: Buffer events (events collection) for later send.


## 3. Storage limitations in the device.

We would keep the  app+data under ≤150 MB typical. We expect:
* Cached JSON (users/projects/events): ≤20 MB
* Media thumbnails/avatars: ≤60 MB
* App cache/other: Remainder

## 4. The offline/fallback resources to be used (e.g., images)

The app ships a pre-cached shell (critical JS/bytecode, icons, logos), localized strings, and default images (e.g., avatar and project cover placeholders). After first view, it stores low-res thumbnails for avatars and project covers to render profiles and lists offline, and it keeps the most recent queries (projects/students) and configuration locally so navigation and filtering still work in a limited mode. Help snippets and basic FAQs are embedded, ensuring core guidance without a network.


## 5. What is going the happen the first time the user opens the app?

On first open, the client will be greeted with a sign up view. It is necessary for they to create a profile in order to use the app. Once they've signed up, they will be able to log in and start using the app. They will be greeted with the main feed, which lists some of the projects that might be of their interest. They also may modify their profile, in which they can add their information, skills, CV, profile pic and more.

## 6. Data expiration policy

We are planning to use SWR semantics: cached data is shown immediately and quietly revalidated. Configuration/feature flags refresh at most every 24 hours; projects and search results expire after 24 hours; student and project-owner profiles refresh on open if older than 7 days; avatars/thumbnails keep a 30-day TTL with LRU eviction under pressure; and high-volatility signals (e.g., recommendation notifications) are considered stale after 6–12 hours. 

## 7. How are you going to detect eventual connectivity events? On demand? With a background service?

Connectivity is tracked continuously with a lightweight observer (Android ConnectivityManager wrapped in a Flow; Flutter via connectivity_plus) exposed to ViewModels as a stream so the UI can reflect “offline” state and the outbox can auto-flush when transitions to “online” occur. Before critical writes we also perform on-demand probes (a tiny Firestore read) to decide between immediate execution or enqueueing. Additionally, lifecycle hooks (app foreground/resume) trigger background revalidation and sync; retries use exponential backoff with jitter to avoid thundering herd, while a small banner/toast shows offline status, queued action count, and a manual “Retry now” action for user control.

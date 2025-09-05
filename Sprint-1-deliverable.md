# Sprint 1 deliverable


### 6. Business questions
## Type 1 (1)

1. (Type 1) Using the data of the last 10 days, how long does the app take to open for users with Android phones with 3 GB RAM o less and which of the screens caused most often for the app to close?
2. (Type 1) How long does the app take to show the first content on the Home screen, the Projects list, the People list, and the User Profile screen?


## Type 2 (4)

1. (Type 2) What proportion of students check their notifications daily versus weekly?
2. (Type 2) How many students haven’t logged into the app in the last 30 days, and what majors do they belong to?
3. (Type 2) What is the average session length for first-time users versus returning users?
4.  (Type 2) On average, how many days have passes since students last updated their portfolios in the app?

## Type 3 (3)

1. (Type 3) Which optional profile fields (LinkedIn link, GPA, skills tags) are left unfilled most often by students?
2. (Type 3) Among active weekly users, which core features (“Join team,” “Request mentorship,” “Upload portfolio,” “Get certificate”) are used less than twice a week?
3.  (Type 3) Which views of the mobile app represent 80% or more of the usage time weekly.
4. (Type 3) Does creating notifications for recommended projects that match a student’s profile lead to quicker user replies?


## Type 4 (1)

1. (Type 4) By semester, what are the top 3 missing skills in each major?
2. (Type 4)  Which project topics led to the most accepted matches this semester?

## Type 5 (1)

1. (Type 5) What percentage of students experience loading times longer than 5 seconds when opening the dashboard?
2. (Type 5) If we enable one-tap apply, do applications and matches increase without increasing errors or instability?

### 7. Visualization Data Map

![vis-data-map](https://github.com/user-attachments/assets/1a2a4996-3869-4a61-9aad-1a3adbe64f0e)


### 9. QS quality scenarios 

### Scenario 1: Loss of connection during collaborator search
| **Quality attributes** | Eventual connectivity, resilience |
|-------------------------|----------------------------------|
| **App status and context** | The user is filtering students by skills and experience in the app. |
| **Changes in the context** | The device temporarily loses internet connection. |
| **System reaction** | The app displays a “connection lost” message and keeps the last search cached to resume once the connection is restored. |



### Scenario 2: Failed portfolio upload due to file size limit
| **Quality attributes** | Usability, performance |
|-------------------------|------------------------|
| **App status and context** | The user wants to upload their CV or portfolio in PDF from the gallery/files. |
| **Changes in the context** | The file exceeds the maximum size allowed by the app or server. |
| **System reaction** | The app shows a clear error indicating the file is too large, suggests reducing or compressing it, and offers tools or recommendations to do so. |



### Scenario 3: Notification not received due to battery restrictions
| **Quality attributes** | Availability, usability |
|-------------------------|-------------------------|
| **App status and context** | The user is expecting a notification for a new message or invitation. |
| **Changes in the context** | The phone enters battery saver mode and blocks background processes. |
| **System reaction** | The app stores the event on the server and delivers the notification once background connection is restored. |



### Scenario 4: Slow loading of profiles with extensive information
| **Quality attributes** | Performance, usability |
|-------------------------|-------------------------|
| **App status and context** | The user opens a profile containing CVs, past projects, and external links. |
| **Changes in the context** | The internet connection is slow or unstable. |
| **System reaction** | The app first loads basic information (name, main skills) while documents and images are loaded in the background. |



### Scenario 5: User attempts to register without internet connection
| **Quality attributes** | Eventual connectivity, security |
|-------------------------|--------------------------------|
| **App status and context** | The user opens the app for the first time and wants to register. |
| **Changes in the context** | No active connection is available. |
| **System reaction** | The app shows a warning that registration requires internet and allows only basic exploration mode until a connection is available. |



### Scenario 6: Backend crash during message sending
| **Quality attributes** | Availability, resilience |
|-------------------------|--------------------------|
| **App status and context** | The user sends a private message to a collaborator. |
| **Changes in the context** | The messaging server temporarily does not respond. |
| **System reaction** | The message is stored in a local queue and resent automatically once the server is available again. |



### Scenario 7: User changes phone language
| **Quality attributes** | Internationalization, usability |
|-------------------------|--------------------------------|
| **App status and context** | The user had the app in Spanish and changes the phone’s language to English. |
| **Changes in the context** | The device’s regional configuration changes. |
| **System reaction** | The app adapts the interface to the new language and keeps data consistent. |



### Scenario 8: App usage by a visually impaired user
| **Quality attributes** | Accessibility, usability |
|-------------------------|---------------------------|
| **App status and context** | A blind user wants to search for collaborators by browsing profiles in the app. |
| **Changes in the context** | The user cannot see the screen and depends on a screen reader. |
| **System reaction** | The app provides full compatibility with the screen reader, describing names, skills, and action buttons aloud, and allows navigation through accessible gestures (swipe left/right, double tap to select). |


### Scenario 9: Unauthorized access attempt to a project
| **Quality attributes** | Security, availability |
|-------------------------|-------------------------|
| **App status and context** | A user tries to open a project they don’t have permission for. |
| **Changes in the context** | The backend receives the request without the necessary credentials. |
| **System reaction** | The app blocks access, displays an error message, and logs the attempt in the security log. |



### Scenario 10: Sudden app crash during project creation
| **Quality attributes** | Resilience, usability |
|-------------------------|-----------------------|
| **App status and context** | The user is filling out a long form to create a project. |
| **Changes in the context** | The operating system closes the app due to lack of memory. |
| **System reaction** | When the app restarts, data is automatically recovered from a temporary local save. |



### Scenario 11: User shares large files with slow connection
| **Quality attributes** | Performance, eventual connectivity |
|-------------------------|-----------------------------------|
| **App status and context** | The user wants to upload a large video or presentation to the project. |
| **Changes in the context** | The Wi-Fi network is slow and unstable. |
| **System reaction** | The app divides the upload into chunks and allows resumption if the connection is interrupted. |



### Scenario 12: Access from multiple devices to the same account
| **Quality attributes** | Security, availability |
|-------------------------|-------------------------|
| **App status and context** | A user opens the app on their phone and then on a tablet. |
| **Changes in the context** | The system detects two active sessions with the same account. |
| **System reaction** | The app synchronizes the state across devices and alerts the user. |

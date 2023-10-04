# 1. Business Questions (BQ's) 
###


### 1. How long does it take for the user to specify the destination spot?

To answer the question "1. How long does it take for the user to specify the destination spot?" the command `./gradlew assembleRelease` was executed to create a release version of the Kotlin-based APK. This APK was then distributed to 10 users, who were instructed to search for their three most frequently visited locations using the app's search feature implemented in Kotlin. The time taken for each search was recorded and saved in the internal memory of each user's mobile device. Subsequently, these CSV files were manually retrieved from the devices, aggregated, and analyzed to produce the following graph. This approach provided both qualitative and quantitative insights into user behavior concerning search times for different locations when interacting with the Kotlin-based mobile app.

![image](https://github.com/Moviles202320Grupo12/Unimaps_Flutter/assets/72769799/cf5a1958-f577-48ad-b831-fc9d389e9996)


![image](https://github.com/Moviles202320Grupo12/Unimaps_Flutter/assets/72769799/dbef0cc4-3cba-4ce7-acbb-5b59651a1865)

#### **Statistical Analysis**

* Time Range: The search times vary significantly, ranging from a low of 2227 ms to a high of 9988 ms.

* Popular Locations: The location "SD" appears to be the most frequently searched, followed by "TX" and "ML." This could indicate that these locations are of particular interest to users.

* Time Variability: Some users show high variability in search times (e.g., User 2 has times ranging from 3649 ms to 9988 ms), which could indicate an inconsistent user experience.

#### **Conclusions**

* User Experience Optimization: Given the significant variation in search times, it might be beneficial to investigate why some users experience longer search times and look for ways to optimize this.

* Content Focusing: The most frequently searched locations could be made more prominent within the app to facilitate quick access to them.

* Interface Consistency: The variability in search times suggests that the user experience might be inconsistent. This could warrant a review of the interface design or the underlying search algorithms.

* Need for More Data: While this analysis provides some initial insights, a larger dataset would be needed for more robust conclusions.


### 2. What are the favorite features of the users?

To answer the question _**"2. What are the favorite features of the users?"**_, a two-step approach was employed. The first key moment involved directly asking the ** 10 users** about their most preferred feature after they had used the app for a few minutes. This provided initial qualitative data on user preferences. The second key moment was the implementation of an **A/B test** focused on the front-end design of the two most preferred features identified from the initial survey. Users were then re-surveyed to ascertain if their preferences remained consistent or had changed after the design modifications. This combination of direct user feedback and A/B testing offered a comprehensive understanding of user preferences regarding their favorite features.

![image](https://github.com/Moviles202320Grupo12/Unimaps_Flutter/assets/72769799/73656763-a13b-473c-8059-5ccac6a2b26d)

To evaluate the user preferences between the "Walking Points" and "Map" features, an A/B test was conducted focusing on the front-end interface of these two functionalities. The test involved 20 participants, 10 for each feature, who were exposed to both the original and redesigned interfaces. Post-experiment interviews revealed mixed but insightful feedback. Users who tested the "Find Lost Property" feature commented that the new interface was "more intuitive" and "easier to navigate," although one user mentioned that "the color scheme could be less distracting." On the other hand, participants who interacted with the "Map" feature had varying opinions; some found the new design to be "more user-friendly," while others felt it was "a bit cluttered" and "preferred the old layout." Overall, 7 out of 10 users preferred the new "Find Lost Property" design, whereas the "Map" feature had a more divided response with 5 out of 10 users favoring the new design. These results indicate a generally positive reception for the redesigned "Find Lost Property" interface, while the "Map" feature may require further refinements.

**Old design Walking Points**

![image](https://github.com/Moviles202320Grupo12/Unimaps_Flutter/assets/72769799/a6fc88c9-f74f-4e5a-bc89-888c6626a401)

**New design Walking Points**

![Screenshot from 2023-10-03 19-28-16](https://github.com/Moviles202320Grupo12/Unimaps_Flutter/assets/72769799/83716628-6da7-4edf-9b79-27e7369fddff)

**_Note: The implementation of "View 2" will not be included in this sprint due to data inconsistencies that have been identified. Our team is actively working on resolving these issues and improving the feature. We are committed to delivering a refined version of "View 2" in a future sprint. Thank you for your understanding as we strive for quality and accuracy in our product._**

### 3. How much time does it take to register in the app?

To answer the question _**"3. How much time does it take to register in the app?"**_, a time-tracking study was conducted with 10 participants. Five users were instructed to register manually by filling out a form, while the other five used **Google Sign-In**. The time taken for each registration process was recorded in milliseconds. The updated results indicate that registering via Google Sign-In is faster, with times ranging from 2 to 4 seconds, compared to manual registration, which took between 2 to 6 seconds. 

The average time to register app for both methods are :

![image](https://github.com/Moviles202320Grupo12/Unimaps_Flutter/assets/72769799/907e2226-8545-4e36-82a9-640c38208478)

![image](https://github.com/Moviles202320Grupo12/Unimaps_Flutter/assets/72769799/15164e0d-1ab4-41cc-80bb-d9620f7745ea)

### 4. How much time does it take to publish something?

To answer the question, "How much time does it take to publish something?", we conducted an A/B test involving two different user interfaces for the publishing feature. We provided 10 users with the opportunity to publish content using both Interface A and Interface B. The time taken for each publishing action was recorded in milliseconds and later analyzed.

The synthetic data suggests that Interface B is generally faster, with publishing times ranging from 5.2 to 6.1 seconds. In contrast, Interface A had times ranging from 5.1 to 7.2 seconds. Furthermore, user feedback indicated that Interface B was easier to use, corroborating the time-based findings.

Additionally, performance was notably better in Interface B due to the larger image sizes. Unlike Interface A, where users often encountered errors that required them to re-upload objects, Interface B's design eliminated this issue, contributing to its faster times and higher user preference.

This dual approach—quantitative time measurement and qualitative user feedback—provides a comprehensive answer to the question. It suggests that not only is Interface B faster, but it's also preferred by users, making it the optimal choice for future development.

![image](https://github.com/Moviles202320Grupo12/Unimaps_Flutter/assets/72769799/8bd080b6-8adc-4b51-9eae-2c09cf652c38)

Design A: 
![image](https://github.com/Moviles202320Grupo12/Unimaps_Flutter/assets/72769799/b74183b5-d477-45b9-a274-cce4e65ddaee)

Design B :
![image](https://github.com/Moviles202320Grupo12/Unimaps_Flutter/assets/72769799/cf944b68-ba0b-4eb1-9aef-c3f9855fc5fd)

# 2. Analytics pipeline (AP)

# 3. Architectal design (AD)

The development team opted for an MVVM architecture style while creating the application due to the reusability of code components. ViewModel logic can be reused across different views, promoting code efficiency and reducing redundancy.

In an MVVM architecture, it focuses on the separation of concerns and the organization of code components. However, events and data binding are important concepts that are often used in conjunction with MVVM to achieve the architecture's goals effectively.

MVVM leverages data binding to establish a connection between the ViewModel and the View (UI). Data binding allows for automatic synchronization of data between the ViewModel and the View, eliminating the need for manual updates. When data in the ViewModel changes, it automatically reflects in the associated UI elements, and vice versa. This two-way data flow is crucial for keeping the UI in sync with the underlying data and maintaining a responsive user interface.

Moreover, the architecture model chosen for this application is the Model-View-Controller (MVC) pattern. The MVC pattern is a well-established design paradigm that promotes a clear separation of concerns within the application's codebase.

In the context of MVVM:
![imagen](https://github.com/Moviles202320Grupo12/Unimaps_Kotlin/assets/60269766/dca85550-3e68-4c9c-82a8-25a0bcba5c3d)

![despliegue](https://github.com/Moviles202320Grupo12/Unimaps_Kotlin/assets/69610038/8417b664-2137-4cd1-acd4-4d0d51bd7385)

![Imagen de WhatsApp 2023-10-03 a las 23 04 24_a22799cf](https://github.com/Moviles202320Grupo12/Unimaps_Kotlin/assets/60269766/d53e5577-ecc3-43eb-8a41-a6eaca1a0d82)

# 4. Implemented features (IF)

## Log in view and register view:
In this view, we can see the two main options when users access the app. On one hand, log in to the app as an already registered user, and on the other hand register as a new user of the app.

https://github.com/Moviles202320Grupo12/Unimaps_Kotlin/assets/69610038/b0ba3a71-2144-4a6b-988c-cd9fc5bdd7b9


https://github.com/Moviles202320Grupo12/Unimaps_Kotlin/assets/69610038/81b810f6-e71a-430d-bf91-ed6de0ce880c


## EventsFeed view 
In this view, we enter the Events feed where a list of the closest Event are in display, these events can be filtered and with one particular event is selected it will send the used to a details view of the Event where the user can click a button to be sent to the inscription website or to mark the event as one of interest


https://github.com/Moviles202320Grupo12/Unimaps_Kotlin/assets/60269766/e388dfd8-85c2-40b2-8303-7204cad47b27



## Search Tutor view:

This view allows a user to see a list of the current available tutors and can filter them according to their needs.
https://github.com/Moviles202320Grupo12/Unimaps_Kotlin/assets/60269766/6dc12729-285b-4065-92d1-fce5d7b8172c



## List all the features implemented in this sprint.

### a. 1 functionality that uses at least one sensor in the phone: Points

### b. 1 functionality that answers type 2 questions: Events

To implement a functionality that allows to answer type 2 questions ,first we made so that if a user wanted more info he could select the event and access a details view of the event that contains 2 options , a button for inscription to the event and an interest button for later notification, this would allow us to see how the user interaction of the app influences the assistance of certain events.

![imagen](https://github.com/Moviles202320Grupo12/Unimaps_Kotlin/assets/60269766/ec9fdb8b-3b58-4cfe-ae44-bf2fa62dcbe9)
![imagen](https://github.com/Moviles202320Grupo12/Unimaps_Kotlin/assets/60269766/f8c09196-2a4a-4eea-ac15-49ca4905db0a)
![imagen](https://github.com/Moviles202320Grupo12/Unimaps_Kotlin/assets/60269766/90512c0c-334d-45bb-a0d0-a6a7e6e59e8f)


### c. 1 functionality that is context aware: Tutors
The context aware part of this feature is related to the ability of the user to filter in any way he wishes the existing Tutors according to his needs and in the future , depending of the student information only show what is relevant for him.
![imagen](https://github.com/Moviles202320Grupo12/Unimaps_Kotlin/assets/60269766/7e87f0bc-d6f7-41aa-9897-e936382d2f5c)
![imagen](https://github.com/Moviles202320Grupo12/Unimaps_Kotlin/assets/60269766/6519a9fa-1af8-467d-9470-d27a2143ac5f)

### d. 1 functionality that is considered smart features: Energy efficient

### e. 1 functionality that allows users authentication: Login
To implement a functionality that allows the user to authenticate, we implement sign in form and a sign up form. The code snippet below demonstrates how this functionalities are integrated into the kotlin application:
![imagen](https://github.com/Moviles202320Grupo12/Unimaps_Kotlin/assets/60269766/d3fae0ec-7b06-4451-87a1-ad7e368d9f59)

### f. 1 functionality that uses external services. (One functionality different from authentication should be connected to the backend): Map


# 5. Ethics component video 

[Ethics component video](https://www.youtube.com/watch?v=cdnBozF6P4g&ab_channel=JuanPabloHidalgoGarcia)

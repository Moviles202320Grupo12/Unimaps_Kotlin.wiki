## Sprint 4 - Kotlin Team
## 1. CORRECTIONS MADE SINCE LAST SPRINT
### Horizontal views Fixed:
Tutors, Home, Main, Maps and events
### Tutors and events Search bars and Buttons now working as intended
### Scroll element added to views where it was missing
Tutors, Home, Main, Maps and events
### Fixed Login problems of empty fields and invalid error messages
### Back button fixed in : 
### Tutor Shows now the correct view
Tutors, Home, Main, Maps and events
## 2. VALUE PROPOSITION
Propose and justify the value proposition of your app based on
your implemented features, implemented business questions, proposed revenue
model, and collected data.
To answer this question, we need first to understand what we understand for the value proposition. With that in mind, we recall the definition made by the teachers in the course slides
![image](https://github.com/Moviles202320Grupo12/Unimaps_Flutter/assets/82412798/84f8e5f7-b22a-44f8-a267-086eb4c2be33)
That said, and thinking that we have different clients and users, we think that it is important to differentiate between the value proposition for our users(UniAndes Students) and our clients (Advertised Companies). With that in mind, we made the following canvas to understand the value proposition for both sides and the reasons to support them.
![image](https://github.com/Moviles202320Grupo12/Unimaps_Flutter/assets/82412798/57de2b1a-2f08-4938-8426-121fbab04b33)
![image](https://github.com/Moviles202320Grupo12/Unimaps_Flutter/assets/82412798/5c2c4e87-d668-467a-b328-eb2348333905)

## 3. Design, implement, and justify micro-optimization strategies within
the app. For this you have to first evaluate the performance using the profiling tool
before the micro-optimization implementation, then implement the optimization,
and finally use the profiling tool again to test the modified features.
### 3.1 Profiling before Optimizations:
#### 3.1.1 Tutor Search and Information Profiling:
![Imagen de WhatsApp 2023-12-04 a las 18 56 19_18f5161f](https://github.com/Moviles202320Grupo12/Unimaps_Kotlin/assets/60269766/b3d94f85-3d7b-42ea-92d9-abde0e50c8e8)
#### 3.1.2 Events Feed ,Search and Details Profiling:
![imagen](https://github.com/Moviles202320Grupo12/Unimaps_Kotlin/assets/60269766/5af6a6d2-4165-4d1b-b217-17fc2309927b)

### 3.2 First Optimization: 
#### 3.2.1 Tutor search and Information Profiling cache Implementation:
![Imagen de WhatsApp 2023-12-04 a las 19 00 14_b386487e](https://github.com/Moviles202320Grupo12/Unimaps_Kotlin/assets/60269766/e707a770-f036-4fa1-aa86-27f906bed329)


## 4. Business questions relevant to the sprint 💼 


### 1. How much time does the user take to register for the application?

To determine the time it takes for a user to register in the application, we calculate the time in milliseconds before registration and after the registration. When the Android activity is finished is taken to calculate the total time:

**Calculation of initial time in milliseconds:** This is done at the start-up of the activity: 
<img width="447" alt="Captura de pantalla 2023-12-04 a la(s) 6 57 25 p  m" src="https://github.com/Moviles202320Grupo12/Unimaps_Kotlin/assets/69610038/af35b239-c509-4d81-b2ca-ebc771c1d354">

**Calculation of final time in milliseconds:** This is done in the final stage of the registration activity when the activity is finished after a successful registration: 
<img width="505" alt="Captura de pantalla 2023-12-04 a la(s) 6 55 57 p  m" src="https://github.com/Moviles202320Grupo12/Unimaps_Kotlin/assets/69610038/12095376-0e2b-4c35-8c04-92f7046d9c29">

After this, we store the time value in FireStore:
<img width="617" alt="Captura de pantalla 2023-12-04 a la(s) 7 02 31 p  m" src="https://github.com/Moviles202320Grupo12/Unimaps_Kotlin/assets/69610038/6a30f130-da2d-4400-a7e0-5c90bda009cb">

As we can see in the following image the records are successfully stored in FireStore:
<img width="865" alt="Captura de pantalla 2023-12-04 a la(s) 7 11 48 p  m" src="https://github.com/Moviles202320Grupo12/Unimaps_Kotlin/assets/69610038/262cce9b-32aa-4468-8b52-5d4b8015c067">

We can see the result of the analysis in the following chart:

![Figure_1](https://github.com/Moviles202320Grupo12/Unimaps_Kotlin/assets/69610038/0075f1c1-f871-46fa-b33f-58035a115799)

We can conclude from the graph that the vast majority of users take around 10 seconds to register, which is a good time. This indicates that registration is not an activity that complicates users much. 

The data was directly extracted from FireStore and analyzed in the following Pyhton Script to generate the graph:

<img width="706" alt="Captura de pantalla 2023-12-04 a la(s) 9 09 49 p  m" src="https://github.com/Moviles202320Grupo12/Unimaps_Kotlin/assets/69610038/ecb08449-c2a2-4f42-9ec7-c2c1df265557">

### 2. What are the tutors most searched for by users?

To determine the interaction of users with the tutor view and how do they interact with existing tutors, we created various counter that are activated when a search tutor is interacted with.

We added a new attribute to the tutor for count his number of searches:

![image](https://github.com/Moviles202320Grupo12/Unimaps_Kotlin/assets/89108988/0865242c-5c7a-4a36-85d4-e1065ad45bd0)

Also, we added a function in tutors for update the number of searches that have all of the tutors:

![image](https://github.com/Moviles202320Grupo12/Unimaps_Kotlin/assets/89108988/cdd4ea61-2edb-4e15-a06d-6d28dc71e224)

Finally, we modify the search for add a nue search to the tutors when he appears in the list of result of the search.

![image](https://github.com/Moviles202320Grupo12/Unimaps_Kotlin/assets/89108988/230dd5c4-6dbd-4c47-9099-0e79c83ec716)


![Imagen de WhatsApp 2023-12-04 a las 23 00 39_db3d7cb1](https://github.com/Moviles202320Grupo12/Unimaps_Kotlin/assets/60269766/c66107d2-3ab8-4ad9-baf8-8fcb733b4fc3)

With this data , is possible to infer which tutors are the most sought after and why.
### 3. What kind of events are the most selected by users?
For the events selected by the users, we add a counter for this value in all of the events, that wen a event is selected by an user, it increments in 1. And vith this information, we generate a grefic with the events mosre selected, that will help us to know wath kind of events promocionate.

![Imagen de WhatsApp 2023-12-04 a las 21 30 20_4fa27169](https://github.com/Moviles202320Grupo12/Unimaps_Kotlin/assets/60269766/fe8b3bff-c55a-4ef9-be14-6885af6c8386)

In addition of introducing the capability to register in the events that are shown, a new feature to see the most popular events according to the inscriptions made by user shown in a new view.This way we can visualize the interest of the users in way that they can also interact with the data in real time.
![Imagen de WhatsApp 2023-12-04 a las 21 06 56_7ff4558e](https://github.com/Moviles202320Grupo12/Unimaps_Kotlin/assets/60269766/d5f7decb-2615-477b-8b05-a88639310644)


## 5. New Features

### 5.1 New Maps implementation: Third-Party Navigation App

In recent sprints, our map functionality primarily relied on a Google Maps plugin with a search feature. However, we've recognized that this approach may not be as user-friendly as we envision. Particularly for newcomers, search results may not always align with their expectations, and they might not be familiar with specific building names. As a solution, we've decided to introduce an interactive map that provides users with visual representations of each building through photos, along with their respective locations. When users decide on a particular building to visit, the app seamlessly guides them to the destination using the optimal route from Waze or Google Maps, an external navigation service. This way, we leverage the strengths of both Google Maps and Waze, offering users the best of both worlds.

<img width="846" alt="Captura de pantalla 2023-12-04 a la(s) 8 02 24 p  m" src="https://github.com/Moviles202320Grupo12/Unimaps_Kotlin/assets/69610038/01872132-d7bd-4279-b7b2-41d287d95836">

### 5.2 New Events Implementation: Popularity in Events

In addition of introducing the capability to register in the events that are shown, a new feature to see the most popular events according to the inscriptions made by user shown in a new view.This way we can visualize the interest of the users in way that they can also interact with the data in real time.
![Imagen de WhatsApp 2023-12-04 a las 21 06 56_7ff4558e](https://github.com/Moviles202320Grupo12/Unimaps_Kotlin/assets/60269766/d5f7decb-2615-477b-8b05-a88639310644)

### 5.3 Whatsapp connection:
As said in the previous Vica Voce, we implemented the capability to open a chat with the tutor , the user wants to have tutoring with. In this instance we made so with the phone of the registed tutor , the user could open a direct chat throught whatsapp.

### 5.4 FingerPrint Log In:
As an additional use of the sensors of the phone that are already being use by the app and to allow a variety of ways of login for the user, we implemented a fingerprint login through the use of a fingerprint scanner. 
![Imagen de WhatsApp 2023-12-04 a las 23 39 21_2bd76507](https://github.com/Moviles202320Grupo12/Unimaps_Kotlin/assets/60269766/bbad3108-14bc-4359-bab5-419bd1507879)

#### 5.1.1 QA #1: Cache Management:


When it comes to caching, it's crucial to be mindful of how resources are utilized, especially in this function. An effective approach to managing cache usage is to optimize its consumption, particularly when dealing with images. Therefore, we use Glide to cache the images present in the places of interest and reduce the loading time. Specifically in Glide, we used a disk caching mechanism, that involves storing images on the device's local storage (disk). This caching strategy is crucial for improving performance and user experience in Android applications, particularly in scenarios where network bandwidth is limited or the user is offline. The impacts on performance are:

* **Faster Loading Times**: Disk caching contributes to faster loading times for images since they can be retrieved locally rather than fetching them over the network.

* **Offline Access**: Cached images can be accessed even when the device is offline, providing a seamless experience to users without requiring a network connection.

* **Reduced Bandwidth Usage**: By serving images from the local cache, disk caching minimizes the consumption of network bandwidth, which is particularly beneficial for users on limited data plans.

* **Optimized User Experience**: The combination of local storage and persistence enhances the overall user experience by ensuring that images are available quickly and consistently.

We use the glide cache in the recycle (carrousel) view of the places of interest the user can navigate to. The following is an example of the image being cached with glide in the Map View:

<img width="388" alt="Captura de pantalla 2023-12-04 a la(s) 8 33 18 p  m" src="https://github.com/Moviles202320Grupo12/Unimaps_Kotlin/assets/69610038/f370fa99-544f-4264-8be4-830bec16e6a9">

The glide implementation cache is done in the `onBindViewHolder` function of the `RVAAdapter`:

<img width="627" alt="Captura de pantalla 2023-12-04 a la(s) 8 16 57 p  m" src="https://github.com/Moviles202320Grupo12/Unimaps_Kotlin/assets/69610038/d11124a3-84e7-4d3b-9c5a-6829e27a9a4c">

As we can see in the image, the Glide library uses the DiskCacheStrategy. All strategies to enhance performance.

#### 5.2.2 QA #2: Eventual Connectivity:
I enhanced user awareness of internet connectivity in the application by implementing effective management techniques. These techniques primarily involve using signs or banners to indicate potential disruptions and deficiencies in content display due to connectivity issues. The design of these visual cues aims to promptly inform users about any connectivity problems that could affect the seamless display of content.

To achieve this, I incorporated banners or messages that dynamically appeared when the application detected suboptimal connectivity. These visual alerts served as notifications to users, signaling issues such as slow, intermittent, or complete absence of internet connectivity. By providing these alerts, users were made aware that their content viewing experience might be impacted. This functionality was implemented in the Map Fragment, as we can in the following Image:

<img width="784" alt="Captura de pantalla 2023-12-04 a la(s) 8 54 11 p  m" src="https://github.com/Moviles202320Grupo12/Unimaps_Kotlin/assets/69610038/395eb133-447a-4305-a97a-224a8a047e7a">

Beyond just alerting users about connectivity problems, the implemented signs also offered valuable information on potential solutions or actions users could take to improve their connection. This proactive communication strategy went beyond merely informing users about the current connection status; it guided them on practical steps to handle the situation and enhance their overall experience within the application.

<img width="397" alt="Captura de pantalla 2023-12-04 a la(s) 8 52 04 p  m" src="https://github.com/Moviles202320Grupo12/Unimaps_Kotlin/assets/69610038/445d5491-9bde-4dcf-838b-52afd3b361fd">

The guidance included suggestions such as checking network settings, switching to a more stable network, or trying again later when the connection is more reliable. By adopting this comprehensive approach, the application ensured not only user awareness but also empowered users to take informed actions to optimize their connectivity and improve their interaction with the app.

## 6. Ethical Component
https://www.youtube.com/watch?v=u50D10MVa0Q

## 7.FUNCTIONALITIES AND DETAILS OF EACH SPRINT UNTIL NOW

### Features:
#### Sprint 2:
a. functionality that uses at least one sensor in the phone: Points
b. functionality that answers type 2 questions: Events
c. functionality that is context aware: Tutors
e. functionality that allows users authentication: Login
d. functionality that is considered smart features: Energy efficient
f. functionality that uses external services. (One functionality different from authentication should be connected to the backend): Map

#### Sprint 3:
* Authentication with Firebase service
* Events Connected to Firebase Service
* Tutors Connected to firebase service
* Maps integration

#### Sprint 4:

Top registered Events
Most searched Tutors
Log in with fingerPrint
Whatsapp connection
Maps and Waze Connection

### BQs:

#### Sprint 2:

1. How long does it take for the user to specify the destination spot?
2. What are the favorite features of the users?
3. How much time does it take to register in the app?
4. How much time does it take to publish something?

#### Sprint 3:
[1. What is the operating system of the devices on which the application is installed?](https://github.com/Moviles202320Grupo12/Unimaps_Kotlin/wiki/Sprint-3#1-what-is-the-operating-system-of-the-devices-on-which-the-application-is-installed)

[2. What is the average app usage time?](https://github.com/Moviles202320Grupo12/Unimaps_Kotlin/wiki/Sprint-3#2-what-is-the-average-app-usage-time)

[3. Which is the most used way to log in?](https://github.com/Moviles202320Grupo12/Unimaps_Kotlin/wiki/Sprint-3#3-which-is-the-most-used-way-to-log-in)

[4. How many coupons are claimed by users?](https://github.com/Moviles202320Grupo12/Unimaps_Kotlin/wiki/Sprint-3#4-how-many-coupons-are-claimed-by-users)

#### Sprint 4:

1. How much time does the user take to register for the application?
2. What are the tutors most searched for by users?
3. What kind of events are the most selected by users?

### EVENTUAL CONNECTIVITY STRATEGIES:
[Map connectivity management:](https://github.com/Moviles202320Grupo12/Unimaps_Kotlin/wiki/Sprint-3#map-connectivity-management)

[Events connectivity management:](https://github.com/Moviles202320Grupo12/Unimaps_Kotlin/wiki/Sprint-3#events-connectivity-management)

[Walking Points connectivity management:](https://github.com/Moviles202320Grupo12/Unimaps_Kotlin/wiki/Sprint-3#walking-points-connectivity-management)

*     Implementation of Temporal Databases for saving the informtion uploaded to the app when there is no internet
*     Displaying banners to the users when the app changes the connectivity state or when it enter to a view without internet
*     Usage of Visibility objects to change the displayed elements in moments of struggle of internet
*     Implementation of method to replace the network images with local default images when needed

Sprint 4:
Tutors connectivity Implemented in the same manner as events.

### LOCAL STORAGE STRATEGIES:
Our strategy for local storage in our application is mainly based on saving important information in memory, but that does not require too much space, thinking about the hardware specifications that user devices may have, the comfort and privacy when it comes to manage this data.
[Walking Points Local Storage:](https://github.com/Moviles202320Grupo12/Unimaps_Kotlin/wiki/Sprint-3#walking-points-local-storage)

### CONCURRENCY/MULTITHREADING:

[Corutines and asynchronous functions:](https://github.com/Moviles202320Grupo12/Unimaps_Kotlin/wiki/Sprint-3#corutines-and-asynchronous-functions)

Asynchronous functions usage: Especially when using the external services like firebase and in all the others cases when an activity can get done without waiting for anything to happen in the app

### CACHING STRATEGIES:
[Events Feed Cache:](https://github.com/Moviles202320Grupo12/Unimaps_Kotlin/wiki/Sprint-3#events-feed-cache)

Chache implemented to store objects for later presentation in such way it helps the future load times and to allow viewing of the app when there is no connection.

Sprint 4:
Tutors cache Implemented in the same manner as events.

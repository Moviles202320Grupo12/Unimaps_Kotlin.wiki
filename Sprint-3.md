Sprint 3 - Kotlin team
# App Report Link:
###
https://uniandes-my.sharepoint.com/:w:/r/personal/j_alfonsor_uniandes_edu_co/Documents/App%20Report-3.pdf.docx?d=w234fdcc9a3d449d0b91b04a2dd693e75&csf=1&web=1&e=ItlnyA
# Sprint 3 Derivables:
## Sprint 2 Features 🌟:


## List all the features implemented in sprint 2.

### a. 1 functionality that uses at least one sensor in the phone: Points
![image](https://github.com/Moviles202320Grupo12/Unimaps_Kotlin/assets/89108988/3472a404-6e11-46e3-8ba0-72a954a497b4)
![image](https://github.com/Moviles202320Grupo12/Unimaps_Kotlin/assets/89108988/f6b21cf4-ea95-449e-a85a-81faf0bdc225)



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

When device is low on charge the feature will try to minimize energy loss by avoiding extensive searches and manipulations of data that is not in memory

### e. 1 functionality that allows users authentication: Login
To implement a functionality that allows the user to authenticate, we implement sign in form and a sign up form. The code snippet below demonstrates how this functionalities are integrated into the kotlin application:
![imagen](https://github.com/Moviles202320Grupo12/Unimaps_Kotlin/assets/60269766/d3fae0ec-7b06-4451-87a1-ad7e368d9f59)

### f. 1 functionality that uses external services. (One functionality different from authentication should be connected to the backend): Map

Map that is connected to an external database

##  Sprint 3 Features 🌟:

### Authentication with Firebase service 

In this sprint, we use the Firebase authentication service to authenticate users with our app. We mainly use these two methods:

1. **Email and password authentication:**

In the following image, we can see a user authenticating using the Email/password authentication service:

<img width="350" alt="Captura de pantalla 2023-11-06 a la(s) 10 57 27 p  m" src="https://github.com/Moviles202320Grupo12/Unimaps_Kotlin/assets/69610038/5213a27c-8451-4ccf-be00-925b48e5d765">

After a successful login to the app, the user can enter the app providing his email account and password credentials.

2. **Social authentication with Google account (Gmail account):**

In the following image, we can see a user authenticating using the Firebase social authentication service:

<img width="347" alt="Captura de pantalla 2023-11-06 a la(s) 10 19 53 p  m" src="https://github.com/Moviles202320Grupo12/Unimaps_Kotlin/assets/69610038/54fef967-dfa4-4d67-99a7-ac8583862391">

After a successful login to the app, the user can enter with his Google account.

In the following image we can see a sample of users authenticated with the app with different methods:

<img width="589" alt="Captura de pantalla 2023-11-06 a la(s) 10 26 27 p  m" src="https://github.com/Moviles202320Grupo12/Unimaps_Kotlin/assets/69610038/685eee73-5d7b-4988-afb2-d3d636674b8e">

### Maps integration:

For this sprint, the graphical part of the map was enhanced, and the context-aware feature was improved, as it now displays a message when visiting the university. Location and navigation are not yet implemented.

* **In the following image, we can see the map implementation in the app navigation fragment when a user is visiting the university campus:**

<img width="350" alt="Captura de pantalla 2023-11-06 a la(s) 11 47 44 p  m" src="https://github.com/Moviles202320Grupo12/Unimaps_Kotlin/assets/69610038/0d9df889-8882-4944-ab4d-e2bdf94c755c">

* **Here is the app navigation panel (even though the navigation is not functioning yet):**

<img width="347" alt="Captura de pantalla 2023-11-06 a la(s) 11 49 01 p  m" src="https://github.com/Moviles202320Grupo12/Unimaps_Kotlin/assets/69610038/1d6ec54c-b84f-43fe-8504-c08764b98a6e">

The default location is Los Andes University campus the navigation features are not yet developed.

### a. Specify what are your BQs for this sprint.

[1. What is the operating system of the devices on which the application is installed?](https://github.com/Moviles202320Grupo12/Unimaps_Kotlin/wiki/Sprint-3#1-what-is-the-operating-system-of-the-devices-on-which-the-application-is-installed)

[2. What is the average app usage time?](https://github.com/Moviles202320Grupo12/Unimaps_Kotlin/wiki/Sprint-3#2-what-is-the-average-app-usage-time)

[3. Which is the most used way to log in?](https://github.com/Moviles202320Grupo12/Unimaps_Kotlin/wiki/Sprint-3#3-which-is-the-most-used-way-to-log-in)

[4. How many coupons are claimed by users?](https://github.com/Moviles202320Grupo12/Unimaps_Kotlin/wiki/Sprint-3#4-how-many-coupons-are-claimed-by-users)

### b. Specify what is your eventual connectivity strategy(ies).
[Map connectivity management:](https://github.com/Moviles202320Grupo12/Unimaps_Kotlin/wiki/Sprint-3#map-connectivity-management)

[Events connectivity management:](https://github.com/Moviles202320Grupo12/Unimaps_Kotlin/wiki/Sprint-3#events-connectivity-management)

[Walking Points connectivity management:](https://github.com/Moviles202320Grupo12/Unimaps_Kotlin/wiki/Sprint-3#walking-points-connectivity-management)
### c. Specify what is your local storage strategy(ies).

[Walking Points Local Storage:](https://github.com/Moviles202320Grupo12/Unimaps_Kotlin/wiki/Sprint-3#walking-points-local-storage)

### d. Specify what is your multi-threading strategy(ies).

[Corutines and asynchronous functions:](https://github.com/Moviles202320Grupo12/Unimaps_Kotlin/wiki/Sprint-3#corutines-and-asynchronous-functions)

### e. Specify what is your caching strategy(ies).

[Events Feed Cache:](https://github.com/Moviles202320Grupo12/Unimaps_Kotlin/wiki/Sprint-3#events-feed-cache)


## Business questions relevant to the sprint 💼 

### 1. What is the operating system of the devices on which the application is installed?

To determine the operating system version, the following steps are followed: 

**1. The OS of the current user is determined.**

The following Kotlin function was created and used to determine the OS version of the current user:

<img width="494" alt="Captura de pantalla 2023-11-06 a la(s) 3 51 33 a  m" src="https://github.com/Moviles202320Grupo12/Unimaps_Kotlin/assets/69610038/b090477c-36b3-44d3-b795-c6ff4a22393e">

This Kotlin function `getAndroidVersion` is designed to retrieve information about the Android operating system version and the associated SDK (Software Development Kit) version. It does the following:

* It retrieves the release version of the Android operating system using `Build.VERSION.RELEASE` and stores it in the release variable. 
* Then it also retrieves the SDK version of the Android operating system using `Build.VERSION.SDK_INT` and stores it in the `sdkVersion` variable. 
* Finally, it constructs a string that combines both the Android SDK version and the release version, forming a human-readable representation, and returns it.

So, when `getAndroidVersion()` is called, it will return a string like "Android SDK: 30, version: 11" if your device is running Android 11 with SDK version 30, for example. This information can be useful for logging, diagnostics, or displaying system information to the user.

To avoid storing the same value of the same user, more than once in the database, the Android Shared Preferences are used. So, the `getAndroidVersion()` will only be called when the user downloads the app for the first time. This is done in the following code inside the `onResume()` method of the `LogInActivity`:

<img width="737" alt="Captura de pantalla 2023-11-06 a la(s) 4 08 59 a  m" src="https://github.com/Moviles202320Grupo12/Unimaps_Kotlin/assets/69610038/8c50c2ff-5ecb-4973-be69-3010edd4bafa">

* The code first checks whether a boolean preference called `firstrun` is set to true using prefs!!.getBoolean("firstrun", true). This is a common pattern to determine if the app is being run for the first time.
* It sets the `firstrun` preference to false so that the code doesn't run on subsequent launches.
* It retrieves the Android operating system version using the `getAndroidVersion()` function and stores it in the `androidVersion` variable.
* It initializes a CoroutineScope with the main dispatcher, which is used for asynchronous operations.
* Inside the coroutine, it calls `loginViewModel.storeAndroidVersion(androidVersion)` to store the detected Android version in the Firebase database.
* It logs a success message if the operation was successful and an error message if an exception occurred.

**2. The value of the OS version is stored in the Firebase database.**

The following function stores the value of the user's device Android version in the database:

<img width="683" alt="Captura de pantalla 2023-11-06 a la(s) 4 13 40 a  m" src="https://github.com/Moviles202320Grupo12/Unimaps_Kotlin/assets/69610038/db1c8239-6daa-4914-8ff2-0ff51ed93a67">

The function is executed in an asynchronous way in a coroutine context.

The business questions results are stored in the following Firebase collection: 

<img width="1222" alt="Captura de pantalla 2023-11-06 a la(s) 5 18 26 a  m" src="https://github.com/Moviles202320Grupo12/Unimaps_Kotlin/assets/69610038/8b6f3501-777c-4c34-aeba-6c4a537947b5">

**3. The information in the database collection is retrieved and analyzed, and the results are put into a graph.**

The results of the graph can be seen in the following bar chart:

![graph_sdk](https://github.com/Moviles202320Grupo12/Unimaps_Kotlin/assets/69610038/348ab563-d319-448a-bdf3-bd88582585ec)

In the graph results, it's evident that the majority of app users have Android version 13 with SDK version 33 as their operating system. On the other hand, a smaller proportion of users are on Android versions 9 and 14, with SDKs versions 28 and 34 respectively.

To get the actual and real data the following Python script is executed to connect to the Firebase database and graphs the results for this business question:

<img width="699" alt="Captura de pantalla 2023-11-06 a la(s) 5 26 19 a  m" src="https://github.com/Moviles202320Grupo12/Unimaps_Kotlin/assets/69610038/27e38fc9-e887-471e-85d6-671d5fa0023a">

### 2. What is the average app usage time?

To determine the average amount that a person uses the application, we use a time measurement that measures from when the user logs in until the application exits with the following code:
 
![image](https://github.com/Moviles202320Grupo12/Unimaps_Kotlin/assets/89108988/6fc58f9f-fd5b-4a48-a867-c5bc98f3c780)
![image](https://github.com/Moviles202320Grupo12/Unimaps_Kotlin/assets/89108988/1b3870f7-ef77-4fba-a1de-3742f2f30d2a) 
If we notice, the time ends only when destroying the main activity, and then showing in the log how much total time the user spent in the application and recording it in the DB.


Subsequently, with the data in the database, we make a graph with the average usage time of each of the few users so far, which is measured with the total time over the number of times they have used the application. With this graph, we can see how many users use the application very little or a lot and improve regarding that.

![Average-User](https://github.com/Moviles202320Grupo12/Unimaps_Kotlin/assets/89108988/d4464561-5cf0-4b20-b63d-90767c1ad317)

Here we can see the average total usage among all users for the month of October, this graph would be made for all months.

![Promedio](https://github.com/Moviles202320Grupo12/Unimaps_Kotlin/assets/89108988/93a4e879-92bc-4404-b3c1-267415e02c9e)

Finally, we make a graph with the total average for each of the months to realize how the average is evolving over time, ensuring that this average goes up.

![Average-Month](https://github.com/Moviles202320Grupo12/Unimaps_Kotlin/assets/89108988/39659621-d17b-499e-ab4c-2bca8122b00f)


### 3. Which is the most used way to log in?

**1. The way to log in that the current user used is determined.**

To determine the way that the current user used to sign in we use the following Kotlin functions:
<img width="1206" alt="Captura de pantalla 2023-11-06 a la(s) 9 36 49 p  m" src="https://github.com/Moviles202320Grupo12/Unimaps_Kotlin/assets/69610038/23272036-7d50-403a-993e-3b399063b9f9">

The `firebaseAuthWithGoogle` function updates the database and increases the number of times the user has logged in with his Google account. In the same way, the `signInWithEmailAndPassword` function updates the database and increases the number of times the user has logged in with his email and password.

By implementing these functions we can know how each user has logged in.

**2. The way to log in that the current user used is stored in the Firebase database.**

After determining the current user's way to log in, this value is stored in the Firebase database to do an analysis of the info recollected for all the users. The following function stores this value in the database:

<img width="625" alt="Captura de pantalla 2023-11-06 a la(s) 9 43 50 p  m" src="https://github.com/Moviles202320Grupo12/Unimaps_Kotlin/assets/69610038/2498e114-ab39-4bf7-b6b1-6b9076f1795a">

As we can see, the `updateWaysLogIn` function, stores the value of the way that the users used to log in to the database. The collection that stores all the documents of each time each user has logged in is called `ways_login`.

**3. The information in the database collection is retrieved and analyzed, and the results are put into a graph.**

The results of the business question analysis can be seen in the following charts:

![WAYS_TO_LOGIN](https://github.com/Moviles202320Grupo12/Unimaps_Kotlin/assets/69610038/28615d45-33bf-4608-bec0-92adb54361d1)

![WAYS_LOGIN_PIE](https://github.com/Moviles202320Grupo12/Unimaps_Kotlin/assets/69610038/54e86603-0967-4c88-bc34-c37bbb075d8d)

From the graph results, it's evident that the majority of app users use the email and password method of authentication to log in. On the other hand, a smaller proportion of users use the Google auth authentication method. This means that we should focus on providing high availability and a good user experience for these auths methods.

To get the actual and real data the following Python script is executed to connect to the Firebase database and graphs the results for this business question:

<img width="703" alt="Captura de pantalla 2023-11-06 a la(s) 9 19 09 p  m" src="https://github.com/Moviles202320Grupo12/Unimaps_Kotlin/assets/69610038/18868c33-1e76-4b67-915f-5953b916c6db">

### 4. How many coupons are claimed by users?

**1. The number of coupons of the current user are determined.**
To determine how many coupons each user has claimed, first of all, we check the local storage, just like with walking points.
![image](https://github.com/Moviles202320Grupo12/Unimaps_Kotlin/assets/89108988/3b506281-91aa-4994-8f33-721039020b5e)
![image](https://github.com/Moviles202320Grupo12/Unimaps_Kotlin/assets/89108988/c2ada2aa-c53f-4db6-9e9a-eefe523144e2)

**2. The number of coupons per user are stored in the Firebase database.**
Then, we record the number of coupons obtained in Firebase so that the corresponding analysis can be carried out, only if there is an internet connection, if there is not, the coupons are kept in the local storage so that they are updated when the connection is recovered.

![image](https://github.com/Moviles202320Grupo12/Unimaps_Kotlin/assets/89108988/ffa89584-72a0-47bf-863a-fbde24640119)
![image](https://github.com/Moviles202320Grupo12/Unimaps_Kotlin/assets/89108988/e3f66e76-410c-4c67-afc4-d52637981706)


**3. The information in the database collection is retrieved and analyzed, and the results are put into a graph.**

The results of the business question analysis can be seen in the following bar chart:

![Coupons per user](https://github.com/Moviles202320Grupo12/Unimaps_Kotlin/assets/69610038/018f162e-bcc9-4043-a94d-a433cac4e921)

This was the Python script that was used to perform said analysis, accessing the user data and displaying it in the graph above.

<img width="905" alt="Captura de pantalla 2023-11-06 a la(s) 8 58 49 p  m" src="https://github.com/Moviles202320Grupo12/Unimaps_Kotlin/assets/69610038/b0ab91d8-bb64-42b6-addd-b06e84d88239">



## Eventual connectivity strategies 🌐


### Map connectivity management: 
The map navigation and visualization features are disabled when there is no internet connection. Nevertheless, to avoid any connectivity antipatterns the app informs the user of this situation indicating that it is not possible to navigate and visualize the map without an internet connection and as soon the connection returns the map will be displayed again.

> **Important note:** According to Google Maps Platform Service Specific Terms, is against Google policy to cache the whole Google maps and navigation. The only part of the Google Maps API the app can cache is certain geocoding results (and even then, only certain results, and only for a limited time). There is no way to cache the interactive maps on the app server. Source: [Google Maps Platform Service Specific Terms](https://cloud.google.com/maps-platform/terms/maps-service-terms/)

**View of the map with internet connection:**

![MAPS_WITH_INTERNET](https://github.com/Moviles202320Grupo12/Unimaps_Kotlin/assets/69610038/666ecfd4-4db4-47ab-9e93-02f82efc286e)

**View of the map without internet connection:**

![MAPS_WITHOUT_INTERNET](https://github.com/Moviles202320Grupo12/Unimaps_Kotlin/assets/69610038/05c0e1b2-040d-4f17-84cb-74e441ba56d5)

### Events connectivity management: 
The Event filtering and visualization features are disabled when there is no internet connection. Nevertheless, to avoid any connectivity antipatterns the app informs the user of this situation indicating that it is not possible to visualize the events without an internet connection and as soon the connection returns the map will be displayed again.

And in the case that the user visualized the events before losing internet connection, the events will be saved in a cache.

**View of the Events Feed without internet connection:**

<img width="364"  src="https://github.com/Moviles202320Grupo12/Unimaps_Kotlin/assets/60269766/af9e5b5a-31cd-4922-9421-4e0ae691105a">



**View of the Events Feed with internet connection:**

<img width="364"  src="https://github.com/Moviles202320Grupo12/Unimaps_Kotlin/assets/60269766/ebd591ee-758e-40d1-b3f4-e08d01cee65d">

### Walking Points connectivity management: 
The view of the walking points and the coupons claimed are enabled when there is no internet connection. However, the record of points earned or coupons claimed cannot be uploaded to Firebase until the user recovers their connection, therefore, so that the user does not lose their points or coupons, these will be saved permanently. local, and when it leaves the walking points view, you will be notified with a small message that the points could not be saved correctly in the cloud, but as soon as you recover your connection, these will be saved, since we already have an image of these locally.


**View of the Walking Points without internet connection:**

![image](https://github.com/Moviles202320Grupo12/Unimaps_Kotlin/assets/89108988/cf017ebd-6f57-4ca5-ad47-e68292159535)
![image](https://github.com/Moviles202320Grupo12/Unimaps_Kotlin/assets/89108988/91de4f8f-800f-4413-a43b-2ee3db916910)







**View of the Walking points with internet connection:**

![image](https://github.com/Moviles202320Grupo12/Unimaps_Kotlin/assets/89108988/3472a404-6e11-46e3-8ba0-72a954a497b4)



## Local storage strategies 🗄️
### Walking Points Local Storage

Our strategy for local storage in our application is mainly based on saving important information in memory, but that does not require too much space, thinking about the hardware specifications that user devices may have, the comfort and privacy when it comes to manage this data.

Therefore, we decided to apply the local storage strategy to the walking points as follows:
      
- First of all, with the getInt function, we obtain the values stored in local memory of the coupons and points, to be able to show them to the user 
and perform update operations with them. This is done as soon as you enter the walking points view.

![image](https://github.com/Moviles202320Grupo12/Unimaps_Kotlin/assets/89108988/b77a86e0-dc12-4386-bde1-d359627fe254)

- We use the sharedpreferences tool provided by Android to access the local memory and edit it, then, as seen in the image below, with the editor 
variable, we enter our two data of type Int, which would be the number of points it has the user and the number of coupons claimed at the end of 
the walking points activity, we do this so that the app does not have to go to memory every time a step is taken, thus saving resources, but saving 
the data over time not so long to reduce the possibility of loss and have them updated for the user.

![image](https://github.com/Moviles202320Grupo12/Unimaps_Kotlin/assets/89108988/412e03b5-d649-441e-a103-0c01ea0d9aed)

- Below is shown how the points are correctly saved in local memory once the walking points view is exited, with the "StepCount" tag that serves as a 
key to access them.
![image](https://github.com/Moviles202320Grupo12/Unimaps_Kotlin/assets/89108988/5ccf6539-0802-4677-b59f-d7caf4e5adc5)
![image](https://github.com/Moviles202320Grupo12/Unimaps_Kotlin/assets/89108988/bcd0dd79-03a9-49cb-bec8-d14c1d0d75a6)

Points and coupons, being information of a very small size, and which are required quickly both to update and to consult, are the best option to put in local storage, and they even allow the walking points functionality to be able to continue to function correctly even without connection, which is a great advantage when the user wants to walk around the university in areas where they do not have internet, and wants to save their points.


## Multi-threading/Concurrency strategies 🧵

### Corutines and asynchronous functions:

* **Database Management:** To implement a concurrency strategy in the StuZone mobile app, we leverage **coroutines and asynchronous functions** in Kotlin for all Firebase database-related read and write operations. This approach is applied across several key features, including:

* **Log-in Feature:** For the Log-In feature we used Coroutines to deal with concurrency, as we can see in the below image the code starts by initializing a CoroutineScope with the `Dispatchers.Main` context. This sets up a coroutine scope that allows to launch of coroutines on the main thread for Android UI operations.

<img width="896" alt="Captura de pantalla 2023-11-02 a la(s) 2 36 14 a  m" src="https://github.com/Moviles202320Grupo12/Unimaps_Kotlin/assets/69610038/0a1549c5-84e3-4e05-ac76-0b3feb28ba46">

Inside the coroutine scope, a new coroutine is launched using the launch builder. This coroutine is responsible for running the asynchronous operation, specifically the `verifyUserLogIn` function.

Within the launched coroutine, there's a call to the verifyUserLogIn function. This function connects to a database (Firestore) and performs an asynchronous query to verify user login credentials. This operation doesn't block the main thread because it's running in a coroutine on a different thread (`Dispatchers.Main` is for UI operations).

* **Async Functions:** For the usage and management of asynchronous functions a package called `asynctasks` was created where all asynchronous functions were defined:

<img width="205" alt="Captura de pantalla 2023-11-02 a la(s) 2 45 40 a  m" src="https://github.com/Moviles202320Grupo12/Unimaps_Kotlin/assets/69610038/491c0235-bf21-47b9-999a-228370ad8600">

As is possible to see in the image a Kotlin class called `DBAsyncTask` was created. This is the connection manager of the Firestore database. All write/read operations in this class are managed in an asynchronous way. For instance, for the Log-In feature:

<img width="718" alt="Captura de pantalla 2023-11-02 a la(s) 2 47 52 a  m" src="https://github.com/Moviles202320Grupo12/Unimaps_Kotlin/assets/69610038/949c2432-faef-4dce-b3b2-665c77f27bb5">

The `verifyUserLogIn` function provided is an asynchronous function in Kotlin that connects to a database, specifically Firestore, to verify user login credentials. Let's break down how concurrency works in this function:

1. The `verifyUserLogIn` function starts by declaring a mutable list dataSet to hold the result data, which will be a list of UserModel objects.
2. It uses the try block to handle exceptions that might occur during the database operation.
3. Inside the `try` block, the function makes an asynchronous database query using Firestore's Kotlin extension function `get().await()`. This is the point where concurrency is involved because the function initiates a non-blocking database query and continues to execute other code while waiting for the query result.
4. Once the query result is available, it's stored in the `snapshot` variable. The function then checks if the snapshot is not empty, which means that at least one document matching the query criteria was found.

Concurrency in this function is primarily focused on the database query part. The query is asynchronous, meaning **it doesn't block the execution of the function**. The function can continue executing other code while it waits for the query result. This is achieved using Kotlin's coroutines and the `await()` extension function, which allows writing asynchronous code in a more sequential and readable manner.

By addressing this concurrency strategy of coroutines in Android, we can offload time-consuming operations from the main thread to keep our app responsive while providing a good user experience and avoiding any blocking of the main thread of the app.

## Caching strategies  📂

### Events Feed Cache:
A caching strategy is implemented to store and retrieve a list of events. The caching strategy uses a text-based file in the app's cache directory to save and load the list of events.

Here's a breakdown of the caching strategy in this code:

1. saveEventsToCache(events: List<Event>): This function is responsible for saving the list of events to a text file in the app's cache directory. 

![SAVECACHE](https://github.com/Moviles202320Grupo12/Unimaps_Kotlin/assets/60269766/a409ed0f-d00e-449d-a397-2bd98bdd7d48)

It does the following:

*        Opens a file named "events_cache.txt" for writing in the cache directory.
*        Converts the list of events to a JSON format using the Gson library.
*        Writes the JSON data to the cache file and closes the file.

2.  loadEventsFromCache(): This function is responsible for loading the list of events from the cache. 
![LAODCACHE](https://github.com/Moviles202320Grupo12/Unimaps_Kotlin/assets/60269766/1e139bbe-9a68-4308-b363-623d2b0e6651)

It does the following:

*         Attempts to open the "events_cache.txt" file in the cache directory for reading.
*         If the file exists, it reads the JSON data from the file.
*         Converts the JSON data back into a list of events using the Gson library and a TypeToken.

The purpose of this caching strategy is to store the list of events locally on the device for offline use. When the app is launched or when there is no internet connectivity, the code attempts to load the events from the cache. If the cache file doesn't exist or there is an issue with reading it, the app displays a message indicating that there is no internet and that the events will be loaded when internet connectivity is available.

This approach is useful for improving app performance and ensuring that users can access event data even when they are not connected to the internet. It's a common strategy for mobile apps that need to handle offline scenarios. The code uses the Gson library for JSON serialization and deserialization of event data.

## Ethical Component video:

http://youtu.be/XRHXQG9A_hw
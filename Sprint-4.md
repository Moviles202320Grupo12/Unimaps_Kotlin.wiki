## Sprint 4 - Kotlin Team
## 1. CORRECTIONS MADE SINCE LAST SPRINT
### Horizontal views Fixed:
### Tutors and events Search bars and Buttons now working as intended
### Scroll element added to views where it was missing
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
#### 3.1.1 Tutor search and Information Profiling:
![Imagen de WhatsApp 2023-12-04 a las 18 56 19_18f5161f](https://github.com/Moviles202320Grupo12/Unimaps_Kotlin/assets/60269766/b3d94f85-3d7b-42ea-92d9-abde0e50c8e8)

### 3.2 First Optimization: 
#### 3.2.1 Tutor search and Information Profiling cache Implementation:
![Imagen de WhatsApp 2023-12-04 a las 19 00 14_b386487e](https://github.com/Moviles202320Grupo12/Unimaps_Kotlin/assets/60269766/e707a770-f036-4fa1-aa86-27f906bed329)


## 4. Business questions relevant to the sprint 💼 


### 1. How much time does the user take to register for the application?

To determine the time it takes for a user to register in the application, we calculate the time in milliseconds before registration and after the registration. When the Android activity is finished is taken to calculate the total time:

**Calculation of initial time in milliseconds:** This is done at the start-up of the activity: 
<img width="447" alt="Captura de pantalla 2023-12-04 a la(s) 6 57 25 p  m" src="https://github.com/Moviles202320Grupo12/Unimaps_Kotlin/assets/69610038/af35b239-c509-4d81-b2ca-ebc771c1d354">

**Calculation of final time in milliseconds:** This is done in the final stage of the registration activity when the activity is finish after a successful registration: 
<img width="505" alt="Captura de pantalla 2023-12-04 a la(s) 6 55 57 p  m" src="https://github.com/Moviles202320Grupo12/Unimaps_Kotlin/assets/69610038/12095376-0e2b-4c35-8c04-92f7046d9c29">

After this, we store the time value in FireStore:
<img width="617" alt="Captura de pantalla 2023-12-04 a la(s) 7 02 31 p  m" src="https://github.com/Moviles202320Grupo12/Unimaps_Kotlin/assets/69610038/6a30f130-da2d-4400-a7e0-5c90bda009cb">

As we can see in the following image the records are successfully stored in FireStore:
<img width="865" alt="Captura de pantalla 2023-12-04 a la(s) 7 11 48 p  m" src="https://github.com/Moviles202320Grupo12/Unimaps_Kotlin/assets/69610038/262cce9b-32aa-4468-8b52-5d4b8015c067">

We can see the result of the analysis in the following chart:

![Figure_1](https://github.com/Moviles202320Grupo12/Unimaps_Kotlin/assets/69610038/0075f1c1-f871-46fa-b33f-58035a115799)

We can conclude from the graph that the vast majority of users take around 10 seconds to register, which is a good time. This indicates that registration is not an activity that complicates users much. 

### 2. What are the tutors most searched for by users?

### 3. What kind of events are the most selected by users?


## 5. New Features

### 5.1 New Maps implementation: Waze integration:

#### 5.1.1 QA #1: Cache Management:


#### 5.2.2 QA #2: Eventual Connectivity:




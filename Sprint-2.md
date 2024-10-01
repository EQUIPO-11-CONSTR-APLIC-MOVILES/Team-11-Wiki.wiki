<details close>
<summary>

# Contributions</summary>

## Daniel Escalante Perez's Contributions
### MS5
* Including material design components
* Prototype of main screen, liked screen, account screen and filter screen
* Prototype navigation across screens
* Prototype integration of styles and order
* Detail caring

### MS6
* Description of the logo, images and icons and their rationale.
* Inclusion of the search screen in the prototype to comply with the class' requirements. 

### MS7
* Enhancement of the value proposal.

## Santiago Chamie Rey's Contributions
### MS5
* Prototype design of restaurant detail and schedule screen
* Prototype navigation across screens

### MS6
* Description of color palette

### MS7
* Rewritting the value proposal enhancement

### Sprint 2

## Diego Ortiz's Contributions


## Luis Felipe Torres's Contributions


## Samuel Goncalves Vergara's Contributions


## Manuela Pacheco Malagón's Constributions
* Logo Design
* Development of splash screen, sign up and sign in screens.
* Minor design fixes
* Selection of fonts


</details>

# Implemented business questions (BQs)

**Type 1: What features are causing the app to crash unexpectedly?**

>This is a type 1 question because it concerns the monitoring of the app's performance. In this case it relates to bugs causing the app to crash, that should be revised and fixed. The data for type of question is collected internally.

**Type 2: Is there a new restaurant nearby that matches the user's 'liked' cuisine types?**

>This is a type 2 question because it enhances the user's dining experience by leveraging their personal preferences to discover new options. By identifying new restaurants that align with the user's 'liked' cuisine types, the app provides personalized recommendations that cater to their tastes. This functionality not only introduces variety but also encourages exploration of new dining experiences, making it easier for the user to find appealing options. The system uses the user's location and historical data to deliver relevant and timely suggestions (via a notification), thereby improving their overall interaction with the app.

**Type 3: What are the screens where the users in average spend the least time weekly?**

>This is a type 3 question because it is helping the business decide if a screen with a set of functionalities is not being used nor accepted by the users. If users aren't really using a screen, the business should think about upgrading it, fixing it or removing it. The datasource for this question would be internal by using the time each user spends in the different screens weekly and doing an average. 

**Type 3: What are the most common navigation paths users take within the app?**
> This is a type 3 because it focuses on understanding user behavior within the app to optimize features and user experience. By analyzing the navigation paths, the business can identify which features are most frequently accessed, which paths are less intuitive or problematic, and where users might drop off. This insight helps in making informed decisions about feature placement, streamlining the user journey, and potentially removing or updating features that aren't being used as intended. The ultimate goal is to enhance the app’s usability and efficiency, ensuring it meets user needs effectively.

**Type 4: What are the most searched cuisines or types of food by the users?**

>This is a type 4 question due to the following considerations: the main purpose of this question involves making a profit since we can sell this data to a third-party organization who can get advantage of that. Next to this, the main source of this data comes from the interaction of the user with the app given that each search by an user is a new piece of data added to the collection.  
As mentioned before, this kind of data could be object of selling to third parties as it could help them to create value for the organization, for example, a restaurant chain manager is looking to settle a new business near de campus and wants to target the most preferred gastronomical options by people, this kind of knowledge could be derived from the sold data. Besides this, the answer to this question could help us to put or locate some adds or publicity in our app since the trends extracted from the data could attract potential sponsorships looking for more visibility. Finally, before answering this question it is necessary to find potential stakeholders that could share an interest for the data and eventually benefit for it.

**Type 5: Which of the app's features are the most used?**
>This is a type 2 questions because it concerns the direct user experience of using the different features of the app. By identifying the most popular features we could highlight them, improving the user experience, making it easier to browse the app. It is also a type 3 question because it regards the features with the purpose of understanding which features should be removed or updated to better increase the user's experience. These hybrid question tries to analize the effectivity of each implemented feature in terms of amount of usage and user satisfaction with it. 

# Analytics Pipeline Diagram (AP)
## Diagram
## Description
### Type 3: What are the screens where the users in average spend the least time weekly?
For this question, the first layer was the app and the user's interactions with it. Here, raw data was present as the actions taken by the user of entering or leaving a screen. For ingesting this data and take it to processing, we detected lifecycle events in each screen where we acted upon on "Resume" and "Pause" events to react when a user entered or left the screen. With these events, we were able to find the time when the screen was opened and when it was closed and be able to find the time between. For the integration step, we made objects that had the fields determined to be stored in the firestore database (date, screen, time in seconds, user id) to transport the data among the app's layers. Then, the object was passed to the firestore API which turned it into their JSON like format. The previous action also transfered the object to firestore (screen_time_events collection) which is our document-NoSQL storage layer. For the data computation layer we used a python analytics backend using FASTAPI and SQLAlchemy, and did the following steps.
1. Gathering the "screen_time_events" collection for average calculations.
2. Convert all the entries into python dictionaries.
3. Make a pandas dataframe out of the dictionaries.
4. Get the week and year of the event out of the date field and joining them in the following format "YYYY-W".
5. Removing all columns except "screen", "user_id", "week" and "time_seconds".
6. Group by "screen", "user_id" and "week" and add all the "time_seconds" values.
7. Group by "screen" and "user_id" and find the mean of all the "time_seconds".
8. Group by "screen" and find the mean of all the "time_seconds".
9. Save the screen-time_seconds pairs in a local relational database for faster access in future queries.
10. Expose data in an endpoint of the analytics backend.

Finally, for the presentation layer the information was presented in a PowerBI dashboard with a bar graph portraying screens vs average weekly user time.

# Architectural Design (AD)

## Class Diagram
### Domain Model
![imagen](https://github.com/user-attachments/assets/cd0ad806-e7d6-46a0-8379-eedd307751f4)


Here we can see the domain model with the principal concepts that were needed for the sprint. Here we got the main concept being a restaurant with it's name, a name to identify easily a location, an opening date, latitude, longitude, average rating and an image url. A restaurant has a schedule which consists of 7 days with a opening and closing hour. A restaurant has a set of categories which it belongs to and a user can like a set of categories. A user has an email, name and a profile picture url. A user has a set of liked restaurants. With this understanding of the context and the elements of it. The non relational document schema was made.

### Firebase Collections

![image](https://github.com/user-attachments/assets/a2fba862-4266-4499-be76-0b5a7c305cf6)

In this schema we used the same concepts from the domain model but used the NoSQL ability of having special data types such as lists and maps to portray the information that consisted of multiple or complex relations. This can be seen in the schedules, which is now a map with an entry for every day, consisting of a map with the starting hour and the closing hour. Additionally, in restaurants, their categories are now portrayed as an array of strings, this can also be seen in the user's liked categories. Finally, in users, their liked restaurants are a list of restaurant ids. 

## Components Diagram

### Kotlin
In the previous diagram we can see the different components developed in the Kotlin app, here they are portrayed at a low level showing the interactions among the 5 principal developed elements (views, view models, use cases, repositories and data sources). Each of these components (except for views), exposed methods to be used by the upper layers. Repositories contain reference to API or DAO to access data sources and provide the main functionalities for data access for use cases. Use cases handle and encapsulate business logic and actions repeated by multiple view models and have references to the repositories to modify data. View models are in charge of managing view logic and maintain the UI's state (information managed by the visual elements of the app), also, they call the use cases business logic and with it perform changes on the model, this is done through references to these classes and result on state updates. Finally, views bind themselves to view models through references to them and in an observer pattern-like way receive notifications of changes to update the views. Also, views use the view models’ methods to communicate user events to make changes on the application data (state and model). To manage all the references and dependencies, we used the Dagger Hilt library to manage dependency injection.

As it might be already obvious, the architectural pattern used is MVVM (Model, View, View Model) and we used the Google's "Modern App Architecture". Both the pattern and the architecture allowed to make the app scalable, which we noticed during development because, while including new features, previous elements were not affected, and the app grew quickly. With both, we were also able to define (at different scopes) boundaries and specific concerns for each part of the app which favored modularity. 

![image](https://github.com/user-attachments/assets/b9b4d35a-7c30-4284-a4e9-fe0b01ad9216)


The modern app architecture proposes 3 layers UI layer, Domain layer and Model layer, compatible with MVVM. The UI layer is in charge of displaying data to the user and responding to changes in the context (user, network and others). This layer contains 2 of the MVVM components, view which represents the visual elements and the user interface of the app and hears the view model for state changes. The view model which acts as the state holder which holds state, modifies it, shares it with the view and manages view logic. The next 2 layers would be equivalent to the MVVM’s model layer. The modern app architecture shows the domain layer which consists of invokable business logic classes which have methods that could be used in multiple view models and make the project's components more reusable. In this layer we find our model and classes called use cases, each use case is responsible of doing a single action/operation. The last layer it's the data layer which is where the app creates and modifies data. This layer is made up of repositories which connect with our data sources (firestore, location services, preferences and others).

In general, this architecture was used to separate concerns and facilitate development, debugging, modularity and modifiability which benefitted the work pace throughout the sprint. Additionally, this architecture benefits the unidirectional data flow pattern which can be seen in the shown diagrams, where data flows from data sources to the UI and events go in the opposite direction. Unidirectional data flow maintains data consistency and facilitates debugging. The architecture also helped with maintaining single sources of truth which defined owners of data, and these exposed inmutable data and methods to modify it which protected data and centralized the access. This was done principally with view models and data sources along with repositories where VMs were the owners of the state and data sources the owners of data.

[More Information and Source (Android Developers)](https://developer.android.com/topic/architecture)

### Flutter

## Deployment Diagram

## Patterns
### Kotlin
#### Facade

![image](https://github.com/user-attachments/assets/60aa9748-6319-4767-a316-4f06b39d3d16)

```
class GetUserObject( 
    private val usersRepository: UsersRepository, 
    private val authRepository: AuthRepository 
) {
    suspend operator fun invoke(): User {
        Log.d("DONITEST", "INVOKE GET USER OBJECT")
        val user = authRepository.getCurrentUser()
        Log.d("DONITEST", user?.email ?: "")
        val userObject =  usersRepository.getUser(user?.email ?: "")
        return userObject
    }
}
```


In the app we used the facade pattern to provide a class with a method that hided a operation that involved the combination of 2 repositories (each with multiple operations) to make a specific operation with specific repository methods. It is a facade because it avoided having 2 use the repositories independently, having to make 2 separated use cases to use in the view model, and consequently, having to manage these 2 use cases objects and the related operation in the view model. These previously mentioned process would have involved business logic in the view model which would have violated the proposed architecture. Also, it would have made the view model more coupled with the use cases and repositories. Now, with the facade pattern, only the necessary operation is shown. In this case, the GetUserObject use case would be the facade and the repositories the complex data subsystem classes. This favors the separation of concerns, modularity, debugging and maintainability.

[Source (Refactoring Guru)](https://refactoring.guru/design-patterns/facade)

#### Singleton

Here we create the unique instance (singleton) of `FirebaseFirestore`

    @Provides

    @Singleton

    fun provideFirestore(): FirebaseFirestore = Firebase.firestore

Also through dependency injection using Dagger Hilt we can use the same instance of the `FirebaseFirestore` in the different repositories:

    @Provides
    @Singleton
    fun provideRestaurantsRepository(db: FirebaseFirestore): RestaurantsRepository {
        return RestaurantsRepositoryImpl(db)
    }
   
    @Provides
    @Singleton
    fun provideUsersRepository(db: FirebaseFirestore): UsersRepository =
        UsersRepositoryImpl(db)
   
    @Provides
    @Singleton
    fun provideAuthRepository(firebaseAuth: FirebaseAuth, db: FirebaseFirestore): AuthRepository {
        return AuthRepositoryImpl(firebaseAuth, db)
    }


   In the project, the use of the Singleton pattern is justified to ensure that shared resources, such as the **FirebaseFirestore** instance and other Firebase services, remain consistent and efficient throughout the entire application. This is achieved through dependency injection using Dagger Hilt, where repositories depend on instances like **FirebaseFirestore** and **FirebaseAuth**. By declaring these dependencies as `@Singleton` in the **AppModule**, we ensure that the same instance of **FirebaseFirestore** is used across multiple repositories, such as **RestaurantsRepository**, **AuthRepository**, and **UsersRepository**, ensuring data access consistency and avoiding the unnecessary creation of multiple instances. This not only improves performance but also simplifies maintenance and guarantees a centralized and efficient management of shared resources across the application.


### Flutter

# Implemented features (IF)

# Ethics Video

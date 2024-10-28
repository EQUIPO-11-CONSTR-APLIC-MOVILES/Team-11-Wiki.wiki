<details close>
<summary>

# Contributions (Click to open)</summary>

## Daniel Escalante Perez
## Santiago Chamie Rey
* Implemented write review screen
* Implemented eventual connectivity strategies for Log In and Register Screen
## Luis Felipe Torres
## Samuel Goncalves
## Manuela Pacheco Malagón
## Diego Fernando Ortiz

</details>

# Implemented features

### Sprint 2

1. Use the phone's microphone to listen the users voice to fill the search field with their words when searching for restaurants in the search screen.

2. In the map screen, the map shows with a special icon the location of a restaurant that is within a radius of the user if it is new, if the user hasn't liked it yet and if any of the restaurant's categories is within the user's liked categories.

3. Depending on the location of the user and the established search radius, it will automatically adapt and show the restaurants near the user. 

4. Section in the home screen that recommends the user restaurants he/she might like and improve their experience through the highlighting of restaurants that match their registered likings in the app.

5. Login and register screen for the users to enter or create an account that stores their liked restaurants and authentication details.

6. Use the google maps code API and the google play map services to show the user the locations of restaurants near them, in addition to their surroundings and points of interests. 

7. Firebase database for persisting the user's, information, restaurant's information, analytics events and information needed for the functioning of the application. This service is used to track the users likes, liked categories, list the restaurants, filter them and find their location. 

8. Firebase storage to store image files for the images that belong to restaurants and the images that are assigned to represent the users.

9. List of currently opened restaurants that uses the phone's time and compares this value with the schedules of the restaurants. 

10. List of all restaurants.

11. Screen that allows the user to find restaurants using keywords, see the restaurants he recently searched for and erase their history.

12. List of liked restaurants by the user.

### Sprint 3

1. **Specialized restaurant screen that displays the restaurant's details**

2. **Review list for each restarant that shows a score and description left other users**

3. **The option to write a review for a restaurant, leaving a description and a star rating**

4. **A random restaurant screen, that displays the details of one of the restaurants in the database**

# Implemented Business Questions (BQ)

**Type 1: What is the number of Android downloads of our app in the last week? (CAMBIAR)**

**Type 2: What restaurant(s) have been the most liked or positively reviewed this week?**

**Type 2: What percentage of the restaurant's in an area has the user left a review in?**

**Type 3: How often does a user leave a review after using the "randomize restaurant" feature?**

**Type 4: What common qualities are shared by the restaurants most frequently added to users' favorites?**

**Type 5: In what area are the restaurants that are the most liked and positively reviewed?**

# Eventual connectivity strategies

## Kotlin
## Flutter

# Local storage strategy

## Kotlin
## Flutter

# Multi-threading/concurrency strategy

## Kotlin

## Flutter

The Flutter application uses Futures as its multithreading/concurrency strategy. Futures allow the app to continue its main process while another process happens simultaneously.

![imagen](https://github.com/user-attachments/assets/0915714d-1d0a-4ccc-a21b-02b11ae66e9f)

In the example above, we use the FutureBuilder to build the list of all restaurants. As these are fetched from Firebase and this process takes time, the use of Futures allows the page to load while the restaurants are being retrieved, displaying them as soon as they become available.

![imagen](https://github.com/user-attachments/assets/1f56c49e-16a1-4250-853e-8c213894e797)

The function for retrieving all restaurants returns a Future list of restaurants, which will be used to load the list.


# Caching strategy

## Kotlin
## Flutter

# Ethics Video
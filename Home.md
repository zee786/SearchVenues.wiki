# Description
An Android application based on MVP framework that can be used to search venues near the current location. The search is based on a keyword typed by the user.
The application uses Foursquare search API (https://developer.foursquare.com/start/search)  via REST. The found places displayed using a listview including the name, address and distance to a venue

# Prerequisities
A client id and a client secret is required (can be obtained from https://developer.foursquare.com)

# Model
All classes related to data can be found in 
"SearchVenues/tree/master/app/src/main/java/com/example/zee/searchvenues/model"

# View
All view related classes can be found in 
"SearchVenues/tree/master/app/src/main/java/com/example/zee/searchvenues/view"

# Presenter
All the presentation logic is available in presenter, the class can be found in 
"SearchVenues/tree/master/app/src/main/java/com/example/zee/searchvenues/Presenter"

# Utility 
Data transfer objects and parsers can be found in 
"SearchVenues/tree/master/app/src/main/java/com/example/zee/searchvenues/utility"
# Backend Test cases
Junit testing framework are used for backend testing
"SearchVenues/app/src/androidTest/java/com/example/zee/searchvenues/view/BackendTest.java"
# Frontend test cases
Espress test framework is used for frontend testing
"SearchVenues/app/src/androidTest/java/com/example/zee/searchvenues/view/MainActivityTest.java"


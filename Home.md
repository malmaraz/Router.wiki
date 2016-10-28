[Short Project Description](https://github.com/malmaraz/Router/wiki#short-project-description)  
[User Features](https://github.com/malmaraz/Router/wiki#user-features)  
[Technologies Used](https://github.com/malmaraz/Router/wiki#technologies-used)  
[System Overview](https://github.com/malmaraz/Router/wiki#system-overview)  
[Midpoint Milestone Goals](https://github.com/malmaraz/Router/wiki#midpoint-milestone-goals-1027)  
[Final Goals](https://github.com/malmaraz/Router/wiki#final-goals-121)  
[Flex](https://github.com/malmaraz/Router/wiki#flex)  


##SHORT PROJECT DESCRIPTION

Android App where users can record and share travel routes

##Supporting Documentation
[Link to Google Drive folder containing supporting documentation such as UML & Sequence diagrams](https://drive.google.com/drive/folders/0B2l2blC8hw-QdXBjSkF0T0ViNnM?usp=sharing)

##USER FEATURES

* User can record routes locally to their phone for later use
* User can send route info to other users
* Route info can be saved and navigated later with Google Navigation
* User can create account to view and share routes with other users
* User can add information for their profile (name, bio…)

##TECHNOLOGIES USED

* AWS  
&nbsp;&nbsp;&nbsp;&nbsp;This app will be hosted by Amazon web services. 
* Webservice  
&nbsp;&nbsp;&nbsp;&nbsp;The app will be using a Python Flask REST API that will be hosted on AWS.
* Database  
&nbsp;&nbsp;&nbsp;&nbsp;Data will be stored in a mySQL database also on AWS.


##SYSTEM OVERVIEW
![](https://lh5.googleusercontent.com/_n4M4evXm3x5QQjhZ50Ekfvs79pq7_ZCbv_Z4ewrwz76T5KNLzKa-ryi0neEsbfUcwRGwAjqWeN24BgpLMAsbLL1pmYAuSJfeorSFqvBQC1-Wz6bTxmxJkkxefiGBJf9fE0PHkZ7)

##MIDPOINT MILESTONE GOALS (10/27)

* Python Flask REST API is up and running on AWS server
* MySQL database schema finalized and communicating with Python Flask  
&nbsp;&nbsp;&nbsp;&nbsp;Endpoints to:    
&nbsp;&nbsp;&nbsp;&nbsp;- Create Account    
&nbsp;&nbsp;&nbsp;&nbsp;- Submit Route    
* Android user interaction fully functional
* UI may need more polishing up
* Local sqlite db may need to be finished
* Android should be communicating with Python Flask instance
* User should be able to create account and sign in / out
* User should be able to record and store route in local and remote db

##FINAL GOALS (12/1)

* A user can make a unique profile on the app
* The app can track the user’s geo location
* The app can save a user’s route
* A user can send the route to another user
* A user can view a route sent to them
* Users can rate routes

##Flex
If we run behind schedule we will make just a route tracking service without the social aspects.    
If we are running ahead of schedule then we will look into additional options for the social aspects of the app such as comments on routes as well as implementation on other mobile platforms, such as iOS.

## WireFrames
[Wireframe Mockups](https://imgur.com/a/GURLo)

## Integration Tests

###checLogin_Test.py

This test checks that the user credentials for logging in are correct.
Tests against our dbConnector

###createUser_Test.py

This test tests that our database and REST endpoint do not allow duplicates
It also tests that the userId is returned to the client after creation

###downloadRoute_Test.py

This test ensures that we get correct responses for when we are downloading a route
DB should return entirety of route info (id, route, startLat, startLon, userId, routeName)

###getNearMe_Test.py

This tests that a user is given the correct nearby routes when they query for routes near me
Tests against database and radius endpoint to ensure that we only get routes within a radius from user
Tests that it returns only routes within radius, and 0 if none

###uploadRoute_Test.py

This tests that when a user submits a route to the shared db, it remains and there is no duplicate

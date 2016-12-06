## Integration Tests
-- All of these test, are testing our API Endpoints.  
Most test can be found [here](https://github.com/malmaraz/Router/tree/master/router/src/test)

###checkLogin_Test.py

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

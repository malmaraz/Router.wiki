###AWS Elastic Beanstalk URL:
[Router](http://router-dev.us-west-2.elasticbeanstalk.com/)

###AWS RDS MySQL instance URL:
routerdb.comihjibyagr.us-west-2.rds.amazonaws.com:3306

## Endpoints
#### Link to endpoints within repo [link](https://github.com/malmaraz/Router/tree/master/router/src/rest/endpoints)

### _addFriend_
* Input: user_id, friend_id
* Output: Success / Failure upon creation of friend relationship

### _checkLogin_
* Input: username, password(hashed)
* Output:
  * If user credentials are incorrect --> Failure
  * If user credentials are correct --> User information (userid, username, bio, email, privacy)

### _createUser_
* Input: username, password(hashed), bio, email, privacy
* Output: Userid after creation of user [Taken from remote DB] 

### _downloadRoute_
* Input: routeId of route stored in db<br>
* Output: entire route info. Starting point, name, creator, path<br>

### _getFriendRequests_
* Input: userID of user stored in db
* Output: All friend requests sent to user, which consists of the other user's username and bio

### _getFriends_
* Input: userID of user stored in db
* Output: List of username and bio of all the user's friends

### _getNearMe_
* Input: User current lat, lon, distance radius<br>
* Output: List of nearby routes which start within user defined radius<br>

### _getRoutesShared_
* Input: userID of user stored in db
* Output: List of routes shared with the current user
 * Route is composed of (route_name, route, start_point_lat, start_point_lon)

### _processRequest_
* Input: 
* Output: 

### _processRequest_
* Input: 
* Output: 

processRequest
removeFriend.py	added appropriate logs to these endpoints	a day ago	63.64%
searchFriends.py	added appropriate logs to these endpoints	a day ago	63.16%
shareRoute.py	added appropriate logs to these endpoints	a day ago	52.00%
updateUser.py	added appropriate logs to these endpoints	a day ago	56.52%
uploadRoute.py

###uploadRoute:
Input: Starting point, name, creator, path<br>
Output: Remote db routeId<br>
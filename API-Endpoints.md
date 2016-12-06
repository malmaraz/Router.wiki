###AWS Elastic Beanstalk URL:
[Router](http://router-dev.us-west-2.elasticbeanstalk.com/)

###AWS RDS MySQL instance URL:
routerdb.comihjibyagr.us-west-2.rds.amazonaws.com:3306

## Endpoints
#### Link to endpoints within repo [link](https://github.com/malmaraz/Router/tree/master/router/src/rest/endpoints)  
#### Logs created by endpoints can be found on AWS instance
* Team members must logon to AWS console, and download the log zip file.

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
* Input: userId of user stored in db, friendId from the friend request received, response the user's acceptance or denial of friend request
* Output: Success if the request was successfully deleted from db

### _removeFriend_
* Input: userId of user stored in db, friendId of friend to be removed
* Output: Success / Failure if friend relationship was deleted

### _searchFriends_
* Input: username of friends to be searched for
* Output: List of users that match username

### _shareRoute_
* Input: senderID of user that is sending route, receiverID of friend to send route to, as well as route info (route, routeId, routeName, startLatitude, startLongitude)
* Output: Success / Failure if route was shared successfully

### _updateUser_
* Input: User's info to be updated (username, password, bio, privacy, userid, email)
* Output: Success / Failure if user info was update successfully

### _uploadRoute_
* Input: Starting point, name, creator, path<br>
* Output: Remote db routeId<br>
##Endpoints
###AWS Elastic Beanstalk URL:
[Router](http://router-dev.us-west-2.elasticbeanstalk.com/)

###AWS RDS MySQL instance URL:
routerdb.comihjibyagr.us-west-2.rds.amazonaws.com:3306

####ALL ENDPOINTS TAKE AND RECIEVE JSON
####Link to endpoints within repo [link](https://github.com/malmaraz/Router/tree/master/router/src/rest/endpoints)

###checkLogin
Input: username, password(hashed)<br>
Output: Success / Failure if user creds are correct<br>

###createUser
Input: username, bio, password(hashed), email<br>
Output: Userid taken from remote DB<br>

###downloadRoute
Input: routeId of route stored in db<br>
Output: entire route info. Starting point, name, creator, path<br>

###getNearMe
Input: User current lat, lon, distance radius<br>
Output: List of nearby routes which start within user defined radius<br>

###uploadRoute:
Input: Starting point, name, creator, path<br>
Output: Remote db routeId<br>
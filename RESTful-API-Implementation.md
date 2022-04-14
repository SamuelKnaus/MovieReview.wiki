# RESTful API Implementation

## List of Implemented Resources

|  Resource name       | Resource url | Resource description | Supported Methods    | Implemented |
|:-------------------: |:------------:|:--------------------:|:--------------------:|:-----------:|
|User Collection|`/api/users/`|Fetch all users that exist or create a new user|GET, POST|Yes|
|User Item|`/api/users/{user_id}/`|Fetch user, update or delete it|GET, PUT, DELETE|Yes|
|User Review Collection|`/api/users/{user_id}/reviews/`|Fetch user reviews from a user by ID|GET|Yes|
|Movie Collection|`/api/movies/`|Fetch all movies that exist (can be filtered by category) or create a new movie|GET, POST|Yes|
|Movie Item|`/api/movies/{movie_id}/`|Fetch movie, update or delete it|GET, PUT, DELETE|Yes|
|Movie Review Collection|`/api/movies/{movie_id}/reviews/`|Fetch all reviews for a movie by ID or create a new review for a movie|GET, POST|Yes|
|Movie Review Item|`/api/movies/{movie_id}/reviews/{review_id}/`|Fetch a review of a movie, update or delete it|GET, PUT, DELETE|Yes|
|Category Collection|`/api/categories/`|Fetch all categories that exist or create a new category|GET, POST|Yes|
|Category Item|`/api/categories/{category_id}/`|Fetch a category, update or delete it|GET, PUT, DELETE|Yes|
|User Login|`/api/login/`|Authenticates a user|POST|No|

## Basic Implementation
The API implementation can be found here: [https://github.com/SamuelKnaus/MovieReview/blob/master/backend/api.py](https://github.com/SamuelKnaus/MovieReview/blob/master/backend/api.py)  
Refer to the readme.md in the same folder to learn how it works.


### RESTful API Testing
The file for testing our API can be found here: [https://github.com/SamuelKnaus/MovieReview/blob/master/backend/tests/resource_test.py](https://github.com/SamuelKnaus/MovieReview/blob/master/backend/tests/resource_test.py)  
Refer to the readme.md in the same folder to learn how it works.

## REST Conformance
* **Addressability**: The endpoints represent the exact structure of the data relations. Every item is represented via one endpoint and so are also the collections/lists of all item objects. For instance one specific movie can be accessed via the url `/api/movies/{movie_id}`.
* **Uniform interface**: To access our API functionality you do not need to know any language specific details. Everything is done via the uniform http protocol. This means that data objects are not exchange in Python objects but abstracted via the JSON format. Instead of using language specific functionalities or interfaces like RPC calls, http methods (GET, PUT, POST, DELETE) are used. For instance, when adding a new category, you don't call the database function directly but just send a request to the corresponding POST endpoint: `POST /api/categories/`. When you want to update an existing category on the other hand, you make a PUT call to the endpoint `PUT /api/categories/{category_id}` which contains the updated object as body. In our API we decided to use PUT endpoints only for updating and not for creating new objects. So if a PUT endpoint is called with an unknown ID, a 404 http error is returned. This uniform http interface makes sure an API user does not need to have specific API information but can just relate to the specification of http methods in general to know how the endpoints behave.
* **Statelessness**: Our backend does not hold any state. Instead, everything is extracted to a database. Therefore, we do not need any sessions and every request is handled in the same way, regardless of its origin. The only use case where we would have the need to have some stateful information would be user authentication. This will be handled later via authentication tokens, though. Therefore the API will remain stateless.

## Extras
### URL Converters
We use URL converters for every paramter that is used. They all work in the same way. Object IDs (primary keys) are translated to actual Python objects via looking them up in the database. We decided to use the converter mechanism to keep the actual endpoint methods smaller and therefore more readable. There is one trade-off we have to mention. Usually PUT methods create new database objects in case they do not exist yet. In our case it return a 404 error instead. We are going to describe the parameters in more detail now:
* **CategoryConverter**: This converter is used for the endpoint `/api/categories/{category_id}`. It simply looks up the category with the passed ID in the database. If no such category is found the endpoint returns the http error 404.
* **MovieConverter**: This converter is used for the endpoint `/api/movies/{movie_id}`. It simply looks up the movie with the passed ID in the database. If no such movie is found the endpoint returns the http error 404.
* **ReviewConverter**: This converter is used for the endpoint `/api/movies/{movie_id}/reviews/{review_id}`. The movie is handled via the previously described MovieConverter. The actual ReviewConverter simply looks up the review with the passed ID in the database and then filters it by the given movie ID. If no such review for the given movie is found the endpoint returns the http error 404.
* **UserConverter**: This converter is used for the endpoint `/api/users/{user_id}`. It simply looks up the user with the passed ID in the database. If no such user is found the endpoint returns the http error 404.

### Schema Validation
Most of the schema validation data types is pretty obvious since they match the Python data types. We will go into detail about all special restrictions of the schema in the following section. NOTE: The IDs of the data objects (primary keys) are never included in the JSON schema validation since they are always automatically created by the database and cannot be changed.
* **Movie length**: This is an integer with the minimum value of 1. Obviously a movie cannot be shorter than 1 second. It describes the length of a movie in seconds.
* **Movie release date**: This is a string with the format date (YYYY-MM-DD). By defining this format we do not need to check the date format programatically by ourselves.
* **Review rating**: This is an integer between 1 and 5. We chose this range because our reviews are supposed to have a rating between 1 and 5 stars.
* **Review date**: This is a string with the format date-time (ISO-8601). By defining this format we do not need to check the date format programatically.
* **Email address**: This is a string with the format email. By defining this format we do not need to check the email format programatically.
* **Password**: This is a string of the minimum length 6 to enforce a certain security level.
* **Role**: String out of 2 predefined values to match our defined enum. The accepted values are `ADMIN` and `BASIC_USER`.

### Caching
Our API uses SimpleCaching which means that the responses of get endpoints are cached non-persistently. Since we have a rather small API with only very few logic (which therefore take only a few milliseconds) in the get endpoints (basically only database queries) this simple mechanism is sufficient. Since this caching mechanism means that everything is stored in the servers runtime memory we have a rather short caching time of only one hour to prevent memory overflows. This time is longer than the expected time span a user spends using our application. In the following we explain for every GET endpoint why we decided to use caching or not. In this context, caching means that the entire response for the exact url including the url parameters is cached.:
* `/api/categories`: All requests are cached. The cache gets invalidated when a new category is created or an existing one is edited or deleted.
* `/api/categories/{category_id}`: All requests are cached. The cache gets invalidated when the referred category object is edited or deleted.
* `/api/movies`: All requests are cached. The cache gets invalidated when a new movie is created or an existing one is edited or deleted.
* `/api/movies/{movie_id}`: All requests are cached. The cache gets invalidated when the referred movie object is edited or deleted.
* `/api/users/{user_id}/reviews`: All requests are cached. The cache gets invalidated when this specific user creates a new review or an existing one (again only from this user) is edited or deleted.
* `/api/movies/{movie_id}/reviews`: All requests are cached. The cache gets invalidated when a new review for this specific movie is created or an existing one (again only for this movie) is edited or deleted.
* `/api/movies/{movie_id}/reviews/{review_id}`: All requests are cached. The cache gets invalidated when the referred review object is edited or deleted.
* `/api/users/*`: No requests are cached. The reason is, that all user requests are forwarded to the third component. Therefore we never know if user objects were created/edited/deleted by direct API calls to the Identity Provider. Therefore, any form of caching would bring the risk of having outdated information.
* `/api/current-user`: No requests are cached. This endpoints only returns the user object which is obtained by validating the authentication token. Since this validation cannot be cached (if so we would have a potential security issue) and the endpoint does not contain any other logic we would not benefit from caching.

### Authentication
The authentication logic of our application is mainly handled by our third component which acts as Identity Provider (IP). Therefore all the user logic is maintained in a separate database maintained by the IP. To authenticate, a client uses the login functionality of the third component to retrieve a personal JWT token. This token can then be used as API key for our backend by sending it as Authorization header in a request. In order to validate the token, our API makes another call to the IP which returns the User object or and HTTP error (401) in case of invalid tokens. This security scheme is based on the widely used OpenId-Connect approach (in a more simple form of course). Tokens are valid for only one hour, after that one needs to login again. The token generation requires the knowledge of a server secret which is only known by the Identity Provider. That way, it is guaranteed that the IP is the only instance which can generate valid tokens. This whole authentication scheme is explained in the following diagram:

![Security Schema Diagram](https://github.com/SamuelKnaus/MovieReview/blob/master/uploads/wiki/SecurityScheme.png)

In order actually enable authentication for endpoints in our API, we added a python decorator that checks the validity of tokens (by using the IP) and also checks if the required user role is given. In case of failures it returns either a 401 or a 403 HTTP error.

The following section describes the authentication and authorization requirements for each endpoint:
* `/api/categories`: The GET endpoints doesn't require any kind of authentication because this is public information. The POST endpoint on the other hand requires the user to be an administrator, since the maintenance of categories is the right of admins only.
* `/api/categories/{category_id}`: The GET endpoints doesn't require any kind of authentication because this is public information. The PUT and DELETE endpoint on the other hand require the user to be an administrator, since the maintenance of categories is the right of admins only.
* `/api/movies`: The GET endpoints doesn't require any kind of authentication because this is public information. The POST endpoint on the other hand requires the user to be an administrator, since the maintenance of movies is the right of admins only.
* `/api/movies/{movie_id}`: The GET endpoints doesn't require any kind of authentication because this is public information. The PUT and DELETE endpoint on the other hand require the user to be an administrator, since the maintenance of movies is the right of admins only.
* `/api/users`: The GET endpoints requires the user to be an administrator because the user list is sensitive information. The POST endpoint on the other hand doesn't require any kind of authentication, since anybody should be able to sign-up for the application.
* `/api/users/{username}`: All endpoints require the user to be an administrator or to be the user with the given username, since no non-admin should be able to edit other users account.
* `/api/current-user`: This GET endpoint requires the user to be logged in, otherwise there would be no information to be returned.
* `/api/users/{user_id}/reviews`: This GET endpoints doesn't require any kind of authentication. While on the first sight it seems to make sense to restrict this endpoint, it doesn't because this kind of information is publicly available anyway by using the endpoint `GET /api/movies/{movie_id}/reviews`. Restricting this endpoint would not add any more security.
* `/api/movies/{movie_id}/reviews`: The GET endpoints doesn't require any kind of authentication because this is public information. The POST endpoint on the other hand requires the user to be logged in. It also throws an error if a non-admin user tries to add a review in the name of another user.
* `/api/movies/{movie_id}/reviews/{review_id}`: The GET endpoints doesn't require any kind of authentication because this is public information. The PUT and DELETE endpoints on the other hand require the user to be the original author of the review or an admin user. That way we prevent non-admin users from maintaining other users reviews. 

## Resources allocation
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
|API implementation + revision before handing in|Jonah Siedler|16 hours| 
|API implementation + revision before handing in|Samuel Knaus|15.5 hours| 
|API documentation| Marius Diamant|12 hours| 
|API testing|Jawad Akhtar|12.5 hours| 



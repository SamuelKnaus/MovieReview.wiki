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
* **Uniform interface**: To access our API functionality you do not need to know any language specific details. Everything is done via the uniform http protocol. This means that data objects are not exchange in action Python objects but abstracted via the JSON format. Instead of using language specific functionalities or interfaces like RPC calls, http methods (GET, PUT, POST, DELETE) are used. When adding a new category, you don't call the database funcion directly but just send a request to the curresponding POST endpoint: `POST /api/categories/`.
* **Statelessness**: Our backend does not hold any state. Instead, everything is extracted to a database. Therefore, we do not need any sessions and every request is handled in the same way, regardless of its origin. The only use case where we would have the need to have some stateful information would be user authentication. This will be handled later via authentication tokens, though. Therefore the API will remain stateless.

## Extras
No extra feature were implemented (third component will be used for user authentication).

### URL Converters
We use URL converters for every paramter that is used. They all work in the same way. Object IDs (primary keys) are translated to actual Python objects via looking them up in the database. We decided to use the converter mechanism to keep the actual endpoint methods smaller and therefore more readable. There is one trade-off we have to mention. Usually PUT methods create new database objects in case they do not exist yet. In our case it return a 404 error instead. We are going to describe the parameters in more detail now:
* **CategoryConverter**: This converter is used for the endpoint `/api/categories/{category_id}`. It simply looks up the category with the passed ID in the database. If no such category is found the endpoint returns the http error 404.
* **MovieConverter**: This converter is used for the endpoint `/api/movies/{movie_id}`. It simply looks up the movie with the passed ID in the database. If no such movie is found the endpoint returns the http error 404.
* **ReviewConverter**: This converter is used for the endpoint `/api/movies/{movie_id}/reviews/{review_id}`. The movie is handled via the previously described MovieConverter. The actual ReviewConverter simply looks up the review with the passed ID in the database and then filters it by the given movie ID. If no such review for the given movie is found the endpoint returns the http error 404.
* **UserConverter**: This converter is used for the endpoint `/api/users/{user_id}`. It simply looks up the user with the passed ID in the database. If no such user is found the endpoint returns the http error 404.

### Schema Validation

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Fill this section if you used JSON schema validation</strong>
</summary>
<bloquote>
Write a short description of your JSON schemas, including key decision making for choosing how to validate each field. 
</bloquote>
</details>

---

:pencil2: *Write your text here*

---

### Caching
For the size of our API we do not see the need or benefits of server side caching due to the low volume of requests. In fact, we always want to feed to most up-to-date requests and data to our clients.

### Authentication
The authentication logic will be handles by our third component. For this reason we did not implement it just yet. Our plan is to do the validation in the third component, which then uses API requests to fetch the login data for comparison and create new users.

## Resources allocation
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
|API implementation + revision before handing in|Jonah Siedler|| 
|API implementation + revision before handing in|Samuel Knaus|| 
|API documentation| Marius Diamant|12 hours| 
|API testing|Jawad Thakkar|12.5 hours| 



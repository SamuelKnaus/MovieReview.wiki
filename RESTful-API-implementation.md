# RESTful API implementation

## List of implemented resources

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

## Basic implementation
The API implementation can be found here: [https://github.com/SamuelKnaus/MovieReview/blob/master/backend/api.py](https://github.com/SamuelKnaus/MovieReview/blob/master/backend/api.py). Refer to the readme.md in the same folder to learn how it works.


### RESTful API testing
The file for testing our API can be found here: Refer to the readme.md in the same folder to learn how it works.

## REST conformance

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Explain briefly how your API meets REST principles. Focus specially in these three principles: <strong>Addressability, Uniform interface, and Statelessness</strong>. Provide examples (e.g. how does each HTTP method work in your API). Note that Connectedness will be addressed in Deadline 4.
</bloquote>

</details>

---

:pencil2: *Write your text here*

---

## Extras

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Details on extra features</strong>
</summary>
<bloquote>
This section lists the additional features that will be graded as part of the API but are not required. In addition to implementing the feature you are also asked to write a short description for each.
</bloquote>

</details>

### URL Converters

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Fill this section if you used URL converters</strong>
</summary>
<bloquote>
Write a short rationale of how URL converters are used, including your thoughts on the possible trade-offs. Go through all URL parameters in your API and describe whether they use a converter, what property is used for converting, or why it's not using a converter.
</bloquote>
</details>

---

:pencil2: *Write your text here*

---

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



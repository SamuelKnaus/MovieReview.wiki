# RESTful API documentation

## Resource relations
### Custom relations
The custom relations are defined in the namespace moviereviewmeta. The definitions can also be found in the application itself via the link `/moviereviewmeta/link-relations/`. In the following is a list of all custom keys. Every other key can be found [here](https://www.iana.org/assignments/link-relations/link-relations.xhtml).
* **login**: Refers to the external login resource provided by the authentication provider.
* **current-user**: Refers to the resource that can be used to retrieve information about the currently logged-in user
* **add-user**: Refers to a resource which can be used to create a new user
* **users-all**: Refers to the list of all existing users
* **add-movie**: Refers to a resource which can be used to create a new movie
* **movies-all**: Refers to the list of all existing movies
* **add-category**: Refers to a resource which can be used to create a new category
* **categories-all**: Refers to the list of all existing categories
* **add-review**: Refers to a resource which can be used to create a new review
* **reviews-for-movie**: Refers to the list of all reviews written by a specific user
* **reviews-of-user**: Refers to the list of all existing users written for a specific movie
* **delete**: Refers to a resource that can be used to delete the link's context

![API Map](https://github.com/SamuelKnaus/MovieReview/blob/master/uploads/wiki/APIMap.png)

*Figure 1: Movie Review API Map*

## API design
The API is documented using Swagger, which implements the OpenAPI Specification. The file can be found [here](https://github.com/SamuelKnaus/MovieReview/blob/master/backend/static/api_documentation.yml).

## Hypermedia Implementation
We decided to use Mason for our hypermedia implementation, simply because we wanted to stick to the format introduced in the exercises. That way we have good examples and support in case of questions. In the following, I explain the reason for custom link relations:
* **\*-all/reviews-of-user/reviews-for-movie**: All link-relations that are related to get collection endpoints are bound to a certain database model (user/movie/category/review). Since those models are obviously not defined in any standard we also need to add custom link relations.
* **add-***: The same reason applies as for the link relations above. We need to include the information what kind of resource is created, therefore we need custom keys.
* **delete**: There simply is no 'delete' link relation in the standard. So there is no other way than defining it ourselves.
* **login**: The login link relation refers to a different server - namely the authentication provider. Since this is rather uncommon we need to have a custom relation to explain this .
* **current-user**: There is no existing link relation for something like a current user object. Since this also refers to our self-defined user object, we need to create a custom link relation for it.

Our hypermedia implementation guarantees Connectedness in the sense that every endpoint can be reached by following the controls of the view function. In the same way, there are always links to the resource above. This can simply be checked by following the arrows in our API Map. For example if you want to reach the MovieReviewItem you can find it via the following path:  
View function `movies-all->` MovieCollection `item->` MovieItem `reviews-of-movie->` MovieReviewCollection `item->` MovieReviewItem.

## Resources allocation
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
|Hypermedia implementation|Jonah Siedler|16 hours| 
|Implementation/documentation/reviewing|Samuel Knaus|12 hours| 
|Hypermedia documentation|Marius Diamant|8 hours| 
|Making & editing API Map|Jawad Akhtar|8 hours| 

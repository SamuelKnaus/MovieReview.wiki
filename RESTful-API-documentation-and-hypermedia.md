# Important information for Deadline 4


:bangbang:&nbsp;&nbsp;**This chapter should be completed by Deadline 4** *(see course information at [Lovelace](http://lovelace.oulu.fi))*

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>
In this chapter, the students&nbsp;<strong>must document their RESTful API. The minimum requirements are summarized in the&nbsp;<a href="">Minimum Requirements</a>&nbsp;section of the Project Work Assignment. Note that if you do not meet Minimum Requirements this section wont be evaluated.</strong>

<h3>SECTION GOALS: </h3>
<ul>
<li>Understand connectedness and/or hypermedia</li>
<li>Write API documentation</li>
</ul>

<p>
	You have two options:
		<ol>
			<li>Implement the API using a non-hypermedia format (RESTful CRUD). In this case, it is mandatory that all your resources are connected. <strong>You cannot get full points in this section if you do not design your API using an hypermedia format</strong></li>
			<li>Using an hypermedia format. Lots of examples provided in Exercise 3. You can get full points. In this case you need to clearly include in the documentation a profile with link relations and semantic descriptors.</li>
		</ol>

</p>

</details>

---
<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 15 points)</strong>
</summary>

<bloquote>
You can get a maximum of 15 points after completing this section. More detailed evaluation is provided in the evaluation sheet in Lovelace.
</bloquote>

</details>

---

# RESTful API documentation

## Resource relations
### Custom relations
The custom relations are defined in the namespace moviereviewmeta. The definitions can also be found in the application itself via the link `/moviereviewmeta/link-relations/`. In the following is a list of all custom keys. Every other key can be found [here](https://www.iana.org/assignments/link-relations/link-relations.xhtml).
* add-review: Refers to a resource which can be used to create a new user
* users-all: Refers to the list of all existing users
* add-review: Refers to a resource which can be used to create a new movie
* movie-all: Refers to the list of all existing movies
* add-review: Refers to a resource which can be used to create a new category
* categories-all: Refers to the list of all existing categories
* add-review: Refers to a resource which can be used to create a new review
* reviews-for-movie: Refers to the list of all reviews written by a specific user
* reviews-of-user: Refers to the list of all existing users written for a specific movie
* delete: Refers to a resource that can be used to delete the link's context

![API Map](https://github.com/SamuelKnaus/MovieReview/blob/master/uploads/wiki/APIMap.png)

*Figure 1: Movie Review API Map*

## API design
The API is documented using Swagger, which implements the OpenAPI Specification. The file can be found [here](https://github.com/SamuelKnaus/MovieReview/blob/master/api_documentation.yml).

## Hypermedia Implementation
We decided to use Mason for our hypermedia implementation, simply because we wanted to stick to the format introduced in the exercises. That way we have good examples and support in case of questions. In the following, I explain the reason for custom link relations:
* all-*/reviews-of-user/reviews_for-movie: All link-relations that are related to get collection endpoints are bound to a certain database model (user/movie/category/review). Since those models are obviously not defined in any standard we also need to add custom link relations.
* add-*: The same reason applies as for the link relations above. We need to include the information what kind of resource is created, therefore we need custom keys.
* delete: There simply is no 'delete' link relation in the standard. SO there is no other way than defining it ourselves.
Our hypermedia implementation guarantees Connectedness in the sense that every endpoint can be reached by following the controls of the view function. This can simply be checked by following the arrows in our API Map. For example if you want to reach the MovieReviewItem you can find it via the following path:

View function `movie-all->` MovieCollection `item->` MovieItem `reviews-of-movie->` MovieReviewCollection `item->` MovieReviewItem

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Fill this section if your API uses hypermedia</strong>
</summary>

<bloquote>
Declare your chosen mediatype, and provide your reasoning for choosing that mediatype. For each custom link relation defined in your API's namespace, explain why it was needed (i.e. why there wasn't a suitable relation in the IANA standard). Explain how Connectedness is achieved in your API.
</bloquote>
</details>

---

:pencil2: <strong>Write your description here</strong>


---

## Resources allocation
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
|Hypermedia implementation|Jonah Siedler|16 hours| 
|Implementation/documentation/reviewing|Samuel Knaus|12 hours| 
|Hypermedia documentation|Marius Diamant|8 hours| 
|Meeting, making & editing|Jawad Akhtar|7 hours| 

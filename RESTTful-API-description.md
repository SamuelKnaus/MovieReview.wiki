# Important information for Deadline 1


:bangbang:&nbsp;&nbsp;**This chapter should be completed by Deadline 1** *(see course information at [Lovelace](http://lovelace.oulu.fi/ohjelmoitava-web/ohjelmoitava-web/))*

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>
This chapter must provide a good overview of the Web API that your group is going to develop during the course, and some insight into the (imaginary) microservice architecture it will be a part of. You should not focus in implementation aspects such as database structure,  interfaces or the request/responses formats. We recommend that you look into existing APIs (see Related work below) before writing the description for your own API.

<h3>Chapter GOALS:</h3>
<ol>
<li>Understand what is an API</li>
<li>Describe the project topic API</li>
<li>Describe how the API would be used as part of a larger architecture</li>
</ol>
</bloquote>

</details>

---

<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 5 points)</strong>
</summary>

<bloquote>
You can get a maximum of 5 points after completing this Chapter. More detailed evaluation is provided in the evaluation sheet in Lovelace.
</bloquote>

</details>

---

# RESTful API description
## Overview
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>

Describe the API you are going to implement. Also describe the larger imaginary architecture that would exist around that API - while you do not need to implement these other components, they will be helpful in imagining context for your API. Your API will be a component that stores, and offers an interface to, some important data in the larger ecosystem. Think about a larger system, and then take out one key piece to examine - this will be your API.

Describe the API briefly and comment what is the main functionality that it exposes. Focus in the API not in any specific application that is using this API. Take into account that in the end, a WEB API is an encapsulated functionality as well as the interface to access that functionality. Remember that your API is just one part of a larger machine. It does not need to do everything. There will be other components in the system to do those things. This course focuses on creating a small API in detail - thinking too big from the start will drown you in work later. 

A really short version of an overview for the RESTful Web API could be: 

<em>“The discussion forum Web API offers different functionalities to structure non-real-time conversations among the people of a group about topics they are interested in certain topic. Messages are grouped in Threads, that at the same time are grouped in Topics. The messages are accessible to anyone, but posts can only be created by providing credentials of a registered user [...] This API could exist as part of an online learning environment system where it is responsible for offering discussion forum features that can be included in other components of the learning environment. For example, a programming task (managed by a different component) can include its own discussion board managed by the discussion forum API[...]“</em>

</bloquote>

</details>

---

:pencil2: The Movie Review API works as the key point for the movie review application. It contains a list of movies. Each movie has reviews that were written by users. The users are empowered to write reviews for any movie they like as long as it is listed in the system. In addition to that, users can request a movie to be added to the list if they cannot find it. They can also edit their own reviews in case there is a mistake or delete the ones they don't like. All these operations are carried out by the API.

While reading reviews can be done by accessing the service via the URL, you have to create an account to write reviews. Each user profile contains information like username or statistics about reviews. A user can change his display name, email-address and password. While the API handles the user data, we use a seperate microservice for the authentication logic. Requests and reviews can be moderated by admins. Movie requests can either be accepted or declined by an admin. If there are reviews that violate the terms of service, admins can remove the review.

The API also allows users to sort movies by name and to search for them. The average rating and the number of existing reviews can be requested. A movie has information on the title of the movie, its length, release date, and category. Also, each review is connected with a certain movie and has data about the author, rating, and comment. The reviews can be sorted.

Now we will briefly describe the big picture. The API can be embedded into many microservices. It enables our users to access the described artifacts via our webclient. Also, it feeds the user management component to enable user matching and authentication. More services could be realized using the API.


---


## Main concepts and relations
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
<strong>Define</strong> the <strong>main concepts</strong> and describe the <strong>relations</strong> among them textually. Roughly, a concept is a real-world entity that is expected to be of interest to users or other services. This section will be a guideline for choosing your resources to implement in Deadline 3. Students should remember that some of the concepts might not be a resource by themselves, but just a part of it (resource property). In this section, students should not describe the RESTful resources, but identify which are the main ideas of the API. Do not forget to include the relations among the concepts.

A description of the main concepts for the Forum API could be: 

<em>"The API permits users send messages. The forum contains a list of categories and a list of users. Each category specifies a name, a description and a thread. A thread is [...]The forum may contain 0 or more categories… Each category may have 0 or more threads… Users can write and read messages to a forum thread. A user has a profile, basic information, activity information (stores, for instance, all the messages sent by a user, the messages marked as favorites). [...]The user history contains information of the last 30 messages sent by the user.[…]"</em>

Include a diagram which shows the relations among concepts.

This section is important because it outlines the concepts that you will later implement. In particular, the diagram defined here will follow you throughout the project report and you will be adding more details to it. 


</bloquote>

</details>

---

:pencil2: *Write your text here and draw the diagram*

---

## API uses
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Describe at least two clients or services that could use your Web API. You must explain here what is the functionality provided by the client/service, and how it uses the Web API to implement this functionality. 
</bloquote>

</details>

---

:pencil2: Our API provides various statistics about the popularity of movies in the form of hard facts (a numerical scale) as well as some textual feedback. Accordingly, it can be used by any client that is able to process that kind of information. The following section gives two examples how such clients could look like:

**Example 1**: Cinemas/Movie theaters could use the information given by our API to select what movies to show as they often select very popular older movies to show again. So what their client would do is to request a list of movies sorted by the given rating and then choose a certain number of the top ranked films, e.g. the top 10. It could also apply some other criteria, such as the genre, the release date or its director. This selection - returned by our API - is then displayed and the user gets to make his final choice. Of course, it could also be useful to remember these choices to avoid selecting the same movie multiple times.  However, this is a client-only functionality. Our API does not provide the functionality to exclude movies from the returned list, but only the option to restrict the number of returned films. A similar client could be used in multiple other scenarios, such as for private movie nights - basically in any scenario where one has to come up with a movie to watch.

**Example 2**: Another, not so obvious, example for a client would be the training of a neural network. A common use case for this technology is the interpretation of written text and its conversion into numerical facts. One crucial criterion that determines the quality of a neural net is the training data it is based on, especially its size. Our API naturally provides very good data. It contains a written comment about what a user liked or disliked about the movie as well as a numerical score (1 to 5 stars). A client could therefore use our API by simply requesting all the movies in the database along with their ratings, and then converting the data into the specified format needed to train the network. Since the data scheme returned by our API does not change this can be done automatically. It could also filter out any comments that are too short, since they are probably not meaningful enough. The finished network can then be used, for example, to search other forums or chat rooms for comments about a particular movie and output a popularity rating.

These two examples give an idea of how our API could be used by a client. Of course, this is only a very limited list, because there are so many other scenarios where it could be useful as well. However, it is sufficient to show how useful it can be.



## Related work
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Find at least one API that resembles the functionality provided by yours. Explain in detail the functionality provided by the API. Classify the API according to its type (RPC, CRUD REST, pure REST, hypermedia driven ...) justifying your selection. Provide at least one example client that uses this API.

The purpose of this task is to get more familiar with what an API is. This will be helpful in describing your own API. Therefore, it is recommended to do this section after you have decided the topic of your project but before writing your API description.
</bloquote>

</details>

---



:pencil2: We are providing the functionalities of adding/removing/editing reviews along with adding/deleting movies to users. The users can make their accounts and can also be deleted, which is moderated by admins. Our API is a simple review and commenting on different genres of movies, there are various other APIs that give much more functionalities apart from these.

**Example 1**: Rotten Tomatoes is a website containing information about movies: information, news, reviews and ratings, pictures, etc. The Rotten Tomatoes API provides access to Rotten Tomatoes' ratings and reviews, allowing approved companies and individuals to enrich their applications and widgets with Rotten Tomatoes data. By implementing the Rotten Tomatoes API, users can access critic score and audience scores for movies and TV shows as well as critic reviews. The supported request formats are JSON, URI Query String/CRUD, XML and response formats are JSON & XML. It implements the REST principles. In order to access the API, developers have to obtain an API key from Rotten Tomatoes. Recently, they have made the API token proprietary and requires you to pay a fee yearly to access all the critics review data.

![Rotten Tomatoes webpage](https://github.com/SamuelKnaus/MovieReview/blob/master/uploads/wiki/RottenTomatoes.png) 

*Figure 1: Rotten Tomatoes Critic reviews of the Movie ‘See for Me’. (Client: Firefox Browser)*

**Example 2**: The New York Times Movie Review API gives users access to movie reviews by the New York Times critics. The API gives access to over 22,000 New York Times movie reviews from today back to 1924. Using the Movie Reviews API you can query reviews and get data such as byline, critics pick, date updated, mpaa rating, title, headline, opening date, article link, and multimedia.

Examples to access using the API:
* Get movie reviews that are critics' picks: `/reviews/picks.json`
* Get movie reviews with "lebowski" in the title: `/reviews/search.json?query=lebowski`
* Get movie reviews with "big" in the title that were published in the U.S. between 1980 and 1990: `/reviews/search.json?query=big&opening-date=1980-01-01:1990-01-01`
* Get all movie reviews by A. O. Scott: `/critics/A.%20O.%20Scott.json`
* Get movie critic names: `/critics/all.json`

![NY Times example movie review](https://github.com/SamuelKnaus/MovieReview/blob/master/uploads/wiki/NYTimesMovieReview.png) 

*Figure 2: Review of ‘The Ice Age Adventures of Buck Wild’. (Client: Firefox Browser)*

This API implements REST principles. Supported request formats are URI Query String/CRUD. Supported response formats are JSON and XML. It makes us of the hypermedia concept. We tried out the NYT API to know more about the hypermedia concept used. This is the result when we input the query “conjuring” in the movie's name and API call retrieves a list of review articles. This list includes the author's name, publication date, updating time, links to the review article, and also multimedia images. These links make the clients interact seamlessly to navigate instead of making the URIs on their own.

![NYT Movie Review example API call](https://github.com/SamuelKnaus/MovieReview/blob/master/uploads/wiki/NYTimesPostmanRequest.png) 

*Figure 3: Example API call for movie “Conjuring” on NYT Movie Review. (Client: Postman)*





---


## Resources allocation
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
|Write Overview + Alignment/Upload of the group work|Samuel Knaus|4| 
|||| 
|Write API uses + Alignment/Upload of the group work|Jonah Siedler|4| 
|Write Related Work|Jawad Akhtar|4|
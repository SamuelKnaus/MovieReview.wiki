# Analysis and Reflection

## Future Work
The project already fulfills most of the ideas we could come up with which is why it does not really need any further work. Nevertheless, we have some ideas how it could be improved a bit more:
* A movie could be associated with an image. The movie detail view right now looks rather boring. An image would pimp it up a lot. This could be implemented by having another file server which stores the images. The corresponding links can then be added as new attribute to the movie database model.
* Add movie and category management to the client. That way admins could use the movie and category POST, PUT and DELETE API endpoints to actually maintain those elements. One could also implement a voting system to let users wish for new movies.
* Make the links human readable. Instead if using the id for the movie, category and review links one could use for example the title as key. That way the links would be more understandable for humans than only numbers as id. Of course this requires the keys to be unique in the database.
* The caching strategy is always a thing that can be improved more and more. In our implementation, all the endpoints have the same caching duration. One would need to figure out appropriate caching times for all endpoints and set them individually.
* The JWT token could be validated by using asynchronous encryption schemes. Right now, the Identity Provider is the single source of truth, which means that only it can generate and validate tokens. This is achieved by using a synchronous encryption schema with one server secret. However, by using asynchronous schemes like RSA the backend would not need the IP to validate tokens anymore but could simply do it itself by using the public key of the IP. That way the functionality of API requests that require authorization would not rely on a running IP anymore. The availability would therefore be increased.

## Lessons learnt

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Discuss in this section the things that you would have done differently if you started the project after this course ends.

</bloquote>

</details>

---

---
<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Evaluation criteria(max 1.0 points)</strong>
</summary>

<bloquote>
<ul>
	<li>A short reflective description of what was learned while working on the project <strong>1.0</strong></li>
</ul>
</bloquote>

</details>

---



As a beginner in web technology, I would say that I learned a lot from this course. I wouldn't have opted REST API in my projects, if I wouldn't have taken this course. I learned about core technologies and methods like Flask, Swagger, Postman, App testing, API Maps and Documentations, authorization technologies and pylint. I would say this was a roller coaster of a complete learning experience. - Jawad

The project went as expected so there is not really something we would change. The only thing we might have liked to change would be the programming language for the backend. Of course Python is the most straight forward and a very widely used approach but if we could have chosen freely we would have went with an object-oriented languages like Java or Kotlin and Spring Boot as framework. This is only a personal preference though. We totally understand that is is easier if everybody uses the same language, since otherwise you cannot really guarantee a good support. Furthermore, the things we learned were all framework specific. Since we both already had a basic knowledge of web programming, for us it was more about learning the way Flask implements those patterns. - Jonah and Samuel

I was a bit familiar with the basics of web development technologies such as HTML, CSS, and Javascript but not much with REST API methods so I did learn quite a lot about this subject during this course, especially about how to use Python libraries and other technologies like Swagger and Postman to document and test a web application in depth. Moreover, I think the content I learned during this project will surely be useful in my future works so I am very thankful for that. - Marius

## Comments about the project

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Comment where you encountered the main difficulties while doing your project work. Discuss about the easiest/most difficult parts of the project. Provide convincing statements.
</bloquote>

</details>

---

---
<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Evaluation criteria(max 1.0 points)</strong>
</summary>

<bloquote>
<ul>
	<li>A short reflective description of the easiest/most difficult parts of the projects <strong>1.0</strong></li>
</ul>
</bloquote>

</details>

---



I would say the most difficult part would be compiling the complete API hypermedia implementation. Though we were able to make a working implementation quickly, testing, linting and documentations made our work more precise and clean. The easiest part of the project was the project plan! - Jawad

As already mentioned we did not struggle much with the project. Especially the frontend was pretty straight forward and also the third component took not much time to implement. Our main difficulty was setting up a proper Python project with a reasonable file structure. A lot of times we had issues with splitting up the code into multiple files because of Import Errors. After spending some time on it we finally managed though and therefore were really happy with having a clean file structure for the backend (and also for the third component). Furthermore it was not easy to coordinate everything via Zoom because half of the team was not in Oulu which is why we actually never met in person. However, we managed and had a great learning experience! - Jonah and Samuel


The hardest part of the project on my side was the OpenAPI documentation since I mostly worked on this part. Keeping a document of hundreds of lines relevant and consistent (near a thousand actually) was quite challenging. As I was not on campus, communication with the team members was also a challenge. As Jawad, I think the project plan was also the easiest part. - Marius


## Comments about the course
- The exercise evaluation could be made more understandable. It was difficult sometimes to make an "acceptable" answer even though everything was correct. For instance, sometimes specific file names were required but that was not mentioned in the evaluation criteria. We sometimes tried to split up the code in multiple files which worked locally but totally broke the automatic evaluation. Maybe it would be easier to already give a file with the basic code structure and mark the parts where we have to insert our code. 
- Maybe you could consider moving the course to Moodle instead of Lovelace. For us it is a bit annoying to check different platforms for different courses instead of just having a single point of truth.
- The third component is a really good idea! That way we actually learn the principles of how multiple systems work together and do not only implement one big system.
- The Lovelace structure was a bit confusing. For example, it would be easier if the deadlines and the grading requirements were on the same page.

Overall, this is a really great course to understand the principles of web development. It is also a great idea to stretch it over two periods since that way you have enough time to implement the milestones. The students also have a lot of freedom to choose topics they are actually interested in what helps a lot keeping up the motivation!

## Resources allocation
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
||Jonah Siedler|30 minutes| 
||Samuel Knaus|30 minutes| 
||Marius Diamant|30 minutes| 
||Jawad Akhtar|| 

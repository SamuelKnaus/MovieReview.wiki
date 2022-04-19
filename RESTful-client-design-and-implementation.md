# RESTful Client
## Client application description
### Overview
Our client is a React application that can be used to read and write movie reviews. If you are currently not logged in you can choose a movie from the list and read the existing reviews. There is also the possibility to log in which allows you to write reviews for any given movie, edit your own review, or delete reviews that were written by yourself. Additionally you can go to your profile page where you can see personal data and all the reviews you have written so far.

All the movie and review data is served through our Movie Review API which we described in the previous sections of this Wiki. The client takes full advantage of the Hypermedia concept to request the data it needs.

The authentication and login is handled by our third component (authentication provider) which interacts with both the backend and client. Find more details on the authentication provider below.

### Functional requirements
Use Case Diagram

## Client design
### GUI layout

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Draw a diagram of the client layout. Students can use any software they want to do the sketching. For more professional-like design, students can use any wireframing tool available in Internet. Some of them can be found from <a href="http://webdesignledger.com/tools/13-super-useful-ui-wireframe-tools">http://webdesignledger.com/tools/13-super-useful-ui-wireframe-tools</a>. <a href="http://pencil.evolus.vn/Default.html">Pencil </a>is free, open source and easy to use. Other options are Visio and Balsamiq (you need a license). You can also create the UI using a paper and a pencil and scan the resulting drawing.
</bloquote>

</details>

---

:pencil2: *Add your diagrams here*

---

### Screen workflow

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Draw the screen workflow of your client (which are the possible screens that you can access from one specific screen?)

</bloquote>

</details>

---

:pencil2: *Add your diagrams here*

## Client implementation

<details>
<summary>
:computer:&nbsp;&nbsp;&nbsp;&nbsp; <strong>TODO: SOFTWARE TO DELIVER IN THIS SECTION</strong>
</summary>

<bloquote>
<strong>The code repository must contain: </strong>
<ol>
	<li>The source code for the client application.&nbsp;</li>
	<li>External libraries. You can also report them in the <a href="doc/README.md">README.md</a> if the libraries are very big or need to be installed.</li>
	<li>The code for testing the application (if it exists).</li>
	<li>We recommend to include a set of scripts to run your application and tests.</li>
	<li>A <a href="doc/README.md">README.md</a> file containing:
		<ul>
			<li>Dependencies (external libraries)</li>
			<li>How to setup/install the client</li>
			<li>How to configure and run the client</li>
			<li>How to run the different tests of your client (if you have implemented unit testing)</li>
		</ul>
	</li>
</ol>
<strong>NOTE: Your code MUST be clearly documented. </strong>For each public method/function you must provide: a short description of the method, input parameters, output parameters, exceptions (when the application can fail and how to handle such fail). Check Exercise 4 for examples on how to document the code.
<strong> addition, should be clear which is the code you have implemented yourself and which is the code that you have borrowed from other sources.</strong>
</bloquote>

</details>

---

:pencil2: *Implement your client and include a few screenshots of the final version of the client to show that meets the requirements*

---


# Auxiliary Service


## Service description
### Overview
Our third component is an authentication provider. It is a standalone API and is used by the client and the backend to authenticate and login users. In the following you can read what happens under the hood when a user tries to login.
1. When a user tries to login to the client application, the client sends an API request to the authentication provider.
2. The authentication provider then validates the user credentials and generates a JWT token for the user.
3. After that, the authentication provider responds with the token to the client.
4. Now that the token was created the client sends a request to the backend with the JWT token as authentication header.
5. The backend send a validation request the authentication provider to validate the token that was sent from the client application.
6. The authentication provider returns the user object to the backend if the token is valid.
7. The backend then checks the role requirements.
8. Finally, the backend sends a response to the client application.


### Functional requirements

![](https://github.com/SamuelKnaus/MovieReview/raw/master/uploads/wiki/SecurityScheme.png)


## Resources allocation
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
||Jonah Siedler|| 
||Samuel Knaus|| 
||Marius Diamant|| 
||Jawad Akhtar|| 
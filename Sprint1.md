# Sprint #1

## Brief description 

The goal of the sprint is to implement the main feature of the secretariat in order to use them later to create, edit, and so on, users and classes of the system. This kind of decision is due to the fact that later on the usage of this methods will permit the implementation of other pages more related to other type of users (students/professors). We will start with a hard-coded database to begin with the implementation and as soon as we will have the basic knowledge to use MongoDB we will migrate to it.

## Sprint

### Planning

In the Sprint Planning we have defined:

Link to the [Sprint #1 backlog spreadsheet](https://docs.google.com/spreadsheets/d/1qUEpVYIuD948xoNwI9f03f33_-szTGguLdX8X1WzfhQ/edit#gid=2146504362) 

Link to the [Project board](https://github.com/Simone-Alghisi/projectSe2group06/projects/1)

### Dynamics

#### Daily scrum meeting results

<table>
  <thead>
    <tr>
      <th>Day</th>
      <th>Team Member</th>
      <th>What did we do today</th>
      <th>Obstacles encountered</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>1</td>
      <td>Samuele, Emanuele</td>
      <td>Commit of the basic structure for the project and GitHub actions</td>
      <td>None</td>
    </tr>
    <tr>
      <td>2</td>
      <td style="text-align:center" colspan='3'>No Data Available</td>
    <tr>
    <tr>
      <td>3</td>
      <td>Emanuele, Massimo, Samuele, Simone</td>
      <td>Definition of the first API</td>
      <td>Problems encountered while using APIary with various syntax errors</td>
    </tr>
    <tr>
      <td rowspan='4'>4</td>
      <td>Emanuele</td>
      <td>Added base structure (Routes & Controller) <br> Test Cases for Search User <br> Delete user API designed</td>
      <td>Problems understanding how to organize modular project structures</td>
    </tr>
    <tr>
      <td>Massimo</td>
      <td>Create user API design <br> Search Documentation</td>
      <td>Wrong path setup to generate documents with typedoc</td>
    </tr>
    <tr>
      <td>Samuele</td>
      <td>Added base structure (Common) <br> Patch user API designed</td>
      <td>Understanding the HTTP code to retrieve and the main usage of the PATCH HTTP verb</td>
    </tr>
    <tr>
      <td>Simone</td>
      <td>REST method for insert user <br> Search user UI page</td>
      <td>Problems understanding js Promises</td>
    </tr>
    <tr>
      <td rowspan='4'>5</td>
      <td>Emanuele</td>
      <td>Insert user UI page</td>
      <td>None</td>
    </tr>
    <tr>
      <td>Massimo</td>
      <td>REST method for delete user</td>
      <td>None</td>
    </tr>
    <tr>
      <td>Samuele</td>
      <td>REST method for patch user </td>
      <td>How to manage the data that the user can pass through the middlewares</td>
    </tr>
    <tr>
      <td>Simone</td>
      <td>Fixed Promises in POST user <br> Test Cases user creation</td>
      <td>Finding the correct method for the comparison (deep equals)</td>
    </tr>
    <tr>
      <td rowspan='2'>6</td>
      <td>Emanuele, Simone</td>
      <td>Test Cases for Update User</td>
      <td>None</td>
    </tr>
    <tr>
      <td>Massimo</td>
      <td>Test Cases for Delete User</td>
      <td>None</td>
    </tr>
    <tr>
      <td>7</td>
      <td>Samuele</td>
      <td>Added Middleware to User Resources</td>
      <td>None</td>
    </tr>
    <tr>
      <td rowspan='4'>8</td>
      <td>Emanuele</td>
      <td>Added Frontend interaction in user post <br> Routes Documentation</td>
      <td>None</td>
    </tr>
    <tr>
      <td>Massimo</td>
      <td>Delete user UI page and frontend interaction <br> Search classes UI page</td>
      <td>None</td>
    </tr>
    <tr>
      <td>Samuele</td>
      <td>CORS enabled <br> Edit user UI page and frontend interaction</td>
      <td>None</td>
    </tr>
    <tr>
      <td>Simone</td>
      <td>Added Frontend interaction in user get <br> Controller and Middleware Documentation</td>
      <td>Problems with the addRow() method in the Bootstrap table</td>
    </tr>
    <tr>
      <td>9</td>
      <td>Massimo</td>
      <td>Insert classes UI page</td>
      <td>Formatting datatables</td>
    </tr>
    <tr>
      <td>10</td>
      <td>Emanuele</td>
      <td>Problem fix in API definition</td>
      <td>Understanding semantic issues in APIAry</td>
    </tr>
    <tr>
      <td>11</td>
      <td style="text-align:center" colspan='3'>No Data Available</td>
    <tr>
    <tr>
      <td rowspan='5'>12</td>
      <td>Emanuele, Massimo, Samuele, Simone</td>
      <td>Migration from In-Memory database to MongoDB</td>
      <td>Time wasted while understanding the best architecture for MongoDB</td>
    </tr>
    <tr>
      <td>Emanuele</td>
      <td>Defined and implemented class model <br>Added routes for class <br> Rest method for get classes</td>
      <td>Find how to implement complex schema with Mongoose for classes (for mongo DB)</td>
    </tr>
    <tr>
      <td>Massimo</td>
      <td>Extended the user model with classes and communications</td>
      <td>None</td>
    </tr>
    <tr>
      <td>Samuele</td>
      <td>Added the login route and the authentication procedure using access token and refresh token</td>
      <td>Understand where to store the token in the client side whether in cookies managed by the backend or in the session storage of the client</td>
    </tr>
    <tr>
      <td>Simone</td>
      <td>Definition of the GET classes API and definition of several schemas</td>
      <td>None except for time needed to define all base structures</td>
    </tr>
    <tr>
      <td>13</td>
      <td>Samuele</td>
      <td>Fix the refresh token implementation</td>
      <td>None</td>
    </tr>
    <tr>
      <td>14</td>
      <td style="text-align:center" colspan='3'>No Data Available</td>
    <tr>
    <tr>
      <td rowspan='4'>15</td>
      <td>Emanuele</td>
      <td>Implementation of the login user interface and the frontend script that handle it <br> Fix some tests in app.spec.ts <br> Fix test in github action by adding the Json web token's secrets</td>
      <td>Understand how to do different action based on response code in fetch</td>
    </tr>
    <tr>
      <td>Massimo</td>
      <td>Implementation of the classes script in order to fetch the classes from the correct RESTful endpoint</td>
      <td>None</td>
    </tr>
    <tr>
      <td>Samuele</td>
      <td>Api documentation for login web tokens and protected routes <br> Login controller test</td>
      <td>None</td>
    </tr>
    <tr>
      <td>Simone</td>
      <td>Get all classes API definition</td>
      <td>Forgot to push on day 12 the actual API design</td>
    </tr>
    <tr>
      <td>16</td>
      <td>Massimo</td>
      <td>Implementation of the frontend scripts in order to select the user to add to a specific class</td>
      <td>Remove from datatables without redisplaying when something else is inserted</td>
    </tr>
    <tr>
      <td rowspan='4'>17</td>
      <td>Emanuele</td>
      <td>Design sing of the patch and delete API on classes resource <br> Implementation of the POST classes REST method <br> Correction of the location header field returned by the POST requests</td>
      <td>None</td>
    </tr>
    <tr>
      <td>Massimo</td>
      <td>Implementation of the frontend script to insert classes <br> General fix of this script due to a previous change in the backend</td>
      <td>Generate a valid ObjectId without using mongoose (since it was not posssible)</td>
    </tr>
    <tr>
      <td>Samuele</td>
      <td>Protect the routes with the access token and role with documentation<br> Provide a basic structure for the requests with the bearer token in the frontend script <br> Fix the test with token request <br>Home, forbidden and server error page</td>
      <td>Defining a way in which the test cases can have predefined user with their access tokens before their execution. </td>
    </tr>
    <tr>
      <td>Simone</td>
      <td>Documentation of the routes and models of the resource class <br> Added the API definition GET and PATCH for the resource class given a specific id <br> Added the middlewares for the patch class routes <br> Get by id and patch by id REST methods implementation</td>
      <td>None</td>
    </tr>
    <tr>
      <td rowspan='2'>18</td>
      <td>Emanuele</td>
      <td>Implementation of the test for POST class request, class model and header location in user.spec.ts</td>
      <td>None</td>
    </tr>
    <tr>
      <td>Massimo</td>
      <td>Insert class frontend script and user model fix <br> Test for Class controller for GET and getById of the class resource <br> Documentation for edit class <br> Fix insert class frontend script</td>
      <td>Problem updating users asynchronously before redirecting to the class list page</td>
    </tr>
    <tr>
      <td rowspan='2'>19</td>
      <td>Emanuele, Massimo, Samuele, Simone</td>
      <td>Implementation of the GET request of the class and user resource given query parameters methods, middlewares and routes. <br> Edit class UI implementation <br> Edit class UI and frontend script implementation <br> Delete class frontend script </td>
      <td>Find how to reset a field using mongoose without bypassing the model validator. <br> Usual JavaScript distraction mistakes</td>
    </tr>
    <tr>
      <td>Samuele</td>
      <td> PATCH all and PATCH by id test implementation for class resource</td>
      <td>None</td>
    </tr>
    <tr>
      <td>20</td>
      <td>Emanuele, Simone</td>
      <td>Fix edit class frontend script</td>
      <td>Problems with JSON: bad data passed as fetch body</td>
    </tr>
    <tr>
      <td rowspan='2'>21</td>
      <td>Samuele</td>
      <td>Fix refresh token for secretaries</td>
      <td>None</td>
    </tr>
    <tr>
      <td>Emanuele, Simone</td>
      <td>Fix routes tests</td>
      <td>None</td>
    </tr>
  </tbody>
</table>

#### Team working

We generally worked at the same time, while being in the same Zoom call. We worked individually, but in this way, we were able to easily know what the other members were doing and the problems they encountered at any given time. Because of this we did not have a real need for proper daily meetings.
On more difficult tasks (usually when we started something completely new) we worked together, to better understand them and to be at the same level as each other. This allowed us to be able to continue individually in the later steps.
It was possible to keep up to date the work of each team member thanks to our [Telegram](https://telegram.org/) group and see the changes on the commits in the [Git](https://git-scm.com/) distributed versioning system.

#### Team organization

We usually organize the work by dividing it in tasks to perform individually.

Unfortunately, this has not always been possibile due to the fact that the implementation of some methods involved all the others' job.
That is the reason why, there were times where we used to work all together in the same Visual Studio Code session. This took us a lot of time, but it helped us to better understand the work of the others and how to collaborate as a team.

Whenever a team member has finished a task, and the others have no sever issues, he marks his name beside the next item he wants to perform in the Sprint Backlog. This way everyone has an overall vision of the project activities.

### Scrum prescriptions

There was no need for a proper daily scrum meeting since we were working at the same time. This meant that at any time we knew what tasks other members were doing, the major problems they encountered and how they managed to solve them. However, everyday each team member has updated the table above answering to the questions of the Daily Scrum Meeting:

* What has been accomplished since the last meeting?
* What obstacles are in the way?

We didn't need to designate a Scrum Master because we know each other and we have had the opportunity to work together in the past: we have promised ourselves to adopt the prescriptions of the Scrum methodology to the best of our abilities.

No one of us have a past experience with Scrum.

### Burndown chart

[[images/BurndownChart(Sprint1).svg]]

<!---
![Burndown chart](images/BurndownChart(Sprint1).svg)
-->

### Test cases

The software testing method that we decided to use is the black box testing with both Equivalence Partitioning and Boundary value analysis techniques. We decided to focus more on testing the REST endpoints sending HTTP requests with different inputs specifying the expected results. 

Tests are defined using Mochajs and Chai.

Check the `spec` folder in the repository. This folder has the same structure of lib: <br>e.g. the tests for `lib/controller/user.controller.ts` are in `spec/controller/user.controller.spec.ts`

The tests are divided by functionality: <br>e.g the create part of the CRUD interface for users will have its set of tests that can be found in `spec/user.controller.spec.ts`, inside the function `describe('UserController', () => {...})` (which contains all the tests for the user controller), in `describe('#create', () => {...})`.
Every test case is identified by `it('<brief sentence of what should happen on success>', () => {//test case implementation})`

For a cleaner and more understandable code we decided to have a single test (e.g. expect clause) in each it case.

For more details on the most important tests we have done: [tests spreadsheet](https://docs.google.com/spreadsheets/d/1GCwq60ZAQB3shplJtdZ9hUAUVttvEVjV925kiTqvsDs/edit?usp=sharing)

General statistics on the tests we have performed in this sprint:

|  Total tests performed |  Classes/Entities tested  |     Lines for tests     |
|  :-------------------: |  :---------------------:  | :---------------------: |
|          171           |            9              |          2261           |

#### Sprint #1 test coverage

[[images/Test_sprint_1.png]]

<!---
![Sprint #1 coverage](images/Test_sprint_1.png)
-->


## Product backlog refinement

Due to problems explained in the  _"Sprint retrospective"_, we'll add a user story to test more in depth about the behaviour of the refresh tokens. 

## Sprint demo 

The sprint demo was performed with the professors and the system, deployed on Heroku, answered correctly to the requests sent. The resources which were tested are related to the secretariat and in particular to the creation and the maintainment of users (student, professor, secretary) and classes. 

The application can be accessed from this link: [Project demo](https://project-se-2-group-06.herokuapp.com/)

We have made the following users available with their credentials:

|    Name    |  Surname      |                 Email             |        Password        |   Role    |
| :--------: |  :----------: |  :-----------------------------:  | :--------------------: | :-------: |
|  Mellissa  |  Anderson     |  `mellissa.anderson@scuole.it`    |  `sesamestreet123`     | Secretary |
|  Kasandra  |  Daniels      |  `kasandra.daniels@scuole.it`     |  `ilovetoridemybike15` | Professor |
|  Michele   |  Delle Piane  |  `michele.dellepiane@scuole.it`   |  `transistors87`       | Student   |

### How to demo offline

#### Disclaimer

Since user registration can only be performed by a secretary who has to be logged into the system and, in the first place, no users are provided, we recommend to use the application available at the following [Heroku link](https://project-se-2-group-06.herokuapp.com/) with the users in the table above.

Otherwise it is possibile to use the [Postman client application](https://www.postman.com/) to create the user, who needs to be compliant with the specification defined in the [`oas3.yaml`](https://github.com/Simone-Alghisi/projectSe2group06/blob/master/oas3.yaml) API documentation file, by performing a POST request at the `/api/v1/users`, after commenting/deleting the `jwtMiddleware.validateJWT` and the ` userMiddleware.onlySecretaryNeedsToDoThis` line (respectively lines 67 and 68), in the `user.route.ts` file in order to avoid the JWT token check.

#### Get started with the project

Clone the repository on your machine

```bash=
git clone https://github.com/Simone-Alghisi/projectSe2group06.git
```

Move inside the `projectSe2group06` folder

```bash=
cd projectSe2group06
```

Install npm dependencies and transpile the TypeScript code

```bash=
npm install
```

Create the `.env` containing the environment variables defined in the `.env.sample` file:

* `PORT`, port of the Node.js web service process
* `MONGODB_URI`, MongoDB uri containing the credentials for the production database
* `MONGODB_TEST_URI`, MongoDB uri containing the credentials for the testing database (only if you want to run the tests)
* `JWT_SECRET`, JWT secret key for the accessToken signature
* `JWT_REFRESH_SECRET` JWT secret key for the refreshToken signature

An example of the file is the following

```bash=
PORT=8080
MONGODB_URI=mongodb://[username:password@]127.0.0.1:27017/db
MONGODB_TEST_URI=mongodb://[test_username:test_password@]127.0.0.1:27017/db_test
JWT_SECRET=<jwt access token secret>
JWT_REFRESH_SECRET=<jwt refresh token secret>
```

#### Run the application

Run the following command inside the `projectSe2group06` folder

```bash=
npm run start
```

## Sprint retrospective

Except for the documentation and testing tasks, we underestimated the hours needed, especially for the first time of doing certain tasks (which we also did together and took more time). Because of that, the number of user stories was reduced and some of that were postponed to the following sprint. We are conscious of the fact that this is not a good practice, but we'll use what we learnt about estimate stories for the next sprint. 

Only few tasks near the end of the sprint were overestimated: the project structure helped us to work more quickly with some of the methods/functions after they were already implemented once. 

The "migration" from the hard-coded variables to the database took us a lot of time, due to many issues encountered to learn how to send and retrieve data from the database using mongoose.

Due to these necessities we had to increase the total amount of hours for the project.

We updated the Scrum Board throughout the whole sprint, but we felt it was a burden rather than a useful tool. This is probably due to the fact that we updated the sprint backlog in such a way that allowed us to know which member was doing what task and if the task was completed/done. In addition to that we were almost always in a zoom call, so we had even another way to know the tasks in progress and the relative problems.
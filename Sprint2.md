# Sprint #2

## Brief description 

The goal of the sprint is to implement the management of grades and communications. This way the professors will be able to assign grades to students of their class and the students will be able to see the list of their grades. The secretaries will be able to send communications to students and professors, and see those sent by any secretary. The students and the professors will be able to read the received communications.

## Sprint

### Planning

In the Sprint Planning we have defined:

In some cases we modified the user stories in order to facilitate the workload and the implementation: during this sprint we divided the "Check Communication" user story in two different ones with a finer grane; in this way we were able to differentiate, in the students, communications received from the professors from those received from the secretariat. 
We also added a user story called "Yourself" to let user retrieve only their data to execute some operations in a safer and more controlled way following the "Principle of Least Privilege".

Link to the [Sprint #2 backlog spreadsheet](https://docs.google.com/spreadsheets/d/1qUEpVYIuD948xoNwI9f03f33_-szTGguLdX8X1WzfhQ/edit#gid=57982925)

Link to the [Project board](https://github.com/Simone-Alghisi/projectSe2group06/projects/2)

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
      <td rowspan='4'>1</td>
      <td>Emanuele</td>
      <td>Added rest method, documentation and test for the delete method of a class</td>
      <td>None</td>
    </tr>
    <tr>
      <td>Massimo</td>
      <td>API design for list of grades of a class<br> REST method get for all grades of a class</td>
      <td>Defining new type in yaml</td>
    </tr>
    <tr>
      <td>Samuele</td>
      <td>Added the delete class frontend script that calls the DELETE class API</td>
      <td>Difficulties, then overcome, defining synchronous requests </td>
    </tr>
    <tr>
      <td>Simone</td>
      <td>Designed the Delete Classes API on yaml</td>
      <td>None</td>
    </tr>
    <tr>
      <td rowspan='3'>2</td>
      <td>Emanuele</td>
      <td>Designed the post grades API in yaml <br> Created UI for insert grades page and the communication between frontend and rest API</td>
      <td>Retrieve with jquery the correct grade selected associate with every single student.</td>
    </tr>
    <tr>
      <td>Samuele</td>
      <td>Fix refresh token request in the frontend <br> Modified the User and Class schema in a way that are more flexible for our needs <br>
      Defined REST API method for inserting students' grades
      </td>
      <td>Finding a good way to organize grades and communications <br>Find a way to push an element into an array using Mongoose Documents</td>
    </tr>
    <tr>
      <td>Simone</td>
      <td>Created the base structure for the UI of the professor as well as the frontend interaction</td>
      <td>Huge problems with fetches and asynchronous functions: solved the moment I stopped using a fetch inside a fetch and shifted the complexity on a handle variable</td>
    </tr>
    <tr>
      <td rowspan='4'>3</td>
      <td>Emanuele</td>
      <td>Fixed some problems in the insert grade UI and added some dynamicity in the page <br> Fixed middleware to allow professor to get student of classes <br>Designed the delete and deleteAll grades API in yaml</td>
      <td>Some problems in passing and retrieving parameters within the url between professor pages</td>
    </tr>
    <tr>
      <td>Massimo</td>
      <td>Tests for get grades API <br> Changed model in API design for class.grades_list, class.communications and user.communications </td>
      <td>None</td>
    </tr>
    <tr>
      <td>Samuele</td>
      <td>Added test database URI in Github action configuration <br> Implemented grade black box tests <br> Edit grades API documentation <br> Insert Grade methods documentation </td>
      <td>None</td>
    </tr>
    <tr>
      <td>Simone</td>
      <td>Finished up the design and the frontend iteration for grades (accessible from the professor page)</td>
      <td>JQuery didn't want to collaborate showing some minor error </td>
    </tr>
    <tr>
      <td rowspan='3'>4</td>
      <td>Emanuele, Samuele</td>
      <td>Start to work at Check Grades UI</td>
      <td>None</td>
    </tr>
    <tr>
      <td>Massimo</td>
      <td>Added REST implementation of get by id API for grades</td>
      <td>None</td>
    </tr>
    <tr>
      <td>Simone</td>
      <td>Started REST implementation of patch API for grades</td>
      <td>Problems with mongoDB syntax to change only specific elements of an object</td>
    </tr>
    <tr>
      <td rowspan='5'>5</td>
      <td>Emanuele</td>
      <td>Added documentation for insert grades<br>Added middleware to verify the type of field in patch grades</td>
      <td>Javascript strange behaviour in comparisons with empty filed</td>
    </tr>
    <tr>
      <td>Emanuele, Samuele</td>
      <td>Edit Grade user interface</td>
      <td>JQuery Datatables do not adapt to the fields' change. We had various issues trying to make it editable but without any result; switch to normal html tables help us a lot to complete the work.</td>
    </tr>
    <tr>
      <td>Massimo</td>
      <td> Implementation of the deleteAll and deleteById methods for the REST API delete</td>
      <td>None</td>
    </tr>
    <tr>
      <td>Samuele</td>
      <td>Fix some tests strange behavior</td>
      <td>None</td>
    </tr>
    <tr>
      <td>Simone</td>
      <td>Added REST implementation of patch API for grades <br> Added patch grades test cases</td>
      <td>None</td>
    </tr>
    <tr>
      <td>6</td>
      <td style="text-align:center" colspan='3'>No Data Available</td>
    </tr>
    <tr>
      <td rowspan='2'>7</td>
      <td>Emanuele</td>
      <td>Added some HTML pages for student <br> Created the page for the students to view grades and the interaction between the UI and the API</td>
      <td>None</td>
    </tr>
    <tr>
      <td>Samuele</td>
      <td>Check grades tests <br> Middlewares and routes fixed by assigning the right privileges to access the resource</td>
      <td>None</td>
    </tr>
    <tr>
      <td rowspan='5'>8</td>
      <td>Emanuele, Samuele</td>
      <td>Get and get by id communication API design </br> Added rest methods to get the communications received and to get by id a single communication received <br> Added rest method to get the communications sent by the secretaries and to get by id a single communication sent </td>
      <td>How to handle the differences between sent communications for by secretary and received communications for other users</td>
    </tr>
    <tr>
      <td>Massimo</td>
      <td>Added Delete logic for grades</td>
      <td>Understand how and when to delete according to clicking out of the modal and confirming/cancelling</td>
    </tr>
    <tr>
      <td>Massimo, Simone</td>
      <td>Implemented Rest methods for Yourself</td>
      <td>Time wasted when deciding how to handle the new resource to keep it REST</td>
    </tr>
    <tr>
      <td>Samuele</td>
      <td>Modified the Github Action test workflow</td>
      <td>None</td>
    </tr>
    <tr>
      <td>Simone</td>
      <td>Added test cases for delete grades and other not allowed methods <br> Designed the post communication API in yaml <br> Designed the yourself base structure and the get yourself API in yaml</td>
      <td>Little problem understanding how oneOf should be used in swagger editor</td>
    </tr>
    <tr>
      <td rowspan='1'>9</td>
      <td>Massimo</td>
      <td>Created UI for checking communications as secretary</td>
      <td>Asynchronous retrieval of data (solved with promises)</td>
    </tr>
    <tr>
      <td rowspan='3'>10</td>
      <td>Emanuele</td>
      <td>Added test methods for list and get by id for the sent communications (only available to secretaries)</td>
      <td>Retrieve a valid communication id from the database for tests purpose (not all users have communications)</td>
    </tr>
    <tr>
      <td>Massimo</td>
      <td>Professors' UI for Check communication</td>
      <td>None</td>
    </tr>
    <tr>
      <td>Simone</td>
      <td>Added the base documentation (routes, middlewares, controller and services) for the communications resource and for different get communications methods <br> fixed a bug in the grades test cases </td>
      <td>Discovering what the problem was in the grade test case</td>
    </tr>
    <tr>
      <td rowspan='4'>11</td>
      <td>Emanuele</td>
      <td>Added test for list and get by id for communications received and fix middleware for these methods<br> Added field recipient in response method for communications sent by secretary <br> Fixed communications test regarding recipient field</td>
      <td>Needed of deep copy to be able to add a field in a object returned by Mongoose</td>
    </tr>
    <tr>
      <td>Massimo</td>
      <td>Added recipients' retrieval and removal of duplicate elements for check communications for secretariat</td>
      <td>Very slow loading due to the many requests needed (solved with various optimizations)</td>
    </tr>
    <tr>
      <td>Samuele</td>
      <td>Fix OpenAPI 3.0 documentation for send communication <br> Implementation of send communication REST method <br> Documentation for send communication REST method <br> Tests for send communication REST method</td>
      <td>None</td>
    </tr>
    <tr>
      <td>Simone</td>
      <td>Added insertCommunications UI and frontend</td>
      <td>None</td>
    </tr>
    <tr>
      <td rowspan='2'>12</td>
      <td>Emanuele</td>
      <td>Update API file with recipient field in communications</td>
      <td>None</td>
      <tr>
      <td>Samuele, Emanuele, Simone, Massimo</td>
      <td>Fixed refresh tokens errors</td>
      <td>Various problems with nested asynchronous calls when failing and retrieving the refresh token</td>
    </tr>
    <tr>
      <td>13</td>
      <td>Samuele, Emanuele, Simone</td>
      <td>Fixed refresh tokens errors<br> Fixed npm run test script <br> Fixed deploy.yaml jobs for Github Action tests and deploy </td>
      <td>Problems running the proper function when the access token expires and the client has to request a new one</td>
    </tr>
    <tr>
      <td>14</td>
      <td style="text-align:center" colspan='3'>No Data Available</td>
    </tr>
    <tr>
      <td>15</td>
      <td style="text-align:center" colspan='3'>No Data Available</td>
    </tr>
    <tr>
      <td>16</td>
      <td style="text-align:center" colspan='3'>No Data Available</td>
    </tr>
  </tbody>
</table>

#### Team working

We mostly worked at the same time, while being in the same zoom call. We worked individually, but in this way, we were able to easily know what the other members were doing and the problems they encountered at any given time. Because of this we did not have a real need for proper daily meetings.

This sprint we also worked completely separately at times and we notified each other by updating the project board and with messages in our Telegram group chat.

On more difficult tasks (there were fewer this sprint) we worked together, to better understand them and to be at the same level as each other. This allowed us to be able to continue individually in the later steps.

Whenever a team member has finished a task, and the others have no sever issues, he marks his name beside the next item he wants to perform in the Sprint Backlog and moves the item from the To Do column to the Ongoing one in the Scrum Board. This way everyone has an overall vision of the project activities in a better way than the previous sprint.

#### Team organization

We usually organize the work by dividing it in tasks to perform individually.

Unfortunately, this has not always been possible due to the fact that the implementation of some methods involved all the others' job.

That is the reason why, there were times where we used to work all together in the same Visual Studio Code session. This took us a lot of time, but it helped us to better understand the work of the others and how to collaborate as a team.

This sprint we did not have to use the real time collaboration as much, since there were fewer stories that required us to work together in real time.

### Scrum prescriptions

As per the first sprint, we had no need for proper daily meetings, since we updated each other in almost real time.

This time the Scrum Board has been useful, especially for the days in which we did not meet each other on a Zoom call but we continued to work on the project. This allowed us to know who was working on what in real time, re-evaluating its usefulness.

### Burndown chart

[[images/BurndownChart(Sprint2).svg]]

<!---
![Burndown chart](images/BurndownChart(Sprint2).svg)
-->

### Test cases

Also, in this Sprint we used the same testing methodologies as the previous one. We therefore decided to keep the black box testing methodology and focus, as we have done in the earlier phase, on testing the REST endpoints sending HTTP requests.

For more details on the most important tests we have done during the project: [tests spreadsheet](https://docs.google.com/spreadsheets/d/1GCwq60ZAQB3shplJtdZ9hUAUVttvEVjV925kiTqvsDs/edit?usp=sharing)

General statistics on the tests we have performed in these two sprints:

|  Total tests performed |  Classes/Entities tested   |     Lines for tests     |
|  :-------------------: |  :----------------------:  | :---------------------: |
|          302           |            13              |          3963           |

Of which, only in this sprint we have performed:

|  Total tests performed |  Classes/Entities tested   |     Lines for tests     |
|  :-------------------: |  :----------------------:  | :---------------------: |
|          131           |            4               |          1702           |

#### Sprint #2 test coverage

[[images/Test_sprint_2.png]]

<!---
![Sprint #2 coverage](images/Test_sprint_2.png)
-->


## Product backlog refinement

As explained in _"Sprint retrospective"_, we'll add again for the following sprints a user story about testing refresh tokens in order to verify their behaviour (because normal test case wouldn't work).

## Sprint demo 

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

This sprint we tried to make a better estimate for the hors needed. Since in the last sprint we underestimated the time, we made estimates with more hours.

Unfortunately, we underestimated the time needed for testing out refresh tokens: for this reason, we needed to use more than the 70% of the planned hours to fix the problems related to that issue.

Aside from that, we are really proud of the Yourself resource because we were able to give users access to some resources in a safer way.
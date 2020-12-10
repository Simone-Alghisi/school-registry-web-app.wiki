# Sprint #2

## Brief description 

## Links

Link to the [[Sprint #2 backlog spreadsheet|https://docs.google.com/spreadsheets/d/1qUEpVYIuD948xoNwI9f03f33_-szTGguLdX8X1WzfhQ/edit#gid=57982925]]

Link to the [[Project board|https://github.com/Simone-Alghisi/projectSe2group06/projects/2]]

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
      <td>Designed the post grades API in yaml <br> Created UI for insert grades page and the comunication between frontend and rest API</td>
      <td>Retrive with jquery the correct grade selected associate with every single student.</td>
    </tr>
    <tr>
      <td>Samuele</td>
      <td>Fix refresh token request in the frontend <br> Modified the User and Class schema in a way that are more flexible for our needs <br>
      Defined REST API method for inserting students grades
      </td>
      <td>Finding a good way to organize grades and communications <br>Find a way to push an element into an array using Mongoose Documents</td>
    </tr>
    <tr>
      <td>Simone</td>
      <td>Created the base structure for the UI of the professor as well as the frontend interaction</td>
      <td>Huge problems with fetches and asyncronous functions: solved the moment I stopped using a fetch inside a fetch and shifted the complexity on a handle variable</td>
    </tr>
    <tr>
      <td rowspan='4'>3</td>
      <td>Emanuele</td>
      <td>Fixed some problems in the insert grade UI and addded some dynamicity in the page <br> Fixed middleware to allow professor to get student of classes <br>Designed the delete and deleteAll grades API in yaml</td>
      <td>Some problems in passing and retriving parametres within the url between professor pages</td>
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
      <td>Added documentation for insert grades<br>Added middlware to verify the type of fieled in patch grades</td>
      <td>Javascript strange behaviour in comparisons with empty filed</td>
    </tr>
    <tr>
      <td>Emanuele, Samuele</td>
      <td>Edit Grade user interface</td>
      <td>JQuery Datatables do not adapt to the fields' change. We had various issues trying to make it editable but without any result; switch to normal html tables help us a lot to complete the work.</td>
    </tr>
    <tr>
      <td>Massimo</td>
      <td> Implementetion of the deleteAll and deleteById methods for the REST API delete</td>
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
      <td>Check grades tests <br> Middlewares and routes fixed by assigning the right priviledges to access the resource</td>
      <td>None</td>
    </tr>
    <tr>
      <td rowspan='5'>8</td>
      <td>Emanuele, Samuele</td>
      <td>Get and get by id communication API design </td> Added rest methods to get the communications received and to get by id a single comunication received <br> Added rest method to get the communications sended by the secretaries and to get by id a single communication sended </td>
      <td>How to handle the diffences between sended communications for by secretary and received comunications for other users</td>
    </tr>
    <tr>
      <td>Massimo</td>
      <td>Added Delete logic for grades</td>
      <td>Understand how and when to delete according to clicking out of the modal and confirming/cancelling</td>
    </tr>
    <tr>
      <td>Massimo, Simone</td>
      <td>Implemented Rest mothods for Yourself</td>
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
      <td>Asynchronous retrival of data (solved with promises)</td>
    </tr>
    <tr>
      <td rowspan='3'>10</td>
      <td>Emanuele</td>
      <td>Added test methods for list and get by id for the sended communications (only available to secretaries)</td>
      <td>Retrive a valid communication id from the database for tests purpose (not all users have communications)</td>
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
      <td>To do</td>
      <td>To do</td>
    </tr>
    <tr>
      <td>Massimo</td>
      <td>Added recipients retrival and removal of duplicate elements for check communications for secretariat</td>
      <td>Very slow loading due to the many requests needed (solved with various optimizations)</td>
    </tr>
    <tr>
      <td>Samuele</td>
      <td>To do</td>
      <td>To do</td>
    </tr>
    <tr>
      <td>Simone</td>
      <td>To do</td>
      <td>To do</td>
    </tr>
    <tr>
      <td rowspan='4'>12</td>
      <td>Emanuele</td>
      <td>To do</td>
      <td>To do</td>
    </tr>
    <tr>
      <td>Massimo</td>
      <td>To do</td>
      <td>To do</td>
    </tr>
    <tr>
      <td>Samuele</td>
      <td>To do</td>
      <td>To do</td>
    </tr>
    <tr>
      <td>Simone</td>
      <td>To do</td>
      <td>To do</td>
    </tr>
    <tr>
      <td rowspan='4'>13</td>
      <td>Emanuele</td>
      <td>To do</td>
      <td>To do</td>
    </tr>
    <tr>
      <td>Massimo</td>
      <td>To do</td>
      <td>To do</td>
    </tr>
    <tr>
      <td>Samuele</td>
      <td>To do</td>
      <td>To do</td>
    </tr>
    <tr>
      <td>Simone</td>
      <td>To do</td>
      <td>To do</td>
    </tr>
    <tr>
      <td rowspan='4'>14</td>
      <td>Emanuele</td>
      <td>To do</td>
      <td>To do</td>
    </tr>
    <tr>
      <td>Massimo</td>
      <td>To do</td>
      <td>To do</td>
    </tr>
    <tr>
      <td>Samuele</td>
      <td>To do</td>
      <td>To do</td>
    </tr>
    <tr>
      <td>Simone</td>
      <td>To do</td>
      <td>To do</td>
    </tr>
    <tr>
      <td rowspan='4'>15</td>
      <td>Emanuele</td>
      <td>To do</td>
      <td>To do</td>
    </tr>
    <tr>
      <td>Massimo</td>
      <td>To do</td>
      <td>To do</td>
    </tr>
    <tr>
      <td>Samuele</td>
      <td>To do</td>
      <td>To do</td>
    </tr>
    <tr>
      <td>Simone</td>
      <td>To do</td>
      <td>To do</td>
    </tr>
    <tr>
      <td rowspan='4'>16</td>
      <td>Emanuele</td>
      <td>To do</td>
      <td>To do</td>
    </tr>
    <tr>
      <td>Massimo</td>
      <td>To do</td>
      <td>To do</td>
    </tr>
    <tr>
      <td>Samuele</td>
      <td>To do</td>
      <td>To do</td>
    </tr>
    <tr>
      <td>Simone</td>
      <td>To do</td>
      <td>To do</td>
    </tr>
  </tbody>
</table>

#### Team working

#### Team organization

### Scrum prescriptions

### Burndown chart

### Test cases

## Product backlog refinement

## Sprint demo 

## Sprint retrospective

# Introduction

## Project idea
We need to develop an online service for schools that helps students and teachers keep tracks of marks, lessons and newsletters. We want to deliver both a web version of this service and a client application.

## Group information

### Group ID: #6

### Team members:
* Emanuele Beozzo, 201637, [emanuelebeozzo](https://github.com/emanuelebeozzo)
* Massimo Rizzoli, 202691, [massimo-rizzoli](https://github.com/massimo-rizzoli)
* Samuele Bortolotti, 201647, [samuelebortolotti](https://github.com/samuelebortolotti)
* Simone Alghisi, 202077, [Simone-Alghisi](https://github.com/Simone-Alghisi)

## Links 

Link to the [Github repository](https://github.com/Simone-Alghisi/projectSe2group06)

Link to [sprint backlog spreadsheet](https://docs.google.com/spreadsheets/d/1qUEpVYIuD948xoNwI9f03f33_-szTGguLdX8X1WzfhQ/edit?usp=sharing) 

Link to [Heroku](https://project-se-2-group-06.herokuapp.com/api/v1)

Link to [Apiary](https://projectse2group062.docs.apiary.io/#)

## Changes or additions to the milestone document
The product idea and the backlog remain the same as before: the only modification is related to the estimante of the user stories implemented in sprint 1. 

## Architecture

TODO (maybe security things, and the already present datatable and useful elements, how did we implement the user stories)

* Dynamic web application (client side)
* RESTful server: node.js 
* DataBase: MongoDB
* Hosting Platform: Heroku
* Testing: Mochajs

Request to the rest API are made by the client using fetch to inject data into the web pages.

Data is stored on a remote MongoDB DataBase.

Deploy on the Heroku plateform and Testing are performed through GitHub Actions. 

For security reasons confidential contents are included in GitHub Secrets. 


## Repository organization

We focused a lot on defining a project structure in a way it is easily mantainable and modular enough for our needs.

* `lib` contains the Typescript files for the API implementations
  * `common` contains classes and interfaces a class can extend to have default methods to implement or to use
  * `controllers` contains the classes which implement the basic behaviour of the API routes when called
  * `middlewares` contains middlewares that filter out the API requests in order to manage all the possible errors and return the corresponding HTTP status code 
  * `models` contains the MongoDB data model representation of the objects used in the application
  * `routes` contains the routes of a specific resource, provided with the link and the HTTP verb, associated with the corresponding middlewares and the controller methods
  * `services` contains the intermediate class that communicates with the model and the database to perform operations on resources
* `public` contains the files of the frontend web application which comunicates with the backend using the provided API 
  * `css` contains the CSS stylesheets
  * `js` contains the JavaScript files used for performing the fetch requests
    * `plugins` contains the JavaScript files for frontend plugins
* `spec` contains the tests with regard to the backend API. The structure is the same as the `lib` folder.

## Implementation choices

### Backend
* We decided to use `TypeScript` for developing the backend of the application
* We decided to return the `JWT` acess token and refresh token as JSON even though we are aware of the fact that using cookies with the `HttpOnly` and the `secure` flag would be more secure way to do it (this kind of method is not secure: an istance of the Open ID Connect Protocol should be implemented instead). We do not use cookies because they usually require a state to be stored on the server, thus we would have broken `RESTful` best practices. Due to the fact that our time was limited we decided to focus more on applying the RESTful principles learned during the course. 

### Frontend
* We decided to use the `JQuery` JavaScript library to develop the frontend scripts
* We decided to use the `Bootstrap` CSS framework for the style of the web pages

## Branching strategy
We decided to use feature branches to work on new features. 

After the feature is complete, we proceed to merge the feature back to master branch.
If the feature will affect all the other team members' work (e.g. the restyling of a common class) or if the content changed is very little, we decided to work directly on the master branch.

## Definition of Done:

We have decided that the implementation of a user story is defined as finished when: 

* Code is adequately commented
* Code is tested with test cases
* Code is reviewed/tested by another member of the team
* Documentation is written and reviewed
* Code is committed and merged into the distributed version control system

### Developer team

|  Name    |  Surname   |     Github          |  Matricola |
| :-----:  | :--------: | :-----------------: | :--------: |
| Emanuele | Beozzo     | `emanuelebeozzo`    | **201637** |
| Massimo  | Rizzoli    | `massimo-rizzoli`   | **202691** |
| Samuele  | Bortolotti | `samuelebortolotti` | **201647** |
| Simone   | Alghisi    | `Simone-Alghisi`    | **202077** |

### Ideal weekly organization
Having considered the lessons and commitments of taking other courses, we have defined the following table

Table: Hours per week per team member

|  Lunedì  |  Martedì  |  Mercoledì  |  Giovedì  |  Venerdì  |  Sabato  |  Domenica  |
| :------: | :------:  | :---------: | :-------: | :-------: | :------: | :--------: |
|    2     |    1      |      3      |    1      |     3     |    4     |      4     |

### Hours we have planned to invest

|  Expected  |  Actual  |
| :--------: | :------: |
|    151     |   150    |

## API endpoints
* `/api/v1/users`
* `/api/v1/classes`

## Sprints
* [[Sprint #1|Sprint1]]
* [[Sprint #2|Sprint2]]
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

Link to [Apiary]()

## Changes or additions to the milestone document

TODO

## Architecture

TODO

## Repository organization

* `lib` contains the Typescript files for the API implementations
  * `common` contains classes and interfaces a class can extends to have default methods to implement or to use
  * `controllers` contains the classes witch implement the basic behaviour of the API routes when called
  * `middlewares` contains middlewares that filter out the API request in order to manage all the possible errors and return the corresponding HTTP status code 
  * `models` contains the the MongoDB data model representation of the objects the application has to manage
  * `routes` contains the routes of a specific resource, provided with the link and the HTTP verb, associated with the corresponding middlewares and the controller method
  * `services` contains the intermediate class that communicates with the model and the database to perform operations on resources
* `public` contains the files of the frontend web application which comunicates with the frontend using the provided API 
  * `css` contains the CSS stylesheets
  * `js` contains the JavaScript files used for performing the fetch requests
    * `plugins` contains the JavaScript files for frontend plugins
* `spec` contains the tests with regard to the backend API. The structure is the same as the `lib` folder.

## Implementation choices
### Backend
* We decided to use TypeScript for developing the backend of the application

### Frontend
* We decided to use the JQuery JavaScript library to develop the frontend scripts
* We decided to use the Bootstrap CSS framework for the style of the web pages

## Branching strategy
We decided to use feature branches to work on new features. 

After the feature is complete, we proceed to merge the feature back to master branch.
If the feature will affect all the other team members' work such as the restyling of a common class, we decided to work directly on the master branch.

## Definition of Done:

We have decided that the implementation of a user story is defined as finished when: 

* Code is adequately commented
* Code is tested with test cases
* Code is reviewed/tested by another member of the team
* Documentation is written and reviewed
* Code is committed and merged into the distributed version control system

## Scrum strategies

### Scrum master

We have designed _NAME SURNAME_ as Scrum Master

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
|    1     |    0      |      2      |    0      |     2     |    4     |      4     |

### Hours we have planned to invest

|  Expected  |  Actual  |
| :--------: | :------: |
|    156     |   109.2  |

## API endpoints

TODO define

* `/api/v1/users`
* `/api/v1/classes`

## Sprints
* [Sprint #1](./Sprint1.md)
* [Sprint #2](./Sprint2.md)
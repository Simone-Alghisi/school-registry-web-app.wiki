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

Link to [Heroku](https://project-se-2-group-06.herokuapp.com/)

Link to [Apiary](https://projectse2group062.docs.apiary.io/#)

## Changes or additions to the milestone document

The project idea remains the same as before, while the product backlog changed during the sprints, especially:
* the estimate of the user stories, due to our inexperience in working with agile methodologies such as [Scrum](https://www.infoq.com/minibooks/Scrum_Primer/)
* the number of user stories, some were added because already existing ones were refined in a finer grain

## Architecture

### Production environment

* Dynamic web application (HTML and JavaScript, client side)
* RESTful server: [Node.js](https://nodejs.org/en/) 
* Database: [MongoDB](https://www.mongodb.com/)
* Hosting Platform: [Heroku](https://www.heroku.com)
* Security: The authentication is implemented using [JWT](https://jwt.io/) web token

[[images/SE2Architecture_production.svg]]

<!---
![SE2 Production Architecture](images/SE2Architecture_production.svg)
-->

### Testing environment

* RESTful server: [Node.js](https://nodejs.org/en/) 
* Both client and server processes are running in [Github Action hosted Ubuntu runners](https://docs.github.com/en/free-pro-team@latest/actions/guides/building-and-testing-nodejs)
* Test database: [MongoDB](https://www.mongodb.com/)
* Testing: [Mochajs](https://mochajs.org/)
* Security: The authentication is implemented using [JWT](https://jwt.io/) web token

[[images/SE2Architecture_testing.svg]]

<!---
![SE2 Testing Architecture](images/SE2Architecture_testing.svg)
-->

### How jwt are managed
 Each time the user authenticates sending to the `api/v1/login` endpoint his credentials (email and password), the server answers with two tokens:
  * `accessToken`: short-lived token (about 15 minutes for security reasons), used for accessing the protected resources
  * `refreshToken`: medium-lived token (about 2 hours) used for requesting a new access token

After the client has received the tokens, it stores them into the browser [`sessionStorage`](https://developer.mozilla.org/en-US/docs/Web/API/Window/sessionStorage) (a local storage where the data is cleared when the page session ends). 
In this way get tokens from different HTML page is simple.
When the accessToken used by the client expires and the user is still willing to work with the resources, it is necessary to request a new accessToken, this can be done by sending the refreshToken at the `api/v1/login/refresh` endpoint; the client receives the new accessToken to use for new requests (the token refreshment is called automatically in the frontend).
You can get the protected resources by adding a valid access json web token with the right privileges (role encoded in the signed token) in the `Authorization` header preceded by `Bearer`, as follows:

|         Header       |              Value          |
| :------------------- | :-------------------------- |
|    Authorization     |   Bearer &lt; token &gt;    |


### About API documentation

Since [Apiary](https://apiary.io/) does not fully support the OpenAPI 3.0 specification, we highly recommend to use [Swagger editor](https://editor.swagger.io/) as the default tool to refer the API documentation.

### About the code documentation

We decided to use [TypeDoc](http://typedoc.org/) as a tool to generate the documentation of our application, as it runs on Node.js and it is available as an NPM package.

It is easy to define the style of the information which will be displayed on the documentation, as it is able to parse comments expressed in [markdown](https://www.markdownguide.org/), express link to other classes or modules using Symbol References (with the following syntax: _{@link Class}_), so it simple to relate to interfaces or super classes, and useful tags such as _@params_ to express functions' parameters and _@returns_ to explicit the returned data.

#### Generate the project documentation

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
Generate the documentation

```bash=
npm run typedoc
```
All comments referring to the implemented methods will be available in the newly generated `doc` folder, in the form of HTML files, easily accessible from the browser.

The last documentation provided is available at the following link: [doc folder](https://drive.google.com/drive/folders/1A8rBZXOQQPVFS-YDFk3-bx60jCQdKhLy) by downloading its content and opening the `index.html`.

### Frontend API requests

Request to the rest API are made by the client using [fetch api](https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API), with the returned results we used [JQuery](https://jquery.com/) to inject data into the web pages, as it is a tool well known by each team member, thus it is suitable to start developing the frontend immediately. 

### Database

#### Production database

Production data is stored on a remote MongoDB database ([MongoDB Atlas](https://www.mongodb.com/cloud/atlas)) which interacts with the web service via requests to HTTPS endpoints.

#### Test database

In the second sprint we decided to dedicate a database to testing, separating it from the production one. At first, when the application was in early development, it didn't seem like it was an absolute priority to have two distinct databases for two different purpose, but, when the tests started to be too many, we found cases where we had false data or removed users which has annoyed us a lot.

### Deploy & Testing

Deploy on the Heroku platform and Testing are performed through [GitHub Actions](https://github.com/features/actions). 

The configuration of the actions are specified in the [deploy.yml](https://github.com/Simone-Alghisi/projectSe2group06/blob/master/.github/workflows/deploy.yml) file.

Every time you push on the branch master or open a pull request on the same one the action will perform the following job:

1. Test job

    1. Install dependencies
    2. Run tests on the test database

2. Deploy job

    1. Deploy on heroku using an API key

The actions result are displayed in the [Action tab](https://github.com/Simone-Alghisi/projectSe2group06/actions) of the project.

For security reasons confidential contents are included in [GitHub Secrets](https://docs.github.com/en/free-pro-team@latest/actions/reference/encrypted-secrets). 

## Repository organization

We focused a lot on defining a project structure in a way it is easily maintainable and modular enough for our needs.

* `lib` contains the Typescript files for the API implementations
  * `common` contains classes and interfaces a class can extend to have default methods to implement or to use
  * `controllers` contains the classes which implement the basic behavior of the API routes when called
  * `middlewares` contains middlewares that filter out the API requests in order to manage all the possible errors and return the corresponding HTTP status code 
  * `models` contains the MongoDB data model representation of the objects used in the application
  * `routes` contains the routes of a specific resource, provided with the link and the HTTP verb, associated with the corresponding middlewares and the controller methods
  * `services` contains the intermediate class that communicates with the model and the database to perform operations on resources
* `public` contains the files of the frontend web application which communicates with the backend using the provided API 
  * `css` contains the CSS stylesheets
  * `js` contains the JavaScript files used for performing the fetch requests
    * `plugins` contains the JavaScript files for frontend plugins
* `spec` contains the tests with regard to the backend API. The structure is the same as the `lib` folder.

The API documentation using [OpenAPI 3.0](https://swagger.io/docs/specification/about/) is written in [`oas3.yaml`](https://github.com/Simone-Alghisi/projectSe2group06/blob/master/oas3.yaml) file, located in root directory of the project folder.

## Implementation choices

### Backend

* We decided to use [`TypeScript`](https://www.typescriptlang.org/) for developing the backend of the application
* We decided to return the `JWT` access token and refresh token as JSON even though we are aware of the fact that using cookies with the `HttpOnly` and the `secure` flag would be more secure way to do it (this kind of method is not secure: an instance of the Open ID Connect Protocol should be implemented instead). We do not use cookies because they usually require a state to be stored on the server, thus we would have broken `RESTful` best practices. Due to the fact that our time was limited we decided to focus more on applying the RESTful principles learned during the course. 

### Frontend

* We decided to use the `JQuery` JavaScript library to develop the frontend scripts
* We decided to use the `Bootstrap` and `Semantic UI` CSS frameworks for the style of the web pages
* As the aim of the project is to create a RESTful web service, all requests to it have been implemented with a `fetch` request.

## Branching strategy

We decided to use feature branches to work on new features. 

After the feature is complete, we proceed to merge the feature back to master branch.
If the feature will affect all the other team members' work (e.g. the restyling of a common class) or if the content changed is very little, we decided to work directly on the master branch.

A graphical representation of the branches we used, is the following: 

[[images/branching_strategy.png]]

<!---
![SE2 Architecture](images/branching_strategy.png)
-->

### Developer team

|  Name    |  Surname   |     Github          |  Matricola |
| :-----:  | :--------: | :-----------------: | :--------: |
| Emanuele | Beozzo     | `emanuelebeozzo`    | **201637** |
| Massimo  | Rizzoli    | `massimo-rizzoli`   | **202691** |
| Samuele  | Bortolotti | `samuelebortolotti` | **201647** |
| Simone   | Alghisi    | `Simone-Alghisi`    | **202077** |

## Definition of Done:

We have decided that the implementation of a user story is defined as finished when: 

* Code is adequately commented
* Code is tested with test cases
* Code is reviewed/tested by another member of the team
* Documentation is written and reviewed
* Code is committed and merged into the distributed version control system

### Ideal weekly organization

Having considered the lessons and commitments of taking other courses, we have defined the following tables

#### Organization for the first sprint

Table: Hours per week per team member (Sprint #1)

|  Lunedì  |  Martedì  |  Mercoledì  |  Giovedì  |  Venerdì  |  Sabato  |  Domenica  |
| :------: | :------:  | :---------: | :-------: | :-------: | :------: | :--------: |
|    2     |    1      |      3      |    1      |     3     |    4     |      4     |

#### Organization for the second sprint

Table: Hours per week per team member (Sprint #2)

|  Lunedì  |  Martedì  |  Mercoledì  |  Giovedì  |  Venerdì  |  Sabato  |  Domenica  |
| :------: | :------:  | :---------: | :-------: | :-------: | :------: | :--------: |
|    2     |    1      |      3      |    1      |     3     |    4     |      4     |

### Hours we have planned to invest

#### In the first sprint 

|  Expected  |  Actual  |
| :--------: | :------: |
|    151     |   150    |

#### In the second sprint

|  Expected  |  Actual  |
| :--------: | :------: |
|    103     |   141    |

#### With a total of

|  Expected  |  Actual  |
| :--------: | :------: |
|    254     |   291    |

## RESTful API endpoints

* `/api/v1/yourself`
* `/api/v1/login`
* `/api/v1/communications`
* `/api/v1/users`
* `/api/v1/users/:id/communications`
* `/api/v1/classes`
* `/api/v1/classes/:id/grades`

### API versioning

We have considered developing a new version of the APIs already defined in the first sprint, however since we were satisfied with the REST methods developed,
we have not changed them in the second sprint. We also decided to continue with the first version also for the APIs of the second sprint because they were all new implementations.

### HTTP verbs used

We used the following HTTP verbs

* `(C) - POST` to create a resource 
* `(R) - GET` to read a resource
* `(U) - PATCH` to update a resource
* `(D) - DELETE` to delete a resource

We decided to use `PATCH` instead of `PUT` to update a resource because the second one is mainly used to completely override a resource (as stated in the REST philosophy), so all the fields should always be specified, instead we wanted to change only some of them. Moreover, `PUT` has the side effect of creating a new resource if the one specified from the client does not exist: given the fact that `POST` is responsible of the creation of resources in the Web Application and, in our opinion, it's safer to let the DB decide the resource ID, we decided to use `PATCH`.

For further information see the following link to the [`RFC5789`](https://tools.ietf.org/html/rfc5789).

The following verbs are also available everywhere and they do not apply to any resource at all

* `OPTIONS` to find out what are the supported HTTP verbs by the web service
* `HEAD` to fetch only the header information about the resource.

## Sprints
* [[Sprint #1|Sprint1]]
* [[Sprint #2|Sprint2]]
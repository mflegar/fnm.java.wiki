# System architecture

We chose the **client-server architecture** for our application to achieve a clear division of responsibilities: _**the client (React)**_ handles the presentation layer, while _**the server (Spring)**_ manages the business logic and data access. 

![Slika1](https://github.com/user-attachments/assets/55ddce62-3a4c-4250-8817-03980411868e)

### Explanation of the architecure's graph: 

**USER**:

* The process starts with the USER, who interacts with the system via a browser or mobile app.
  They send requests using HTTP/HTTPS to the frontend, which represents the user interface.

**FRONTEND (CLIENT)**:

* The FRONTEND (or CLIENT) is responsible for rendering the user interface. It receives **HTTP** requests from the user and is responsible for displaying 
  data, interacting with the backend, and managing the user experience. Communication from the frontend to the backend would be done using **REST API**, 
  which provide a way for the frontend to request and send data.

**BACKEND**:

* The BACKEND (server-side) is responsible for handling the business logic, processing requests from the frontend, and ensuring the system works  
  correctly. The backend handles requests from the frontend and performs operations such as authentication, data processing, or any other business- 
  related tasks.

**DATABASE**:

* The DATABASE stores the application's data. The backend interacts with the database to retrieve, store, and update data as needed, using database 
  queries.

### **Data Flow**:

The flow begins with the **USER** interacting with the frontend through HTTP/HTTPS.
The **FRONTEND** sends requests to the backend via REST API, asking for data or submitting information.
The **BACKEND** processes the request, performs necessary logic, and may need to fetch or update data in the database.
Finally, the **DATABASE** responds to the backend with the requested data or acknowledgment of data changes. The backend then sends the appropriate response back to the frontend, which updates the user interface accordingly.

### **Main components of subsystems:**

![Slika3](https://github.com/user-attachments/assets/ed010365-7b07-4a4b-ad0a-fcabb78caff3)

### MVC:

In our application, we are going to use _**MVC**_ concept.

A characteristic of the MVC is the independent development of individual parts of the application, which results in simpler testing as well as simple development and addition of new properties to the system.

![MVC](https://github.com/user-attachments/assets/c89e34bd-af86-43f4-bbbd-416239035343)

_**The model**_ is the central component of the system. It represents dynamic data structures, independent of the user interface. It directly manages data, logic and rules of the application. Receives input data from the controller.

_**View**_ represents data display.

_**Controller**_ receives inputs and adjusts them for passing to model and view. It manages user requests and, based on them, performs further interaction with other system elements.

### Technologies:

In our application we are going to use:

* _**React**_ technology for frontend
* _**Spring**_ framework for backend
* _**PostgreSQL**_ for database




# Database



## Database description 
### user

The `user` table contains all essential information about application users. It includes attributes such as user ID, email, role, name, and surname. This entity has a One-to-Many relationship with the `expense` entity via `userID`, a One-to-Many relationship with the `task` entity via `userID`, and a One-to-Many relationship with the `project_proposal` entity via `userID`.

| attribute         | Type of Data          | variable description           |
| :-------------    | :---------------------| :------------------------------|
| **userID**           | INT                   | unique user identifier         |
| email             | VARCHAR               | user email                     |
| role              | VARCHAR               | user role                      |
| name              | VARCHAR               | user name                      |
| surname           | VARCHAR               | user surname                   |

---

### institution

The `institution` table contains information about institutions associated with users. It includes attributes such as institution ID, institution name, and website link. This entity has a One-to-Many relationship with the `user` entity via `userID`.

| attribute         | Type of Data | variable description                            |
| :---------------- | :----------- | :---------------------------------------------- |
| **institutionID**  | INT          | unique institution identifier                   |
| name              | VARCHAR      | name of the institution                         |
| link              | VARCHAR      | link to the website of the institution          |
| _userID_           | INT (FK)     | reference to the unique identifier of a user    |

---

### joins

The `joins` table links users to institutions, representing relationships between them. It contains the attributes `userID` and `institutionID`, which are foreign keys referring to the `user` and `institution` tables.

| attribute       | Type of Data | variable description                            |
| :-------------- | :----------- | :---------------------------------------------- |
| _userID_       | INT (FK)     | reference to the unique identifier of a user    |
| _institutionID_   | INT (FK)     | reference to the unique identifier of an institution |

---

### expense

The `expense` table records expenses associated with users and projects. It includes attributes such as `expenseID`, `description`, `cost`, `userID`, and `projectID`. Each expense is linked to a specific user and project.

| attribute       | Type of Data | variable description                            |
| :-------------- | :----------- | :---------------------------------------------- |
|**expenseID**     | INT          | unique expense identifier                       |
| description     | VARCHAR      | description of the expense                      |
| cost            | DECIMAL      | cost of the expense                             |
| _userID_         | INT (FK)     | reference to the unique identifier of a user    |
| _projectID_    | INT (FK)     | reference to the unique identifier of a project |

---

### project

The `project` table describes projects in the system. It includes attributes such as `projectID`, `name`, `start_time`, and `proposalID`. This entity has a One-to-Many relationship with the `task` entity via `projectID` and is related to `project_proposal` through `proposalID`.

| attribute       | Type of Data | variable description                            |
| :-------------- | :----------- | :---------------------------------------------- |
| **projectID**     | INT          | unique project identifier                       |
| name            | VARCHAR      | name of the project                             |
| startTime       | TIMESTAMP     | starting time of the project                    |
| _proposalID_     | INT (FK)     | reference to the unique identifier of a proposal |

---

### task

The `task` table describes tasks associated with projects and assigned to users. It includes attributes such as `taskID`, `projectID`, `description`, and `userID`.

| attribute       | Type of Data | variable description                            |
| :-------------- | :----------- | :---------------------------------------------- |
| **taskID**     | INT          | unique task identifier                          |
| _projectID_       | INT (FK)     | reference to the unique identifier of a project |
| description     | VARCHAR      | description of the task                         |
| _userID_       | INT (FK)     | reference to the unique identifier of a user    |

---

### project_proposal

The `project_proposal` table describes proposals associated with projects and institutions. It includes attributes such as `proposalID`, `attachment`, `title`, `userID`, and `institutionID`. This entity represents project proposals and their association with specific users and institutions.

| attribute       | Type of Data | variable description                            |
| :-------------- | :----------- | :---------------------------------------------- |
| **proposalID**    | INT          | unique proposal identifier                      |
| attachment      | BLOB         | file attachment associated with the proposal    |
| title           | VARCHAR      | title of the project proposal                   |
| _userID_          | INT (FK)     | reference to the unique identifier of a user    |
| _institutionID_ | INT (FK)     | reference to the unique identifier of an institution |


## Database diagram
![image (8)](https://github.com/user-attachments/assets/98258226-3b3b-4d66-88ba-a63794e394a4)

![slika](https://github.com/mflegar/fnm.java/blob/ap/DatabaseDiagram.png)


# Class Diagram

It is necessary to provide a class diagram with an accompanying description. For clarity, the diagram can be split into multiple parts, but they must be grouped according to similar levels of abstraction and related functionalities.

## Part 1 of the Revision

In the first project submission, you need to provide a fully developed class diagram related to the generic functionality of the system. Other functionalities should be conceptually outlined in a diagram containing the following components: class names, method names and access types (e.g., public, protected), class attribute names, and the relationships between classes.

## Part 2 of the Revision

In the second project submission, the class diagram and descriptions must match the actual state of implementation.

---

# State Diagram

## Part 2 of the Revision

A state diagram must be included along with its description. A single state diagram showing a significant part of the system’s functionality is sufficient. For example, states of the user interface and the flow of a key system functionality would be significant, while registration and login processes are not.

---

# Activity Diagram

## Part 2 of the Revision

An activity diagram with an accompanying description must be provided. The activity diagram should illustrate a significant part of the system.

---

# Component Diagram

## Part 2 of the Revision

A component diagram with an accompanying description must be provided. The component diagram should show the structure of the entire application.

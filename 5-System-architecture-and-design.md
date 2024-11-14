## Description of the architecture
We chose the **client-server architecture** for our application to achieve a clear division of responsibilities: _**the client **_  which handles the presentation layer and _**the server**_ that manages the business logic and data access. 

![Architecture](https://github.com/user-attachments/assets/41615d65-9477-46e5-abaf-f8523391d7b3)

### **Information flow**:  
Infromation flow begins with the **USER** who interacts with the frontend through HTTP/HTTPS.
The **FRONTEND** sends requests to the backend via REST API, asking for data or submitting information.
The **BACKEND** processes the request, performs necessary logic, and may need to fetch or update data in the database.
Finally, the **DATABASE** responds to the backend with the requested data or acknowledgment of data changes. The backend then sends the appropriate response back to the frontend, which updates the user interface accordingly.

### **Network protocols**:
1  **HTTP**:
In our system, we use **HTTP** as the main network protocol for communication between the client (frontend) and server (backend) part of the application.  It is suitable for the classic client-server model, where the client sends requests and the server responds with the requested information or operation status.

2  **REST API**:
REST API is used to establish communication between frontend and backend components. It is an architectural style for designing HTTP-based web services. The choice of the REST API is based on its ease of use, scalability and the ability to work with different HTTP methods (GET, POST, PUT, DELETE) that enable data manipulation in the system.

### **Description of layers**:

* The **FRONTEND** (or CLIENT) is responsible for rendering the user interface. It receives **HTTP** requests from the user and is responsible for displaying 
  data, interacting with the backend, and managing the user experience. Communication from the frontend to the backend is done using **REST API**, 
  which provide a way for the frontend to request and send data. 
> Technology: _**React**_

* The **BACKEND** (or SERVER-SIDE) is responsible for handling the business logic, processing requests from the frontend, and ensuring the system works  
  correctly. The backend handles requests from the frontend and performs operations such as authentication, data processing, or any other business- 
  related tasks.
> Technology: _**Spring**_

* The **DATABASE** stores the application's data. The backend interacts with the database to retrieve, store, and update data as needed, using database 
  queries.
> Technology: _**PostgreSQL**_

![Slika3](https://github.com/user-attachments/assets/ed010365-7b07-4a4b-ad0a-fcabb78caff3)

### MVC:

In our application, we are going to use _**MVC**_ concept.

A characteristic of the MVC is the independent development of individual parts of the application, which results in simpler testing as well as simple development and addition of new properties to the system.

![MVC](https://github.com/user-attachments/assets/c89e34bd-af86-43f4-bbbd-416239035343)

_**The model**_ is the central component of the system. It represents dynamic data structures, independent of the user interface. It directly manages data, logic and rules of the application. Receives input data from the controller.

_**View**_ represents data display.

_**Controller**_ receives inputs and adjusts them for passing to model and view. It manages user requests and, based on them, performs further interaction with other system elements.

# Database



## Database description 
### actor

The `actor` table contains all essential information about application users. It includes attributes such as actor ID, email, role, name, and surname. This entity has a One-to-Many relationship with the `expense` entity via `actorID`, a One-to-Many relationship with the `task` entity via `actorID`, and a One-to-Many relationship with the `project_proposal` entity via `actorID`.

| attribute         | Type of Data          | variable description           |
| :-------------    | :---------------------| :------------------------------|
| **actorID**           | INT                   | unique user identifier         |
| actorEmail             | VARCHAR               | user email                     |
| actorRole              | VARCHAR               | user role                      |
| actorName              | VARCHAR               | user name                      |
| actorSurname           | VARCHAR               | user surname                   |

---

### institution

The `institution` table contains information about institutions associated with users. It includes attributes such as institution ID, institution name, and website link. This entity has a One-to-Many relationship with the `actor` entity via `actorID`.

| attribute         | Type of Data | variable description                            |
| :---------------- | :----------- | :---------------------------------------------- |
| **institutionID**  | INT          | unique institution identifier                   |
| institutionName              | VARCHAR      | name of the institution                         |
| institutionLink              | VARCHAR      | link to the website of the institution          |
| _actorID_           | INT (FK)     | reference to the unique identifier of a user    |

---

### joins

The `joins` table links users to institutions, representing relationships between them. It contains the attributes `actorID` and `institutionID`, which are foreign keys referring to the `actor` and `institution` tables.

| attribute       | Type of Data | variable description                            |
| :-------------- | :----------- | :---------------------------------------------- |
| _actorID_       | INT (FK)     | reference to the unique identifier of a user    |
| _institutionID_   | INT (FK)     | reference to the unique identifier of an institution |

---

### expense

The `expense` table records expenses associated with users and projects. It includes attributes such as `expenseID`, `description`, `cost`, `actorID`, and `projectID`. Each expense is linked to a specific user and project.

| attribute       | Type of Data | variable description                            |
| :-------------- | :----------- | :---------------------------------------------- |
|**expenseID**     | INT          | unique expense identifier                       |
| description     | VARCHAR      | description of the expense                      |
| expense_cost            | DECIMAL      | cost of the expense                             |
| _actorID_         | INT (FK)     | reference to the unique identifier of a user    |
| _projectID_    | INT (FK)     | reference to the unique identifier of a project |

---

### project

The `project` table describes projects in the system. It includes attributes such as `projectID`, `projectName`, `start_time`, and `proposalID`. This entity has a One-to-Many relationship with the `task` entity via `projectID` and is related to `project_proposal` through `proposalID`.

| attribute       | Type of Data | variable description                            |
| :-------------- | :----------- | :---------------------------------------------- |
| **projectID**     | INT          | unique project identifier                       |
| projectName            | VARCHAR      | name of the project                             |
| startTime       | TIMESTAMP     | starting time of the project                    |
| _proposalID_     | INT (FK)     | reference to the unique identifier of a proposal |

---

### task

The `task` table describes tasks associated with projects and assigned to users. It includes attributes such as `taskID`, `projectID`, `description`, and `actorID`.

| attribute       | Type of Data | variable description                            |
| :-------------- | :----------- | :---------------------------------------------- |
| **taskID**     | INT          | unique task identifier                          |
| _projectID_       | INT (FK)     | reference to the unique identifier of a project |
| description     | VARCHAR      | description of the task                         |
| _actorID_       | INT (FK)     | reference to the unique identifier of a user    |

---

### project_proposal

The `project_proposal` table describes proposals associated with projects and institutions. It includes attributes such as `proposalID`, `attachment`, `title`, `actorID`, and `institutionID`. This entity represents project proposals and their association with specific users and institutions.

| attribute       | Type of Data | variable description                            |
| :-------------- | :----------- | :---------------------------------------------- |
| **proposalID**    | INT          | unique proposal identifier                      |
| attachment      | BLOB         | file attachment associated with the proposal    |
| title           | VARCHAR      | title of the project proposal                   |
| _actorID_          | INT (FK)     | reference to the unique identifier of a user    |
| _institutionID_ | INT (FK)     | reference to the unique identifier of an institution |


## Database diagram
![image (11)](https://github.com/user-attachments/assets/717d144e-0b8e-4298-9700-1954b9f2244b)
![image (10)](https://github.com/user-attachments/assets/878399cc-fa99-4a36-8ef9-1e04d265bc3c)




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

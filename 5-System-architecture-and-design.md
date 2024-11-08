_dio 1. revizije_

Potrebno je opisati stil arhitekture te identificirati: podsustave, preslikavanje na
radnu platformu, spremišta podataka, mrežne protokole, globalni upravljački tok i sklopovskoprogramske
zahtjeve. Po točkama razraditi i popratiti odgovarajućim skicama:
*  izbor arhitekture temeljem principa oblikovanja pokazanih na predavanjima (objasniti
zašto ste baš odabrali takvu arhitekturu)
*  organizaciju sustava s najviše razine apstrakcije (npr. klijent-poslužitelj, baza podataka,
datotečni sustav, grafičko sučelje)
* organizaciju aplikacije (npr. slojevi frontend i backend, MVC arhitektura)


1 The architecture we have chosen for our application is a client-server architecture. There is several reasons for our choice:
**Supporting multiple user roles**: The client-server architecture allows different users, in our case: researchers, project managers, institution leaders, administrators, to access the application and its functions at different levels.
**Data security**: Since the application includes sensitive data (e.g., expenses), it is important for our server to centralize access control.
**Modularity and scalability**: This architecture allows easy scaling of application components, such as adding new functionalities or increasing the number of users.

2 System organization from the highest level of abstraction

A high level of abstraction includes the following components:
**Client**: User devices (e.g. computers, tablets, mobile phones) with browsers that access the application via the Internet.
**Server**: The backend part that processes client requests, communicates with the database, and executes business logic. Here will be a server-side application which is responsible for data management, authentication, authorization and sending notifications.
**Database**: Centralized data repository in which information about users, institutions, projects, costs, etc. is kept.

3 Application organization
For organizing the application, we are going to use the MVC (Model-View-Controller) architecture on the backend side, as it ensures a good separation of business logic, data access, and presentation. The application will consist of the following layers:

**Frontend**: We are going to use React platform for creating frontend. Here, users will view their data, receive notifications, and send requests to the server.
**Backend**: The server is divided into three main parts according to the MVC model:
* Model: Defines the data structure and connects to the database.
* View: Dynamic views in EJS (Embedded JavaScript) or similar technology, allowing data to be displayed on the page.
* Controller: The business logic that processes client requests, interacts with models, and responds to the client with the appropriate view or status.

4 As for subsystems, in our case, we could divide them into the following components:

**Authentication and Authorization**: Includes registration, login, and user rights management using OAuth2 or another protocol.
**Project Management**: Opening new projects, task assignment, progress tracking, and result testing.
**Communication and Notifications**: Notification system between users (e.g., notifications for request approvals, task assignments).
**Cost Management and Reporting**: Managing project expenses, with the option to export cost data to PDF format.
**External Database Search**: Connecting with arXiv or PubMed databases to search for research papers.

5 Hardware and Software Requirements

**Client-Side Requirements**: The application must be responsive and optimized for use across various devices (desktops, tablets, mobile phones).
Tools and Frameworks:
**Backend**: Node.js with Express.
**Frontend:** HTML, CSS, JavaScript (React).
**Database**:PostgreSQL.
**Authentication**: OAuth2 for secure access to the application.

6 The data repository consists of:
* PostgreSQL database: To store user data, information about institutions, projects and costs.
* Documentation: GitHub wiki for application documentation.
* Application files: Code version on GitHub for version control.
Client-server architecture diagram:
                +-------------------+
                |                   |
                |      User         |
                |                   |
                |-------------------|
                        |
                        | HTTP/HTTPS
                        |
                +-------------------+
                |      Frontend     |
                |      (React)      |
                +-------------------+
                        |
                        | REST API / WebSockets
                        |
                +-------------------+
                |      Backend      |
                |     (Spring)      |
                +-------------------+
                        |
                        | Database Queries
                        |
                +-------------------+
                |   Database        |
                |   (PostgreSql)    |
                +-------------------+

Main components of our application:

+--------------------------------------------------+
|                     Frontend                     |
|--------------------------------------------------|
|    UI component for registration/login           |
|    UI component for project management           |
|    UI component for notifications                |
|    UI component for research paper search        |
+--------------------------------------------------+
                        |
                        |
                  +--------------------+
                  |      Backend       |
                  |--------------------|
                  | authentication     |
                  | project management |
                  | notification system|
                  | expense management |
                  +--------------------+
                        |
                        |
                  +--------------------+
                  |     Database       |
                  |--------------------|
                  | users              |
                  | institutions       |
                  | projects           |
                  | expenses           |
                  +--------------------+



+-------------------+          +------------------+          +--------------------+
|       View        |          |    Controller    |          |       Model        |
|-------------------|          |------------------|          |--------------------|
| HTML / EJS /      | <-------> | Request         | <------->| Database access    |
| React component   |          | handling         |          | Users, Projects,   |
|                   |          | model invocation |          | Expenses           |
+-------------------+          +------------------+          +--------------------+

# Baza podataka

Potrebno je opisati koju vrstu i implementaciju baze podataka ste odabrali, glavne
komponente od kojih se sastoji i slično.

## Opis tablica
Svaku tablicu je potrebno opisati po zadanom predlošku. Lijevo se nalazi točno ime varijable
u bazi podataka, u sredini se nalazi tip podataka, a desno se nalazi opis varijable.
Označite primarni ključ i strani ključ.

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
| start_time      | DATETIME     | starting time of the project                    |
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
![slika](https://github.com/mflegar/fnm.java/blob/ap/DatabaseDiagram.png)

U ovom potpoglavlju potrebno je umetnuti dijagram baze podataka. Primarni i strani
ključevi moraju biti označeni, a tablice povezane. Bazu podataka je potrebno normalizirati.
Podsjetite se kolegija ”Baze podataka”.


#Dijagram razreda

Potrebno je priložiti dijagram razreda s pripadajućim opisom. Zbog preglednosti je
moguće dijagram razlomiti na više njih, ali moraju biti grupirani prema sličnim razinama
apstrakcije i srodnim funkcionalnostima.

_dio 1. revizije_

Prilikom prve predaje projekta, potrebno je priloˇziti potpuno razraden dijagram razreda
vezan uz generičku funkcionalnost sustava. Ostale funkcionalnosti trebaju biti
idejno razrađene u dijagramu sa sljedećim komponentama: nazivi razreda, nazivi metoda
i vrste pristupa metodama (npr. javni, zaštićeni), nazivi atributa razreda, veze i
odnosi između razreda.

_dio 2. revizije_

Prilikom druge predaje projekta dijagram razreda i opisi moraju odgovarati stvarnom
stanju implementacije

# Dijagram stanja

_dio 2. revizije_

Potrebno je priložiti dijagram stanja i opisati ga. Dovoljan je jedan dijagram stanja
koji prikazuje značajan dio funkcionalnosti sustava. Na primjer, stanja korisničkog
sučelja i tijek korištenja neke ključne funkcionalnosti jesu značajan dio sustava, a registracija
i prijava nisu.

# Dijagram aktivnosti

_dio 2. revizije_

Potrebno je priložiti dijagram aktivnosti s pripadajućim opisom. Dijagram aktivnosti
treba prikazivati značajan dio sustava.

# Dijagram komponenti

_dio 2. revizije_

Potrebno je priložiti dijagram komponenti s pripadajućim opisom. Dijagram komponenti
treba prikazivati strukturu cijele aplikacije.





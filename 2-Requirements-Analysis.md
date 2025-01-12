# Functional Requirements

| Request ID | Description | Priority | Source | Acceptance criteria |
|------------|-------------|----------|--------|---------------------|
| F-001 |**Registration** -> Registration is done through the oAuth2 system. There is a login button displayed on the screen.| High | Stakeholder request |By registering, the user is connected to his github account in the further course of the application.|
| F-002 |**Join an institution** -> There is a button "Join Institution" displayed on the screen, clicking on which the user (researcher) is shown the institutions in which he is not yet present. If he wants, he can request access to the institution by selecting the institution and clicking on the "Submit to Join" button.| Medium | Stakeholder request| If the user decides to join the institution, the owner of that institution receives a notification in the form: "accept" or "reject".| 
| F-003 |**Creating new institution** -> There is a button "Create Institution" displayed on the screen, clicking on which the user is shown the form that needs to be filled in with the appropriate data in order for the institution to be created. | Medium | Stakeholder request | Upon creation, the institution is saved in the database, and data about that institution can later be found at the following route: /institution/:name. Therefore, each institution will have its own page.|
| F-004 |**Viewing all institution expenses** -> There is "Institution expenses" button displayed on the screen on the /institution/:name route. By clicking on it, there are all expenses of the certain institution shown on the screen. | Medium | Stakeholder request | Access to this step is provided only to the owner of the institution. |
| F-005 |**Generating PDF for institution expenses** -> There is "Generate PDF" button displayed on the screen on the /institution/:name route. By clicking on it, there are all expenses of the certain institution printed as PDF document. | Medium | Stakeholder request | Access to this step is provided only to the owner of the institution. |
| F-006 |**Changing the state of the project** -> There is a menu of states in which the project can be placed, displayed on the "Institution dashboard" component on the /institution/:name route. Clicking on the button "Save State", selected state is saved. | Medium | Stakeholder request | Access to this step is provided only to the owner of the institution to which the project belongs.|
| F-007 |**Generating PDF for project's expenses** -> This option is displayed on the "Institution dashboard" component on the /institution/:name route.  | Medium | Stakeholder request | Access to this step is provided only to the owner of the institution to which the project belongs.|
| F-008 |**Join a project** -> There is "Join project" button shown on the screen, clicking on which the user is shown all projects of the institution he accessed. If he wants, he can request access to the project by selecting the project and clicking on the "Submit to Join" button.| Medium |Stakeholder request| If the user decides to join the project, the owner of that project (project leader) receives e-mail in the form: "accept" or "reject".| 
| F-009 |**Creating project** -> There is a "New project" button shown on the screen, clicking on which the user is shown the form that needs to be filled in with the appropriate data in order for the project to be created.| Medium | Stakeholder request |If the user decides to create the project,the owner of the institution within which it is located receives a notification in the form: "accept" or "reject".If the creation is accepted, the project gets its own page on the following route: /:name/:projectName.| 
| F-010 |**Add expense** -> There is "Add expense" button shown on the /:name/:projectName route. At the click of a button, the user can add a cost to selected project. | Medium | Stakeholder request | This request can be executed by all users. |
| F-011 |**Searching Arxiv database** -> There is "Search" button displayed on the /:name/:projectName route, clicking on which the user can search this database by specific categories. | Medium | Stakeholder request | This request can be executed by all users.|
| F-012 |**Viewing tasks** -> There is "Tasks" category on the /:name/:projectName route, clicking on which the user can see tasks for each person on the project. | High | Stakeholder request | Access to this step is provided only to the project leader. |
| F-013 |**Assigning tasks** -> There is "Add new task" button shown within "Tasks" category , clicking on which the user can add new task for each person working on the project. | High | Stakeholder request | Access to this step is provided only to the project leader. |
| F-014 |**Ending tasks** -> There is "End Task" button shown within "Tasks" category, clicking on which the task is marked as done. | Medium | Stakeholder request | Access to this actionis possible for both: the project leader and the researcher. |


# Other Requirements

| Request ID | Description | Priority |
|------------|-------------|----------|
| NF-001     | The application should ensure the confidentiality, integrity, and availability of user data. | High |
| NF-002     | The application should be easy to use for all intended users. | High |
| NF-003     | The application should be able to handle a large number of users and projects without compromising performance. | High |
| NF-004     | The application should respond quickly to user interactions and load times should be minimized. | High |
| NF-005     | The application should be reliable, users should be able to use it without expecting crashes and errors and in case they do happen, data should not be lost. | High |

# Stakeholders

**Institution leader**

* Role: Responsible for the decision to approve or reject projects, overseeing the costs of all projects.
* Interests: Practical overview of all projects and simple cost control tools.

**Researchers**

* Role: Users of the application who work on research projects. They propose new projects and execute tasks. They are the majority of the application's
  users.
* Interests: Easy and quick access to collaboration tools and a straightforward project overview.

**Team leader**

* Role: Responsible for assigning tasks within the team.
* Interests: Simple and practical overview of the project and tasks assigned in real-time and potential costs.

**Quality assurance engineers**

* Role: Testing models and AI algorithms of the project.
* Interests: Reliable testing tools.

**System administrator**

* Role: Maintains the application.
* Interests: Application security and performance improvement.

**Investors**

* Role: Provide funding for the project.
* Interests: Monitoring project costs and results.

**External research databases**

* Role: Provide insight into relevant research papers.
* Interests: Proper connection to the database and access to content important for the project.

**Application development team**

* Role: The team developing the application.
* Interests: Clear tasks.

**End users**

* Role: Individuals who use the results obtained from the project.
* Interests: A quality project that has undergone testing.

# Actors

A-1 **An unregistered user** (initiator) can:

* Register in the system as a researcher or the institution leader. (F-001)

A-2 **Researchers** (initiator) can:

* Log in to the system. (F-001)
* Join the desired institution by sending a request to the institution leader. (F-002)
* Create and enter a project proposal into the system. (F-003)
* Work on a specific task in the project.
* See an overview of the personal expenses incurred while working on their part of the project task. (F-007)
* Receive notifications related to tasks from the team leader. (F-005)

A-3 **Team leader** (initiator) can:

* Form a team by sending requests to join them. (F-004)
* Assign specific tasks to team members. (F-006)
* Track task statuses and project progress in real time.
* Monitor project costs. (F-007)
* Inform team members about changes and project status. (F-005)

A-4 **Institution leader** (initiator) can:

* Log in to the system. (F-001)
* Create their own institution using the appropriate form. (F-001)
* Approve or reject the project proposal sent by the researcher. (F-003)
* Record the total overview of the costs achieved by working on the project assignment. (F-007)

A-5 **Quality assurance engineer** can:

* Conduct testing for developed models and AI algorithms.

A-6 **System administrator** can:

* Create a report of total project costs in the form of a PDF document. (F-008)
* Set up and maintain user accounts and roles.

A-7 **External database of research work** can:

* Based on the result of the project, it gives an insight into similar works using the appropriate ones API.(F-009)

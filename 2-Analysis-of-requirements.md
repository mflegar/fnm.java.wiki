# Functional requirements

| Request ID | Description                                                                                         | Priority | Source                     | Acceptance criteria                                                                                        |
|-------------|-----------------------------------------------------------------------------------------------|-----------|---------------------------|---------------------------------------------------------------------------------------------------------------|
| F-001       | The system allows user to register using the appropriate form.                    | High     | Stakeholder request        | If the user is registered, he logs in using his personal data. Otherwise, during the registration, he uses e-mail and password.                 |
| F-002       | The system enables the creation of an institution using the appropriate form.                                        | High  |   Stakeholder request         | The user has to be the institution leader to be enable for doing this request. |
| F-003       | The system makes it possible to send a request for access to a specific institution.                          |High   |    Stakeholder request         |It is necessary that the user has the role of a researcher to perform this action.     |
| F-004       | Each researcher in the institution is enabled to submit their project idea to the institution leader.       |High     | Stakeholder request       | The institution manager approves only one proposal per specific field. |
| F-005       | The system enables to the team leader forming the team sending the appropriate forms to the researches.                      | High    | Stakehoulder request| The team should consist of a minimum of seven members.   |  
| F-006      | The system enables communication between the team leader and other members.              | High     | Stakeholder request        |                Team leader must have consistent communication with his team.|
| F-007      | The system enables the assignment of specific tasks to team members.                                     | High  |   Stakeholder request         | Members must receive assignements as soon as possible. |
| F-008       | The system enables tracking of project work expenses.                         |Medium   |   System status         |Each researcher can only see their own costs.    |
| F-009     | The system enables testing the result of the project.       |High     | Stakeholder request       | Testing is carried out when the project is completely finished. |
| F-010    | The system enables printing of costs in the form of a PDF document.     |Medium     |  The result of the project    | The institution leader must carefully monitor costs throughout the project. | 
| F-011   | The system enables searching of relevant works in an external database.     |Medium     |  The result of the project    | The base which we connect thematically must be related to our project. |
          

# Other requirements

| Request ID | Description                                                                                                                                          | Priority |
|-------------|-------------------------------------------------------------------------------------------------------------------------------------------------|-----------|
| NF-001      | The application should ensure the confidentiality, integrity, and availability of user data.                                                                      | High    |
| NF-002   | The application should be easy to use for all intended users.                                                                                                    | High    |
| NF-003 | The application should be able to handle a large number of users and projects without compromising performance. | High     |
| NF-004  | The application should respond quickly to user interactions and load times should be minimized.                                                                                  | High    |
| NF-005  | The application should be reliable, users should be able to use it without expecting crashes and errors and in case they do happen, data should not be lost.                                                       | High     |




# Stakeholders
**Institution management**
* Role: Responsible for the decision to approve or reject projects, overseeing the costs of all projects.
* Interests: Practical overview of all projects and simple cost control tools.

**Researchers**
* Role: Users of the application who work on research projects. They propose new projects and   execute tasks. They are the majority of the application's users.
* Interests: Easy and quick access to collaboration tools and a straightforward project overview


**Project Manager**
* Role: Responsible for assigning tasks within the team.
* Interests: Simple and practical overview of the project and tasks assigned in real-time and potential costs.

**Quality Assurance Engineers**
* Role: Testing models and AI algorithms of the project.
* Interests: Reliable testing tools.

**IT Administrator**
* Role: Maintains the application.
* Interests: Application security and performance improvement.

**Investors**
* Role: Provide funding for the project.
* Interests: Monitoring project costs and results.

**External Research Databases**
* Role: Provide insight into relevant research papers.
* Interests: Proper connection to the database and access to content important for the project.

**Application development team**
* Role: The team developing the application.
* Interests: Clear tasks.

**End Users**
* Role: Individuals who use the results obtained from the project.
* Interests: A quality project that has undergone testing.

# Actors
A-1 **An unregistered user** (initiator) can:
* Register in the system as a researcher or the institution leader. (F-001)

A-2 **Researchers** (initiator) can:
* Log in to the system. (F-001)
* Join the desired institution by sending a request to the institution leader. (F-003)
* Create and enter a project proposal into the system. (F-004)
* Work on a specific task in the project.
* Become a team leader. 
* See an overview of the personal expenses incurred while working on their part of the project task.
* Receive notifications related to tasks from the project manager (team leader). (F-006)

A-3 **Project manager** (initiator) can:
* Form a team of seven researchers by sending requests to join them. (F-005)
* Assign specific tasks to team members. (F-007)
* Track task statuses and project progress in real time.
* Monitor project costs.
* Inform team members about changes and project status. (F-006)

A-4 **The institution leader** (initiator) can:
* Log in to the system. (F-001)
* Create their own institution using the appropriate form. (F-002)
* Approve or reject the project proposal sent by the resereacher.
* If he accpets the project proposal, he declares the researcher who sent the proposal as the team leader.
* Record the total overview of the costs achieved by working on the project assignment.

A-5 **Quality assurance engineer** can:
* Conduct testing for developed models and AI algorithms.  (F-009)

A-6 **IT system administrator** can:
* Create a report of total project costs in the form of a PDF document. (F-010)
* Set up and maintain user accounts and roles.

A-7 **External base of research work** can: 
* Based on the result of the project, give an insight into similar works using the appropriate ones API.  (F-011)












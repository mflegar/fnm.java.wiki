# Functional requirements

| Request ID | Description                                                                                         | Priority | Source                     | Acceptance criteria                                                                                        |
|-------------|-----------------------------------------------------------------------------------------------|-----------|---------------------------|---------------------------------------------------------------------------------------------------------------|
| F-001       | An unregistered user can create his own account. During registration, the user chooses between two options of being a institution leader or a researcher. If a user chooses an institution leader, he proposes making a new institution to system administrator.                     | High     | Stakeholder request        | After registering, the user opens an application for further work, depending on which role he has chosen. If he registered as an institution leader, he gets a form to make his own institution.             |
| F-002       | If the user has the role of researcher, the application enables him access to a certain institution. A „join institution“ option is displayed with all institutions on the screen for the researcher to click on.                                      | High  |   Stakeholder request         | After the researcher has clicked on the option, the head of the institution receives a notification in the form of „accept the researcher“. After clicking on it, the researcher becomes a member of the institution. |
| F-003       | Each researcher in the institution has an option to submit their project idea. A text field with attachment option and a submit button are displayed.                        |High   |    Stakeholder request         |The head of the institution receives a notification message about the project idea. Accept and reject buttons are displayed.  |
| F-004       | If the project idea is accepted by the head of the institution, the researcher who sent the idea, becomes the team leader. Now, this person sends the appropriate messages to the researchers. |High     | Stakeholder request       | The researcher receives a message about joining the team with two buttons: accept or reject. |
| F-005       | Team leader and researchers communicate with notification system. | High    | Stakehoulder request| Team leader can send out notifications to researchers about a project task or a general message and researchers can respond to.   |  
| F-006      | The team leader assigns a specific task to each researcher. A text field and submit button are displayed.         | High     | Stakeholder request        |                The researcher receives a message about accepting the task with two buttons: accept or reject.|
| F-007      | Each researcher can input his own costs on the project.  Each team leader can view their expences for the project and institutun leader can veiw all expences for all projects.     | High  |   Stakeholder request         | The cost is displayed on the screen.|
| F-008       |There is a „Print“ or “Generate” button on the screen. It must be clicked by the head of institution or team leader.  |Medium   |   System status         |After clicking, the total cost is printed or generated as PDF file. Team Leader can only see his project and Head of institution can see all project expenses    |
| F-009     | All users have a search bar to search PubMed and ArhVix database.       |High     | Stakeholder request       | The application connects to the PubMed or arXiv database. The user is allowed to enter words and search their database, and results are displayed on screen |

          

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












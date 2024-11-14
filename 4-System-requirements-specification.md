# Use Case Diagrams

## Description of Use Cases
Functional requirements should be elaborated in the form of use cases.

### Recommendation:

## 1. High-Level Use Case Diagram of the Entire System
- This diagram presents the key functionalities of the system from the perspective of end-users.
- It serves as a "picture of the system"—the foundation for understanding the main goals of the project.
---

![1  High-Level Use Case Diagram of the Entire System](https://github.com/user-attachments/assets/a81b198a-8d70-4173-8d02-971d1e6cad91)

### UC6 - Proposing an Idea
* **Main Actor:** Researcher
* **Goal:** Propose a project idea to the institution manager
* **Participants:** Institution Manager, Database
* **Precondition:** User is logged in as a researcher, is a member of an institution, and the institution has a manager
* **Description of Basic Flow:**

> 1. Researcher selects the institution icon  
> 2. Researcher selects "propose a project to the institution"  
> 3. A text field appears with options to attach files and a "send" button  
> 4. By selecting "send," the proposal is sent to the institution manager  



---

### UC8 - Creating a Team
* **Main Actor:** Project Leader (Researcher who became the project leader)
* **Goal:** Create a team
* **Participants:** Database, Researchers
* **Precondition:** User is a team leader
* **Description of Basic Flow:**

> 1. Team leader selects "create team"  
> 2. Leader enters team name and additional information  
> 3. Leader selects "researchers of the institution" (all institution researchers are displayed)  
> 4. Leader sends requests to researchers to join the team  
---

### UC10 - Uploading a Model
* **Main Actor:** Project Leader
* **Goal:** Upload a model for QA testing
* **Participants:** Database, QA
* **Precondition:** Researchers have completed their tasks
* **Description of Basic Flow:**

> 1. Project leader selects the "test model" option  
> 2. Leader selects "attach" and uploads files  
> 3. Leader selects "submit for testing"  

 

---

### UC13 - Receiving Notifications
* **Main Actor:** Researcher
* **Goal:** View received messages
* **Participants:** Logged-in user
* **Precondition:** A logged-in user has sent a message, and both users belong to the same institution
* **Description of Basic Flow:**

> 1. Logged-in user selects the message icon  
> 2. Read and unread messages are displayed  

---

### UC14 - Viewing Active Tasks
* **Main Actor:** Researcher
* **Goal:** View active tasks
* **Participants:** Database
* **Precondition:** Project leader has assigned a task
* **Description of Basic Flow:**

> 1. Active tasks are visible to the researcher  
> 2. By clicking on them, the researcher can view all task details  

---

### UC15 - Viewing Completed Tasks
* **Main Actor:** Researcher
* **Goal:** View completed tasks
* **Participants:** Database
* **Precondition:** User is logged in as a researcher and has completed at least one task
* **Description of Basic Flow:**

> 1. Researcher selects "completed tasks"  
> 2. Researcher can see completed tasks; clicking on them shows all task details  
---

### UC17 - Assigning Tasks
* **Main Actor:** Project Leader
* **Goal:** Assign tasks to team members
* **Participants:** Team members, Database
* **Precondition:** Team has members
* **Description of Basic Flow:**

> 1. Leader selects "new task"  option.   
> 2. A form for creating a new task appears.
> 3. The project manager enters: task name, task description.
> 4. To complete the form project leader selects the "Assign" option, which displays the team members. 
> 5. By choosing a team member, the task is assigned to that member.   
> 6. After completing the form, the project leader selects "Finish Creating Task" option.

* **Description of Possible Deviations:**  
> 3.a Entered data is incorrect (there is an empty field)  
> 1. System notifies user of the error, and the user remains on the task creation form.  
> 2. User re-enters data.  

---

### UC18 - Sending Notifications to Team Members
* **Main Actor:** Team Leader
* **Goal:** Send notifications to team members
* **Participants:** Team members, Database
* **Precondition:** Team has members, user is the team leader
* **Description of Basic Flow:**

> 1. Team leader can view all team members  
> 2. By selecting one or more members, the leader can choose to send a notification  
---

### UC20 - Testing a Model
* **Main Actor:** Quality Assurance Engineer (QA)
* **Goal:** Test models
* **Participants:** Database
* **Precondition:** User is logged in as QA, and models are ready for testing
* **Description of Basic Flow:**

> 1. QA sees models ready for testing  
> 2. QA has the option to download models
> 3. After testing, the QA sends a notification to the project manager indicating whether the model passed the testing or not.

---

### UC28 - Finishing Active Tasks
* **Main Actor:** Researcher
* **Goal:** Finish Task
* **Participants:** Database
* **Precondition:** Researcher has an active task
* **Description of Basic Flow:**

> 1. Active tasks are visible to the researcher  
> 2. Researcher has the option to mark the task as completed 
> 3. The task is moved to completed tasks  

## 2. Use Case Diagram for Key Functionalities
- This includes more detailed diagrams related to specific functionalities, such as user login processes, data management, transaction processing, and so on.
- In the early stages of the project, it is essential to clearly define the core functionalities of the system. This allows for more precise planning, development, and the division of functionalities into smaller tasks.
---


---
![2   Key Functionalities](https://github.com/user-attachments/assets/2a8c8d39-f2fa-486c-8f57-67f540a1e6eb)

### UC3 - Creating an Institution
* **Main Actor:** Institution Manager
* **Goal:** Create an institution
* **Participants:** IT Administrator, Database
* **Precondition:** User is logged in as an institution manager
* **Description of Basic Flow:**

> 1. Institution manager selects "create institution"  
> 2. Manager enters required information  
> 3. System administrator approves or denies institution creation  

* **Description of Possible Deviations:**  
> 2.a Entered data is incorrect (e.g., already in use)  
> 1. System notifies user of the error  
> 2. User re-enters data  

---

### UC4 - Joining an Institution
* **Main Actor:** Researcher
* **Goal:** Join an institution
* **Participants:** Institution Manager, Database
* **Precondition:** User is logged in as a researcher, and an institution manager exists
* **Description of Basic Flow:**

> 1. Researcher selects the option to join an institution  
> 2. Researcher selects the institution they wish to join  
> 3. System sends a join request to the institution manager  

---

### UC5 - Approving Institution Membership
* **Main Actor:** Institution Manager
* **Goal:** Approve or deny a researcher’s request to join the institution
* **Participants:** Researcher who submitted the join request
* **Precondition:** User is logged in as an institution manager, researcher has submitted a request
* **Description of Basic Flow:**

> 1. Institution manager receives a notification about a new join request, with options to accept or deny  
> 2. Institution manager accepts or denies the request  
> 3. If accepted, researcher becomes a member of the institution  

---

### UC7 - Accepting or Rejecting an Idea
* **Main Actor:** Institution Manager
* **Goal:** Approve or reject a project idea
* **Participants:** Researcher who proposed the idea
* **Precondition:** User is logged in as an institution manager, researcher has proposed an idea
* **Description of Basic Flow:**

> 1. Institution manager receives a notification about a new proposal with options to accept or reject, and a text field for feedback  
> 2. Institution manager accepts or rejects the idea and sends a response  
> 3. If accepted, the researcher becomes the project leader  
---

### UC9 - Joining a Team
* **Main Actor:** Researcher
* **Goal:** Join a team
* **Participants:** Database
* **Precondition:** User is logged in as a researcher, and has received an invitation to join a team
* **Description of Basic Flow:**

> 1. Researcher selects "accept" or "decline" on the team invitation  
---

### UC22 - Approving Institution Creation
* **Main Actor:** Administrator
* **Goal:** Approve the creation of an institution
* **Participants:** Database
* **Precondition:** Institution manager has submitted a request to create an institution
* **Description of Basic Flow:**

> 1. Administrator sees the request for creating an institution  
> 2. Administrator either approves or rejects the request  

---

### UC23 - Reviewing Users
* **Main Actor:** Administrator
* **Goal:** Review users
* **Participants:** Database
* **Precondition:** There is a registered user
* **Description of Basic Flow:**

> 1. Administrator selects the option to review all users  
> 2. All users are displayed  
> 3. By selecting a user, all their details are shown  

---

### UC24 - Deleting a User
* **Main Actor:** Administrator
* **Goal:** Delete a user
* **Participants:** Database
* **Precondition:** There is a registered user
* **Description of Basic Flow:**

> 1. While reviewing a user, the administrator has the option to delete that user  

---

### UC25 - Reviewing Institutions
* **Main Actor:** Administrator
* **Goal:** Review institutions
* **Participants:** Database
* **Precondition:** An institution exists
* **Description of Basic Flow:**

> 1. Administrator selects the option to review all institutions  
> 2. By selecting an institution, details about that institution are displayed  

---

### UC26 - Deleting an Institution
* **Main Actor:** Administrator
* **Goal:** Delete an institution
* **Participants:** Database
* **Precondition:** An institution exists
* **Description of Basic Flow:**

> 1. While reviewing an institution, the administrator has the option to delete that institution  

## 3. Use Case Diagram for User Roles
- Identifies the main user actors and their interactions with the system.
- Defines different types of users and the functionalities they require.
- Ensures a better understanding of priorities and the specific needs of different user groups.

![Functionalities of the Administrator and QA](https://github.com/user-attachments/assets/c5edb6e2-b978-4326-9637-e9074cfcc9be)
![Functionalities of the Institution Manager](https://github.com/user-attachments/assets/88cec97d-0773-4f14-9bf1-628da199c27b)
![Functionalities of the Project Leader](https://github.com/user-attachments/assets/8c4d60d9-d47f-4d9f-ab69-3e2077b52277)
![Functionalities of the Researcher](https://github.com/user-attachments/assets/b419ad28-568a-470d-9ed7-8b0d865f65e9)
![Users](https://github.com/user-attachments/assets/22aeb161-6ff7-4973-b71a-441fd6babd70)


## 4. Use Case Diagram for Core Business Processes
- Shows how the system supports the organization’s core business processes.
---
![4  Core Business Processes](https://github.com/user-attachments/assets/afc56d7a-ce37-434b-8923-de12029683c6)


### UC16 - Viewing All Project Expenses
* **Main Actor:** Project Leader
* **Goal:** View team expenses
* **Participants:** Database
* **Precondition:** The team has members
* **Description of Basic Flow:**

> 1. Leader selects "view all expenses"  
> 2. All team expenses are displayed along with two buttons: "Generate" and "Print"
> 3. "Generate" to create a PDF of the expenses and "Print" to print the expenses.
---

### UC19 - Sending Notifications to Institution Members
* **Main Actor:** Institution Manager
* **Goal:** Send notifications to institution members
* **Participants:** Institution members, Database
* **Precondition:** Institution has members, user is logged in as institution manager
* **Description of Basic Flow:**

> 1. Institution manager can view all institution members  
> 2. By selecting one or more members, manager sends a notification  
---

### UC27 - Viewing All Institution Expenses
* **Main Actor:** Institution Leader
* **Goal:** View Institution expenses
* **Participants:** Database
* **Precondition:** Institution ha project that team with members
* **Description of Basic Flow:**

> 1. Leader selects "view all expenses"  
> 2. All team expenses from all teams (from all projects) are displayed along with two buttons: "Generate" and "Print"
> 3. "Generate" to create a PDF of the expenses and "Print" to print the expenses.

---

### UC11 - Entering an Expense
* **Main Actor:** Researcher
* **Goal:** Enter a new expense
* **Participants:** Database
* **Precondition:** User is logged in as a researcher
* **Description of Basic Flow:**

> 1. Researcher selects "enter new expense"  
> 2. Researcher enters the value and description  

---

### UC12 - Viewing Personal Expenses
* **Main Actor:** Researcher
* **Goal:** View personal expenses entered
* **Participants:** Database
* **Precondition:** User is logged in as a researcher
* **Description of Basic Flow:**

> 1. Researcher selects "view expenses" 

## 5. Use Case Diagram for Critical Systems and Integrations
- Interactions of the system with external systems or integrations.
---
![5  Critical Systems and Integrations](https://github.com/user-attachments/assets/8ffaa081-a302-48ff-83b9-f681e71ff5c6)


### UC1 - Registration
* **Main Actor:** Unregistered User
* **Goal:** Create a user account
* **Participants:** Database
* **Precondition:** None
* **Description of Basic Flow:**

> 1. An unregistered user selects "Sign in with GitHub"  
> 2. The user enters the required information to sign in with GitHub 
> 3. The user fills out a form where they enter their role (institution manager or researcher), name and surname  
> 4. User receives a notification of successful registration  

* **Description of Possible Deviations:**  
> 2.a Entered information is already in use or invalid    
> 1. System notifies user of the error and keeps them on the same page  
> 2. User re-enters information  

> 3.a Entered information is already in use or invalid    
> 1. System notifies user of the error and keeps them on the same page  
> 2. User re-enters information  

---

### UC2 - Login
* **Main Actor:** Registered User
* **Goal:** Log into their account
* **Participants:** Database
* **Precondition:** User is registered
* **Description of Basic Flow:**

> 1. A registered user selects "Sign in with GitHub"  
> 2. The user enters the required information to sign in with GitHub  
> 3. User gains access to their account  

* **Description of Possible Deviations:**  
> 2.a Entered data is incorrect  
> 1. System notifies user of the error and keeps them on the login page  
> 2. User re-enters data  
---

### UC21 - Finding Related Works
* **Main Actor:** User
* **Goal:** Find related works
* **Participants:** Database, External Database
* **Precondition:** None
* **Description of Basic Flow:**

> 1. User selects a project for which they would like to find similar works
> 2. A search bar appears in which the researcher enters the title of a paper they wish to find similar papers for.   
> 2. External databases are searched, and related papers are displayed. 

---


















---




# Use Case Diagrams

![users_ucd](https://github.com/user-attachments/assets/ff4b9d27-f3c7-4b2f-8d61-48bba4d130b1)
![researcher_ucd](https://github.com/user-attachments/assets/f67a42b3-02f1-448c-80eb-aba519476ce2)
![rojectleader_ucd](https://github.com/user-attachments/assets/d6b3dea4-4ee6-43d1-9984-79f0117fbd3d)
![institutionmanager_ucd](https://github.com/user-attachments/assets/ceee15b7-f7d9-4529-9d2d-891c9ef407bd)
![admin_i_qa_ucd](https://github.com/user-attachments/assets/ea790117-898e-4017-96d4-b335e8a2bdb8)


# Sequence Diagrams

# Use Case 6 - Proposing an idea

The process enables a **Researcher** to submit a project proposal to an institution through a web application.
The process begins when the **Researcher** selects the institution icon, prompting the web application to display a list of options. After choosing an institution, the **Researcher** initiates the project proposal by selecting the option to propose a project, which displays a proposal form for the **Researcher** to fill out. Once the form is completed, the **Researcher** submits it through the application.
If the form is correctly filled out, the web application saves the proposal to the database and then sends it to the **Institution manager**. The institution manager receives a confirmation message indicating that the proposal was successfully received.
If the form is incomplete or contains errors, the web application displays an error message prompting the **Researcher** to correct the form and try again. This sequence ensures that only valid project proposals are saved and sent to the **Institution manager** for further review.


![Sekvencijski_UC6](https://github.com/user-attachments/assets/da7563dc-f5e0-4057-ba16-eae9a8987d4b)


# Use Case 11 - Entering expenses

The **Researcher** begins the process by initiating the entry of a new expense. The **Server** responds by providing an expense form to the **Researcher**, which includes fields for entering the expense value and description. The **Researcher** then fills in the value and description of the expense. Once the details are entered, the **Server** processes the data and saves the new expense entry into the database. After saving the new expense, the **Server** ensures that the updated list of the **Researcher's** expenses is retained for future reference. Finally, the **Server** retrieves the full list of all expenses and displays them to the **Researcher** for review.

![UC11-Enteringexpense](https://github.com/user-attachments/assets/9456166b-2aa0-4bc9-abee-1b57ad9c3c6d)



# Use Case 17 - Assigning tasks

Assigning Tasks allows a **Project leader** to assign tasks to **Team members** through a web application.

The process begins when the **Project leader** selects the option to create a new task. This prompts the web application to display a task form. The **Project leader** then enters task details, such as the name and description. The web application validates the input data. If the form is invalid, an error message is displayed, and the **Project leader** is prompted to correct the information. This loop continues until valid data is provided.
Once the task form is correctly filled out, the **Project leader** clicks the option to assign the task. The web application then retrieves the list of **Team members** from the database and displays them. The **Project leader** selects a **Team member** to assign the task to, and the web application saves the task assignment. A confirmation message is shown to the Project leader, and the selected **Team member** is notified of the newly assigned task. This sequence ensures that task assignments are properly validated, saved, and communicated to the relevant **Team member**.


![Sekvencijski_UC17](https://github.com/user-attachments/assets/e7872924-3e7c-4200-b354-fe77d03f6c26)



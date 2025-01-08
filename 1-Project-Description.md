# The original text of our task

The application "AI Research Lab Managment" will facillitate academic and private institutions with a large number of researches working on variouss projects to develop and test new technologies that implement artificial intelligence algorithms.<br>
The reseacrh managment process includes initiating project proposals, approving proposals by the institution, assigning tasks to team members, monitoring progess and testing results.<br>
The application will have several user roles, including: researchers, project leader, institution leader, quality assurance engineer and system administrator. Each role will have specific permission and capatibilities within the application.<br>
The application will enable calculating and predicting project duration and viewing project status. For funded projects, it will be possible to track expenses and export them as PDF document. The application should also support basic functionalities for testing developed models and products, as well as implementing basic automated testing.<br>
Notifications about the project status changes, as well as about new projects, will be sent via email or push notifications to the relevant individuals.<br>
The application should be in integreted with external research paper databases, such as arXiv or PubMed, to display relevant research papers and, if possible, calculate and display the project's importance in relation to existing researh in the field.<br>
For the registration and login process, external authentication services (OAuth2) will be used.<br>
The application will have a responsive design and be adapted for use on various types of devices.

# More detailed description of our project

## Introduction

The goal of our application called "**AI Research Lab Managment**" (_AIReLM_) is to create a comprehensive platform for managing research projects in the field of artificial intelligence, intended to academic and private institutions with large research teams. The application will enable efficient organization, tracking and monitoring of research processes, including project initiation, proposal approval, task assignment, progress tracking and result testing. It aims to facilitate collaboration among researches, improve transparency in project tracking and also allow for more accurate expense monitoring.

At the start, the application tracks the institution leader, who creates their own institution. Researchers then join the institution and work under the project manager's guidance on a designated project. Project work and tracking project progress are the main components of our application.

## Sequence of events in the application

When starting the system, the registration form is displayed. Registration takes place via oAuth2.

During the registration, the following components are required:

* name
* surname
* email

There are two buttons displayed to choose to click on: _**Institution leader**_ and _**Researher**_.
If the user selects the institution manager option, he creates his own institution using corresponding form.
On the other hand, the researcher, after applying, sends a request to the institution under whose sleadership wants to work. Then, researeches of the same interst within one institution form send a project proposal to the institution leader. The leader can approve or reject it. If the idea is approved, **the researcher who created the project idea becomes the project manager (_team leader_)** and form his own team. Then, this person is obliged to give the specific task to each member of the team, using the appropriate form. And, working on the project can start!

While working on the project, the project manager monitors **the status of the project** and the progress of the work in real time.
Each member of the team (researcher) has an insight into his own costs on his part of the task.
Insight into the total cost of the project is available only to the institution leader.

Additional user roles in addition to the institution leader and the researcher are:

* Quality assurance engineer
* IT system administrator

The administrator is obliged to make a report of the total costs  of the project in the form of a PDF document and quality assurance engineer to conduct testing for developed models and AI algorithms.

Once the project is complete, the next step is to establish communication with an external database. In our case it would be arXiv or PubMed database. Database selected, using appropriate APIs, would provide insights into projects similar to ours.

## Project scope
>
> The scope of the AIReLM project includes the development of essential functionaloties for managing research projects.

1. **User registration and authentication**: includes integration with external authentication services via the OAuth2 protocol.
2. **Project proposal and approval**: allows researchers to submit project proposals, and institution leader can approve or reject proposals.
3. **Task and progress tracking**: implements tools for task assignment and project progress tracking.
4. **Expense tracking and reporting**: allows tracking of project-level and team-level expenses, with the option to generate reports in PDF format.
5. **External database integration**: displays relevant research papers from external databases like arXiv and PubMed.
6. **Testing tools**: basic tools for testing AI models and algorithms.

## Some features of our application

First and foremost, we would say that our application provides **increased efficiency**: the project manager is responsible for assigning each researcher in the team a specific task, which reduces unnecessary time spent by individual members on research planning. Instead, they can focus on logistics and directly working on their assigned portion of the project task.

An additional advantage of our application is its **enhanced monitoring**: team leaders and institution heads can easily track progress, adjust resources as needed, and get an overview of project costs, promoting better organization and financial transparency.

Furthermore, **improved communication** is facilitated through **an integrated notification system** that ensures all team members are promptly informed about key project events, such as task updates or changes in project status. This streamlined communication keeps the team aligned and informed, enhancing collaboration and overall efficiency.

## Adjustment of the solution

In future iterations, the application could be adjusted and expanded to better meet the evolving needs of AI research institutions. For instance, the platform could incorporate additional AI-specific project tracking tools, such as more granular metrics for algorithm performance, model accuracy, or data processing efficiency. This would help researchers track not only general project progress but also the technical aspects of AI model development.

Another potential adjustment would be to enable more advanced integrations with a wider range of research databases beyond PubMed and arXiv, allowing researchers to access broader and more specialized resources. This would include automatic updates on new research papers or relevant datasets directly related to their ongoing projects.

Further, expanding the notification system to include customizable alerts for specific project milestones or deadlines could improve time management and accountability within the research team. Additionally, future updates could add advanced data visualization tools to make it easier to interpret project progress, team contributions, and financial expenditures at a glance.

Lastly, the platform could be adjusted to support internationalization, enabling multiple language options for global research teams and allowing for adaptable project management workflows based on regional requirements or institutional policies.

## Existing similar solutions

As for other platforms, the most similar to our application would be _**Jira**_, _**Asana**_, _**Github**_  and _**LabArchives**_ which all offer basic task and project managment functionalities but are not intended just to the needs of research institutions focused on artificial intelligence nor offer integration with scientific paper databases or tools for testing AI algorithms.
> In the sequel, you can see an example related to the Jira platform.
![Jira]( https://bigpicture.one/wp-content/uploads/2023/01/4-project-progress-status-aggregation.png)
> And here, you can see how it looks on the Asana platform.
![Asana](https://gdm-catalog-fmapi-prod.imgix.net/ProductScreenshot/039b6ab3-761e-4ae8-91ee-cf5255f972fc.webp?auto=format&q=50)

## Potential audience

We believe that our application could primarily be useful to universities that have courses related to research, in order to more easily organize teams and follow the development of the project. Also, it can be useful to young startup investors in the field of artificial intelligence in order to ensure the quality of their algorithms at the very beginning of work.

## Future development opportunities

With further development, we would certainly connect the application to additional relevant databases, except PubMed or arXiv database.
Also, it would be good to enable the user to log in as a project manager (team leader), if he is one, when opening the system, not just to have the option to choose the role of the institution leader or the researcher.

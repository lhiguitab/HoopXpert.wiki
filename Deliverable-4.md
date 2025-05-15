# 1. Project requirements
| Requirement Identifier | Requirement Description | Developed (Yes/No) | Sprint    |
|------------------------|-------------------------|-----------------------|-----------|
| FR1 | User login system to access personalized content and features. | Yes| SPRINT 1 |
| FR2 | User logout functionality for session management.              | Yes| SPRINT 1 |
| FR3 | User profile personalization with details and preferences.     | Yes| SPRINT 1 |
| FR4 | Generate personalized workout plans upon request.              | Yes| SPRINT 1 |
| FR5 | Update user progress stats after each training session.        | Yes| SPRINT 2 |
| FR6 | Create training calendar when new workouts are received.       | Yes| SPRINT 3 |
| FR7 | Chat with trainers for additional help.                        | No | -        |
| FR8 | Weekly performance analysis report generation.                 | Yes| SPRINT 4 |
| FR9 | Send workout/update notifications and alerts.                  | No | -        |
| FR10| Modify routines as user progresses.                            | Yes| SPRINT 2 |
| FR11| Support and FAQ section for user assistance.                   | No | -        |
| FR12| Generate pre/post-game recovery plans on request.              | Yes| SPRINT 4 |
| FR13| Upload videos/images to profile or training logs.              | No | SPRINT 4 |
| FR14| Authenticate users in less than 5 seconds.                     | No | SPRINT 4 |
| FR15| Generate interactive drills simulating real-game scenarios.    | Yes| SPRINT 3 |
| FR16| Create shooting heatmaps after workouts.                       | No | -        |
| FR17| Premium plan subscription and payment system.                  | No | -        |
| FR18| Countdown timer for exercise timing.                           | No | -        |
| FR19| Recommend drills based on user's position.                     | Yes| SPRINT 3 |
| FR20| Provide workout history with dates and results.                | Yes| SPRINT 2 |

# 2. System design
## 2.1. Deployment View
![WhatsApp Image 2025-05-15 at 7 17 47 AM](https://github.com/user-attachments/assets/a2bd8d37-8955-4ffe-8016-c4077f38e90e)
### Changes Made.
The deployment diagram did not have many changes, I added the mobile cliente, took away the external of the open AI becuase we did not use it, changed google cloud for AWS in which we used EC2, everything else we ketp it the same.
## 2.2. Implementation View
![WhatsApp Image 2025-04-24 at 10 45 17 AM](https://github.com/user-attachments/assets/c3e25176-e0c2-40fe-b66f-6da20f6374a1)
### Description of the components.
The user component have all the requirements related to the sign up and the profile of the user, including the templates of the first screen that the user sees when he gets into the app, and all the logical part of the users login. 

The workout component contains the biggest part of the project, it has most of the functional requiremnets, it is the core of the project, this component has all the CRUD for the workouts, drills for real game situations and for each position, the recovery plans, the clanedar with the workouts and the forms to track the progress.

The HoopXpert component is the base of the project it contains the base template for all the web app, settings file and the principals URLs for the main page also in the HoopXpert component is where the weekly analysis performance is shown.

## 2.3. Data Model
![image](https://github.com/user-attachments/assets/9603895e-4d1f-4f8c-a0de-8c9799c9f28a)
### Changes Made.
I changed the variable names to be the same variables used in the code, corrected the database connections. I changed the Recovery Plan and Recovery Exercise variables with the variables that were actually used to create the tables in the project.
Now this diagram shows all the data stored in the project database.

# 3. Usability analysis
| Comment/Observation | Possible Improvement Action | Improvement Implementation (Yes / No)
|------------------------|-------------------------|-----------------------|
| Some demonstration links for exercises do not work or are not activated. | Review and fix broken or inactive links; ensure all exercise demos are properly embedded. | No                  | 
| There is too much orange in the graphical interface of the project. | Allow users to customize the color scheme or switch to a more neutral design palette. | No                   |
| Ability to track average weight per exercise to notice progress more quickly. | Implement tracking and display of average weight lifted per exercise over time. | No                   |
| Intuitive and user-friendly interaction. Very short response time. | Enhance personalized user experience by generating workout plans based on preferences. | Yes                   |
| Graph organization and data storage could improve, as they take up the whole page. | Redesign graph layout using responsive components and optimize data storage formats. | Yes                   |
| There are not any options to translate the web app to spanish. | Allow the user to change the language of the web app Add, so the user could see it also in spanish. | No
| The calendar does not show the exact hour of the workouts added. | Allow the user to add the exact hour with the date, to plann his workout in the calendar. | Yes
# 4. Repository
[GitHub Repository](https://github.com/lhiguitab/HoopXpert)

# 5. Video
[YouTube Link for the Video]()

# 6. Project management
## 6.1. Backlog
[GitHub Project Backlog](https://github.com/users/lhiguitab/projects/4)

## 6.2. Weekly Meetings
[GitHub Weeklys](https://github.com/lhiguitab/HoopXpert/wiki#weeklys)

## 6.3. Retrospective
### - What should we continue to do (best practices)?
- For future projects we know that we must plan the sprint, including requirements and activities with deadlines, always taking into account the delivery dates.
- Distribute work effectively, both in sub-teams and individually, using agile development methods and GitHub as the main development tool.

### - What should we start doing (process improvements)?
- Compliance with metrics and deadlines for delivery of requirements must always be taken into account so that we can keep control and better manage the project.
- Develop good communication to efficiently develop projects in the future.

### - What should we stop doing (process problems and bottlenecks)?
- Spending too much time stuck on problems unnecessarily. Stop thinking so much time on small problems as they can delay project development.
- Merge everyone's work only at the end, to avoid merging conflicts.
- Leave requirements to the last week of the sprint. It is necessary to comply with the proposed metrics so as not to impair the flow of the project.

# 7. Sprint Review
[Pitch Link](https://github.com/lhiguitab/HoopXpert/wiki/Pitch)


![WhatsApp Image 2025-05-14 at 7 03 04 PM](https://github.com/user-attachments/assets/be97c3af-500d-46d7-8d8d-92e4447ccefa)
![WhatsApp Image 2025-05-14 at 7 19 29 PM](https://github.com/user-attachments/assets/048e9012-de19-4d84-8054-91514ea8bb7a)


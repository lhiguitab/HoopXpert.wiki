# 1. Architecture and Data.
## 1.1. Deployment Diagram.
![WhatsApp Image 2025-03-20 at 9 49 14 AM](https://github.com/user-attachments/assets/84ed9be8-4d14-4712-9dab-b153fc804f8c)

### Changes Made.
In this diagram we didn-t make any change because everything we put in the diagram we have used or we think we are goign to use it in the last sprint.
## 1.2. Component Diagram.
![WhatsApp Image 2025-04-24 at 10 45 17 AM](https://github.com/user-attachments/assets/c3e25176-e0c2-40fe-b66f-6da20f6374a1)

### Changes Made.
In this  diagram we added the connection between components and changed some requirements to the components that they actually belong.
## 1.3. Data Model.
![image](https://github.com/user-attachments/assets/6fd39f0e-543f-4ab7-8c0f-16f0b0b60158)

### Changes Made.
We changed the names of some variables so we have the same information in the diagram and the code. We add and delete the drills table because for the moment we did the diagram we did not know if the variables we put in there we were going to used it. We organize both workouts table because there were missing one variables from each. We do not touch the recovery exercise or recovery plan because we haven't found the database we are going to use.

## Data Dictionary.
### User
| Field     | Type         | Description                  |
|-----------|--------------|------------------------------|
| ID        | integer (PK) | Unique user identifier       |
| Name      | varchar(50)  | Full name of the user        |
| Age       | integer      | Age of the user              |
| Height    | float        | Height in cm or inches       |
| Weight    | float        | Weight in kg or lbs          |
| Email     | varchar(50)  | Email address                |
| Position  | varchar(15)  | User position or role        |
| Username  | varchar(20)  | Login username               |
| Password  | varchar(30)  | Login password               |

---

### Exercise
| Field                           | Type         | Description                              |
|--------------------------------|--------------|------------------------------------------|
| ID                             | integer (PK) | Unique exercise identifier               |
| Exercise                       | varchar(30)  | Name of the exercise                     |
| Short_YouTube_Demonstration    | varchar(100) | Link to demo video (short)               |
| In-Depth_YouTube_Explanation   | varchar(100) | Link to in-depth explanation             |
| Difficulty_Level               | varchar(30)  | Difficulty level                         |
| Target_Muscle_Group            | varchar(30)  | Targeted muscle group                    |
| Prime_Mover_Muscle             | varchar(30)  | Primary muscle used                      |
| Secondary_Muscle               | varchar(30)  | Secondary muscle involved                |
| Tertiary_Muscle                | varchar(30)  | Tertiary muscle involved                 |
| Primary_Equipment              | varchar(30)  | Main equipment needed                    |
| # Primary_Items                | integer      | Quantity of primary equipment            |
| Secondary_Equipment            | varchar(30)  | Additional equipment                     |
| # Secondary_Items              | integer      | Quantity of secondary equipment          |
| Posture                        | varchar(30)  | Posture used in the exercise             |
| Single_or_Double_Arm           | varchar(30)  | Arm usage type                           |
| Continuous_or_Alternating_Arms | varchar(30)  | Arm movement type                        |
| Grip                           | varchar(30)  | Grip used                                |
| Load_Position_(Ending)         | varchar(30)  | Load end position                        |
| Continuous_or_Alternating_Legs | varchar(30)  | Leg movement type                        |
| Foot_Elevation                 | varchar(30)  | Foot positioning                         |
| Combination_Exercises          | varchar(30)  | Indicates combination                    |
| Movement_Pattern_#1            | varchar(30)  | First movement pattern                   |
| Movement_Pattern_#2            | varchar(30)  | Second movement pattern                  |
| Movement_Pattern_#3            | varchar(30)  | Third movement pattern                   |
| Plane_Of_Motion_#1             | varchar(30)  | First motion plane                       |
| Plane_Of_Motion_#2             | varchar(30)  | Second motion plane                      |
| Plane_Of_Motion_#3             | varchar(30)  | Third motion plane                       |
| Body_Region                    | varchar(30)  | Body area targeted                       |
| Force_Type                     | varchar(30)  | Type of force used                       |
| Mechanics                      | varchar(30)  | Mechanical type                          |
| Laterality                     | varchar(30)  | Laterality (e.g., unilateral)            |
| Primary_Exercise_Classification | varchar(30) | Classification type                      |

---

### Workout_Exercise
| Field        | Type         | Description                          |
|--------------|--------------|--------------------------------------|
| ID           | integer (PK) | Unique identifier                    |
| User_ID      | integer (FK) | Reference to `User`                  |
| Exercise_ID  | integer (FK) | Reference to `Exercise`              |
| Workout_Type | varchar(20)  | Type of workout                      |

---

### Workout_Drill
| Field     | Type         | Description                          |
|-----------|--------------|--------------------------------------|
| ID        | integer (PK) | Unique identifier                    |
| User_ID   | integer (FK) | Reference to `User`                  |
| Drill_ID  | integer (FK) | Reference to `Drill`                 |

---

### Drill
| Field     | Type          | Description                          |
|-----------|---------------|--------------------------------------|
| ID        | integer (PK)  | Unique identifier                    |
| Drill     | varchar(100)  | Name of the drill                    |
| Duration  | integer       | Duration in seconds or minutes       |
| Focus_Skill | varchar(100)| Skill that the drill focuses on      |
| Position  | varchar(50)   | Position related to the drill        |

---

### Performance
| Field               | Type         | Description                              |
|---------------------|--------------|------------------------------------------|
| ID                  | integer (PK) | Unique performance entry ID              |
| Percentage          | integer      | % of goal achieved                       |
| Time_Taken          | integer      | Time taken to complete                   |
| Workout_Drill_ID    | integer (FK) | Reference to `Workout_Drill`             |
| User_ID             | integer (FK) | Reference to `User`                      |
| Workout_Exercise_ID | integer (FK) | Reference to `Workout_Exercise`          |
| Date                | date         | Date of performance                      |
| Reps                | integer      | Number of repetitions                    |
| Weight              | float        | Weight lifted                            |
| Notes               | varchar(100) | Additional notes                         |

---

### Recovery_Exercise
| Field              | Type          | Description                          |
|--------------------|---------------|--------------------------------------|
| ID                 | integer (PK)  | Unique identifier                    |
| Name               | varchar(30)   | Name of the recovery exercise        |
| Duration           | integer       | Duration in seconds or minutes       |
| Repetitions        | integer       | Number of reps                       |
| Video_Demonstration| varchar(100)  | Demo video URL (optional)            |
| Video_Explanatory  | varchar(100)  | Explanatory video URL (optional)     |

---

### Recovery_Plan
| Field               | Type         | Description                          |
|---------------------|--------------|--------------------------------------|
| ID                  | integer (PK) | Unique identifier                    |
| User_ID             | integer (FK) | Reference to `User`                  |
| Recovery_Exercise_ID| integer (FK) | Reference to `Recovery_Exercise`     |

# 2. Corporate Image.
![image](https://github.com/user-attachments/assets/7057422f-d2ce-40d7-beea-f57b60f33b35)

# 3. Repository.
[GitHub Repository](https://github.com/lhiguitab/HoopXpert)

# 4. Video.
[YouTube Link for the Video]()

# 5. Project Management.
## 5.1. Backlog.
[GitHub Project Backlog](https://github.com/users/lhiguitab/projects/4)
## 5.2. Weekly Meetings.
[GitHub Weeklys](https://github.com/lhiguitab/HoopXpert/wiki#weeklys)
## 5.3. Retrospective.
### - What should we continue to do (best practices)?
- Planning the sprint, including requirements and activities with deadlines, always keeping delivery dates in mind.
- Distributing the work effectively, both in sub-teams and individually, using agile development methods and GitHub as the main development tool.

### - What should we start doing (process improvements)?
- Meeting established deadlines and fulfilling the validation criteria for each user story.
- Communicating effectively about tasks and user stories to maintain an up-to-date sprint plan.

### - What should we stop doing (process problems and bottlenecks)?
- Spending too much time stuck on problems unnecessarily.
- Merging everyone's work only at the end, to avoid merge conflicts.
- Leave requirements to the last week of the sprint.

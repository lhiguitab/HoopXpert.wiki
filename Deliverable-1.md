# 1. Introduction.
## 1.1. Purpose
The purpose of HoopXpert is to help basketball players enhance their athletic performance by offering personalized monitoring, specialized training routines, and tailored workout programs that address each athlete's unique needs. The platform provides tools and guidance to improve technical skills, physical conditioning, and on-court performance, empowering players to reach their full potential and succeed in their athletic careers. Additionally, HoopXpert tracks athletes' progress, providing them with insights and measurable improvements over time, helping them stay motivated and focused on their development.

## 1.2. Scope
HoopXpert is a web application designed to enhance basketball players' athletic performance through personalized training, progress tracking, and expert guidance. The web application will include:
* **Personalized Training Plans:** Tailored workout routines based on the athlete’s skill level, position, and goals.
* **Performance Tracking:** Tools to monitor player progress, track improvement over time, and adjust training plans accordingly.
* **Skill Development:** Exercises targeting technical skills, physical conditioning, agility, endurance, and mental preparation.
* **Professional Guidance:** Access to expert coaching insights, drills, and game strategies.
* **Flexible Training:** Online accessibility allowing athletes to train anytime, anywhere.

## 1.3. Product Overview
### 1.3.1. Product Perspective
HoopXpert is a standalone web application designed to enhance basketball player performance by integrating with wearable tracking devices, game logs, and existing sports analytics platforms. It functions as an independent system but can interface with fitness trackers and external databases through APIs to collect real-time performance data. The platform provides interactive web for users to monitor their progress and adjust training accordingly. It supports cloud-based storage for data processing, enabling seamless real-time synchronization and adaptive training recommendations. HoopXpert operates across multiple hardware and software interfaces, ensuring compatibility with sports tracking tools and coaching applications. With secure communication protocols, scalable memory management, and customizable training programs tailored to different skill levels and leagues, the system provides a data-driven, adaptive, and accessible solution for basketball training.

### 1.3.2. Product Functions
HoopXpert will:
* Player statistics monitoring.
* Performance analysis.
* Historical data comparison and trend analysis.
* Interactive dashboards for players and coaches.
* Simulation of game situations.
* Generation of personalized routines depending on the goals of the athletes.

### 1.3.3. User Characteristics
Our target users are:
* **Players:** Need detailed performance insights to improve skills.
* **Coaches:** Require tactical recommendations based on data.
* **Amateur users:** Need simplified visualizations for training guidance.

### 1.3.4. Limitations
HoopXpert web application had several limitations
* **Regulatory Policies:** Compliance with data privacy laws (e.g., GDPR) and sports regulations for athlete data handling.
* **Hardware Limitations:** Dependency on wearable device accuracy, wifi connection, and battery life.
* **Interfaces to Other Applications:** Compatibility challenges with third-party sports analytics platforms and proprietary data formats.
* **Parallel Operation:** Potential performance issues when syncing real-time data across multiple devices simultaneously.
* **Audit Functions:** Need for detailed activity logs to track training progress, access history, and data modifications.
* **Control Functions:** Limited by user permissions and administrative roles in training data management.
* **Signal Handshake Protocols:** Ensuring secure and accurate data exchange with external devices using standardized protocols.
* **Quality Requirements:** Must maintain high reliability, uptime, and minimal data lag for real-time insights.
* **Criticality of the Application:** Impacts athlete performance and training decisions, requiring accuracy and consistency.
* **Safety and Security Considerations:** Protection of personal data, cybersecurity risks, and secure authentication methods.
* **Physical/Mental Considerations:** Training recommendations must account for fatigue, injury prevention, and recovery time.

## 1.4. Definitions
### Acronyms and Abbreviations:
* **API:** Application Programming Interface.
* **GDPR:** General Data Protection Regulation.
* **SRS:** Software Requirements Specification.
* **UI:** User Interface.
* **UX:** User Experience.

### Technical Definitions:
* **Adaptive Training Recommendations:** Data-based suggestions that adjust training plans based on an athlete’s progress, weaknesses, and performance trends.  
* **Audit Functions:** System features that log and track user activity, ensuring compliance with regulations and allowing administrators to review modifications.  
* **Cloud-Based Storage:** Data storage that uses remote servers to manage and process information instead of local storage.  
* **Control Functions:** Mechanisms that regulate user access, administrative roles, and data modification rights.  
* **Data Privacy Laws:** Regulations that govern how personal information is collected, processed, and stored.  
* **Fitness Trackers:** Wearable devices that collect biometric and movement data to analyze an athlete’s physical performance.  
* **Game Logs:** Recorded statistics and performance data from basketball games, used for analysis and player development.  
* **Interactive Dashboards:** Visual interfaces that display real-time statistics, training progress, and performance trends for users.  
* **Parallel Operation:** The ability of a system to run multiple processes or instances simultaneously without performance degradation.  
* **Performance Tracking:** The continuous monitoring of an athlete’s development using metrics such as speed, accuracy, endurance, and improvement trends.  
* **Personalized Training Plans:** Custom workout programs designed based on an athlete’s skill level, position, and performance goals.  
* **Signal Handshake Protocols:** Communication mechanisms that ensure secure and reliable data exchange between HoopXpert and external devices.  
* **Simulation of Game Situations:** Interactive modules that recreate real basketball scenarios for training purposes.  
* **Sports Analytics Platforms:** Software solutions that process and analyze player statistics and team performance metrics.  
* **Training Guidance:** Instructions, drills, and feedback provided by HoopXpert to help athletes improve their skills.  
* **User Permissions:** Role-based access control that determines what actions a user (player, coach, admin) can perform within the system.

# 2. References.
This source provide information that supports the reason why we are developing HoopXpert.
* [¿Cuántos deportistas logran vivir del deporte profesional?](https://us.as.com/us/2021/03/18/masdeporte/1616029528_791189.html)

This source provide information that supports the reason why we are developing HoopXpert.
* [Solo 1 de cada 16,000 deportistas llega a vivir profesionalmente del deporte](https://www.universia.net/es/actualidad/becas-y-ayudas/1-cada-16000-deportistas-llega-vivir-profesionalmente-deporte-1123661.html)

This source provide information that supports the reason why we are developing HoopXpert.
* [Los ingresos y fortunas de los deportistas de élite](https://cincodias.elpais.com/cincodias/2022/02/22/fortunas/1645548955_128732.html)

This source provide us a data base that we could use with the users.
* [College Basketball Dataset](https://www.kaggle.com/datasets/andrewsundberg/college-basketball-dataset)

# 3. Specific Requirements.
## 3.1. External Interfaces
| Name of item             | Description of purpose                                   | Source of input or destination of output | Valid range, accuracy, and/or tolerance | Units of measure | Timing                 | Relationships to other inputs/outputs  | Screen formats/organization       | Window formats/organization        | Data formats   | Command formats | Endmessages |
|--------------------------|---------------------------------------------------------|------------------------------------------|----------------------------------------|----------------|------------------------|---------------------------------------|---------------------------------|---------------------------------|----------------|----------------|------------|
| Player stats API        | Collects shooting, passing, and defensive metrics       | External data sources and game records  | High accuracy, real-time updates      | Points, percentages | Real-time or post-game updates | Connected to Dashboard UI, Notification System API | Tabular and graphical views   | Responsive web UI                 | SQL, JSON      | Python scripts, SQL queries | Success, error codes |
| Dashboard UI            | Displays real-time analytics                            | Internal system interface               | Accurate to collected data            | Various statistical metrics | Continuous refresh based on data stream | Receives input from Player stats API, Notification System API | Interactive charts, tables   | Full-screen web interface         | HTML, SQL      | Python scripts, SQL queries | Confirmation alerts, error messages |
| User Authentication API | Manages user login and access control                   | External authentication services        | Secure authentication, token validity | Auth tokens, user roles | On login attempt or session validation | Required for all user-restricted features | Login and account management UI | Modal login screen, account settings | SQL, JSON      | Python scripts, SQL queries | Success, failure, timeout |
| Notification System API | Sends game updates, player alerts, and performance reports | Internal event triggers and user preferences | High accuracy, instant delivery       | Text messages, push notifications, emails | Real-time or scheduled | Receives data from Player stats API, Dashboard UI | Pop-up alerts, mobile push notifications | Notification center, message inbox | SQL, JSON      | Python scripts, SQL queries | Message sent, delivery failed |
| Cloud Storage Integration | Saves and retrieves game data from cloud platforms | Cloud-based storage services            | Secure, scalable storage              | Database records, files | Continuous sync         | Stores Player stats API, Dashboard UI, Reports | File upload interface, auto-sync | Cloud backup settings | SQL, JSON      | Python scripts, SQL queries | File uploaded, sync failure |



## 3.2. Functions
* (FR1) IF the user is logged out, THEN the HoopXpert web application SHALL provide the user WITH THE ABILITY TO log in to access personalized content and features. **VALIDATION CRITERIA:** User is successfully authenticated and granted access.
* (FR2) IF the user is logged in, THEN the HoopXpert web application SHALL provide the user WITH THE ABILITY TO log out to ensure account security and session management. **VALIDATION CRITERIA:** User session is terminated, and the login screen is displayed.
* (FR3) IF the user is logged in, THEN the HoopXpert web application SHALL provide the user WITH THE ABILITY TO personalize their profile by adding personal details and preferences. **VALIDATION CRITERIA:** Changes are saved and correctly displayed upon re-login.
* (FR4) IF the user requests a personalized routine, THEN the system SHALL generate a workout plan tailored to the user’s needs. **VALIDATION CRITERIA:** The system generates a workout plan tailored to the user’s inputs.
* (FR5) AFTER each training session, THEN the system SHALL update the user's progress statistics to provide performance insights. **VALIDATION CRITERIA:** Progress data is updated and displayed correctly.
* (FR6) IF the user receives new workouts, THEN the system COULD create a training calendar to help with scheduling. **VALIDATION CRITERIA:** A training calendar is generated and displayed.
* (FR7) IF the user is logged in, THEN the HoopXpert web application COULD provide the user WITH THE ABILITY TO chat with trainers whenever extra help is needed. **VALIDATION CRITERIA:** Chat functionality is available when needed.
* (FR8) EVERY 7 DAYS, the system SHALL generate a performance analysis report for the user. **VALIDATION CRITERIA:** The report is automatically created and accessible.
* (FR9) IF a new workout or update is generated, THEN the system COULD send notifications and alerts to the user. **VALIDATION CRITERIA:** A notification or alert is sent to the user.
* (FR10) IF the user progresses in their training, THEN the system SHALL modify the routines and workouts accordingly. **VALIDATION CRITERIA:** The system adjusts the routine accordingly.
* (FR11) IF the user requires assistance, THEN the system SHOULD provide a support and FAQ section to resolve doubts. **VALIDATION CRITERIA:** The section loads with useful resources and answers.
* (FR12) IF the user requests it, THEN the system COULD generate pre-game and post-game recovery plans. **VALIDATION CRITERIA:** The system generates a customized recovery plan.
* (FR13) IF the user is logged in, THEN the HoopXpert web application SHOULD provide the user WITH THE ABILITY TO attach videos and images to their profile or training records. **VALIDATION CRITERIA:** The file is successfully attached and accessible.
* (FR14) UNDER NORMAL CONDITIONS, the system SHALL complete user authentication within 5 seconds to ensure a smooth login experience. **VALIDATION CRITERIA:** Authentication is completed within 5 seconds.
* (FR15) IF a user engages in a training session, THEN the system COULD generate interactive drills simulating real-game scenarios. **VALIDATION CRITERIA:** The system provides drills simulating real-game situations.
* (FR16) AFTER every shooting workout, THEN the system COULD create shooting heatmaps by tracking shooting accuracy from different spots on the court. **VALIDATION CRITERIA:** A heatmap displaying shooting accuracy is available.
* (FR17) IF the user is logged in, THEN the HoopXpert web application COULD provide the user WITH THE ABILITY TO purchase premium training plan subscriptions, which require payments every 30 days. **VALIDATION CRITERIA:** Payment is processed, and premium access is granted.
* (FR18) IF the user starts a workout, THEN the system SHALL provide a countdown timer to help with exercise timing. **VALIDATION CRITERIA:** The countdown timer appears and functions correctly.
* (FR19) IF the user selects a specific position (e.g., guard, forward, center), THEN the system COULD recommend position-specific drills. **VALIDATION CRITERIA:** The system suggests drills based on the selected position.
* (FR20) IF the user wants to review their past workouts, THEN the system SHALL provide a workout history log with dates and results. **VALIDATION CRITERIA:** All completed workouts are logged with dates and results.

## 3.3. Usability Requirements
* (UR1) The system must have a simple and intuitive design. **VALIDATION:** Users should be able to navigate the web application without errors.
* (UR2) Users should be able to log in in normal conditions. **VALIDATION:** Measure authentication response.
* (UR3) The system should generate a personalized workout plan after the user request. **VALIDATION:** The user should be able to use the personalized workout wehenever the user wants.
* (UR4) The system must allow users to find what they need in just a few clicks. **VALIDATION:** Key functions (workouts, progress tracking) should be accessible within a few clicks.

## 3.4. Performance Requirements
* (PR1) The system SHALL generate a personalized workout plan within 3 seconds after a user request. **VALIDATION:** Use automated timing tests to measure workout generation speed under different loads.
* (PR2) The system SHALL execute user requests (e.g., login, workout generation, progress tracking) within 3 seconds under normal conditions. **VALIDATION:** Measure server response times for each core function through automated performance testing.
* (PR3) The system SHALL update performance tracking data within 3 second of receiving new input. **VALIDATION:** Measure data refresh intervals using system monitoring tools.
* (PR4) The system SHALL load the user’s training calendar within 5 seconds of accessing the page. **VALIDATION:** Conduct page load speed tests across different devices and network conditions.
* (PR5) The system SHALL generate a customized recovery plan within 4 seconds upon user request. **VALIDATION:** Measure time taken to create and display recovery plans in real-time.
* (PR6) The system SHALL deliver messages within 1 second in live chat sessions. **VALIDATION:** Conduct real-time chat latency tests under varying network conditions.
* (PR7) The system SHALL retrieve and display past workout logs within 3 seconds after request. **VALIDATION:** Perform database query response tests for historical workout data.


## 3.5. Logical Database Requirements
* (LDR1) The system SHALL store player statistics, workout history, skill progression, and game performance logs persistently.
* (LDR2) The system SHALL store personalized workout plans, drills, schedules, and training objectives, updating them weekly based on progress.
* (LDR3) The system SHALL store chat messages exchanged between users and trainers, including timestamps and read receipts, retaining them for 6 months before archiving or deletion.
* (LDR4) The system SHALL store user-uploaded training videos and performance analysis clips, supporting a maximum file size of 500MB per video, with storage retention of 1 year unless manually deleted.
* (LDR5) The system SHALL store user profile details such as name, age, height, weight, skill level, and preferred training focus persistently.
* (LDR6) The system SHALL store data related to each workout session, including exercise type, duration, repetitions, and performance metrics for historical analysis.
* (LDR7) The system SHALL generate and store weekly performance analysis reports for each user, summarizing key progress indicators.
* (LDR8) The system SHALL store user device details and active sessions for security purposes, logging IP addresses, login timestamps, and device types.

## 3.6. Design Constraints
* (DC1) The system SHALL be hosted on a cloud-based platform (e.g., AWS, Google Cloud, Azure) to enable scalability and real-time data processing.
* (DC2) The system SHALL provide real-time synchronization for performance metrics, workouts, and chat sessions, requiring a low-latency cloud database.
* (DC3) The system SHALL maintain a consistent navigation structure across all pages, using a fixed menu and breadcrumb navigation to enhance usability.
* (DC4) The system SHALL avoid unnecessary clutter by using a clean and intuitive design, limiting distractions and enhancing focus on core features.
* (DC5) All critical functions SHALL execute within 3 seconds, including login, workout plan generation, and progress updates.

# 4. Video.
[YouTube Link for the Video](https://youtu.be/hv7Lswex5F0)

# 5. Project Management.
[GitHub Repository](https://github.com/lhiguitab/HoopXpert/wiki)

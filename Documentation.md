##2. Documentation
### 2.1 Software Documents
#### 2.1.1 SQAP
The SQAP is a plan written before any development that outlines all standard practices and procedures to ensure a quality process therefore help produce a high quality product.

#### 2.1.2 SRS
A Software Requirements Specification will be developed to describe the behaviour of the proposed DMS as derived from client requirements. The SRS will be based on the IEEE 830 standard, but will be modified to make it appropriate for our project.

Copies of the SRS can be found with the Project Supervisor, or on the Projects Wiki attached to the Git Repository on Github.

#### 2.1.3 Project Plan
The Project Plan document is to guide the building of the product. It will include a brief description of the project and why it should be built, what needs to be done to build the software and a timeline for when modules should be complete.
The Project Plan explains our decisions in choosing different programming languages, frameworks, operating environments and platform choice, but all this is summarized as follows:
* A Web based / SaaS platform was chosen over a client-server model, as it would allow users access to the platform regardless of the Operating System on their device.
* React was chosen for the frontend, as 2 developers have previous experience with it.
* PHP was chosen for the backend, as everyone on the team has at least some experience with it.
* An ORM (RedBean PHP) was chosen for the backend, to protect against SQL Injection attacks.
* MySQL was chosen as the database, as its freely licensed and integrates well with PHP.
* NeCTAR was chosen as the Live Server, as it doesn’t cost us anything and we could scale up the hardware if needed without any cost.

#### 2.1.4 Module Plan
The plan includes the schedule of the development of the platform, comprised of 6 sprints, with each sprint lasting 3-4 weeks.

**Iteration 1 <Database Set Up, Login, and Home Page>**
1. Development environment must be set up for team members.
* a) Setup NeCTAR instance for Production/Live Server.
* b) Produce instructions for Team Members setting up LAMP Stack VM
* c) All Team Members creating a LAMP Stack VM on their machines

2. Database Design and Creation
* a) ERD Diagram & schema design.
* b) Creation of SQL Script.

3. Login Page
* a) Users can enter in credentials
* b) Correct credentials allows users access to the system

4. Home Page
* a) Landing page of The Coaching Excellerator

5. Design of Home & Login Pages, Video Player & Wireframes
**Iteration 2 & 3 <Create Coaching Video Workflow>**
1. Create Coaching Video Workflow
* a) Coaches allocate multiple players who will undertake the workflow
* b) Coaches can search & add multiple videos to the workflow
* c) Coach can add a timestamp for stopping, for each video
* d) Coach selects whether each video will fade to black, blackout, or show frame at timestamp
* e) Coach can select an area on screen & assign a score to it (3,2,1) - for each video.
* f) Coach can give a reasoning to explain why the 3 point score would be best play, for each video.
* g) Coach can define what speed each individual video in the workflow will be played at.

2. Coach can save & publish the workflow

**Iteration 4 <Create Player/User Video Workflow>**
1. Create Player/User Video Workflow
* a) User selects a workflow assigned to them (they may have multiple workflows assigned)
* * i. Workflow will consist of multiple videos
* * ii. Each video plays at default 1.5x rate - or rate defined by Coach during workflow creation.
* * iii. Video either fades to black, blacks out, or stays on screen - as defined by coach during workflow creation.
* * iv. Video stops at time point defined by coach, or plays thru to end.
* * v. The coaches question in relation to the video is displayed on screen
* * vi. The user selects/clicks 3 places on the video to define the next play move. Click positions & point allocation (based on positions marked) are recorded.

2. At the end of the workflow, Player is displayed analytics data of how many points they got on workflow (i.e: 6 out of 10), and a listing is given to show how many points were scored on each video.

**Iteration 5 <Video Upload Page>**
1. Upload Video Page
* a) Be able to upload a video and have it stored on the Server.
* b) Categorize the video (for searching)

2. Choose to upload as public or private

**Iteration 6 <Coaching Analytics >**
1. Coach can access Analytical data generated from players undertaking workflows.

** Exact data to be displayed, still to be determined with client **

#### 2.1.5 Self-assessment reports
The self-assessment report is completed by each team member at week 6 and week 12 of the semester; This requires the student to reflect on their progress, as well as their team members, and areas of improvement and any criticisms. These are confidential and handed to the Project Supervisor either by email or physically, in an envelope, to allow for each team member to be as honest as they feel they need to be.

This document should contain the following sections:
* Summary
* Knowledge gained
* Things they can improve on
* Things certain group members can improve on
* Progress of the team

### 2.2 Management Documents
#### 2.2.1 Meeting Agendas
* This is compiled by the Team Leader.
* Team members are expected to contribute to the agenda, by adding points of discussion that they feel are relevant, as well as any significant progress they have made.
* All team members are responsible for presenting their section of the agenda
* Any changes to the agenda must be finalized and uploaded to the Google drive by the end of the day before the meeting, or in the worst-case the morning before the meeting, to allow adequate time for all group members to view the agenda.

#### 2.2.2 Meeting Minutes
* Taken at every meeting, including team and client meetings
* Contain key information from meetings, including dates for things to be submitted by, any scope or schedule changes, etc
* A copy is placed onto the group’s Google drive, to allow all members to access the meeting minutes
* The meeting minutes should be formatted and finalized by end of week, and then uploaded to Google drive
## Delivery Phases
    

 ### Overview
    

Delivery Phases are done as sprint iterations and at the end of each iteration, and new feature will be delivered to the client.

  

Critical Delivery Dates:

-   The end of each Sprint: see 8.4,
    
-   Presentation: TBA - Week 11 or 12 each semester.
    

The SCRUM process does not have a ‘critical path’; although, the deliverables

are ordered by importance and dependencies and delivered in such a way that

the high risk//high value items are delivered in the first sprints.

  

Deliverables for each Sprint must be delivered as complete (implemented and tested) to be able to show the client at the end of each Sprint. If a feature is not completed by the end of a Sprint, it is a high priority item of the next sprint.

### Iteration 1 <Database Set Up, Login, and Home Page>
    

Issues to be resolved before phase:

1.  Development environment must be set up for team members.
    
 

**Deliverables For This Sprint:**

1.  Database Design and Creation
    - ERD Diagram & Schema design
    - SQL Script generation
5.  Login Page
    - Users can enter in credentials
    - Correct credentials allows users access to the system
    - Takes Users to homepage
7.  Home Page
    - Landing page of Coach Excellerator
9.  Design of Home & Login Pages, Video Player & Wireframes
    
   
  ### Iteration 2 & 3 < Create Coaching Video Workflow>
    
**Deliverables For This Sprint**

1.  Create Coaching Videos Workflow
    - Coaches allocate multiple players who will undertake the workflow   
    - Coaches can search & add multiple videos to the workflow   
       - Coach can add a timestamp for stopping, for each video
       - Coach selects whether each video will  fade to black, blackout, or show frame at timestamp
       - Coach can select an area on screen & assign a score to it (3,2,1) - for each video.
       - Coach can give a reasoning to explain why the 3 point score would be best play, for each video.  
       - Coach can define what speed each individual video in the workflow will be played at.
    - Coach can save & publish the workflow


    
    

  ### Iteration 4 < Create Player/User Video Workflow>
    
**Deliverables For This Sprint**

3.  Create Player/User Video Workflow
    - User selects a workflow assigned to them (they may have multiple workflows assigned)
      -  Workflow will consist of multiple videos
      - Each video plays at default 1.5x rate - or rate defined by Coach during workflow creation.
      - Video either fades to black, blacks out, or stays on screen - as defined by coach during workflow creation.
      - Video stops at time point defined by coach, or plays thru to end.
      - The coaches question in relation to the video is displayed on screen
      - The user selects/clicks 3 places on the video to define the next play move.  Click positions & point allocation (based on positions marked) are recorded.

    

###  Iteration 4 <Review - Coach and Player>

**Deliverables For This Sprint**

1. Coach Review
    
	 - User with coach role can search and select an athlete within
   organisation

  

	 - User can view players response to question

    

3.  Player Review
	   - Players can select a question off list of previous questions asked to player
    - Player can watch video again, and see the answer given
    

###  Iteration 5 < Multiple Video Playback and Find Similar Video>

**Deliverables For This Sprint:**

 -  Multiple Video Playback
    -  Allow user to select up to 4 videos to play simultaneously
    - Playback the number of videos selected by user
    

 -  Find Similar Video
   -  Button that links user to a similar video to one being played
		 - Compare tags of current video to those in db
		 - Return most appropriate
		 - Play returned video

  

  ## External Dependencies
    

To ensure that the project is able to deployed within a timely manner, having access to reliable servers, with enough storage is vital, as this will be where the videos are hosted. The ability to connect to the servers, using various methods, including SSH (Secure Shell) or Telnet, is also quite important for the maintenance of the servers, to ensure everything runs smoothly, or if tests need to be done on the machines. When developing the software solution, it is quite important that we receive the logo’s or colour schemes that the client wants, to allow the website’s progress to advance. Taking the availability of the stakeholders involved with the project is quite important, as regular meetings are needed, to ensure the development of the solution is on track, with the clients idea in mind.

  

 ## Assumptions
    

**The product itself**

1.  Serving multiple access per day, 7 days a week
    
2.  Has different roles (level) for different aims.
    

**Features for couches**

1.  Allows couches to make decision.
    
2.  Has options to review the decision and edit/update.
    
3.  View upto 4 videos per time.
    

  

**Features for athletics**

1.  See the decision of different coaches.
    
2.  Send consideration/ requesting about decision made.
    

  

**Front and back-end**

Various assumptions have been made which are critical to a successful implementation of the Coaching Excellrater web platform;

1.  NeCTAR will be a suitable Cloud System, and running a VM instance 24/7 wont be an issue.
    
2.  The current VM specifications will suffice for the platform - and if not, we will be able to request more hardware resources from NeCTAR without much issue (in other words, we’ll be able to ‘scale up’ without much issue).
    
3.  NeCTAR won't place limits on bandwidth utilization.
    
4.  Given Swinburne University blocks network access to so much (ports/services/platforms) - this won't cause an issue with accessing our NeCTAR instance on campus.
    
5.  A ‘standard’ PC/Server architecture will suffice for the platform, and our system will not require any ‘specialized’ Hardware, like Tesla GPUs or CUDA Architecture platform.
    
6.  The programming languages we have decided to develop the platform in, will be suitable and/or adequate for the project.
    
7.  The customer’s requirements for the system, are within the ability of our team and/or we will be able to develop new skills within the timeframe to fulfill the project.
    

  

 ## Project Timeline
    

Sprint #1 16/04 - 06/05

-   Account Creation Page
    
-   Login/Home Page  
      
    

Sprint #2 07/05 - 27/05

-   Video/Decision Making Process
    

  

End of Semester 1 Presentation 14/05 or 21/05

  

Sprint #3 06/08 - 26/08

-   Video Upload
    
-   Admin Page
    

  

Sprint #4 27/08 - 23/09 (includes Mid-Semester Break)

-   Coach Review Page
    
-   Player Review Page
    

  

Sprint #5 24/09 - 07/10

-   Multiple Video Playback
    
-   Find Similar Video
    

  

End of Semester 2 Presentation - Week of 15/10 or 22/10
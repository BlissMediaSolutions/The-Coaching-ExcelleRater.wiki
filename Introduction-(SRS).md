## 1. Introduction
### 1.1 Purpose
The purpose of this document is to describe the requirements of the project and provide a technical overview of the technologies being used to implement it so that a developer can understand the project sufficiently to implement it.  The target audience of this document are people such as a CTO or a software engineer.  
### 1.2 Scope 
The "Coaching Excellerator" is a web application which will help sport coaches test and analyse the decision making of their players in a variety of scenarios.

Teams can be formed in which there will be coaches and players.  A video can be uploaded and played video the service.  Uploaded videos can be marked as public - viewable by anyone, or private - viewable by those in team.

Coaches will have video clips, which are designed to stop at a set point.  Coaches will then have marked (on the video by use of a circle to plot) where the ‘play’ should happen next, with 3 possible decisions, or plot points.  A Player will then watch the clip (with the video playing at a higher speed), and when the video stops at the defined point, will mark 1 position (in the video) where they believe the play should happen next.
Each plot point marked by the coach will be worth either 3,2 or 1 points.
Relative to the plot point selected by the player (based on the Coaches ‘correct’ answer), a player should receive ‘x’ number of points per video test. 

Coaches can attach meta-data to a video clip, to explain why the 3 plot points in the video, are either of the decisions a player can make, while also explaining why a plot point worth 3 points is the best ‘play’ for the game.


Coaches can then view metrics/points on the videos to assess the decisions of players as a whole, or individual players, while also allowing players to go back and see the decisions they had previously made in relation to a ‘play’ in a video clip.  

As a web application, all metadata will be maintained within a database on a web server alongside the uploaded videos.  Client usage of the application will require an active internet connection, a modern web browser in order to connect to the server, and a device with a screen at least 10” in size.  The web application will be responsive to different screen sizes, but the smallest size screen it will support would be a 10” tablet.  

### 1.3 Definitions, Acronyms and Abbreviations 
PHP - Hypertext PreProcessor.  The Server programming language used.

Javascript - A programming language

React - ReactJS a client side javascript library for building user interfaces

NPM - Node Package Manager.  A tool used to download javascript components built by the Javascript community

SQL - Structured Query Language.  A language used to query a SQL compatible database

MySQL - An Open Source SQL database platform.

ORM - Object Relational Mapping.  A framework used to map a database table to a Server-side programming language class  (PHP in this case).

AJAX - Asynchronous JavaScript And XML.  Used for asynchronous communication between the client side front-end and server side back-end.

HTML - HyperText Markup Language.

DOM - Document Object Model.

MVC - Model, View, Controller.  An architectural pattern used for developing a user interface.


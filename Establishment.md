## 3.1    Processes, Procedures and Standards
### Software Development Methodology - Agile/Scrum   
Scrum is an agile way to manage a software development project. Agile software development with Scrum is often perceived as a methodology; but rather than viewing Scrum as methodology,

In the agile Scrum world, instead of providing complete, detailed descriptions of how everything is to be done on a project, much of it is left up to the Scrum software development team. This is because the team will know best how to solve the problem they are presented.

This is why in Scrum development, for example, a sprint planning meeting is described in terms of the desired outcome (a commitment to a set of features to be developed in the next sprint) instead of a set of Entry criteria, Task definitions, Validation criteria, Exit criteria (ETVX) and so on, as would be provided in most methodologies.

Scrum relies on a self-organizing, cross-functional team. The scrum team is self-organizing in that there is no overall team leader who decides which person will do which task or how a problem will be solved. Those are issues that are decided by the team as a whole.

And in Scrum, a team is cross functional, meaning everyone is needed to take a feature from idea to implementation.

The Scrum model suggests that projects progress via a series of sprints. In keeping with an agile methodology, sprints are timeboxed to no more than a month long, most commonly two weeks.

Scrum methodology advocates for a planning meeting at the start of the sprint, where team members figure out how many items they can commit to, and then create a sprint backlog – a list of the tasks to perform during the sprint.

During an agile Scrum sprint, the Scrum team takes a small set of features from idea to coded and tested functionality. At the end, these features are done, meaning coded, tested and integrated into the evolving product or system.
At the end of a sprint, the team conducts a sprint review during which the team demonstrates the new functionality to the PO or any other stakeholder who wishes to provide feedback that could influence the next sprint.

This feedback loop within Scrum software development may result in changes to the freshly delivered functionality, but it may just as likely result in revising or adding items to the product backlog.

[[/resources/scrum-methodology.png]]

### Quality Management  
As well as the aspects of the developed system that are obvious to end-users, the internal code-quality and maintainability will be highly-crucial aspects of this project’s quality.  Care must therefore be taken as the core architecture is written, so that it is easy for future developers to understand the code and make the changes that need to be made, and the code/product which is developed is scalable as the user base for the system increases.

An important way of ensuring the quality of the project is by having a strong ‘definition of done’ that all developers must adhere to as they complete each of the tasks in the backlog. This definition of done is as follows:
- All required backlog items are complete and present maintaining their desired functionality
- All front-end and back-end classes, methods/functions and tests are commented, checked and run against the current version in source control
- Solution system and UI adheres strictly to its predefined usability, functionality, reliability, efficiency and maintainability guidelines outlined in solution documentation
- Back-end and front-end code is readable and functions are easily followed/understood without developer explanation
- Shippable product is thoroughly tested. Peer review conducted, Usability and Acceptance Testing completed
- Complete and thorough unit testing suite is implemented and functional
- Maintained complete and coherent documentation of solution, including relevant documentation, diagrams and dependencies. This includes the solution’s own documentation and that of new technologies, techniques, libraries, etc
- All back-end and front-end code must be completely integrated and buildable. Solution should compile and all unit tests must pass

These points have been developed after consulting the ISO 25010 Quality Model, a diagram of which is shown below. The characteristics and sub-characteristics within this Quality Model will continue to be consulted throughout the project.

[[/resources/software-quality.jpg]]

### Development Guidelines (Git)
Developers should be committing as often as possible. Commits can act as a way to backtrack through work when errors occur. The more often you commit, the easier it is to revert to functional code. When you have completed a piece of work, a commit should be made. Commits should be made as often as possible, but refrain from committing incomplete work. Try and break down the overall task into smaller goals, use those goals as each as a portion of work commit.

Good commit messages provide a summary of the changes. A commit message should explain what was added, what was changed, and why it was done. It is generally accepted to use imperative present tense when writing commit messages but this is unnecessary; As long as commit messages remain consistent this is not an issue.

_Suggestion: Using keywords such as “adds” and “changes” at the beginning of a commit._
[[/resources/git-branches.png]]

The master branch should be accepted as the completed product branch. A separate branch should be used for the development of the software, only being pulled into the master when the software is in a completed, shippable state. All new branches should be made from the “develop” branch, where new tasks can be attempted and implemented.

_Suggestion: When experimenting with new system/features, it is good practice to create another branch leading from the respective “topic” branch. This is a much more structured method of implementing possible ideas and makes reverting to old code a much cleaner process if need be._

Branch names should be easy to read, easy to type and easily identifiable. Lowercase should be exclusively used to make switching between branches easier, and hyphens should be used to split words. To make branches more identifiable, they should be tied to a “story type” as well as contain 2 to 3 words to describe the branch. A story type essentially labels each branch as being for either a feature, a bug, testing, etc.

Template: _{story type}-{2 to 3 word description}_
Story Types;
- Feature - ft
- Bug - bg
- Testing - ts
- Maintenance - mt

Examples;
- ft-sales-page
- bg-product-php-class
- ts-angular-functions

_**Merging**_    
Once a feature, bug fix, etc. is complete we can request the branch be pulled into the development branch. Instead of approving the merge ourselves, merge requests should be handled by another developer. Merge requests should be announced in the slack channel, and developers should always be looking out for merge requests to close.

When closing a merge requests, it is your job to review the branch being committed to ensure that quality code is being merged. An in depth review of the code is not necessary, just a general overview to ensure coding conventions, file structure, etc. have been followed and consistently.

### Usability Testing
Usability Testing of the platform will comprise both a formal & informal process;
The formal method is based upon, and built into our SCRUM development process where we utilize a TDD (Test Driven Development) approach, which is comprised of a CI (Continuous Integration) sequence.    
**Test-Driven Development (TDD)** is a software development process that relies on the repetition of a very short development cycle: requirements are turned into very specific test cases, then the software is improved to pass the new tests, only.    
**Continuous Integration (CI)** is the practice of merging all developer working copies to a shared mainline several times a day.

By utilising GitHub as the central repository for the development code, having developers commit both written code, and unit tests to this on a very frequent basis - and then having GitHub linked into a CI platform like TravisCI, will allow us to somewhat automate our formal usability testing of the platform.

Our informal Usability Testing will simply be based upon both the developers and others associated with the project, testing (or using) the platform running on our main Development Server during its actual development process - and potentially spotting bugs/errors and reporting these to the development team via Bug Tracking system attached to our GitHub repository for the project.

### User Design Specifications
The User Design specification will comprise of Wireframe designs of each page/screen of the prototype platform, with detailed descriptions of:
- Each control, including states (enabled/disabled/highlighted) and operations.
- Supported orientations and transitions between them.
- Functionality represented.
- Error handling.
- Dimensions and constraints (for example recommended minimum screen size for pixels)

### Server Platform Choice
The Server Platform Choice for ‘The Coaching ExcelleRater’ comprises our Hardware Solution, and the Software (or more the Operating System) which would be running on this Hardware.

As our project is limited with funds - or more precisely there is no budget/money available, this did limit our considerations.

_**Software**_    
For the software we considered (Microsoft) Windows 2016 Server Std Edition, or Linux (Debian).  While several of our team members do have good experience with Windows, we did not pursue this due to the TCO (Total Cost of Ownership).  Additionally it should also be noted that at the same time we were leaning towards Linux anyway, as we are developing Web Platform, and Linux is known to be a lot more stable/reliable as an OS for a Web Server, and updates / installations can be performed without needing to reboot the Server (compared to Windows where most updates require a system reboot).

_**Hardware**_    
For the Hardware platform we explored many different avenues from using Swinburne’s Mercury Server, whether the Astrophysics dept could provide a Virtual Machine, the possibility of a team member providing the hardware & having this plugged into the Swinburne Network, right through to using a Virtual Machine on different competing Cloud Compute providers.
In the end we decided that Mercury wasn’t up to scratch (as its software platform hasn’t been updated since 2012), Astrophysics couldn’t provide a VM, plugging our own hardware into the Swinburne Network would be a ‘big risk’ (as we could probably assume IT Services wouldn’t allow it) - and so we were left looking at Cloud Compute providers.
In Cloud Compute products, Google was crossed out due to cost (as we have no budget), which then left Amazon AWS with their ‘free tier’ and NeCTAR (National eResearch Collaboration Tools and Resources) which is funded by the Australian Government and provides free access to University students.

When comparing AWS to NeCTAR, there are some key differences which are outlined below.  But we chose to go with NeCTAR, as we can allocate more ‘resources’ (vCPU’s, RAM & Storage) to our VM than which AWS offer on their free tier, which we feel we may require as we have no idea about Server loads needed for having Streaming Videos running off the platform.
It should also be mentioned here, that if our client or the University decide in the future to take our platform beyond our initial prototype - we would recommend switching to Amazon AWS as we feel the platform would be more scalable on this infrastructure, when considering facets like ‘AWS Direct Connect’ and ‘Elastic Load Balancing’ which NeCTAR lacks (Note: Google Cloud Compute probably offers very similar facets to AWS for scalability - we just didn’t research the offerings here enough).

<table>
  <tbody>
    <tr>
      <th></th>
      <th align="center">NeCTAR</th>
      <th align="center">AWS</th>
    </tr>
    <tr>
      <td><strong>Access to Services</strong></td>
      <td><p>NeCTAR is a private cloud service, where any user with an AAF login can access NeCTAR services.  Users are free to use as much or as little of the resources of NeCTAR based on a project quota. </p><p>  
      Initially, each user is given a private project quota of 2 cores. Users can apply through a merit allocation process to create a project with a larger quota of cores, volume storage and object storage.</p></td>
      <td><p>AWS is a public cloud service where any user with a valid email address and credit card can apply for an account.</p><p>AWS services are billed monthly and the cost of AWS services is calculated based on the amount of AWS resources used over a period of time.  For example, if a user uses an m1.small instance for 2 hours, they will be charged for 2 hours of use at the end of the month.</p>   AWS offers a range of pricing models, including: <ul><li>On Demand instances which are paid using a fixed price by the hour</li><li>Spot pricing, which are paid for by bidding for instances on the spot market</li><li>Reserved instances, which have a lower fixed price and a 1 year or 3 year agreement</li></ul>AWS charging depends on the service.</td> </tr>
<tr><td><strong>Compute</strong></td><td><p>Users of NeCTAR can create virtual machines of a range of different sizes, between 1, 2, 4, 8 and 16 virtual CPUs.  General purpose vCPUs are currently available. Custom flavours (e.g. 32 core flavours, flavours with large boot disks, etc) are also possible (with approval).</p><p>Some nodes are able to offer more specialised compute services, such as high memory flavours, high I/O flavours and GPU flavours.</p><p>Users at the moment are limited to Linux based instances using freely available versions of Linux (i.e. Centos, Ubuntu, Scientific Linux, SUSE and Fedora).</p></td><td><p>Users of AWS can create virtual machines of a range of different sizes, between 1, 2, 4, 8, 16 and 32 core virtual CPUs.</p><p>Users can choose between para- virtualised and hardware virtualised instances.</p><p>A range of flavours are available including T2 smaller instances, general purpose instance, high core count instances, high memory instance, high storage instances and GPU instances.</p><p>Users can choose between a wide variety of operating systems, including commercial (Windows, Redhat, SLES) and open source operating systems (e.g. Ubuntu).</p></td></tr>
<tr><td><strong>Storage</strong></td><td>NeCTAR offers a range of services for storing data, including:
<ul><li>Volume Storage based either on magnetic storage or SSDs (SSDs are only available on the NCI NeCTAR Node)</li>
<li>Object storage based on openStack Swift (Swift is only available on the Brisbane and Melbourne NeCTAR nodes)</li>
<li>Access to RDSI storage (including disk and tape) is available at some NeCTAR nodes</li>
<li>If a user wants a database, then they have to install it themselves.</li></ul></td><td>AWS offers a wider range of services for storing data, including:<ul><li>
Volume Storage based either on magnetic storage, SSDs or SSDs with a guaranteed rate of IOPS</li>
<li>Object storage based on S3</li>
<li>Archival storage based on Glacier</li>
<li>AWS storage gateway for linking on premises storage to AWS storage</li>
<li>Relational Database Services (RDS) for MySQL, SQL Server, Oracle and Postgress</li>
<li>DynamoDB based NoSQL database service</li>
<li>RedShift based data warehouse service</li>
<li>Elasticache based in memory database</li></td></tr>
<tr><td><strong>Networking</strong</td><td><p>NeCTAR issues every VM instance with a public IP address.</p><p>If users want access to other services, such as load balancing or a VPN, they need to install and manage the software themselves.</p></td><td>AWS offers:<ul>
<li>Elastic IP (EIP) addresses and Elastic Network Interfaces (ENI) that can be re-assigned to different services as required</li>
<li>Route 53 DNS management service</li>
<li>Virtual Private Cloud (VPC) with private address spaces</li>
<li>AWS Direct Connect service for ensuring a guaranteed level of bandwidth</li>
<li>Elastic Load Balancing</li>
<li>VPN support via AWS Direct Connect</li></ul></td></tr>
<tr><td><strong>Other Services</strong></td><td>NeCTAR offers other services, including:<ul>
<li>HEAT based template deployment of services (in beta)</li>
<li>Ceilometer based service metric collection (in beta)</li></ul></td><td>AWS offers a broad range of other services including:<ul>
<li>Cloudfront based content distribution network</li>
<li>Deployment management services such as Elastic Bean Stalk, CloudFormation and Ops Works</li>
<li>Monitoring services, such as Cloud Watch and Cloud Trail</li>
<li>Data processing services, such as Data pipeline, Elastic Map Reduce,  Kinesis, Elastic Transcoder</li>
<li>Messaging and Orchestration Services, such as SNS, SES, SQS and SWF</li>
<li>Mobile services, such as Cognito and Mobile Analytics </li>
<li>Desktop services, such as App Stream and Work Spaces</li>
<li>File sharing services, such as Zocalo</li></ul></td></tr>
<tr><td><strong>Security</strong></td><td>NeCTAR uses a shared responsibility model.  NeCTAR nodes are responsible for physical security of the facilities it operates and securing the virtualisation infrastructure.  The customer is responsible securing any applications they install and any operating systems they operate on NeCTAR.</td>
<td><p>AWS uses a shared responsibility model.  AWS is responsible for physical security of the facilities it operates and securing the virtualisation infrastructure.  The customer is responsible securing any applications they install and any operating systems they operate on AWS.</p>AWS offers a range of services to help users secure their system, including:<ul>
<li>Identity and Access Management (IAM) service for securing access to AWS accounts</li>
<li>2 factor authentication for AWS accounts</li>
<li>Hardware Security Modules (HSM) for physically securing cryptographic keys</li>
<li>Encrypted Volume Storage and Encrypted Object Storage</li></ul></td></tr>
<tr><td><strong>Suppoer</strong></td><td>Support to users is provided on a best effort basis.</td><td>AWS provides a range of tiers of support, including developer support, business level support and enterprise level support.  The higher tiers of support have much short response times.</td></tr> </tbody> </table>

### Scalability
_“Scalability is the capability of a system, network, or process, which indicates its ability to either handle growing amounts of work in a graceful manner or to be enlarged”_   

A very important consideration with the development of any software platform is, how will it scale & will it be easy to scale the system.    

In the discussion of scaling, we first need to recognise that when dealing with our Server(s), we have 2 different approaches we can take:
Scale vertically vs Scale horizontally

**Scale Vertically (Scale Up)**
- Add resources to a single node in a system
- Enhance the Server (more CPU, more RAM, etc)
- High availability difficult to implement

**Scale Horizontally (Scale Out)**
- Add more nodes to a system
- More servers to distribute the loading
- High availability easy to implement (due to redundancy)

As the system we are building is just a proof-of-concept prototype, our platform will just be built for scaling vertically - as it will be much simpler in the case of of the prototype to just add more resources to our existing VM should the prototype need it.  It should also be noted here that no load balancing or load requirements are being performed/required upon the prototype - as it is merely a proof of concept, and load requirements are outside of the scope of this project.

Should this prototype be taken further beyond our initial project - then the focus should be on scaling horizontally (scaling out), as a product platform such as this project would need high availability, redundancy, and to distribute its work load more gracefully.

While the above only considers the hardware or server side of scaling, its then important for us to design a software stack which can easily scale - either vertically or horizontally.  

So fo starters, tracking users while their using the system will be done on the client side with either cookies or localstorage.  By not utilizing session storage (on the server), we avoid the need to be able to replicate sessions in real time across multiple servers (when scaling horizontally).  While our database will be hosted in the same VM as our PHP code, it should be easy to move the database elsewhere (to its own server) by simply adding the Server IP into the PHP code in the future.  While our PHP code will again only exist within the one VM for our prototype, the code should be structurally separated, so that business logic & database logic is handled separately (or, the business logic PHP should not query the DB itself, and instead it queries the PHP code which communicates with the DB).  As the client side front-end is not ‘bound’ to a server state, adding more Web Servers (with Apache, Nginx or whatever flavour) should be trivial assuming the use of a load balancer to distribute traffic to different Servers.

While our Prototype is being developed/delivered utilizing the NeCTAR Cloud, if this platform is to be taken further in the future, it's recommended that NeCTAR Cloud is ditched, and either Amazon AWS or Google Cloud Compute is instead utilized, as platforms such as these are better suited to distributing workloads, or load balancing traffic with their offers of aspects like VPC (Virtual Private Cloud) and Elastic Load balancing which NeCTAR doesn’t offer.  Additionally, if the shift to AWS or Google were to happen in the future, we would recommend storing the videos in ‘Object Storage’ to improve the speed/handling of video files.  NeCTAR does offer Object Storage, but as we’re dealing with just a prototype system with very few videos at this stage, we’ll just be utilizing storing the videos in the file system of our VM (most likely ext4 file system). 

## 3.2    Project Environment
The Project Environment is split into 2 categories or phases: Development & Deployment.
### Development
All Team Members will be required to supply their own computing hardware, and their own development space (floor space / furniture) - whether that’s at their place of residence, or them locating somewhere within the University campus they can work.

The computing hardware they use, will be capable of supporting & running either VMWare Workstation or Oracle VirtualBox for housing a debian linux based Virtual Machine running Apache, PHP & MySQL.  Team Members will be responsible for setting up these Virtual Machines on their physical hardware themselves. 

The ‘main’ Development Server will consist of either a Compute Image on the Nectar Cloud, or a VPS on the Amazon AWS EC2 Compute Cluster.  Whichever option is selected, it will be based on a Debian Linux OS, running either Apache or Nginx, PHP (and required libraries), NodeJS (as needed for front-end ReactJS), and either MariaDB or MySQL.

### Deployment
As the platform being developed is just an initial ‘prototype’, deployment will most likely not extend past either the Amazon AWS or Nectar Cloud instance used for development.  As both of these platforms are limited to how long they can be used for free, it will be up to either Chris Fluke or the University to find & house a more permanent solution for the prototype, should they wish for access to it continues after 2018.

While web based access to the prototype platform conclude at the end of the year, Chris or the University would be free to redeploy it using the Code and instructions available at our repository on GitHub.

## 3.3   Project team training requirements
Below is a list of technologies or Languages which different team members require training in;

**Platforms**
- Github (Git) : Deven
- VMWare (Virtualization) : Wendy, Jackson

**Programming Exp.**
- AJAX (JSON) : Jackson, Wendy, Deven
- ORM (Object Relational Modelling) : Jackson, Wendy, Deven
- React : Danielle, Wendy, Deven.






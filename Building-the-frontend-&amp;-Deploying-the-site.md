The instructions are based upon building the React frontend, on the LAMP Stack VM - and then obviously running the site via Apache on this VM.    

It is suggested that these instructions should **_not_** be used on a Production/Live Server, as using git in this environment could open up the server to new security issues which hadn't been previously considered. 

1) Connect to your VM using your preferred SSH client

2) Well use the 'home' folder in debian (the equivalent of 'My Documents' & 'My Pictures' in Windows) to store our repository.  So navigate to this by simply typing `cd /home`

3) As debian has git built in, we don't need to install anything - so now we'll just pull the repo from github:   
`git clone https://github.com/BlissMediaSolutions/The-Coaching-ExcelleRater.git`
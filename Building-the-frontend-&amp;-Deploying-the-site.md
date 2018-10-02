The instructions are based upon building the React frontend, on the LAMP Stack VM - and then obviously running the site via Apache on this VM.    

It is suggested that these instructions should **_not_** be used on a Production/Live Server, as using git in this environment could open up the server to new security issues which hadn't been previously considered. 

1) Connect to your VM using your preferred SSH client

2) Well use the 'home' folder in debian (the equivalent of 'My Documents' & 'My Pictures' in Windows) to store our repository.  So navigate to this by simply typing `cd /home`

3) As debian has git built in, we don't need to install anything - so now we'll just pull the repo from github:   
`git clone https://github.com/BlissMediaSolutions/The-Coaching-ExcelleRater.git`   
[[/resources/git-clone.jpg]]   

4) Now change to the folder which holds the repo, and you should be in the (master) branch:   
`cd The-Coaching-ExcelleRater`      
[[/resources/git-repo.jpg]]   

5) Now we need to install all the required React libraries used by the project, (you can ignore any warnings in this process) so at the prompt type:   
`npm install`   
[[/resources/npm-install.jpg]]   
   
6) Now we have all the libraries, we need to 'build' the frontend so we can deploy it.  At the prompt type:   
`npm run build`   
[[/resources/npm-build.jpg]]   
   
Once built, our frontend will be located in the 'build' folder of our Repo.  Any files which already existed here were just from the previous build, and will be updated accordingly.
   
To make things easier, you may wish to use your FTP client here and copy the 'build' folder of the Repo on your linux VM, back to the Repo on your local (physical) machine where you do your actual coding.   
[[/resources/ftp-build.jpg]]

Now our frontend is all built, we can deploy it to the Apache web folder, so it can be served as a website.
With your FTP client, navigate to the folder in the Linux VM `/var/www/html`.  This is the 'root' folder for our website which Apache is serving.

Then copy the contents from the `build` folder of your repo, to this folder, and this will transfer the frontend.
Then copy the `php` folder to the Apache Web folder.
Once this is done, it should contain 2 folders 'static' & 'php', and a few files like 'index.html', 'service-worker.js' etc.   
[[/resources/apache-folder.jpg]]   

Now just open your Web Browser, enter the IP Address of your VM in the address bar & the website should load.   
[[/resources/web-deploy.jpg]]

**Note:** This platform does use videos for the Workflow, and these should be located in a 'videos' folder within the Apache Web folder structure.  This is not covered here.
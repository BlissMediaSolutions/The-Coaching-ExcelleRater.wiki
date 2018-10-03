The instructions are based upon setting up the database in your LAMP Stack Virtual Machine.   
If setting up the database on something like a AWS or NeCTAR instance, they will be almost identical, but do assume that PHPMyAdmin is already setup on the instance along with MySQL.
These instructions also assume that you have previously built the React front-end, and have copied the php folder to the Web Server.

If you wish to change the team names, sports types, usernames etc, these should all be changed prior to setting up the database.

1) Access the PHPMyAdmin website which should be running on your Virtual Machine, by typing the IP Address of your VM followed by phpmyadmin.  (In this case for demo here, we access `192.168.0.107\phpmyadmin` ) and enter the username & password.   
[[\resources\phpmyadmin-login.jpg]]   
   
2) Once logged in, click on `SQL` across the top tab, & copy and paste the code contained within the SQL Script `new-coaching.sql` located in the Repo, into the text box.    
[[\resources\phpmyadmin-sql.jpg]]

3) After pasting the SQL code, click on button marked **_Go_** in the bottom right-hand corner.   
[[\resources\phpmyadmin-sql-run.jpg]]   
   
-- this will now have setup the basic database --  

4) 
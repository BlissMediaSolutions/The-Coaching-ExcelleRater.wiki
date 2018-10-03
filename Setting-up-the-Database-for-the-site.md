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
   
_-- this will now have setup the basic database --_ 

4) Run the php script 'addusers'.  To do this, in our web browser we type type the IP Address of our Web Server, followed by '/php/addusers.php', so the web address should appear something like this:   
`192.168.0.107/php/addusers.php`   
[[\resources\addusers.jpg]]    
If the users were successfully added to the database, we should have a JSON style response displayed saying:   
`{"success":true,"data":"Users added successfully"}`
    
_-- this will now have added our users to the database --_

5) Now go back to the phpmyadmin, and within the 'coaching database' ~ you can check your in the coaching database, by if you see the following text across the top of the screen:
`Server: localhost »Database: coaching`
When in the coaching database, click on the 'SQL' tab across the top, and copy & paste the sql code contained within the file: `addsqldata.sql`   
[[\resources\addsqldata.jpg]]

6) Now just click on the button marked **_Go_** in the bottom right-hand corner, and this will insert the data.

_-- this will now have added the list of our videos to the database --_
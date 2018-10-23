**_Notes:_**
* The Unit Tests which have been created, are limited in scope, and are only designed to test the ORM query used, and that this will return data when it should - and doesn't return data when it shouldn't
* As Unit Tests were created after the initial PHP script was developed - it was not feasible to test the original PHP script itself (due to design), and some minor modifications needed to be made so that the script was encapsulated within a function, variables were passed to this function (no AJAX passing data), and the function returned 'true' or 'false' instead of a JSON object.
* The Unit Tests do not test whether the 'correct' data was returned - only if data is returned when it should be.
* Further extensive tests for adding data to the database, should be done using 'DbUnit' in conjunction with phpUnit, rather than writing data to our actual database.  Using DbUnit with the RedBean ORM may be problematic.
***

The Following instructions assume that your Test Runner is all setup and ready to be run, and that the phpunit folder has been copied to your Virtual Machine;
1. First connect to your LAMP Stack VM with your favourite SSH client (we’re using PuTTY here)
[[/resources/phpmyadmin/image1.jpg]]
   
2. Once connected via SSH, we need to change folders to where our unit tests are, which should be the phpunit folder :   
```cd /var/www/html/phpunit```   
   
3. Now just run the 'Test Runner' (assuming the Runner is called 'phpTest') by simply typing:   
```phpunit phpTest.php```   
[[/resources/phpunit.jpg]]
   
If your units tests all completed successfully, then you should see a line of text like this:
> OK (7 tests, 17 assertions)   
   
If any of your unit tests failed, PHPUnit should report the test name, the file name and the approx line number where the error was encountered.
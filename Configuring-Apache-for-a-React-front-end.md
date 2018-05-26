**_Notes:_**
* Debian 8 & 9 normally have their default root folder for websites as _“/var/www/html”_, but the Turnkey LAMP VM we’re using utilizes the default root from previous debian versions which was _“/var/www”_ – so we’ll be using this.
* Apache preferences using configuration files, over “.htaccess” files for websites. As Facebook (within their instructions) direct you to use .htaccess files for React, we’ll be using those.

***

    
1. First thing we’ll do is tidy up the webserver root folder, as there will probably be a few things in there already. So using your favourite FTP/SFTP client (here we’re using WinSCP), connect to your VM, and navigate to the folder _“/var/www”_
[[/resources/apache-react/image1.jpg]]
   
2. Create a new folder called _“/Webmin”_. Webmin is a web application which comes preinstalled on the TurnKey LAMP, so we’re going to shift this out of root, into its own subfolder.
    
3. Move the folders _“/cgi-bin”_, _“/css”_, _“/images”_, _“/js”_ and the 2 php files into the _“/Webmin”_ folder. The _“/test”_ folder you created earlier when initially setting up the VM, can either just be left as is, or you can delete it.    
[[/resources/apache-react/image2.jpg]]
    
4. First we’ll enable the mod_rewrite module for Apache. So using your favourite SSH client, type the following command in bash in the VM.   
```sudo a2enmod rewrite```    
[[/resources/apache-react/image3.jpg]]
    
5. Now we need to restart Apache, so that the module will become active, so at the bash prompt enter:    
```sudo service apache2 restart```
    
6. Now we need to modify our Apache configuration, so that when Apache sees a .htaccess file, it will follow its directions. So we’ll open up the configuration file using the nano editor    
```sudo nano /etc/apache2/sites-available/000-default.conf```
    
7. Add the following lines into the configuration file immediately below ```<VirtualHost *:80>```    
_**Important**_ - make sure you correctly indent the code as shown using _**‘tab’**_ and not spaces, as Apache is fussy about these things.   
   ```
   <Directory /var/www>
        Options Indexes FollowSymLinks MultiViews
        AllowOverride All
        Require all granted
   </Directory>
   ```
   [[/resources/apache-react/image4.jpg]]
   
8. Save and quit out of the nano editor using “Ctrl-X”, and then restart the Apache Server again using bash:   
```sudo service apache2 restart```
   
9. In all these processes, particularly after modifying the apache configuration – if the Apache service wont restart, and instead throws an error (see image below), this means you have made a mistake/error (like in the configuration file) and Apache is unable to restart due the mistake. So go back to the previous step and check what you typed.
[[/resources/apache-react/image5.jpg]]
    
10. You should be ready to both test .htaccess rewrites are working, and that you can load the React App. Copy the React build from the Repo on your Hard Disk, to the _“/var/www”_ web root folder. If the .htaccess file isn’t part of the build folder in your Repo, you should be able to find it in the “public” folder of the Repo – so copy it from there, to the “/var/www” folder in the VM.
    
     **Note** – the .htaccess file is typically a hidden file, and in the future your SFTP/FTP may not display it (as its hidden). That’s fine, as we know it’s there, and we can still modify via the nano editor via SSH.    
[[/resources/apache-react/image6.jpg]]
    
11. Now we’ll test that Apache is being directed by the .htaccess file, by purposely adding incorrect information to it, which should force the web browser to a 500 error page.
Using your SSH client, open up the .htaccess file in nano:    
```sudo nano /var/www/.htaccess```    
[[/resources/apache-react/image7.jpg]]
    
12. Within the .htaccess file, after the command _“RewriteEngine On”_, add something random which shouldn’t make any sense. In this case, we’re adding “foobar”.    
Then save the file via “Crtl-X” and quit nano.    
[[/resources/apache-react/image8.jpg]]
    
13. Now restart the Apache service again via:    
```sudo service apache2 restart```
    
14. Now open up your web browser, and in the URL bar type the IP of your VM, and hit enter.
If Apache is following the commands in the .htaccess file, you should get a 500 Error Page – due to the nonsense command (_“foobar”_) which you added to the .htaccess file.
[[/resources/apache-react/image9.jpg]]
    
15. Now go back Step 11, open .htaccess with nano and delete the nonsense command you added. Then “Crtl-X” to save and quit. Then restart Apache service again:    
```sudo service apache2 restart```
    
16. Now if you load the IP Address of your VM in your web browser, your React App should load.
[[/resources/apache-react/image10.jpg]]
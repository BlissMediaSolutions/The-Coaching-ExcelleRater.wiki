1. First connect to your LAMP Stack VM with your favourite SSH client (we’re using PuTTY here)
[[/resources/phpmyadmin/image1.jpg]]
   
2. First we need to install an additional php library which phpmyadmin uses:   
```sudo apt-get install php7.0-mbstring```
   
3. As we’re using PHP7, we can’t just install it via apt-get (as with version 5 of PHP), so firstly at the bash prompt, change the directory to /usr/share    
```cd /usr/share```
    
4. Download phpmyadmin:    
```wget https://files/phpmyadmin.net/phpMyAdmin/4.5.4.1/phpMyAdmin-4.5.4.1-all-languages.zip```
    
   Unzip it:    
```unzip phpMyAdmin-4.5.4.1-all-languages.zip```   
    
   Rename the folder:    
```mv phpMyAdmin-4.5.4.1-all-languages phpmyadmin```    
    
   Change its Permissions:    
```chmod -R 0755 phpmyadmin```    
    
5. Now we’ll use our nano editor to configure apache so that it can find phpmyadmin correctly    
```sudo nano /etc/apache2/sites-available/000-default.conf```   
[[/resources/phpmyadmin/image2.jpg]]
    
6. At the end of the file add the following configuration:
   ```
   Alias /phpmyadmin “/usr/share/phpmyadmin/”    
   <Directory “/usr/share/phpmyadmin/”>    
        Order allow,deny    
        Allow from all    
        Require all granted    
   </Directory>    
   ```
   [[/resources/phpmyadmin/image3.jpg]]
   
7. Then save & quit nano with: Ctrl-X, and restart the apache service:    
```sudo service apache2 restart```   
    
8. Now open your web browser, and for the URL type the IP of your VM followed by _‘/phpmyadmin’_ and you should be taken to the phpmyadmin home page:   
[[/resources/phpmyadmin/image4.jpg]]





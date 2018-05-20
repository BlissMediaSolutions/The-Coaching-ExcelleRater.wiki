_**Introduction:**_

A Virtual Machine (VM) is an emulation of a computer system. Virtual machines are based on computer architectures and provide the functionality of a physical computer, but within an emulator.

One of the most common types of basic Web Servers is a LAMP Stack. LAMP is an acronym meaning: Linux, Apache, MySQL, PHP/Pearl/Python – and with this basis, we can host/run a lot of different types of Web Sites and Web Applications.

In our approach here, we’ll be setting up a LAMP Stack VM running Debian 8 “Jessie” as the Operating System, Apache HTTP Server to serve web pages, MySQL as our database, and PHP as the Server side scripting language. While we’ll be using a base LAMP Stack VM from Turnkey Linux, we’ll also then be installing additional tools & languages which don’t come pre-packaged within the stock VM.

[resources/lamp_stack.png]
![lamp tack](https://github.com/BlissMediaSolutions/The-Coaching-ExcelleRater/blob/master/others/lamp_stack.jpg)
![linux](https://github.com/BlissMediaSolutions/The-Coaching-ExcelleRater/blob/master/others/linux.jpg)

_**Notes:**_

* Either VMWare or Oracle VirtualBox can be used – these instructions are written from the point of view of using VMware Workstation, on a Windows PC.
* Screen images may slightly differ – as these are from VMWare Workstation 12.5
* Some AntiVirus software for Microsoft Windows come with their own LAN driver, and can cause issues with the Virtual Machine not getting an IP Address – this scenario is not covered here, but generally try the VM Network Adapter with different types of connections (i.e: Bridged / Nat) until the Virtual Machine receives one.

_**Additional Tools required:**_
* An SSH/Telnet Client. In these instructions here, we’ll be using [PuTTY](https://www.putty.org/)
* An SFTP/FTP Client. In these instructions here, we’ll be using [WinSCP](https://winscp.net/eng/index.php)
* A Text Editor for Coding. In these instructions here, we’ll be using [Atom](https://atom.io/)

1. Log into Swinburne ELMS, download and install VMWare Workstation 14 (& input your serial key)
![](https://github.com/BlissMediaSolutions/The-Coaching-ExcelleRater/blob/master/others/SettingLamp/1.PNG)

2. Download the TurnKey Linux LAMP Stack VM from here (download the 392MB VM file, which has an .ova file extension): https://www.turnkeylinux.org/lampstack (file name: turnkey-lamp-14.2-jessie-amd64.ova)

3. Start VMWare Workstation, and in the Home Screen, click on “Open a Virtual Machine”, and select the TurnKey file you previously downloaded & import it.
![](https://github.com/BlissMediaSolutions/The-Coaching-ExcelleRater/blob/master/others/SettingLamp/3.PNG)

4. Now that the TurnKey LAMP VM, has been imported, it should be listed among your available Virtual Machine’s. Here you can also change the hardware dedicated to the Virtual Machine, whether upgrading from 512MB RAM, or increasing the number of CPU’s.
Note: While the Hard Disk is ‘displayed’ as 20GB, this means how much space it can consume or grow to – currently it will just be around 1GB of space used on your physical hard disk in your computer.
![](https://github.com/BlissMediaSolutions/The-Coaching-ExcelleRater/blob/master/others/SettingLamp/4.PNG)

5. Power on the Virtual Machine, and wait for it to go thru its initial loading sequence.
![](https://github.com/BlissMediaSolutions/The-Coaching-ExcelleRater/blob/master/others/SettingLamp/5.PNG)

6. Now that the Virtual Machine has booted up, you need to create a root password for the Linux OS (the equivalent of the ‘Administrator’ on a Windows machine). Once you’ve typed in the password, click on “OK”.
![](https://github.com/BlissMediaSolutions/The-Coaching-ExcelleRater/blob/master/others/SettingLamp/6.PNG)

7. Now create a _**Root **_password for MySQL. To keep things simple on this Virtual Machine, you may want to use the root password you used for the Linux OS.
![](https://github.com/BlissMediaSolutions/The-Coaching-ExcelleRater/blob/master/others/SettingLamp/7.PNG)

8. When you get to the screen saying “_**Initialize Hub Services**_” just click on “Skip”, as we don’t want to configure this.

9. When you get to the screen saying “_**System Notification and Critical Security Alerts**_” just click “Skip” again, as we don’t want to configure this. (If we were using this VM image on public facing infrastructure, then you should configure these – but this is a private VM on our own machine, so we won’t bother).

10. You should now be asked if you want to install Security updates – click “_**Install**_”. If your Virtual Machine fails to install security updates (because it wasn’t able to get an IP Address via DHCP), that’s fine – as we can install them later via Bash.
![](https://github.com/BlissMediaSolutions/The-Coaching-ExcelleRater/blob/master/others/SettingLamp/10.PNG)

11. After installing updates (or clicking on “Skip”) you should have a basic screen, displaying the IP Address of your VM, along with the Port numbers for different Services. This signifies that your (basic) LAMP Stack VM is set up and ready to use.
![](https://github.com/BlissMediaSolutions/The-Coaching-ExcelleRater/blob/master/others/SettingLamp/11.PNG)

12. Now start up your favourite SSH Client (here we’re using PuTTY), and connect to the VM via the IP Address listed in the screen of VMWare. You should have the Port set to 22 – the default port for SSH.
![](https://github.com/BlissMediaSolutions/The-Coaching-ExcelleRater/blob/master/others/SettingLamp/12.PNG)

13. Log into the VM as “root”, using the password you previously set for the root user account.
![](https://github.com/BlissMediaSolutions/The-Coaching-ExcelleRater/blob/master/others/SettingLamp/13.PNG)

14. First up, we’ll check to see if there are any updates available for our LAMP Stack. At the bash prompt type the command below and hit ‘Enter’:
```
turnkey-install-security-updates
```

15. Now we’ll install sudo for Debian. At the bash prompt type the command below, and hit ‘Enter’
```
apt-get install sudo
```

16. Now we’ll update the debain sources list to add the PHP7 repository, so we can upgrade from PHP5.6 to PHP7. Enter the following to open the sources list with the nano editor.
```
sudo nano /etc/apt/sources.list.d/sources.list
```
![](https://github.com/BlissMediaSolutions/The-Coaching-ExcelleRater/blob/master/others/SettingLamp/16.PNG)
Now using the nano editor, we need to add the following 2 sources
```
deb http://packages.dotdeb.org jessie all
deb-src http://packages.dotdeb.org jessie all
```
Once you’ve finished using nano, press “Ctrl-X” to save & quit.

Now we need to get the GPG key which supports the PHP Repo we’ve just added to our sources list. At the bash prompt enter:
```
wget https://www.dotdeb.org/dotdeb.gpg
sudo apt-key add dotdeb.gpg
```
Now we’ll do an update;
```
sudo apt-get update
```
And we’ll install PHP7
```
sudo apt-get install php7.0 php7.0-mysql php7.0-xdebug
```
Now we’ll disable PHP5 (the default in our VM), and enable PHP7
```
a2dismod php5
a2enmod php7.0
```
And we’ll restart our Apache Server so its using PHP7
```
service apache2 restart
```
And finally, check the PHP version to see that it updated.
```
php -v
```
![](https://github.com/BlissMediaSolutions/The-Coaching-ExcelleRater/blob/master/others/SettingLamp/16(2).PNG)

17. Now we’ll install PHPUnit (a unit testing framework for PHP), which will allow us to write Unit Tests for our PHP code.
```
wget https://phar.phpunit.de/phpunit-6.5.phar
chmod +x phpunit-6.5.phar
sudo mv phpunit-6.5.phar /usr/local/bin/phpunit
```
And then test that PHPUnit installed successfully by checking its version
```
phpunit --version
```
![](https://github.com/BlissMediaSolutions/The-Coaching-ExcelleRater/blob/master/others/SettingLamp/17.PNG)

18. Now we’ll install NodeJS (version 8) and npm – as they are a requirement for having a frontend developed with React – or for running a Node backend (instead of PHP);
```
sudo apt-get install curl python-software-properties
curl -sL https://deb.nodesource.com/setup_8.x | sudo -E bash -sudo apt-get install nodejs
```
Now check that NodeJS version 8, and npm have been installed:
```
node -v
npm -v
```
![](https://github.com/BlissMediaSolutions/The-Coaching-ExcelleRater/blob/master/others/SettingLamp/18.PNG)

19. Finally, we’ll create a simple PHP script, which we’ll load into Apache, to test that Apache & PHP are working correctly.
Open up your text editor of choice and write this simple script, then save the file as
“_**Index.php**_”
```
<?php
phpinfo();
?>
```
![](https://github.com/BlissMediaSolutions/The-Coaching-ExcelleRater/blob/master/others/SettingLamp/19.PNG)

20. Now open up your FTP/SFTP client, set hostname as the IP Address for your LAMP Stack VM, username = “root”, and type in the root password you setup for the Linux OS of the VM.
![](https://github.com/BlissMediaSolutions/The-Coaching-ExcelleRater/blob/master/others/SettingLamp/20.PNG)

21. Now we need to navigate to the folder on a Linux VM, where Apache runs websites from. By default, you’ll open to the folder “_**/root**_”. So you need to go back to the actual root of the drive, and navigate to “_**/var/www**_”. Once inside this folder, create a new folder (here I created one called “test”), and copy the index.php file you created earlier into it.
![](https://github.com/BlissMediaSolutions/The-Coaching-ExcelleRater/blob/master/others/SettingLamp/21.PNG)

22. Finally, open up your web browser, and in the URL bar, type in the IP Address of your VM, followed by the name of the folder you created, followed by ‘index.php’ (the file we created).
In this case, my VM was at 192.168.0.105, I created the folder ‘test’, so the URL path should look like:
```
192.168.0.105/test/index.php
```
![](https://github.com/BlissMediaSolutions/The-Coaching-ExcelleRater/blob/master/others/SettingLamp/22.PNG)
If everything went correctly with your installation & configuration, you should now have a web server setup and functioning which you can test your web development on.
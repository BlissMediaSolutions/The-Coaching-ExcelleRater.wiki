_**Introduction:**_

A Virtual Machine (VM) is an emulation of a computer system. Virtual machines are based on computer architectures and provide the functionality of a physical computer, but within an emulator.

One of the most common types of basic Web Servers is a LAMP Stack. LAMP is an acronym meaning: Linux, Apache, MySQL, PHP/Pearl/Python – and with this basis, we can host/run a lot of different types of Web Sites and Web Applications.

In our approach here, we’ll be setting up a LAMP Stack VM running Debian 8 “Jessie” as the Operating System, Apache HTTP Server to serve web pages, MySQL as our database, and PHP as the Server side scripting language. While we’ll be using a base LAMP Stack VM from Turnkey Linux, we’ll also then be installing additional tools & languages which don’t come pre-packaged within the stock VM.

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

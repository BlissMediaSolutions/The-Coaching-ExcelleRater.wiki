# 4. Interface Requirements

  

## 4.1 User Interfaces  
The following  designs are initial and to be more refined during each sprint.

Home page:

![](https://lh6.googleusercontent.com/T9UOhQfmmZlnm7O4_muZg9wrYyScwF3XkHwEINOZceq4eAp1QfKNoZRiFud6zJ8NmmtV7T53TzKdJp94SLhd4hXIGt7uJlX_jLk2AqEij_4ca0-k6z2TwraJo00V3rl7SYIPy37_7RTOHjQ3pw)

  
  
  

Login Page:

![](https://lh6.googleusercontent.com/eEAniSpmGpnFv4-PTl4FzTjBED-ac-x_j6ZxMq9O_1hbMl0nHkXZS_ZQzoLkqAQ_GLaT-h7vt1R58hyeUxkh952kCV7Mc35l-uHDKSKluq6CXeQrvfADedY_2OD5365XEG38nVJO)

  

Video/Decision Making Page:

  

Coach view

  

![](https://lh5.googleusercontent.com/ChbZcAVYPrLRvISMg8Ed0M2Mb6rnKoq9SNAYaloOsbf4GRrpsflXy5dtD-peNkNDg9nYkrUu2mDAk0pWpMuUSuyHl2ucfeIXv04bvOM5wokEgATwHzePszPv_C8NO2buuf9U7A2V)

Player view

![](https://lh6.googleusercontent.com/neGHjwgyaw9hJG00s7LE7Zfh9BFn2uNciTDNHJ8vKgFZXQvUs3JpMn2wys1ug5zZb4ioZy7zhONZdlhfRxaIbX5K68Ezf9I7bP-ruNGOHjOu7jsIaOYpgl85gQFe-8BcVpyr0mJW)

  
  

Playe views the result

  

![](https://lh5.googleusercontent.com/YVRfhP-n9TWeN-v3d_qdNuK_BdqEK-b9ZWHwtphYTp3MuFWwkNEoni4VERoet7DxYgr-dzfwykb2NNsj7JzWjC3bLXdO9olwx-Rclvd51orEspyoRDSsTuyoSSqKBriJ1qghhR6p)

  
  

## 4.2 Hardware Interfaces

The software has no defined hardware interface requirements.

  
  

### 4.2.1 Software Interfaces

Database: MySQL (v 5.7.21)

Web server: Apache/2.4.10 (Debian)

PHP: PHP 7.0.29-1

ORM: RedBeanPHP 5.1

All backend software, the database, web server and PHP will be on the same virtual machine.

  

The site’s Javascript will make a call to the web server. Apache identifies that the file is PHP by the extension of the file request. Apache will then pass the file to PHP which will then process the file. The output will be returned to Apache which will then serve the data to the client.

PHP will query the MySQL database directly. The RedBeanPHP library will be used in order to provide an interface to the database so that it may be mapped to PHP objects, while also providing security - as the ORM system maps to a database table and doesn’t utilize SQL code. By the exclusion of SQL code within the PHP, the platform is protected against SQL Injection attacks.

  
  
  
  
  
  
  

### 4.2.2 Communication Interfaces

An internet connection will be required for the client to contact the web server. This connection can be HTTP, or the system administrator deploying the service may use a certificate in order to encrypt the communication and use HTTPS.

  

However it is entirely possible that someone in possession of the software could deploy it within a local network not requiring internet access. That would just restrict the usage to that LAN.
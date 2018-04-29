### 7. Security
Security is an essential part which need to be considered to keep the product dependability. Building a secure software is not only developer responsibility but also the need for all the stakeholders including users, project managers, business analysts, etc.

**Hardware**

The security aspect is controlled with a secure platform key, username and password when utilizing the Nectar Virtual machine. Besides, it is a responsibility for developers and users to protect their own machines.

**Software**

The product is developed in the high-level programming languages which themselves have the security implications. However, it is not enough to fully secure the whole software aspect, especially in some aspects.

a) XSS Attack

Cross-Site Scripting (XSS) is a type of injection in which malicious scripts are injected into. It occurs when there is an malicious attack in the form of browser side script to a different end user. Besides the malware is spread anywhere a application utilizes  input from a user. To prevent this, XSS prevention rules can be applied:

1. Never insert untrusted data (except in allowed locations).
2. Html escape before inserting untrusted data into html element content.
3. Attribute escape before inserting untrusted data into html common attributes.
4. JavaScript escape  before inserting untrusted data into JavaScript data common attributes.
5. CSS escape and strictly validate before inserting untrusted data into HTML style property values.
6. URL escape before inserting untrusted data into HTML URL parameter values.
7. Sanitize HTML markup with a library designed for the job.
8. Prevent DOM-based XSS

b) SQL Injection Attack

SQL Injection (SQLi) refers to an injection attack wherein an attacker can execute malicious SQL statements (also commonly referred to as a malicious payload) that control a web application’s database server. Utilizing Object-Relational Mapping (ORM) which converts data between incompatible type systems using object-oriented programming languages to communicate with the database on the backend gives ability to against the SQL Injection.

Furthermore, there are few steps which can be utilized as the basic practices for the web application security:

1. Sanitize inputs at the client side and server side.
2. Encode request/response.
3. Use only current encryption and hashing algorithms.
4. Do not allow for directory listing.
5. Do not store sensitive data inside cookies.
6. Check the randomness of the session.
7. Set strong password policy.
8. Do not store sensitive information in a form’s hidden fields.
9. Hide web server information.
10. Make sure third party libraries are secured.

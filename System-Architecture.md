 # System Architecture
    

  

3.1.  Platform Architecture
    

  

The System Architecture of “The Coaching Excellerator” which is to be developed, is best represented by the Technology Stack diagram seen below. The Architecture is made of the ‘Back-end’ which is a Debian Virtual Machine running Apache Web Server and MySQL database, while utilizing the languages/frameworks of PHP, RedBean PHP (for ORM operations) and NodeJS (which is required by ReactJS on the front-end). The ‘Front-end’ refers to a user’s web browser (such as Chrome, Firefox, Opera or Safari), which displays/renders the platform’s pages where the front-end site utilizes HTML5, ReactJS with Bootstrap.

  

Communication between the front-end and back-end is performed via AJAX. By Utilizing AJAX, the front end can query the back-end for data via a HTTP Request object, then modify the DOM of the front-end, so the website page doesn’t need to be reloaded. In essence, this leads to a front-end driven platform, where the back-end is only queried to supply data or update data (from the database), as everything else is driven by the front-end.

  

![](https://lh6.googleusercontent.com/wPmE6wE3xIZ8CcNffOFNo9zkZwihPMGXx6HCBfYomq0SB0t3fauy7Bww5kgvYzooeal523FR6jThWDcojwB_OPppK-v0oR6zP7yYQr4hzQkUVmzOWEorEXBor4wGik2BbuhYw6cgWdEQpyKy6Q)

  

The platform will be developed utilizing an MVC architecture approach that divides the platform into three interconnected parts. This is done to separate internal representations of information from the ways information is presented to and accepted from the user.

In essence, the user will see the ‘View’, while they interact with the ‘Controller’. The ‘Controller’ updates the ‘Model’, and the ‘Model’ notifies the ‘Controller’ of any updates, while the ‘Controller’ updates the ‘View’ which the user sees.

  

![](https://lh6.googleusercontent.com/otQSG68ti4lvzy-hl5-ZDGROBq4nqMwSIFlZKZODuSlXDZp-_cZcmPGFsmsbSXCgT8Xgh62Hvrs3MIkgruTvbqGnHHWqvsVluQaDKfZcet03XVzBc2sFZyxIZHez0t-eEqtOShUJXW1taNsQYw)

  

The Database utilizes an entity-relationship design, which is a common approach for platform using a SQL based database. This design allows us to query appropriate data, given its relationship to other data.

![](https://lh6.googleusercontent.com/sbZrwwFigAyrc4ssGRIb6priQXIhzEUfUyxB9uDTph6Vsvqr5PMNUZrHcZ23ZuzJcENU7gUiRXVqU57KVnqvhDOjCqGvukqgPi4W9fC8f_WdXKLZiZ3LebA4MAqgQpQ3eIIPXUo2g6W5k8wQqQ)

  
  

3.2 PHP vs Java

The ‘The Coaching ExcelleRater’ project could be developed with various backend languages. However, they are narrowed down to two possibilities with PHP and Java owing to the individual member experience.

### Java

Java was designed as a general-purpose programming language for building standalone applications. When Java was released by Sun in 1991, it was initially being used to program consumer electronics like VCRs.

  

Java is a compiled language, so when you compile code it’s turned to intermediate binary for the specific operating system running your software. Its applications are compiled into bytecode that can run on implementations of the Java Virtual Machine (JVM). The JVM helps bridge the gap between source code and the 1s and 0s that the computer understands. Any machine that has the JVM installed can run Java.

  

In development, Java is primarily a server-side language for the web, and the programming language of choice for mobile development on the Android platform. It also still has a decent presence on the front-end as a Java applet, although this is falling out of favor due to security concerns.

### PHP

PHP (Hypertext Preprocessor) is a general purpose scripting language that quickly became the de facto server-side language of choice for [](https://www.upwork.com/hire/web-developers/) web developers after its initial release in 1995. It’s got an advantage in that it was designed and created for the web, versus languages that were adapted to the web (like Ruby or Python). Today, a majority of websites run on PHP, and PHP programmers are still in high demand thanks to its role as the foundation for content management systems (CMS) like WordPress, Drupal, and Joomla and a number of modern frameworks like Laravel, Symfony, and CakePHP that have accelerated development with this mature language.

  

### Group Decision

Both PHP and Java have its own advantages and outstanding features to be used in the project. However, PHP is selected as our back-end language because it provides an easier and simpler not only to customize but also to rebuild. Furthermore, the PHP based web application can be developed with any text editor or IDE, on any platform.

Table below illustrates the different between PHP and Java to highlight the group decision of choosing PHP over Java for the backend.

  
  
  
  

  


|                      | PHP                                                                                                                                                                                                  | Java                                                                                                                                                                                                                                                       |
|----------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Type of Language     | Interpreted language which can be run as is in their respective runtime environment and can be seen as an easier and favorite programmer productivity                                                | Compiled programming language which can run on any operating system regardless of where it was written                                                                                                                                                     |
| Safety of Memory     | PHP is weakly typed, which means that it will automatically convert data of an incorrect type into the expected type.                                                                                | A safe language. It cannot freely read or write on the file system of the user, it cannot peek at the content of the clipboard (unless some safety locks are opened), it cannot act on an upload field, etc. to avoid harming the user.                    |
| Leaking Memory Issue | If this happens, it does not impact the health of the entire server (owing to its separates apache worker process).                                                                                  | If this happens, all of the java virtual machine (JVM) is impacted. This leads to Java become unsuitable for low end shared web hosting environment.                                                                                                       |
| Type Checking        | Uses dynamic type checking (at runtime). This allows programmers to freely assign types at their leisure, which increases the number of language features and makes the programming practice easier. | Uses static type checking- at compile time. This allows many type errors to be caught early in the development cycle. However, a static type-checker would almost find a situation to raise a type of error, thus prevent the program from being executed. |
| Basing Type          | Prototyped-based.                                                                                                                                                                                    | Class-based inheritance - a top down, hierarchical, class-based relationship whereby properties are defined in a class and inherited by an instance of that class (one of its members).                                                                    |
| Executed Place       | In the actual server. Showing webpage is not an issue even the client does not have the right program.                                                                                               | On client’s computer. Which means if the client does not have the right program (i.e. Java Runtime Environment) the webpage does not appear.                                                                                                               |
  
  

3.3 Angular vs React

  

Note: This is based on Angular v2+, which uses Typescript instead of Javascript, which AngularJS (v1.x) didn’t.

### Angular

Angular is a complete Framework and provides a lot of the features required for a modern web application out of the box. Some of the standard features are:

-   Dependency injection
    
-   Templates, based on an extended version of HTML
    
-   Routing, provided by @angular/router
    
-   Ajax requests by @angular/http
    
-   @angular/forms for building forms
    
-   Component CSS encapsulation
    
-   XSS protection
    
-   Utilities for unit-testing components.
    

### React

React isn’t a complete framework and instead uses a minimalistic approach to begin, by just having a bare library to start. If we’re looking at just React, here’s what we have:

-   No dependency injection
    
-   Instead of classic templates it has JSX, an XML-like language built on top of JavaScript
    
-   XSS protection
    
-   Utilities for unit-testing components.
    

  

Not much. And this can be a good thing. It means that you have the freedom to choose whatever additional libraries to add based on your needs. The bad thing is that you actually have to make those choices yourself. Some of the popular libraries that are often used together with React are:

-   [React-router](https://www.sitepoint.com/react-router-v4-complete-guide/) for routing
    
-   Redux for application state management
    
-   [Fetch](https://developer.mozilla.org/en/docs/Web/API/Fetch_API) (or [axios](https://github.com/mzabriskie/axios)) for HTTP requests
    
-   A [wide variety of techniques](https://github.com/MicheleBertoli/css-in-js) for CSS encapsulation
    
-   [Enzyme](https://github.com/airbnb/enzyme) for additional unit-testing utilities.
    

### TypeScript

TypeScript is a new language built on top of JavaScript and developed by Microsoft. It’s a superset of JavaScript ES2015 and includes features from newer versions of the language. You can use it instead of Babel to write state of the art JavaScript. It also features an extremely powerful typing system that can statically analyze your code by using a combination of annotations and type inference.

There’s also a more subtle benefit. TypeScript has been heavily influenced by Java and .NET, so if your developers have a background in one of these languages, they are likely to find TypeScript easier to learn than plain JavaScript (notice how we switched from the tool to your personal environment). Although Angular has been the first major framework to actively adopt TypeScript, it’s also possible to use it together with React.

  

3.4 Further Analysis on Potential Front End Languages

  

Comparison of front end technologies and why we went with React:

There are a vast number of reasons why the team has decided to go with react as its primary front-end JavaScript framework. Some of these being how it compares to other similar frameworks and an overview of React and its benefits.

### Angular:

The main rival to react as far as popularity goes it Angular, Angular is currently in version 5 and is a similar framework to react (a SPA framework). You can get plugins such as ng-router to add routing support, like reacts “react-router” and out of the box angular comes with a series of ng functions that can attached as attributes to markup and fired when the DOM (document object model) is rendered. However as great as angular can be it has some key flaws which is why we are not using it. Throughout its lifecycle as stated before it has seen 5 major version updates, however between the migration of version 1 to version 2 the Angular team decided to change the syntax heavily (arguably for the better) and remove things such as “two way data binding” as it was performance taxing in favour of one way data flow, but with this developers learnt Angular 1 would have to relearn what is essentially an entirely different framework which is not cross compatible with the older angular 1. This means you cannot simply migrate an angular 1 project to angular 2 without a full rework and support for angular 1 is not continued to this day by the team, meaning that in future versions of ECMA script and JavaScript updates would not be implemented into the framework. For this reason, angular was ruled out as they have shown a lack of long term sustainability for there framework and as all the group members only know angular 1, it would take too long to learn angular 5 (an essentially totally different framework) when other frameworks offer so much more.

  

### Vue:

The next framework we will look at is Vue JS. Vue can almost do anything react can (react is lightweight by default so this makes sense) with some extra features on top. It has amazing out of the box support for integration with state management tools such as REDUX or FLUX, is performant and was created by a break away ex google developer. However, unlike Angular which is backed and created by google and React which is backed and created by the Facebook team, Vue does no have a large company behind it supporting it, therefore there is no guarantee between updates that the team might not make a breaking change that a well-funded framework would have picked up in the testing phase. However on the positives, Vue is slowly overtaking React in git stars (link below in a later section). Key things that made us choose react over Vue was that if you google front end jobs anywhere in the world you will notice that it is currently extremely rare for the clients to be requesting Vue knowledge as company’s (especially large corporations) like to go with trusted and widely used frameworks as they have the best support, least issues and most stack overflow posts to resolve odd issues.

### React:

Lastly React, it uses JSX (optional but everyone uses it) to render DOM elements through JavaScript using the “[Virtual DOM](https://reactjs.org/docs/faq-internals.html)”. This is one key thing that sets React apart, because the virtual DOM is much faster at rendering than the regular DOM. The way it works is the virtual DOM can be stored in memory and cached, when there is a DOM change the new DOM is compared to the virtual DOM in memory (raw structure) and React only re renders what has changed (this is big as rendering can take a long time) rather the re rendering the whole DOM or larger sections. It also heavily pushed developers to use modular components and think about things in components. This is great as each developer can work on a component and not a page and not worry about doubling up on code (also vastly more maintainable and scalable). Furthermore within our group two of us are front enders in the industry, Jackson and Luke and both know React (and are actively working on React projects). With this knowledge Luke and Jackson could teach the group members and it would be easier then something like angular and the application will be developed faster as there is no new frameworks to learn first which can take weeks.

In conclusion all the frameworks are solid but React was always going to be the clear choice; the market demand for it is so high, two developers on the team already know and endorse it, it is backed by Facebook, it is the most popular SPA framework statistically and is the fastest of the frameworks listed. As you can see React was the clear choice for our team and this project.

### Front end preprocessor decision:

CSS 3 (the current supported version) is quite limited, it does not support variables (CSS 4 does but it is not supported without using a transpiler) so each color has to be manually written, it does not support custom functions, or nested styles, for example selecting some elements with in a class in CSS vs SASS

There are 3 main pre-processors that you can use, SASS, LESS and Stylus. SASS is a lot more extensible with its SASS Script. Less and Stylus can also write mixings and functions but not as extensive as SASS. Stylus has the most unique syntax and is lightweight similar to LESS. SASS and LESS Syntax is near identical minus small things like variable declarations and imports. But at the end of the day this is personal preference. They can all achieve the same result, but we went with SASS for these reasons. Firstly it is the most popular of the three, with even Bootstrap moving over to SASS with Bootstrap 4 (Bootstrap being the most popular front end framework in the world). Because it is the most popular you will see more clients requesting people to know it over LESS and Stylus (Although once you learn SASS it is so similar to LESS that you practically know LESS as well).

Other front end technologies worth noting:

For the initial setup of the front end we will be using [create react app](https://github.com/facebook/create-react-app/blob/master/packages/react-scripts/template/README.md). The reason for this is it pool together a bunch of best practice front end technologies and bootstraps a start up react project for you. Using this means we get the latest version of webpack (our task runner), things such as babel for transpiling, mocha if we wanted to run unit test or health checks and a bunch of scripts and dev server tools for fast iteration and hot reloading. We will extend webpack to support automatic compilation of the SASS and to run things like auto prefixer on the post processed SASS so we don’t need to write any vendor prefixes.
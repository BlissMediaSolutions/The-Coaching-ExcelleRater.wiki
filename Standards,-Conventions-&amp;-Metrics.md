## 3. Standards, practices, conventions and metrics
### 3.1 Purpose
This section covers the standards utilized in the project for ensuring the software quality in satisfying its libraries, applications, documents. In addition, they also serve as the development guidelines throughout the projects.

This section also includes practices that the development team shall adhere to, and will be assessed against.

These standards and practices are the basis to ensure and measure quality of the project’s deliverables. The detailed procedure for assessment against the standards and practices can be found in the Reviews and Audits section.

All documentation (including the full Git repository) will be available for the client upon completion of the project for any future usage.

### 3.2 Standards
The following standards will be used as the basis for quality control in this project. They shall be adhered to closely throughout the software life cycle. Standards will be reviewed to ensure that they are being met.

#### 3.2.1 Coding Standard
The following language-specific standards are used.
* PHP7, AJAX/JSON and SQL standards.
* RedBean ORM framework
* ReactJS and SCSS coding standards.

#### 3.2.2 Documentation Formatting Standard
* Where possible, all text documents will be written in Markdown format in GitHub Wiki page.
* `[[Header]]` is used for defining the link to the header of each section.

List is used as:
* a. Unordered

`* *Item 1`

`* *Item 2`

`*  Item 2a`

`*  Item 2b`

* b. Ordered

`1. Item 1`

`1. Item 2`

`1. Item 2a`

`1. Item 2b`

* In each section, headers are written as follow:

`# Used for <h1> tag`

`## Used for <h2> tag`

`##### Used for <h4> tag`

* All attached images are taken from the Git folders:

`![Logo](/images/logo.png)`

`Format: ![Alt Text](url)`

* Quoting code is put inside a quotation table

```
function ();
```

* Table is created by assembling a list of words and dividing them with hyphens “-“ for the first row only and each column us separated with “|”:
```
First Header | Second Header
------------ | ------------- 
```

Content from cell 1 | Content from cell 2

Content in the first column | Content in the second column

#### 3.2.3 Filename/Location standards
* All file and folder names will be lowercase with the exception of the design folder where uppercase characters are allowed for differentiation.
* There shall be no whitespace (spaces) in filenames. Instead, hyphens “-“ is used for connecting multiple words.
* Coding files shall be organized in folders in this structure \trunk\
* Management/Administration related files are kept within the GitHub Wiki page section (for publicity) and in Google Drive (for team exchanging and editing).
* Multiple related files with similar content such as the meeting minutes are to be stored within an appropriately named encapsulating folder in Google Drive.

**Document Tree**

The following document tree describes the Git structure. Additional folders may be added at the discretion of team members after consulting with the Git champion.

**a. Coding document**
```
repo
\trunk
      Design
           pic1.png
           pic2.png
           pic3.png
config
php
          file1.php
          file2.php
public
scripts
          file1.js
          file2.js
sql
file1.sql
src
README.md
LICENSE
package-lock.json
package.json
yarn.lock
```
**b. Management/Administration related files for publicity**
GitHub Wiki Page, following by clone link https://github.com/BlissMediaSolutions/The-Coaching-ExcelleRater.wiki.git

#### 3.2.4 GitHub standards
All Commits to the Git are required to have a corresponding message, which follows the following standard: 

**Branches**
[[/resources/git-branches.png]]
The master branch should be accepted as the completed product branch. A separate branch should be used for the development of the software, only being pulled into the master when the software is in a completed, shippable state. All new branches should be made from the “develop” branch, where new tasks can be attempted and implemented.

_Suggestion_: When experimenting with new system/features, it is good practice to create another branch leading from the respective “topic” branch. This is a much more structured method of implementing possible ideas and makes reverting to old code a much cleaner process if need be.

Branch names should be easy to read, easy to type and easily identifiable. Lowercase should be exclusively used to make switching between branches easier, and hyphens should be used to split words. To make branches more identifiable, they should be tied to a “story type” as well as contain 2 to 3 words to describe the branch. A story type essentially labels each branch as being for either a feature, a bug, testing, etc.

Template: _**{story type}-{2 to 3 word description}**_

Story Types;
* Feature - ft
* Bug - bg
* Testing - ts
* Maintenance - mt

Examples;
* ft-sales-page
* bg-product-php-class
* ts-angular-function

**Merging**

Once a feature, bug fix, etc. is complete we can request the branch be pulled into the development branch. Instead of approving the merge ourselves, merge requests should be handled by another developer. Merge requests should be announced in the slack channel, and developers should always be looking out for merge requests to close.

When closing a merge requests, it is your job to review the branch being committed to ensure that quality code is being merged. An in depth review of the code is not necessary, just a general overview to ensure coding conventions, file structure, etc. have been followed and consistently.

#### 3.2.5 Document Releases
In term of making document released to an outside party, the types of document are converted in to pdf file for sending as electronic copy or printed out for hardcopy versions. Besides, those paper works are also posted public in the GitHub Wiki page which give the one who needs the accessibility.

* Each document is appropriately renamed with a version number when it happens to have various versions.
* Each release will be name as follow: filename, finame-1 (in case of multiple versions).

### 3.3 Practices
Practices will be used as the basis for quality control in this project. They shall be adhered to closely throughout the software life cycle. Practices will be audited to ensure that they are being followed appropriately through the project and to look back when it’s necessary.

#### 3.3.1 Communication Practices
**Client**

* All contact will be made to the client through the client liaison champion.
* In the term of the champion is absent or on leave, alternative arrangements will be made (In advance if possible).
* Contact will be primarily made through email.
* Phone calls may be used in the event that emails cannot provide enough detailed information.
* Meetings with the client shall be regular, taking place approximately every week.
* Meetings will always have a minimum of two team members present.

**Team**

* Informing via Slack or phone will be the primary method of communication, when face to face communication cannot be conducted.
* Student email addresses are to be used in all email communications.
* Emailing of documents will not occur if the item can or is held in the SVN with the exception of finalised meeting agendas and meeting minutes in PDF format only.
* Emails and Slack need to be checked daily.
* If a request for reply or acknowledgement of email receipt, members are to respond upon reading for the first time.
* Email communication will be kept to a professional standard.
* Emails can be used to confirm verbal contracts.
* Skype/Discord meetings are permitted if face-to-face meetings are unable to be arranged but should be kept to a minimum.
* Slack should be used when group does not have a face-to-face meeting; also it is the official channel for the whole team communication.

**Supervisor**

* Formal contact with the supervisor will conducted by the Team Leader via email.
* Supervisor will be present at one meeting per week.
* Contact will primarily be through email.
* Agreements with supervisor will be confirmed via email or verbal.
* All emails to the supervisor should CC the entire team unless they are of a personal nature.
* If the team meeting is held out of business hours, then a separate meeting should be arranged with the supervisor. If this cannot be achieved, then at the very least a status report should be emailed to the supervisor to ensure they remain up to date with the progress.

#### 3.3.2 Meetings
* Team meetings will be held on a weekly basis; it can be face to face (offline) or on Slack(online).
* All team members are required to be present.
* If a team member cannot be present, an announcement needs to be communicated directly to the team leader As Soon as Possible (ASAP).
* All meetings require minutes to be taken.
* A meeting outside of the weekly team meeting does not need all members present.
* Any meeting with the client requires at least two members present, again notes will be taken. Notes will be distributed to client for confirmation notes.
* Any meeting with the supervisor requires all members present.

#### 3.3.3 Work logs
* There are two version for the worklog via the whole period of the project with electric and hardcopy. These are weekly submitted to a supervisor to preview and monitor the works through weeks.
* For the latest version of the worklog, it has stand-up section which allows every member to discuss about the job has done in the previous week.

#### 3.3.4 Git
All the team members will contribute the work through Git including editing and updating the code and documentation

All the coding files and management/administration related files are stored in GitHub and Wiki Repository via the following clone links:

https://github.com/BlissMediaSolutions/The-Coaching-ExcelleRater.git

https://github.com/BlissMediaSolutions/The-Coaching-ExcelleRater.wiki.git

Developers should be committing as often as possible. Commits can act as a way to backtrack through work when errors occur. The more often you commit, the easier it is to revert to functional code. When you have completed a piece of work, a commit should be made. Commits should be made as often aspossible, but refrain from committing incomplete work. Try and break down the overall task into smaller goals, use those goals as each as a portion of work commit.

Good commit messages provide a summary of the changes. A commit message should explain what was added, what was changed, and why it was done. It is generally accepted to use imperative present tense when writing commit messages but this is unnecessary; As long as commit messages remain consistent this is not an issue.

#### 3.3.5 Coding practices
**General guidelines**

* All the codes must be strictly followed PHP, JSON and React coding standards as stated in section 5.2.1; and be tested in Firefox Quantum 59.0.1 and Google Chrome 64.0.2282.
* The code should have comment/ note comes up with to help all the team members understanding easily.
* Keep the code simple, avoid using unnecessary “clever” code.
* All source files must use the standard header template.
* Public properties are acceptable; however, default setters are discouraged, and guards should be used in writing setters.
* Once a week meeting occurs, it is required to report progress/difficulties in development, could be conducted after weekly team meeting. The aim is to ensure problems are known early and progress are understood by the whole team.
* Development must be in-line with architectural design, in order to ensure transparency in code.
* In some situations which need a specific setting for running or debugging coding, an instruction document should be provided.

**Guidelines on Project Structure**

All major components are to be implemented via PHP, AJAX/JSON, ReactJS and SCSS coding libraries, with all server side data stored in the MySQL database, and client side using session based storage.

**Guideline on components design**

Each component design must be justified by thorough analysis into quality requirements of the component, applied design patterns or tactics and the wireframes.

It is recommended that to the very least, a component design should incorporate and separate the following component into directories in the library. There is no need to put classes between codes. All the coding paths will be tested in Firefox Quantum 59.0.1 and Google Chrome 64.0.2282.

**Guideline on naming and namespaces**
* Appropriate namespaces will be created by as mentioned in section 5.2.3 if folder structure is set up in the project:
* All file and folder names will be lowercase with the exception of the design folder where uppercase characters are allowed for differentiation.
* There shall be no whitespace (spaces) in filenames. Instead, hyphens are used for connecting multiple words.
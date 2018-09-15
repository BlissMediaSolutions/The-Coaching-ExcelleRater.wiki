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

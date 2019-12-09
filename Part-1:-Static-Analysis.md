# Part 1: _Static Analysis_

## Proof of Successful Travis CI Build
![Succesful Travis CI Build](https://github.com/McGill-ECSE429-Fall2018/team-22-blokish/blob/master/screenshots/SuccessfulBuild.PNG?raw=true)

## Proof of Successful SonarQube Integration
https://sonarcloud.io/dashboard?id=ecse429-team-22-blokish

There were 24 bugs, 68 vulnerabilities, and 124 code smells.

## Overview
Part 1 of this project required each team member to commit one of the 5 missing classes from the _blokish_ android open source application and create a pull request with one of the team members as a reviewer. Below are the corresponding contributions and data related to the missing classes.


## Class Specific Reviews
### AI.java
**Committer:** [Charles-William Desroches](https://github.com/cwdesroches)  
**Reviewer:** [Evan Bruchet](https://github.com/ebruchet)  

[**Link To Pull-Request**](https://github.com/McGill-ECSE429-Fall2018/team-22-blokish/pull/3)  
[**Link To Review**](https://github.com/McGill-ECSE429-Fall2018/team-22-blokish/pull/3/commits/cdc817f385e1c30c234fabf326d51a4d6080acba)

**General Summary:**
Many of the issues found in this commit were related to styling and various code smells - most significant was the lack of getter and setter methods for the private class variables.
As seen below, the coder failed to provide the correct degree of data encapsulation for a class variable that should not be accessed directly as a public variable.

![AI Comment #1](https://github.com/McGill-ECSE429-Fall2018/team-22-blokish/blob/master/screenshots/Part1_SA/AI/Comment1.png?raw=true)

An example of the aforementioned poor code structure can be seen below, as a method call was placed in the afterthought of the for loop - generally considered poor practice in most Java code standards.

![AI Comment #2](https://github.com/McGill-ECSE429-Fall2018/team-22-blokish/blob/master/screenshots/Part1_SA/AI/Comment2.png?raw=true)

![AI Comment #3](https://github.com/McGill-ECSE429-Fall2018/team-22-blokish/blob/master/screenshots/Part1_SA/AI/Comment3.png?raw=true)  

_The full review can be viewed by following the link above._


###  Board.java
**Committer:** [Mahmoud Barake](https://github.com/mahmoudbarake95)  
**Reviewer:** [Jerome Marfleet](https://github.com/ModeratelyComfortableChair)

[**Link To Pull-Request**](https://github.com/McGill-ECSE429-Fall2018/team-22-blokish/pull/5)  
[**Link to Review**](https://github.com/McGill-ECSE429-Fall2018/team-22-blokish/pull/5/files/14b15298f753c2679f808af6380baabef66f106c)

**General Summary:**
The greatest issues noticed in this commit was the lack of clarity given to the reviewer in terms of the class's purpose. A lack of any comments describing the purpose of the class in general or the purpose of any of the class's functions made evaluating the adherence to requirements difficult, as the requirements were not explicitly stated. Furthermore, it decreased the re-usability of the class and the functions within the class.
![Board General Comment](https://github.com/McGill-ECSE429-Fall2018/team-22-blokish/blob/master/screenshots/Part1_SA/Board/general.png?raw=true)

Fields were not properly protected through the standard method of having setter and getter methods. Values that were set and never changed were not made to be static constant, and some values that were given to variables were passed to functions as opposed to the variable itself.
![Board Fields Comment](https://github.com/McGill-ECSE429-Fall2018/team-22-blokish/blob/master/screenshots/Part1_SA/Board/general.png?raw=true)

The code presented had several shortcomings in terms of error handling. Certain code blocks made expectations of other classes passing the correct argument, with no contingency in case the argument passed was incorrect. This level of decoupling is worry to a development team. Furthermore, certain calls to other functions that throw exceptions were not surrounded by try/catch blocks, and those that were had very little in terms of operations to perform in the case that an exception was caught.  
![Board error_handling](https://github.com/McGill-ECSE429-Fall2018/team-22-blokish/blob/master/screenshots/Part1_SA/Board/error_handling.png?raw=true)

### Game.java
**Committer:** [Jerome Marfleet](https://github.com/ModeratelyComfortableChair)  
**Reviewer:** [Gabriel Negash](https://github.com/gabetn) 

[**Link To Pull-Request**](https://github.com/McGill-ECSE429-Fall2018/team-22-blokish/pull/1)  
[**Link to Review**](https://github.com/McGill-ECSE429-Fall2018/team-22-blokish/pull/1/files#diff-a09d418ff0689cbcd15a32e9e2f66f40)

**General Summary:**
The most omnipresent issue I found in this review was the lack of cohesion within the module. Constants shared across files were hard-coded rather than explained via variable names and as such it was hard to track the meaning behind certain constants. Also as Game was a high level class in terms of control flow between classes, there were often calls to functions from other class in a nested fashion, this is tackled in my comment on the class as a whole as seen below:
![GameGeneral Comment](https://github.com/McGill-ECSE429-Fall2018/team-22-blokish/blob/master/screenshots/Part1_SA/Game/Game_Class.PNG)

Certain variables were not described via comments, and had ambiguous names that were duplicated across classes. For example:
![Game Variable Declaration](https://github.com/McGill-ECSE429-Fall2018/team-22-blokish/blob/master/screenshots/Part1_SA/Game/Game_ab.PNG)

The code also had several cases of coding defects in which new code was introduced, making certain variables obsolete, e.g.:  
![Game Coding Defects](https://github.com/McGill-ECSE429-Fall2018/team-22-blokish/blob/master/screenshots/Part1_SA/Game/Game_deserialize.PNG)
_The full review can be viewed by following the link above._

### GameView.java
**Committer:** [Gabriel Negash](https://github.com/gabetn)     
**Reviewer:** [Charles-William Desroches](https://github.com/cwdesroches)

[**Link To Pull-Request**](https://github.com/McGill-ECSE429-Fall2018/team-22-blokish/pull/4)  
[**Link to Review**](https://github.com/McGill-ECSE429-Fall2018/team-22-blokish/pull/4/files#diff-2b24f6465d4090ea8244d07a5e1fcb81)

**General Summary:** This review mainly spotted several single-lined if statements, some commented out code and 
the improper use of access modifiers. Below are examples of the comments that were left on the review.  
  
Here is an example of one of the many single-lined if statements:    
![GameView Single-Lined If-Statements](https://github.com/McGill-ECSE429-Fall2018/team-22-blokish/blob/master/screenshots/Part1_SA/GameView/if-statement.png)  
  
Here is an example of the commented-out code:  
![GameView Commented-Code](https://github.com/McGill-ECSE429-Fall2018/team-22-blokish/blob/master/screenshots/Part1_SA/GameView/commented-code.png)  
  
Here is an example of one of the refactoring suggestions:  
![GameView Refactoring](https://github.com/McGill-ECSE429-Fall2018/team-22-blokish/blob/master/screenshots/Part1_SA/GameView/refactoring.png)  
  
Here is an example of the access-modifiers comment:  
![GameView Access-Modifiers](https://github.com/McGill-ECSE429-Fall2018/team-22-blokish/blob/master/screenshots/Part1_SA/GameView/access-modifiers.png)

_The full review can be viewed by following the link above._  

### Piece.java
**Committer:** [Evan Bruchet](https://github.com/ebruchet)  
**Reviewer:** [Mahmoud Barake](https://github.com/mahmoudbarake95)

[**Link To Pull-Request**](https://github.com/McGill-ECSE429-Fall2018/team-22-blokish/pull/6)  
[**Link to Review**](https://github.com/McGill-ECSE429-Fall2018/team-22-blokish/pull/6/files/8b0248b4284900e0afe33917f4d34678bfa6acb1)

**General Summary:**
In general, the code in this class was of very bad quality. It is not very clear what this class is about. The class was lacking some comments to explain the purpose of the class as a whole as well as the methods. Java conventions (variables' names, getters and setters ...) were not followed and the styling is very poor. The flow was not well handled (no exception handling). Furthermore, the class was not very cohesive with other classes. Finally, no javadoc was provided.
![Piece General Comment](https://github.com/McGill-ECSE429-Fall2018/team-22-blokish/blob/master/screenshots/Part1_SA/Piece/general_summary.png?raw=true)

Variables were very badly name. Variables names were often meaningless (like "a", "b", "h", "r", "f"), misleading (like "actual" (actual what?)), or did not follow the Java variables naming convention (constants should be in upper case letters)  
![Piece Bad Variable Name Comment](https://github.com/McGill-ECSE429-Fall2018/team-22-blokish/blob/master/screenshots/Part1_SA/Piece/bad_variable_name.png?raw=true)

Some unneeded code was detected as some methods were defined but not called anywhere in the project. This is a bad practice as it causes confusion to developers. The code needs to be refactored to include only used methods.   
![Piece Uncalled Method](https://github.com/McGill-ECSE429-Fall2018/team-22-blokish/blob/master/screenshots/Part1_SA/Piece/uncalled_method.png?raw=true)

The code presented did not account for wrong argument passing, it assumed that the provided arguments are always correct. If the arguments passed are incorrect, the code would throw an exception which is not handled or even caught in the caller method. This would cause the application to crash at runtime.  
![Piece Unhandled Exception](https://github.com/McGill-ECSE429-Fall2018/team-22-blokish/blob/master/screenshots/Part1_SA/Piece/unhandled_exception.png?raw=true)

## Work Breakdown
### Entire Breakdown

Charles - 12 hours.  
Evan - 12 hours.  
Gabriel - 13 hours.  
Jerome - 11 hours.  
Mahmoud - 13 hours  

### Code Analysis
Code Analysis was done individually by each member within the team. This initially consisted of uploading one class to github and requesting review from another member in our team via a pull request. Each member was also responsible for reviewing a separate class. These reviews were extensive and time-consuming. The major reason for this was the lack of comments in the code themselves. This highlighted the need for the author of a code to explain their process and reasoning, as our lack of understanding to how the code performed and what the class was to do made the requirements of the software very unclear. The only way for us to properly review each class was to review each class that interacted with our target class. After our review was done, each member was also in charge of taking screenshots of the review and uploading those screenshots, along with a general summary of the review, to this wiki.

Charles - 4 hours  
Evan - 3 hours  
Gabriel - 3 hours  
Jerome - 3 hours  
Mahmoud - 4 hours  


### CI Integration
The project involved integrating several external static analysis tools in to the work pipeline. These tools were SonarQube and Infer. Configuration of these tools was a lengthy process, as it involved hunting down and installing the different dependencies needed for each tool. This task also involved doing many builds of the project in Travis CI, as certain builds failed to pass these analysis tools.

Charles - 7 hours  
Evan - 8 hours  
Gabriel - 9 hours  
Jerome - 6 hours  
Mahmoud - 8 hours  

### Wiki Formatting and General Authoring
Besides the description of each individual review, which was done by the specific indiviual which conducted said review, the task of creating and formatting the wiki along with writting the general overview, work analysis, and uploading the required screenshots.

Charles - 1 hours  
Evan - 1 hours  
Gabriel - 1 hours  
Jerome - 2 hours  
Mahmoud - 1 hours  




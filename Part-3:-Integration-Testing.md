# Part 3: _Integration Testing_
## Integration Testing Strategy  
The Integration Ordering, the order in which components were added and tested, was determined according to the Kung et al. strategy. This was closely related to the "Bottom-Up" integration strategy. Any class that inherited from, contained, or associated with another class is determined to have a dependency on that latter class.The classes that were determined to have dependencies on no classes not currently integrated are integrated into the build. This divides the order of integration in to integration tiers, with each tier depending on only classes that have been fully integrated. This also removed the necessity for testing stubs, thus reducing the amount of labour required.

The classes, and their functionality, were divided in to two categories (Model & View). Model corresponds to the internal logic and data management of the application. View corresponds to the UI and display of the application on the game. However, their is a high-level of inter-categorical dependency. thus our grouping among levels and tiers of dependency do not reflect this original dichotomy.

PowerMockito is used to mock static functions for test cases related to the PieceUI class. We are aiming for +5 bonus points for PowerMockito since it was not shown in the class/tutorial.

The following is an Object Relation Diagram, demonstrating the dependencies among different classes.
![ORD](https://github.com/McGill-ECSE429-Fall2018/team-22-blokish/blob/dev/screenshots/Part3_IT/ObjectRelationshipDiagram-Original.png)

From the ORD we were able to reduce the relationships into testing levels. By use of class firewall we were able to generate a list displaying each class with a dependency, and which classes it was dependent on. This list is displayed in the following diagram:
![RORD](https://github.com/McGill-ECSE429-Fall2018/team-22-blokish/blob/dev/screenshots/Part3_IT/ObjectRelationshipDiagram-Reduced.png)

In this deliverable we were told that unit tests had been conducted on all of the classes. As such we decided that tests at **Level 1** had no dependencies and were also independent of each-other. Thus integration tests for Square and EndGame were not necessary as they had been effectively covered in the unit tests. 
 
**Note:** UI and Gameview form a cyclic relationship. In order to test them we decided to mock UI within our GameView integration test.

## Test Suites

The following is a description of each integration test. Click the test to jump to the related files.

### Piece  
The Piece class depends only on Square class. A possible test case would be to call the clone() method in Piece class, which instantiates the Square class, then check that the properties of the original and cloned pieces are the identical.

### Move  
As shown in the Object Relation Diagram, Move has a single dependency to the `Piece` class, and as such, a single test case implementing the associated Piece could prove a working relationship between the two. In this case we elected to test the `toString()` method of Move that uses attributes of the Piece element in its returned string. Though it would have been sufficient to call only the constructor of the Move class as it also took a Piece as argument, this `toString()` method was tested as well.

### PieceUI  
Like the Move class, `PieceUI`’s only dependency was on the `Piece` class. Also like the move class, it was sufficient enough to test the `toString()` method of the PieceUI class to prove the validity of the relationship between the two classes. Unfortunately, the constructor of the `PieceUI` class called various base classes from the Android API that required Mock object versions of them to be instantiated in our testing class. Additionally, as various static methods of these classes (for example, `ContextCompat.getDrawable()`) were also used in the constructor, we were made to implement PowerMock to simulate an exception-free execution of these methods.

### Board
Board is composed of several Piece objects, and the constructor of Board calls the constructor for Piece several times. For this reason, testing the constructor for Board would be sufficient enough to cover the dependency. To be thorough. A call of a function that took a Piece as an argument was also tested.

### Game
The Game integration tests sought to display the working relationship between **Game** and _**Move**_, as well as between **Game** and _**Board**_. To test the relationship between Game and Board I created the `testBoard_reset()` function to test the reset function within game. This function was targeted as it generated boards within game. As such, if the function were to properly generate boards, the dependency between Game and Board would be shown to be valid. 
In a similar manner the relationship between Game and Move was targeted via the `historize()` function in Game. To show that Game was properly keeping track of its move I fed `historize()` a Move object and showed that Game kept a valid configuration of that object in its Move ArrayList. 

### AI 
The AI class simply depends by composition on **Game**. In fact, to create an instance of AI, you must give as parameter an instance of Game. The AI integration tests verify this dependency by creating an instance of Game, creating an instance of AI (with the previously instantiated Game), executing the function `hasMove()` from AI, and asserting that the game's board at index 0 **over** is false. Testing this is sufficient to validate the dependency between AI and Game since fields and methods from Game are called/returned from the executed method `hasMove()`. No mocks were needed for this test.

### GameView
The GameView class depends by association on **Game** and **PieceUI**. When GameView is instantiated, an instance of Game is created and set to a global variable. This global variable of type Game is then accessed several times from within the class. As for PieceUI, a global variable object and array of type PieceUI are used from within the class as well. A simple test which creates an instance of GameView, calls the method `onTouchEvent()`, and asserts true on the returned result is sufficient to validate the dependency between GameView and Game, and GameView and PieceUI. This test case had to use Robolectric to setup an activity of type Context (done with UI.class to overcome casting issue) and Mockito to mock a MotionEvent. The use of Robolectric is justified by its ability to set up a sandbox android environment which helped us to quickly create instances of an android application's context. 

### UI  
The UI class depends directly only on GameView. A possible test case would be to call the newgame(), which instantiates the GameView class, then check that the game field in UI class, which represents a GameView, is not null.

## Test Ordering & Instructions
### Ordering
The ordering of these dependency levels was enforced by designing a custom Test Suite. Here you can see the order of the test classes being called by the suite.  
![Dependency Levels Code](https://github.com/McGill-ECSE429-Fall2018/team-22-blokish/blob/dev/screenshots/Part3_IT/DependencyLevelsCode.png)

### Instructions
All of the tests can be ran manually by simply executing the testing suite [**_ITSuite.java_**](https://github.com/McGill-ECSE429-Fall2018/team-22-blokish/blob/dev/mobile/src/test/java/org/scoutant/blokish/model/ITSuite.java)  


## Test Results
The results of running our tests is displayed in the image below:

### View Tests
![View Test Results](https://github.com/McGill-ECSE429-Fall2018/team-22-blokish/blob/dev/screenshots/Part3_IT/View%20Test%20Results.PNG)

### Model Tests
![ModelTest Results](https://github.com/McGill-ECSE429-Fall2018/team-22-blokish/blob/dev/screenshots/Part3_IT/Model%20Test%20Results.PNG)

## Division of Roles and Efforts
### Structuring Integration Strategy
* Charles - 4 hours
* Evan - 4 hours
* Gabriel - 2 hours
* Mahmoud - 2 hour
### Writing Integration Tests
* Charles - 3 hours
* Evan - 3 hour
* Gabriel - 2 hour
* Jerome - 2 hour
* Mahmoud - 3 hours
### Test Suite Design
* Mahmoud - 1 hour
* Jerome - 2 Hour
### Gradle and Travis Integration
* Gabriel - 4 hours
* Jerome - 1 hour
### Documentation & Upkeep of the wiki.
* Charles - 2 hours
* Evan - 1 hour
* Gabriel - 1 hour
* Jerome - 2 hours
* Mahmoud - 2 hour
### Accumulative Workload
* Charles - 9 hours
* Evan - 8 hours
* Gabriel -  9 hours
* Jerome - 7 hours
* Mahmoud - 8 hours
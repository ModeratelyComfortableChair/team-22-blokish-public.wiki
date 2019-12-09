# Part 4: System Level & Acceptance Testing

## Rules to Consider:
- **"In the first round, I must place a piece such that it touches one of the corners of the board"**
   - This rule is important as it frames the first move of any game. This strict specification actually restricts the game to new rules, creating a smaller test environment for us to test the game. In other words, the first move can be considered the test version of our game. Thus it is important to assure the quality of this initial stage.

- **"Next, a piece must be placed such that it touches a corner of one of my own pieces - it can touch several corners but never any side/edge of my own pieces."**
  - This rule describes the fundamental aspect of the game - pieces besides the first piece must always be placed down on a cell such that the piece touches a like-coloured piece's corner. Thus, it determines all possible moves of both the player and the AI past the first move.

- **"My score is the addition of the squares of the pieces I placed on the board."**
  - The is an important rule, as it describes the scoring system for all players in the game, and is dependent on successful execution of the previous steps/rules, i.e. placing blocks and confirming said placements.

- **“No piece may be placed on top of another piece”**
  - This rule, while not specified in the Readme of the project, is necessary for the game to be played properly. Consider it a designer-specified requirement.

## System & Acceptance Level Testing Strategy

[Link to testing file containing all source code for system and acceptance level tests](https://github.com/McGill-ECSE429-Fall2018/team-22-blokish/blob/robotium/mobile/src/androidTest/java/org/scoutant/blokish/test/RobotiumTests.java)

### Feature / Use Case #1 (Drag Block onto Board):
#### Scenarios:
1. **"For any round, I drag a piece to any position on the board."**  
 - To confirm that a piece was dragged and placed on the board (regardless of it being a valid move or not) we drag a piece onto the board and check the visibility of the confirm / cancel buttons. These buttons are only set to visible when a piece has been placed on the board - so, we make an assertion equal to `true` on both the value of `getVisibility()` and `isShown()` on the confirm button.

### Feature / Use Case #2 (Approve Block Placement):
#### Scenarios:
2. **"During the first round, I confirm a piece placed at the sole valid position on the board, the top-left corner."**
  - To test, during the first round, a piece is dragged to the top left corner and placed on the board. At this point the confirm button should become clickable. A click on this confirm button is then made, and the `size` of the list of available red pieces (red pieces not yet chosen) for the red board was asserted to `20`.
Note that the size of the aforementioned list is originally 21, so a decrease by 1 in its size implies that the selected piece has been indeed confirmed.

3. **"During the first round, I attempt to confirm a piece which is NOT placed at the top-left corner."**
  - Testing process involved moving the red piece to the top-right corner - an invalid position. Then, once this piece was placed, an assert equal to `false` on the `clickable` property of the confirm button was made as this was not a valid move.

4. **"During any round past the first, I attempt to confirm a piece placed on top of an existing piece."**
  - To test, a first round play was executed. After this, tester dragged the piece to a position on the board such that one of the squares of the piece rested on top of the previously placed piece. As this is an invalid move, an assert equal to `false` on the `clickable` property of the confirm button was made.

5. **"During any round past the first, I attempt to confirm a piece whose one of its sides lines up against the side of another piece of my pieces."**
  - To test, a first round play was executed. After this, tester dragged the block to a position on the board such that the one side of the dragged piece was touching the side of the first piece placed. As this is an invalid move, an assert equal to `false` on the `clickable` property of the confirm button was made.

6. **"During any round past the first, I confirm a piece placed on the board such that the piece connects by corner to another piece of my pieces, and does not share any sides with it or rest on top of another existing piece."**
  - To test, a sample first round play is made, after which a piece is dragged to the bottom right of the first piece such that its top-left corner connects with the bottom-right corner of the first. The play is considered valid, and will set the confirm button to be `clickable`. A click on this confirm button is then made, and the `size` of the list of available red pieces (red pieces not yet chosen) for the red board was asserted to `19`.
Note that the size of the aforementioned list is originally 21, so a decrease by 2 in its size implies that the second selected piece has been indeed confirmed.

7. **"During any round past the first, I attempt to confirm a piece which does not connect by corner to another piece of my pieces."**
  - To test, a sample first round play is made, after which a piece is dragged to a position on the board such that it does not connect by corner to another piece of the red pieces. As this is an invalid move, an assert equal to `false` on the `clickable` property of the confirm button was made.

### Feature / Use Case #3 (Cancel Block Placement):
- #### Scenarios:
8. **"During the first round, I cancel a piece placed at the sole valid position, the top-left corner."**
  - In order to test that the move was correctly canceled the test was executed as follows: During the first round, move the piece to the only available seed - the top-left corner. Once in this position, we now press the visible and clickable cancel button. An assertion is then made on the number of pieces currently residing within the player's list of pieces - this number should be equal to 21, the initial number of pieces given to the player.

9. **"During the first round, I cancel a piece placed at the top-right corner (an invalid position)."**
  - In order to test that the move was correctly canceled the test was executed as follows: During the first round, move the piece to an invalid position. Once in this position, we now press the visible and clickable cancel button (though not checked, the confirm button should be visible and not clickable). An assertion is then made on the number of pieces currently residing within the player's list of pieces - this number should be equal to 21, the initial number of pieces given to the player as the piece has been removed from the board.

10. **"During any round past the first, I cancel a piece which connects by corner to another piece of my pieces, and isn’t on or at the side of another piece of my pieces (a valid position)"**
  - In order to test that the move was correctly canceled the test was executed as follows: During the first round, move the piece to the bottom right-of the initially placed piece. In this position, our newly placed piece is connected to the first only by their corners. Once in this position, we press the now visible and clickable cancel button. An assertion is then made on the number of pieces currently residing within the player's list of pieces - this number should be equal to 21, the initial number of pieces given to the player as the piece has been removed from the board.

11. **"During any round past the first, I cancel a piece which is on top of another piece."**
  - To test this functionality, a first round play is executed. Once complete, a second piece is moved such that one of its own squares rests upon another of the first. We then click the now clickable and visible 'cancel' button and make an assertion on the number of elements in the player's usable piece elements which should be equal to 20 (as the player has already used one during their first turn).

12. **"During any round past the first, I cancel a piece which has a side that lines up against the side of another piece of my pieces."**
  - To test this functionality, a first round play is executed. Once complete, a second piece is moved such that  one of its own sides rests against the side of the first. We then click the now clickable and visible 'cancel' button and make an assertion on the number of elements in the player's usable piece elements which should be equal to 20 (as the player has already used one during their first turn).

13. **"During any round past the first, I cancel a piece which does not connect by corner to another piece of my pieces."**
  - To test this functionality, a first round play is executed. Once complete, a second piece is moved such that it does not connect by corner to the first placed piece. We then click the now clickable and visible 'cancel' button and make an assertion on the number of elements in the player's usable piece elements which should be equal to 20 (as the player has already used one during their first turn).

### Feature / Use Case #4 (Update Game Score):
#### Scenarios:
14. **"During an ongoing game, I confirm the placement of one of my own pieces and my score gets increased by the number of squares in that placed piece accordingly."**
  - To test this functionality, one of the player's pieces is dragged to the top left position of the screen (the only valid seed), and store the value of the text displayed in the `Red` user's score tab. After this, we press the confirm button and store the value of the text displayed in the aforementioned tab in a different value. Then, an assertion is made on the equality between the size of the dragged piece (i.e the number of squares it contains) and the difference between the second value stored and first stored - this assertion is assumed to be true.  
  
**We defined 4 additional scenarios and implemented the corresponding Gherkin and test cases.
We have 14 scenarios but only 10 are required.
We are aiming for bonus points for those 4 additional scenarios.**

## Gherkin Scenario Specification

### Drag Block Placement
```cucumber
#Feature 1
Feature: Drag Block Placement
#Note: piece and block refer to the same thing
  Background:
    Given an ongoing Game
    And it is my turn to move
    And I have pieces available

  #Covers Scenario 1
  Scenario: For any round, I drag a piece to any position on the board
    When I select an available piece
    And drag it to a position on the board
    And release it
    Then the piece should be on floating the board and waiting for confirmation or cancellation.
```

### Approve Block Placement
```cucumber
#Feature 2
Feature: Approve Block Placement
#Note: piece and block refer to the same thing
  Background:
    Given an ongoing Game
    And it is my turn to move
    And I have pieces available

    #Covers scenarios 3,4,5
  Scenario Outline: I try to approve an invalid block placement
    Given it is <round>
    When I select an available block
    And drag it to a <position> on the board
    And I release it
    Then I should see the approve button
    And the approve button is non_clickable

    #Note: the Upper_Left_Corner is always the red player's corner

    Examples:
      |round          | position
      first_round     | top_right_corner
      non_first_round | position such that it is on top of an existing piece
      non_first_round | position such that the piece has a side that lines up against the side of another piece of my pieces
      non_first_round | position such that the piece does not connect by corner to another piece of my pieces

    #Covers scenarios 2,6
  Scenario Outline: I try to approve a valid block placement
    Given it is <round>
    When I select an available block
    And drag it to a <position> on the board
    And I release it
    And I click on the approve button
    Then the floating block gets placed on the board

    Examples:
      |round      | position
      |first_round | top_left_corner
      |non_first_round | position such that the piece connects by corner to another piece of my pieces, and does not share any sides with it or rest on top of another existing piece
```

### Cancel Block Placement 
```cucumber
#Feature 3
Feature: Cancel Block Placement
#Note: piece and block refer to the same thing
  Background:
    Given an ongoing Game
    And it is my turn to move
    And I have pieces available

    #Covers scenarios 8,9,10,11,12,13
  Scenario Outline: I try to cancel a block placement
    Given it is <round>
    When I select an available block
    And drag it to a position <position> on the board
    And release it
    And click on the cancel button
    Then the floating block goes back to my set of available pieces

  Examples:
    |round          | position
    |first_round     | top_left_corner
    |first_round     | top_right_corner
    |non_first_round | position such that the piece connects by corner to another piece of my pieces, and isn’t on or at the side of another piece of my pieces
    |non_first_round | position such that the piece is on top of another piece
    |non_first_round | position such that the piece has a side that lines up against the side of another piece of my pieces
    |non_first_round | position such that the piece does not connect by corner to another piece of my pieces
```

### Update Game Score
```cucumber
#Feature 4
Feature: Update Game Score
#Note: piece and block refer to the same thing
  Background:
    Given an ongoing Game
    And it is my turn to move
    And I have pieces available

    #Covers scenario 14
  Scenario Outline: For any round, I confirm the placement of one of my own pieces and my score gets increased by the number of squares in that placed piece accordingly.
    Given my current score is <x>
    When I successfully add a block having <y> squares to the board
    Then I see that my score got updated to x+y


    #Note: the Upper_Left_Corner is always the red player's corner
  Examples:
    |x  |y
    |50 |4
```
## Example Plays
### Figure 1: 
An example of an invalid play being made following a valid play made in the first and second terms.

![Invalid Play](https://github.com/McGill-ECSE429-Fall2018/team-22-blokish/blob/robotium/screenshots/Part4_AT/InValid.PNG)

### Figure 2: 
An example of the buttons being invisible prior to placing a piece on the board.

![Invalid Play](https://github.com/McGill-ECSE429-Fall2018/team-22-blokish/blob/robotium/screenshots/Part4_AT/Setup.PNG)

### Figure 3:
An example of a valid piece placement and the confirm button becoming clickable (high-opacity) as a result.

![Valid Play](https://github.com/McGill-ECSE429-Fall2018/team-22-blokish/blob/robotium/screenshots/Part4_AT/Valid.PNG)  
  
## Travis Integration  
We really spent lot of time trying to get travis to work but could not.
Our relevant changes can be found in [travis.yml](https://github.com/McGill-ECSE429-Fall2018/team-22-blokish/blob/master/.travis.yml) file. We are aiming for partial marks for that.   

## How to run the tests  
In order to run the tests, simply right click on RobotiumTests.java and click 'Run RobotiumTests'.
The RobotiumTests.java file can be found at the following location:  
mobile/src/androidTest/java/org/scoutant/blokish/test

## Division of Roles and Efforts
---
### Structuring Scenario Testing Strategy
* Charles - 1 hour
* Evan - 3 hours
* Gabriel - 3 hours
* Mahmoud - 3 hour
* Jerome - 2 hours
### Creating Robotium Tests
* Charles - 2 hours
* Evan - 3 hours
* Gabriel - 7 hours
* Jerome - 6 hours
* Mahmoud - 4 hours
### Gradle and Travis Integration
* Gabriel - 4 hours
* Jerome - 2 hours
### Documentation & Upkeep of the wiki.
* Charles - 2 hours
* Evan - 3 hours
* Gabriel - 1 hour
* Jerome - 1 hours
* Mahmoud - 1 hour
### Accumulative Workload
* Charles - 5 hours
* Evan - 9 hours
* Gabriel - 15 hours
* Jerome - 11 hours
* Mahmoud - 8 hours
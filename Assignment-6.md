# Assignment 6: TDD and UML  
[**Basic Dictionary for the Object-Oriented-Programming course**](https://docs.google.com/document/d/1oGSuOfZUxmb3SAI9cB1k8i-IitELMJlO4C9juGWk6Ig/edit?tab=t.0#heading=h.sxl2fdw48fme)

---

## Introduction

In this assignment, we are provided with a partially developed **TicTacToe (איקס/עיגול)** game. Our task is to complete the missing functionality using a **Test-Driven Development (TDD)** approach, meaning that we will first develop the tests before implementing the functionality itself.

TicTacToe is a simple game played on an `X*X` grid, with two players: `'X'` and `'O'`. Each player takes turns placing their marker in an empty cell. The goal is to be the first player to fill an entire row, column, or diagonal with their marker.

The game continues until one of the players wins or the board is full, resulting in a tie. We need to track each player's wins so that, when the game ends, we can display a **scoring board** showing each player's scores and the overall winner (a tie is **not** considered a win).

The **allowed board size** ranges from **3 to 10 (inclusive)**. The game must support any board size within this range.

Once a game is finished (with either a player winning or a tie), the players can choose to **start another game** or **quit**.

---

Below is an example of a simple run of the game (in the console):

<img src="https://github.com/koganam1/BIU_OOP_2025B/blob/main/ass6_tdd/1.png" alt="" width="1000"/>
<img src="https://github.com/koganam1/BIU_OOP_2025B/blob/main/ass6_tdd/2.png" alt="Alt Text" width="750"/>

---

## Part 1 – Understanding the Code and Write UML

The game is partially complete, but is missing several functionalities:

- Determining the winner  
- Allowing players to continue to a new game or quit  
- Checking edge cases of input  
- Other features detailed in later sections

### Tasks:

- Understand the current code
- Create a **class diagram** representing the given classes and their relationships
- Create a **sequence diagram** illustrating the flow of:
  - Playing the last two moves
  - Announcing the winner
  - Proceeding to next game or quitting

> **Submission Format:**  
> Submit two files:  
> - `class_diagram.pdf`  
> - `sequence_diagram.pdf`  
> (Diagrams can be created using PowerPoint, Google Slides, or scanned from paper drawings)

---

## Part 2 – Developing the Tests

Following the TDD approach, you need to implement tests **before** functionality.  
Create a file named `TicTacToeTest.java` and implement tests for the following methods:

### Required Tests:

- `checkWin()`  
  Validates the `checkWin()` method in `Board`, which checks if a player has won the game.

- `handleWinnerTest()`  
  Ensures that `handleWinner()` in `TicTacToe` correctly tracks scores.

- `isValidPositionTest()`  
  Verifies that `isValidPosition()` in `Board` does not allow invalid cell selections.

- `isFullTest()`  
  Checks that `isFull()` in `Board` correctly detects if the board is full.

- `verifyBoardSizeTest()`  
  Ensures that `verifyBoardSize()` in `TicTacToe` handles inputs correctly without exceptions.

### Guidelines:

- Use **JUnit assertions**
- Each test method should include **at least one test case** (more are encouraged)
- Additional custom tests are allowed (e.g., `isHalfFullTest()`, `checkLoserTest()`, etc.)

> **Submission:** `TicTacToeTest.java` with tests covering all possible situations


---

## Part 3 – Developing the Missing Functionality

After writing all tests, implement the following methods:

- `checkWin()`  
- `handleWinner()`  
- `isValidPosition()`  
- `isFull()`  
- `verifyBoardSize()`

Your implementation should:

- Ensure the game works as described in the introduction
- Handle all edge cases
- Add new tests if new scenarios are discovered

> **Submission Files:**  
> - `TicTacToe.java`  
> - `Board.java`  
> - `Player.java`  
> - `Main.java`


---

## Part 4 – Game Simulation

Implement a new class `AutoPlayer` to simulate a human player. You must:

### Requirements:

- Do **not modify** existing code
- Allow:
  - Two AutoPlayers to play each other
  - One human vs. AutoPlayer

- `AutoPlayer` should:
  - Select random **free** cells (not smart)
  - Avoid delays in large boards (e.g., 10×10)

### Game Setup:

Modify `Main.java` to ask **once at the beginning**:

> `"How many players [0-2]?"`

Setup based on response:

- `0` – Two AutoPlayers
- `1` – Human vs. AutoPlayer
- `2` – Two human players

Use the **second constructor** of `TicTacToe` to initialize the game with two players.

### Tests:

- Add tests for each method in `AutoPlayer`

> **Submission Files:**  
> - `Main.java`  
> - `AutoPlayer.java`  
> - `AutoPlayerTest.java`

---

## Final Checks

A `build.xml` file will be provided.

**Libraries Note**

The provided `build.xml` expects JUnit and Hamcrest libraries to be available under a `lib/` directory at the root of the project.

Make sure the following files exist in the `lib` folder:
- `junit-4.13.2.jar`
- `hamcrest-3.0.jar` (or the version specified in `build.xml`)

Do **not** modify `build.xml`.

### Before Submitting:

- Run `ant compile`
- Run `ant test`
- Ensure **build success** and all tests **pass**

**Note:** The tests should reside inside the `tdd` package under the `test` folder:
- `test/tdd/TicTacToeTest.java`
- `test/tdd/AutoPlayerTest.java`
(All test files should start with `package tdd;`.)

**Note:** All non-test classes should reside inside the `tdd` package under the `src` folder:
- `src/tdd/TicTacToe.java`
- `src/tdd/Board.java`
- `src/tdd/Player.java`
- `src/tdd/Main.java`
- `src/tdd/AutoPlayer.java`
(All source files should start with `package tdd;`.)

---

## Final Files to Submit

The final submission should be a zip file named `ass6.zip` with the following structure:

```text
ass6.zip
├── build.xml
├── class_diagram.pdf
├── sequence_diagram.pdf
├── lib
│   ├── hamcrest-3.0.jar
│   └── junit-4.13.2.jar
├── src
│   └── tdd
│       ├── TicTacToe.java
│       ├── Board.java
│       ├── Player.java
│       ├── Main.java
│       └── AutoPlayer.java
└── test
    └── tdd
        ├── AutoPlayerTest.java
        └── TicTacToeTest.java
```
**Good Luck!**

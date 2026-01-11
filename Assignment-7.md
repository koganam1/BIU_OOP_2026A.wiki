# Assignment 7 – Minesweeper Using Python  

## Introduction to Minesweeper  

Minesweeper is a classic logic-based puzzle game that challenges players to uncover all non-mine cells on a grid while avoiding hidden mines. It’s a game of strategy, logic, and a bit of luck. Players interact with the grid using two main actions: revealing cells and flagging cells they suspect contain mines.  

You can learn more about the game [here](https://en.wikipedia.org/wiki/Minesweeper_(video_game)).  

You can try playing for yourself [here](https://minesweeper.online/).  

---

## Game Rules  

### 1. The Grid  
- The game is played on a rectangular grid of cells. Each cell may either contain a mine or be empty.  
- The grid contains a predetermined number of mines, which are positioned at random.

### 2. Revealing Cells  
- **Left-clicking (left mouse button) on a cell reveals its content:**  
  - If it contains a mine, the game is lost.  
  - If it’s empty, the number of mines in adjacent cells (up, down, left, right, and diagonals) is displayed on the revealed cell.  
  - If it has no adjacent mines, it reveals surrounding cells automatically in a cascading manner.  
  - Cells with 0 adjacent mines should have no number displayed on them.  

### 3. Flagging Cells  
- Right-clicking (right mouse button) on a cell marks it with a flag, indicating that the player suspects it contains a mine.  
- Right-clicking again on a flagged cell removes the flag.  
- The flag should be distinguishable from a normal cell.  

### 4. Winning Condition  
- The game is won when all non-mine cells are revealed.  

### 5. Losing Condition  
- The game is lost if a cell containing a mine is revealed.  

In this assignment, you will use the Tkinter module in Python to create and display the GUI.  

---

## Example Usage of the Tkinter Module  

```python
import tkinter as tk
from tkinter import messagebox

def change_text(event):
    button1.config(text="Left Clicked!")

def change_color(event):
    button1.config(bg="yellow")

def show_win_message(event):
    messagebox.showinfo("Result", "You Win!")

def show_lose_message(event):
    messagebox.showinfo("Result", "You Lose!")

if __name__ == "__main__":
    # Create the main window
    root = tk.Tk()
    root.title("Button Click Example")

    # Create the first button
    button1 = tk.Button(root, text="Click Me")
    button1.pack(pady=10)

    # Bind events for the first button
    button1.bind("<Button-1>", change_text)  # Left click changes text
    button1.bind("<Button-3>", change_color)  # Right click changes color

    # Create the second button
    button2 = tk.Button(root, text="Result Button")
    button2.pack(pady=10)

    # Bind events for the second button
    button2.bind("<Button-1>", show_win_message)  # Left click shows win message
    button2.bind("<Button-3>", show_lose_message)  # Right click shows lose message

    # Start the Tkinter event loop
    root.mainloop()
```


## Common commands you may want to use (you can definitely use more).
| Function                  | Role                                                                     |
|---------------------------|--------------------------------------------------------------------------|
| `tk.Button()`             | Creates interactive buttons representing Minesweeper cells.             |
| `bind()`                  | Adds right-click event handling for flagging cells.                     |
| `grid()`                  | Arranges the buttons in a grid layout to match the game board.          |
| `config()`                | Updates button properties dynamically based on the game state.          |
| `messagebox.showinfo()`   | Displays popups to notify the player of the game's outcome.             |
| `quit()`                  | Ends the game and closes the application.                               |


You may use [this](https://www.geeksforgeeks.org/python-gui-tkinter/#tkinter-widget) website to learn more about the Tkinter module
or visit the official documentation [here](https://docs.python.org/3/library/tkinter.html)

## How to Get Started

### • Game Setup
- Create a GUI window using the Tkinter module.
- The grid size (square size) and number of mines should be configurable by the player at the start of the game as in the provided main file.
- Randomly distribute the mines across the grid.

### • Cell Class
- Use a class to represent each cell. Each cell should have:
  - A state: hidden, revealed, or flagged.
  - Information on whether it contains a mine.
  - A count of adjacent mines (how many mines its neighbors have).

### • Board Class
- Create a class to hold all the board logic. It should have:
  - A matrix for all the cells.
  - The initialization function should distribute the mines and initialize all the cells correctly (e.g., the number of adjacent mines).

### • Game Logic
- Implement logic for:
  - Left-click to reveal a cell.
  - Right-click to flag/unflag a cell.
  - If a revealed cell contains a mine, trigger the game-over condition.
  - If the revealed cell has no adjacent mines, reveal surrounding cells recursively.

### • GUI Interactions
- Use buttons for each cell in the grid.
- Update the button’s appearance when revealed or flagged.
- Display a counter for the remaining mines (optionally).

### • Winning and Losing Conditions
- Declare a win if all non-mine cells are revealed.
- Display a game-over message if a mine is revealed.

---

## Final Instructions
In this assignment, you are free to implement your code however you want — there are no restrictions as long as it follows the logic described above. The only file you must have is `main.py` (you may have other auxiliary files if you want). Executing `main.py` with no command line arguments will run your program.

The above approach is a suggestion, and you may choose a different one. You may import any module that ships with the Python standard library. Other libraries are not allowed. The only strict requirement for graphics is that the UI be built in **Tkinter**.


To see the solution in action, download and run the appropriate executable: [minesweeper_win.exe](https://github.com/koganam1/BIU_OOP_2026A/blob/main/ass7/execution%20examples/minesweeper_win.exe) for Windows, or [minesweeper_linux](https://github.com/koganam1/BIU_OOP_2026A/blob/main/ass7/execution%20examples/minesweeper_linux) for Mac/Linux.

**Running the Linux demo**

```bash
# 1  Download
wget https://github.com/koganam1/BIU_OOP_2026A/raw/main/ass7/execution%20examples/minesweeper_linux

# 2  Make executable
chmod +x minesweeper_linux

# 3  Run
./minesweeper_linux
```

Your program must faithfully implement the game rules described in this document and behave like the reference executables.
Cosmetic differences such as colour scheme, button dimensions, or overall window layout—are perfectly acceptable as long as the underlying gameplay logic (mine placement, win/lose detection, recursive reveal, flag toggling, etc.) is identical.

### Notes:
- You may assume the number of mines is smaller than the total number of cells on the board.
- You may also assume both the board size and the mine count entered by the user are **positive integers**.
- A revealed cell should look different from an unrevealed cell. Make the color slightly different.
- It's fine if your code doesn't handle very large grids. It just needs to work for any grid size that the provided executables support.
- Platform-specific behaviour note - 
Tkinter sits on top of the underlying Tk libraries, which delegate many details—widget sizing, default fonts, DPI scaling, mouse-button numbering, and even right-click gestures—to the operating-system tool-kit (WinAPI on Windows, X11/Wayland on Linux, Aqua on macOS).
Because of these native differences the same Python source may look or react slightly differently on mac/Linux versus Windows. These variations rarely affect your game logic but can change the user experience enough to matter when the grader runs your program.

  Therefore:
  - Projects developed on macOS or Linux will be executed and graded on Linux.

  - Projects developed on Windows will be executed and graded on Windows.

  Please test accordingly before submission.

---

### The Base Main File:
(You can add/change it, but the input flow should stay.)

```python
if __name__ == "__main__":
    s = int(input("Enter the size of the board: "))
    b = int(input("Enter the number of bombs: "))
    root = tk.Tk()
    game = Minesweeper(root, size=s, bomb_count=b)
    root.mainloop()
```

For your convenience, below are example functions for the creation of the cell’s widgets using Tkinter and the function for revealing the cells recursively by the above logic (so you don’t have to waste time on it).

```python
def _create_widgets(self):
    for x in range(self.board.size):
        row = []
        for y in range(self.board.size):
            btn = tk.Button(self.root, width=2, height=1, bg="light gray", command=lambda x=x, y=y: self._reveal_cell(x, y))
            btn.bind("<Button-3>", lambda e, x=x, y=y: self._toggle_flag(x, y))
            btn.grid(row=x, column=y)
            row.append(btn)
        self.buttons.append(row)
```

```python
def _reveal_recursive(self, x, y):
    cell = self.board.cells[x][y]
    if cell.is_revealed or cell.is_bomb:
        return

    cell.is_revealed = True
    self.buttons[x][y].config(bg="white", state=tk.DISABLED,
                              text=str(cell.neighbor_bombs) if                cell.neighbor_bombs > 0 else "")
    if cell.neighbor_bombs == 0:
        for dx, dy in [(-1, -1), (-1, 0), (-1, 1), (0, -1), (0, 1), (1, -1), (1, 0), (1, 1)]:
            if 0 <= x + dx < self.board.size and 0 <= y + dy < self.board.size:
                self._reveal_recursive(x + dx, y + dy)
```
## Run Example

Run the main file and input the size and number of bombs:

![image](https://github.com/user-attachments/assets/bb96d1e9-3c7f-41a9-8ad5-5503527d103c)

You should get a Tkinter window:

![image](https://github.com/user-attachments/assets/c83b70d6-e883-441c-b51b-436c58916fc4)

Left click to reveal a cell (and recursively the cells around it):

![image](https://github.com/user-attachments/assets/094ba5fb-0312-4054-9cc4-3d3bcf83c1bc)

Right click flags a cell:

![image](https://github.com/user-attachments/assets/3fad000f-0e5d-43b4-8173-21cab7b23d1e)

When you reveal a bombed cell:

![image](https://github.com/user-attachments/assets/112c38cb-bc3c-4a90-99ba-53eea2c733fc)

When you reveal all the non-bombed cells:

![image](https://github.com/user-attachments/assets/3b2b5124-745c-4bdb-a478-2946f966586b)



## Submission Guidelines
- For this exercise, Checkstyle will not be applied. You will not be penalized for spacing, brace placement, or other style-guide deviations.
- Submit all your code including the main.py file under a zipped file named ass7.zip. Your zip file should contain only .py files. Please submit your project in the matching submission slot - ex7_win for Windows builds and ex7_linux for macOS/Linux builds.

# Good Luck!
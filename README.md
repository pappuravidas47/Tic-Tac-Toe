# 🎮 Tic Tac Toe – CS50 Final Project

## 🌐 Live Website
Play the game here:
👉 https://pappuravidas47.github.io/Tic-Tac-Toe/

#### 📹 Video Demo

[https://youtu.be/qX_Zg6fi8FA?si=Em66y0nuKdY66qim](https://youtu.be/qX_Zg6fi8FA?si=Em66y0nuKdY66qim)

---

## 📖 About the Project

This project is a web-based implementation of the classic **Tic Tac Toe** game created as my Week 10 Final Project for **CS50 – Introduction to Computer Science**.

The aim of this project was to apply programming fundamentals such as problem solving, conditional logic, functions, modular code structure, and user interaction in a practical and interactive way. Instead of creating a console-based program, I decided to design a graphical browser game so that anyone can easily play it without installing any software.

The game allows two players to enter their names and play against each other directly in the browser. The interface is simple, clean, and user-friendly so that even a non-technical user can understand how to play immediately.

---

## 🎯 Game Rules

Tic Tac Toe is played on a **3×3 grid** between two players.

* Player 1 uses **X**
* Player 2 uses **O**
* Players take turns selecting empty cells
* A player wins when they align 3 symbols:

  * Horizontally
  * Vertically
  * Diagonally
* If all 9 cells are filled and no player wins → the match is a **Draw**

---

## 🧠 Design Decisions

### Why Web (HTML/CSS/JS)?

I chose a browser implementation because:

* No installation required
* Easy to demonstrate in CS50 video
* Accessible to anyone
* Helps practice DOM manipulation and event-driven programming

### Why Factory Functions and Module Pattern?

Instead of writing all code in one file, I structured the program into modules.
This prevents global variables, improves readability, and follows clean coding practices.

The project is divided into logical parts:

* Game Board Controller
* Player Controller
* Display Controller

This separation makes the program easier to debug and extend.

---

## ⚙️ How the Program Works

### 1. Start Screen

When the page loads, the user sees a popup asking for:

* Player 1 Name
* Player 2 Name

The game does not start until both names are entered.

### 2. Game Board

After confirmation:

* A 3×3 clickable grid appears
* Each cell is a button element

When a cell is clicked:

* Current player's symbol is inserted
* Cell becomes locked (cannot be clicked again)

### 3. Turn Switching

The program stores the current player in a variable and switches between **X and O** after every valid move.

### 4. Winner Detection

After every move, the game checks all possible winning combinations:

* 3 Rows
* 3 Columns
* 2 Diagonals

If a combination matches → winner is declared immediately.

### 5. Draw Condition

If all 9 cells are filled and no winner exists:
The program declares a draw.

### 6. End Game

A popup message appears:

* “Player X Wins”
  or
* “Match Draw”

The game stops accepting further input.

---

## 🛠 Technologies Used

* HTML5 (structure)
* CSS3 (styling and layout)
* JavaScript (game logic)
* DOM Manipulation
* Event Listeners
* Factory Functions
* Module Pattern

---

## 📂 File Structure

tic-tac-toe/
│
├── index.html   → Page structure
├── style.css    → UI design
├── script.js    → Game logic
└── README.md

---

## ▶️ How to Run

1. Download or clone the repository
2. Open the project folder
3. Open **index.html** in any browser (Chrome recommended)

No server or installation required.

---

## 💡 What I Learned

Through this project I learned:

* How to convert a real-life game into code logic
* DOM manipulation using JavaScript
* Event-driven programming
* Modular programming
* Handling user input
* Debugging front-end applications

---

## 🚀 Possible Future Improvements

* Restart / Play Again button
* Scoreboard system
* Computer AI opponent (Minimax Algorithm)
* Sound effects
* Mobile responsive design

---

## ❤️ Credits
Made with ❤️ by **Pappu Kumar Ravidas**

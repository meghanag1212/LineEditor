# Simple Line Editor in C

## Project Overview
The Simple Line Editor is a command-line text editor developed using the C programming language. It allows users to create and manage text documents through a menu-driven interface.

## Features Implemented

### Core Features
- Insert a line at a specified position.
- Delete a selected line.
- Display the complete document.
- Save and load documents using file handling.

### Bonus Features
- Search for a word.
- Find and replace text.
- Undo the most recent supported operation.
- Count the total number of lines.
- Count the total number of words.

## Data Structure
The program uses a two-dimensional character array to store document lines.

## Technologies Used
- C Programming Language
- GCC Compiler
- Visual Studio Code

## How to Compile and Run

1. Open the project folder in VS Code.
2. Open the terminal.
3. Compile the program:

   `gcc main.c -o editor -std=c11`

4. Run the program:

   `.\editor`

## Project Files
- `main.c` – Main C program.
- `HELP.md` – Commands and usage instructions.
- `document.txt` – Saved document file.

## Author
Individual Project – Activity 7
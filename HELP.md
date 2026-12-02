# Line Editor – Help Guide

## 1. Introduction
The Line Editor is a simple command-line text editor developed using the C programming language. It allows users to insert, delete, display, save, and load text lines. It also includes additional features such as search, find and replace, undo, line count, and word count.

## 2. Available Commands

| Option | Command | Description |
|---|---|---|
| 1 | Insert Line | Inserts a new line at a specified position. |
| 2 | Delete Line | Deletes a line using its line number. |
| 3 | Display Document | Displays all lines in the document. |
| 4 | Save Document | Saves the document to `document.txt`. |
| 5 | Load Document | Loads the saved document. |
| 6 | Search Word | Searches for a word in the document. |
| 7 | Find and Replace | Replaces an existing word or phrase. |
| 8 | Undo | Reverses the most recent supported modification. |
| 9 | Line Count | Displays the total number of lines. |
| 10 | Word Count | Displays the total number of words. |
| 11 | Exit | Exits the editor. |

## 3. Usage Instructions

1. Open the project folder in VS Code.
2. Open the terminal in the project folder.
3. Compile the program:

   `gcc main.c -o editor -std=c11`

4. Run the program:

   `.\editor`

5. Select the required option from the menu.
6. Follow the instructions displayed by the program.

## 4. Example

To insert a line:
- Select option 1.
- Enter the position.
- Enter the text.

To display the document:
- Select option 3.
- All stored lines will be displayed with their line numbers.

To save the document:
- Select option 4.
- The content will be saved in `document.txt`.

## 5. Data Structure Used

The program uses a two-dimensional character array to store document lines.

- `MAX_LINES` specifies the maximum number of lines.
- `MAX_LENGTH` specifies the maximum characters in each line.
- `count` keeps track of the current number of lines.

This approach provides a simple way to store and manage text in memory.

## 6. Conclusion

The Line Editor demonstrates basic file handling, arrays, strings, functions, and menu-driven programming in C.
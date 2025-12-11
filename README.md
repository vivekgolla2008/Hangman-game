TEAM MEMBERS:
1)G.vivek AP25110011053
2)y.Akshay AP25110010563
3)G.tanvis Krishna AP25110011046
4)T.Dileep Kumar AP25110011042
5)M.Abhiram AP25110011036
1. Project Title and Description:
Project Title: Hangman Game (Website Guessing Edition)
Description: A C-language implementation of the classic Hangman word-guessing game, adapted to challenge users with guessing the names of various websites. The game features a limited number of attempts, letter-by-letter guessing, and feedback on correct or incorrect guesses.
2. How to Play:
Game Objective: Guess the hidden website name before running out of attempts.
Gameplay Mechanics:
The game randomly selects a website name from a predefined list.
The website name is represented by underscores (e.g., _ _ _ _ _ _ _ . _ _ _).
Players input one letter at a time.
Correct guesses reveal the letter in all its occurrences within the word.
Incorrect guesses result in the loss of an attempt (or "life").
The game ends when the player correctly guesses the word or runs out of attempts.
3. Features:
Random selection of website names.
Interactive command-line interface.
Tracking of remaining attempts.
Display of correctly guessed letters and the current state of the word.
Win/loss conditions and appropriate messages.
4. Setup and Installation:
Prerequisites: A C compiler (e.g., GCC).
Compilation:
Code

    gcc hangman.c -o hangman
Execution.
Code

    ./hangman

Guess‑the‑number

This repository contains a simple browser‑based number guessing game implemented using HTML, CSS, and JavaScript. The game invites the player to guess a randomly generated number between 1 and 20, provides feedback on each guess, tracks the current score, and updates a high score.

How to Play

Open the index.html file in a web browser.

A secret number between 1 and 20 is generated.

Enter your guess and click Check!.

The game will respond with:

“Too high!” if your guess is greater than the secret number,

“Too low!” if your guess is lower,

“Correct Number!” if your guess matches the secret number.

Each incorrect guess decreases your score.

The high score is updated whenever a correct guess is made with a higher score than the current high score.

Click Again! to restart the game with a new secret number.

Repository Structure

index.html: The main HTML file defining the structure and user interface of the game.

style.css: The stylesheet controlling the visual presentation.

script.js: The JavaScript logic for game behavior, including random number generation, score tracking, messaging, and user interaction.

Features

Random number generation for each game session.

Dynamic feedback for user guesses.

Score tracking and highscore retention for multiple rounds.

User interface responsive to gameplay changes (e.g., background color change on win).

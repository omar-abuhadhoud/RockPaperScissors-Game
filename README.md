# Rock Paper Scissors

A console Rock Paper Scissors game against the computer, written in C++ while
learning the basics (enums, functions, loops and random numbers).

## What it does

- Asks how many rounds you want to play, from 1 to 10.
- Each round you pick 1 (Rock), 2 (Paper) or 3 (Scissors). The computer picks at
  random using `rand()` seeded with the current time.
- After each round it shows both choices and whether you won, lost or drew, and
  changes the console background colour to match (green for a win, red for a loss, yellow for a draw).
- When the rounds are done it prints how many rounds you won, the computer won and
  were drawn, and who won the game overall.
- It then asks if you want to play again. Scores start from zero for each new game.

Menu input is only checked for range. Typing a letter instead of a number is not
handled.

## Running it

The project was made in Visual Studio 2022. Open `RockPaperScissorsGame.sln`, build
and run. It uses Windows console commands (`cls`, `color`, `pause`), so it is meant
to be run on Windows.

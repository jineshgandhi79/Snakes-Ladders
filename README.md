# Snake & Ladder

## Overview

This is a simple Snake & Ladder (Snakes and Ladders) implementation in Java intended as a low-level design interview exercise. The game supports multiple players, a configurable board size (square board of side `n`), random placement of `n` snakes and `n` ladders via a `Factory`, and two rule strategies: `easy` and `hard`.

Key behaviors:
- Players take turns rolling a single dice (`Dice.throwDice()`), moving according to the chosen rule strategy.
- `Easy` strategy: a player continues rolling while they get `6` and sums those rolls.
- `Hard` strategy: three consecutive sixes cancel the move (player stays in place).
- The `Board` maintains snakes and ladders, and `checkSnakeAndLadder` moves players when they land on those squares.

## How to run

Compile and run with Java 8+.

On Windows (from project folder):

```powershell
javac *.java
java Main
```

This will run the `Main` class which creates a `Game` with a 10x10 board and three players by default.

## Class diagram

![Diagram](image.png)

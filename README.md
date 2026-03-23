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

## Project structure

- `Main` - bootstrapper with `main()`.
- `Game` - orchestrates players, board, and rule strategy.
- `Board` - contains snakes and ladders and checks for landing effects.
- `Factory` - helper to populate the board (snakes/ladders) and return strategy instances.
- `IRuleStratergy` - interface for move strategies; implemented by `Easy` and `Hard`.
- `Player` - player model.
- `Snake`, `Ladder` - simple models for start/end positions.
- `Dice` - utility for dice rolls.

## Class Diagram

The diagram below lists every class/interface with their attributes and methods, and shows relationships between them.

```mermaid
classDiagram
    class Game {
        - Queue<Player> players
        - Board board
        - IRuleStratergy ruleStratergy
        + Game(int n, String rule)
        + addPlayer(Player p)
        + run()
    }

    class Board {
        - int n
        - Map<Integer, Snake> snakes
        - Map<Integer, Ladder> ladders
        + Board(int n)
        + int checkSnakeAndLadder(Player p)
    }

    class Player {
        - String name
        - int position
        + Player(String name)
    }

    class Snake {
        - int start
        - int end
    }

    class Ladder {
        - int start
        - int end
    }

    class Factory {
        - static Set<Integer> used
        + IRuleStratergy getStratergy(String rule)
        + populateSnakes(Map<Integer, Snake> snakes, int n)
        + populateLadders(Map<Integer, Ladder> ladders, int n)
    }

    interface IRuleStratergy {
        + int makeMove(Player p)
    }

    class Easy {
        + int makeMove(Player p)
    }

    class Hard {
        + int makeMove(Player p)
    }

    class Dice {
        + static int throwDice()
    }

    class Main {
        + main(String[] args)
    }

    %% Relationships
    Game *-- Board : owns
    Game o-- Player : players (aggregation)
    Game o-- IRuleStratergy : uses

    Board *-- Snake : contains
    Board *-- Ladder : contains
    Board --> Factory : uses

    Factory --> Snake : creates
    Factory --> Ladder : creates
    Factory --> IRuleStratergy : returns

    IRuleStratergy <|.. Easy
    IRuleStratergy <|.. Hard

    Easy --> Dice : uses
    Hard --> Dice : uses

    Main --> Game : starts
    Main --> Player : creates

``` 

Notes on relation notation used:
- Association: `-->` (plain arrow)
- Aggregation: `o--` (open/plain diamond)
- Composition: `*--` (filled diamond)

## Class & Method Summary

- `Main`
  - `main(String[] args)` – creates `Game`, `Player`s and starts the game.

- `Game`
  - Attributes: `players`, `board`, `ruleStratergy`
  - `Game(int n, String rule)` – constructs board and strategy via `Factory`.
  - `addPlayer(Player p)` – adds a player to the queue.
  - `run()` – runs the main game loop, moves players, checks snakes/ladders, and detects win.

- `Board`
  - Attributes: `n`, `snakes`, `ladders`
  - `Board(int n)` – creates maps and asks `Factory` to populate snakes/ladders.
  - `int checkSnakeAndLadder(Player p)` – returns new position if player landed on snake/ladder.

- `Player`
  - Attributes: `name`, `position`
  - `Player(String name)` – constructor (position initialized to `0`).

- `Snake` / `Ladder`
  - Attributes: `start`, `end` (both ints).

- `Factory`
  - `getStratergy(String rule)` – returns `Easy` or `Hard` strategy.
  - `populateSnakes(Map<Integer, Snake> snakes, int n)` – randomly creates `n` snakes.
  - `populateLadders(Map<Integer, Ladder> ladders, int n)` – randomly creates `n` ladders.

- `IRuleStratergy`
  - `int makeMove(Player p)` – strategy contract.

- `Easy` / `Hard`
  - `int makeMove(Player p)` – implements the strategy logic; both use `Dice.throwDice()`.

- `Dice`
  - `static int throwDice()` – returns 1..6.

## Notes / Possible Enhancements

- Make board size and target configurable (currently code assumes a 10x10 board reaching 100).
- Add deterministic seeding for `Factory` to produce reproducible boards for testing.
- Add unit tests around `Factory` population rules, `IRuleStratergy` behavior, and `Board` checks.

---

If you'd like, I can also render a PNG/SVG of the class diagram and include it in the repo, or add examples of expected console output. Want me to add one of those?

# csharp-games
# C# Games

Two desktop games built with C# and Windows Forms.

## Treasure Hunt 2.0

Search a 4×4 grid for treasure before the 120-second timer runs out.

**How to play**

- Click a square to reveal what it hides.
- The grid hides 3 diamonds, 3 cannonballs and 10 money squares.
- Each money square adds 10 points.
- Each cannonball costs one of your 3 lives.
- Find all 3 diamonds to win. The game closes if you lose all your lives or run out of time.

**Programming concepts**

- An array holds the contents of the grid and is shuffled with random swaps.
- A single event handler processes clicks on all 16 squares.
- A timer drives the countdown.
- Methods separate the shuffle, life and win logic.

## Deal or No Deal

A version of the TV game show with 26 cases holding amounts from $1 to $2,000,000.

**How to play**

- Click cases to open them and remove their amounts from the board.
- After every 5 cases, you receive an offer based on the total of the remaining amounts.
- Choose **Yes** to take the offer and end the game, or **No** to keep playing.

**Programming concepts**

- An array stores the case values and is shuffled with random swaps.
- A single event handler processes clicks on all 26 cases.
- A loop totals the remaining values to calculate each offer.
- Controls are looked up by name to hide opened cases and amounts.

## Running the games

**Requirements:** Windows, Visual Studio and .NET Framework 4.7.2.

1. Download or clone this repository.
2. Open the game's folder and double-click its `.sln` file.
3. Press **F5** to build and run.

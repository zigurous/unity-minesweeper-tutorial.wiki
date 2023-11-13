## Links

- [Tutorial Video](https://youtu.be/HBrF8LJ0Hfg)
- [Source Code](https://github.com/zigurous/unity-minesweeper-tutorial)
- [Discord](https://discord.gg/DdYyWVb)

## FAQs

- [Is the source project free to use?](#is-the-source-project-free-to-use)
- [Why not pick random coordinates again when mines overlap?](#why-not-pick-random-coordinates-again-when-mines-overlap)
- [How do I animate the flood reveal of tiles over time?](#how-do-i-animate-the-flood-reveal-of-tiles-over-time)
- [How do I guarantee the first cell is always empty?](#how-do-i-guarantee-the-first-cell-is-always-empty)
- [How do I implement the middle click "chording" feature?](#how-do-i-implement-the-middle-click-chording-feature)

---

### Is the source project free to use?

Yes, you are free to use the project for any purpose. However, keep in mind that copyright and/or trademark laws can still apply to the original material since many of the games in my tutorials were not originally authored by me. I open source my own code for the community to learn from, but the project is intended for educational purposes only.

---

### Why not pick random coordinates again when mines overlap?

Source code: https://github.com/zigurous/unity-minesweeper-tutorial/blob/main/Assets/Scripts/Game.cs#L57-L81

In order to avoid generating a mine on top of an existing one, we write some additional code in the `GenerateMines` function to increment the random coordinates to the next available cell. Why not just re-pick random coordinates again, like this?

```csharp
private void GenerateMines()
{
    for (int i = 0; i < mineCount; i++)
    {
        int x = Random.Range(0, width);
        int y = Random.Range(0, height);

        while (state[x, y].type == Cell.Type.Mine)
        {
            x = Random.Range(0, width);
            y = Random.Range(0, height);
        }

        state[x, y].type = Cell.Type.Mine;
    }
}
```

The problem with this code is we could theoretically get stuck in an infinite loop where the random coordinates continue to be taken already. Although this code is simpler, and in many cases it would work fine, it's not a good practice to write code that _could_ cause issues. Therefore, we write the code in a slightly more complex way but in a way that can never cause a problem:

```csharp
private void GenerateMines()
{
    for (int i = 0; i < mineCount; i++)
    {
        int x = Random.Range(0, width);
        int y = Random.Range(0, height);

        while (state[x, y].type == Cell.Type.Mine)
        {
            x++;

            if (x >= width)
            {
                x = 0;
                y++;

                if (y >= height) {
                    y = 0;
                }
            }
        }

        state[x, y].type = Cell.Type.Mine;
    }
}
```

Keep in mind, this is just one algorithm for generating mines. There are other approaches we could take entirely.

---

### How do I animate the flood reveal of tiles over time?

We can accomplish this using a [coroutine](https://docs.unity3d.com/Manual/Coroutines.html). We'll be working entirely out of the `Game.cs` script to make this happen. First, we need to add a new import at the top of our script before we can create a coroutine function.

```csharp
using System.Collections;
using UnityEngine;
```

Next, we will update the `Flood` function to be a coroutine by changing the return type to `IEnumerator`.

```csharp
private IEnumerator Flood(Cell cell)
{
    //...
}
```

Instead of calling `return` for our exit conditions we `yield break`.

```csharp
private IEnumerator Flood(Cell cell)
{
    if (cell.revealed) yield break;
    if (cell.type == Cell.Type.Mine || cell.type == Cell.Type.Invalid) yield break;

    //...
}
```

After revealing the cell, we draw the board and yield until the next frame before we continue flooding.

```csharp
private IEnumerator Flood(Cell cell)
{
    // Recursive exit conditions
    if (cell.revealed) yield break;
    if (cell.type == Cell.Type.Mine || cell.type == Cell.Type.Invalid) yield break;

    // Reveal the cell
    cell.revealed = true;
    state[cell.position.x, cell.position.y] = cell;

    // Wait before continuing the flood
    board.Draw(state);
    yield return null;

    //...
}
```

Anytime we call the `Flood` function, we must wrap it in `StartCoroutine`.

```csharp
private IEnumerator Flood(Cell cell)
{
    // Recursive exit conditions
    if (cell.revealed) yield break;
    if (cell.type == Cell.Type.Mine || cell.type == Cell.Type.Invalid) yield break;

    // Reveal the cell
    cell.revealed = true;
    state[cell.position.x, cell.position.y] = cell;

    // Wait before continuing the flood
    board.Draw(state);
    yield return null;

    // Keep flooding if the cell is empty, otherwise stop at numbers
    if (cell.type == Cell.Type.Empty)
    {
        StartCoroutine(Flood(GetCell(cell.position.x - 1, cell.position.y)));
        StartCoroutine(Flood(GetCell(cell.position.x + 1, cell.position.y)));
        StartCoroutine(Flood(GetCell(cell.position.x, cell.position.y - 1)));
        StartCoroutine(Flood(GetCell(cell.position.x, cell.position.y + 1)));
    }
}
```

We have to do the same thing in the `Reveal` function when we initially call the `Flood` function.

```csharp
StartCoroutine(Flood(cell));
```

---

### How do I guarantee the first cell is always empty?

There are a couple steps needed to accomplish this:

1. Wait to generate the cell grid until the player reveals their first cell.
2. Avoid placing mines in the starting cell or any of the adjacent cells.

The source code here on GitHub has been updated to implement this feature, but there are also a lot of other changes compared to the tutorial video that make it hard to describe the changes.

Here are the relevant functions worth looking at to gather insight into how this implemented:

- [NewGame](https://github.com/zigurous/unity-minesweeper-tutorial/blob/6f2887c4c4d613eec18edd68c9d3d397c9ccc621/Assets/Scripts/Game.cs#L32-L43) - Notice how we don't generate the mines in this function anymore
- [Reveal](https://github.com/zigurous/unity-minesweeper-tutorial/blob/23950a31ea0861cf7b0adfb3797d9fc989698007/Assets/Scripts/Game.cs#L67-L80) - The grid is generated when revealing the first cell if it hasn't been generated yet
- [GenerateMines](https://github.com/zigurous/unity-minesweeper-tutorial/blob/6f2887c4c4d613eec18edd68c9d3d397c9ccc621/Assets/Scripts/CellGrid.cs#L29-L60) - An extra condition has been added to avoid generating mines adjacent to the starting cell
- [IsAdjacent](https://github.com/zigurous/unity-minesweeper-tutorial/blob/6f2887c4c4d613eec18edd68c9d3d397c9ccc621/Assets/Scripts/CellGrid.cs#L151-L155) - This is a new utility function that checks if two cells are adjacent to one another

---

### How do I implement the middle click "chording" feature?

Chording is a feature in Minesweeper that lets the player uncover all adjacent tiles to an uncovered tile if it has the correct number of flags.

This is rather complicated feature but I have updated the source code here on GitHub to implement this feature. There are also a lot of other changes compared to the tutorial video that make it hard to describe the implementation, so here are some of the main functions worth looking at to gather insight into the solution:

- [Chord](https://github.com/zigurous/unity-minesweeper-tutorial/blob/23950a31ea0861cf7b0adfb3797d9fc989698007/Assets/Scripts/Game.cs#L144-L173)
- [Unchord](https://github.com/zigurous/unity-minesweeper-tutorial/blob/23950a31ea0861cf7b0adfb3797d9fc989698007/Assets/Scripts/Game.cs#L175-L190)
- [Unchord(cell)](https://github.com/zigurous/unity-minesweeper-tutorial/blob/23950a31ea0861cf7b0adfb3797d9fc989698007/Assets/Scripts/Game.cs#L192-L220)
- [CountAdjacentFlags](https://github.com/zigurous/unity-minesweeper-tutorial/blob/23950a31ea0861cf7b0adfb3797d9fc989698007/Assets/Scripts/CellGrid.cs#L107-L129)
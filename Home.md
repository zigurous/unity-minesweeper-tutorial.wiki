## Links

- [Tutorial Video](https://youtu.be/HBrF8LJ0Hfg)
- [Source Code](https://github.com/zigurous/unity-minesweeper-tutorial)
- [Discord](https://discord.gg/DdYyWVb)

## FAQs

- [Is the source project free to use anywhere?](#is-the-source-project-free-to-use-anywhere)
- [Why not pick random coordinates again when mines overlap?](#why-not-pick-random-coordinates-again-when-mines-overlap)
- [How can I animate the flood reveal of tiles over time?](#how-can-i-animate-the-flood-reveal-of-tiles-over-time)

---

### Is the source project free to use anywhere?

Yes, you are free to use the source project of any of my tutorials for any purpose. However, keep in mind there still may be copyright and/or trademark laws that apply to the original material since most of the games I create for my tutorials are not original works by me. I make my tutorials for educational purposes only, but you are responsible for how you use the materials.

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

### How can I animate the flood reveal of tiles over time?

Source code: https://github.com/zigurous/unity-minesweeper-tutorial/blob/flood-animation/Assets/Scripts/Game.cs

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
    yield return new WaitForEndOfFrame();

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
    yield return new WaitForEndOfFrame();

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
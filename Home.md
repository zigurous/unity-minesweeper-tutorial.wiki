## Links

- [Tutorial Video](https://youtu.be/HBrF8LJ0Hfg)
- [Source Code](https://github.com/zigurous/unity-minesweeper-tutorial)
- [Discord](https://discord.gg/DdYyWVb)

## FAQs

- [Why not pick random coordinates again when mines overlap?](#why-not-pick-random-coordinates-again-when-mines-overlap)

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

        while (cells[x, y].type == Cell.Type.Mine)
        {
            x = Random.Range(0, width);
            y = Random.Range(0, height);
        }

        cells[x, y].type = Cell.Type.Mine;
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

        while (cells[x, y].type == Cell.Type.Mine)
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

        cells[x, y].type = Cell.Type.Mine;
    }
}
```

Keep in mind, this is just one algorithm for generating mines. There are other approaches we could take entirely.
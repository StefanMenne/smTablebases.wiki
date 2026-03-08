# Getting Started

For installation and setup instructions, please refer to the [README](../readme) — it covers where to download smTablebase and how to launch it.

---

# Calculate Tablebases

To start the tablebase calculation, press **Calc**. smTablebase will then continuously calculate all tablebases until stopped.

## Settings

| Setting | Description |
|---|---|
| **Threads** | Number of CPU threads smTablebase will use. If changed while calculation is running, the new value takes effect as soon as possible. |
| **Stop Options** | Defines when to stop calculation: **TB** stops after the next tablebase, **4** stops after all 4-men tablebases, **5** stops after all 5-men tablebases, **Never** runs indefinitely. |
| **Compression** *(Menu)* | **High**: slow generation, less disk space. **Low** / **Medium**: faster generation, more disk space. |

---

# Check Positions

To set up a chess position:

1. Go to the **Board** tab.
2. Right-click a square on the chessboard.
3. Select a piece to place it, or select the empty field option to remove a piece.
4. Ensure the corresponding tablebase has already been generated.

smTablebase will display the position information in the right panel.

> 💡 You can continue calculating further tablebases while checking positions.
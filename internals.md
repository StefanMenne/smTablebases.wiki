# Internals

This document gives an overview of the implementation details.
smTablebase was never intended to be published and some parts are not ideal.
However, this should cover everything needed to dive deeper into the code.

> 📖 Please read [Concepts](concepts) first, as it covers fundamental background information.

---

# Projects

smTablebase consists of the following projects:

| Project | Description |
|---|---|
| `LC` | The compression algorithm |
| `TBacc` | The part of smTablebase needed to access tablebases |
| `smTablebases` | The part of smTablebase with the user interface and tablebase creation |

---

# Move Counter

One core idea of the calculation is to associate every position not only with a result but also with a **move counter**.
The move counter indicates how many moves are possible in a given position. It is decremented each time a move is performed and the result is updated. When the counter reaches 0, the result is considered final.

**Important:** The move counter is only necessary for losing positions. For winning positions it is omitted and always 0.

The reasoning by an example: If a position is marked as win-in-5 then it represents an upper bound. There might be a win-in-3, but in any case there is a move leading to a win-in-5. When the calculation comes to the step where win-in-5 results are used to mark positions with lose-in-6 then we know that the win-in-5 must be a final result. As all steps that would put a win-in-4, win-in-3, win-in-2 or win-in-1 on it were all already done before. So the win-in-5 is final. This is completely different for losing results. This logic does **not** apply here. 
The following argument might also help you to understand it: A win-in-6 is better then a win-in-8 while a lose-in-6 is worse than a lose-in-8 but win-in-6 and lose-in-6 are processed in an earlier step then win-in-8 and lose-in-8.

The move counter is not a heuristic — it is an exact value. A missing move will cause incorrect calculation. It does **not** include capture moves or en passant moves.

> Results with a move counter ≠ 0 are referred to as **unknown results**.

---

# Calculation Steps

The following steps are performed to calculate one tablebase:

1. **Step.InitTB** — Set all positions to `(Init, 0)`, move counter = 0
2. **Step.EpCapAndInit** — Perform en passant capture moves
3. **Step.WTM_CAP / Step.BTM_CAP** — Generate capture and promotion moves and apply results to positions, move counter = 0
4. **MtIllMvCnt**
   - Mark illegal positions
   - Mark mate positions
   - Mark stalemate positions
   - Set all other positions:
     - If no capture move possible: `Res = Init`, move counter = count of possible moves
     - If best capture move is a loss: `Res = lose in x`, move counter = count of remaining non-capture moves
     - If best capture move is a win: `Res = win in x`, move counter = 0
5. **Repeat:** `WTM_MV`, `WTM_EP_TRANS`, `WTM_Finalize`, `BTM_MV`, `BTM_EP_TRANS`, `BTM_Finalize`

```
     WTM  |   BTM      Step1        WTM  |  BTM      Step2    WTM  |  BTM   Step3     WTM  |  BTM     Step4     WTM  |  BTM   
     -1   |   -1        ==>          -1  |   -1       ==>      -1  |   -1    ==>       -1  |   -1      ==>       -1  |   -1  
                      (WTM,1,-)    --------------  (BTM,1,-2) ------------ (WTM,2,-2) ------------ (BTM,2,-3)   ------------
                                      1  |                      1  |    1               1  |    1                 1  |    1   
                                                                   |   -2              -2  |   -2                -2  |   -2
                                                                                        2                         2  |    2
                                                                                                                     |   -3
Repeat Step 5
```

| Value | Meaning | Example |
|---|---|---|
| `-1` | Mate | WTM: White Ka1 Qh2, Black Ka3 Rc1 &nbsp;&nbsp; / &nbsp;&nbsp; BTM: Ka3 Rc1, Black Ka1 |
| `1` | Win in 1 | WTM: White Ka3 Rc2, Black Ka1 |
| `-2` | Lose in 1 | BTM: White Ka3 Rc2, Black Kb1 |
| `2` | Win in 2 | WTM: White Ka3 Ra3, Black Kb1 |

---

# Block Size

smTablebase is optimized for creation time and tablebase size — not for access speed. It is not suitable for an engine requesting frequent lookups; it is intended for user-driven position queries. Every result request triggers decompression of a **16 MB block**. 16 MB is chosen as a compromise between access speed and compression ratio.

> **Side note:** This also means that compression window sizes larger than 16 MB cannot improve the compression ratio.

---

# Mirroring

The program uses horizontal, vertical, and diagonal mirroring to reduce the number of positions. The simplest approach to achieve this is to combine the WK and BK position into one single index.

For example, in the tablebase KQK, the white king positions that need to be handled can be reduced to:
`a1, b1, c1, d1, b2, c2, d2, c3, d3, d4`

If the WK stands on any other field, the board can be mirrored to an equivalent position where the WK stands on one of these fields.

Additionally, when the WK stands on `a1, b2, c3, d4`, diagonal mirroring does not change the WK position, so the BK position can be further restricted.

Positions where the WK and BK stand on neighbouring fields are illegal and can be excluded. This results in **462 total options** to place both kings. This logic is implemented in the class `WkBk`.

---

# Memory Management / Chunks

Every tablebase is split into chunks, each representing all positions with a fixed WK+BK combination. Tablebases without pawns will be e.g. split into 462 chunks. Multiplied with 2 for wtm and btm this sums to 924 chunks. smTablebase can calculate with only **2 chunks in memory** at the same time: one read-only, one read/write. So the ram requirement can be dropped to a minimum. 

There are 3 scenarios:

| Scenario | RAM required | Notes |
|---|---|---|
| Minimum | For 2 chunks per thread | Frequent disk swapping |
| Generate all moves in one step | For up to 10 per thread | 1 write chunk + 1 for piece moves + 8 for king moves. |
| Optimal | For all chunks | Fastest — no disk swapping |


smTablebase prints the following information before each tablebase calculation:

| Information | Meaning |
|---|---|
|MaxBytes/Chunk| Amount of bytes the biggest chunk needs |
|Sum| Amount of bytes that were allocated for chunks|
|Allocated Chunks| Chunks allocated / Total chunks |
|Minimum for current Thread count| Amount of chunks that needs to be reservered in any case with the current selected thread count |
|Minimum for Optimal Speed| Amount of chunks needed (beside of swapping) to run without throtling the calculation |



---

# Threading

Threading is performed at a high level. Each thread must acquire an exclusive lock on the `DataChunk` it intends to write.

---

# Move Generation

During move generation, up to 10 `DataChunk`s are opened and processed. Moves are generated logically from `src` to `dst` but are internally processed from `dst` to `src`.

**Case: No king move** (`WkBkSrc = WkBkDst`)
```
dcSrc = DataChunk[WkBkSrc, WTM]   opened for write — update results
dcDst = DataChunk[WkBkSrc, BTM]   opened for read  — read results and mark position as processed
```

**Case: King move** (up to 8 possible, `WkBkSrc = (WKsrc, BKsrc)`, `WkBkDst = (WKdst, BKdst)`)

As the white king moves, normally `BKsrc = BKdst`, however mirroring can cause this to not hold. All other pieces remain the same (except for mirroring effects).

```
dcSrc = DataChunk[WkBkSrc, WTM]   opened for write — update results
dcDst = DataChunk[WkBkDst, BTM]   opened for read  — read results and mark position as processed
```

> Thread safety during move generation — ensuring no two threads process the same source `DataChunk` simultaneously — is handled in `TasksPrecalculated.cs`.

---

# Abort Criteria for Move Generation

The method `ContinueCalculation` in class `CalcTB` checks whether move processing is complete, using the following abort criteria:

```
                                               FinalResToProcess           FinalResThatAreAlreadyProcessed (not tracked)
                                                      ___/\_________  _________/\__
                                                     /              \/             \

There are 6 types of Results:  +--------------------+-------------------------------+---------------------------------+
                               |   Draw             |   Win                         |  Lose ( with move count > 0 )   |
                               |   Illegal          |   Lose (with move count = 0)  |  Init ( with move count > 0 )   |
                               +--------------------+-------------------------------+---------------------------------+

                               \____________________  _____________________________/ \___________  __________________/
                                                    \/                                           \/
                                                    FinalResCount                          ResultsNotCounted (not tracked)
                                                    Sum is the count of indices
```

**Condition 1:** `FinalResToProcess = 0` *(main condition — sufficient but may trigger late, causing unnecessary steps)*

**Condition 2:** `FinalResCount = TotalIndexCount` AND `DeltaFinalResCount = 0` after each WTM or BTM step *(additional condition for faster abort)*

> Note: `FinalResCount = TotalIndexCount` will never be met when some results remain lose or init with move count > 0. These are instead set to **draw** in the Finalize step, as both sides can make infinite moves without losing.

---

# Finalization of Database

1. Determine max DTM
2. Reorder every block using two `IndexPos` instances (see `ChunkBlockSplitterWrite`)
3. Convert every result to packed form (see `ResToIntConverter`)

---

# File Format

| # | Field | Size |
|---|---|---|
| 1 | `TbHeader` | 61 bytes |
| 2 | `BlockCount` | 4 bytes |
| 3 | `BlockOffsets` | up to 3,612 × 8 bytes = 28,896 bytes |
| 4 | `CompressedBlocks` | variable — may contain additional header specific to the compression algorithm |

---

# Results

Different formats used in smTablebase:

```
schema          human                      struct
format*         readable                   Res

 0              draw                       2000
-1              is mate                    4000                  0
 1              win in 1                      0                  1
-2              lose in 1                  3999                  2
 2              win in 2                      1                  3
-3              lose in 2                  3998                  4
 3              win in 3                      2                  5
```

\* *"schema format"* is useful for theoretical considerations as it follows a simple pattern — see [Calculation Steps](#calculation-steps).

---

# Theoretical Restrictions on Number of Men

```
                                 7-men                   8-men                         Type      Notes
Overall index bound (no pawns):  462 × 62^5              462 × 62^6                    long      always necessary
                                 423,253,368,384         26,241,708,839,808

Overall index bound (pawns):     1806 × ...

DataChunk index bound:           62^5                    62^6                          long      int sufficient for 7-men; may not be sufficient for simplest non-trivial 8-men
  (fixed WkBk, wtm)              916,132,832             56,800,235,584

PieGroup:                                                Choose 6 out of 62            int       int always sufficient
                                                         614,745,519
```

Restrictions by class:

| Class | Restriction |
|---|---|
| `Fields` | `MaxMen <= 10` |
| `PieGroup` | `MaxMen <= 7` (lookup table) |

---

# Bits Needed for Results

Move counter with 8 bits should be sufficient.

```
KQQQQQK
::  ::  ::  ::  
  ::  ::  23  ::
::  25  ::  ::  
  ::  ::25::  ::
::  ::  ::  23  
  ::  25  ::  ::
:: 8::  ::  ::  
  ::  ::  ::  ::
```

| Field | Size | Notes |
|---|---|---|
| Result | 12 bits | Range: −2047 … 2047 &nbsp; (e.g. KQNkrbn: win in 517 moves) |
| Potential new result flag | 1 bit | |
| Padding | 1.333 bits | 4-bit padding for 3 positions stored in one `long` |
| **Sum** | **22.333 bits** | |

---

# Data Chunks

```
     TaBasesRead                                                   TaBasesWrite
        /     \                                                       /     \
       /       \                                                     /       \
     |/_         \                                                 |/_         \
                  \                                                             \
TaBaRead           \                                        TaBaWrite           \
    |               \___________                                |               \___________
    |                           _\|                            |                           _\|
   \_/                                                        \_/
DataChunkRead  <--------->  DataChunkMemoryRead       DataChunkWrite  <--------->  DataChunkMemoryWrite
```

| Term | Description |
|---|---|
| `DataChunkWrite` | One instance per possible WkBk + WTM combination |
| `DataChunkMemoryWrite` | Count depends on available memory |
| `UsingCount` | Number of references obtained via `GetDataChunk`. `UsingCount = 2` means `GetDataChunk` was called twice with the same WkBk/WTM combination — both callers share the same `DataChunkWrite` and `DataChunkMemoryWrite`. This does **not** mean two different `DataChunkWrite` instances share the same `DataChunkMemoryWrite`. |

---

# Important Folders

| Folder | Description |
|---|---|
| `TBacc/checkpin` | Classes representing one row, file, or diagonal of the chessboard for fast check and pinned-piece detection |
| `TBacc/indexpos` | Everything related to converting a position to an index and vice versa; also the enumeration of all indices and positions |

---

# Important Classes

| Class | Description |
|---|---|
| `MyTask` | Base class representing one unit of work during a step. Associated with one .NET thread. Many classes are derived from it for specific work. |
| `Tasks` | Bundles `MyTask` objects. |
| `Calc` | High-level coordination of the calculation |
| `CalcTB` | Created when tablebase calculation starts; passed to all steps during calculation. Holds information that must persist across all steps. |
| `Compressor` | Performs compression |
| `FastBits` | Looping over all data to find positions that need evaluation in each step produces significant overhead, especially due to cache misses. Positions are therefore marked with a single bit, enabling faster iteration. |
| `Res` | Stores one result |
| `ResWithCount` | Result combined with the move counter |
| `PieceGroup` | Base class for a group of identical pieces, e.g. 3 white queens |
| `PieceGroup1` | Derived from `PieceGroup` — exactly 1 piece |
| `PieceGroup2` | Derived from `PieceGroup` — exactly 2 pieces |
| `PieceGroupX` | Derived from `PieceGroup` — any number of pieces |
| `DataChunk` | Base class for a data chunk containing data for one WK+BK combination |
| `TaBa...` | Classes for handling one tablebase |
| `TaBases...` | Classes for handling multiple tablebases |
| `EP` | All en passant calculations |
| `Field` | Represents one square of the chessboard |
| `Fields` | Represents 1, 2, 3, … squares of the chessboard |
| `Pieces` | Defines a set of pieces, e.g. `KQQKR` |
| `TBaccess` | High-level access to request tablebase results |
| `WkBk` | Represents a WK+BK combination — defines their positions on the chessboard |
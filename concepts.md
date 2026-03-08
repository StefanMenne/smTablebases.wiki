# Concepts

This document describes helpful background information for using smTablebase more effectively.
It is optional for end users, but **required reading for developers**.

---

# Abbreviations

Some abbreviations that might be used in this description or in the source code.

| Abbreviation | Meaning |
|---|---|
| `wtm` | White to move |
| `btm` | Black to move |
| `w` / `b` | White / Black |
| `EP` | En passant |
| `cap` | Capture |
| `dtm` | Distance to mate |
| `3-men` | All tablebases with the two kings and one piece (e.g. King + Rook vs. King) |
| `4-men` | All tablebases with the two kings and two pieces |
| `5-men` | All tablebases with the two kings and three pieces |
| `k, q, r, b, n, p` | King, Queen, Rook, Bishop, Knight, Pawn |
| `wk, wq, wr, wb, wn, wp` | White King, Queen, Rook, Bishop, Knight, Pawn |
| `bk, bq, br, bb, bn, bp` | Black King, Queen, Rook, Bishop, Knight, Pawn |
| `WkBk` | Combination of White King and Black King |
| `prom` | Promotion |
| `stm / sntm` | Side to move / Side not to move |
| `src` / `dst` | Source / Destination |
| `sa` | Sequential access |
| `hm` | Half Moves |
| `res` | Result |

---

# Memory Consumption

Via **File → Memory Usage Infos** smTablebase prints a list of all tablebases and their memory requirements, followed by the maximum values per category:

| Category | Max. RAM required |
|---|---|
| 2-men | 0 B |
| 3-men | 241 KB |
| 4-men | 16.1 MB |
| 5-men | 1,020 MB |
| 6-men | 61.8 GB |
| 7-men | 3,840 GB |

To calculate all 3-, 4-, and 5-men tablebases entirely in memory, at least **1 GB of RAM** is required.

For 6-men tablebases, significantly more RAM is needed. Increase the **"RAM to use"** setting in the **Settings** tab accordingly. smTablebase will not allocate more memory than the configured value for data chunks and will swap to disk if necessary.

---

# Compression

Tablebases generate large amounts of data that compress very well. smTablebase supports several well-known compression algorithms and additionally includes its own algorithm called **LC**, which exploits the structure of tablebase data for better compression ratios.

## The Core Idea

Some results can be easily reconstructed and therefore do not need to be stored — for example, all illegal positions. This alone is not sufficient to justify a new algorithm, since the same idea can be combined with traditional algorithms. However, simply cutting data out of the stream destroys its structure, reducing the potential for further compression. **LC preserves the structure while removing reconstructable data.**

## Recalculate Results Setting

The **"Recalculate Results"** setting controls this behavior:

| Value | Description |
|---|---|
| **Disabled** | All data is compressed and stored without removing any reconstructable results. |
| **Remove** | Reconstructable results are cut out of the data stream before compression. |
| **ZeroOut** | Reconstructable results are replaced with zeros rather than removed. Compatible with any compression algorithm, but compression ratio is generally worse than **Remove**. |

## ZeroOut with LC

When **LC** is used together with **ZeroOut**, LC does not simply zero out the bytes. Instead, it applies a marker to distinguish these zeros from regular zeros, then encodes the data assuming it can assign any value to those positions during decompression. This allows LC to find more matches — effectively removing reconstructable bytes without losing structural information.

---

# Decompression

Decompression is very fast for all algorithms and largely independent of the compression method or level used. When **Recalculate Results** is not set to **Disabled**, there is a small additional overhead during decompression.

---

# Testing & Database Consistency

After every tablebase generation, a final verification step is performed:

1. The tablebase is fully decompressed.
2. All optimizations are reversed, producing a fundamental in-memory representation independent of implementation details.
3. An **MD5 checksum** is calculated and compared against a list of known-good checksums.

The file **`TB.txt`** contains a list of approximately 1,500 3-, 4-, 5-, 6-, and 7-men tablebases that can theoretically be generated, along with configurable parameters per entry. MD5 checksums are available for all **3-, 4-, and 5-men** tablebases, meaning every generated tablebase in these categories is automatically verified.

All MD5 checksums listed in the file **`TB.txt`** have passed a cross-check with another Tablebase Generator (**Retrospective Chess Generator 4**). It can therefore be stated with near certainty that all generated 3-, 4-, and 5-men tablebases are correct.

> ⚠️ MD5 checksums for **6- and 7-men** tablebases are not yet available. Correctness of these tablebases cannot be guaranteed. If you let them generate with smTablebase they will get marked yellow and not green.

## Critical Tablebases

`KQK` is the first tablebase
`KPK` is the first tablebase with a pawn
`KQQK` is the first tablebase with two same pieces
`KPKP` is the first tablebase with two opposite pawns and en passant is possible
`KPPKP` is the first tablebase where after a double step of a pawn two en passant captures might be possible

Experience showed that if something goes wrong after some code change, then on this tablebases. 
It has repeatedly been the case that all prior tablebases passed verification while `KPPKP` failed.

**When making code changes, always verify at minimum all 3-, 4-, and 5-men tablebases.**

---

# Compression Results

The following table shows tests run on an **Ubuntu, Fujitsu FUTRO S740, 16 GB RAM, SSD**, calculating a subset of 28 5-men tablebases (KBBBK–KPPKP). Times include calculation, decompression of sub-tablebases (Deflate), and compression. Results for LZMA and Zstd are included for reference, though both have been removed from smTablebase due to marginal benefit versus unnecessary external dependencies.



# Compression Results
The following table shows tests run on an **Ubuntu, Fujitsu FUTRO S740, 16 GB RAM, SSD**, calculating a subset of 28 5-men tablebases (KBBBK–KPPKP). Times include calculation, decompression of sub-tablebases (Deflate), and compression. Results for LZMA and Zstd are included for reference, though both have been removed from smTablebase due to marginal benefit versus unnecessary external dependencies.

| Algorithm | Disabled (Size / Time) | ZeroOut (Size / Time) | Remove (Size / Time) | Comment |
|---|---|---|---|---|
| LC Level 0 | | 913 / 7:56:40 | | |
| LC Level 1 | 1054 / 7:44:31 | 917 / 6:52:30 | | ⚠️ CompressionProfile "High" |
| LC Level 2 | | 931 / 4:29:15 | | |
| LC Level 3 | 1092 / 3:33:47 | 951 / 3:22:15 | 1135 / 3:41:12 | |
| LC Level 4 | | 999 / 2:46:54 | | ⚠️ CompressionProfile "Mid" |
| LC Level 5 | | 1108 / 2:32:16 | | |
| LC Level 6 | | 1460 / 2:05:26 | | |
| LZMA 16 MB | 1088 / 3:26:41 | 1205 / 6:10:54 | 1091 / 3:09:09 | best compression with "remove" strategy; but slow and not better than LC |
| Zstd 15  3 bytes | | | 1434 / 1:29:08 | |
| Zstd 19  3 bytes | | | 1320 / 2:18:21 | |
| Zstd 22  3 bytes | 1345 / 2:53:21 | 1457 / 4:57:15 | 1316 / 2:42:44 | |
| Zstd 22  4 bytes | 1383 / 2:44:20 | 1529 / 4:42:35 | 1341 / 2:34:34 | |
| Brotli 1 | 2887 / 0:45:51 | | | |
| Brotli 3 | 2497 / 0:46:00 | | 2262 / 0:48:50 | |
| Brotli 5 | | | 1802 / 0:51:36 | |
| Brotli 6 | | | 1756 / 0:52:46 | ⚠️ CompressionProfile "Fast" |
| Brotli 8 | | | 1671 / 1:04:32 | |
| Brotli 9 | | | 1638 / 1:19:38 | |
| Brotli 10 | | | 1258 / 2:38:57 | |
| Brotli 11 | 1218 / 6:31:05 | 1351 / 12:54:30 | 1179 / 6:05:34 | |
| Deflate Optimal | | | 2084 / 0:49:56 | |
| Deflate Smallest Size | 2277 / 0:56:54 | 2802 / 1:03:07 | 2049 / 0:59:35 | |
| No Compression | 14921 / 0:45:22 | | 13758 / 0:47:37 | |

# LC Compression Algorithm — Internals

The tablebases does not need to store all results, as some can be easily recalculated — for example, all illegal positions. Setting these values to 0 causes the compression algorithm to encode many useless zeros. Cutting these values out of the data stream destroys its structure — for example, every 8th item is only one field away. LC combines both approaches.

The concept and related basics are already described in [Concepts](concepts) and [Internals](internals). It is recommended to read at least the compression-related sections of those documents before continuing here.

Additionally, a basic understanding of LZMA or at least how a Range Coder works is assumed.

---

# Basics

LC is a compression algorithm similar to LZMA. The encoding and decoding are heavily inspired by it and differ only in minor details. The search for the best encoding, however, was developed from scratch and may differ significantly.

The motivation for a new algorithm is the idea of **marking bytes** in the source data to indicate that their encoding/decoding value does not matter — they can be decoded with any value. These are called **marked bytes**.

---

# Bytes per Item

To reduce complexity, this document refers to bytes throughout. However, LC — like other compression algorithms — may operate on 2-byte items. smTablebase always stores results in 2-byte items regardless of how many bytes are actually required to encode a result, meaning all values have a leading zero byte.

> **Note:** Counterintuitively, 2-byte item coding does not improve the compression ratio in practice.

---

# Short Coding Search

To understand how LC searches for the shortest (in bits) encoding, three components work together:

| Component | Description |
|---|---|
| **Match Generator** | Finds repeated byte sequences in the data |
| **Search Window** | Manages and compares candidate coding paths |
| **Coding State** | Tracks encoder/decoder state to improve probability estimates |

Correspondingly named classes can be found in the code.

---

# Coding State

During encoding and decoding, the encoder/decoder maintains an internal state storing information about previous codings, which is used to calculate probabilities for future codings. This reduces the number of bits needed to encode each item via the Range Coder.

The Coding State consists of many fixed-point values organized in probability trees. It is critical that the Coding State of the encoder and decoder — as well as the Range Encoder and Range Decoder — match **exactly**, down to the bit level, even though they represent fixed-point values.

For example, after the encoder has coded the 500th byte, its Coding State is identical to the Coding State of the decoder after decoding the 500th byte.

The **Short Coding Search** manages multiple coding states and multiple possible coding paths.

The important distinction:

- The encoder and decoder each maintain **one** Coding State, updated after each coded byte or sequence of bytes.
- The Short Coding Search algorithm works with **many Coding States in parallel**, each associated with a different candidate coding path.

---

# Coding Costs

The Short Coding Search uses heuristics and prunes some calculations, but conceptually it attempts to calculate the exact optimal coding. This means it tracks the exact number of bits used so far for each candidate path.

---

# Coding Path

A Coding Path is a sequence of coding steps that represents a complete instruction set for the encoder to encode all the data.

The Short Coding Search iterates byte by byte through the data, maintaining a set of Coding Paths that are updated, rejected, or split into new paths.

For every Coding Path available after processing `n` bytes, the algorithm tracks:

- All coding steps performed up to the current byte position
- The Coding State resulting from executing all those steps
- The exact coding costs (not in bits directly, as that would require a logarithm, but representing an exact bit count)

---

# Immutable Coding State

Because Coding States must be split frequently and compression is time-critical, the implementation requires careful design. Coding States are implemented using a **pool of reusable arrays**, and Coding State instances are **immutable**, created by borrowing arrays from the pool.

---

# Search Window

The Search Window manages the different Coding States. It is implemented as a **ring buffer** split into three parts:

```
  n-k    n-k+1   ...    n-2    n-1      n       n+1     n+2    ....    n+m    
                                         /\
                                       current
 <----------------------------------> <--------> <------------------------->
  already processed;                    costs       costs, backlink
  Coding State and costs for best       backlink   to be processed later
  Coding Path
```

| Region | Contents |
|---|---|
| Left of `n` (history) | Coding Path, coding costs, and Coding State for the best path to each position |
| Position `n` (current) | Costs and a backlink to a previous position `p` |
| Right of `n` (future) | Provisional costs and backlinks, to be processed later |

## Step at Position `n`

**Preconditions:**
- We are at position `n`
- For positions `n-k, ..., n-1`: the best coding costs, Coding State, and Coding Path are known
- Position `n` is marked with a predecessor position `p` (from `n-k, ..., n-1`), the costs for the coding following the path through p to n and the coding type to perform the last coding from p to n. 
- For positions `n+1, ..., n+m` we have the same as for position n but they are preliminary  and might be updated 

**What the algorithm does at position `n`:**

1. Fix the reference to position `p` meaning let it like it is but do not allow to change it anymore; since `p` also references its predecessor, this defines a complete coding path from byte 0 to byte `n`
2. Fix also the coding step used to go from `p` to `n` 
3. Perform the coding from `p` to `n` to obtain the new Coding State, which is then applied to `n`
4. Loop through all possible codings from position `n` (varying type and length):
   - Calculate the cost of each coding and add it to the costs at `n`
   - Compare the resulting total cost to the provisional cost stored at position `n+l`, where `l` is the length (number of bytes covered by the current coding)
   - If the new cost is lower, update position `n+l` with the new cost and a backlink to `n`

---

# Match Generator

The Match Generator searches the data for byte-equal sequences.

In the default configuration it finds all equal sequences of length **2, 4, 8, 16, 32, 64, 128, and 256** bytes. It is continuously updated while iterating through the data from position 0 to `n-1`.

At position `k`, it can quickly reconstruct all sequences of the supported lengths that match between some position `j < k` and position `k`.

**Example:** If `data[3..6] == data[13..16]`, and the Match Generator is currently at position `k = 13`, it reports a match of length 4 at position `j = 3`.

The Match Generator uses a **divide-and-conquer** approach and requires only **8 steps** to find all matches of the supported lengths. It is not fundamentally restricted to powers of 2 — it could equally support lengths such as 2, 3, 4, 5, 8, 16, 32, and 84.

Internally, it assigns **unique IDs** to every byte sequence of a given length. These IDs are then merged to produce new IDs for longer combined sequences.


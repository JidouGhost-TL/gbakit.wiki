> **[← Back to Bionicle - Matoran Adventures](Bionicle-Matoran-Adventures)** · **[Save Data Index](Save-Data)** · Release Key: `A5AE-r0-a0df916402b36c0b` · Confidence: `MEDIUM`

**Sample save file:** [download `.sav` (512 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/bionicle-matoran-adventures/bionicle-matoran-adventures.sav) — raw battery-save dump captured from clean-room emulation.

**Machine-readable format schema:** [save-format.json](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/bionicle-matoran-adventures/save-format.json) (`gbakit-save-research/1`).

# GBA Clean-Room Save Format Report — Bionicle: Matoran Adventures (USA, Europe) (En,Fr,De,Es,It,Nl,Sv,Da)

- Release key: `A5AE-r0-a0df916402b36c0b`
- Game code / header family: `A5AE` / `A5A`
- ROM SHA-256: `a0df916402b36c0b605201059e4d7872c4c94d88b43473d270ed3ab6bf56d002`
- Corpus: `saves/sav-00-f1492.sav` (512 B, SHA-256 `0bd95f94c551d6b5eb02330f309d716afe533f511603cdcde2d6fb34e6cb3b59`), `ghidra/decompiled.c` (65 functions), `ghidra/save_related_functions.c` (3 DMA3 MMIO seeds), `ghidra/callgraph.json` (65 nodes), 4 `states/*.identity.json` files (frames 1458/1492/1492/1620).
- Method: every claim below is derived only from those files plus standard GBA hardware addresses. No external game-specific source was used.

> **Offset convention (read first).** The `.sav` file does **not** store the EEPROM contents in RAM byte order. Within each 8-byte EEPROM block, the file bytes are the reverse of the logical (RAM) byte order. This is not an assumption: it is the only per-block permutation (tested: raw LE, raw BE, 2-/4-/8-byte reversals) under which the decompiled checksum in `FUN_08156508` verifies against the real file (Section 4). Throughout this report, **logical offset** = offset in the RAM-order image obtained by reversing each 8-byte block of the file; **raw offset** = offset in `sav-00-f1492.sav` as-is. Logical↔raw mapping inside a block: `raw = block_base + (7 - (logical - block_base))`. Block bases (0x000, 0x008, …, 0x100, …) are identical in both images.

---

## 1. Executive Summary & Overall Confidence

**Overall confidence: `MEDIUM`.**

### Proven (code + `.sav` bytes agree — `CONFIRMED_VERIFIED`)

1. **Physical media is a 512-byte EEPROM image** (4 Kbit; the packet's "EEPROM 4K" is kilobits). The single sample is exactly 512 bytes, erased fill is `0xFF`, and the only validated save structure is read as 8-byte EEPROM blocks (Section 2, 3).
2. **A 24-byte validated structure exists at logical offset `0x100`** (EEPROM blocks 32–34, read as blocks 32–47). Its integrity algorithm is a **seed-7 additive 16-bit sum over 11 little-endian `u16` words, stored in word 11** at logical `0x116`. Computed and stored values both equal `0x000D` on the sample — an exact match (full Python trace in Section 4).
3. **The deserializer `FUN_08156508` (0x08156508) is fully mapped**: on checksum success it copies the low bytes of words 0–5 into a 6-byte RAM array, words 6/7/8/9/10 into individual RAM bytes; on checksum failure it installs defaults (`array=[1,0,0,0,0,0]`, two bytes `=2`); on read error it calls the un-decompiled `func_0x0816ab68`. The sample is a genuine near-initial save, not the failure fallback: it differs from the defaults in words 8 and 9 (Section 5).
4. **No magic signature exists** in either active span, and none is checked in code (no string literals at all in `decompiled.c`).
5. **The three pre-extracted "save-bus" DMA3 seeds are false positives.** `FUN_08155800`, `FUN_0815feb0`, and `FUN_081658c8` all write DMA3 registers (`0x040000D4/D8/DC`), but none targets the EEPROM window `0x0D000000`; one demonstrably targets VRAM (`0x06001800`). They are graphics DMA, not save I/O (Section 3.1).

### Static-only (`CONFIRMED_STATIC` — in code, not observable in the sample)

- The bracketing helpers `FUN_0816a924` / `FUN_0816a998` and the block-read helper `FUN_0816ab08(0x10, 2)` around the load; the failure-default values; the read-error path to `0x0816ab68`.

### Open / hypothesis (`HYPOTHESIS` / `UNKNOWN`)

- **The save writer does not exist in the traced corpus.** No function computes the seed-7 sum and stores it, no function writes EEPROM blocks, and no code anywhere touches `0x0D000000` (EEPROM), `0x0E000000` (SRAM/Flash), the Flash `0x5555/0x2AAA` command addresses, or `WAITCNT (0x04000204)` — grep-verified over all 65 functions. The writer, the true low-level EEPROM serial/DMA3 bitstream driver, and all in-game mutation callers (level completion, options changes, …) were never executed during the traced frames (≤1620, boot/title only, per `states/`), so they were never decompiled.
- **The 16-byte structure at logical `0x000`** (words `[3,0,0,0,0,0,3,0xFFFF]`) has no reader, writer, or checksum in the corpus. It is a hypothesis-grade second block (Section 2, 5).
- **Semantic names of all fields are unknown.** Only their types, sizes, RAM destinations (as Ghidra literal-pool symbols, whose target values are not recoverable from the decompiled text), and observed values are known. All gameplay meanings suggested below are labelled hypotheses.
- **RAM mirror addresses are unknown.** `decompiled.c` references RAM only through ROM literal-pool symbols (`iRam0815665c`, `puRam08156660`, … at ROM `0x081566xx`); the pointer values stored at those ROM addresses are not present in the corpus, so no `0x02xxxxxx`/`0x03xxxxxx` address can be honestly assigned. Fields below use `ram_addr: null` with the literal symbol recorded as evidence.

Why not HIGH: one of two active blocks, the entire write path, and all field semantics remain unproven. Why not LOW: media, geometry of the main block, its checksum, its deserializer, and its defaults are byte-exact verified against the real save.

---

## 2. Physical Media, Slot Geometry & Redundancy

| Property | Value | Evidence |
|---|---|---|
| Media kind | EEPROM, 512 bytes total (4 Kbit) | File size exactly 512; packet media tag `EEPROM 4K`; block-granular (8 B) addressing in `FUN_0816ab08` |
| Schema media id | `eeprom512` | 512 B (not 8 KB) |
| Erased / fill byte | `0xFF` | 474 of 512 bytes are `0xFF`; `hexdump_and_diffs.txt: background_fill=0xff` |
| SDK save tags | none | Packet: `none detected`; no tag strings in `decompiled.c` |
| EEPROM block size | 8 bytes | `FUN_0816ab08` advances the destination by 8 per block index (Section 3) |
| Total EEPROM blocks | 64 (addresses 0–63) | 512 / 8 |
| Blocks ever written in sample | 0, 1, 32, 33, 34 | All other blocks are pure `0xFF` |
| Byte order in file | Reversed within each 8-byte block vs. RAM order | Checksum verification, Section 4 |

### Active spans (raw = logical at block granularity)

| Span (raw/logical block base) | Size | EEPROM blocks | Content (logical, RAM order) |
|---|---|---|---|
| `0x000–0x00F` | 16 B | 0–1 | `03 00 00 00 00 00 00 00 00 00 00 00 03 00 FF FF` |
| `0x010–0x0FF` | 240 B | 2–31 | all `0xFF` (never written) |
| `0x100–0x117` | 24 B | 32–34 | `01 00 00 00 00 00 00 00 00 00 00 00 02 00 02 00 00 00 01 00 00 00 0D 00` |
| `0x118–0x1FF` | 232 B | 35–63 | all `0xFF` (never written; blocks 35–47 are still read by the loader into its 128-byte buffer) |

### Slots / copies

- **Slot A (hypothesis)** — EEPROM blocks 0–1 at offset `0x000`, at least 16 bytes written. No code in the corpus reads or writes it. Its allocation may be up to 128 bytes (blocks 0–15) by symmetry with Slot B, but only 16 bytes have ever been written in this sample.
- **Slot B (verified)** — EEPROM blocks 32–47 at offset `0x100`, read as a 128-byte buffer by `FUN_0816ab08(0x10, 2)` (16 blocks × 8 B, page/base index `2*16 = 32`). Only the first 24 bytes (blocks 32–34) are validated and consumed by `FUN_08156508`; the remaining 104 bytes of the allocation are still erased in the sample.
- **Redundancy / mirroring: none.** The two spans hold different values and different lengths; neither is a copy of the other. There is no A/B ping-pong pair, no duplicated block, and no backup copy of Slot B anywhere in the 512 bytes (all remaining bytes are `0xFF`).
- **Generation / sequence counters: none observed.** No field in either span is incremented or compared as a generation in any traced function, and no counter-like monotonically increasing value exists in the sample beyond the field values themselves.
- **Selection rule:** fixed addresses, not newest-wins. Slot B is always read from block 32 (hard-coded argument `2` in `FUN_08156508`'s call to `FUN_0816ab08`). Validity is decided per-block by the checksum, with default-substitution on failure — never by choosing between copies.

### Timing evidence from `states/`

`sav-00-pre.ss` (frame 1458) differs from `sav-00-post.ss`/`gameplay.ss` (frame 1492, identical hashes `3604704ce8c6e173`), and the packet probe reports `save_preserved: true`. The 512-byte image above therefore existed by frame 1492 and survived a cold reload. This is consistent with both blocks being written once early (first-boot formatting/initialisation) and then only read — which also explains why no writer appears in a trace that ends at frame 1620: any later writer (e.g. on level completion) was never exercised.

---

## 3. Save Writer, Reader & Caller-Chain Architecture

### 3.1 Low-level hardware I/O drivers — and the three DMA3 false positives

A grep over all 65 decompiled functions finds **zero** references to `0x0D000000` (EEPROM), `0x0E000000` (SRAM/Flash), `0x5555`, `0x2AAA`, or `0x04000204` (WAITCNT). The only save-adjacent MMIO in the corpus is DMA3 (`0x040000D4` = DMA3SAD, `0x040000D8` = DMA3DAD, `0x040000DC` = DMA3CNT), used by exactly the three pre-extracted seeds. None of them can be the EEPROM driver, because a GBA EEPROM transfer must use DMA3 with one endpoint at `0x0D000000` and a bit-serial length (9/17-bit command + data), and none does:

| Function | DMA3 source | DMA3 dest | DMA3CNT | Verdict |
|---|---|---|---|---|
| `FUN_08155800` (0x08155800) | stack `auStack_20` | literal `uRam081558cc` (target value not in corpus) | `0x85000100` (enable, 256 units) | Graphics/table DMA preceded by a callback-table walk (`*puRam081558c4` index × 0x10 stride). **Not EEPROM** — no `0x0D000000` endpoint. Callers: none in callgraph (indirect dispatch). |
| `FUN_0815feb0` (0x0815feb0) | stack `uStack_30 = 0xA0` | literal `uRam081603a0` | `0x85000040` (enable, 64 units) | Sprite/entity update loop (0x18-byte entity records, screen-space culling at 0x158/0xC1) that also performs a small DMA. **Not EEPROM.** Callers: none. |
| `FUN_081658c8` (0x081658c8) | stack `auStack_6` | **`0x06001800` (VRAM)** — proven in code | `0x81000400` (enable, 1024 units) | VRAM fill/copy. **Definitively not save media** (destination is VRAM). Callers: none. |

The generic DMA-copy wrapper `FUN_0817f4b0` (Thumb, 0x0817f4b0) — writes two address registers and a count register with bit 31 set (`param_3 | 0x80000000`), then spins on bit 15 of the count register — is a library DMA routine used by graphics/sound code. It is never called with an EEPROM endpoint by any traced function.

**Conclusion:** the true EEPROM serial driver (DMA3 ↔ `0x0D000000`) and any SRAM byte-copy / Flash command-sequence driver are **absent from the traced corpus**. This game is EEPROM-only per the packet and the 512-byte sample; there is no evidence of SRAM or Flash support in code or data.

### 3.2 The verified reader / deserializer chain (Slot B)

#### `FUN_08156508` (0x08156508) — load + validate + deserialize (the only proven save function)

No caller in `callgraph.json` (reached indirectly — via a function-pointer/jump table, as are most top-level functions in this corpus; the graph lists it with `callers: []`). Its body, mapped line-by-line:

1. `func_0x0816a924()` — bracketing helper A (Section 3.3).
2. `sVar10 = func_0x0816ab08(0x10, 2)` — EEPROM block read (Section 3.2.1). On non-zero return: `func_0x0816ab68()` (not decompiled) and return — no RAM fields are updated.
3. `func_0x0816a998()` — bracketing helper B (Section 3.3).
4. Checksum over the RAM buffer (`iRam0815665c` literal): seed `7`, 11 `u16` words, compare against word at buffer `+0x16` (Section 4).
5. **On match** — deserialize low bytes only (high bytes of every word are ignored and are all zero in the sample):
   - `puRam08156660[0..5]` (6-byte RAM array "A") ← low bytes of words 0–5 (`*(byte*)(buf + i*2)`);
   - `*puRam08156670` ← low byte of word 6 (buffer `+0x0C`);
   - `*puRam08156668` ← low byte of word 7 (buffer `+0x0E`);
   - `*puRam08156674` ← low byte of word 8 (buffer `+0x10`);
   - `puRam0815666c[0]` ← low byte of word 9 (buffer `+0x12`); `puRam0815666c[1]` ← low byte of word 10 (buffer `+0x14`).
6. **On mismatch** — install defaults and touch nothing in EEPROM:
   - `puRam08156660[0..5] = [1,0,0,0,0,0]`; a second 6-byte array `puRam08156664[0..5] = [1,0,0,0,0,0]`;
   - `*puRam08156668 = 2`; `*puRam08156670 = 2`; `*puRam08156674 = 0`; `puRam0815666c[0..1] = [0,0]`.
   - Note the second array (`puRam08156664`) is defaulted here but is **not** loaded from Slot B on the success path — it must be loaded by another (untraced) reader, or it mirrors array A. Flagged as an open question.

#### 3.2.1 `FUN_0816ab08` (0x0816ab08) — EEPROM block-read helper

Signature from the caller: `FUN_0816ab08(count=0x10, page=2)` returns `char` (0 = success). Body: for `i` in `0..count-1`, calls the indirect thunk `func_0x0817faf0(block_index = i + page*16, dest)` with `dest` advancing by **8 bytes per block**, returning the first non-zero result immediately. With `(0x10, 2)`: blocks **32–47**, 128 bytes into the RAM buffer. The 8-byte stride and 6-bit-range block numbering (32–47 of 64) are exactly GBA EEPROM addressing (each EEPROM address selects 8 bytes). The thunk at 0x0817faf0 is a one-instruction indirect jump (`(*pcRam0817faf8)()`) whose target — the actual per-block EEPROM/DMA3 routine, almost certainly in the untraced library region alongside `FUN_0817f4b0` — is not in the corpus. **How mapped:** argument arithmetic in `FUN_08156508` + stride/return-value behaviour here; the per-block transfer itself is `CONFIRMED_STATIC` for its interface, `UNKNOWN` for its implementation.

#### 3.3 Bracketing helpers

- `FUN_0816a924` (0x0816a924), called immediately before the read: clears DISPCNT bit 12 (`uRam04000000 &= 0xEFFF`), calls `FUN_0817d738` (sound-engine init, which calls `FUN_0817d6dc` + `func_0x0817e004`), copies a two-word value into a RAM struct (`puRam0816a988`), calls `func_0x0817facc(3, struct+6)`, then sets `*puRam0816a990 = 0`, `*puRam0816a994 = 1`.
- `FUN_0816a998` (0x0816a998), called immediately after the read: sets DISPCNT bit 12 (`|= 0x1000`, OBJ enable), writes `3` to `0x04000200` (REG_IE), restores pointer fields (`puRam0816a9fc`, `puRam0816aa00 = 1`, …).

These two look like a suspend/resume pair around the EEPROM access (display/sound/interrupt state saved, then restored) — a common pattern because EEPROM DMA3 transfers must not be interrupted by other DMA. Their exact purpose is `HYPOTHESIS`; that they bracket every Slot B load is `CONFIRMED_STATIC`. Neither mutates any save field.

### 3.4 Serialization / writer — absent

No traced function: (a) computes the seed-7 sum except `FUN_08156508` itself (verification only — it never stores the result), (b) assembles `u16` words from the RAM byte fields, (c) calls any EEPROM-write counterpart of `FUN_0816ab08`, or (d) touches `0x0D000000`. The only candidate is the un-decompiled `func_0x0816ab68` (0x0816ab68), called from `FUN_08156508` **only when the read itself returns an error** — plausibly "format/initialise EEPROM" or "write defaults", but with no body available its role is `UNKNOWN`. Likewise, no in-game caller that mutates the RAM fields (`puRam08156660` array, `puRam08156668/70/74`, `puRam0815666c`) before a flush was traced: within `decompiled.c` those literal symbols are written only by `FUN_08156508`. Other functions referencing the same RAM addresses would use different literal-pool symbols, and the target values needed to join them are not in the corpus — so mutation callers are honestly **unmapped**, not absent from the game.

### 3.5 Caller-chain summary

| Chain | Path | Trigger context | RAM fields updated | How mapped |
|---|---|---|---|---|
| C1 (verified load) | `??? (indirect) → FUN_08156508 → FUN_0816a924; FUN_0816ab08(0x10,2) → FUN_0817faf0 ×16; FUN_0816a998` | Boot/title initialisation (by frame ≤1492 per `states/`) | On success: array A (6 B), bytes at `08156668/70/74`, pair at `0815666c` ← Slot B words 0–10. On bad checksum: defaults incl. second array at `08156664`. On read error: none (→ `FUN_0816ab68`) | Body of `FUN_08156508`; `callgraph.json` shows all three helpers as caller-less because the decompiler emitted them as `func_0x…` thunks — the edges were recovered from the C text, not the graph |
| C2 (excluded) | `FUN_08155800 / FUN_0815feb0 / FUN_081658c8` (DMA3) | Graphics/sprite frame updates | None (VRAM/OAM-class destinations) | DMA3CNT values + the proven VRAM destination `0x06001800` in `FUN_081658c8`; no `0x0D000000` anywhere |
| C3 (unknown write) | `??? → func_0x0816ab68` and any EEPROM writer | Presumed first-boot formatting and/or post-progress save | Presumed: RAM fields → Slot B words 0–10 + checksum word 11; Slot A blocks 0–1 | Only the call site in `FUN_08156508` is observed; writer body never traced |

Every other function in `decompiled.c` (input `FUN_08155430`, display init `FUN_0815ea98`/`FUN_08162c74`/`FUN_08166458`, sound engine `FUN_0817d6dc…FUN_0817f240`, division `FUN_0817f7bc`, decompression `FUN_0815e3ec`, text rendering `FUN_081659d8`, etc.) was inspected and contains no save-media access, no checksum, and no writes to the save RAM fields. They are callers of nothing save-related.

---

## 4. Magic Signatures & Checksum / Integrity Algorithm

### 4.1 Magic signatures

**None.** Neither active span contains an ASCII or constant magic: Slot B logical bytes are `01 00 00 00 … 02 00 02 00 … 01 00 … 0D 00` (small integers, no header), Slot A is `03 00 … 03 00 FF FF`. Code-side, `decompiled.c` contains no string literals and no multi-byte constant comparison against the save buffer — validity rests entirely on the checksum below. `magic_signatures` in `save-format.json` is therefore an empty list. The `0xFFFF` word 7 of Slot A is erased-fill, not a magic (it is the untouched second half of EEPROM block 1).

### 4.2 Checksum algorithm (Slot B) — exact

From `FUN_08156508` (decompiled.c lines 380–389):

```c
uVar12 = 7;                                   // seed
uVar11 = 0;
do {
    iVar1 = uVar11 * 2;
    uVar11 = uVar11 + 1 & 0xff;
    uVar12 = (int)(((uint)*(ushort *)(buf + iVar1) + (uVar12 & 0xffff)) * 0x10000) >> 0x10;
} while (uVar11 < 0xb);                       // 11 words: buf+0x00 .. buf+0x14
if ((uint)*(ushort *)(buf + 0x16) == (uVar12 & 0xffff)) { /* valid */ }
```

- **Algorithm:** `sum16_le` — additive sum of little-endian `u16` words, **seed = 7**, truncated to 16 bits each iteration (the `*0x10000 >> 0x10` idiom is a 16-bit truncation with sign extension; the final `& 0xffff` comparison makes it equivalent to mod-65536 addition for all inputs here).
- **Covered range:** logical `0x100–0x115` inclusive (words 0–10, 22 bytes).
- **Stored at:** word 11, logical offset `0x116` (2 bytes, LE `0x000D`). In raw file bytes, block-reversal places these at raw `0x110–0x111` as `00 0D` (raw LE word `0x0D00`).
- **Endianness:** words are LE in the logical (RAM) image; the file image is per-8-byte-block reversed (Section 2 convention). There is no complement, XOR, CRC, or final negation.

### 4.3 Python verification against the real `.sav` (executed in this workspace)

```python
import struct, hashlib
data = open('saves/sav-00-f1492.sav','rb').read()
logical = b''.join(data[i:i+8][::-1] for i in range(0, len(data), 8))  # undo per-block reversal
words = [struct.unpack_from('<H', logical, 0x100 + i*2)[0] for i in range(12)]
acc = 7
for i in range(11):
    acc = (acc + words[i]) & 0xffff
print(words, hex(acc), hex(words[11]), acc == words[11])
```

Observed output (full run):

```
file=saves/sav-00-f1492.sav size=512 sha256=0bd95f94c551d6b5eb02330f309d716afe533f511603cdcde2d6fb34e6cb3b59
logical words @0x100..0x117: ['0x1', '0x0', '0x0', '0x0', '0x0', '0x0', '0x2', '0x2', '0x0', '0x1', '0x0', '0xd']
  after word0 (1): acc=8 (0x0008)
  after word1 (0): acc=8 (0x0008)
  after word2 (0): acc=8 (0x0008)
  after word3 (0): acc=8 (0x0008)
  after word4 (0): acc=8 (0x0008)
  after word5 (0): acc=8 (0x0008)
  after word6 (2): acc=10 (0x000a)
  after word7 (2): acc=12 (0x000c)
  after word8 (0): acc=12 (0x000c)
  after word9 (1): acc=13 (0x000d)
  after word10 (0): acc=13 (0x000d)
COMPUTED checksum = 13 (0x000d)
STORED   checksum (logical word11 @0x116) = 13 (0x000d) raw_file_bytes@0x110..0x111=000d
MATCH = True
 raw (untransformed) LE seed7 sum11 @0x100 = 0x1307 vs stored raw word11 0x0 (no match -> transform required)
logical block0 words: [3, 0, 0, 0, 0, 0, 3, 65535] (no seed7/11-word checksum applies; word7=0xffff erased)
```

Computed `0x000D` = stored `0x000D` — **verified**. The counter-test on the untransformed file bytes gives `0x1307 ≠ 0x0000`, confirming the per-block reversal is required and real (it is also what makes every field a small integer instead of a byte-swapped `0x0100/0x0200`-style value). Slot A (`0x000`) does **not** satisfy this algorithm under any seed/count variant tried (its word 7 is erased `0xFFFF`); no integrity algorithm for Slot A is known.

---

## 5. Complete Field Map Table

Offsets are **logical** (RAM-order; see Section 2 for the raw-file mapping). `RAM Mirror Addr` is `unknown` wherever the corpus only exposes a ROM literal-pool symbol — the symbol is given instead of inventing an address. Writers/Readers use function addresses; "untraced writer" means the write path demonstrably exists (the bytes were written by *something* before frame 1492) but its code is not in the corpus.

| Offset (hex) | Size | Type / Endianness | RAM Mirror Addr | Writers / Callers | Readers | Observed Values in .sav | Confidence | How Mapped & Updated |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `0x000` (Slot A w0) | 2 | `u16_le` | unknown | untraced writer | none traced | `3` | HYPOTHESIS | Logical word 0 after per-block reversal (raw bytes at `0x007..0x006` = `03 00`). No code reference; value duplicated at `0x00C` (see below) suggests a paired/duplicated setting, semantics unknown. Never updated by any traced function. |
| `0x002` (Slot A w1) | 2 | `u16_le` | unknown | untraced writer | none traced | `0` | UNKNOWN | Written (non-erased block) but always-zero in this near-initial sample; could be an unused/reserved word. |
| `0x004` (Slot A w2) | 2 | `u16_le` | unknown | untraced writer | none traced | `0` | UNKNOWN | As above. |
| `0x006` (Slot A w3) | 2 | `u16_le` | unknown | untraced writer | none traced | `0` | UNKNOWN | As above. |
| `0x008` (Slot A w4) | 2 | `u16_le` | unknown | untraced writer | none traced | `0` | UNKNOWN | As above. |
| `0x00A` (Slot A w5) | 2 | `u16_le` | unknown | untraced writer | none traced | `0` | UNKNOWN | As above. |
| `0x00C` (Slot A w6) | 2 | `u16_le` | unknown | untraced writer | none traced | `3` | HYPOTHESIS | Equals word 0 (`3`). Duplication is the only redundancy observed anywhere in the image; could be a validity copy, a second field that happens to share the initial value, or coincidence on a near-initial save. No code decides between these. |
| `0x00E` (Slot A w7) | 2 | `u16_le` / erased | unknown | nobody (erased) | none traced | `0xFFFF` | UNKNOWN | Still at EEPROM erased state — i.e. the Slot A structure actually written is ≤14 bytes, or this word is an unwritten sentinel/reserved tail of block 1. |
| `0x010–0x0FF` | 240 | bytes (erased) | — | nobody | `FUN_0816ab08` would read blocks 0–15 only if called with page 0 (never traced) | all `0xFF` | CONFIRMED_VERIFIED (as erased) | Non-blank scan + hexdump; no traced access. |
| `0x100` (Slot B w0) | 2 | `u16_le` (low byte used) | unknown (`puRam08156660[0]` via literal `0x08156660`) | untraced writer; defaulted by `FUN_08156508` on bad checksum | `FUN_08156508` | `1` (low byte `1`) | CONFIRMED_VERIFIED | Success path copies `*(byte*)(buf+0x00)` to array A[0]; failure default is also `1`, so this entry is `1` under both paths on this sample. First of a 6-entry byte array — hypothesis: per-level/per-character progress flags (game structure unknown from corpus). |
| `0x102` (Slot B w1) | 2 | `u16_le` (low byte used) | unknown (`puRam08156660[1]`) | untraced writer; `FUN_08156508` defaults | `FUN_08156508` | `0` | CONFIRMED_VERIFIED | Array A[1] ← `*(byte*)(buf+0x02)`; default `0`. |
| `0x104` (Slot B w2) | 2 | `u16_le` (low byte used) | unknown (`puRam08156660[2]`) | untraced writer; `FUN_08156508` defaults | `FUN_08156508` | `0` | CONFIRMED_VERIFIED | Array A[2] ← `*(byte*)(buf+0x04)`; default `0`. |
| `0x106` (Slot B w3) | 2 | `u16_le` (low byte used) | unknown (`puRam08156660[3]`) | untraced writer; `FUN_08156508` defaults | `FUN_08156508` | `0` | CONFIRMED_VERIFIED | Array A[3] ← `*(byte*)(buf+0x06)`; default `0`. |
| `0x108` (Slot B w4) | 2 | `u16_le` (low byte used) | unknown (`puRam08156660[4]`) | untraced writer; `FUN_08156508` defaults | `FUN_08156508` | `0` | CONFIRMED_VERIFIED | Array A[4] ← `*(byte*)(buf+0x08)`; default `0`. |
| `0x10A` (Slot B w5) | 2 | `u16_le` (low byte used) | unknown (`puRam08156660[5]`) | untraced writer; `FUN_08156508` defaults | `FUN_08156508` | `0` | CONFIRMED_VERIFIED | Array A[5] ← `*(byte*)(buf+0x0A)`; default `0`. High byte of every word 0–10 is `0` in the sample and is ignored by the reader — fields are byte-valued, stored word-wide. |
| `0x10C` (Slot B w6) | 2 | `u16_le` (low byte used) | unknown (`*puRam08156670`, literal `0x08156670`) | untraced writer; `FUN_08156508` defaults | `FUN_08156508` | `2` | CONFIRMED_VERIFIED | Single RAM byte ← `*(byte*)(buf+0x0C)`; failure default also `2`. Hypothesis: an enumerated setting (e.g. language/sound option) whose default and initial value coincide — indistinguishable on this sample. |
| `0x10E` (Slot B w7) | 2 | `u16_le` (low byte used) | unknown (`*puRam08156668`, literal `0x08156668`) | untraced writer; `FUN_08156508` defaults | `FUN_08156508` | `2` | CONFIRMED_VERIFIED | Single RAM byte ← `*(byte*)(buf+0x0E)` (held in `uVar2`, stored last); failure default also `2`. As above, semantics unknown. |
| `0x110` (Slot B w8) | 2 | `u16_le` (low byte used) | unknown (`*puRam08156674`, literal `0x08156674`) | untraced writer; `FUN_08156508` (failure path also writes `0` here via `puVar9`) | `FUN_08156508` | `0` | CONFIRMED_VERIFIED | Single RAM byte ← `*(byte*)(buf+0x10)`. Value `0` equals the failure default too, but the checksum passes, so this is the stored value, not a fallback artefact. Its low byte sits at raw `0x117` (block `0x110–0x117` reversed; raw block bytes `00 0D 00 00 00 01 00 00`). |
| `0x112` (Slot B w9) | 2 | `u16_le` (low byte used) | unknown (`puRam0815666c[0]`, literal `0x0815666c`) | untraced writer; `FUN_08156508` defaults | `FUN_08156508` | `1` | CONFIRMED_VERIFIED | Pair element 0 ← `*(byte*)(buf+0x12)`. **Key discriminator:** failure default is `0`, sample has `1` — proving the sample took the success path and this field was genuinely written as `1`. Hypothesis: a boolean/counter (e.g. "game started / first level unlocked"). |
| `0x114` (Slot B w10) | 2 | `u16_le` (low byte used) | unknown (`puRam0815666c[1]`) | untraced writer; `FUN_08156508` defaults | `FUN_08156508` | `0` | CONFIRMED_VERIFIED | Pair element 1 ← `*(byte*)(buf+0x14)`; default `0`. |
| `0x116` (Slot B w11) | 2 | `u16_le` checksum | unknown (buffer `iRam0815665c + 0x16`) | untraced writer (presumed — recomputes seed-7 sum); verified only as reader-side compare in `FUN_08156508` | `FUN_08156508` | `0x000D` (13) | CONFIRMED_VERIFIED | Seed-7 additive sum over words 0–10; computed = stored = `0x000D` (Section 4.3). Stored writer-side recomputation is inferred — no traced code stores it. |
| `0x118–0x17F` | 104 | bytes (erased, but read) | RAM load buffer tail (`iRam0815665c + 0x18 …`) | nobody | `FUN_0816ab08` via `FUN_08156508` (blocks 35–47 of the 128-byte read) | all `0xFF` | CONFIRMED_STATIC | Read into RAM on every load but never inspected by any traced function — reserved expansion space inside Slot B's allocation, or the structure is only the first 24 bytes of a larger one whose tail fields are consumed by untraced code. |
| `0x180–0x1FF` | 128 | bytes (erased) | — | nobody | none traced | all `0xFF` | CONFIRMED_VERIFIED (as erased) | Blocks 48–63; no traced or observed use. |

**RAM-side-only field (no EEPROM offset):** the second 6-byte array at literal `puRam08156664` is written *only* by `FUN_08156508`'s failure path (`[1,0,0,0,0,0]`). No traced code loads it from EEPROM. It is either loaded by an untraced reader (possibly from Slot A, blocks 0–1 — Slot A's two non-zero words are both `3`, which does not match a `[1,0,…]` pattern, so this is speculative) or it is a companion array defaulted alongside array A. Recorded here so the failure-path behaviour is not lost; confidence `UNKNOWN`.

---

## 6. Save Fuzzing & Counterfactual Verification Plan

Reload method for every test: place the mutated `sav-00-f1492.sav` alongside the emulator, restore `sav-00-pre.ss` (frame 1458, pre-save) or cold-boot, advance past frame 1492, and observe (a) title/continue UI, (b) level/character select state, (c) the RAM fields if a debugger is attached (watch the targets of literals `0x08156660/64/68/6C/70/74` — resolve the pointer values from ROM at runtime, since they are not in the corpus), and (d) whether the game rewrites the `.sav` (which would reveal the untraced writer and let it be traced). **All offsets below are raw file offsets** (what an editor must change); checksum repair is specified in logical terms with the exact raw bytes to write.

**Checksum repair procedure (needed by tests F2–F5):** reverse each 8-byte block of the mutated file to get the logical image; compute `acc = (7 + sum(words 0..10)) & 0xFFFF` at logical `0x100`; store `acc` as LE at logical `0x116`; reverse each 8-byte block back. Reference implementation:

```python
import struct
d = bytearray(open('sav-00-f1492.sav','rb').read())
L = bytearray(b''.join(bytes(d[i:i+8][::-1]) for i in range(0,512,8)))
# ... mutate L at logical offsets ...
acc = 7
for i in range(11): acc = (acc + struct.unpack_from('<H', L, 0x100+i*2)[0]) & 0xffff
struct.pack_into('<H', L, 0x116, acc)
out = b''.join(bytes(L[i:i+8][::-1]) for i in range(0,512,8))
open('sav-00-f1492.sav','wb').write(out)
```

| ID | Target (raw offset) | Mutation | Checksum repair | Predicted observable effect | What it proves / refutes |
|---|---|---|---|---|---|
| F1 | Raw `0x111` (holds logical checksum low byte `0x0D`; second byte raw `0x110 = 0x00`) | `0x0D → 0x0E`, no repair | No | `FUN_08156508` must take the failure path: array A = `[1,0,0,0,0,0]`, second array = `[1,0,0,0,0,0]`, bytes `08156668/70 = 2,2`, `08156674 = 0`, pair `0815666c = [0,0]`. In-game: w9-field drops `1→0` and w8 stays `0`; if a "continue/unlocked" indicator disappears or a new-game state appears, w9 (logical `0x112`) is that flag. If nothing changes, w9 is inert at title time. | Validates the checksum + default path end-to-end; identifies w9's UI effect. |
| F2 | Logical w9 (`0x112`): raw bytes are in block `0x110–0x117` reversed — set logical byte `0x112` to `0x00` (raw: byte at raw `0x115` currently `0x01` → `0x00`) | `1 → 0`, **with** checksum repair (new sum: `7+6-1 = 12 = 0x000C`; repaired logical checksum word `0x000C`, i.e. raw `0x110–0x111` becomes `00 0C`) | Yes | If the F1-observed indicator also disappears here, w9 alone controls it (F1's effect was via w9, not via the other defaults). If the indicator survives, w9 is not its source. | Isolates w9 semantics while keeping the success path. |
| F3 | Logical array A: set w1..w5 low bytes (logical `0x102,0x104,0x106,0x108,0x10A`) to `1` one at a time (raw: within blocks `0x100–0x107` and `0x108–0x10F`, reversed positions), repair checksum each time (`acc` increases by 1 per flag set) | `0 → 1` per entry | Yes | Each entry that lights up a level/character/icon on a select screen identifies one array element's referent, in order. Entries with no visible effect are counters/flags not shown at title — retest after entering gameplay from `gameplay.ss`. | Maps the 6-entry progress array element-by-element. |
| F4 | Logical w6 (`0x10C`) and w7 (`0x10E`) separately (raw: block `0x108–0x10F` reversed bytes): cycle `2 → 0, 1, 3, 4, 5, 6, 7, 8` | enumerated sweep | Yes (recompute; e.g. `2→0` gives `acc = 0x000B`) | If either controls language (title text switches among En/Fr/De/Es/It/Nl/Sv/Da), music, or sound toggles in an options screen, the sweep reveals the enum range and default (`2`). A crash/reset on out-of-range values would show the value is used as an unchecked table index — a robustness finding to report, not to fix here. | Identifies the two `=2` setting bytes. |
| F5 | Logical w8 (`0x110`, low byte at raw `0x117` — currently `0x00`) and w10 (`0x114`, low byte at raw `0x113`): set to `1`, then to plausible maxima (`9`, `99`, `255`) | `0 → 1/max` | Yes | Any change in displayed counts (lives, collectibles, score, completion %) identifies a counter field; w8's failure-default is also `0`, so only a non-zero success-path value is informative. | Distinguishes counter vs. flag for w8/w10. |
| F6 | Raw `0x006–0x007` (Slot A w0, currently `03 00` in reversed order: raw `0x007 = 0x03`) and raw `0x003` area for w6 (logical `0x00C`, `3`): change each `3` independently, then both together (`3 → 0, 1, 2, 4`) | `3 → n` | **No known repair exists** (no Slot A checksum known) — if the game rejects/defaults Slot A on load, that itself reveals a hidden validity check in untraced code; trace it | Watch language/options/title behaviour at boot and whether Slot A is rewritten to `3` (self-healing ⇒ the untraced writer formats it at boot). Changing w0 and w6 separately tests the duplication hypothesis: if only one drives behaviour, it is the master and the other is a copy/validity twin. | Probes Slot A's purpose and its unknown validity rule. |
| F7 | Whole Slot B: fill raw `0x100–0x117` with `0xFF` (erase blocks 32–34); separately erase all 512 bytes | Erasure | No | Erased words sum to `7 + 11×0xFFFF mod 65536 = 0xFFFC ≠ 0xFFFF` stored ⇒ failure path ⇒ defaults (as F1). Full erasure additionally tests Slot A absence. If the game then writes a fresh `.sav`, capture it: a diff against this sample shows exactly what the untraced writer emits at first boot (field-for-field initial values, and whether Slot A is written in the same pass). | Forces and observes the writer — the highest-value experiment, since the writer is the main open unknown. |
| F8 | Logical checksum seed sensitivity: set w0 low byte `1 → 2` (raw `0x107`: `0x01 → 0x02`) **without** repair (stored stays `0x000D`, computed becomes `0x000E`) | off-by-one sum error | No | Must trigger defaults (as F1). If the game instead accepts the save, the checksum model is wrong (e.g. high bytes participate, or comparison is masked) and Section 4 must be revised — a deliberate falsification test of this report's central claim. | Counterfactual guard on the verified algorithm. |
| F9 | Blocks 35–47 (raw `0x118–0x17F`): write incrementing bytes `0x00..0x67`, with Slot B checksum repaired (it does not cover this range — repair is a no-op control) | Reserved-area fill | No (uncovered — predict no effect) | Predicted: no behaviour change (loader reads but never inspects them). Any change refutes the "reserved/uninspected" reading and means untraced code consumes the buffer tail. | Bounds the true structure size. |
| F10 | Byte-order falsification: write a known-good logical image **without** per-block reversal (i.e. save the logical bytes raw) | Transform removal | No (image is intentionally "wrong-order") | Predicted: checksum fails (computed `0x1307`-style mismatch per Section 4.3 counter-test) ⇒ defaults. If the game reads it fine, the reversal model is an emulator-dump artefact that the repair tooling, not the console image, must apply — either way the result pins down where the transform belongs. | Guards the report's central byte-order claim. |

**Negative controls for every test:** (i) restore the original file (SHA-256 `0bd95f94…`) and confirm the baseline behaviour returns; (ii) mutate one `0xFF` byte in blocks 48–63 (raw `0x180`) — predicted zero effect; if it has an effect, this report's geometry is incomplete and the new behaviour must be mapped before any conclusion is trusted.

---

## Appendix A — Corpus inventory and negative searches (audit trail)

- Functions inspected: all 65 in `ghidra/decompiled.c`; callers/callees cross-checked against `ghidra/callgraph.json` (65 nodes, identical address set). Discrepancy noted and handled in Section 3.5: helpers called as `func_0x…` in C text appear as isolated nodes in the graph.
- Negative grep results over `decompiled.c`: `0x0D000000` ×0, `0x0E000000` ×0, `0x5555` ×0, `0x2AAA` ×0, `0x04000204` (WAITCNT) ×0, string literals ×0. DMA3 registers (`0x040000D4/D8/DC`) ×3 functions only, all analysed in Section 3.1.
- Save sample: 512 bytes, 38 non-`0xFF` bytes, active ranges exactly `0x000–0x00F` and `0x100–0x117` (matches `saves/hexdump_and_diffs.txt`).
- States: `sav-00-pre.ss` frame 1458 (`57f1e85d…`) → `sav-00-post.ss`/`gameplay.ss` frame 1492 (`3604704c…`, identical) → `final.ss` frame 1620 (`2de055aa…`); packet probe `save_preserved: true`.

## Appendix B — Open questions (carried into `save-format.json`)

1. Where is the EEPROM writer / serial driver (`0x0D000000` + DMA3), and what triggers it? (Prime suspect: untraced code after frame 1620, and `func_0x0816ab68` at 0x0816ab68 for the format-on-error path.)
2. What reads/writes Slot A (blocks 0–1, logical `0x000`, words `[3,0,0,0,0,0,3,0xFFFF]`), and what is its validity rule, if any?
3. What are the gameplay semantics and valid ranges of Slot B words 0–10 (6-byte array A + bytes 2/2/0/1/0)?
4. What loads the second 6-byte RAM array (`puRam08156664`), which `FUN_08156508` only ever defaults?
5. What are the actual RAM addresses behind the `0x0815665c–0x08156674` literal-pool symbols (requires one runtime pointer read or the ROM binary)?
6. Is Slot B's structure really only 24 bytes, or do untraced consumers use the 104 erased tail bytes of its 128-byte allocation?
7. Which in-game events mutate the RAM save fields before a flush (level completion, options change, game over)? None were traced.

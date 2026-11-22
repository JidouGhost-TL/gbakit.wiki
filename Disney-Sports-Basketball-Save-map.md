> **[← Back to Disney Sports - Basketball](Disney-Sports-Basketball)** · **[Save Data Index](Save-Data)** · Release Key: `A2AE-r0-2257e2afd309b29a` · Confidence: `MEDIUM`

# GBA Save Format Report — Disney Sports - Basketball (USA) (`A2AE-r0-2257e2afd309b29a`)

Clean-room analysis. Sources used, and only these: [PACKET.md](PACKET.md), `saves/*.sav`, `saves/hexdump_and_diffs.txt`, `states/*.identity.json`, [save-related functions](ghidra/save_related_functions.c), [decompiled.c](ghidra/decompiled.c), and [callgraph.json](ghidra/callgraph.json), plus standard GBA hardware addresses given in the packet. No third-party game-specific source was used.

**Offset convention (read this first).** The emulator `.sav` file stores each 8-byte EEPROM block in serial order. The one proven reader, `FUN_080fc3b8`, reassembles each block into RAM in reverse u16 order, so the **logical RAM image** is the `.sav` file with every 8-byte block byte-reversed (`rev8`). All offsets in this report and in `save-format.json` are **logical (RAM-image) offsets** unless marked “raw”. For a single byte, `raw_offset = (logical & ~7) + (7 - (logical & 7))`. The magic (§4) only reads correctly in logical order, which is the proof that this convention is the game's own view.

## 1. Executive Summary & Overall Confidence

**Overall confidence: MEDIUM.**

Proven (code + `.sav` bytes agree, i.e. `CONFIRMED_VERIFIED`):

- Media is EEPROM, 512 bytes total in the file (EEPROM 4Kbit per [PACKET.md](PACKET.md): “EEPROM 4K”, SDK tag `EEPROM_V122@1425880`). Both `.sav` files are exactly 512 bytes: `sav-00-f1501.sav` sha256 `86912120bffd5f8662873792d13ac185a43915e413f0fd4717c2757e523cb427`, `sav-01-f1525.sav` sha256 `84cd7487b88dbadae7461c3fab2281c15845cf2a1d42f212eda0af3b737a38ba` (full hashes recomputed with Python `hashlib`; the packet/hexdump file only lists truncated prefixes).
- The only save-bus I/O in the traced corpus is an EEPROM **read** of one 8-byte block at a time via DMA3 to the EEPROM window `0x0D000000`: `FUN_080fc3b8` (`0x080fc3b8`) → `FUN_080fc338` (`0x080fc338`). See §3.
- Magic at logical `0x00`: `DISNEY SOCCER   ` (16 bytes, trailing 3 spaces), in both files, after `rev8`. Raw file bytes are `53 20 59 45 4e 53 49 44 20 20 20 52 45 43 43 4f` (`S YENSID   RECCO`). It literally says **SOCCER**, not Basketball — that is what the bytes contain; the shared `comm-009` engine explanation is a hypothesis, not a fact.
- Layout skeleton (byte-proven, semantics mostly not): header `0x00–0x17` (24 B), five 32-byte records `0x18–0xB7`, three 108-byte records `0xB8–0x1FB`, trailer `0x1FC–0x1FF`. Records 0–3 of the 32-byte group are byte-identical; record 4 diverges in exactly 6 bytes. The second and third 108-byte records are byte-identical in `sav-01`. See §5.
- The two snapshots are byte-identical for `0x00–0x14F`. Between frame 1501 and 1525 the region `0x150–0x1FF` changed from erased `0xFF` to written (mostly `0x00`, sparse flags). This proves writes are lazy/sequential at 8-byte-block granularity and that no whole-512-byte checksum with an unchanged stored value can cover the tail (see §4).

Not proven (stated plainly, not papered over):

- **No writer, serializer, or checksum routine is present in the traced corpus.** `FUN_080fc3b8` has **zero callers** in [callgraph.json](ghidra/callgraph.json) and no textual caller in [decompiled.c](ghidra/decompiled.c). The EEPROM write routine most likely sits in the untraced address gap `0x080fc46C–0x080fc5DC`, immediately after the reader. The game's save manager, its RAM mirror base (`0x02xxxxxx`/`0x03xxxxxx`), and every field's semantic meaning are therefore **unknown**, and this report does not invent them.
- **No checksum was verified.** The candidate stored u16 at logical `0x10` (`0xC78F`) was not reproduced by any standard algorithm over any plausible range in either byte order (full negative results in §4). Integrity may be magic-only, custom, or the u16 may not be a checksum at all.
- Two of the three “MMIO seeds” in [save-related functions](ghidra/save_related_functions.c) are false positives (`0x0807c9e8` gameplay, `0x080fc8a4` modulo helper). Treating them as save code would be wrong; §3 closes them explicitly.

## 2. Physical Media, Slot Geometry & Redundancy

| Property | Value | Evidence |
|---|---|---|
| Media kind | EEPROM (serial, via DMA3 at `0x0D000000`) | `FUN_080fc3b8` sends/receives at literal `0xd000000`; packet SDK tag `EEPROM_V122` |
| Total size | 512 bytes = 64 blocks × 8 bytes | Both `.sav` files are 512 B; reader transfers exactly 8 bytes per call |
| Packet media label | `EEPROM 4K` (= 4 Kbit = 512 B) | [PACKET.md](PACKET.md) §1 |
| SDK tag | `EEPROM_V122@1425880` | [PACKET.md](PACKET.md) §1 (offset as given; not re-derived) |
| Erased / unwritten byte | `0xFF` | `sav-00` logical `0x150–0x1FF` is `0xFF` throughout, including trailer |
| Written-empty byte | `0x00` | `sav-01` region `0x150–0x1FF` is mostly `0x00` with sparse flag bytes |
| Active span, `sav-00` (f1501) | logical `0x000–0x14F` written; `0x150–0x1FF` erased `0xFF` | Byte inspection; matches pre-computed ranges in `saves/hexdump_and_diffs.txt` (raw `0x0000–0x0150`) |
| Active span, `sav-01` (f1525) | full `0x000–0x1FF` written | Byte inspection |
| Slots / copies | **1** — a single 512-byte image | No duplicated header/magic anywhere else in the image; the only magic occurrence is at `0x00` |
| Mirroring / redundancy | None at slot level | The repeated structures inside (§5) are template records, not backup copies: the five 32 B records share a header-less layout, and 108 B records 1–2 being identical is default-template duplication (record 0 differs in its first 6 bytes, which a backup copy would not) |
| Generation / sequence counter | **None found** | Header bytes `0x10–0x17` are identical in both snapshots; no byte or word anywhere in `0x00–0x14F` increments between snapshots (the region is byte-identical) |
| Selection rule | Not applicable (single copy); loader acceptance of a partially-written image is proven by `sav-00` being the live save at frame 1501 with its tail still `0xFF` | State pairing in [PACKET.md](PACKET.md) §2: `sav-00-post.ss`/`gameplay.ss` (f1501) share state sha `2f122e07…`, `sav-01-pre.ss` is the same f1501 state, `sav-01-post.ss`/`final.ss` (f1525) share `758d2c32…` |

Internal geometry (all logical offsets; sizes sum to 512 = 24 + 5×32 + 3×108 + 4):

- Header: `0x00–0x17` — magic (16 B) + one header block (`0x10–0x17`).
- Five 32-byte records: `0x18`, `0x38`, `0x58`, `0x78`, `0x98` (the last ends at `0xB8`).
- Three 108-byte records: `0xB8`, `0x124`, `0x190` (the last ends at `0x1FC`). The 108-byte period is proven by the dense pattern at `0x124` and `0x190` (Δ = `0x6C`) and by sparse flag bytes recurring at internal offsets `+0x2A`, `+0x3C`, `+0x5C` in all three records.
- Trailer: `0x1FC–0x1FF`, logical `00 00 00 80` in `sav-01`, erased in `sav-00`.

Block addressing: the reader takes its address-bit count from the EEPROM type struct (`*(byte *)(type + 8)`) and its block-count limit from `*(ushort *)(type + 4)`; both `_DAT_` values are unresolved placeholders in the decompilation, so “6-bit block address for 64 blocks” is **inferred from the 512-byte media**, not read from code. That inference is labelled `HYPOTHESIS` wherever it matters.

## 3. Save Writer, Reader & Caller-Chain Architecture

### 3.1 Low-level hardware I/O driver (proven)

**`FUN_080fc338` (`0x080fc338`) — generic DMA3 transfer.** Role: `read`/`write` engine for the EEPROM serial stream (it is direction-agnostic).

- Saves a control register (`*_DAT_080fc398`), clears it, programs DMA3 source (`*_DAT_080fc3a8 = param_1`) and destination (`*_DAT_080fc3ac = param_2`), then writes the DMA3 control register (`*_DAT_080fc3b0 = (param_3 & 0xffff) | 0x80000000`, i.e. count in low 16 bits + enable bit 31) and spins while the busy bit (`0x8000` in the upper halfword) is set, then restores the saved register. The `_DAT_080fc3xx` placeholders are the DMA3 register block (`0x040000D4` family per the packet's hardware facts); Ghidra did not resolve them to literal addresses, so the register identification is by pattern (source/destination/control-with-enable + busy poll), which is unambiguous.
- Callers (from [callgraph.json](ghidra/callgraph.json)): **`0x080fc3b8` only.** Callees: none.

**`FUN_080fc3b8` (`0x080fc3b8`) — EEPROM read, one 8-byte block.** Role: `read`. This is the sole proven save-bus function in the corpus.

- `param_1` = EEPROM block address, masked to 16 bits and bounds-checked: `if (param_1 < *(ushort *)(*_DAT_080fc3d0 + 4))`. On failure it returns the sentinel `uRam080fc3d4` without touching hardware.
- It unpacks the address into a serial bit buffer: it writes the address bits (count = `*(byte *)(*_DAT_080fc464 + 8)`) into a stack array of u16s (one bit per u16, LSB-first extraction of `param_1`), preceded by two `1` bits (the EEPROM read command/start bits), then calls `FUN_080fc338(auStack_98, 0xd000000, addr_bits + 3)` — DMA **to** the EEPROM window `0x0D000000`.
- It then calls `FUN_080fc338(0xd000000, auStack_98, 0x44)` — DMA **from** `0x0D000000`, `0x44` = 68 halfwords (64 data bits + framing), and reassembles the data MSB-first: four times it folds 16 successive `& 1` bits into a u16 (`uVar4 = uVar4 << 1 | *puVar5 & 1`) and stores the u16s to `param_2 + 6, +4, +2, +0` (descending). That descending store is exactly why the logical RAM image is the `.sav` file with each 8-byte block reversed, and why the magic reads `DISNEY SOCCER` in RAM order. This is the decompiled-C proof linking code to `.sav` bytes; no other function in the corpus contains the `0x0D000000` literal (verified by search: the only two `0xd000000` occurrences in [decompiled.c](ghidra/decompiled.c) are these two calls).
- Callers: **none.** [callgraph.json](ghidra/callgraph.json) records `"0x080fc3b8": {"callers": [], "callees": ["0x080fc338"]}`, [save-related functions](ghidra/save_related_functions.c) likewise lists “callers: none”, and a text search of [decompiled.c](ghidra/decompiled.c) finds no `func_0x080fc3b8` reference. **How the caller was mapped:** there is none to map — the mapping is negative and was verified three ways (callgraph, seed file, text search). The caller must invoke the reader indirectly (function pointer / SDK dispatch table) or live outside the 591 traced functions. Consequently the RAM destination (`param_2`) — i.e. the in-RAM save struct base in EWRAM/IWRAM — **cannot be named from this corpus**, and no `0x02xxxxxx`/`0x03xxxxxx` mirror address is claimed anywhere in §5 or in `save-format.json` (`ram_addr: null` throughout).

### 3.2 EEPROM type/identify helpers (static-only)

**`FUN_080fc1cc` (`0x080fc1cc`)** and **`FUN_080fc234` (`0x080fc234`)** sit in the same `0x080fc1xx–0x080fc2xx` SDK library cluster as the reader. `FUN_080fc1cc` selects between EEPROM type-table entries for `param_1 == 4` and `param_1 == 0x40` and returns 1 otherwise; `FUN_080fc234` stores a type byte and table pointer for `param_1 <= 3` and returns `param_1 > 3`. These match the shape of Nintendo `EEPROM_V122` identify/set-type routines and support the media identification, but every `_DAT_` operand is unresolved, both have **no traced callers**, and neither touches `.sav` bytes observably. Confidence: `CONFIRMED_STATIC` for “EEPROM SDK cluster exists”, `UNKNOWN` for any size mapping. Callees/callers per callgraph: none/none for both.

### 3.3 The missing writer / serializer / checksum (negative result, with the gap named)

There is **no EEPROM write function, no erase function, no serializer, and no checksum function** in [decompiled.c](ghidra/decompiled.c) or [save-related functions](ghidra/save_related_functions.c):

- Function-address gaps were computed from all 591 `// 080xxxxx mode` headers. In the EEPROM cluster the only large gap is **`0x080fc3b8 → 0x080fc5dc` (0x224 bytes)**. A standard `EEPROM_V122` write routine (serial command + data + busy-wait, symmetric to the reader) fits that gap exactly and would start near `0x080fc46C`, right where the reader's code ends. This is a **hypothesis about location**, stated as such; the bytes are not in the corpus, so no writer behaviour (write granularity beyond the observed 8-byte blocks, verify-after-write, busy polling) is claimed.
- No function in the corpus loops over a save-sized buffer computing a sum/XOR/CRC that could be tied to the `.sav` image, and §4 shows no stored value matches any standard algorithm anyway. Any checksum routine, if one exists, is in the same untraced caller/gap.
- There is no SRAM byte-copy loop and no Flash `0x5555`/`0x2AAA` command sequence in the corpus (the only `5555` matches in [decompiled.c](ghidra/decompiled.c) are the arithmetic constant `-0x55555555` in division code at lines 1116–1145). The packet's SRAM/Flash alternatives are therefore excluded, not merely unchosen.

### 3.4 False-positive seeds — closed, with their real caller sets

Per the packet, [save-related functions](ghidra/save_related_functions.c) seeds 3 MMIO candidates. Two do not survive inspection:

- **`FUN_0807c9e8` (`0x0807c9e8`)** — gameplay/entity update, not save I/O. It decrements a timer field (`param_1[0x17]`), calls the RNG-like helpers `FUN_08045e48`/`FUN_08045e80`/`FUN_08045ec4` and the jumptable stub `FUN_08000110`, and writes gameplay fields (`param_1[4]`, `param_1[0x21]`, `param_1[0x22]`). No `0x0D000000`, no DMA3 pattern, no EEPROM framing. Its callees per callgraph are `0x08000110, 0x08045e48, 0x08045e80, 0x08045e9c, 0x08045ec4`; callers: none. The helpers `FUN_08045e48`/`FUN_08045e80`/`FUN_08045ec4` (table-indexed value fetch and `FUN_08007b0c`-based random-range, at `0x08045e48`/`0x08045e80`/`0x08045ec4` in [decompiled.c](ghidra/decompiled.c)) are gameplay utilities that happen to be 2-hop neighbours of the seed; they do not mutate any save struct — they mutate the entity struct pointed to by `param_1`, whose fields (timers, flags at `+0x84`/`+0x88`/`+0x8C`) have no counterpart in the `.sav` layout. **No caller of `FUN_0807c9e8` mutates the in-RAM save struct, because this chain never reaches the save struct.** Listing its 2-hop neighbourhood as “save callers” would be an error; the honest caller set for save purposes is empty.
- **`FUN_080fc8a4` (`0x080fc8a4`)** — unsigned modulo runtime helper (shift/subtract long division, calls `func_0x080fc6ac` on divide-by-zero). No I/O at all. Callers: none.

### 3.5 Caller chains (complete, as traced)

| Entry | Chain | Trigger context | RAM fields updated | How mapped |
|---|---|---|---|---|
| `0x080fc3b8` | `0x080fc3b8 → 0x080fc338` | Read one 8-byte EEPROM block (serial cmd out, 64-bit data in, DMA3 both ways) | The 8 bytes at the caller's `param_2` buffer (address unknown — caller untraced) | Literal `0xd000000` (only occurrence in corpus) + DMA3 control pattern + callgraph edge `0x080fc3b8→0x080fc338` (the only save-bus edge) + `rev8` magic reconstruction matching the descending-u16 store |
| `0x080fc1cc` | `0x080fc1cc` (leaf) | Candidate EEPROM type/size select at init (static-only) | Type-table globals via unresolved `_DAT_` | Address cluster + SDK shape; no `.sav` proof, no callers |
| `0x080fc234` | `0x080fc234` (leaf) | Candidate EEPROM identify at init (static-only) | Type byte + table pointer via unresolved `_DAT_` | Same as above |
| *(writer)* | **not in corpus** | Presumed serial write in gap `0x080fc46C–0x080fc5DC` | Presumed whole-image flush in 8-byte blocks (observed in `.sav`, not in code) | Address-gap analysis over all 591 function headers; `.sav` write pattern (block-granular, lazy) is byte evidence, not code evidence |

Every “ALL callers” requirement is therefore answered with the actual, verified caller sets — which for the save path are: `FUN_080fc338 ← {0x080fc3b8}`, and `FUN_080fc3b8 ← {}` (indirect/untraced). Any longer chain would be fabrication.

## 4. Magic Signatures & Checksum / Integrity Algorithm

### 4.1 Magic (verified in code and in `.sav`)

| Item | Value |
|---|---|
| Logical offset | `0x00`, size 16 |
| Logical (RAM) bytes | `44 49 53 4e 45 59 20 53 4f 43 43 45 52 20 20 20` = ASCII `DISNEY SOCCER   ` (3 trailing spaces) |
| Raw `.sav` bytes | `53 20 59 45 4e 53 49 44 20 20 20 52 45 43 43 4f` = `S YENSID   RECCO` |
| Verified in `.sav` | Yes — both files, byte-identical |
| Verified in code | Yes, indirectly but tightly: `FUN_080fc3b8` (`0x080fc3b8`) is the only EEPROM reader, and its descending-u16 reassembly (`param_2+6,+4,+2,+0`, MSB-first bit folding) is exactly the transform that turns the raw file bytes into the readable string. A reader that scrambled the order differently would not produce ASCII here. The comparing consumer (save manager) is untraced, so “the game string-compares this on load” is `HYPOTHESIS`; “these bytes in this order are the on-media signature” is `CONFIRMED_VERIFIED`. |

There is no second magic anywhere in the image (the dense pattern at logical `0x124`/`0x190` is not ASCII in either byte order and is treated as data, §5).

### 4.2 Checksum — exhaustive negative verification (no formula proven)

Candidate stored field: logical `0x10–0x11`, bytes `8f c7` (u16 LE `0xC78F`, BE `0x8FC7`), identical in both files. It is the only non-trivial, non-record word in the header block (`0x12–0x14` are `3f 3f 3f`; `0x15–0x17` are zero).

Method (Python, run in this workspace; script logic: `rev8` reconstruction, then for every 8-byte-aligned `(start, end)` with `start ∈ [0, 0x160)`, `end ∈ (start, 0x208]`, in **both** raw and `rev8` domains, on **both** files, compute sum8, sum16 (byte sum), sum16/sum32 LE-word sums, their complements/negations, xor8, xor16 LE, CRC-16 Modbus/CCITT-false/XMODEM/Kermit, CRC-32 and its complement, Adler-32, and position-weighted sums; compare against every stored u16/u32 outside the covered range): **2827 raw hits, all spurious** (small values like `0x10`/`0x3f` occurring inside record data). Filtering to plausible integrity fields — stored at header `0x10–0x17` or trailer `0x120–0x12F`, covered length ≥ `0x80`, computed value > `0xFF` — leaves **zero** credible matches. A targeted search for exactly `0xC78F`/`0x8FC7`/`0x3870`/`0x7038` also found only contrived sub-ranges (e.g. Adler-low over raw `0x4C–0x1C0`), which is the signature of chance, not of a checksum.

Representative computed-vs-stored output (the verification the packet asks for; `stored = 0xc78f` in both files):

```
saves/sav-00-f1501.sav  len 512  sha256 86912120bffd5f8662873792d13ac185a43915e413f0fd4717c2757e523cb427
 raw[0:16]  b'S YENSID   RECCO'   rev8[0:16] b'DISNEY SOCCER   '
 header rev8[0x10:0x18] 8f c7 3f 3f 3f 00 00 00   stored_u16le@0x10 = 0xc78f
  range 0x00-0x150: sum16=0x351d  crc16modbus=0x58a3  crc32=0x6346cf4e   (all != 0xc78f)
  range 0x18-0x0b8: sum16=0x29bd  crc16modbus=0xde91  crc32=0xddd9b236   (all != 0xc78f)
saves/sav-01-f1525.sav  len 512  sha256 84cd7487b88dbadae7461c3fab2281c15845cf2a1d42f212eda0af3b737a38ba
 header rev8[0x10:0x18] 8f c7 3f 3f 3f 00 00 00   stored_u16le@0x10 = 0xc78f
  range 0x00-0x200: sum16=0x3a46  crc16modbus=0x7818  crc32=0x8cc4934d   (all != 0xc78f)
  range 0x10-0x200: sum16=0x363b  crc16modbus=0x28dc  crc32=0x23e9d1e3   (all != 0xc78f)
sav00 vs sav01 identical 0x00-0x14f: True
```

Two structural facts bound what the truth can be:

1. Both files share the same candidate stored value (`0xC78F`) **and** the same bytes over `0x00–0x14F`, but differ over `0x150–0x1FF` (`0xFF` vs written). Any checksum covering any byte at `≥ 0x150` with stored field at `0x10` would have to change between the files; it does not. So either the covered range excludes the tail, or there is no such checksum.
2. The dense 6 bytes at `0x124`/`0x190` (`fd 7e bf df ef 03`) are identical in two different records with different neighbouring data — a checksum of preceding data cannot be identical in both places, so that pattern is data (a bitmask), not integrity.

**Conclusion for §4:** formula, covered range, and stored offset are **unknown** (`algorithm: unknown` in `save-format.json`, with the candidate field recorded and `match: false` verification entries — reporting a guessed sum/CRC here would be fabrication). Decompiled-C proof for a checksum does not exist in the corpus; the likely home of any such routine is the untraced gap in §3.3. Fuzzing (§6) is designed to settle empirically whether the u16 at `0x10` gates loading at all.

## 5. Complete Field Map Table

Conventions: offsets/sizes are logical (RAM-image, `rev8`) unless marked raw. `RAM Mirror Addr` is honestly `unknown` for every field — the only reader's destination pointer comes from the untraced caller (see §3.1), so no `0x02xxxxxx`/`0x03xxxxxx` address can be cited without guessing. Writers are likewise the untraced writer (gap `0x080fc46C–0x080fc5DC`, §3.3); “flush” below means whole-record write in 8-byte EEPROM blocks as observed in the `.sav` snapshots. Readers for every field are the block reader `FUN_080fc3b8` (`0x080fc3b8`), which reads any addressed block; the consuming save manager is untraced.

| Offset (hex) | Size | Type / Endianness | RAM Mirror Addr | Writers / Callers | Readers | Observed Values in .sav | Confidence | How Mapped & Updated |
|---|---|---|---|---|---|---|---|---|
| `0x00` | 16 | ASCII | unknown | untraced writer (format creation) | `0x080fc3b8` | Logical `DISNEY SOCCER   ` in both files; raw `53 20 59 45 4e 53 49 44 20 20 20 52 45 43 43 4f` | `CONFIRMED_VERIFIED` | `rev8` reconstruction (§4.1) + reader's descending-u16 store. Written once at format; compare-on-load is inferred |
| `0x10` | 2 | u16 LE (`0xC78F`) / BE (`0x8FC7`) — endianness unproven | unknown | untraced writer | `0x080fc3b8` | `8f c7` in both files | `UNKNOWN` | Only candidate integrity/ID word in header block. No standard checksum reproduces it (§4.2). Updated (if at all) by untraced serializer |
| `0x12` | 3 | bytes (`0x3F` ×3) | unknown | untraced writer | `0x080fc3b8` | `3f 3f 3f` in both files | `HYPOTHESIS` | Three identical 63s. Guess: counts/capacities/defaults (63 also = 64 blocks − 1, unproven). No code in corpus reads them |
| `0x15` | 3 | bytes (zero) | unknown | untraced writer | `0x080fc3b8` | `00 00 00` in both files | `HYPOTHESIS` | Padding to the 8-byte block boundary at `0x18`, or reserved |
| `0x18` | 32 | bytes (bit-packed; plain LE ints give meaningless values) | unknown | untraced writer (record flush) | `0x080fc3b8` | Identical in both files; identical to records at `0x38,0x58,0x78` | `HYPOTHESIS` | Record 0 of five. Template/default pattern. Semantics unknown |
| `0x38` | 32 | bytes | unknown | untraced writer | `0x080fc3b8` | Byte-identical to record at `0x18` | `HYPOTHESIS` | Record 1. Template copy |
| `0x58` | 32 | bytes | unknown | untraced writer | `0x080fc3b8` | Byte-identical to record at `0x18` | `HYPOTHESIS` | Record 2. Template copy |
| `0x78` | 32 | bytes | unknown | untraced writer | `0x080fc3b8` | Byte-identical to record at `0x18` | `HYPOTHESIS` | Record 3. Template copy |
| `0x98` | 32 | bytes | unknown | untraced writer | `0x080fc3b8` | Diverges from template at `+0: 0x32→0x46`, `+6: 0xA0→0xF0`, `+12: 0xE1→0x21`, `+13: 0xA1→0xA3`, `+19: 0x85→0x8A`, `+25: 0x0A→0x1E` (logical) | `HYPOTHESIS` | Record 4 — the only mutated 32 B record; consistent with one active entity vs four templates. First fuzzing target in its group (§6) |
| `0xB8` | 108 | bytes (sparse bitfield-like) | unknown | untraced writer | `0x080fc3b8` | First 6 bytes zero; `+6=0x82`, `+8=0x08`, `+9=0x01`, flags at `+0x2A=0x10`, `+0x3C=0x01`, `+0x5C=0x01`; rest zero. Same in both files | `HYPOTHESIS` | Record A of three 108 B records (period `0x6C` proven by Δ between dense headers and recurring flag offsets). Differs from B/C only at `+0..+5` and `+9` |
| `0x124` | 108 | bytes (sparse bitfield-like) | unknown | untraced writer | `0x080fc3b8` | Head `fd 7e bf df ef 03 82 00 08 00…`; flags `+0x2A=0x10 (0x14E)`, `+0x3C=0x01 (0x160)`, `+0x5C=0x01 (0x180)`. In `sav-00` only the head up to ~`0x150` is written | `HYPOTHESIS` | Record B. Byte-identical to record C in `sav-01` (verified in Python). Dense head is a bitmask/data, not a checksum (§4.2, fact 2) |
| `0x190` | 108 | bytes (sparse bitfield-like) | unknown | untraced writer | `0x080fc3b8` | Same as record B in `sav-01`; still erased `0xFF` in `sav-00` | `HYPOTHESIS` | Record C. Its unwritten state in `sav-00` proves lazy/sequential writing |
| `0x124` (sub) | 6 | bytes bitmask | unknown | untraced writer | `0x080fc3b8` | `fd 7e bf df ef 03` at `0x124` and `0x190` (`sav-01`); `00×6` at `0xB8` | `HYPOTHESIS` | Dense many-bits-set pattern. Guess: default/all-set flag mask. Cannot be a checksum (identical under different context, §4.2) |
| `0xBE` (and `0x12A`, `0x196`) | 1 each | u8 / bitflags | unknown | untraced writer | `0x080fc3b8` | `0x82` at internal `+6` of all three 108 B records (raw offset of the `0xBE` instance is `0xB9`) | `HYPOTHESIS` | Shared-layout subfield of the 108 B record; semantics unknown |
| `0xE2` (and `0x14E`, `0x1BA`); `0xF4` (`0x160`, `0x1CC`); `0x114` (`0x180`, `0x1EC`) | 1 each | bitflags | unknown | untraced writer (gameplay progress, inferred) | `0x080fc3b8` | `0x10`, `0x01`, `0x01` respectively, at internal `+0x2A/+0x3C/+0x5C` of every 108 B record where written | `HYPOTHESIS` | Single-bit-style flag bytes at identical internal offsets in all three records — strongest evidence the 108 B records share one struct layout. Which progress/unlock each bit is: unknown |
| `0x1FC` | 4 | bytes | unknown | untraced writer | `0x080fc3b8` | Logical `00 00 00 80` in `sav-01`; `ff ff ff ff` (unwritten) in `sav-00`. Raw `sav-01` block at `0x1F8` starts `80 00 00 00` | `HYPOTHESIS` | Final flag bit (bit 7 of last byte) or end-of-image marker. Not a verified checksum (§4.2) |

Record-internal note (32 B records): reading a record as LE u16s gives e.g. `(2610, 839, 16576, 10400, 3356, 768, 41441, 13424, …)` with no plausible stat semantics, and the six divergent bytes in record 4 sit at unaligned offsets (`+0, +6, +12, +13, +19, +25`). The records are therefore reported as opaque bit-packed bytes; inventing per-field stat names would be fabrication. The same applies inside the 108 B records beyond the flagged offsets above.

## 6. Save Fuzzing & Counterfactual Verification Plan

Reload protocol for every target: write the mutated 512-byte image as the emulator save, cold-boot (or reload the paired pre-save state — `sav-00-pre.ss` f1482 for the first image, the f1501 state for the second — and play forward through the save trigger), then observe three channels: (a) title/menu UI (save present vs “no save”/reinitialise), (b) the RAM mirror once its base is located by watching `FUN_080fc3b8`'s `param_2` in a debugger (this also closes the report's main open question), (c) whether the game rewrites the `.sav`, and if so which 8-byte blocks change. **Checksum repair:** since no algorithm is verified (§4.2), step 0 of the plan is to learn whether repair is needed at all — targets below marked “repair unknown” must first be run *without* repair; only if the save is rejected does repair become the research question (then: brute-force the writer gap `0x080fc46C–0x080fc5DC` by emulation, or accept/reject-test each candidate field). All offsets logical; convert per-byte with the §5 convention before editing the raw file.

| # | Offset (logical) | Size | Mutation | Checksum repair? | Predicted observable effect |
|---|---|---|---|---|---|
| 1 | `0x00` (raw byte `0x00`) | 1 | Flip one magic byte (raw `0x53→0x54`, i.e. logical last magic char) | No (test of the gate itself) | If magic gates loading: save rejected/reinitialised to defaults, visual delta vs the preserved-save boot. If it loads: magic is write-only decoration |
| 2 | `0x10` | 2 | `8f c7 → 8e c7` (edit raw `0x17` in the `0x10` block) | Unknown — run without first | Rejection with intact magic ⇒ this u16 **is** integrity (then hunt its algorithm). Loads fine ⇒ it is ID/settings data, and §4's checksum question is closed as “magic-only” |
| 3 | `0x12` | 3 | `3f 3f 3f → 3e 3f 3f`, one byte at a time | Unknown | Changed counts/limits/defaults in UI, or rejection if structural. No change ⇒ padding/settings |
| 4 | `0x98` (record 4) | 32 | Revert each divergent byte singly to template: `+0 0x46→0x32`, `+6 0xF0→0xA0`, `+12 0x21→0xE1`, `+13 0xA3→0xA1`, `+19 0x8A→0x85`, `+25 0x1E→0x0A` | Unknown | One entity/stat visibly reverts to default ⇒ record 4 is the active entity and that byte is that stat. No change across all six ⇒ record 4 is another template |
| 5 | `0xB8` | 6 | Copy dense head over record A: `00×6 → fd 7e bf df ef 03` | Unknown | Unlocks/progress flood if the dense head is an all-set flag mask; garbled progress if it is packed data. Directly tests the bitmask hypothesis |
| 6 | `0xE2` (then `0x14E`, `0x1BA`) | 1 | `0x10 → 0x00`, then `0x10 → 0x11` (internal `+0x2A` of each 108 B record) | Unknown | Exactly one progress/unlock flag toggles per bit; map bit→UI element. Repeat for `+0x3C` (`0xF4…`) and `+0x5C` (`0x114…`) bytes |
| 7 | `0x124` ↔ `0xB8` | 108 | Swap records A and B wholesale | Unknown | Swapped profile becomes active if 108 B records are selectable profiles; identical play if they are fixed-role templates. Also tests whether the loader validates per-record content |
| 8 | `0x1FC` | 4 | `00 00 00 80 → 00 00 00 00` | Unknown | Save treated as incomplete/rewritten on boot if this is an end marker; no effect if it is a spare flag bit |
| 9 | `0x150` | 176 | Counterfactual already in the corpus: boot `sav-00` (tail `0xFF`) vs `sav-01` (tail written) from the paired states | No | Known result to re-confirm: `sav-00` was the live, accepted save at f1501. Re-running proves the loader tolerates an erased tail — lazily written regions and no tail-covering checksum — before any synthetic mutation is trusted |
| 10 | any single byte in `0x18–0xB7` | 1 | Random single-byte flips in records 0–3, one per boot | Unknown | If template records are validated as a group, expect rejection or silent repair (game rewrites the block); if they are inert defaults, expect no visible change — either outcome distinguishes “validated data” from “opaque blob” |

Negative controls for every run: boot the unmutated image from the same state (must load — already evidenced by the packet's `save_preserved: true` probe), and boot with an all-`0xFF` image (must behave as blank/reinitialised, matching the probe's `visual_delta_vs_blank_boot: true` baseline).

### Open questions (carried into `save-format.json`)

1. Who calls `FUN_080fc3b8`? (Caller, RAM mirror base, and therefore every `ram_addr`, are unknown; debugger watch on `param_2` during boot is the cheapest closer.)
2. What lives in the untraced gap `0x080fc46C–0x080fc5DC`? (Presumed EEPROM write/verify; serializer and any checksum likely there or in the untraced caller.)
3. Is the u16 at logical `0x10` a checksum, an ID, or data? (Fuzz target 2 settles whether it gates loading.)
4. What do the five 32 B and three 108 B records mean? (Only template-vs-divergent structure is proven.)
5. Why does the magic say `DISNEY SOCCER` in a Basketball title? (Literal bytes; shared-engine explanation unproven.)
6. Exact EEPROM address-bit count (type struct `+8`/`+4` values unresolved; 6-bit addressing inferred from 512-byte media).
7. Any redundancy outside the 512-byte image? (None inside it; no sequence counter found.)

> **[← Back to Disney Sports - Snowboarding](Disney-Sports-Snowboarding)** · **[Save Data Index](Save-Data)** · Release Key: `A5DE-r0-919f99362d732528` · Confidence: `MEDIUM`

**Sample save file:** [download `.sav` (512 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/disney-sports-snowboarding/disney-sports-snowboarding.sav) — raw battery-save dump captured from clean-room emulation.

**Machine-readable format schema:** [save-format.json](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/disney-sports-snowboarding/save-format.json) (`gbakit-save-research/1`).

# Disney Sports - Snowboarding (USA) — Clean-Room GBA Save Format Report

- Release key: `A5DE-r0-919f99362d732528`
- Game code / header family: `A5DE` / `A5D`
- ROM SHA-256: `919f99362d7325283927286f2976a26edeae1e8bb00e2c08c2baa0a42a4a52e0`
- Community: `comm-009`
- Corpus used (nothing else): `saves/sav-00-f1317.sav`, `saves/sav-01-f1351.sav`, `saves/hexdump_and_diffs.txt`, `states/*.identity.json` (metadata only), `ghidra/decompiled.c` (387 functions), `ghidra/callgraph.json` (387 nodes, 328 caller edges + 328 callee edges), `ghidra/save_related_functions.c` (3 functions), plus standard GBA hardware addresses supplied in the packet (`0x0D000000` EEPROM window, DMA3 `0x040000D4`, EWRAM `0x02000000`, IWRAM `0x03000000`, WAITCNT `0x04000204`). No third-party game-specific source was used.

Terminology used throughout:

- **Raw offset** = byte offset in the `.sav` file exactly as dumped.
- **Logical offset** = offset after the per-8-byte-block reversal proven in Section 4 (`logical[i] = raw[block_start + (7 - (i mod 8))]`). The game's EEPROM read path reconstructs bytes in logical order (Section 3), so field semantics are discussed in logical order and raw offsets are always given alongside.
- Confidence labels: `CONFIRMED_VERIFIED` (decompiled code **and** `.sav` bytes agree), `CONFIRMED_STATIC` (decompiled code only), `HYPOTHESIS` (byte-pattern inference only), `UNKNOWN`.

---

## 1. Executive Summary & Overall Confidence

**Overall confidence: MEDIUM.**

### Proven (code + bytes, `CONFIRMED_VERIFIED` unless noted)

1. The save medium is **EEPROM, 512 bytes total** (`EEPROM_V122` SDK tag in the packet; both `.sav` files are exactly 512 bytes). Access is exclusively through the serial EEPROM window at `0x0D000000` driven by **DMA3**, via exactly two functions recovered in the corpus: the DMA3 primitive `FUN_0809b67c` at `0x0809b67c` and the 8-byte block reader `FUN_0809b6fc` at `0x0809b6fc` (Section 3).
2. `FUN_0809b6fc(block_address, dest)` reads **one 8-byte EEPROM block**: it bit-packs a start/read/address command, DMAs `address_bits + 3` halfwords to `0x0D000000`, DMAs `0x44` (68) halfwords back, then reassembles 64 data bits into 4 `u16`s stored in **reverse word order** at `dest+6, dest+4, dest+2, dest+0`. This word reversal exactly predicts the `.sav` byte order: reversing every 8 raw bytes yields the ASCII magic `DISNEY SNOWBOARD` at logical `0x00..0x0F` in **both** saves (Python output in Section 4).
3. Save layout (logical): a 32-byte header (16-byte magic + 16 zero bytes), two 64-byte records at logical `0x20` and `0x60` (each: 30 `u16_le` values + 4 zero bytes), a highly periodic table at logical `0xA0` (15-byte template repeated 9 times verbatim, 10th copy diverging), a walking-bit trailer ending at logical `0x147` with candidate value `0x03F7`, a zeroed reserved span `0x148..0x1E7`, and three sparse tail blocks at `0x1E8`, `0x1F0`, `0x1F8` (Section 5).
4. `sav-00-f1317.sav` is a **mid-write snapshot**, not an older complete save: its first `0x60` bytes are byte-identical to `sav-01-f1351.sav`, and everything from `0x60` on is erased `0xFF`. `sav-01` (34 frames later, same pre-state `bfdd44e905a2e35e`) contains the completed layout. There is **no** primary/backup slot pair, generation counter, or sequence number anywhere in the 512 bytes (Section 2).
5. The second record's 30 `u16_le` values are each exactly the first record's value plus a small positive delta (+16..+76, all 30 deltas positive; Python output in Section 5). The two records are related data sets, not copies.

### Not proven / open (stated plainly)

1. **No EEPROM write function exists in the provided decompilation.** Exhaustive searches (Section 3.4) found exactly one reference to `0x0D000000` (the reader), one DMA3-enable pattern (`0x80000000` in `FUN_0809b67c`), and zero textual or callgraph callers of the reader. The writer, the game-level serializer, and any checksum routine were either not traced into the 387-function corpus or are reached only through indirect calls that the combined static+runtime callgraph does not record. This report does **not** invent them.
2. **No checksum is verified.** Every standard algorithm tested over every plausible range (Section 4.3, including an exhaustive start/end brute force) failed to reproduce any candidate stored value. The only candidate is the unexplained `u16_le 0x03F7` at logical `0x140` (raw `0x146..0x147` = `03 F7`). It is reported as `HYPOTHESIS`/`UNKNOWN`, never as a confirmed checksum.
3. **No caller chain into the save code could be recovered** from `ghidra/callgraph.json` or from textual `FUN_`/`func_0x` references in `ghidra/decompiled.c`: `FUN_0809b6fc` has `callers: []` and `FUN_0809b67c` has exactly one caller (`FUN_0809b6fc`). Consequently the RAM mirror address (`0x02xxxxxx`/`0x03xxxxxx`) of the save struct is **unknown**; the reader's destination is a caller-supplied pointer (`param_2`) whose call site is absent.
4. Semantic labels for the two 64-byte records, the 15-byte table, and the tail blocks are hypotheses from byte patterns only. Two snapshots (one incomplete) cannot confirm gameplay meaning; Section 6 gives falsifiable tests.

---

## 2. Physical Media, Slot Geometry & Redundancy

### 2.1 Physical media

| Property | Value | Evidence |
|---|---|---|
| Media kind | EEPROM (serial, via DMA3) | `FUN_0809b6fc` DMAs to/from `0x0D000000`; packet SDK tag `EEPROM_V122@818280` |
| Total size | 512 bytes (4 Kbit) | Both `.sav` files are exactly 512 bytes; reader bound check `block < *(u16*)(config+4)` is consistent with 64 blocks × 8 bytes (config value itself is an unresolved `_DAT_` literal, so block count is inferred from file size, `HYPOTHESIS` for the config field, `CONFIRMED_VERIFIED` for total size) |
| Block size | 8 bytes | Reader sends `address_bits+3` command halfwords then receives `0x44`=68 halfwords and unpacks exactly 64 bits into 4 `u16`s (Section 3.2) |
| Block count | 64 (offsets `0x000..0x1FF`, block index = offset/8) | 512 / 8 |
| Erased / fill byte | `0xFF` in `sav-00` unused area; `0x00` in `sav-01` unused area | See 2.3 — the difference is a write-order artifact, not two fill conventions |
| SRAM/Flash | **Absent.** No `0x0E000000` access, no `0x5555/0x2AAA` Flash command sequence anywhere in `ghidra/decompiled.c` (the single `5555` hit is the constant `-0x55555555` in an unrelated sorted-list routine at `0x0800175c`) | Text search over all 387 functions |

There is no second save bank. A 512-byte EEPROM has no room for the classic dual-slot Flash layout, and the byte evidence shows a single linear layout.

### 2.2 Slot geometry (logical offsets; raw = logical with each 8-byte block reversed)

| Region | Logical offset | Raw offset | Size | Blocks | Role |
|---|---|---|---|---|---|
| Header (magic + reserved) | `0x00` | `0x00` | 32 | 0–3 | Global header, gates validity |
| Record 0 | `0x20` | `0x20` | 64 | 4–11 | Primary data record A |
| Record 1 | `0x60` | `0x60` | 64 | 12–19 | Primary data record B (related to A, see 5) |
| Periodic table | `0xA0` | `0xA0` | 150 nominal | 20–38 (partial) | Repeated 15-byte entries |
| Walking-bit trailer + candidate value | `0x136` | `0x136` | 18 | 38 (partial)–40 | End-of-table / trailer |
| Reserved (zero) | `0x148` | `0x148` | 160 | 41–60 | Written as zeros in `sav-01`; erased `0xFF` in `sav-00` |
| Tail block A | `0x1E8` | `0x1E8` | 8 | 61 | Sparse: `u32_le 0x00000519` then zeros (logical) |
| Tail block B | `0x1F0` | `0x1F0` | 8 | 62 | Sparse: single `0xF0` at logical `+6` |
| Tail block C | `0x1F8` | `0x1F8` | 8 | 63 | Sparse: bytes `64 94` at logical `+0..+1` |

### 2.3 Redundancy, generation counters, selection rule

- **Mirroring/redundancy: none found.** Record 0 and Record 1 are *not* copies: Record 1 = Record 0 + per-index deltas of +16..+76 on every one of 30 `u16_le` values (Section 5). The table region repeats a *template*, which is default data, not a backup of another region.
- **Generation/sequence counters: none found.** No monotonically increasing field distinguishes the saves: `sav-00` and `sav-01` share an identical first `0x60` bytes, and `sav-01` only *adds* regions. The tail value `0x0519` (1305 decimal) is close to but not equal to either frame number (1317/1351) and appears in only one snapshot, so calling it a counter is `HYPOTHESIS` at best.
- **Selection rule:** with one linear layout there is nothing to select. The only validity gate supported by evidence is the header magic (game-side comparison code was not recovered, Section 3.4). Predicted rule, to be falsified by fuzzing (Section 6): *magic mismatch ⇒ save treated as absent/blank; magic match ⇒ all regions trusted as-is* (no checksum gate is known to exist).
- **Write-order evidence (why `sav-00` fill is `0xFF` and `sav-01` fill is `0x00`):** `sav-00-post` (frame 1317) and `sav-01-pre` are the *same* emulator state (`bfdd44e905a2e35e`). Between frames 1317 and 1351 the writer completed blocks 12–40, zeroed blocks 41–60, and wrote tail blocks 61–63. `sav-00` therefore froze a format/save burst after block 11. Any analysis treating `sav-00` as a complete older save would be wrong; this report uses it only as (a) proof of write order and (b) a second observation of Record 0.

---

## 3. Save Writer, Reader & Caller-Chain Architecture

### 3.1 Low-level hardware I/O driver: DMA3 primitive `FUN_0809b67c` (`0x0809b67c`) — `CONFIRMED_STATIC` (callee-proven), role in reader `CONFIRMED_VERIFIED`

Signature: `void FUN_0809b67c(undefined4 src, undefined4 dst, uint count)`.

What the decompiled body does, in order (literal-pool targets `_DAT_0809b6dc.._DAT_0809b6f8` are unresolved pointer cells in the corpus, identified by access pattern against the known GBA map):

1. Saves and clears a control cell (`*_DAT_0809b6dc`), consistent with masking DMA/EEPROM chip-select state before a transfer.
2. Programs WAITCNT EEPROM timing: `*_DAT_0809b6e0 = (*_DAT_0809b6e0 & mask) | *(u16*)(config_base + 6)` — i.e. wait-state bits come from offset `+6` of the same EEPROM config struct the reader bounds-checks against (3.2). This is the `0x04000204` WAITCNT EEPROM-field update; the exact cell addresses cannot be resolved because `_DAT_` values are not in the corpus.
3. Writes the three DMA3 registers through pointer cells: `*_DAT_0809b6ec = src` (DMA3SAD, `0x040000D4` family), `*_DAT_0809b6f0 = dst` (DMA3DAD), `*_DAT_0809b6f4 = (count & 0xFFFF) | 0x80000000` (DMA3CNT: count in low 16 bits, enable in bit 31).
4. Polls `*(u16*)(cnt_cell + 2) & 0x8000` until clear (transfer-complete wait on the control halfword), restores the saved control cell, and returns via the (unrecovered) tail jump that terminates every function in this corpus.

The reader calls it in both directions — `(stack_buffer, 0x0D000000, n)` to clock the command out and `(0x0D000000, stack_buffer, 0x44)` to clock data in — so this single primitive is the entire hardware layer. There is no SRAM byte-copy loop and no Flash `0x5555/0x2AAA` command sequence anywhere in the 387 functions (Section 2.1).

### 3.2 Serialization reader: EEPROM block read `FUN_0809b6fc` (`0x0809b6fc`) — `CONFIRMED_VERIFIED`

Signature: `void FUN_0809b6fc(uint block_address, int dest)` (return value is passed through the unrecovered tail jump; `uVar3` is preloaded from `uRam0809b718` as an error sentinel and zeroed on success).

Step-by-step, cross-checked against the `.sav` bytes:

1. `block_address &= 0xFFFF`; if `block_address >= *(u16*)(config + 4)` the function returns the sentinel without touching the EEPROM. Offset `+4` of the config struct is therefore the block-count limit (64 for a 512-byte part; the literal value is unresolved, so the *field role* is `CONFIRMED_STATIC`, the value 64 is inferred from file size).
2. It builds a serial bitstream in the stack array `auStack_96[67]` (each `u16` holds one serial bit in bit 0): the address bits are emitted first (count = `*(byte*)(config + 8)`, the address-width field), followed by two `1` bits written as `*puVar5 = 1; puVar5[-1] = 1` (start + read-opcode prefix of the serial EEPROM protocol).
3. `FUN_0809b67c(auStack_98, 0x0D000000, address_bits + 3)` clocks the command out; `FUN_0809b67c(0x0D000000, auStack_98, 0x44)` clocks 68 halfwords back (64 data bits plus lead-in/dummy bits — the unpacker skips the first 3 bit positions via `puVar5 = auStack_96 + 3`).
4. Unpacking: four times, it assembles 16 bits MSB-first (`uVar4 = (uVar4 << 1) | (*puVar5 & 1)`) and stores to `(u16*)(dest + 6)`, decrementing the destination pointer each iteration: `dest+6, dest+4, dest+2, dest+0`. **This reverse-word-order store is the direct cause of the raw `.sav` byte order**: each raw 8-byte block is the logical block reversed, proven by the magic in Section 4.

One call = one 8-byte block. A full-image load therefore requires 64 calls (or fewer for a partial load); no looping wrapper around this function was recovered (3.4).

### 3.3 Functions examined and *excluded* as save code (negative results, to prevent misattribution)

| Address | Why it was a candidate | Verdict |
|---|---|---|
| `0x0809bbb0` | Second MMIO seed in `ghidra/save_related_functions.c` | **Not save code.** No EEPROM/DMA reference; it is a software divide/modulo-style routine (repeated-shift subtraction, `func_0x0809b9f0` trap on divide-by-zero). The seed is a false positive (`0x80000000`/`0xE0000000` masks, no `0x0D000000`). |
| `0x0809b95c`, `0x0809bac4`, `0x0809bc70`, `0x0809bca8` | Same `0x0809bxxx` SDK cluster | Compiler runtime: signed divide, 64-bit multiply helper, funnel shift, negation helper. No MMIO. |
| `0x0809b4f8`, `0x0809b4fc`, `0x0809b500` | Same cluster | BIOS SWI wrappers (`software_interrupt(0xB)` = CpuSet-family, `software_interrupt(6)` = Div). Not save I/O. |
| `0x0809b510`, `0x0809b578` | Same cluster, switch on `4`/`0x40` resp. `0..3` | `UNKNOWN`, not counted as save functions: neither references `0x0D000000`, DMA3, nor the EEPROM config fields used by `FUN_0809b6fc`. Possibly unrelated SDK mode setters; assigning them EEPROM roles would be guessing. |
| `0x08096c04`, `0x08096c68` | Word/byte copy + fill helpers | Generic `memcpy`/`memset` equivalents. Their recovered callers (`0x0800073c`, `0x08000908`, `0x08000d08` boot copy code; `0x08060858`, `0x08061534` in the `0x0806xxxx` sound-driver cluster) show no save connection. Not claimed as serializer/deserializer. |
| `0x0809ad70`, `0x08060858`–`0x0806546c` cluster | Large root functions | Sound/music driver (track stride `0x78`, channel setup, `0x77` tempo-like constants). No EEPROM reference. Excluded. |
| `0x080181d8` | Loop bound `0x40` | Game object sweep (`func_0x08018544` predicate + `FUN_080181b4`), unrelated to 64 EEPROM blocks despite the matching constant. |

### 3.4 Caller-chain tracing: method and honest result

**How callers were mapped (three independent routes, all executed):**

1. `ghidra/callgraph.json` lookup: 387 nodes / 328 edges. `FUN_0809b6fc` → `callers: []`, `callees: ["0x0809b67c"]`. `FUN_0809b67c` → `callers: ["0x0809b6fc"]`, `callees: []`.
2. Textual reference rebuild: every `FUN_080xxxxxx(` / `func_0x080xxxxxx(` occurrence in `ghidra/decompiled.c` was re-extracted (the corpus mixes both spellings, and the JSON graph misses `func_0x`-style edges such as the `memcpy` callers). Result: the string `0809b6fc` occurs only at its own definition; `0xd000000` occurs exactly twice, both inside `FUN_0809b6fc`; `0x80000000`-style DMA enable occurs in save context only inside `FUN_0809b67c`.
3. Pattern search for a hidden second driver: any function containing a DMA3-style `count | 0x80000000` store, an `& 0x8000` completion poll, a 64-iteration block loop with stride 8, or a byte-compare loop against a candidate magic string. No second hit survived manual inspection (candidates are listed in 3.3).

**Result:** the complete recoverable caller chain is

```
[game-level caller: NOT PRESENT in corpus]  --(indirect / untraced)-->  FUN_0809b6fc (0x0809b6fc, EEPROM read-one-block)
                                                                        └─> FUN_0809b67c (0x0809b67c, DMA3 transfer primitive)
```

- **Entry caller:** none recoverable. `FUN_0809b6fc` is a graph root. The packet's own seed extraction reached the same result (`callers: none` in `ghidra/save_related_functions.c`), corroborating that this is a corpus limitation, not a search miss on one route.
- **Trigger context:** unknown from code. From the state metadata, a save *write* burst runs between frames 1317–1351 (Section 2.3); a save *read* presumably runs at boot/title, but no boot function in the corpus (`0x0800073c`, `0x08000908`, `0x08000d08`, …) references the reader by any route above.
- **How each caller mutates the in-RAM save struct:** *not applicable — there are no recovered callers.* Any table assigning RAM field mutations to named caller functions would be fabricated. What can be stated from the reader itself: whichever caller exists passes `dest = RAM_save_block_buffer` and `block_address = EEPROM block index`; the reader writes exactly 8 bytes to `dest..dest+7` and nothing else. The RAM base (`0x02xxxxxx`/`0x03xxxxxx`) is `UNKNOWN`.
- **Writer:** absent from the corpus by the same three routes. The `.sav` bytes prove writes happened (mid-write snapshot, Section 2.3), so a writer exists in the ROM, but it is **not** among the 387 decompiled functions — most plausibly it sits in the un-decompiled gap after the reader (`0x0809b7ac..0x0809b920` contains no corpus function) or is reached/called only indirectly. Naming an address for it would be a guess; Section 6 includes the runtime test that would identify it.

---

## 4. Magic Signatures & Checksum / Integrity Algorithm

### 4.1 Magic signature — `CONFIRMED_VERIFIED` in `.sav`, code-side comparison `UNKNOWN`

- **Logical bytes (game order):** `DISNEY SNOWBOARD` (16 ASCII bytes) at logical offset `0x00`, followed by 16 zero bytes at `0x10..0x1F`.
- **Raw `.sav` bytes at offset `0x00`:** `53 20 59 45 4E 53 49 44 44 52 41 4F 42 57 4F 4E` (`S YENSIDDRAOBWON` read naively). Each raw 8-byte block is the logical block reversed — exactly the transform the reader's reverse-word-order unpacking predicts (Section 3.2, step 4). Raw block 0 reversed = `DISNEY S`; raw block 1 reversed = `NOWBOARD`.
- **Verified in `.sav`:** yes, in both files (Python output below).
- **Verified in code:** no. No function in the corpus compares a 16-byte string; the magic is therefore proven as *stored data*, and its use as a validity gate is the only sensible interpretation but is labeled `HYPOTHESIS` for the *check*, `CONFIRMED_VERIFIED` for the *bytes*.
- Related config evidence (`CONFIRMED_STATIC`): the reader's config struct has block-limit at `+4`, WAITCNT bits at `+6`, address-width at `+8` (Section 3). No seed, key, or checksum constant is stored in any recovered save function.

### 4.2 Decompiled-C proof (reader excerpts, `ghidra/save_related_functions.c` / `ghidra/decompiled.c`)

```c
// FUN_0809b6fc — bounds + command clock-out + data clock-in
if (param_1 < *(ushort *)(*_DAT_0809b714 + 4)) {
  /* ...emit address bits into auStack_96, then... */
  *puVar5 = 1;  puVar5[-1] = 1;                       // start + read prefix bits
  FUN_0809b67c(auStack_98, 0xd000000, *(byte *)(*_DAT_0809b7a8 + 8) + 3);
  FUN_0809b67c(0xd000000, auStack_98, 0x44);           // 68 halfwords back
  puVar5 = auStack_96 + 3;                            // skip 3 lead-in bits
  puVar6 = (ushort *)(param_2 + 6);                   // dest+6, then +4, +2, +0
  /* ...assemble 16 bits MSB-first, store, puVar6--, x4... */
}
// FUN_0809b67c — DMA3 setup + completion poll
*_DAT_0809b6ec = param_1;                             // DMA3 source
*_DAT_0809b6f0 = param_2;                             // DMA3 dest
*_DAT_0809b6f4 = param_3 & 0xffff | 0x80000000;       // DMA3 count + enable
while ((uVar2 & 0x8000) != 0) { uVar2 = *puRam0809b6f8; }
```

There is no checksum, CRC, sum, or XOR routine among the save-related functions, and the exhaustive code search (Section 3.4, route 3) found no accumulation-over-buffer routine plausibly tied to the save path. (The many XOR/add loops elsewhere belong to game-object, sound, and floating-point code inspected in 3.3.)

### 4.3 Checksum hunt: exact method, Python verification output, negative result

Candidate stored values tested (both raw and logical views): the `u16_le 0x03F7` trailer at logical `0x140`; Record 0/1 trailing `u16`s (`0x35AC`, `0x3804`, `0x35DA`, `0x3832` — these turn out to be ordinary array elements, Section 5, but were tested as candidates anyway); tail-block values (`0x0519`, `0x9464` byte patterns).

Algorithms tested: `sum8`, `sum16` (byte sum), sum of `u16_le` words, `xor8`, `xor16`, CRC-16/MODBUS, CRC-16/ARC, CRC-16/CCITT (init `0xFFFF`, `0x0000`, `0x1D0F`), CRC-32 (zlib). Ranges tested: every record/table/header span listed below, plus an exhaustive brute force over all block-aligned (8-byte) start/end pairs in both views of both files (2,080 ranges per view).

Focused verification output (reproduced verbatim from the analysis run):

```text
saves/sav-00-f1317.sav 512 796eafc4fc9f136588f6cb4dde833401b56db3028d2a0b75f6febb1605593328
 raw[0:16] 53 20 59 45 4e 53 49 44 44 52 41 4f 42 57 4f 4e  logical[0:16] b'DISNEY SNOWBOARD'
 logical magic ok: True  reserved zero: True
saves/sav-01-f1351.sav 512 6772189f466905e4468aa9b7868ac52771eed25bb5e6740cf40263b1c1d83874
 raw[0:16] 53 20 59 45 4e 53 49 44 44 52 41 4f 42 57 4f 4e  logical[0:16] b'DISNEY SNOWBOARD'
 logical magic ok: True  reserved zero: True
first 0x60 identical raw: True logical: True
sav00 bytes>=0x60 all FF: True
sav01 0x148-0x1E8 all zero: True
rec0 u16LE logical: ['0x2f90', '0x30fc', '0x32ae', '0x24b0', '0x26ac', '0x2822', '0x1c86', '0x1e98',
 '0x209e', '0x1d78', '0x1f8c', '0x2190', '0x423e', '0x445e', '0x4670', '0x3312', '0x3584', '0x37ec',
 '0x3176', '0x3402', '0x367e', '0x3764', '0x39f0', '0x3c6c', '0x2780', '0x296e', '0x2b5c', '0x3378',
 '0x35ac', '0x3804'] pad zero: True
rec1 u16LE logical: ['0x2fb6', '0x3124', '0x32b8', '0x24c6', '0x26d4', '0x2854', '0x1ccc', '0x1eb0',
 '0x20ce', '0x1dc0', '0x1fa4', '0x21c2', '0x4258', '0x44a2', '0x4686', '0x335e', '0x3594', '0x3804',
 '0x31a2', '0x344e', '0x3694', '0x3774', '0x3a20', '0x3cb6', '0x2796', '0x298c', '0x2b84', '0x33b8',
 '0x35da', '0x3832'] pad zero: True
trailer logical 0x136-0x148: 02 81 40 20 10 08 04 bf df ef f7 03 00 00 00 00 00 00
 u16LE@0x140: 0x3f7
tail logical 0x1E8-0x200: 19 05 00 00 00 00 00 00 00 00 00 00 00 00 f0 00 64 94 00 00 00 00 00 00
rec0 0x20-0x58 log sum16 0x1328 xor8 0x2a crc32 0x7289aa4e
rec1 0x60-0x98 log sum16 0x14af xor8 0x1b crc32 0x28bf779b
table 0xA0-0x140 log sum16 0x3a8b xor8 0x91 crc32 0x699e8e94
```

None of the computed values equals any candidate stored value. Representative mismatches: candidate `0x03F7` vs. `sum16(table 0xA0..0x140)=0x3A8B`, `sum16(rec0)=0x1328`, `sum16(rec1)=0x14AF`, `xor8` values `0x2A/0x1B/0x91`, CRC-32 values above — all `match: false`. The block-aligned brute force (2,080 ranges × 5 algorithms × 4 views = 41,600 tests) produced exactly **one** hit — CRC-16/CCITT-FALSE over logical `0x00..0x128` of `sav-01` equals `0x6494`, the byte pattern of tail block 63 — which is reported here and **rejected as spurious**: the covered range ends mid-table at a structurally meaningless boundary, the same range does not reproduce the value on `sav-00`, and one hit in 41,600 trials is within chance expectation (~0.6) for a 16-bit value. No (algorithm, range, view) combination reproduced `0x03F7` or `0x0519`.

**Conclusion (brutally honest):** this save format, as far as the provided corpus can prove, has **no verified checksum or integrity field**. Integrity appears to rest on the 16-byte magic alone. The `0x03F7` trailer value remains `UNKNOWN` — possibly a count, a packed bitfield continuation (it directly follows the walking-bit bytes `... BF DF EF F7`), or a non-standard integrity value whose routine was not recovered. Do not repair it blindly when fuzzing; Section 6 treats it as an experimental variable.

---

## 5. Complete Field Map Table

Conventions: **Offset** gives logical offset first, raw `.sav` offset second (identical numbers here because regions are 8-byte aligned; the *byte order inside each 8-byte block* is reversed between the two views). `RAM Mirror Addr` is `UNKNOWN` (null) for every field — the only recovered reader takes a caller-supplied destination pointer and no call site exists in the corpus (Section 3.4). `Writers / Callers` likewise lists no function: the writer was not recovered. `Readers` lists `FUN_0809b6fc (0x0809b6fc)` as the *sole recovered read primitive* able to read any block; that is a capability statement, not a proven per-field call.

| Offset (logical / raw) | Size | Type / Endianness | RAM Mirror Addr | Writers / Callers | Readers | Observed Values in .sav | Confidence | How Mapped & Updated |
|---|---|---|---|---|---|---|---|---|
| `0x00 / 0x00` | 16 | `bytes` (ASCII) | UNKNOWN | none recovered | `0x0809b6fc` (primitive) | Both files: logical `DISNEY SNOWBOARD`; raw `53 20 59 45 4E 53 49 44 44 52 41 4F 42 57 4F 4E` | `CONFIRMED_VERIFIED` | Per-block reversal yields ASCII in both saves; transform predicted by reader's reverse-word-order store (`dest+6..dest+0`). Presumably written once at format/init and compared at load (comparison code not recovered). |
| `0x10 / 0x10` | 16 | `bytes` (zero) | UNKNOWN | none recovered | `0x0809b6fc` (primitive) | Both files: all `0x00` | `CONFIRMED_VERIFIED` (bytes) / `UNKNOWN` (purpose) | Constant zero in both snapshots, including the mid-write `sav-00`; either header padding or a reserved field written with the header blocks 2–3. |
| `0x20 / 0x20` | 60 | `u16_le` × 30 (array payload; stored inside 64-byte record) | UNKNOWN | none recovered | `0x0809b6fc` (primitive) | Both files identical: `2F90 30FC 32AE 24B0 26AC 2822 1C86 1E98 209E 1D78 1F8C 2190 423E 445E 4670 3312 3584 37EC 3176 3402 367E 3764 39F0 3C6C 2780 296E 2B5C 3378 35AC 3804` (hex, logical) | `CONFIRMED_VERIFIED` (structure/values) / `HYPOTHESIS` (meaning) | Aligned 64-byte record at block 4; parsed as 30 `u16_le` + 4 zero bytes (next row). The trailing pair `35AC/3804` was tested and rejected as a checksum (Section 4.3): it continues the value series and reappears mid-array in Record 1 (`...3594 3804...`). Meaning unknown — per-index quantities (times/scores/counters) is the leading hypothesis from Record 1 deltas. Updated as a whole-record flush (write order: this record is complete already in `sav-00`). |
| `0x5C / 0x5C` | 4 | `bytes` (zero padding) | UNKNOWN | none recovered | `0x0809b6fc` (primitive) | Both files: `00 00 00 00` | `CONFIRMED_VERIFIED` | Zero tail of the 64-byte record (blocks 11's logical second half). No checksum stored here (Section 4.3). |
| `0x60 / 0x60` | 60 | `u16_le` × 30 (array payload) | UNKNOWN | none recovered | `0x0809b6fc` (primitive) | `sav-00`: absent (erased `0xFF` — not yet written). `sav-01`: `2FB6 3124 32B8 24C6 26D4 2854 1CCC 1EB0 20CE 1DC0 1FA4 21C2 4258 44A2 4686 335E 3594 3804 31A2 344E 3694 3774 3A20 3CB6 2796 298C 2B84 33B8 35DA 3832` | `CONFIRMED_VERIFIED` (structure/values) / `HYPOTHESIS` (meaning) | Same 64-byte record structure at block 12. Every value = Record 0 value + delta, deltas (in index order) `+38 +40 +10 +22 +40 +50 +70 +24 +48 +72 +24 +50 +26 +68 +22 +76 +16 +24 +44 +76 +22 +16 +48 +74 +22 +30 +40 +64 +46 +46` — all positive, so Record 1 is a *later/greater related data set* (second profile, second course set, or updated standings), definitively not a backup copy. Written after Record 0 (absent in `sav-00`, present in `sav-01`). |
| `0x9C / 0x9C` | 4 | `bytes` (zero padding) | UNKNOWN | none recovered | `0x0809b6fc` (primitive) | `sav-01`: `00 00 00 00`; `sav-00`: erased `0xFF` | `CONFIRMED_VERIFIED` | Zero tail of Record 1's 64-byte block group. |
| `0xA0 / 0xA0` | 150 | `bytes` (10 nominal × 15-byte entries; bit-packed appearance) | UNKNOWN | none recovered | `0x0809b6fc` (primitive) | `sav-00`: absent (`0xFF`). `sav-01`: template `F8 04 02 81 40 F8 85 42 A1 50 F8 00 00 00 00` repeated verbatim 9 times (`0xA0..0x126`); 10th copy at `0x127` matches for 11 bytes then diverges (`...F8 C9 24 08 04`) into the trailer | `CONFIRMED_VERIFIED` (periodicity) / `HYPOTHESIS` (entry semantics) | Exact 15-byte period proven by string compare (first 9 copies byte-identical). Internal sub-structure: three 5-byte units (`F8 04 02 81 40` / `F8 85 42 A1 50` / `F8 00 00 00 00`), consistent with default/empty per-item records (e.g. per-course or per-rider slots) initialized to a template. Which item count (9, 10, or 30×5-byte) is correct is unresolved — the divergence of copy 10 may mean the table is 9 entries plus a different following structure. |
| `0x136 / 0x136` | 18 | `bytes` (walking-bit pattern + trailer value, see next split) | UNKNOWN | none recovered | `0x0809b6fc` (primitive) | `sav-01` logical: `02 81 40 20 10 08 04 BF DF EF F7 03 00 00 00 00 00 00`; `sav-00`: absent | `HYPOTHESIS` | Single-bit-walking byte sequence (`08 04 02 81 40 20 10 08 04` then walking-zero `BF DF EF F7`) suggests a bitfield/flags area in a default state, continuous with the table's bit-packed appearance. Boundary at `0x136` assumes the 15-byte table stride; if the stride is wrong this whole trailer shifts (Section 6 tests this). |
| `0x140 / raw 0x146` (within block 40) | 2 | `u16_le` in logical view (`F7 03`); raw stored bytes at `0x146..0x147` are `03 F7` | UNKNOWN | none recovered | `0x0809b6fc` (primitive) | `sav-01`: `0x03F7` (1015 decimal); `sav-00`: absent (`0xFF`) | `UNKNOWN` | Candidate integrity/count value. Failed every standard checksum test (Section 4.3). Kept as its own field because it is the only non-pattern, non-zero trailer value; fuzzing target F5 decides its role. Note: it directly follows the walking-zero `F7` byte, so it may be bitfield continuation rather than a standalone integer — endianness claim is therefore weak. |
| `0x148 / 0x148` | 160 | `bytes` (zero / reserved) | UNKNOWN | none recovered | `0x0809b6fc` (primitive) | `sav-01`: all `0x00` (blocks 41–60); `sav-00`: all `0xFF` (never written) | `CONFIRMED_VERIFIED` (bytes) / `UNKNOWN` (purpose) | The `FF→00` transition between snapshots proves the writer actively zeroed this span during the 1317→1351 burst (or the format pass writes the full 512-byte image). Reserved expansion space is the natural reading; no field structure detectable in all-zero data. |
| `0x1E8 / 0x1E8` | 8 | `bytes`; first 4 logical bytes read as `u32_le 0x00000519` | UNKNOWN | none recovered | `0x0809b6fc` (primitive) | `sav-01` logical block 61: `19 05 00 00 00 00 00 00` (raw: `00 00 00 00 00 00 05 19`); `sav-00`: `0xFF` | `HYPOTHESIS` | Sparse tail block. `0x0519`=1305 is near (not equal to) the snapshot frames 1317/1351, so "play frame/time counter" is tempting but unproven; could equally be a packed settings dword. Only one observation exists. |
| `0x1F0 / 0x1F0` | 8 | `bytes` (single flag-like byte at logical `+6`) | UNKNOWN | none recovered | `0x0809b6fc` (primitive) | `sav-01` logical block 62: `00 00 00 00 00 00 F0 00` (raw `00 F0 00 00 00 00 00 00`); `sav-00`: `0xFF` | `UNKNOWN` | Isolated `0xF0` nibble pattern suggests bitflags, but a single snapshot cannot distinguish flags from a misaligned multi-byte value spanning blocks 61–63. Treating blocks 61–63 as one 24-byte tail struct is an equally valid alternative (raw stream: `...05 19 00 F0 ... 94 64`). |
| `0x1F8 / 0x1F8` | 8 | `bytes`; first 2 logical bytes `64 94` | UNKNOWN | none recovered | `0x0809b6fc` (primitive) | `sav-01` logical block 63: `64 94 00 00 00 00 00 00` (raw `00 00 00 00 00 00 94 64`); `sav-00`: `0xFF` | `UNKNOWN` | Last EEPROM block. `0x64`=100 decimal invites a "percent/volume" guess; `0x9464` as `u16_le` (37988) is implausible as a small counter, favoring two separate bytes or a packed field. No second observation; no claim made. |

### Field-map notes

1. **No field could be assigned a RAM mirror or writer function.** This is a corpus gap (Section 3.4), not an oversight: the report deliberately leaves those columns empty/`UNKNOWN` rather than attaching the nearest-looking game function.
2. **Record semantics:** the strongest semantic evidence in the whole file is the Record 0→Record 1 delta vector (all 30 deltas in +16..+76). Whatever these `u16`s measure, Record 1 measures the same 30 things at consistently higher values. Snowboarding-context guesses (race times would usually *decrease* when improved; scores/counts increase) weakly favor scores, distances, or accumulated counts over best-times — but this is context reasoning, not evidence, and is labeled `HYPOTHESIS` everywhere.
3. **Update mechanism (inferred from snapshots only):** header + Record 0 are written first (present in the frame-1317 freeze), then Record 1, table, trailer, zero-fill, and tail blocks (present by frame 1351). Whether normal gameplay rewrites the whole image or only dirty blocks cannot be decided from two snapshots of one burst.

---

## 6. Save Fuzzing & Counterfactual Verification Plan

### 6.0 Harness and ground rules

- **Base image:** use `sav-01-f1351.sav` (the only complete save) for all mutations. Keep a pristine copy; every mutation is applied to the **raw** file, remembering that the game reads each 8-byte block reversed — to change a *logical* value, reverse the target block's bytes after editing, or equivalently edit in logical view and re-reverse every block before booting.
- **Reload points:** the paired states bracket the write burst (`sav-01-pre` frame 1317 = complete-save not yet written; `sav-00-post` is the identical state; `gameplay` frame 1553 and `final` frame 1653 show post-save gameplay). For load-path tests, cold-boot (or reset) with the mutated `.sav` attached is the cleanest test, since the recovered reader runs on the load path; in-state reload via emulator save-load with a replaced `.sav` is acceptable if cold boot is unavailable. The packet's cold-reload probe (`save_preserved: true`, `visual_delta_vs_blank_boot: true`) is the control: an unmutated `sav-01` must reproduce that delta before any mutation result is trusted.
- **Checksum repair:** there is **no verified checksum to repair** (Section 4.3). Steps marked "no repair" must be run as-is. The single exception is target F5, which *tests* whether repair is needed: run it once unrepaired and once with each candidate recomputation (sum16/xor/CRC variants from Section 4.3 over the table range) — acceptance only in a repaired variant identifies the algorithm; acceptance in all variants kills the checksum hypothesis for that value.
- **Observables, in priority order:** (1) does the title/file screen treat the save as present or blank? (2) does any displayed number/list change (profile data, course table, options)? (3) does the game rewrite the `.sav` on next save, and which blocks change (diff mutated-loaded-then-resaved vs. mutated input — blocks the game rewrites reveal what it parsed vs. ignored)? (4) RAM watch, if available: the first buffer written by reads from `0x0D000000` DMA is the missing RAM mirror (Section 3.4); logging DMA3 dest addresses during boot directly answers the report's biggest open question, and logging DMA3 *source* addresses during a save identifies the writer's flush loop.

### 6.1 Mutation targets

| ID | Target (raw offset; logical in parens) | Mutation | Checksum repair | Predicted effect if this report is right | What each outcome proves |
|---|---|---|---|---|---|
| F1 | Raw `0x00` (logical magic byte 0, `D`) — edit raw byte `0x07` instead to flip logical byte 0 cleanly | Change one magic character (e.g. logical `D→X`) | No | Save treated as absent/blank: title shows no continue/profile, game behaves as blank boot (`visual_delta` disappears) and likely reformats on next save | Confirms magic is the validity gate. If the save still loads, magic is decorative and validity lives elsewhere (then F5/F8 become primary suspects). |
| F2 | Raw `0x10..0x1F` header reserved (logical zeros) | Set logical `0x10 = 0x01` | No | No visible change if padding | If load fails or behavior changes, the "reserved" span is a real field (flags/version) — re-map it. |
| F3 | Record 0, logical `0x20` (`u16_le[0]` = `0x2F90`) | Set to `0x0000`, then separately to `0xFFFF` | No | Exactly one displayed quantity (same index in whatever list/profile Record 0 feeds) goes to min/max; nothing else changes | Confirms the 30×`u16_le` parse and identifies index 0's meaning from the UI. No change ⇒ records are not read as `u16_le` quantities (try bit-packed reading). Crash/hang ⇒ values are indices/pointers, not quantities — stop and re-map. |
| F4 | Record 1, logical `0x60` (`u16_le[0]` = `0x2FB6`) | Copy Record 0's full 64 bytes over Record 1 | No | The Record-1-fed display becomes identical to Record 0's; delta relationship (Section 5) visible in UI collapses | Confirms Records 0/1 feed parallel displays (two profiles/course sets). If nothing changes, Record 1 may be a derived/cache copy the game regenerates — check by resaving and diffing. |
| F5 | Trailer candidate, logical `0x140` (`0x03F7`; raw bytes `0x146..0x147`) | (a) `0x03F7→0x03F8` unrepaired; (b) same mutation plus each candidate checksum recomputation from 6.0; (c) `→0x0000` | Only in variant (b) | If this value is a checksum: (a) and (c) cause save rejection/blank, (b) with the correct algorithm loads. If it is data: all variants load and at most one display changes | Decisive checksum test. Universal acceptance kills the integrity hypothesis for this field; selective acceptance identifies the exact algorithm and covered range (vary the covered range in follow-ups). |
| F6 | One table template copy, logical `0xA0` (first entry, byte 0 `F8→00`) | Zero the first byte of copy 0 only; separately zero copy 5 only | No | One list item (course/rider slot) blanks or defaults; the position of the affected item reveals the item ordering and whether the stride is 15 (copies are items) or 5 (sub-units are items) | Resolves the table's entry geometry — the report's main structural unknown. Identical effects for copies 0 and 5 would suggest the table is regenerated, not read. |
| F7 | Walking-bit trailer, logical `0x136..0x13A` | Set all to `0xFF`, then all to `0x00` | No | Unlock/flags-style change (items appear/disappear) if this is a bitfield; no change if it is padding/bit-alignment filler | Tests the bitfield hypothesis directly. Compare against F6's result to locate where flags actually live. |
| F8 | Tail block 61, logical `0x1E8` (`u32_le 0x00000519`) | Set to `0`, then to `0x00010000` | No | A global counter/option (play time, total distance, volume-like setting) changes if this is a global scalar; no change suggests packed sub-fields | Gives the tail its first semantic anchor. Follow up with single-byte mutations (`0x1E8`, `0x1E9`, …) to split packed fields. |
| F9 | Tail blocks 62–63, logical `0x1F6` (`F0`) and `0x1F8..0x1F9` (`64 94`) | Flip `0xF0→0x00`; separately `0x64→0x65` (+1) | No | Option-screen values (sound, language, difficulty-style settings) move by one step if these are settings bytes | Distinguishes settings bytes from misaligned multi-byte values spanning blocks 61–63 (Section 5 alternative). |
| F10 | Reserved span, logical `0x148` and `0x1E0` | Set both to `0xAA` | No | No effect predicted (pure reserved) | Any load failure here implies hidden fields in the zero span — binary-search the span in 8-byte blocks. Any *display* change identifies a sparse field missed by two-snapshot analysis. |
| F11 (writer hunt) | No file mutation — runtime test | Boot unmutated `sav-01`, trigger an in-game save, log every DMA3 transfer (`0x040000D4` writes) and every access to `0x0D000000`; record source/dest/count and the return address on the stack | n/a | The write burst (cf. frames 1317–1351) shows DMA3 writes *to* `0x0D000000` from a RAM buffer; the caller PC identifies the missing writer and the RAM mirror base in one run | Closes Section 3.4's open chain. If saves occur with **no** DMA3-to-`0x0D000000` traffic, the writer uses a mechanism outside this report's model and Section 3 must be revised. |

### 6.2 Counterfactual controls (run before trusting any mutation result)

1. **Blank control:** boot with an all-`0xFF` 512-byte file, and separately all-`0x00`. Predicted: blank-save behavior in both; whichever the game reformats first (diff the post-boot `.sav`) reveals the format order and confirms the Section 2.3 write-order reading.
2. **Transplant control:** splice `sav-01` blocks 0–11 onto an erased file (rest `0xFF`) — this reconstructs the `sav-00` state from parts. Predicted: identical behavior to real `sav-00` on cold boot; if the game accepts header+Record 0 alone, partial-save tolerance is proven and F3/F4 results must be read accordingly.
3. **Block-reversal control:** byte-reverse one *data* block (e.g. raw block at `0x20`) without changing its multiset of bytes. Predicted: the corresponding parsed values scramble (reader is order-sensitive as decompiled). If values are unchanged, the emulator's `.sav` ordering — not the game's — explains the reversal, and the logical-view convention in this report must be inverted (the field *contents* would still stand, byte-swapped per block).
4. **No-op resave control:** load unmutated `sav-01`, force a save with no gameplay change, diff the result. Blocks that change anyway are volatile (counters/timers — prime suspects: tail blocks); blocks that never change across all tests are candidates for removal from the "written by game" set (possible emulator artifacts).

### 6.3 What would raise confidence to HIGH

- F11 identifying the writer + RAM mirror, followed by matching its flush order against Section 2.3's snapshot order.
- F5 producing a selective checksum acceptance (algorithm + range identified), or F5/F1 jointly proving magic-only integrity.
- F3/F4/F6 attaching at least one UI-visible meaning to each major region.
Until then, the honest grade remains **MEDIUM**: the transport layer and on-disk layout are verified; the semantics and the write path are not.

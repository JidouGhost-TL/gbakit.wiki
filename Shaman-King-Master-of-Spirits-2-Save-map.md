> **[← Back to Shaman King - Master of Spirits 2](Shaman-King-Master-of-Spirits-2)** · **[Save Data Index](Save-Data)** · Release Key: `B2MP-r0-71a634ec37b85bcc` · Confidence: `MEDIUM`

**Sample save file:** [download `.sav` (32,768 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/shaman-king-master-of-spirits-2/shaman-king-master-of-spirits-2.sav) — raw battery-save dump captured from clean-room emulation.

**Machine-readable format schema:** [save-format.json](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/shaman-king-master-of-spirits-2/save-format.json) (`gbakit-save-research/1`).

# GBA Save Format Report — Shaman King: Master of Spirits 2 (Europe) (En,Fr,De)

Release key `B2MP-r0-71a634ec37b85bcc` · Game code `B2MP` · Header family `B2M` · Community `comm-014`
ROM SHA-256 `71a634ec37b85bccdde4e70bf5352d4d13bee34a21bdc3cefe721e8b748e1ec8`

Clean-room basis: only `saves/*.sav`, `ghidra/decompiled.c` (102 functions), `ghidra/save_related_functions.c`, `ghidra/callgraph.json`, and standard GBA hardware addresses. No external game-specific sources were used.

## 1. Executive Summary & Overall Confidence

**Overall confidence: MEDIUM.**

Proven by both decompiled code and `.sav` bytes (`CONFIRMED_VERIFIED`):

- Media is plain byte-addressed SRAM at `0x0E000000`, 32 KiB (`SRAM 256K`), fill `0xFF`, no SDK save tag string in the corpus metadata.
- Layout is 3 slots × 4 identical copies × 908 bytes (`0x38C`), slot stride `0xE30` (3632 bytes), total used `0x2A90` (10896 bytes).
- Header is 2 bytes: magic `0x0D` at block `+0`, slot index at block `+1`.
- Integrity is a complemented 16-bit word sum: stored `u16le` at block `+0x388` equals `~sum16` of the 452 `u16le` words at block `+0x000..+0x387`. This matches all 12 copies in `cap-01-future-1.sav` and correctly fails on the blank `cap-00-future-0.sav`.
- The writer, reader, default-initialiser, save-all orchestrator, and its sole traced entry caller form a complete chain (Section 3).

Static-only (`CONFIRMED_STATIC` / `HYPOTHESIS`):

- A sub-structure at block `+0x204` (inferred from `FUN_0800c4a8` pointer-index arithmetic matching seven default values in the `.sav`; the pointer literal itself is an unresolved `_DAT_*` placeholder in `decompiled.c`).
- Attribution of the defaults at block `+0x088`, `+0x090`, `+0x0A0`, `+0x0A3`, `+0x0A5` among several candidate writes whose `_DAT_*` offsets Ghidra did not resolve.

Open / unknown:

- Exact EWRAM/IWRAM base address of the in-RAM save struct (unresolved literal-pool pointers; block-relative offsets are proven because the block is copied verbatim).
- Semantic names of gameplay fields. The only non-blank sample is a freshly default-initialised save: its three slots differ only in byte `+1` and the checksum. There is no progressed-gameplay sample, so no field can be named from observed gameplay values.
- Trigger semantics of the top caller `FUN_08057078` (no callers in `callgraph.json`; jumptable-driven).

Why not HIGH: the geometry, header, and checksum are fully verified, but field semantics and the RAM base rest on unresolved `_DAT_*` literals and a single default-state sample.

## 2. Physical Media, Slot Geometry & Redundancy

| Property | Value | Evidence |
|---|---|---|
| Media kind | SRAM (`sram`) | Writer computes `param_1 * 0xE30 + 0x0E000000` in `FUN_0800c5cc`; `0x0E000000` is the GBA SRAM window. `FUN_08098920` is a plain byte copy; no Flash `0x5555/0x2AAA` command sequence and no EEPROM DMA3 serial bitstream appears in any save-path function |
| Total size | 32768 bytes | Both `.sav` files are 32768 bytes; PACKET media `SRAM 256K` |
| SDK tags | none | PACKET: `SDK Save Tags in ROM: none detected`; `ascii_magic_strings: []` |
| Fill byte | `0xFF` | Blank sample is entirely `0xFF`; unused tail of the populated sample is `0xFF` |
| Used range | `0x0000..0x2A8F` (10896 bytes) | 3 slots × `0xE30`; matches the single active range `0x0000..0x2A90` in `hexdump_and_diffs.txt` |
| Unused tail | `0x2A90..0x7FFF` (21872 bytes) | Never addressed by traced code (max address is slot 2, copy 3, end `0x2A90`); `0xFF` in both samples |

Slot geometry (offsets are `.sav` file offsets; SRAM address = `0x0E000000 + offset`):

| Slot | Base offset | Copies (base offsets) | Copy size | Slot stride |
|---|---|---|---|---|
| slot_0 | `0x0000` | `0x0000`, `0x038C`, `0x0718`, `0x0AA4` | `0x38C` (908) | `0xE30` (3632) |
| slot_1 | `0x0E30` | `0x0E30`, `0x11BC`, `0x1548`, `0x18D4` | `0x38C` | `0xE30` |
| slot_2 | `0x1C60` | `0x1C60`, `0x1FEC`, `0x2378`, `0x2704` | `0x38C` | `0xE30` |

Redundancy and selection rule:

- Each slot holds 4 byte-identical copies of one 908-byte block. In the populated sample, all copies within a slot are byte-identical (verified by direct comparison), and the three slots differ only at byte `+1` (slot index) and the checksum word that covers it.
- Writer `FUN_0800c5cc` writes the same RAM block to all 4 copies sequentially (`dst += 0x38C` per iteration) and verifies each with `FUN_08098990`, recording success if any copy verifies.
- Reader `FUN_0800c654` tries copies in order 0, 1, 2, 3. The first copy passing all three checks wins: byte `+0 == 0x0D`, stored checksum equals recomputed `~sum16`, and byte `+1 < 3`. There is no generation, sequence, or newest-copy comparison; identical copies make order irrelevant in practice.
- If all 4 copies fail, the reader calls the default-initialiser `FUN_0800c4a8` on the RAM block. The block is only persisted when the caller subsequently runs the writer.
- No generation/sequence counter exists in the format. The only candidate byte, block `+2`, is a clamped `0..4` value overwritten by `FUN_080563ac` on every save (Section 3), not an incrementing counter.
- The reader validates byte `+1 < 3` but never compares it against the requested slot index. A block stamped with another slot's index is predicted to be accepted in this slot (fuzzing target in Section 6).

## 3. Save Writer, Reader & Caller-Chain Architecture

Addressing note: Ghidra left the literal-pool pointers (`_DAT_0800c57c`, `_DAT_0800c650`, `_DAT_0800c6c4`, `_DAT_080563dc`, and similar) as unresolved placeholders throughout `decompiled.c`. Function addresses, constants, structure sizes, and block-relative offsets below are read directly from the decompiled bodies; absolute RAM addresses are honestly reported as unknown. Because the low-level drivers copy the RAM block verbatim, every block-relative offset equals the `.sav` offset within a copy.

### Low-level hardware I/O drivers

| Function | Role | Behaviour |
|---|---|---|
| `FUN_08098920` at `0x08098920` | SRAM write | Byte-copy loop `*dst++ = *src++` for `len` bytes after setting a WAITCNT-style register (`*_DAT & mask \| 3`). Called by `FUN_0800c5cc` with `len = 0x38C`, source = RAM block, destination = SRAM. This is the only SRAM write primitive in the save path; no Flash unlock sequence exists |
| `FUN_080988bc` at `0x080988bc` | SRAM read | Sets the same wait register, copies a helper onto the stack and tail-calls `FUN_08098a38`. Called by `FUN_0800c654` with source = SRAM, destination = RAM block, `len = 0x38C`. The stack trampoline is a Ghidra-opaque, jumptable-terminated wrapper; its read semantics are fixed by the caller contract and by the populated `.sav` matching the RAM-side defaults |
| `FUN_08098990` at `0x08098990` | SRAM verify/compare | Same trampoline shape as `FUN_080988bc`. Called by `FUN_0800c5cc` immediately after each write with the same arguments; the writer treats return value `0` as "this copy verified" |
| `FUN_080008a0` at `0x080008a0` | Zero-fill (DMA) | Programs a DMA-style channel with `0x85000000`/`0x81000000` control patterns and a zero source word. Used by `FUN_0800c4a8` to zero the `0x38C` block and the `0x118`-byte sub-structure. Callers per graph: `0x0800c4a8`, `0x08000c80`, `0x08012180` |

Graph gap (disclosed): `callgraph.json` lists no callees for `FUN_0800c5cc` or `FUN_0800c654`, because `FUN_08098920`, `FUN_08098990`, and `FUN_080988bc` are invoked as unresolved `func_0x…` calls in the decompiled text. Those three edges are mapped from `save_related_functions.c` and the full bodies in `decompiled.c`, not from the graph.

### Serialisation, deserialisation, checksum

| Function | Role | Behaviour |
|---|---|---|
| `FUN_0800c5cc` at `0x0800c5cc` | Serialise + write (save one slot) | Stamps byte `+0 = 0x0D`, byte `+1 = (char)slot`; computes the checksum over the first 452 `u16` words and stores `~sum` at word `0x1C4` (byte `+0x388`); writes and verifies all 4 copies at `0x0E000000 + slot*0xE30 + copy*0x38C` |
| `FUN_0800c654` at `0x0800c654` | Deserialise + validate (load one slot) | For each copy in order: read `0x38C` bytes into the RAM block; if byte `+0 == 0x0D`, recompute `~sum16` and compare against the stored word; accept only if it matches and byte `+1 < 3`. If no copy is accepted, call `FUN_0800c4a8`. The found/not-found result is returned through an unrecovered jumptable continuation (state-machine style) |
| `FUN_0800c4a8` at `0x0800c4a8` | Default-initialise RAM block | Zeroes the `0x38C` block and a `0x118` sub-structure via `FUN_080008a0`; preserves byte `+2` clamped to `<= 4` (else `0`); writes the defaults mapped in Section 5, including the `+0x204` sub-structure values (`0x78`×3, `0x50`×2, `u32 1000`, `0x4000`, `0x0F`, `4`, `0xFF`, `2`); calls the bit-setter `FUN_08036978(0x4C)` and `FUN_08036978(1)`, the global writer `FUN_08036a18`, and finishes with `FUN_0800c428(0x14)`, `FUN_0800c34c(0)`, `FUN_0800c39c(1,1)` |
| `FUN_08036978` at `0x08036978` | Bit-setter | Sets one bit in a bitfield indexed by its argument (`0x4C` = 76 and `1` during default-init). A plausible writer of sparse flag bits, but its target base is an unresolved `_DAT_*` pair, so no `.sav` offset is attributed to it |
| `FUN_08036a18` at `0x08036a18` | Global defaults | Writes `0x4C`, `1`, `0x68` to three unresolved global addresses. Candidates for the observed defaults at block `+0x0A0`/`+0x0A5`; attribution unresolved |

### Orchestrator and entry caller — every traced caller

Caller mapping method: start from the two MMIO seeds in `save_related_functions.c`, take 2-hop callers and 1-hop callees from `callgraph.json`, then read each body in `decompiled.c` to confirm the call is a direct `FUN_…(...)` invocation (not a jumptable artefact) and to record which RAM fields it mutates before the flush.

| Chain | Trigger and RAM mutations before flush |
|---|---|
| `FUN_08057078` (`0x08057078`, no callers in graph) → `FUN_080563ac` | Top of the traced graph; a per-frame/menu-style handler. When flag bit 0 of `*_DAT_08057110` is set it calls `FUN_080563ac(*pbVar2)`, where the byte at `_DAT_08057108` has been clamped (`> 0x80 → 2`, `> 2 → 0`), then copies that byte to `_DAT_08057114 + 2` and calls `FUN_0800d940`. Bit-1 branches and the clamped-byte selection (direction input handling at the top of its body) indicate a menu/save prompt context; exact UI semantics are unknown |
| `FUN_080563ac` (`0x080563ac`) → `FUN_0800c654` then `FUN_0800c5cc`, for slot = 0, 1, 2 | Save-all orchestrator and the only caller of both save primitives. Clamps its parameter to `0..4`. Per slot: load-or-default-init the RAM block, write `*(RAM + 2) = clamped_param`, then serialise. Net effect on the `.sav`: every save rewrites all 3 slots and overwrites byte `+2` of every slot with the same `0..4` value (observed `0` in the populated sample) |
| `FUN_0800c654` → `FUN_0800c4a8` | Only on total validation failure for that slot (all 4 copies bad). Mutates the whole RAM block to defaults (below) before the orchestrator's writer persists it |
| `FUN_0800c4a8` → `FUN_080008a0` (×2) | Zeroes `0x38C` at the block base and `0x118` at the sub-structure pointer before defaults are written |
| `FUN_0800c4a8` → `FUN_0800c428(0x14)` → `FUN_0800b330`, `FUN_0800bbb8` | Maps `0x14` to the "else" branch (value `1`), writes a `char` at `struct + DAT_0800c46c` (`param - 0x14 = 0` path in the callee's own convention), then runs the derived-stat recomputation `FUN_0800bbb8` |
| `FUN_0800c4a8` → `FUN_0800c34c(0)` → `FUN_0800bbb8` | Writes its argument byte at `struct + DAT_0800c398`, sets `*(struct + 0x26C) = (old & 0xCF) \| 8` (consistent with the observed default byte `0x08` at block `+0x26C`), runs `FUN_0800bbb8`, and conditionally zeroes bytes at `+0xCC`/`+0xCD` |
| `FUN_0800c4a8` → `FUN_0800c39c(1,1)` → `FUN_0800b564`, `FUN_0800bbb8` | Dispatches an indexed byte write through `FUN_0800b564`, sets `*(struct + 0x68) = (old & 0xCF) \| 8`, runs `FUN_0800bbb8`, and conditionally zeroes two bytes via `DAT_0800c3fc` |
| `FUN_0800c34c` / `FUN_0800c39c` / `FUN_0800c428` → `FUN_0800bbb8` (`0x0800bbb8`) | A large derived-stat recomputation over the save RAM struct (reads the bitflags at struct `+0x318`, flags at `+0x224`/`+0x228`, dispatches through `FUN_0800b9cc` and `FUN_0800bb48`). It is not an I/O driver; it explains several default bytes in the `+0x204` sub-structure that have no direct write in `FUN_0800c4a8` (for example `+0x20E = 10`). Its struct base is an unresolved `_DAT_*`, so per-offset attribution inside it is not claimed |

No other function in the 102-function decompilation calls `FUN_0800c5cc`, `FUN_0800c654`, or `FUN_0800c4a8`: `callgraph.json` gives each exactly the callers listed above, and a text search of `decompiled.c` confirms there are no additional direct call sites.

## 4. Magic Signatures & Checksum / Integrity Algorithm

### Magic

- One magic only: byte `0x0D` at block offset `0`. The writer stamps it (`*(undefined1 *)_DAT_0800c650 = 0xd;`) and the reader tests it (`(char)*puVar1 == '\r'`). It is not ASCII. There is no multi-byte signature and no SDK tag.
- Verified in sav: `0x0D` at every copy base of the populated file (`0x0000, 0x038C, 0x0718, 0x0AA4, 0x0E30, …`); `0xFF` everywhere in the blank file.

### Checksum formula

```
sum16   = ( Σ block_u16le[i]  for i in 0 .. 451 ) mod 65536     # bytes 0x000..0x387
stored  = (~sum16) & 0xFFFF                                     # u16le at byte 0x388
accept  = (stored == (~recomputed_sum16) & 0xFFFF) and block[0] == 0x0D and block[1] < 3
```

- Algorithm class: `sum16_le` with ones'-complement storage (bitwise NOT of the wrapping 16-bit sum). No seed, no XOR key, no CRC, little-endian words.
- Covered range: block bytes `0x000..0x387` inclusive (452 words). Stored at block bytes `0x388..0x389`. Block bytes `0x38A..0x38B` are copied but neither covered nor stored.
- Decompiled proof (writer, `FUN_0800c5cc` in `decompiled.c`): the loop `for (; psVar5 < psVar3; psVar5++) uVar2 += *psVar5;` runs from the base to `base + 0x1C4` words, then `_DAT_0800c650[0x1C4] = ~uVar2;`. The reader (`FUN_0800c654`) repeats the identical sum and compares `*puVar6 == (ushort)~uVar3`.

### Python verification output

Run in this workspace with Python `struct` against the real binaries (script: sum 452 `<H` words from each copy, compare `(~sum) & 0xFFFF` to the stored word). Full output:

```
saves/cap-00-future-0.sav  sha256=2d864c0b789a43214eee8524d3182075125e5ca2cd527f3582ec87ffd94076bc
 slot0 copy0 @0x0000 magic=0xFF idx=255 byte2=255 sum=0xFE3C ~sum=0x01C3 stored=0xFFFF match=False
 ... (all 12 copies identical: blank media correctly fails magic and checksum)
saves/cap-01-future-1.sav  sha256=29b8b516bc3b307831450aafddae1de77d92ae6299670fbaa66e645276e3421b
 slot0 copy0 @0x0000 magic=0x0D idx=0 byte2=0 sum=0xC27E ~sum=0x3D81 stored=0x3D81 match=True
 slot0 copy1 @0x038C magic=0x0D idx=0 byte2=0 sum=0xC27E ~sum=0x3D81 stored=0x3D81 match=True
 slot0 copy2 @0x0718 magic=0x0D idx=0 byte2=0 sum=0xC27E ~sum=0x3D81 stored=0x3D81 match=True
 slot0 copy3 @0x0AA4 magic=0x0D idx=0 byte2=0 sum=0xC27E ~sum=0x3D81 stored=0x3D81 match=True
 slot1 copy0 @0x0E30 magic=0x0D idx=1 byte2=0 sum=0xC37E ~sum=0x3C81 stored=0x3C81 match=True
 slot1 copy1 @0x11BC magic=0x0D idx=1 byte2=0 sum=0xC37E ~sum=0x3C81 stored=0x3C81 match=True
 slot1 copy2 @0x1548 magic=0x0D idx=1 byte2=0 sum=0xC37E ~sum=0x3C81 stored=0x3C81 match=True
 slot1 copy3 @0x18D4 magic=0x0D idx=1 byte2=0 sum=0xC37E ~sum=0x3C81 stored=0x3C81 match=True
 slot2 copy0 @0x1C60 magic=0x0D idx=2 byte2=0 sum=0xC47E ~sum=0x3B81 stored=0x3B81 match=True
 slot2 copy1 @0x1FEC magic=0x0D idx=2 byte2=0 sum=0xC47E ~sum=0x3B81 stored=0x3B81 match=True
 slot2 copy2 @0x2378 magic=0x0D idx=2 byte2=0 sum=0xC47E ~sum=0x3B81 stored=0x3B81 match=True
 slot2 copy3 @0x2704 magic=0x0D idx=2 byte2=0 sum=0xC47E ~sum=0x3B81 stored=0x3B81 match=True
```

Result: **12/12 copies verified** on the populated sample; **0/12** on the blank sample, as required. The per-slot sum increments by exactly `0x100` per slot because byte `+1` (the high byte of word 0) carries the slot index — an independent cross-check that the covered range and word size are correct.

## 5. Complete Field Map Table

Offsets are within one 908-byte copy (add the copy base from Section 2 for file offsets). `RAM Mirror Addr` is `null` in `save-format.json` for every field: the RAM struct base is an unresolved `_DAT_*` pointer, but the block is copied verbatim, so the RAM offset equals the file offset within the copy. Observed values are from slot 0, copy 0 of the populated sample unless noted; the blank sample is `0xFF` at every offset.

| Offset (hex) | Size | Type / Endianness | RAM Mirror Addr | Writers / Callers | Readers | Observed Values in .sav | Confidence | How Mapped & Updated |
|---|---|---|---|---|---|---|---|---|
| `0x000` | 1 | u8 | unresolved `_DAT_0800c650` base +0 | `FUN_0800c5cc` | `FUN_0800c654` | `0x0D` (all 12 copies); `0xFF` blank | CONFIRMED_VERIFIED | Writer stamps `0x0D`; reader requires `'\r'`. Stamped before checksum, so it is covered |
| `0x001` | 1 | u8 | base +1 | `FUN_0800c5cc` (from `FUN_080563ac` loop index) | `FUN_0800c654` | `0, 1, 2` by slot; identical across copies | CONFIRMED_VERIFIED | Writer stamps slot index; reader only checks `< 3`, never equality with the requested slot |
| `0x002` | 1 | u8 | base +2 | `FUN_080563ac`; preserved by `FUN_0800c4a8` | none on load | `0x00` everywhere in populated sample | CONFIRMED_STATIC | Orchestrator clamps its parameter to `0..4` and writes it here before every flush; default-init preserves the old value clamped to `<= 4` (else `0`). A mode/cursor value, not a counter |
| `0x003` | 389 (`0x185`) | bytes | base +3 | none resolved | `FUN_0800c654` (as part of block) | all `0x00` | UNKNOWN | Zero in the default-state sample; no resolved writer offset in the traced chain (unresolved `_DAT_*` writes cannot be placed here honestly). Gameplay fields are expected here in a progressed save |
| `0x088` | 2 | u16_le | base +0x88 | `FUN_0800c4a8` (candidate) | none resolved | `9` | HYPOTHESIS | Default-init contains a `\|= 9` write via unresolved `DAT_0800c58c`; the value 9 is observed, the offset attribution is not provable from the text |
| `0x090` | 2 | u16_le | base +0x90 | `FUN_0800c4a8` (candidate) | none resolved | `2` | HYPOTHESIS | Several `\|= 2` / `= 2` writes exist in default-init via unresolved offsets; attribution unresolved |
| `0x0A0` | 2 | u16_le | base +0xA0 | `FUN_0800c4a8` / `FUN_08036a18` (candidates) | none resolved | `0x004C` (76) | HYPOTHESIS | `FUN_08036978(0x4C)`, a `u16 0x4C` write via `DAT_0800c590`, and `FUN_08036a18` writing `0x4C` are all candidates; Ghidra did not resolve which lands here |
| `0x0A2` | 2 | bytes | base +0xA2 | `FUN_0800c4a8` (candidate) | none resolved | `00 FF` (byte `0x0A3 = 0xFF`) | HYPOTHESIS | Two `0xFF` writes exist in default-init via unresolved offsets (plus one placed at `0x306` below); one of them lands here |
| `0x0A4` | 2 | bytes | base +0xA4 | `FUN_0800c4a8` / `FUN_08036a18` (candidates) | none resolved | `00 68` (byte `0x0A5 = 0x68`) | HYPOTHESIS | `0x68` is written both via `DAT_0800c588` in default-init and by `FUN_08036a18`; attribution unresolved |
| `0x0A6` | 350 (`0x15E`) | bytes | base +0xA6 | none resolved | block copy only | all `0x00` | UNKNOWN | Gap between the header defaults and the inferred `0x204` sub-structure; no resolved writer |
| `0x204` | 2 | u16_le | base +0x204 (sub-structure +0) | `FUN_0800c4a8` | block copy only | `120` (`0x78`) | CONFIRMED_STATIC | `puVar1[0] = 0x78` under the inferred sub-structure base `block+0x204` (see note below) |
| `0x206` | 2 | u16_le | sub-structure +2 | `FUN_0800c4a8` | block copy only | `120` | CONFIRMED_STATIC | `puVar1[1] = 0x78` |
| `0x208` | 2 | u16_le | sub-structure +4 | `FUN_0800c4a8` | block copy only | `120` | CONFIRMED_STATIC | `puVar1[2] = 0x78` |
| `0x20A` | 2 | u16_le | sub-structure +6 | `FUN_0800c4a8` | block copy only | `80` (`0x50`) | CONFIRMED_STATIC | `puVar1[3] = 0x50` |
| `0x20C` | 2 | u16_le | sub-structure +8 | `FUN_0800c4a8` | block copy only | `80` | CONFIRMED_STATIC | `puVar1[4] = 0x50` |
| `0x20E` | 2 | u16_le | sub-structure +0xA | helper chain `FUN_0800c428`/`FUN_0800c34c`/`FUN_0800c39c` → `FUN_0800bbb8` (candidate) | block copy only | `10` | HYPOTHESIS | No direct `puVar1[5]` write in default-init; plausibly produced by the derived-stat recomputation at the end of default-init |
| `0x212` | 2 | u16_le | sub-structure +0xE | helper chain (candidate) | block copy only | `0x0100` (byte `0x213 = 1`) | HYPOTHESIS | Matches the "second value `1`" pattern of `FUN_08036a18` / `FUN_08036978(1)` only loosely; no resolved writer |
| `0x224` | 2 | u16_le | sub-structure +0x20 | helper chain (candidate) | `FUN_0800bbb8` reads struct `+0x224` flags | `2` | HYPOTHESIS | `FUN_0800bbb8` tests bit 7 of the word at its struct `+0x224`; if its base is the block, this is that word. Base unresolved |
| `0x23C` | 2 | u16_le | sub-structure +0x38 | `FUN_0800c4a8` | block copy only | `0x4000` | CONFIRMED_STATIC | `puVar1[0x1C] = 0x4000` |
| `0x26C` | 1 | u8 (bitflags) | base +0x26C | `FUN_0800c34c` | block copy only | `0x08` | CONFIRMED_STATIC | `FUN_0800c34c` executes `*(base + 0x26C) = (old & 0xCF) \| 8`; the observed `0x08` is exactly the result on a zeroed block. Its struct base being the save block is inferred, not resolved |
| `0x270` | 4 | u32_le | sub-structure +0x6C | `FUN_0800c4a8` | block copy only | `1000` | CONFIRMED_STATIC | `*(undefined4 *)(puVar1 + 0x36) = 1000` (u16-pointer arithmetic, `+0x6C` bytes) |
| `0x276` | 2 | u16_le | sub-structure +0x72 | helper chain (candidate) | block copy only | `2` | HYPOTHESIS | No resolved writer |
| `0x27E` | 2 | u16_le | sub-structure +0x7A | helper chain (candidate) | block copy only | `0x1000` (byte `0x27F = 0x10`) | HYPOTHESIS | No resolved writer; a single set bit (bit 12) |
| `0x2B6` | 2 | u16_le | sub-structure +0xB2 | helper chain (candidate) | block copy only | `0x0100` (byte `0x2B7 = 1`) | HYPOTHESIS | No resolved writer |
| `0x2E8` | 2 | u16_le | sub-structure +0xE4 | `FUN_0800c4a8` | block copy only | `15` (`0x0F`) | CONFIRMED_STATIC | `puVar1[0x72] = 0xF` |
| `0x2EA` | 1 | u8 | sub-structure +0xE6 | `FUN_0800c4a8` | block copy only | `4` | CONFIRMED_STATIC | `*(undefined1 *)(puVar1 + 0x73) = 4` |
| `0x306` | 1 | u8 | sub-structure +0x102 | `FUN_0800c4a8` | block copy only | `0xFF` | CONFIRMED_STATIC | `*(undefined1 *)(puVar1 + 0x81) = 0xFF` |
| `0x30A` | 2 | u16_le | sub-structure +0x106 | helper chain (candidate) | block copy only | `0x0200` (byte `0x30B = 2`) | HYPOTHESIS | The `puVar1[0x8A] = 2` write lands at `0x318`, not here; this `2` has no resolved writer |
| `0x318` | 2 | u16_le | sub-structure +0x114 | `FUN_0800c4a8` | `FUN_0800bbb8` reads struct `+0x318` bitflags (candidate) | `2` | CONFIRMED_STATIC | `*(undefined1 *)(puVar1 + 0x8A) = 2` writes the low byte at `0x318`. Also the last byte of the `0x118`-byte zeroed sub-structure (`0x204 + 0x118 = 0x31C`) |
| `0x31A` | 110 (`0x6E`) | bytes | base +0x31A | none resolved | block copy only | all `0x00` | UNKNOWN | Tail of the checksummed region beyond the sub-structure; no resolved writer |
| `0x388` | 2 | u16_le | base +0x388 | `FUN_0800c5cc` | `FUN_0800c654` | `0x3D81` / `0x3C81` / `0x3B81` by slot | CONFIRMED_VERIFIED | Stored `~sum16`; recomputed on every save and on every load attempt (Section 4) |
| `0x38A` | 2 | bytes | base +0x38A | copied verbatim by `FUN_0800c5cc` | copied by `FUN_0800c654`, never validated | `00 00` | CONFIRMED_STATIC | Inside the copied `0x38C` block but outside both the covered range (`..0x387`) and the stored word (`0x388`) |

Note on the `0x204` sub-structure inference: in `FUN_0800c4a8`, `puVar1` is an `undefined2 *`. Its indexed writes are therefore byte offsets `index × 2` from `puVar1`. Setting `puVar1 = block + 0x204` makes seven independent writes coincide exactly with observed defaults: indices `0,1,2 → 0x78` at `0x204/0x206/0x208`; indices `3,4 → 0x50` at `0x20A/0x20C`; index `0x1C → 0x4000` at `0x23C`; the `u32` at `puVar1 + 0x36` (`+0x6C`) `→ 1000` at `0x270`; index `0x72 → 0x0F` at `0x2E8`; the byte at `puVar1 + 0x73` (`+0xE6`) `→ 4` at `0x2EA`; the byte at `puVar1 + 0x81` (`+0x102`) `→ 0xFF` at `0x306`; the byte at `puVar1 + 0x8A` (`+0x114`) `→ 2` at `0x318`. Seven coincidences on sparse data cannot be chance, but the pointer value itself is an unresolved `_DAT_0800c57c`, so the base is rated `CONFIRMED_STATIC`, not `CONFIRMED_VERIFIED`, and no absolute RAM address is claimed. The `0x118`-byte zero-fill of `puVar1` in the same function spans `0x204..0x31B`, consistent with this being a distinct sub-structure (a character/party-member-like record) inside the save block.

## 6. Save Fuzzing & Counterfactual Verification Plan

Checksum repair procedure for every mutation below that requires it: recompute `sum16` over the mutated copy's bytes `0x000..0x387` as `u16le` words, write `(~sum16) & 0xFFFF` as `u16le` at that copy's `+0x388`, and apply the identical mutated copy to all 4 copies of the target slot unless the mutation says otherwise. Reload by resetting the emulator with the mutated `.sav` in place of `cap-01-future-1.sav` (no paired `.ss` states exist in this workspace — `states/` is empty — so cold-reload is the test path; the PACKET cold-reload probe already shows `save_preserved_on_load: true` with a visual delta). Observe: title/file-select screen state, in-RAM block after load (watch the RAM struct once its base is found, or dump SRAM at `0x0E000000`), and whether a subsequent save rewrites the mutated bytes.

| # | Offset | Mutation | Checksum repair | Predicted observable effect |
|---|---|---|---|---|
| 1 | block `+2` (file `0x002`) | Set byte `+2 = 5` in all copies of slot 0 | Yes | Load still accepted (the reader never validates byte `+2`). After the next save-all, byte `+2` is overwritten by the orchestrator's clamped `0..4` parameter. Confirms byte `+2` is writer-clamped only |
| 2 | block `+1` (file `0x001`) | Set byte `+1 = 3` in all copies of slot 0 | Yes | All copies rejected despite a valid checksum (`byte1 < 3` fails) → `FUN_0800c4a8` default-init runs → slot 0 resets to defaults. Proves byte `+1` range is a hard validity gate |
| 3 | block `+1` (file `0x001`) | Set byte `+1 = 1` in slot 0's copies (index mismatch) | Yes | Predicted **accepted**: the reader checks `< 3`, never `== requested slot`. Acceptance falsifies any per-slot index binding; rejection would reveal a check Ghidra's jumptable recovery hid |
| 4 | block `+0` (file `0x000`) | Set magic `0x0D → 0x0C` in copy 0 of slot 0 only | Yes | Copy 0 skipped, copy 1 loads, no visible change. Then corrupt all 4 magics → default-init + re-save. Proves copy-order fallback |
| 5 | block `+0x388` (file `0x388`) | Flip one bit in the stored checksum of copy 0 only | No (this is the mutation) | Copy 0 rejected, copy 1 loads silently. Proves validation is per-copy, not per-slot |
| 6 | block `+0x38A` (file `0x38A`) | Set tail bytes to `0xDEAD` in all copies | No | Predicted zero effect on load and gameplay: the tail is copied but is outside the checksum and never validated. Any effect falsifies the tail-padding conclusion |
| 7 | block `+0x204` (file `0x204`) | Set sub-structure `u16 = 999` (default `120`) in all copies of slot 0 | Yes | If live, the corresponding in-game quantity (stat-like; written by `puVar1[0] = 0x78`) shows `999` for slot 0 after load. No change ⇒ the field is default-only/dead |
| 8 | block `+0x270` (file `0x270`) | Set `u32 = 1` (default `1000`) in all copies of slot 0 | Yes | Observable change in whichever quantity defaults to `1000` (currency/score-like) if live; identifies the field semantically |
| 9 | slot 1 region (file `0x0E30`, 3632 bytes) | Zero the entire slot 1 (all 4 copies), leave slots 0/2 intact | No | Slot 1's magic fails (`0x00 ≠ 0x0D`) → slot 1 alone default-inits on the next save-all; slots 0/2 load normally. Proves per-slot independence and the `0xE30` stride |
| 10 | unused tail (file `0x2A90`, 16 bytes) | Write `0x0D` + pattern at `0x2A90` | No | Predicted no effect: traced code never addresses `≥ 0x2A90`. Any effect falsifies the 3-slot geometry |
| 11 | block `+0x88` (file `0x088`) | Set `u16 = 0` in all copies of slot 0 (default `9`) | Yes | Screens for whether the `9` is a count of unlocked items/spirits (the `FUN_08036978` bit-setter context): a changed gallery/count display identifies it; no change keeps it `HYPOTHESIS` |

Negative control for all tests: the blank `cap-00-future-0.sav` (all `0xFF`) must boot to the same default state as mutation #2/#9's default-init outcome; the PACKET probe (`reverted_to_blank_boot: false`, `save_preserved_on_load: true`) is the reference behaviour.

## Appendix: Method and Limitations

- All geometry, checksum, and observed-value claims were computed directly from the two `.sav` binaries with Python in this workspace; the checksum output in Section 4 is the verbatim result.
- All function claims were read from the bodies in `decompiled.c` and cross-checked against `callgraph.json`. The one graph gap (the three `func_0x…` driver edges) is disclosed in Section 3.
- Hard limitations: `_DAT_*` literal-pool values are unresolved placeholders in the provided decompilation, so absolute RAM addresses and several default-write attributions cannot be proven from this corpus; every such claim above is rated `CONFIRMED_STATIC`, `HYPOTHESIS`, or `UNKNOWN` accordingly. No progressed-gameplay `.sav` exists in the corpus, so field semantics beyond defaults are unknowable from this packet alone.

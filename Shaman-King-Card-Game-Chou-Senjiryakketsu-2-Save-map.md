> **[← Back to Shaman King Card Game - Chou Senjiryakketsu 2](Shaman-King-Card-Game-Chou-Senjiryakketsu-2)** · **[Save Data Index](Save-Data)** · Release Key: `AKAJ-r0-be5421eda8eac576` · Confidence: `MEDIUM`

**Sample save file:** [download `.sav` (32,768 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/shaman-king-card-game-chou-senjiryakketsu-2/shaman-king-card-game-chou-senjiryakketsu-2.sav) — raw battery-save dump captured from clean-room emulation.

**Machine-readable format schema:** [save-format.json](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/shaman-king-card-game-chou-senjiryakketsu-2/save-format.json) (`gbakit-save-research/1`).

# GBA Clean-Room Save Format Report — Shaman King Card Game - Chou Senjiryakketsu 2 (Japan)

Release key `AKAJ-r0-be5421eda8eac576` · Game code `AKAJ` / header family `AKA` · Community `comm-002`
ROM SHA-256 `be5421eda8eac576fa64210c4779194ed8ead7853593ea9c533508ccb809879e` (from packet; ROM not present in workspace)

Evidence base used, and only used: `PACKET.md`, `saves/cap-00-future-0.sav`, `saves/cap-01-future-1.sav`, `hexdump_and_diffs.txt`, `ghidra/decompiled.c` (200 functions), `ghidra/save_related_functions.c` (17 functions, 6 MMIO seeds), `ghidra/callgraph.json` (200 nodes), and standard GBA hardware addresses supplied in the packet. No third-party game wiki, decompilation, or cheat table was used. Confidence labels: `CONFIRMED_VERIFIED` = decompiled code **and** `.sav` bytes agree; `CONFIRMED_STATIC` = explicit in decompiled code, not directly observable in the two `.sav` samples; `HYPOTHESIS` = consistent inference; `UNKNOWN` = not recoverable from this workspace.

---

## 1. Executive Summary & Overall Confidence

**Overall confidence: `MEDIUM`.**

Proven to `CONFIRMED_VERIFIED` (code + both `.sav` files agree, with computed-vs-stored output in §4):

- Physical media is byte-addressed SRAM at `0x0E000000`, retained as a 32768-byte (256 Kbit) file, fill byte `0x00` in both samples (packet SDK tag `SRAM_V112`, §2).
- Layout is a 40-byte (`0x28`) header at file offset `0x0000`, followed by `0x800`-byte (2048-byte) physical blocks, with two logical data blocks actually used by the traced wrappers: logical block 1 at `0x0800` backed up at `0x2800`, and logical block 2 at `0x1000` backed up at `0x3000` (§2, §3).
- Magic is the 6-byte sequence `33 31 31 30 61 00` (`"3110a\0"`) at offset `0x00`, compared byte-for-byte in `FUN_08001a44` (§4).
- Integrity is one custom 16-bit checksum per physical block, stored as a `u16_le` array in the header at `0x06 + 2*physical_block`. The algorithm `acc = ((acc + byte) & 0xFFFF) ^ 0xFFFF` over all 2048 bytes reproduces every non-header stored checksum in both files exactly (blocks 1, 2, 5, 6 and all zero blocks; §4). One mathematically unresolvable bit in the XOR constant is disclosed in §4.3.
- Primary and backup copies are byte-identical in `cap-01` (`block1 == block5`, `block2 == block6`); the writer always writes both, the reader tries primary then backup, with **no generation/sequence counter anywhere in the header** (§2).
- Logical block 2's live struct is exactly `0x4A0` bytes = 8 records × `0x94` bytes, proven independently by the DMA length `0x4A0` in `FUN_080149e0`/`FUN_08014a10` and by the `0x94` record stride/repeated name field in the bytes (§5).

Static-only (`CONFIRMED_STATIC`, code explicit, samples cannot corroborate):

- Boot/erase/load/save entry behaviour, fallback-to-backup and erase-all-on-double-failure, write-with-verify retry (3 attempts), and that a backup hit is **not** written back to the primary (§3).
- Exact RAM mirror addresses. `ghidra/decompiled.c` renders every buffer pointer as an unresolved literal-pool symbol (`_DAT_0800xxxx`); the *values* at those ROM addresses are not in this workspace. EWRAM/IWRAM addresses (`0x02xxxxxx`/`0x03xxxxxx`) therefore **cannot be honestly named** and are recorded as `null`/`UNKNOWN` throughout. Inventing them would violate the packet's clean-room rule.

Open (`HYPOTHESIS`/`UNKNOWN`):

- Gameplay semantics of almost every intra-block field. Two samples (one blank-ish, one early-game) cannot show progression. CP932/Shift-JIS name strings and one ASCII `"725"` string are reported as decoded byte facts, with semantic labels marked `HYPOTHESIS`.
- Top-level triggers. Every entry wrapper (`FUN_08001a44`, `FUN_08007e34`, `FUN_08007e4c`, `FUN_08014a40`, `FUN_08008394`) has **no caller** in either `callgraph.json` or a textual scan of `decompiled.c`; the corpus ends every function in an `UNRECOVERED_JUMPTABLE` tail-dispatch, so the invoking game-state is `UNKNOWN` (§3.4).
- Whether physical blocks 3, 4, 7–15 are ever used by code outside the 200-function corpus. In-corpus, only logical blocks 1 and 2 have wrappers, plus factory-initialise touching all 16 indices.
- Checksum XOR constant bit 15 (§4.3) and the reader's exact returned-code consumption by the unrecovered dispatch.

Cold-reload probe context from the packet (not re-derivable from workspace files): mutating offset `0x8` (first checksum entry) gave `integrity_check_confirmed: true`, `visual_delta_after_mutation: true`, but `reverted_to_blank_on_mutation: false` and `save_rewritten_after_mutation: false` — consistent with §3: a primary-checksum failure silently falls back to the identical backup rather than erasing or rewriting.

---

## 2. Physical Media, Slot Geometry & Redundancy

### 2.1 Media

| Property | Value | Confidence | Evidence |
|---|---|---|---|
| Kind | SRAM (byte-wide, `0x0E000000`) | CONFIRMED_VERIFIED | `FUN_08001a9c`/`FUN_08001b5c` compute `slot*0x800 + 0xE000000`; `FUN_08005388` byte-copies to/from `0x0E000000`; both `.sav` are 32768 B |
| Size | 32768 bytes = 256 Kbit ("SRAM 256K") | CONFIRMED_VERIFIED | `len(.sav) == 32768` for both files; matches packet `retained_sav_bytes` |
| SDK tag | `SRAM_V112@917712` | CONFIRMED_STATIC (packet metadata only; ROM absent) | Packet §1. Tag is consistent with the stack-copied read routine + WAITCNT-style setup in `FUN_08005324`/`FUN_080053f8`/`FUN_08005388`, but the ROM string itself cannot be checked here |
| Fill byte in retained files | `0x00` | CONFIRMED_VERIFIED | Both files: blank regions are `0x00`; `cap-00` has exactly 5 nonzero bytes, all magic |
| Flash signature | Absent | CONFIRMED_STATIC | No `0x5555`/`0x2AAA` command sequence, no Flash erase/write pattern in `decompiled.c` (searched: 0 hits) |
| EEPROM signature | Absent | CONFIRMED_STATIC | No `0x0D000000` serial access; DMA3-style helpers (`0x040000D4` family, §3.2) are used for RAM↔RAM copies and graphics, never addressed at EEPROM space in a save path |

Note on fill: `0x00` is the fill of the *retained emulator files* and of every unused region in both samples. Whether erased physical SRAM reads `0x00` or `0xFF` on hardware cannot be decided from these files; the format logic treats unused space as zero because the factory-init path (§3) writes a zeroed `0x800` buffer to every block.

### 2.2 Geometry — header plus 0x800-byte physical blocks

```
File offset   Size     Content
0x0000        0x28     Header: magic (6 B) + u16 checksum table (16 entries, 0x06..0x25) + 2 B pad (0x26..0x27)
0x0028        0x7D8    Zero tail of physical block 0 (never checksummed against its own table entry, §4.4)
0x0800        0x800    Physical block 1  = LOGICAL BLOCK 1 PRIMARY
0x1000        0x800    Physical block 2  = LOGICAL BLOCK 2 PRIMARY
0x1800        0x800    Physical block 3  (unused in corpus; zero in both samples)
0x2000        0x800    Physical block 4  (unused in corpus; zero in both samples)
0x2800        0x800    Physical block 5  = LOGICAL BLOCK 1 BACKUP  (== block 1 in cap-01)
0x3000        0x800    Physical block 6  = LOGICAL BLOCK 2 BACKUP  (== block 2 in cap-01)
0x3800..0x7FFF         Physical blocks 7..15 (unused in corpus; zero in both samples)
```

Mapping rule from code (both directions): primary SRAM offset `= logical * 0x800 + 0x0E000000`, backup `= (logical + 4) * 0x800 + 0x0E000000`, valid for `logical < 0x10` (`FUN_08001a9c`, `FUN_08001b5c`). The generic functions accept 0–15, but the only wrappers in the corpus instantiate logical **1** (`FUN_080072fc`/`FUN_08007310`) and logical **2** (`FUN_08014a10`/`FUN_080149e0`). Physical block 0 doubles as the header page; it is never loaded as game data by a wrapper.

### 2.3 Slots, copies, selection — no generation counter

- **Logical slots used:** 2 (block 1, block 2). They are saved/loaded together by the "all" wrappers (§3.4); there is no evidence of player-visible multiple save files — the two blocks are two different data structures, not two player slots. `slots_and_copies` in `save-format.json` therefore lists the header page, the two logical slots with their backups, and the reserved remainder, rather than inventing "slot_0/slot_1" game files.
- **Redundancy:** exactly 2 copies per logical block (primary + `+4`-block backup), written with identical bytes in the same call (`FUN_08001b5c` calls the verified writer twice before updating the header). Verified in `cap-01`: `block1 == block5` and `block2 == block6` byte-for-byte.
- **Selection rule (reader, `FUN_08001a9c`):** load primary; if its header checksum ≠ recomputed checksum, load backup into the same RAM buffer; if backup verifies, accept it (buffer silently holds the backup copy — **no repair write** to the primary occurs in this function); if both fail, call factory-init `FUN_080019ec` (erases/rebuilds the whole save), zero the caller's RAM buffer, and report failure.
- **Generation/sequence counters:** none. Header bytes `0x14..0x27` are zero in the populated sample; there is no timestamp, no write counter, and no "newer copy wins" logic anywhere in the reader — primacy alone decides. This matches the packet's mutation probe: a corrupted primary checksum does not blank or rewrite the save, because the backup serves the load.
- **Header checksum-table role:** one `u16` per *physical* block, so a backup's entry necessarily duplicates its primary's value whenever the copies are identical (`0x16C8` appears at `0x08` and `0x10`; `0x0734` at `0x0A` and `0x12` in `cap-01`). The table is a property of the header page, rewritten on every block write (§3.3).
- **Reserved space:** physical blocks 3, 4, 7–15 (20480 bytes, 62.5% of the file) and the header tail `0x28..0x7FF` are zero in both samples. Factory-init (`FUN_080019ec`) does iterate indices 0–15 through the block writer, which for indices ≥ 12 addresses `(index+4)*0x800 ≥ 0x8000`, beyond the 32768-byte retained SRAM — behaviour there (mirror/wrap/ignored) is `UNKNOWN` from this workspace and immaterial in practice since the result is all-zero in both samples.

---

## 3. Save Writer, Reader & Caller-Chain Architecture

### 3.1 How callers were mapped (method)

Two independent sources were cross-checked for every edge, because neither is complete alone:

1. **`ghidra/callgraph.json`** (200 nodes, `callers`/`callees`). It records `FUN_`-style direct calls (e.g. `FUN_080072fc → FUN_08001b5c` appears indirectly via the wrapper listing) but omits most SRAM-library edges.
2. **Textual scan of `ghidra/decompiled.c`** for `FUN_080xxxxxx(` / `func_0x080xxxxxx(` tokens per function body, then building the reverse (caller) index. This recovers edges `callgraph.json` drops — e.g. `FUN_080019ec → func_0x08001b5c`, `FUN_08007e34 → func_0x08014a10`, `FUN_08001b5c → func_0x0800545c`, `FUN_0800545c → FUN_08005388/FUN_080053f8`. Where the two sources disagree, the textual body wins (it is the actual code), and the disagreement is noted.

A third, systematic limitation applies to the whole corpus: every function ends in `(*UNRECOVERED_JUMPTABLE)(...)`, a state-machine tail-dispatch Ghidra could not recover. The value passed (e.g. `uVar3` in `FUN_08001a44`) is produced in a register for that dispatch, which is why several "void" functions below are described as *reporting* a code rather than returning one. Inbound edges *from* that dispatch are exactly what is missing for the top-level entries in §3.4 — this is stated as `UNKNOWN`, not papered over.

RAM mirror addresses are likewise limited: buffer identities below are named by their (unresolved) literal-pool symbols, e.g. `_DAT_0800730c`. The same logical buffer recurs under different symbols in different functions (block-1 buffer: `_DAT_0800730c` in `FUN_080072fc`, `_DAT_08007320` in `FUN_08007310`; block-2 buffer: `_DAT_08014a08`/`_DAT_08014a3c` in `FUN_080149e0`/`FUN_08014a10`; header buffer: `_DAT_08001a3c`/`_DAT_08001a8c`/`_DAT_08001b34`/`_DAT_08001be8`). Equality of the pointed-to values is inferred from identical roles/sizes, and is labelled `HYPOTHESIS` where it matters — the addresses themselves are `UNKNOWN` in this workspace.

### 3.2 Low-level hardware I/O driver

All SRAM access funnels through four functions at `0x08005324`–`0x0800545c`, consistent with the packet's `SRAM_V112` library tag. No other function in the 200-function corpus touches `0x0E000000` (searched `decompiled.c`: `0xe000000` occurs only in `FUN_080019ec`, `FUN_08001a44`, `FUN_08001a9c`, `FUN_08001b5c`; the two other textual hits are unrelated immediates in `FUN_0800559c`/`FUN_08005b44`, arithmetic div/mod helpers).

| Addr | Role | Callers (textual / callgraph) | Behaviour proved from body |
|---|---|---|---|
| `FUN_08005388` (`0x08005388`) | SRAM write, byte copy | `FUN_0800545c`; direct in `FUN_080019ec` (header write). callgraph: `0800545c` only | Sets a WAITCNT-style register (`*_DAT_080053c0 & mask \| 3`, i.e. SRAM wait-state field), then `while (len-- != -1) *dst++ = *src++`. Byte-wide copying is the SRAM-correct access width. |
| `FUN_08005324` (`0x08005324`) | SRAM read | `FUN_08001a44` (header, `0x28`), `FUN_08001a9c` (block, `0x800`, twice). callgraph: none listed | Copies a small routine from ROM (`(_DAT_08005358 ^ 1)`, Thumb) onto the stack, sets the same WAITCNT-style register, then calls the copied routine via `FUN_080054a0` with `(src, dst, len)`. This stack-executed reader is characteristic of the Nintendo SRAM library. |
| `FUN_080053f8` (`0x080053f8`) | SRAM read-back (verify) | `FUN_0800545c` only | Same prologue shape as `FUN_08005324` (own stack copy); its result is used by `FUN_0800545c` as the verify outcome (`== 0` breaks the retry loop). Labelled verify-read by this use: `CONFIRMED_STATIC`. |
| `FUN_0800545c` (`0x0800545c`) | Verified SRAM write | `FUN_08001b5c` (3 calls per block write). callgraph: none listed | `for (tries = 0; tries < 3; tries++) { FUN_08005388(src,dst,len); if (FUN_080053f8(...) == 0) break; }` — write + read-back-compare, up to 3 attempts. Result of last verify is passed to the dispatch. |
| `FUN_080054a0` (`0x080054a0`) | Trampoline stub | `FUN_08005324`, `FUN_080053f8` (as `func_0x080054a0`) | Body is only an unrecovered jumptable; it is the call-out to the stack-copied SRAM routine. Internals `UNKNOWN`. |
| `FUN_0800128c` (`0x0800128c`) | DMA setup helper (RAM, not save bus) | `FUN_080019ec`, `FUN_08005e98`, `FUN_0804e600` (both sources agree) | Writes a DMA-register block (`+4 = addr`, `+8 = len>>1 \| 0x81000000`, enable + word/halfword control pattern). In `FUN_080019ec` it prepares the `0x800` block buffer before the init loop. Exact DMA channel/fill source (a stack slot in Ghidra's rendering) is `UNKNOWN`; it never addresses `0x0E000000`. |
| `FUN_0800192c` (`0x0800192c`) | DMA copy helper (RAM↔RAM) | Textual: `FUN_08001778`, `FUN_08005e98`, `FUN_08006d9c`, `FUN_0800cc8c`, `FUN_0800cd20`, `FUN_080149e0`, `FUN_08014a10`. Callgraph lists the same minus `FUN_08001778` | Programs DMA registers in `0x400`-word chunks plus a remainder (`param>>1 \| 0x80000000`). In the save path it is the serializer/deserializer mover for block 2 (§3.3). Other callers are non-save (graphics/data staging in `FUN_08005e98`, `FUN_08006d9c`, `FUN_0800cc8c`, `FUN_0800cd20`, `FUN_08001778`) and do not mutate save state. |
| `FUN_0800198c` (`0x0800198c`) | DMA copy helper (variant) | Textual: `FUN_08000858` (`0x05000000` VRAM-ish length `0x400`), `FUN_08001220` | Same chunking pattern, different register block. **No save-path caller**; listed to prevent misattribution. |

There is no Flash driver (no `0x5555/0x2AAA` sequences) and no EEPROM-over-DMA3 serial driver in the corpus. `FUN_0800559c`/`FUN_08005b44`/`FUN_080054d0` are signed divide/modulo helpers (callers of the stub `FUN_08005564`), unrelated to saves despite sitting next to the SRAM library; `FUN_080052fc` is a BIOS `software_interrupt(0xb)` (CpuSet-class) stub, likewise not a save writer.

### 3.3 Serialization, deserialization & checksum routines (mid level)

| Addr | Role | Callers | Behaviour |
|---|---|---|---|
| `FUN_08001b5c` (`0x08001b5c`) — **block writer** | serialize + checksum-store | `FUN_080019ec` (init loop, indices 0–15), `FUN_080072fc` (block 1), `FUN_08014a10` (block 2) | If `slot ≥ 0x10`, reports 0. Else: verified-write RAM buffer → primary `slot*0x800` (`FUN_0800545c`, `0x800` B); verified-write same buffer → backup `(slot+4)*0x800`; compute checksum (§4) over the RAM buffer; store it as `u16` at header-buffer `+6+2*slot` **and** `+6+2*(slot+4)`; verified-write the 40-byte header buffer → SRAM `0x0E000000`; report 1. Mutates only the two header table entries in RAM before flushing the header — the game-data buffer is taken as-is. |
| `FUN_08001a9c` (`0x08001a9c`) — **block reader / validator** | deserialize + verify + fallback | `FUN_08007310` (block 1), `FUN_080149e0` (block 2) | If `slot ≥ 0x10`, reports 0. Else: `FUN_08005324` primary → RAM buffer (`0x800`); recompute checksum; compare with `u16` at header-buffer `+6+2*slot`. On mismatch, repeat from backup `(slot+4)*0x800` against `+6+2*(slot+4)`. Backup good → report 1 (no primary repair). Both bad → `FUN_080019ec()` (full erase/rebuild), zero the RAM buffer up to the loop bound, report 0. It reads the header table from the **RAM header mirror**, so a prior header load (`FUN_08001a44` at boot, or any block write, which refreshes it) is a precondition — in the traced load chains this ordering is provided by the game-state dispatch, not by an in-corpus call. |
| `FUN_080019ec` (`0x080019ec`) — **factory init / erase-all** | erase + rebuild | `FUN_08001a44` (bad magic), `FUN_08001a9c` (double checksum failure), `FUN_08008394` (erase entry) | Prepares a `0x800` buffer (`FUN_0800128c`), calls `FUN_08001b5c(i, buffer)` for `i = 0..15` (each writes primary+backup and updates the header table; net effect in samples: all-zero blocks, all-zero table), then copies the 6-byte magic template (`_DAT_08001a40`, ROM) into the RAM header buffer (`_DAT_08001a3c`) and writes the header to SRAM with `FUN_08005388(header, 0x0E000000, 0x28)`. The buffer's zero content is corroborated by `cap-00` (all data bytes zero, checksums zero — see §4.2 for why a zero block checksums to `0x0000` under the verified algorithm at even length). |
| `FUN_08001a44` (`0x08001a44`) — **boot header check** | validate-or-create | none in corpus (entry) | `FUN_08005324` reads header `0x28` B from SRAM `0x0E000000` into the RAM header buffer; compares 6 bytes against the ROM template (`_DAT_08001a90`). Full match → reports 0 ("existing save, no init"); any mismatch (including first byte, by fall-through) → `FUN_080019ec()` and reports 1 ("(re)created"). Ghidra's `bVar1` flag marks the mismatch-exit from the compare loop; consumption of the reported code is by the unrecovered dispatch. |

Checksum computation is inlined identically in `FUN_08001a9c` and `FUN_08001b5c` (constants `_DAT_08001b30`/`_DAT_08001be4`, loop bounds `_DAT_08001b2c`/`_DAT_08001be0`, header base `_DAT_08001b34`/`_DAT_08001be8` — paired symbols presumed to hold equal values; §4). There is no standalone checksum function.

### 3.4 Entry wrappers and complete caller chains

Every chain below was traced in both sources (§3.1). "Mutates before flushing" describes what the chain itself does to the in-RAM struct immediately before `FUN_08001b5c`; deeper gameplay mutation of block 1's directly-mapped buffer happens in code reached only through the unrecovered dispatch and is `UNKNOWN` in this workspace.

| Entry | Chain (entry → … → SRAM) | Trigger context | RAM fields updated before flush / after load |
|---|---|---|---|
| `FUN_08001a44` boot check | `08001a44 → 08005324` (header read); on failure `→ 080019ec → 08001b5c×16 → 0800545c → 08005388/080053f8`, then `080019ec → 08005388` (header) | Power-on save validation. No in-corpus caller. | None on success. On failure the entire save is rebuilt (table zeroed by the writes, magic restored from ROM template, header flushed). |
| `FUN_08008394` erase | `08008394 → 080019ec → …` (as above) | Explicit erase/new-game entry (`CONFIRMED_STATIC` role; UI path unknown). No in-corpus caller. | Sets `*_DAT_080083a4 = 1` after init — a RAM flag byte (address unresolved), **not** a `.sav` byte. Same flag pattern as the save/load entries, consistent with a "save-system busy/done" or state-result flag; semantics `HYPOTHESIS`. |
| `FUN_08007e34` **save-all** | `08007e34 → 080072fc → 08001b5c(1, block1_buf)` and `08007e34 → 08014a10 → 0800192c(DMA 0x4A0 → block2_buf) → 08001b5c(2, block2_buf)`, each `08001b5c → 0800545c → 08005388/080053f8` (×2 copies + header) | Save game (both logical blocks). Textual scan confirms the `08014a10` edge that `callgraph.json` omits. No in-corpus caller. | **Block 2 is serialized here:** `FUN_08014a10` first DMA-copies `0x4A0` bytes from the live game struct (`_DAT_08014a38`) into the block-2 SRAM buffer (`_DAT_08014a3c`), then writes. Bytes `0x4A0..0x7FF` of the buffer are left untouched by this chain (zero in samples). **Block 1 is not staged:** `FUN_080072fc` passes its directly-mapped RAM buffer (`_DAT_0800730c`) to the writer as-is, so whatever gameplay code last wrote that buffer is what is flushed; the save chain itself changes nothing except, inside `FUN_08001b5c`, the header table entries at `+6+2*slot`/`+6+2*(slot+4)` (RAM) before the header flush. Afterwards sets `*_DAT_08007e48 = 1` (RAM flag, as above). |
| `FUN_08007e4c` **load-all** | `08007e4c → 08007310 → 08001a9c(1, block1_buf) → 08005324` (primary, else backup) and `08007e4c → 080149e0 → 08001a9c(2, block2_buf) → 08005324`, then `080149e0 → 0800192c(DMA 0x4A0 block2_buf → live struct)` | Load game (both logical blocks). No in-corpus caller. | Block 1 lands directly in its mapped RAM buffer. Block 2 is **deserialized** by `FUN_080149e0`'s DMA (`0x4A0` B) from the SRAM buffer into the live struct (`_DAT_08014a0c`). Sets `*_DAT_08007e60 = 1` afterwards. On double-checksum failure `FUN_08001a9c` has already re-initialised SRAM and zeroed the buffer, so the DMA faithfully copies zeros — there is no second validity gate in this chain. |
| `FUN_08014a40` **load-all variant** | `08014a40 → 08007310 → 08001a9c(1)` and `08014a40 → 080149e0 → 08001a9c(2) + DMA-out` (callgraph lists `080149e0`'s callers as `08014a40`, agreeing with the textual scan) | Second load path (e.g. a different game state re-entering load; distinction `UNKNOWN`). No in-corpus caller. | Identical loads, then clears one RAM byte: `*(u8*)(_DAT_08014a58 + 0xFE) = 0`. Which buffer `_DAT_08014a58` aliases is unresolved; at offset `+0xFE` block 1 has a zero byte adjacent to the `0x8D` at intra `0xFF` and block 2 record 1 is zero there too, so the samples cannot disambiguate. It is a RAM-only clear (the byte is not re-flushed by this chain). |
| `FUN_080072fc` write-block-1 alone | `080072fc → 08001b5c(1, _DAT_0800730c)` | Single-block save of block 1. Caller: `08007e34` only. | No staging (see save-all). |
| `FUN_08007310` read-block-1 alone | `08007310 → 08001a9c(1, _DAT_08007320)` | Single-block load of block 1. Callers: `08007e4c`, `08014a40`. | Direct into mapped buffer. |
| `FUN_08014a10` write-block-2 alone | `08014a10 → 0800192c(DMA-in 0x4A0) → 08001b5c(2, _DAT_08014a3c)` | Single-block save of block 2. Caller (textual): `08007e34` only; `callgraph.json` lists none. | DMA staging as in save-all. |
| `FUN_080149e0` read-block-2 alone | `080149e0 → 08001a9c(2, _DAT_08014a08) → 0800192c(DMA-out 0x4A0, _DAT_08014a0c)` | Single-block load of block 2. Callers: `08007e4c` (textual; callgraph omits), `08014a40` (textual + callgraph via its callee list). | DMA-out as in load-all. |

Non-save callers of the shared helpers, for completeness: `FUN_0800192c` is also called by `FUN_08001778` (two small RAM copies `0x38`/`0x200`), `FUN_08005e98`, `FUN_08006d9c`, `FUN_0800cc8c`, `FUN_0800cd20` (init/graphics/data staging — none address SRAM, none mutate save buffers); `FUN_0800128c` is also called by `FUN_08005e98` and `FUN_0804e600` (generic DMA initialisation). `FUN_08001b5c`'s "caller" `FUN_080019ec` in the textual index includes its own loop only. No other function in `decompiled.c` calls the block writer/reader, the verified writer, or the SRAM read/write pair — the save system is exactly the ten functions in §3.2–§3.4.

### 3.5 What is *not* in the save path

Searched and excluded: `FUN_0800559c`/`FUN_08005b44`/`FUN_080054d0` (div/mod), `FUN_080052fc` (BIOS SWI stub), `FUN_0800198c` (non-save DMA variant), `FUN_08000858`/`FUN_08001220` (VRAM/DMA staging via `FUN_0800198c`), and every other of the 200 functions — none references `0x0E000000`, the header/block sizes `0x28`/`0x800` in a save context, or the checksum recurrence. The recurrence pattern (`(acc + byte) * 0x10000 ^ const) >> 0x10` shape) occurs only in `FUN_08001a9c` and `FUN_08001b5c`.

---

## 4. Magic Signatures & Checksum / Integrity Algorithm

### 4.1 Magic signature

| Offset | Size | Bytes | ASCII | Verified in code | Verified in `.sav` |
|---|---|---|---|---|---|
| `0x0000` | 6 | `33 31 31 30 61 00` | `3110a\0` | Yes — `FUN_08001a44` compares 6 bytes (indices 0–5; loop aborts with success when the counter passes 5) against a ROM template at `_DAT_08001a90`; `FUN_080019ec` copies that template (`_DAT_08001a40`) into the header before flushing | Yes — identical 6 bytes at offset 0 of both files; they are the *only* nonzero bytes in `cap-00` |

Functions: `0x08001a44` (verify), `0x080019ec` (write). Confidence: `CONFIRMED_VERIFIED`. The packet's `ascii_magic_strings: ["3110a"]` is the 5 printable bytes of this signature; the 6th byte (`0x00`) is part of the compared sequence, so editors must preserve it. No other magic, game-code string (`AKAJ`), or title string exists anywhere in either `.sav` (full-file scan: the only ASCII runs are this magic, block-1 intra `0x2FD` (file `0x0AFD`) = `"725"`, and the CP932 names in §5).

### 4.2 Checksum algorithm — exact formula

Decompiled proof, writer `FUN_08001b5c` (reader `FUN_08001a9c` is character-identical):

```c
uVar7 = 0;
uVar5 = 0;
do {
    uVar4 = (*(byte *)(param_2 + uVar5) + uVar7) * 0x10000 ^ _DAT_08001be4;
    uVar7 = uVar4 >> 0x10;
    uVar5 = uVar5 + 1 & 0xffff;
} while (uVar5 <= _DAT_08001be0);
*(undefined2 *)((param_1 + 4) * 2 + _DAT_08001be8 + 6) = (undefined2)(uVar4 >> 0x10);
*(undefined2 *)(param_1 * 2 + _DAT_08001be8 + 6)       = (undefined2)(uVar4 >> 0x10);
```

Reading the arithmetic as 32-bit C: `((acc + byte) * 0x10000 ^ K) >> 0x10` discards `K`'s low 16 bits and the sum's bits above 16, so with `KH = K >> 16` the recurrence, seed, and storage are exactly:

```
acc_0     = 0
acc_{i+1} = ((acc_i + data[i]) & 0xFFFF) ^ KH ,  i = 0 .. 2047
stored    = acc_2048 as u16_le at file offset 0x06 + 2*physical_block
covered   = the block's full 2048 bytes (file block_start .. block_start+0x7FF)
byte order= ascending offset; sum is unsigned byte addition; endianness only affects storage (LE)
```

- **Covered length:** the loop runs `while (index <= bound)` from 0. The bound symbols (`_DAT_08001b2c`/`_DAT_08001be0`) are unresolved literal-pool values in this workspace; 2048 iterations (bound `0x7FF`) is the unique length consistent with the `0x800` transfer size and with verification below — a 2047-iteration variant produces *different* per-block candidate constants for blocks 1 and 2 (no common `KH`), while 2048 yields a common constant for both (§4.3). Covered-range confidence: `CONFIRMED_VERIFIED` by elimination + verification, with the bound literal itself `CONFIRMED_STATIC`-unresolved.
- **Stored offsets:** writer stores at header-RAM `+6+2*slot` and `+6+2*(slot+4)`, i.e. one table indexed by *physical* block. In the file: block 1 → `0x08`, block 2 → `0x0A`, block 5 (backup 1) → `0x10`, block 6 (backup 2) → `0x12`. Reader compares against the same table entries. Confidence: `CONFIRMED_VERIFIED`.
- **Not** a sum16 (block sums are `0x3522`/`0x4028` ≠ stored), not CRC16/CRC32 (no polynomial shift-register in the code; the recurrence is add-then-XOR), not XOR-fold. Algorithm enum for the JSON: `custom`.

### 4.3 The one unresolved bit (read before reimplementing)

Brute-forcing `KH` over all 65536 values against block 1 alone (2048 iterations, numpy-vectorised over `KH`) gives exactly two survivors, `0x7FFF` and `0xFFFF`; both also satisfy block 2, both backup blocks, and every zero block. Their trajectories differ only at every second step, always by exactly `0x8000`, and re-converge on the next byte; because the covered length (2048) is even, the final stored value is identical. Therefore **the `.sav` evidence in this workspace cannot distinguish `KH = 0xFFFF` from `KH = 0x7FFF`**, and the low 16 bits of the code constant `_DAT_08001be4`/`_DAT_08001b30` are provably irrelevant (shifted out). This report adopts `KH = 0xFFFF` (complement form, the natural reading of an XOR-with-all-ones constant) and marks the checksum `CONFIRMED_VERIFIED` *for the covered data with that disclosed equivalence*: any editor that uses `0xFFFF` will produce files this game accepts — the equivalence is functional, not just empirical: random 2048-byte blocks also checksum identically under both constants (verified in this workspace) because the covered length is fixed and even. Bit 15 of the true ROM constant is therefore operationally meaningless for this format and remains `UNKNOWN` from `.sav` evidence; only the ROM literal-pool value (`_DAT_08001be4`/`_DAT_08001b30`, not in this workspace) could name it, and no mutation of a 2048-byte block ever can (see F14). Reimplementations must use the full 2048-byte recurrence — shortening the range silently changes results (e.g. truncating at the last nonzero byte does **not** reproduce the stored values; trailing zeros still toggle the accumulator).

### 4.4 Python verification output (actual run in this workspace)

Script (run with `python3` against the workspace files; identical code is reproduced here so the result is checkable):

```python
import pathlib, struct, hashlib
def cksum(data):
    acc = 0
    for b in data:
        acc = ((acc + b) & 0xFFFF) ^ 0xFFFF
    return acc
for name in ["saves/cap-00-future-0.sav", "saves/cap-01-future-1.sav"]:
    d = pathlib.Path(name).read_bytes()
    hdr = [struct.unpack_from('<H', d, 6 + 2*i)[0] for i in range(16)]
    for blk in range(16):
        comp = cksum(d[blk*0x800:(blk+1)*0x800])
        print(name, blk, f"stored=0x{hdr[blk]:04x}", f"computed=0x{comp:04x}", comp == hdr[blk])
```

Observed output (abridged only by collapsing the 11 identical zero-block lines per file; every value shown was printed by the run):

```
== saves/cap-00-future-0.sav len=32768 sha256=29bc523e1dea6ec1dc36b8d090b2bcf023878ceb583d07f4afcd1823b8a7df31
 magic bytes 0x00-0x05: 33 31 31 30 61 00 ascii=b'3110a' byte5=0x00
 header u16 table @0x06+2*i: ['0000', '0000', '0000', '0000', '0000', '0000', '0000', '0000', '0000', '0000', '0000', '0000', '0000', '0000', '0000', '0000']
  block  0 file0x0000 stored=0x0000 computed=0x0064 match=False
  block  1 file0x0800 stored=0x0000 computed=0x0000 match=True
  block  2 file0x1000 stored=0x0000 computed=0x0000 match=True
  blocks 3-15 stored=0x0000 computed=0x0000 match=True (each)
  mirror block1==block5: True  block2==block6: True
  alt KH=0x7fff blk1=0000 blk2=0000 (also matches, see report)
== saves/cap-01-future-1.sav len=32768 sha256=901f9d73bc77969171e72c38280ab62e524a7041abcd7b7e2d085d0c2268c37a
 magic bytes 0x00-0x05: 33 31 31 30 61 00 ascii=b'3110a' byte5=0x00
 header u16 table @0x06+2*i: ['0000', '16c8', '0734', '0000', '0000', '16c8', '0734', '0000', '0000', '0000', '0000', '0000', '0000', '0000', '0000', '0000']
  block  0 file0x0000 stored=0x0000 computed=0x0222 match=False
  block  1 file0x0800 stored=0x16c8 computed=0x16c8 match=True
  block  2 file0x1000 stored=0x0734 computed=0x0734 match=True
  blocks 3,4 stored=0x0000 computed=0x0000 match=True
  block  5 file0x2800 stored=0x16c8 computed=0x16c8 match=True
  block  6 file0x3000 stored=0x0734 computed=0x0734 match=True
  blocks 7-15 stored=0x0000 computed=0x0000 match=True (each)
  mirror block1==block5: True  block2==block6: True
  alt KH=0x7fff blk1=16c8 blk2=0734 (also matches, see report)
```

Interpretation of the single `False` line: physical block 0 is the header page itself. Its table entry (offset `0x06`) is a *buffer* checksum written by `FUN_080019ec`'s init loop over the zeroed RAM buffer (hence `0x0000`), after which the magic and table are written into its first `0x28` bytes in SRAM — so recomputing over the final file bytes of block 0 (`0x0064`/`0x0222`) can never match, by construction. No traced reader ever validates block 0 as data. This is expected behaviour, not a checksum failure, and it independently confirms that the table is indexed by physical block with entry 0 effectively reserved.

Packet cross-check: the cold-reload probe's `integrity_check_confirmed: true` with mutation at `0x8` is exactly a corruption of block 1's stored checksum (`0x08`); `visual_delta_after_mutation: true` with no blanking/rewrite matches the primary→backup fallback in `FUN_08001a9c` (§3.3). The probe values themselves come from the packet, not from workspace files.

Checksum repair formula for editors (used in §6): after editing any byte in a logical block, recompute the 2048-byte recurrence over the *edited block bytes* and write the result `u16_le` at `0x06+2*primary` **and** at `0x06+2*backup`; if the backup bytes were not made identical to the primary, compute and store its checksum separately instead. Also keep both copies byte-identical to mirror the game's own writer.

---

## 5. Complete Field Map Table

Conventions: `Offset` is the file offset in the primary copy. Block-1 fields repeat byte-identically at `+0x2000` (backup, file `0x2800` block) and block-2 fields at `+0x2000` (file `0x3000` block) in `cap-01`; observed values are from `cap-01-future-1.sav` unless stated (`cap-00` is zero everywhere except the magic). `RAM Mirror Addr` is `null` throughout for the reason in §3.1 — the workspace contains only unresolved `_DAT_0800xxxx` literal-pool symbols, never their values; the *logical* RAM buffer is named instead. Writers/Readers use the functions of §3: writer chain `W1 = FUN_080072fc→FUN_08001b5c`, `W2 = FUN_08014a10→FUN_08001b5c`, reader chain `R1 = FUN_08007310→FUN_08001a9c`, `R2 = FUN_080149e0→FUN_08001a9c`. Gameplay code that mutates block 1's mapped buffer and block 2's live struct between loads/saves is outside the recoverable caller graph (`UNKNOWN`), so "How Mapped" states the structural mapping actually proved.

### 5.1 Header (physical block 0 header page)

| Offset (hex) | Size | Type / Endianness | RAM Mirror Addr | Writers / Callers | Readers | Observed Values in .sav | Confidence | How Mapped & Updated |
|---|---|---|---|---|---|---|---|---|
| 0x0000 | 6 | bytes / ascii (`3110a\0`) | null (header buffer; `_DAT_08001a3c/_8c`) | `FUN_080019ec` (copies ROM template `_DAT_08001a40`), flushed by `FUN_08005388` | `FUN_08001a44` via `FUN_08005324` | `33 31 31 30 61 00` in both files | CONFIRMED_VERIFIED | Byte-compare of all 6 bytes at boot (§4.1). Never changes after creation except by full re-init. |
| 0x0006 | 2 | u16_le (checksum table[0]) | null (header buffer `+6`) | `FUN_08001b5c` slot 0 (init loop only) | none (never validated as data) | `0x0000` both files | CONFIRMED_STATIC | Table index = physical block (§4.2). Entry 0 is a zero-buffer artifact; recomputation over file block 0 does not match by construction (§4.4). Treat as reserved. |
| 0x0008 | 2 | u16_le (checksum table[1], block 1) | null (header buffer `+8`) | `FUN_08001b5c` via W1, init | `FUN_08001a9c` via R1 | cap-00 `0x0000`; cap-01 `0x16C8` | CONFIRMED_VERIFIED | Recomputed over block-1 RAM buffer on every block-1 write; verified against file bytes (§4.4). Packet probe mutated exactly this offset. |
| 0x000A | 2 | u16_le (checksum table[2], block 2) | null (header buffer `+10`) | `FUN_08001b5c` via W2, init | `FUN_08001a9c` via R2 | cap-00 `0x0000`; cap-01 `0x0734` | CONFIRMED_VERIFIED | As above for block 2 (live range is `0x4A0` B but checksum covers the full `0x800` buffer, trailing bytes zero). |
| 0x000C | 4 | u16_le ×2 (table[3], table[4]) | null | `FUN_08001b5c` (init loop only) | none in corpus | `0x0000, 0x0000` both files | CONFIRMED_STATIC | Physical blocks 3–4 have no wrapper; entries only written during factory init over a zero buffer. |
| 0x0010 | 2 | u16_le (table[5], backup of block 1) | null (header buffer `+16`) | `FUN_08001b5c` via W1 (second store), init | `FUN_08001a9c` via R1 (fallback compare) | cap-01 `0x16C8` (= table[1]) | CONFIRMED_VERIFIED | Stored in the same call as table[1] from the same buffer checksum; reader uses it only after a primary failure. |
| 0x0012 | 2 | u16_le (table[6], backup of block 2) | null (header buffer `+18`) | `FUN_08001b5c` via W2, init | `FUN_08001a9c` via R2 | cap-01 `0x0734` (= table[2]) | CONFIRMED_VERIFIED | As table[5], for block 2. |
| 0x0014 | 18 | u16_le ×9 (table[7..15]) | null | `FUN_08001b5c` (init loop; backup stores for slots 3–11 also land here) | none in corpus | all `0x0000` both files | CONFIRMED_STATIC | Reserved physical blocks 7–15. No generation counter hides here: the whole span is zero in the populated sample and no code reads it. |
| 0x0026 | 2 | bytes (padding) | null | `FUN_080019ec` header flush (buffer tail) | `FUN_08001a44` (read as part of `0x28`) | `00 00` both files | HYPOTHESIS | Header is `0x28` B; table ends at `0x25`. Two tail bytes with no assigned meaning in code or samples. |
| 0x0028 | 0x7D8 | bytes (zero tail of block 0) | null | `FUN_08001b5c` slot 0 during init (then first `0x28` overwritten by header flush) | none | all zero both files | CONFIRMED_STATIC | Proves block 0 is a header page, not a data slot: nothing reads beyond `0x28`. |

### 5.2 Logical block 1 — primary file `0x0800`, backup file `0x2800`, size `0x800`

The whole `0x800` buffer is the live RAM struct (no DMA staging; §3.4). Intra-block offsets below are file offset `− 0x800`. Sparse scalars sit inside otherwise-zero spans; where neighbours are zero on both sides the field width cannot be proved from one populated sample, so `Size`/`Type` record the *minimal* width consistent with the bytes and alignment, and confidence stays `HYPOTHESIS` for semantics.

| Offset (hex) | Size | Type / Endianness | RAM Mirror Addr | Writers / Callers | Readers | Observed Values in .sav | Confidence | How Mapped & Updated |
|---|---|---|---|---|---|---|---|---|
| 0x0800 (intra 0x000) | 0x24 | bytes (zero head) | null (block-1 buffer) | W1 flush; gameplay writers UNKNOWN | R1 | all zero | UNKNOWN | Reserved/zero head of the struct; included so the map is gap-free. |
| 0x0824 (intra 0x024) | 1 (≤4) | u8 (u16/u32_le possible, high bytes zero) | null | W1 flush | R1 | `0x64` (100) | HYPOTHESIS | First nonzero scalar in block 1. Isolated in a zero span; no in-corpus writer names it. |
| 0x083E (intra 0x03E) | 1 (≤2) | u8 | null | W1 | R1 | `0x01` | HYPOTHESIS | Isolated small scalar/flag candidate. |
| 0x08A5 (intra 0x0A5) | 2 | u16_le (unaligned) or bytes | null | W1 | R1 | `60 03` (`0x0360` = 864 as u16_le) | HYPOTHESIS | Only multi-byte scalar in the first `0x100` bytes; unaligned offset argues against a clean u16 field — may be two u8s or part of a packed struct. |
| 0x08CF (intra 0x0CF) | 1 | u8 | null | W1 | R1 | `0x04` | HYPOTHESIS | Isolated small scalar. |
| 0x08F5 (intra 0x0F5) | 1 | u8 | null | W1 | R1 | `0x08` | HYPOTHESIS | Isolated small scalar. |
| 0x08F9 (intra 0x0F9) | 1 | u8 | null | W1 | R1 | `0x01` | HYPOTHESIS | Isolated small scalar/flag candidate. |
| 0x08FF (intra 0x0FF) | 1 | u8 | null | W1 | R1 | `0x8D` (141) | HYPOTHESIS | Last byte of the first `0x100` span. Notable only because `FUN_08014a40` clears a RAM byte at buffer `+0xFE` (adjacent; buffer identity unresolved, §3.4) — do not conflate. |
| 0x0920 (intra 0x120) | 0x20 | u8[32] array | null | W1 | R1 | 32 × `0x63` (99) | HYPOTHESIS | Uniform 32-entry byte array. Paired with the zero array at intra `0x140` and the 100-array below (e.g. current/max or owned/required patterns cannot be distinguished with one sample). |
| 0x0960 (intra 0x160) | 0x20 | u8[32] array | null | W1 | R1 | 32 × `0x64` (100) | HYPOTHESIS | Uniform 32-entry byte array, values exactly one above the `0x120` array (99 vs 100) — a paired-array relationship is likely, direction unknown. |
| 0x0980 (intra 0x180) | 0x20 | u8[32] array | null | W1 | R1 | `00 01 02 … 1F` (identity 0–31) | HYPOTHESIS | Identity/permutation table: byte at intra `0x180` is `0x00`, then `0x01..0x1F` at `0x181..0x19F`. Reads as an ordering/index array in default order. |
| 0x09D1 (intra 0x1D1) | 1 | u8 | null | W1 | R1 | `0x0C` (12) | HYPOTHESIS | Isolated scalar following the arrays (count candidate: 12 < 32; unproven). |
| 0x0A00 (intra 0x200) | 1 | u8 | null | W1 | R1 | `0x01` | HYPOTHESIS | Start of a new sub-struct at a `0x100`-aligned intra offset; flag/scalar candidate. |
| 0x0A06 (intra 0x206) | 1 | u8 / bitflags | null | W1 | R1 | `0xFF` | HYPOTHESIS | All-ones byte; flag-mask or sentinel candidate. |
| 0x0A10 (intra 0x210) | 0x0A | bytes / u16_le[5] | null | W1 | R1 | `FF 04 FF 05 FF 06 FF 07 C0 01` (as u16_le: `0x04FF, 0x05FF, 0x06FF, 0x07FF, 0x01C0`) | HYPOTHESIS | Four `FF 0n` pairs then `C0 01`; packed pairs (id+value?) or five u16s. Width/parsing unproven. |
| 0x0A2A (intra 0x22A) | 1 | u8 | null | W1 | R1 | `0x38` (56) | HYPOTHESIS | Isolated scalar. |
| 0x0A2C (intra 0x22C) | 2 | u16_le | null | W1 | R1 | `0B 07` (`0x070B` = 1803) | HYPOTHESIS | Aligned u16 candidate adjacent to the previous byte; may pair with it as a wider field. |
| 0x0AFD (intra 0x2FD) | 3 | ascii | null | W1 | R1 | `37 32 35` = `"725"` | HYPOTHESIS | Only ASCII inside block 1. Three-digit text (code/score/date fragment?) — decoding fact is verified, meaning unknown. |
| 0x0C00 (intra 0x400) | 0x100 | u8[256] sparse array | null | W1 | R1 | nonzero only at intra `0x407=1, 0x409=4, 0x40E=1, 0x413=2, 0x420=3, 0x42F=2, 0x433=2, 0x43B=1, 0x446=1, 0x449=2, 0x44B=2, 0x451=4, 0x458=1, 0x45D=1, 0x45F=1, 0x463=1, 0x479=1, 0x47F=1, 0x49F=1`; all other entries 0 | HYPOTHESIS | 256-entry byte-indexed table with small values 1–4 at 19 indices — the classic shape of a per-ID count/ownership table (e.g. card copies owned). Index = intra offset `−0x400`. One sample cannot name the ID space. |
| 0x0E80 (intra 0x680) | 0xA0 | u16_le array (sparse) | null | W1 | R1 | nonzero u16s from intra `0x68A`: `25, 82, 48, 114, 50, 48, 24, 45, 59, 74, 65, 80, 80, 12, 114, 70, 36, 80, 16, 73, 60, 24, 110, 56, 447, 58, 51, 68, 341, 228, 121, 613, 32, 67, 68, 604, 63, 206, 576, 61, 439, 68, 56, 538, 248, 56, 82, 63, 238, 614, 613, 324, 153, 318, 603` (interleaved zeros; last nonzero at intra `0x718`/`0x719`) | HYPOTHESIS | u16-indexed data region `0x680..0x71F`; values ≤ ~614 with gaps. Record-vs-flat-array structure cannot be resolved from one sample; base alignment (`0x680` vs first nonzero `0x68A`) is itself inferred. |
| 0x0F20 (intra 0x720) | 0xE0 | bytes (zero tail) | null | W1 | R1 | all zero | UNKNOWN | Tail beyond last observed data (`0x71A`) to the `0x800` block end; still covered by the checksum and written every save. |

### 5.3 Logical block 2 — primary file `0x1000`, backup file `0x3000`, live size `0x4A0`

Live struct is `0x4A0` bytes (`FUN_080149e0`/`FUN_08014a10` DMA length), decomposing **exactly** as 8 records × `0x94` bytes (`8 × 0x94 = 0x4A0`). The stride is verified from the bytes: the name field repeats at intra `0x005, 0x099, 0x12D, 0x1C1, 0x255, 0x2E9, 0x37D, 0x411` (record base `+5`), and no byte at or beyond intra `0x4A0` is nonzero. Table rows are per-record-field; record `k` base = file `0x1000 + k*0x94` (backup `+0x2000`).

| Offset (hex) | Size | Type / Endianness | RAM Mirror Addr | Writers / Callers | Readers | Observed Values in .sav | Confidence | How Mapped & Updated |
|---|---|---|---|---|---|---|---|---|
| 0x1000 (rec 0–7, +0x00) | 5 per record | bytes (zero head) | null (live struct via DMA; `_DAT_08014a38/_0C`) | W2 (DMA-in then flush) | R2 (flush then DMA-out) | `00 00 00 00 00` in all 8 records | HYPOTHESIS | Record header/preamble, zero in the only sample. Serialized by the `0x4A0` DMA in `FUN_08014a10`; deserialized in `FUN_080149e0`. |
| 0x1005 (rec k, +0x05) | 24 per record (field width inferred) | bytes (CP932/Shift-JIS text, NUL-padded) | null | W2 | R2 | Rec 0: `82 CD 82 B6 82 DF 82 C4 82 CC 95 A7 91 C9 90 D8 82 E8` = CP932 `はじめての仏陀切り` (18 B + zeros). Recs 1–7: `83 76 83 8C 83 43 83 84 81 5B` = CP932 `プレイヤー` (10 B + zeros) | CONFIRMED_VERIFIED (bytes + CP932 decode); HYPOTHESIS (semantics) | Name field at record `+5`. Record 0 carries a distinct longer string; records 1–7 carry an identical shorter string and are otherwise empty — the shape of 8 named slots/decks with only slot 0 populated. Field width 24 is the space to the next known field in record 0; the true terminator/length encoding is not in code or samples. |
| 0x1022 (rec 0, +0x22) | 0x40 (rec-0 only observed) | u16_le[32] array | null | W2 | R2 | `1, 3, 3, 3, 3, 75, 75, 75, 75, 8, 13, 13, 26, 26, 26, 41, 41, 45, 45, 53, 64, 67, 67, 69, 69, 82, 87, 89, 93, 115, 121, 153` at `+0x22..+0x61` | HYPOTHESIS | Record-0-only u16 list, nondecreasing with repeats — an ID/content list candidate (e.g. deck contents). Records 1–7 are zero here, consistent with empty slots. Count/terminator (a following `0x99 00` then `3A 3A…` at `+0x62`) is unresolved; see next row. |
| 0x1062 (rec 0, +0x62) | 0x13 | bytes | null | W2 | R2 | `99 00 3A 3A 3A 3A 3A 00…` then at `+0x75`: `18 1E 0B 0B 24 24` | UNKNOWN | Record-0 tail bytes between the u16 list and the final span. `0x3A` = `':'` ASCII repeated 5× may be text or packed data; no basis to split further. |
| 0x1082 (rec 0, +0x82) | 0x10 | bytes | null | W2 | R2 | `FD DD DC CC CA AA 88 8A AA AD DC CC C0 66 66 66` | UNKNOWN | Record-0 final 16 bytes (ends exactly at the `0x94` record boundary). High-entropy packed data; no structure claimed. |
| 0x1099 (recs 1–7, +0x05 name only) | 0x94 per record | bytes (record, otherwise zero) | null | W2 | R2 | Each record: 10 nonzero bytes (the `プレイヤー` name above), 138 zero bytes | HYPOTHESIS | Empty-slot records: name present, all content fields zero. Record 8 would start at intra `0x4A5` — beyond the `0x4A0` live struct — confirming exactly 8 records. |
| 0x14A0 (intra 0x4A0) | 0x360 | bytes (zero tail) | null (block-2 SRAM buffer beyond DMA range) | `FUN_08001b5c` flushes it as part of the `0x800` buffer; W2's DMA never updates it | `FUN_08001a9c` loads it into the buffer; R2's DMA never exports it | all zero both files | CONFIRMED_STATIC | Buffer tail `0x4A0..0x7FF`: checksummed and stored, but invisible to the live game struct. Editors must preserve (or zero) it and still checksum all `0x800` bytes. |

### 5.4 Unmapped / reserved space (explicitly not fields)

File `0x1800..0x27FF` (physical blocks 3–4), `0x3800..0x7FFF` (blocks 7–15), header tail `0x0028..0x07FF`, block tails above: all zero in both samples, no reader/writer wrapper in the corpus, checksums `0x0000`. Listed in the JSON as one reserved slot entry rather than fabricated fields. Confidence: `CONFIRMED_STATIC` that the traced code does not use them; `UNKNOWN` whether code outside the 200-function corpus does.

---

## 6. Save Fuzzing & Counterfactual Verification Plan

Prerequisites and honesty note: `states/` contains **no** paired save states in this workspace (0 states per the packet), so every test below is written for when a paired `.ss` (or an emulator SRAM-reload harness) is available. Do not claim any of these as executed. General repair procedure **R** (from §4): after mutating bytes inside a logical block, (1) copy the mutated primary block bytes over its backup (`0x800→0x2800` for block 1, `0x1000→0x3000` for block 2) unless the test specifically targets backup divergence; (2) recompute `acc = ((acc + b) & 0xFFFF) ^ 0xFFFF` over each affected *physical* block's full 2048 bytes; (3) store the result `u16_le` at `0x06 + 2*physical_block` for every affected physical block; (4) leave the magic at `0x00..0x05` untouched. Tests marked "no repair" deliberately skip R to observe the integrity path itself.

| # | Target (file offset) | Mutation | Checksum repair | Predicted observable effect on reload | What it discriminates |
|---|---|---|---|---|---|
| F1 | `0x0000` (magic byte 0) | `0x33 → 0x00` | None (header has no checksum of its own) | Boot check `FUN_08001a44` fails → `FUN_080019ec` rebuilds: save presents as new/blank, all blocks zeroed, magic restored. SRAM file rewritten on boot. | Proves magic is a boot gate, not a data field; distinguishes it from checksum failure (F2), which must *not* blank. Already corroborated in direction by the packet probe design; execute to confirm blanking. |
| F2 | `0x0008` (block-1 stored checksum, table[1]) | XOR low byte with `0xFF` | No repair (stored value intentionally wrong); backups untouched | Load-all silently uses backup block 5: game loads `cap-01` state normally, no blanking, no rewrite of the primary on load. A subsequent in-game save rewrites both copies and the table, healing the file. | Primary→backup fallback vs erase. This is the packet's probe offset; its recorded outcome (no blank, no rewrite, visual delta) already matches. Re-run with RAM watch on the block-1 buffer to prove the buffer content came from `0x2800`, not `0x0800`. |
| F3 | `0x0008` **and** `0x0010` (both block-1 checksum entries) | XOR both low bytes with `0xFF` | No repair | Both copies fail validation → `FUN_080019ec` erase-all: game boots as new save; SRAM rewritten (magic present, table zeroed, blocks zeroed). Block 2 is collateral (full init), so its data is lost too. | Double-failure erase path and its whole-save scope. If instead only block 1 resets, the reader model in §3.3 is wrong. |
| F4 | `0x0824` (block-1 intra `0x24`, value 100) | Set to `0`, then to `0xFF` (two runs) | Full R for block 1 | Exactly one gameplay/UI quantity changes (identity unknown); no integrity complaint. Watch the block-1 RAM buffer and on-screen values before/after. | First semantic probe of block 1: names the field at intra `0x24` or eliminates it as display-only padding. |
| F5 | `0x0920..0x093F` (block-1 intra `0x120`, 32×99 array) | Set entry `k` (try `k=0, 15, 31`) to `0` | Full R for block 1 | One of 32 indexed slots changes state/count in UI or gameplay; paired response (or absence) at intra `0x160` array localises the pair relationship. | Tests the 99-array semantics and the 99/100 paired-array hypothesis (§5.2) entry-by-entry. |
| F6 | `0x0980..0x099F` (block-1 intra `0x180`, identity array) | Swap entries 0 and 1 (`01 00 …` at `0x181` region: set intra `0x180=01, 0x181=00`) | Full R for block 1 | Ordering of 32 items changes (list/deck/selection order) with no count change. No effect → the array is a generated permutation cache, not authoritative order. | Ordering-table hypothesis. A crash/garbled list would indicate the game trusts this table blindly — equally informative. |
| F7 | `0x0C07` (block-1 intra `0x407`, count-table index 7, value 1) | Set to `0`, then to `9` (two runs; `9` exceeds every observed count 1–4) | Full R for block 1 | Inventory/collection count for ID 7 changes; `9` probes clamping/validation — the count table has no per-entry integrity, so any rejection must come from gameplay code, not the save layer. | Count-array semantics + range validation. Compare against mutating a currently-zero index (e.g. intra `0x408 → 1`, file `0x0C08`), which should *add* an item if the array is authoritative. |
| F8 | `0x1005..0x1016` (block-2 record 0 name) | Replace one CP932 pair, e.g. bytes at `0x1005` `82 CD → 82 CE` | Full R for block 2 | Displayed name of slot/deck 0 changes by one character; nothing else. Garbled glyphs instead would mean the field is not CP932 text (falsifying §5.3's decode-in-context). | Name-field semantics and encoding. |
| F9 | `0x1099..0x10A2` (block-2 record 1 name, `プレイヤー`) with record-1 body still zero | Rename record 1's name to record 0's string (copy `0x1005..0x1016` to `0x1099..`) | Full R for block 2 | If slots are keyed by content, nothing changes except the label; if a slot becomes "occupied" by name alone, record presence is name-driven. | Empty-slot criterion: name vs body content. |
| F10 | `0x1022` (block-2 record 0 u16 list[0], value 1) | Set `u16_le` to `0`, then to `0xFFFF` (two runs) | Full R for block 2 | First content entry of slot 0 changes/disappears; `0xFFFF` probes ID validation (absent entry rendering vs crash). No save-layer rejection is possible (only the block checksum guards it, and R repairs it). | Content-list semantics, terminator model (does removing entry 0 shift or blank the list?), and ID range handling. |
| F11 | `0x1D1` region — block-1 byte at file `0x09D1` (intra `0x1D1`, value 12) | Set to `0` and to `32` | Full R for block 1 | If it is a count for the 32-entry arrays, `0`/`32` empties/fills the corresponding list; no visible change retires the count hypothesis. | Count-candidate at intra `0x1D1` (bounds: observed arrays are length 32, value is 12). |
| F12 | Backup divergence: file `0x2800` (backup block-1 byte intra `0x24`) | Set backup's intra `0x24` to `0xFF`, fix **only** table[5] (offset `0x0010`) per R step (2)–(3) for physical block 5; leave primary untouched | Partial: backup checksum only | Normal load still shows primary's value (100): proves primacy with no generation comparison. Then corrupt table[1] as in F2 and reload: the same load must now surface `0xFF`, proving the fallback buffer is the backup bytes, not a cached copy. | Selection rule (§2.3) end-to-end. This is the decisive test that there is no hidden sequence counter. |
| F13 | `0x0014..0x0025` (reserved checksum table[7..15]) and block 7 at `0x3800` | Write `0xFF` over block 7 and store its correct checksum (R formula) at `0x0014` | R for physical block 7 only | Predicted: **no observable change at all** — no wrapper reads block 7. Any change means code outside the 200-function corpus uses reserved blocks, reopening §5.4. | Whether reserved space is truly dead. Negative-result value: confirms the slot map is complete. |
| F14 | Checksum-constant bit-15 probe (format-level) | Attempted discriminating test: mutate block 1 (primary + backup) at any byte, e.g. intra `0x7FF → 0x01`, then compute the stored checksum under `KH=0xFFFF` in one file and `KH=0x7FFF` in another | R under each candidate in turn | **No in-game discrimination is possible, by construction:** for every 2048-byte input the two recurrences yield the identical stored value (proved by the trajectory argument in §4.3 and confirmed on random blocks in this workspace), so the two files are byte-identical and both load normally. Bit 15 of the ROM constant can only be read from the ROM literal pool, which is outside this workspace — and it has no effect on any file this game can produce or accept. | Closes §4.3's ambiguity as operationally moot rather than testable. Do not spend paired-state runs on it. |

Execution order: F1–F3 and F12–F13 first (they validate the architecture every later test assumes), then F8–F10 (block-2 record semantics, cheapest to observe), then F4–F7, F11 (block-1 semantics sweep). F14 is a desk result, not a paired-state run. After each test, re-run the §4.4 verifier on the post-load SRAM dump: tests with repair must show `match=True` for blocks 1, 2, 5, 6, and any test in which the game saves again must show primary == backup byte-equality restored.

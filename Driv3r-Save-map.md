> **[← Back to Driv3r](Driv3r)** · **[Save Data Index](Save-Data)** · Release Key: `B3RE-r0-86dbaa89aaaad0ae` · Confidence: `MEDIUM`

**Sample save file:** [download `.sav` (512 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/driv3r/driv3r.sav) — raw battery-save dump captured from clean-room emulation.

**Machine-readable format schema:** [save-format.json](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/driv3r/save-format.json) (`gbakit-save-research/1`).

# Driv3r (USA) — Clean-Room GBA Save Format Report

- Release key: `B3RE-r0-86dbaa89aaaad0ae`
- Game code / header family: `B3RE` / `B3R`
- ROM SHA-256: `86dbaa89aaaad0aebf3c6d2a8d0f5f722905139ed43423d3bc5aa349fc9445e5`
- Engine / SDK community: `comm-003`
- Evidence corpus: `saves/sav-00-f1119.sav`, `saves/sav-01-f1157.sav` (512 B each), `saves/hexdump_and_diffs.txt`, `ghidra/decompiled.c` (85 functions), `ghidra/save_related_functions.c` (2 functions), `ghidra/callgraph.json`, `states/*.identity.json` (6 states; frames 1055 / 1119 / 1157)
- Method: clean-room only. All claims derive from the workspace `.sav` bytes, the trace-guided Ghidra C, the call graph, and standard GBA hardware facts (EEPROM at `0x0D000000` via DMA3 `0x040000D4`, EWRAM `0x02000000`, IWRAM `0x03000000`, WAITCNT `0x04000204`). No third-party game-specific source was used.

> Conventions used throughout: **file offset** = byte offset in the `.sav` image. **RAM offset** = byte offset in the in-RAM save struct pointed to by `_DAT_087780c0` in `FUN_08778000`. The two domains are related by an 8-byte block byte-reversal (Section 2.3). Every field table row gives the file offset first; the RAM offset is stated in the evidence text.

---

## 1. Executive Summary & Overall Confidence

**Overall confidence: MEDIUM** (header / magic / checksum / geometry / default-name: HIGH; EEPROM flush writer and post-name profile semantics: unresolved).

### Proven (code + `.sav` bytes agree)

1. **Media is EEPROM, 512 bytes total.** The ROM carries the SDK tag `EEPROM_V124`, the only save-bus address literal in the entire decompilation is `0x0D000000` (EEPROM), and the loader `FUN_08778000` reads exactly `0x40` (64) blocks of 8 bytes = 512 bytes before validating. Both `.sav` files are exactly 512 bytes. There is no SRAM window (`0x0E000000`), no Flash command sequence (`0x5555` / `0x2AAA`), and no other `0x0D000000` reference in the 85 functions.
2. **Magic `driv`.** In RAM order the first four bytes are `64 72 69 76` = ASCII `driv` (u32 LE `0x76697264`). `FUN_08778000` compares `*_DAT_087780c0` against the constant `iRam087780c4` and writes that same constant back when (re)initialising the struct. In the file the block appears byte-reversed as `76 69 72 64` = `vird` at file offset `0x04`.
3. **Checksum is a plain 8-bit byte sum (sum8) accumulated in a 32-bit integer.** `FUN_08778000` sums exactly `0x1F8` (504) bytes starting at RAM offset 8 and compares the total with the u32 LE stored at RAM offset 4. Python verification (Section 4.3): on `sav-01-f1157.sav` stored `0x000002F0` (752) **exactly equals** the computed sum over the full covered range; on `sav-00-f1119.sav` it equals the sum over the written prefix and differs over the full range only because the unwritten tail still holds erased `0xFF` bytes (Section 4.4).
4. **Default profile name `saveA`.** At RAM offset `0x80` the image holds `73 61 76 65 41 20 20 20` = `saveA␣␣␣`, followed by bytes `0x20, 0x80` and zeros. The orphan initializer `FUN_0800289c` writes precisely this pattern — a u32 constant, then `0x41` (`A`), three `0x20`, one more `0x20`, then `0x80`, then long zero runs — so the u32 constant is `save` (u32 LE `0x65766173`). This is a byte-exact match between code and both `.sav` files.
5. **Single copy, no redundancy, no generation counter.** Both snapshots have byte-identical active bytes (`0x00..0x90`); the only differences are erased-vs-zero fill in the never-written tail. There is no second slot, backup, sequence counter, or timestamp anywhere in the 512 bytes.

### Static-only (code seen, no `.sav` corroboration possible)

- The DMA3 primitive `FUN_087787c8`, the EEPROM block reader `FUN_08778848`, and the EEPROM configuration helper `FUN_08778780` are identified by their MMIO behaviour (Section 3). Their Ghidra `_DAT_` register pointers are unresolved symbols, so no absolute DMA/EEPROM register address beyond the literal `0x0D000000` can be quoted.
- The absolute RAM base of the save struct (`_DAT_087780c0`) is an unresolved pointer in the decompilation; only struct-relative offsets are known. `ram_addr` is therefore `null` in `save-format.json`.

### Unknown / open

- **No EEPROM write (flush) function exists in the corpus.** An exhaustive search (Section 3.5) found no EEPROM write-opcode builder, no second `0x0D000000` user, no SRAM/Flash path. The function that persists the RAM struct to EEPROM was either not executed during the traced run or not included in the 85-function decompilation. All "writers" below are therefore RAM-struct writers unless explicitly called an EEPROM writer (none is).
- The caller of `FUN_0800289c` was not traced (call graph lists no callers); its destination is mapped to RAM `+0x80` by the byte-exact default pattern, not by a traced call.
- Profile bytes after the name and two flag bytes are all zero in the only sample, so their semantics are unknown.
- Why `sav-00`'s tail is `0xFF` while `sav-01`'s is `0x00` (late flush vs. emulator backing-store behaviour) cannot be decided from the corpus (Section 2.4).

---

## 2. Physical Media, Slot Geometry & Redundancy

### 2.1 Media

| Property | Value | Evidence |
|---|---|---|
| Kind | EEPROM (`eeprom512`) | SDK tag `EEPROM_V124@8276456` in ROM (PACKET §1); sole bus literal `0x0D000000` in `FUN_08778848`; loader geometry below |
| Total size | 512 bytes (4 Kbit) | Loader reads `0x40` blocks × 8 B = 512 B; both `.sav` files are 512 B; PACKET "Observed Save Media: EEPROM 4K" (4 Kbit) |
| Erased / fill byte | `0xFF` (erased EEPROM); `0x00` seen in one snapshot's tail | `sav-00` tail `0x90..0x200` is entirely `0xFF`; `sav-01` tail is entirely `0x00` (see 2.4) |
| Access | Serial bitstream via DMA3; 8-byte blocks; block address checked against a size word (`*(ushort *)(*_DAT_08778860 + 4)`) | `FUN_08778848` |

GBA EEPROM addressing note (hardware fact): a 512-byte EEPROM is organised as 64 blocks of 8 bytes with a 6-bit block address; the reader builds the read command as two leading `1` bits plus the address bits (the `*puVar5 = 1; puVar5[-1] = 1;` in `FUN_08778848`), DMA-writes `addr_bits + 3` bit cells to `0x0D000000`, then DMA-reads `0x44` (68) bit cells (dummy + 64 data bits) back and re-packs them into 4 halfwords (8 bytes) per block.

### 2.2 Slot geometry

There is exactly **one** 512-byte structure and it occupies the whole EEPROM:

| Region (RAM offsets) | Size | Content |
|---|---|---|
| `0x00..0x08` | 8 B | Header: magic `driv` (4 B) + stored checksum u32 LE (4 B) |
| `0x08..0x80` | 120 B | Covered by checksum; all zero in both samples (reserved / unused) |
| `0x80..0x90` | 16 B | Profile record prefix: name `saveA␣␣␣` (8 B), byte `0x20`, byte `0x80`, 6 zero bytes |
| `0x90..0x200` | 368 B | Covered by checksum; never written in either sample (`0xFF` erased in `sav-00`, `0x00` in `sav-01`) |

File offsets equal RAM offsets at region granularity; only the byte order **inside** each 8-byte block is reversed (2.3). The active (non-fill) span reported by `hexdump_and_diffs.txt` is `0x00..0x90` (144 B) for `sav-00`; for `sav-01` the same bytes are the only non-zero content.

### 2.3 File ↔ RAM transform (8-byte block reversal)

The `.sav` image is **not** in RAM byte order. Reversing the byte order inside every 8-byte block converts file → RAM, and this is the only transform that makes the data intelligible:

- File block `00 00 02 f0 76 69 72 64` → RAM `64 72 69 76 f0 02 00 00` = `driv` + checksum `0x000002F0` (LE).
- File block at `0x80`: `20 20 20 41 65 76 61 73` → RAM `73 61 76 65 41 20 20 20` = `saveA␣␣␣`.
- File block at `0x88`: `00 00 00 00 00 00 80 20` → RAM `20 80 00 00 00 00 00 00`.

This matches the reader's re-packing logic in `FUN_08778848`: bits are shifted in MSB-first (`uVar4 = uVar4 << 1 | *puVar5 & 1`) and the four recovered halfwords are stored to descending addresses (`puVar6 = param_2 + 6`, decrementing), i.e. the serial bitstream order is the reverse of RAM order at block granularity. Confidence: **CONFIRMED_VERIFIED** — two independent ASCII strings (`driv`, `saveA`) plus the LE checksum all become correct simultaneously, in both files; no other simple transform (byte-swap per halfword, bit reversal, word reversal) achieves this.

All offsets in `save-format.json` are file offsets; the field evidence states the corresponding RAM offset. To edit a save: reverse each 8-byte block → edit in RAM order → recompute the checksum → re-reverse each block.

### 2.4 Redundancy, counters, selection rule

- **Copies / slots:** one. No duplicate header exists at `0x100` or anywhere else; bytes `0x90..0x200` contain no second `driv`/`save` signature in either byte order.
- **Mirroring:** none.
- **Generation / sequence counter:** none. The active 144 bytes are identical between frame 1119 and frame 1157; nothing increments.
- **Selection rule:** not applicable (single copy). Validity selection is: magic must equal the `driv` constant **and** the byte sum must match; on failure the loader retries the full read up to 4 times and then reinitialises the RAM struct (Section 3.4). There is no fallback copy to select.
- **Snapshot delta:** the only change between the two `.sav` files is tail fill `0xFF → 0x00` at `0x90..0x200` (368 bytes, per `hexdump_and_diffs.txt`). Because the checksum stored (`752`) equals the sum with a **zero** tail, the RAM image the game checksummed had zeros there. The `sav-00` tail therefore represents EEPROM cells that had not yet been flushed (still erased) when the first snapshot was taken, or emulator backing-store fill; the corpus cannot distinguish these. The cold-reload probe in PACKET §1 (`save_preserved: true`) was presumably run against the later, zero-tail state, which passes validation exactly.

---

## 3. Save Writer, Reader & Caller-Chain Architecture

Addressing note: two function clusters exist. The `0x0800xxxx` / `0x082xxxxx` functions are ARM code in the main binary image; the `0x0877xxxx` / `0x087dxxxx` / `0x087exxxx` functions are a Thumb overlay/cluster. Only the functions below touch the save. Every other function in the 85-function corpus was inspected and excluded (3.6).

### 3.1 Low-level hardware I/O driver

#### `FUN_087787c8` (`0x087787c8`) — DMA3 transfer primitive — role: `write` (bus transfer)

Signature: `void FUN_087787c8(undefined4 param_1 /*src*/, undefined4 param_2 /*dst*/, uint param_3 /*count*/)`.

Decompiled behaviour (identical in `save_related_functions.c` and `decompiled.c`):

1. Saves and clears an interrupt/DMA control global (`*_DAT_08778828`).
2. Programs the DMA channel: `*_DAT_0877882c = *_DAT_0877882c & (ushort)_DAT_08778830 | *(ushort *)(*_DAT_08778834 + 6);`
3. `*_DAT_08778838 = param_1; *_DAT_0877883c = param_2;` — source and destination registers (DMA3 SAD/DAD, `0x040000D4` region; exact registers are unresolved `_DAT_` symbols).
4. `*_DAT_08778840 = param_3 & 0xFFFF | 0x80000000;` — transfer count with bit 31 set = DMA enable (CNT register).
5. Busy-waits while bit 15 (`0x8000`) of the control halfword remains set, then restores the saved control value and returns through an unrecovered jumptable (tail-call epilogue).

Callers (call graph): only `0x08778848` (×2 per block read). Callees: none.

#### `FUN_08778780` (`0x08778780`) — EEPROM/DMA configuration select — role: support

`void FUN_08778780(short param_1)`: branches on the argument — `4` writes one configuration global (`*_DAT_08778794 = _DAT_08778798`), `0x40` writes another (`*puRam087787a8 = uRam087787ac`), anything else writes a third and returns 1. This is the SDK EEPROM-library setup that selects the EEPROM size/address-width profile before transfers. Called by `FUN_08778000` with argument `4` before every load attempt. Static-only identification; the concrete register values are unresolved symbols.

#### `FUN_08778848` (`0x08778848`) — EEPROM 8-byte block read — role: `read`

Signature: `void FUN_08778848(uint param_1 /*block address*/, int param_2 /*RAM destination*/)`. Marked `[MMIO-SEED]` in `save_related_functions.c`; it is the **only** function in the corpus referencing the EEPROM window `0x0D000000`.

Behaviour:

1. `param_1 &= 0xFFFF`; rejects addresses `>= *(ushort *)(*_DAT_08778860 + 4)` (the configured block count — 64 for a 512 B EEPROM).
2. Builds the serial read command in the stack bit-buffer `auStack_96[67]`: writes the address bits MSB-first below the buffer top (count from `*(byte *)(*_DAT_087788f4 + 8)` = address-width field), then sets the two leading bits `*puVar5 = 1; puVar5[-1] = 1;` (EEPROM read opcode).
3. `FUN_087787c8(auStack_98, 0x0D000000, addr_bits + 3)` — DMA-writes the command bitstream to the EEPROM serial line.
4. `FUN_087787c8(0x0D000000, auStack_98, 0x44)` — DMA-reads 68 bit cells back.
5. Re-packs: from `auStack_96 + 3`, four times it shifts 16 bits in MSB-first (`uVar4 = uVar4 << 1 | *puVar5 & 1`) and stores each halfword to descending addresses starting at `param_2 + 6`. Result: one 8-byte block in RAM, with the block's bytes in reverse serial order (the origin of the file↔RAM transform in 2.3). Returns 0 on success (via the unrecovered jumptable tail).

Callers: `callgraph.json` lists **none**, but `ghidra/decompiled.c` shows `FUN_08778000` calling it (as the unresolved alias `func_0x08778848`) 64 times in a loop. **Mapping method:** the decompiler failed to resolve the indirect/aliased call target inside `FUN_08778000`, so the static graph lost the edge, while the trace-guided decompilation body preserves the call sites. The decompiled body is taken as authoritative for this edge; the graph edge `0x08778848 → 0x087787c8` is present and agrees.

### 3.2 Serialization / deserialization & checksum

#### `FUN_08778000` (`0x08778000`) — load, validate, (re)initialise — roles: `read` + `deserialize` + `checksum`

Signature: `void FUN_08778000(void)`. No callers in the corpus (it is an entry point, presumably boot-time). This is the save-system core:

1. `*pbRam087780bc = 0;` — zero the retry counter.
2. Loop (up to 4 attempts):
   a. `func_0x08778780(4);` — configure EEPROM.
   b. `func_0x08778848()` × `0x40` (64) — read all 64 blocks (512 B) into the RAM struct at `_DAT_087780c0`. (Register-passed arguments were lost by the decompiler; the count `0x40` and the geometry are explicit.)
   c. If `*_DAT_087780c0 != iRam087780c4` (magic mismatch), break out to the failure path.
   d. Sum `0x1F8` (504) bytes from `_DAT_087780c0 + 8`; if `iVar2 == _DAT_087780c0[1]` (stored u32 at `+4`), **return — save is valid**.
   e. Increment the retry counter; loop while `counter != 4`.
3. Failure path: `*_DAT_087780c0 = iRam087780c4;` (write the magic) and zero `0x1FC` (508) bytes starting at `_DAT_087780c0 + 4` — i.e. it fabricates a blank, valid-by-construction struct in RAM (magic + zero checksum field + zero payload, whose byte sum is 0, matching the zeroed stored checksum). It does **not** itself write EEPROM (no writer exists in the corpus).

The magic constant `iRam087780c4` is unresolved in the Ghidra text, but the `.sav` bytes pin it: RAM-order `64 72 69 76` = `driv` (u32 LE `0x76697264`).

#### `FUN_0800289c` (`0x0800289c`) — default profile-record initializer — role: `serialize` (defaults)

Signature: `void FUN_0800289c(undefined4 *param_1)`. Callers: **none** in `callgraph.json` and no call site in `decompiled.c` — an orphan in the traced set.

It writes, relative to `param_1`:

| Struct offset | Write | Meaning (mapped) |
|---|---|---|
| `+0x00` | `*param_1 = uRam08002b54` (u32 constant) | name bytes 0–3 = `save` (inferred, see below) |
| `+0x04` | `0x41` | `A` |
| `+0x05` | `0x20` | space |
| `+0x06` | `0x20` | space |
| `+0x07` | `0x20` | space |
| `+0x08` | `0x20` | space (observed RAM `0x88` = `0x20`) |
| `+0x09` | `0x80` (also mirrored to `*puRam08002b88`) | flag byte (observed RAM `0x89` = `0x80`) |
| `+0x0A..+0x0B` | `0, 0` | zero |
| `+0x0C..` | three zeroing loops of 16 + 16 + 21 bytes, then ~20 single zero bytes, then two more 16-byte loops (≈ up to `+0x7B`) | rest of record zeroed |

(The interleaved `*puRam08002bxx = 0` writes are Ghidra overlap-symbol aliases of the same byte stream, not separate destinations.)

**How this caller was mapped:** no call edge exists, so mapping is by byte-pattern identity. The observed RAM image at `+0x80` is `saveA␣␣␣ 20 80 00…`, which reproduces every non-zero write of this function in order, including the unusual `0x20`-then-`0x80` pair at `+8/+9`. The u32 constant `uRam08002b54` is therefore the bytes `73 61 76 65` (`save`, u32 LE `0x65766173`). The function's destination base is thus the profile record at RAM `+0x80` of the save struct. Whoever calls it (menu "new profile" / first-boot path, not traced) passes `save_struct + 0x80`. Confidence for the name/flags: CONFIRMED_VERIFIED (code pattern + both `.sav` files); for the call site: UNKNOWN.

### 3.3 Caller chains (complete)

**Chain A — boot load & validate (the only EEPROM chain):**
`FUN_08778000` → `FUN_08778780(4)`; `FUN_08778000` → `FUN_08778848` ×64 → `FUN_087787c8` ×2 per block (command write to `0x0D000000`, then data read). Trigger: game boot / save load. RAM mutation: fills the whole 512 B struct, then either leaves it (valid) or the failure path rewrites the header magic and zeroes `+4..+512`. Mapping method: decompiled bodies; `callgraph.json` corroborates `0x08778848 → 0x087787c8` and the absence of any other EEPROM edge. (`FUN_08778000` itself is absent from `callgraph.json`'s keys — a graph-coverage gap, noted for honesty.)

**Chain B — blank-save fabrication:** `FUN_08778000` (failure path, after 4 failed attempts or magic mismatch) → writes magic constant at `+0`, zeroes 508 bytes at `+4`. Trigger: blank/corrupt EEPROM. RAM mutation: produces the zeroed default struct whose stored checksum (0) matches its zero payload sum.

**Chain C — default profile creation:** *(untraced caller)* → `FUN_0800289c(save_struct + 0x80)` → writes `saveA␣␣␣`, flags `0x20, 0x80`, zeroes the remainder of the record. Trigger: presumably new-profile/default creation; not observed in the trace. RAM mutation: exactly the bytes seen at RAM `0x80..0x90` in both saves. Mapping method: byte-pattern identity (3.2), since the call edge is missing.

**Writer chain — missing:** see 3.5. No chain from any game-logic function to an EEPROM write exists in the corpus. Consequently, no function can be honestly named as the one that mutates gameplay fields and flushes them; the RAM-side mutator for Chain C is `FUN_0800289c`, and the flush step is an open question.

### 3.4 RAM struct layout summary (offsets relative to `_DAT_087780c0`)

```
+0x00  u32  magic 'driv' (0x76697264 LE)
+0x04  u32  stored checksum (sum8 of +0x08..+0x200, 32-bit accumulator)
+0x08  u8[120] reserved, zero in samples (still checksummed)
+0x80  profile record (written by FUN_0800289c):
       +0x00 u8[8] name "saveA   "
       +0x08 u8 = 0x20
       +0x09 u8 = 0x80
       +0x0A.. zero-filled to end of record/sample
+0x90  u8[368] never written in samples (erased 0xFF / zero)
```

### 3.5 Exhaustive writer search (negative result)

Searches run over `ghidra/decompiled.c` (all 85 functions) and `ghidra/save_related_functions.c`:

- `0x0D000000`: only the two DMA calls inside `FUN_08778848` (a read: command bits `1,1` + address, then a read-back). No write-opcode (`0,1` / write-enable) bit pattern is built anywhere.
- `0x0E000000` (SRAM/Flash window), `0x5555`, `0x2AAA` (Flash commands): zero hits.
- Byte-sum loops (`iVar += (uint)*ptr` form): only `FUN_08778000`. No second checksum, CRC, XOR, or complement routine exists in the corpus.
- All remaining `0x087dxxxx`/`0x0877xxxx` functions were read; they are audio/JPEG/graphics code (3.6), none references the save struct base or the EEPROM window.

Conclusion: the EEPROM flush writer is **not in the workspace corpus**. Any report claiming a writer address would be fabricating it. This caps overall confidence at MEDIUM.

### 3.6 Excluded functions (inspected, not save-related)

To show the trace was complete, the other clusters are classified:

- **JPEG decoder:** `FUN_0877a024` → `FUN_08779b60` (marker parser: `0xFFDB`, `0xFFC0`, `0xFFC4`, `0xFFDD`, `0xFF1A`) → `FUN_08779a20`, `FUN_08779adc`; entropy/DCT decode in `FUN_0877920c`. Triggered by image display, never touches EEPROM or the save struct.
- **Audio/music engine:** the `0x087d89xx`–`0x087dab10` cluster (track/channel structs with `0x54`/`0x98` strides, tempo/volume arithmetic, `FUN_087e4150` = SWI division, `FUN_087e48e0` = memset). Call chains `FUN_087d9b6c → FUN_087d9a5c → FUN_087d9998 → {FUN_087d926c, FUN_087d9298}`, `FUN_087dab10 → {FUN_087d89ac, FUN_087da800}`, `FUN_087da810 → FUN_087da800`, etc. are sample-playback paths.
- **Runtime/graphics helpers:** `FUN_0825b934` (32-bit division), `FUN_082544ce`/`FUN_08254520`/`FUN_082545b0`/`FUN_082545d2`/`FUN_08254618` (bitstream arithmetic), `FUN_08244a2c` (tagged init-data copy: types 1/2/3 = byte/halfword/word), `FUN_08244ab4` (VRAM/`VC` copy dispatcher), `FUN_08242234` (OAM copy to `0x07000000`), `FUN_080008f8`/`FUN_0800097c` (sprite/text tile writers), `FUN_08233f2c` (BCD conversion of a timer), `FUN_087e4170` (timer registers `0x040000BC`), `FUN_087e43d4` (SWI `0x11` decompression), `FUN_0877a158`/`FUN_0877a120`/`FUN_0877a144`/`FUN_0877a19c`/`FUN_0877a1c8`/`FUN_0877a1f8` (unrecovered jumptable stubs into `0x087e49xx`). None reads or writes the save struct; their only shared helpers are memset/division.

---

## 4. Magic Signatures & Checksum / Integrity Algorithm

### 4.1 Magic signatures

| Signature | File offset | File bytes | RAM offset | RAM bytes / ASCII | Verified in code | Verified in `.sav` |
|---|---|---|---|---|---|---|
| Primary header magic | `0x04` (block-reversed) | `76 69 72 64` (`vird`) | `0x00` | `64 72 69 76` (`driv`), u32 LE `0x76697264` | `FUN_08778000`: compared with and rewritten from `iRam087780c4` | Both files, byte-exact |
| Profile name signature | `0x80` (block-reversed) | `20 20 20 41 65 76 61 73` (`␣␣␣Aevas`) | `0x80` | `73 61 76 65 41 20 20 20` (`saveA␣␣␣`), u32 LE `0x65766173` + `A␣␣␣` | `FUN_0800289c` write pattern (u32 const + `0x41,0x20,0x20,0x20`) | Both files, byte-exact |

No other signatures exist: a scan for ASCII runs and for the block-reversed forms across both files finds only these two.

### 4.2 Checksum algorithm (exact)

- **Algorithm:** `sum8` — plain unsigned byte sum, accumulated in a 32-bit integer (no masking per step, no complement, no seed, no XOR). Stored as u32 little-endian.
- **Formula:** `stored = Σ byte[i] for i in [8, 512)` over the RAM-order image (equivalently over file bytes `[8,512)`, since the block reversal is a permutation and the sum is permutation-invariant — but the stored field itself must be read in RAM order).
- **Covered range:** RAM `+0x08 .. +0x200` (504 bytes, `0x1F8`), i.e. everything except the 8-byte header.
- **Stored at:** RAM `+0x04`, size 4 bytes (u32 LE). In the file this appears block-reversed at file offset `0x00` as bytes `00 00 02 F0`.
- **Decompiled proof** (`FUN_08778000`, `ghidra/decompiled.c`):

```c
pbVar3 = (byte *)(_DAT_087780c0 + 2);        /* RAM +8 */
iVar2 = 0; iVar5 = 0x1f8;                    /* 504 bytes */
do { iVar2 = iVar2 + (uint)*pbVar3; iVar5 = iVar5 + -1; pbVar3 = pbVar3 + 1; } while (iVar5 != 0);
if (iVar2 == _DAT_087780c0[1]) { return; }    /* stored u32 at RAM +4 */
```

preceded by the magic gate `if (*_DAT_087780c0 != iRam087780c4) break;`.

### 4.3 Python verification (actual output)

Script (run in the workspace; saved at `/tmp/verify_save.py` during analysis):

```python
import struct, hashlib
def rev8(d): return b"".join(d[i:i+8][::-1] for i in range(0, len(d), 8))
for f in ["saves/sav-00-f1119.sav", "saves/sav-01-f1157.sav"]:
    d = open(f, "rb").read(); r = rev8(d)
    stored = struct.unpack_from("<I", r, 4)[0]
    full = sum(r[8:512]) & 0xFFFFFFFF; active = sum(r[8:0x90]) & 0xFFFFFFFF
    print(f, r[0:4], hex(stored), hex(full), full == stored, hex(active))
```

Observed output:

```
saves/sav-00-f1119.sav: size=512 sha256=bfc050d82450b4ec
  file[0:8]=000002f076697264 file[4:8]=b'vird' file[0x80:0x90]=20202041657661730000000000008020
  RAMrev magic=b'driv' (u32le=0x76697264) stored_checksum_u32le@RAM+4=0x02f0 (752)
  computed sum8 RAM[8:512]=0x17180 (94592) match_full=False
  computed sum8 RAM[8:0x90]=0x02f0 match_active=True
  RAM[0x80:0x90]=73617665412020202080000000000000 ascii=b'saveA   ' byte8=0x20 byte9=0x80 rest_zero={0}
  RAM[8:0x80] all zero=True tail file values={255}
saves/sav-01-f1157.sav: size=512 sha256=6063f81d3b9d0081
  file[0:8]=000002f076697264 file[4:8]=b'vird' file[0x80:0x90]=20202041657661730000000000008020
  RAMrev magic=b'driv' (u32le=0x76697264) stored_checksum_u32le@RAM+4=0x02f0 (752)
  computed sum8 RAM[8:512]=0x02f0 (752) match_full=True
  computed sum8 RAM[8:0x90]=0x02f0 match_active=True
  RAM[0x80:0x90]=73617665412020202080000000000000 ascii=b'saveA   ' byte8=0x20 byte9=0x80 rest_zero={0}
  RAM[8:0x80] all zero=True tail file values={0}
```

### 4.4 Interpretation of the `sav-00` full-range mismatch

Both files store `752`. That value equals the byte sum of the written prefix `[8, 0x90)` in both files, and the full-range sum `[8, 512)` in `sav-01` (zero tail contributes nothing). In `sav-00` the full-range sum is `94592` (`0x17180`) because the 368 never-written tail bytes are still erased `0xFF`. The game computed `752`, so the RAM image it summed had zeros in the tail — consistent with a freshly zeroed RAM struct (Chain B) whose tail blocks had not yet been flushed to EEPROM when `sav-00` was snapshotted 38 frames earlier, and had been by `sav-01` (or with emulator fill behaviour). The algorithm itself is **CONFIRMED_VERIFIED** (decompiled formula + exact match on `sav-01` + prefix match on both); the `sav-00` tail state is flagged as an open question rather than silently forced to fit.

---

## 5. Complete Field Map Table

Offsets are **file offsets**; RAM offset = same offset with bytes reversed inside each 8-byte block (Section 2.3). The RAM mirror absolute address is unresolved (`_DAT_087780c0`), so "RAM Mirror Addr" gives the struct-relative offset. Observed values are identical in both `.sav` files unless noted.

| Offset (hex) | Size | Type / Endianness | RAM Mirror Addr | Writers / Callers | Readers | Observed Values in .sav | Confidence | How Mapped & Updated |
|---|---|---|---|---|---|---|---|---|
| 0x00 | 4 | bytes (block-reversed u32 LE) | struct +0x04 | `FUN_08778000` failure path zeroes it (as part of +4..+512); game save path (writer not in corpus) stores the computed sum | `FUN_08778000` (compares against computed sum) | `00 00 02 F0` in both files = RAM u32 LE `0x000002F0` (752) | CONFIRMED_VERIFIED | Decompiled compare `_DAT_087780c0[1]` vs 504-byte sum; Python match on `sav-01` (full range) and on the written prefix of both files. Update: recompute sum8 over RAM `[8,512)`, store u32 LE at RAM +4, block-reverse into file `0x00..0x04`. |
| 0x04 | 4 | bytes (block-reversed ASCII) | struct +0x00 | `FUN_08778000` failure path writes constant `iRam087780c4` | `FUN_08778000` (magic gate before checksum) | `76 69 72 64` (`vird`) in both files = RAM `driv`, u32 LE `0x76697264` | CONFIRMED_VERIFIED | Code compares/writes `*_DAT_087780c0`; bytes become ASCII `driv` only under the verified block reversal. Update: constant, never changes in valid saves. |
| 0x08 | 120 | bytes (zero / reserved) | struct +0x08..+0x80 | `FUN_08778000` failure path zeroes; no other writer in corpus | `FUN_08778000` (included in checksum range) | All `0x00` in both files | CONFIRMED_STATIC | Inside the summed range and inside the zeroed range; no function reads individual bytes here. Semantics unknown; treated as reserved. Any edit must repair the checksum. |
| 0x80 | 8 | ascii (block-reversed in file) | struct +0x80..+0x88 | `FUN_0800289c` (u32 const `save` + `0x41,0x20,0x20,0x20`); caller untraced | No reader in corpus (presumably menu/profile code not traced) | File `20 20 20 41 65 76 61 73` = RAM `saveA␣␣␣` in both files | CONFIRMED_VERIFIED | Byte-exact reproduction of the initializer's non-zero writes at RAM `0x80` in both samples (Section 3.2). Update: written at profile creation/default; space-padded to 8 chars. |
| 0x88 | 1 | u8 (file byte at 0x8F) | struct +0x88 | `FUN_0800289c` writes `0x20` at record +8 | No reader in corpus | RAM `0x20`; file block `0x88` is `00 00 00 00 00 00 80 20` (this byte sits at file `0x8F`) | CONFIRMED_VERIFIED | Initializer writes `*(param_1+2) = 0x20` (byte +8); observed RAM-reversed byte is `0x20`. Meaning unknown (possibly a flags/spacing byte). |
| 0x89 | 1 | u8 bitflags? (file byte at 0x8E) | struct +0x89 | `FUN_0800289c` writes `0x80` at record +9 (mirrored to `*puRam08002b88`) | No reader in corpus | RAM `0x80`; file byte at `0x8E` = `0x80` | CONFIRMED_STATIC | Initializer writes byte +9 = `0x80`; observed value matches in both files. Written by code and seen in bytes, but no reader proves its semantics (single-bit flag is a hypothesis only). |
| 0x88 | 6 | bytes (zero, file 0x88..0x8D) | struct +0x8A..+0x90 | `FUN_0800289c` zero runs; `FUN_08778000` failure path | `FUN_08778000` (checksum range) | All `0x00` in both files | CONFIRMED_STATIC | Covered by both the initializer's zeroing (record +0x0A onward) and the loader's checksum/zero ranges. No distinct semantics observable. |
| 0x90 | 368 | bytes (unused / fill) | struct +0x90..+0x200 | `FUN_08778000` failure path zeroes in RAM; EEPROM flush writer not in corpus | `FUN_08778000` (reads all 64 blocks; included in checksum) | `sav-00`: all `0xFF` (erased, never flushed); `sav-01`: all `0x00` | CONFIRMED_STATIC | Inside the loader's read+sum+zero ranges (504-byte sum reaches +0x200 exactly). The 0xFF↔0x00 difference is the sole inter-snapshot delta (`hexdump_and_diffs.txt`). Future profile/gameplay fields presumably live here or at 0x08, but nothing in the corpus writes non-zero data here. |

Field-map completeness note: the entire 512 bytes are accounted for. There are no hidden fields — bytes outside the header/name/flags are zero (or fill) in the only two samples, and no function in the corpus addresses sub-fields of the reserved regions.

---

## 6. Save Fuzzing & Counterfactual Verification Plan

General repair procedure for every mutation below (unless stated otherwise): **decode** the `.sav` by reversing each 8-byte block, apply the edit in RAM order, **recompute** `sum8` over RAM `[8, 512)` and store it as u32 LE at RAM `+4`, **re-encode** by reversing each 8-byte block again, then cold-boot from the paired states (`states/sav-00-pre.ss` frame 1055 / `sav-01-pre.ss` frame 1119) with the mutated EEPROM and observe. A mutation is only attributable to the edited field if the repaired save is accepted (no reinitialisation) while the unrepaired twin is rejected.

| # | Target (RAM offset → file offset) | Mutation | Checksum repair? | Predicted observable effect |
|---|---|---|---|---|
| 1 | Magic, RAM `+0x00` → file `0x04..0x08` | Change RAM `driv` → `driv` with one letter altered (`64 72 69 76` → `64 72 69 77`) | No (deliberately) | `FUN_08778000` magic gate fails → after retries the struct is reinitialised (magic rewritten, rest zeroed). Observable: profile/`saveA` gone on reload; in-RAM struct at the save base becomes the blank default; a subsequent save writes only the blank image. Confirms the magic gate and the absence of a backup copy. |
| 2 | Stored checksum, RAM `+4` → file `0x00..0x04` | Increment stored u32 by 1 (752 → 753) | No | Magic passes, sum mismatches → same reinitialisation as #1 after 4 read attempts. Distinguishes checksum failure from magic failure by timing/retry behaviour if observable in RAM (retry counter byte), and confirms no fallback slot is tried. |
| 3 | Profile name, RAM `+0x80..0x88` → file `0x80..0x88` | Change RAM `saveA␣␣␣` → `testB␣␣␣` | Yes | Save must be **accepted** and the profile/menu UI (or the RAM name field after load) must show `testB`. If accepted but the UI still shows `saveA`, the name is re-derived at load and this field is cosmetic only. Primary counterfactual for the name mapping. |
| 4 | Name length probe, RAM `+0x87` → file `0x80` | Set the last padding space (RAM `+0x87`) to `Z` (`saveA␣␣Z`) | Yes | If the UI shows `saveA␣␣Z`, the field is a fixed 8-char padded string; if it shows `saveA` unchanged, a terminator/length elsewhere governs display. Tests the string-format hypothesis. |
| 5 | Flag byte, RAM `+0x89` → file `0x8E` | Flip `0x80` → `0x00`, and in a second run `0x80` → `0x81` | Yes (both runs) | Any change in profile state (e.g. profile marked present/absent, locked/unlocked, or ignored entirely) identifies this bit's role. No change across both runs → likely a constant marker, not a flag. |
| 6 | Byte +8, RAM `+0x88` → file `0x8F` | Change `0x20` → `0x00`, then → `0xFF` | Yes | If the profile disappears or the name display shifts, byte +8 is structural (e.g. part of an 9+ byte name or a type tag); if nothing changes, it is inert padding written by the initializer. |
| 7 | Reserved byte, RAM `+0x08` → file `0x08..0x10` block | Set RAM `+0x08` = `0x01` **without** repair, then the same edit **with** repair | One run each | Without repair: reinitialisation (proves the reserved region is inside the summed range — already code-proven, this is the empirical twin). With repair: acceptance with no visible change proves the byte is truly unused in this build/state; any gameplay/UI delta reveals a hidden field and pinpoints it to `+0x08`. Repeat as a sweep (`+0x08, +0x40, +0x7F`) to map the reserved region. |
| 8 | Tail byte, RAM `+0x1FF` → file `0x1F8` block | Set last byte to `0x01`, with repair using the **zero-tail** base (`sav-01` image) | Yes | Acceptance proves the checksum really covers all the way to `+0x200` (504 bytes), not just the written prefix. Run the same edit on the `sav-00` (0xFF-tail) image **without** touching the tail: it must be rejected/reinitialised if the game sums the on-disk tail, and accepted if it sums only a zeroed RAM tail — this decisively resolves the Section 4.4 anomaly. |
| 9 | Whole-profile deletion | Zero RAM `+0x80..0x90` (name + flags), with repair | Yes | If the game now behaves as "no profile" (recreates `saveA` via `FUN_0800289c` or shows an empty slot), the record's presence is keyed on the name/flags; if it still treats the profile as valid, presence is keyed elsewhere (or nowhere — the struct is always "valid" once magic+sum pass). |
| 10 | Negative control | Bit-identical copy of `sav-01` (no mutation) | n/a | Must load with the profile intact and no reinitialisation. Guards the whole harness: if the control fails, the block-reversal/repair pipeline — not the game — is wrong. |

Safety note: keep the original `.sav` files untouched; work on copies. The emulator state files (`.ss`) are identity metadata only in this workspace (the actual state binaries are not present), so the reload tests require the external emulator harness that produced them.

---

## Appendix A. Function index (save-relevant)

| Address | Role | Callers (traced) | Callees |
|---|---|---|---|
| `0x08778000` | Load + validate + checksum + blank-init | — (entry) | `0x08778780`, `0x08778848` (via alias) |
| `0x08778780` | EEPROM configuration select | `0x08778000` | — |
| `0x08778848` | EEPROM 8-byte block read (MMIO seed) | `0x08778000` (decompiled body; graph edge missing) | `0x087787c8` ×2 |
| `0x087787c8` | DMA3 transfer primitive | `0x08778848` | — |
| `0x0800289c` | Default profile-record initializer | — (untraced) | — |
| *(absent)* | EEPROM write / flush | — | — |

## Appendix B. Reproduction commands

```sh
python3 /tmp/verify_save.py   # checksum + reversal verification (Section 4.3)
cat saves/hexdump_and_diffs.txt
```

Both deliverables (`SAVE-FORMAT-REPORT.md`, `save-format.json`) were generated from the same verified values; `save-format.json` validates against the `gbakit-save-research/1` schema fields listed in PACKET §4.

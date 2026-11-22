> **[← Back to Ice Age 2 - The Meltdown](Ice-Age-2-The-Meltdown)** · **[Save Data Index](Save-Data)** · Release Key: `BIAP-r0-d45e90e663b787b5` · Confidence: `MEDIUM`

**Sample save file:** [download `.sav` (512 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/ice-age-2-the-meltdown/ice-age-2-the-meltdown.sav) — raw battery-save dump captured from clean-room emulation.

**Machine-readable format schema:** [save-format.json](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/ice-age-2-the-meltdown/save-format.json) (`gbakit-save-research/1`).

# GBA Save Format — Clean-Room Reverse-Engineering Report

- Title: Ice Age 2 - The Meltdown (Europe) (En,Fr,De,Es,It,Nl)
- Release key: `BIAP-r0-d45e90e663b787b5`
- Game code / header family: `BIAP` / `BIA`
- ROM SHA-256: `d45e90e663b787b57e5630ba74b8f1e462df0614f0253f21832f424d9ec065cd`
- Engine/SDK community: `comm-006`
- Corpus used: `saves/cap-00-future-0.sav`, `saves/cap-01-future-1.sav` (512 B each), `saves/hexdump_and_diffs.txt`, `ghidra/decompiled.c` (270 functions), `ghidra/save_related_functions.c` (2 MMIO seeds, 4 functions), `ghidra/callgraph.json` (270 nodes). No third-party game-specific source was used. Hardware constants are the standard GBA map given in `PACKET.md` (EEPROM `0x0D000000` via DMA3 `0x040000D4`, EWRAM `0x02000000`, IWRAM `0x03000000`, WAITCNT `0x04000204`, SRAM/Flash `0x0E000000`).
- Confidence vocabulary used below: **verified** = proven by both decompiled code and `.sav` bytes; **static-only** = proven in decompiled code with no matching populated `.sav` sample; **hypothesis/unknown** = not proven.

## 1. Executive Summary & Overall Confidence

**Overall confidence: MEDIUM** (header subsystem HIGH; slot payload semantics LOW because both samples contain only blank/invalid slots).

What was proven (verified, code + bytes):

1. Media is EEPROM, 512 bytes total (`EEPROM 4K` = 4 Kbit), accessed as 64 blocks of 8 bytes through the serial EEPROM port `0x0D000000` driven by DMA (`FUN_08041b14` writes the `0x80000000`-flagged DMA control word; `FUN_08041b94`/`FUN_08041c58` build MSB-first serial bitstreams). No SRAM/Flash path exists in the corpus: no `0x0E000000`, `0x5555`, or `0x2AAA` token occurs anywhere in `ghidra/decompiled.c` (grep count 0), and no SDK save tag string was detected in the ROM per `PACKET.md`.
2. Layout is one 40-byte global header at EEPROM offset `0x00` plus three independent 152-byte slots at `0x28`, `0xC0`, `0x158`, plus a 16-byte never-addressed tail at `0x1F0`. Slot base formula is proven arithmetically from `FUN_0802f410`: `(slot * 0x13 + 5) * 8 = slot * 152 + 40`.
3. Integrity is a signed 16-bit additive checksum (`FUN_0802f460`): the sum of all signed little-endian `i16` words of a record, in the **in-RAM representation**, must be `0`. The header checksum word is stored at RAM offset `0x0E` (halfword index 7) as the negated sum of the other words, proven in `FUN_0802ef20` and `FUN_0802f484` and numerically verified on both `.sav` files (computed == stored, total == 0).
4. The `.sav` file byte order is **not** the RAM byte order: within each 8-byte EEPROM block the file stores bytes reversed relative to RAM. This transform is proven two independent ways (Section 4): (a) it makes the header `i16` sum exactly 0 on both samples, while a direct little-endian file sum gives 254; (b) the blank-slot writer in `FUN_0802efe8` sets RAM bytes 0, 1, 2 cumulatively to `0xFF` before writing slots 0, 1, 2, and the files show `0xFF` at block-relative file offsets 7; 7,6; 7,6,5 respectively.
5. Magic is the 8 ASCII bytes `300ABG2I` at file offset `0x00` (RAM-domain `I2GBA003` after the block-reversal transform). It is present in both samples and is checked in code by the 8-byte compare loop in `FUN_0802ef8c` together with the zero-sum test.

What remains open:

- Slot payload field semantics: both samples contain only blank slots (all `0x00`/`0xFF`, checksums non-zero = invalid). No populated/gameplay slot sample exists in this corpus, and **no non-blank slot writer call site exists** in `ghidra/decompiled.c` (only header writes and the blank-slot writer call `FUN_0800cb88`). The per-slot serializer/deserializer beyond the checks in `FUN_0802f37c`/`FUN_0802f3e4` and the unresolved callee `func_0x0801b788` (called, but its body is not among the 270 decompiled functions and it has no `ghidra/callgraph.json` node) is therefore unknown.
- Absolute RAM mirror addresses: every save buffer is reached through an unresolved literal-pool pointer (`_DAT_0802ef7c`, `_DAT_0802efbc`, `_DAT_0802f4c0`, `*(global + 0x28)`, …). The ROM literal values are not in this corpus, so no `0x02xxxxxx`/`0x03xxxxxx` address can be honestly named. Offsets within each buffer are proven; base addresses are UNKNOWN.
- The exact EEPROM chip-type descriptor (the struct dereferenced as `*_DAT_08041bac + 4` = capacity in blocks, `+ 8` = address-bit count in `FUN_08041b94`/`FUN_08041c58`) is static-only; 6 address bits for 64 blocks is inferred from the 512-byte media, not read from the descriptor bytes.
- Semantics of header RAM bytes `0x08..0x0D` beyond "one counter-like byte at RAM `0x0B` changed between the two captures" (Section 5).

Cold-reload probe context from `PACKET.md` is consistent with these findings: mutating file offset `0x8` (the high byte of the header checksum in file order) was confirmed to break integrity, the game reverted to a blank save and rewrote it, and the save was preserved on load. That is exactly the `FUN_0802ef8c` → `FUN_0802efe8` failure path (Section 3).

## 2. Physical Media, Slot Geometry & Redundancy

### 2.1 Media

| Property | Value | Evidence |
|---|---|---|
| Kind | EEPROM (`eeprom512`) | `0x0D000000` serial transfers in `FUN_08041b94`/`FUN_08041c58`; `PACKET.md` observed media `EEPROM 4K` |
| Total size | 512 bytes | Both `.sav` files are 512 B; address space used by code is `0x00..0x1EF` plus tail |
| Block geometry | 64 blocks × 8 bytes | `FUN_0800cb20`/`FUN_0800cb88` convert byte offset/length with `>> 3`; each block read/write moves 4 × `u16` = 8 B |
| SDK tag | none | `PACKET.md`: `SDK Save Tags in ROM: none detected` |
| Dominant fill | `0x00` | `saves/hexdump_and_diffs.txt`: `background_fill=0x00`; 512 B files contain only header bytes plus `0x00`/`0xFF` |
| Erased/unwritten value | `0xFF` | Untouched regions read `0xFF` (slot trailers `+0x90..+0x97`, tail `0x1F0..0x1FF`); the blank writer only writes `0x90` of each `0x98` slot, leaving the last block erased |
| Byte-order transform | File = RAM bytes reversed within each 8-byte block | Section 4 proof |

### 2.2 Geometry

All offsets below are EEPROM (`.sav` file) offsets. RAM offsets for the header are numerically the same record offsets; only the byte order inside each 8-byte block differs (Section 4).

| Region | Offset | Size | End (exclusive) | Role | Provenance |
|---|---:|---:|---:|---|---|
| Global header | `0x000` | `0x28` (40) | `0x028` | Magic, global fields, header checksum | `FUN_0800cb20(0, 0x28, …)`, `FUN_0800cb88(0, 0x28, …)` in `FUN_0802ef20`/`FUN_0802ef8c`/`FUN_0802f484` |
| Slot 0 | `0x028` | `0x98` (152) | `0x0C0` | Per-game slot 0 | `(0 * 0x13 + 5) * 8 = 40` |
| Slot 1 | `0x0C0` | `0x98` (152) | `0x158` | Per-game slot 1 | `(1 * 0x13 + 5) * 8 = 192` |
| Slot 2 | `0x158` | `0x98` (152) | `0x1F0` | Per-game slot 2 | `(2 * 0x13 + 5) * 8 = 344` |
| Tail | `0x1F0` | `0x10` (16) | `0x200` | Never addressed by any traced read/write; all `0xFF` | Exhaustive `0x98`/`0x28` size grep (Section 3); observed bytes |

Per-slot internal split (static, from `FUN_0802efe8`): the blank/init writer writes only the first `0x90` bytes (`FUN_0800cb88(slot_base, 0x90, buf)`) while readers always read `0x98` (`FUN_0802f410`) and the slot checksum covers `0x98` (`FUN_0802f3e4`). Bytes `slot+0x90 .. slot+0x97` are therefore a never-written-by-init trailer that retains the erased `0xFF` value in both samples — observed exactly so in both files.

### 2.3 Redundancy, counters, selection rule

- **No mirroring/backup copy exists.** There is exactly one header and one copy of each slot. `ghidra/callgraph.json` and a full-text search of `ghidra/decompiled.c` show EEPROM accesses only at byte offsets `0`, `0x28 + slot * 0x98` (read size `0x98`, blank-write size `0x90`). No second header address, no A/B generation pair, and no sequence/generation counter used for copy selection was found.
- **Selection rule is by explicit index, not by recency.** `FUN_0802f37c` iterates `slot = 0, 1, 2` in order, reads each with `FUN_0802f410(slot)`, validates each with `FUN_0802f3e4(slot)`, and records a per-slot validity bool at `*(global + 0x50 + slot)`. There is no newest-wins comparison and no counter comparison anywhere in the save stack.
- **Header counter-like byte:** the only byte that changed between the two captures inside the header (apart from its checksum compensation) is RAM byte `0x0B` / file byte `0x0C`, `0x00 → 0x01` (Section 5). It is not used for slot selection; its gameplay meaning is UNKNOWN. There is no evidence of a generation counter in any slot (slots are byte-identical between captures).
- **Failure behaviour (redundancy substitute):** if the header fails magic or checksum at boot, `FUN_0802efe8` does not fall back to a backup; it recreates a default header (`FUN_0802f484`), zeroes the shared `0x98` scratch buffer (`FUN_0802f058`), and blanks all three slots. This matches the `PACKET.md` mutation probe ("reverted to blank on mutation", "save rewritten after mutation").

## 3. Save Writer, Reader & Caller-Chain Architecture

### 3.0 How callers were mapped (method)

1. Seeds: `ghidra/save_related_functions.c` names two MMIO seeds, `0x08041b94` (EEPROM read-block) and `0x08041c58` (EEPROM write-block), both hitting `0x0D000000`, plus their DMA helper `0x08041b14` and verify wrapper `0x08041db8`.
2. `ghidra/callgraph.json` was queried programmatically for `callers`/`callees` of every seed and of the mid-level wrappers. Note: the callgraph's `callees` lists are incomplete for the mid-level layer (e.g. `0x0800cb20` lists `callees: []` although its body calls `func_0x08041b94`), because most functions end in unrecovered jumptables. Edges were therefore confirmed by full-text search of `ghidra/decompiled.c` for `FUN_0800cb20(`, `FUN_0800cb88(`, `func_0x08041b94`, `func_0x08041c44`, `func_0x08041db8`, and each manager function name. Every edge reported below was seen in a function body, and callgraph agreement/disagreement is stated per edge.
3. Address arithmetic was evaluated symbolically: `FUN_0800cb20`/`FUN_0800cb88` take (byte_offset, byte_length, RAM buffer); `FUN_0802f410`'s expression `(param_1 * 0x13 + 5) * 8` was expanded for slots 0–2.
4. RAM-field mutations "before flushing" are reported only where a caller body visibly writes through a pointer immediately before calling `FUN_0802ef20` (header flush) or a `FUN_0800cb88` write. Where the base pointer is an unresolved `_DAT_` literal, that limitation is stated instead of inventing an address.

### 3.1 Low-level hardware I/O driver (EEPROM serial via DMA)

| Function | Role | Callers (callgraph + body-confirmed) | Behaviour |
|---|---|---|---|
| `0x08041b14` | DMA transfer primitive | `0x08041b94`, `0x08041c58` (callgraph `callers` agrees) | Saves/clears a control global (`*_DAT_08041b74 = 0`), merges a WAITCNT-style field (`*_DAT_08041b78 & mask \| *(u16 *)(*_DAT_08041b80 + 6)`), stores src/dst to two consecutive DMA registers (`*_DAT_08041b84 = param_1`, `*_DAT_08041b88 = param_2` — consistent with DMA3 SAD/DAD at `0x040000D4`/`0x040000D8`), writes `param_3 & 0xFFFF \| 0x80000000` to the control register (DMA enable), then busy-waits on the control high bit (`while ((uVar2 & 0x8000) != 0)`) and restores the saved control value. Exact register addresses are `_DAT_`-masked (static-only). |
| `0x08041b94` | EEPROM read one 8-byte block | `0x08041db8` (callgraph), and mid-level `FUN_0800cb20` (body-confirmed; callgraph omits this callee edge) | Rejects `block >= *(u16 *)(desc + 4)` (capacity in blocks). Builds the read command bitstream on the stack (address bits shifted MSB-first, start/opcode bits `*puVar5 = 1; puVar5[-1] = 1`), DMAs `addr_bits + 3` halfwords to `0x0D000000`, then DMAs `0x44` (68) halfwords back from `0x0D000000`, and reconstructs 4 × `u16` MSB-first (`uVar4 = uVar4 << 1 \| *puVar5 & 1`, 16 steps each) storing them in reverse word order at `param_2 + 6, +4, +2, +0`. Returns 0 on success. |
| `0x08041c58` | EEPROM write one 8-byte block | via wrapper `0x08041c44` only | Rejects out-of-capacity blocks. Serialises 4 × `u16` data (64 bits, MSB-first) followed by the block address bits into a stack bitstream with start/stop framing (`*puVar6 = 0; puVar6[-1] = 1`), DMAs `addr_bits + 0x43` halfwords to `0x0D000000`, then polls the EEPROM data line (`uRam0d000000 & 1`) with a timer-derived timeout (`0x88` tick budget, `_DAT_08041d44` counter with `0xE4` wrap) until the write cycle completes; `param_3 != 0` requests the wait. |
| `0x08041c44` | Write-block wrapper | `FUN_0800cb88` (body-confirmed; not a callgraph node edge) | `func_0x08041c58(param_1, param_2, 1)` — always waits for write completion. |
| `0x08041db8` | Verify one block (read-back compare) | `FUN_0800cb88` (body-confirmed) | Reads the block into a stack buffer via `FUN_08041b94` and compares 4 × `i16` against the source; returns `0x8000` on first mismatch, 0 if all four match. |
| `0x08041acc` | Bus/chip-type select helper | `FUN_0800cc00` (body-confirmed) | `param_1 == 4` selects one saved bus configuration (`*_DAT_08041ae0 = _DAT_08041ae4`, returns 0); `0x40` and other values select alternates and return 1. Used as an EEPROM-presence/type probe. |
| `0x08041aa0` / `0x08041ac4` | CPU helpers | — | `software_interrupt(0xB)` (CpuSet-style) and `software_interrupt(5)` (VBlank wait). Not save-path functions; listed only because they sit in the seed neighbourhood of `ghidra/save_related_functions.c`. |

There is **no** SRAM byte-copy driver and **no** Flash `0x5555`/`0x2AAA` command sequence anywhere in `ghidra/decompiled.c` (grep count 0 for `0e000000`, `0x5555`, `0x2aaa`). The only save media path is the EEPROM serial path above.

### 3.2 Mid-level EEPROM block layer

| Function | Role | Callers | Behaviour |
|---|---|---|---|
| `0x0800cc00` | EEPROM session open / chip identify | `FUN_0800cb20`, `FUN_0800cb88` (body-confirmed) | Saves WAITCNT-style registers (`*_DAT_0800cc28 = *_DAT_0800cc2c`, `*_DAT_0800cc30 = (short)_DAT_0800cc34`, `*puVar1 = 0`), then returns `FUN_08041acc(4) == 0` — i.e. "EEPROM present" gate checked before every transfer. |
| `0x0800cc40` | EEPROM session close | `FUN_0800cb20`, `FUN_0800cb88` (body-confirmed) | Restores the saved register: `*_DAT_0800cc4c = *_DAT_0800cc50`. |
| `0x0800cb20` | **Read** `length` bytes at byte `offset` into RAM | `0x0802ef20`, `0x0802ef8c`, `0x0802f410` (callgraph `callers` agrees exactly) | Converts `offset >>= 3`, `length >>= 3` to block units. If `FUN_0800cc00()` reports no EEPROM, returns 0. Otherwise per block: up to 3 attempts (`iVar3 = 3`, retry while `FUN_08041b94` returns non-zero), advancing RAM by 8 and block by 1. Closes with `FUN_0800cc40()`; returns 1 on full success, 0 on failure. |
| `0x0800cb88` | **Write + verify** `length` bytes at byte `offset` from RAM | `0x0802ef20`, `0x0802efe8`, `0x0802f484` (callgraph `callers` agrees exactly) | Same block conversion and gate. Per block: calls `FUN_08041c44` (write) then `FUN_08041db8` (read-back verify), retrying the pair up to 3 times while verify fails; advances RAM by 8. Returns 1 on success, 0 on failure. Every EEPROM write in the game goes through this verified-write path. |
| `0x0800cb18` | No-op stub | `0x0802efe8` | Empty body (`return`). Called once at boot before validation; no effect. |

### 3.3 Checksum / serialisation helpers

| Function | Role | Callers | Behaviour |
|---|---|---|---|
| `0x0802f460` | **Checksum core** | `0x0802ef20`, `0x0802ef8c` (inlined copy), `0x0802f3e4`, `0x0802f484` (inlined copy) (body-confirmed) | `s16 s = 0; for (i = 0; i < (len >> 1); i++) s += p[i]; return s;` — wrapping signed 16-bit sum of `len/2` little-endian `i16` words. A record is valid iff this sum over the whole record (including its checksum word) is 0. |
| `0x0802861c` | memset | `0x0802f058`, `0x0802f37c`, allocator `0x080284b8`, many non-save callers | Word-optimised fill with byte value `param_2`, length `param_3`. In the save path: zeroes the `0x98` scratch buffer (`FUN_0802f058`) and zeroes a 12-byte slot descriptor on a specific branch (`FUN_0802f37c`). |
| `0x08028688` | memcpy | `0x0802f484`, others | Copies `param_3` bytes. In the save path: copies the 40-byte default header template into the header RAM buffer (`FUN_0802f484`). |
| `0x080284b8` | malloc (zeroing) | `0x0802efe8`, others | Aligns size to 16, allocates from a multi-pool heap (`FUN_0802873c`/`FUN_0802875c`/`FUN_08028770`/`FUN_080287d4`), zeroes the block via `FUN_0802861c`. In the save path: allocates the shared 152-byte scratch/slot buffer stored at `*(save_global + 0x28)` in `FUN_0802efe8`. |

### 3.4 Game-level save managers and every caller chain

#### Chain A — Boot validation and (re)initialisation: `FUN_0802efe8`

- `FUN_0802efe8` (no callers in `ghidra/callgraph.json`; it is a boot-path root in this corpus — its caller is outside the 270-function set or reached indirectly):
  1. `buf = FUN_080284b8(0x98)`; `*(save_global + 0x28) = buf` — allocates the shared 152-byte scratch buffer. **RAM mutation:** installs the buffer pointer into the save-global struct at `+0x28`; the numeric base of `save_global` is an unresolved `_DAT_0802f03c` literal (UNKNOWN).
  2. `FUN_0800cb18()` — no-op.
  3. `ok = FUN_0802ef8c()` — header validation (Chain B).
  4. If `ok == 0`: `FUN_0802f484()` (write default header, Chain D), `FUN_0802f058()` (`FUN_0802861c(*(save_global + 0x28), 0, 0x98)` — zero the scratch buffer), then for `slot = 0..2`: `buf[slot] = 0xFF; FUN_0800cb88(0x28 + slot * 0x98, 0x90, buf)`. **RAM mutations before each flush:** the buffer is all-zero except a cumulative `0xFF` marker — byte 0 set before slot 0's write, bytes 0–1 before slot 1's, bytes 0–2 before slot 2's. This is the exact pattern observed in the `.sav` files after the block-reversal transform (file-relative `0xFF` at 7; 7,6; 7,6,5). Only `0x90` bytes are written, leaving `slot+0x90..+0x97` erased.
  5. `FUN_0803c464(*(u8 *)(save_global + 10))` — dispatches on a manager byte (index < 6 checked inside `FUN_0803c464`; six languages in the title make a language-index reading plausible but **hypothesis**, and the byte belongs to the manager struct, not proven to be a header field).
  6. `FUN_0802f37c()` — load/validate all slots (Chain E).

#### Chain B — Header validation: `FUN_0802ef8c`

- Callers: `0x0802efe8` only (callgraph agrees).
- `FUN_0800cb20(0, 0x28, hdr_buf)` reads the 40-byte header into the buffer behind `_DAT_0802efbc` (unresolved base). It then sums 20 × `i16` with an inlined copy of `FUN_0802f460`; **iff the sum is 0** it byte-compares 8 bytes between two unresolved addresses (`iRam0802efe0` vs `iRam0802efe4` in Ghidra naming, loop `iVar3 = 0..7`). One side is the header start (magic candidate), the other the expected pattern (ROM template candidate); the literal values are not in the corpus, so the expected bytes are identified from the `.sav` side as `300ABG2I` (file order). Returns the read success flag ANDed with these checks via the `code_r0x0802efb6` failure exit. **RAM mutation:** none (validation only; writes only its local sum).

#### Chain C — Header flush (read-modify-compare-write): `FUN_0802ef20`

- Direct callers found by body search: `FUN_0801bcb4` (below). `ghidra/callgraph.json` lists `callers: []` for `0x0802ef20` — this edge is **callgraph-missing, body-confirmed** (`func_0x0802ef20()` at decompiled line 4242). This discrepancy is reported deliberately: the callgraph alone would orphan the header writer.
- Behaviour: reads the current EEPROM header to a stack buffer (`FUN_0800cb20(0, 0x28, &iStack_30)`); zeroes the RAM header's checksum word (`*(u16 *)(hdr + 0xE) = 0`), recomputes `s = FUN_0802f460(hdr, 0x28)`, stores `*(i16 *)(hdr + 0xE) = -s`; compares RAM header vs EEPROM stack copy as 10 × `u32`; **only if they differ** writes it back with `FUN_0800cb88(0, 0x28, hdr)` and returns 1 (0 = unchanged/read-failed). This is a change-suppressing flush: unchanged headers cause no EEPROM wear.
- Caller `FUN_0801bcb4` (callers: `0x08024198`, callgraph agrees) **mutates RAM fields before flushing:** through two unresolved base pointers it copies setting bytes between a source and destination struct — `dst[9] = src[5]`, `dst[8] = src[4]`, `dst[0xD] = (dst[0xD] & 0x7F) | (src[6] << 7)`, `dst[0xB] = 1`, `dst[10] = src[7]` — bracketed by `FUN_0803ac14()`/`FUN_0803ac20()` (lock/unlock wrappers over `FUN_0803e8d8`/`FUN_0803e8a8`), then calls `FUN_0802ef20()`. Whether `dst` is the header RAM buffer itself cannot be proven (base literal unresolved; offsets 8–13 also overlap the field range discussed in Section 5, so a header-settings interpretation is **CONFIRMED_STATIC for the copy operations, HYPOTHESIS for "these bytes are EEPROM header bytes"**). The inverse shuffle `FUN_0801bc94` (`dst[5] = src[9]`, `dst[4] = src[8]`, `dst[6] = src[0xD] >> 7`, `dst[7] = src[10]`, called by `FUN_0801bbdc` which also zeroes two buffers and sets `*(u16 *)(p + 2) = 1`, `*q = 0x2A`) is the matching unpack direction and supports a packed-settings interpretation.
- Caller `FUN_08024198` (no callgraph callers; body-confirmed caller of `FUN_0801bcb4` at line 4699): copies a manager byte to `+7`, if it is `< 6` calls `FUN_0803c464(that byte)` (language-like dispatch, hypothesis), branches on a joypad/state mask (`(*_DAT_080241e4 & 0xFFFFFF7F) == 7`), sets manager fields `+8`, `+0xC`, `+0x10`, `+0x14`, calls `FUN_080307d0(0x10, 0x28)`/`FUN_080307e8(0x10, 0)` or `FUN_080289ac(2, 0, 8)`, then `FUN_0801bcb4()` → Chain C flush. Net effect: an options/language-style change is packed and the header is flushed if changed.

#### Chain D — Default header creation: `FUN_0802f484`

- Callers: `0x0802efe8` only (body-confirmed).
- `FUN_08028688(hdr_dst, hdr_template, 0x28)` copies a 40-byte ROM template (source `_DAT_0802f4c4`, unresolved — the template bytes are not in the corpus; the resulting on-EEPROM bytes are known from the samples), sums 20 × `i16` (inlined `FUN_0802f460` copy), stores the checksum as `hdr_dst[7] = -sum` (halfword index 7 = byte offset `0x0E`, consistent with Chain C; the template's word 7 must be 0 for the result to be valid, as it is in the samples), then `FUN_0800cb88(0, 0x28, hdr_dst)` writes+verifies it. Note the decompiled call text is `FUN_0800cb88(0, 0x28)` with the buffer argument folded into the `_DAT_` globals by the decompiler; the two-explicit-argument rendering is a Ghidra artefact, the length/offset are unambiguous.

#### Chain E — Slot loading: `FUN_0802f37c` → `FUN_0802f410` / `FUN_0802f3e4`

- `FUN_0802f37c` (no callgraph callers; called by `FUN_0802efe8`): for `slot = 0..2`, with a 12-byte-per-slot descriptor array (`iVar4 += 0xC`):
  1. `FUN_0803ac14()` (lock), `ok_read = FUN_0802f410(slot)`, `FUN_0803ac20()` (unlock). `FUN_0802f410(slot)` = `FUN_0800cb20((slot * 0x13 + 5) * 8, 0x98, *(save_global + 0x28))` — reads the full 152-byte slot into the shared scratch buffer.
  2. If read ok: `ok_sum = FUN_0802f3e4(slot)` = `s = FUN_0802f460(*(save_global + 0x28), 0x98); *(bool *)(save_global + 0x50 + slot) = (s == 0); return s == 0`. **RAM mutation:** writes the per-slot validity bool at manager `+0x50 + slot`.
  3. If valid and `*(char *)(save_global + 0x50 + slot) != 0` (same byte just written — in practice the valid branch): `*(save_global + 0x58) = *(save_global + 0x28)`, `*(save_global + 0x5C) = 0`, then `func_0x0801b788(descriptor_slot)` — the slot deserialiser/expander. **Its body is absent** from `ghidra/decompiled.c`'s 270 functions and from `ghidra/callgraph.json`; what it expands the 152 bytes into is UNKNOWN.
  4. If valid but that byte is 0: `FUN_0802861c(descriptor_slot, 0, 0xC)` — zeroes the 12-byte descriptor (empty-slot record).
- There is **no slot-write counterpart** to `FUN_0802f410` in the corpus: the only `FUN_0800cb88` call sites in all of `ghidra/decompiled.c` are the header flush (`FUN_0802ef20`), the default header (`FUN_0802f484`), and the blank-slot loop (`FUN_0802efe8`). A gameplay "save game to slot N" writer either lives outside the 270 functions, is reached through an unrecovered jumptable, or reuses the header flush path with computed arguments not present in this decompilation. This is the report's largest open item (Section 6, fuzzing target F6, is designed to expose it at runtime).

### 3.5 Complete function inventory (save stack)

Drivers: `0x08041b14` (DMA), `0x08041b94` (EEPROM read block), `0x08041c58` (EEPROM write block), `0x08041c44` (write wrapper), `0x08041db8` (verify block), `0x08041acc` (chip select). Mid-level: `0x0800cc00` (open/identify), `0x0800cc40` (close), `0x0800cb20` (read), `0x0800cb88` (write+verify), `0x0800cb18` (stub). Managers: `0x0802ef20` (header flush), `0x0802ef8c` (header validate), `0x0802efe8` (boot init), `0x0802f058` (zero scratch), `0x0802f37c` (load slots), `0x0802f3e4` (slot checksum/validity), `0x0802f410` (slot read), `0x0802f460` (sum16), `0x0802f484` (default header). Helpers: `0x080284b8` (malloc), `0x0802861c` (memset), `0x08028688` (memcpy). Upper callers: `0x0801bcb4` (pack settings → flush), `0x0801bc94` (unpack settings), `0x0801bbdc` (settings init), `0x08024198` (options/language action → pack → flush), `0x0803ac14`/`0x0803ac20` (lock/unlock), `0x0803c464` (manager byte dispatch). Unresolved callee: `func_0x0801b788` (slot deserialise, body absent).

## 4. Magic Signatures & Checksum / Integrity Algorithm

### 4.1 Magic signature

| Property | Value |
|---|---|
| File offset | `0x00`, size 8 |
| File bytes (both samples) | `33 30 30 41 42 47 32 49` = ASCII `300ABG2I` |
| RAM-domain bytes | `49 32 47 42 41 30 30 33` = ASCII `I2GBA003` (per-block reversal, §4.3) |
| Verified in `.sav` | YES — both files, byte-identical |
| Verified in code | YES (static) — 8-byte compare loop in `FUN_0802ef8c` after the zero-sum test; the expected-pattern pointer is an unresolved literal, so the code side proves "8-byte magic compare exists", and the `.sav` side supplies the bytes. Combined confidence: CONFIRMED_VERIFIED with that one stated caveat |

Decompiled proof (`FUN_0802ef8c`, `ghidra/decompiled.c` lines 6339–6372, abridged):

```c
uVar1 = FUN_0800cb20(0,0x28,_DAT_0802efbc);          // read 40-byte header
sVar2 = 0; iVar3 = 0x14;
do { sVar2 = sVar2 + *psVar4; psVar4++; iVar3--; } while (0 < iVar3);  // sum 20 x i16
if (sVar2 == 0) {
  iVar3 = 0;
  do {
    if (*(char *)(iVar3 + iRam0802efe0) != *(char *)(iVar3 + iRam0802efe4)) goto code_r0x0802efb6; // fail
    iVar3 = iVar3 + 1;
  } while (iVar3 < 8);                                  // 8-byte magic compare
} else { code_r0x0802efb6: uVar1 = 0; }
```

No other ASCII magic, SDK tag, or signature string exists in either 512-byte file (exhaustive non-`0x00`/`0xFF` scan in §4.4 lists every non-fill byte; all are inside the header).

### 4.2 Checksum algorithm (exact)

- **Core routine:** `FUN_0802f460` (`ghidra/decompiled.c` lines 6516–6536):

```c
void FUN_0802f460(short *param_1, uint param_2) {
  short sVar1 = 0;
  param_2 = param_2 >> 1;
  if (param_2 != 0) {
    do { sVar1 = sVar1 + *param_1; param_1++; param_2--; } while (0 < (int)param_2);
  }
  return sVar1;   // wrapping signed 16-bit sum of little-endian i16 words
}
```

- **Formula:** `S(record) = Σ_{i=0}^{n/2-1} i16_le(RAM_record[2i..2i+1])  (mod 2^16, signed wrap)`. A record is **valid iff `S(record) == 0`**.
- **Stored field (header):** RAM offset `0x0E` (halfword index 7, 2 bytes, little-endian in RAM). Writers zero it, sum the record, and store the negation (`FUN_0802ef20`: `*(u16 *)(hdr+0xE) = 0; s = FUN_0802f460(hdr, 0x28); *(i16 *)(hdr+0xE) = -s;` — lines 6308–6310; `FUN_0802f484`: `hdr[7] = -sVar2` after the same inlined sum — line 6560).
- **Covered ranges:** header = RAM record bytes `0x00..0x27` (40 B, 20 words, checksum word included in the validation sum); slot = RAM record bytes `0x00..0x97` (152 B, 76 words) in `FUN_0802f3e4`. The slot's own checksum-word position is **not** identified by any writer in the corpus (hypothesis: also index 7 by symmetry with the header; see §6 F5).
- **Endianness in the file:** because of the §4.3 transform, the header checksum appears in the file at offset `0x08` as two bytes that read as the RAM value in **big-endian** file order (`20 F6` / `1F F6`). In file terms: `stored_file_u16be(0x08) == -(sum of the other 19 RAM words)`.
- **Seed/complement variants ruled out:** no XOR-fold, CRC, or complement pass exists in the save stack; the only arithmetic is the additive sum and its negation. A direct little-endian sum over raw file bytes gives 254 for both headers (not 0), and a raw byte-sum gives 766 — both rejected by the samples; the RAM-domain sum gives exactly 0 (below).

### 4.3 The file↔RAM byte-order transform (proven)

Within each 8-byte EEPROM block, file byte `b` (0–7) is RAM byte `7-b` of that block. Evidence:

1. **Checksum closure:** applying the reversal and then the §4.2 sum makes both headers sum to exactly 0 and makes `stored == -sum(others)`. Without it (raw LE file sum) both headers sum to 254 — invalid under `FUN_0802ef8c`, contradicting the `PACKET.md` probe result that these saves load and are preserved.
2. **Blank-slot markers:** `FUN_0802efe8` sets scratch RAM byte `k` to `0xFF` immediately before writing slot `k` (`k = 0,1,2`, cumulative, buffer otherwise zero, write length `0x90`). Observed file `0xFF` positions relative to each slot are {7}, {6,7}, {5,6,7} — i.e. RAM bytes {0}, {0,1}, {0,1,2} under reversal, in order. Three independent slots match with zero free parameters.
3. **Driver consistency:** `FUN_08041b94` stores the four reconstructed `u16`s in reverse word order (`param_2+6` first) and shifts bits MSB-first, and `FUN_08041c58` serialises in the matching order — a reversed-within-block RAM layout is exactly what such a serialiser produces against an emulator dump that packs the serial stream linearly (static consistency; the empirical proofs are 1–2).

Consequence for tooling: any editor must transform `RAM_block[j] = file_block[7-j]` (and inversely) before interpreting fields, checksums, or RAM offsets. All RAM offsets quoted in this report are record-relative and identical numerically to EEPROM record offsets; only intra-block byte order differs.

### 4.4 Python verification against the real `.sav` files (executed)

Script (run in this workspace as `/tmp/verify_save.py`; logic reproduced here in full):

```python
import struct, hashlib
files = ["saves/cap-00-future-0.sav", "saves/cap-01-future-1.sav"]
def to_ram(d):
    out = bytearray()
    for i in range(0, len(d), 8):
        out += d[i:i+8][::-1]          # reverse bytes within each 8-byte block
    return bytes(out)
def s16sum(buf):
    s = 0
    for (v,) in struct.iter_unpack("<h", buf):
        s = ((s + v) & 0xffff)
        if s >= 0x8000: s -= 0x10000
    return s
# per file: header RAM words, sum, stored word 7 vs -sum(others); per slot: RAM sum & file 0xFF offsets
```

Actual output:

```text
== saves/cap-00-future-0.sav sha256=b4d333cb6d7c5409 size=512
 file[0:8]=b'300ABG2I' ram[0:8]=b'I2GBA003'
 header RAM i16 words=[12873, 16967, 12353, 13104, 1801, 0, 0, 8438, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0]
 header sum_all_RAM=0 stored_checksum@RAM14=0x20f6 computed_-sum_excl=0x20f6 match=True
 file checksum bytes[8:10]=20f6 BE=0x20f6
 slot0 file_off=0x28 RAM_sum16=251 valid(sum==0)=False fileFF=[7, 144, 145, 146, 147, 148, 149, 150, 151]
 slot1 file_off=0xc0 RAM_sum16=-5 valid(sum==0)=False fileFF=[6, 7, 144, 145, 146, 147, 148, 149, 150, 151]
 slot2 file_off=0x158 RAM_sum16=250 valid(sum==0)=False fileFF=[5, 6, 7, 144, 145, 146, 147, 148, 149, 150, 151]
 tail 0x1f0-0x200 file all FF: True
== saves/cap-01-future-1.sav sha256=eb2992314d11a2e3 size=512
 file[0:8]=b'300ABG2I' ram[0:8]=b'I2GBA003'
 header RAM i16 words=[12873, 16967, 12353, 13104, 1801, 256, 0, 8182, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0]
 header sum_all_RAM=0 stored_checksum@RAM14=0x1ff6 computed_-sum_excl=0x1ff6 match=True
 file checksum bytes[8:10]=1ff6 BE=0x1ff6
 slot0 file_off=0x28 RAM_sum16=251 valid(sum==0)=False fileFF=[7, 144, 145, 146, 147, 148, 149, 150, 151]
 slot1 file_off=0xc0 RAM_sum16=-5 valid(sum==0)=False fileFF=[6, 7, 144, 145, 146, 147, 148, 149, 150, 151]
 slot2 file_off=0x158 RAM_sum16=250 valid(sum==0)=False fileFF=[5, 6, 7, 144, 145, 146, 147, 148, 149, 150, 151]
 tail 0x1f0-0x200 file all FF: True
diff file offsets: [('0x8', '0x20', '0x1f'), ('0xc', '0x0', '0x1')]
diff RAM offsets:  [('0xb', '0x0', '0x1'), ('0xf', '0x20', '0x1f')]
```

Interpretation:

- **Header checksum CONFIRMED_VERIFIED on 2/2 samples:** computed `0x20F6`/`0x1FF6` equals stored `0x20F6`/`0x1FF6`, and the whole-record sum is exactly 0 in both. The between-capture change is self-consistent: RAM word 5 gains `+0x0100` (its high byte, RAM `0x0B`, goes `0→1`) and the checksum word compensates by `-0x0100` (`0x20F6 → 0x1FF6`). A random pair of files would preserve a 16-bit zero-sum with probability ~2⁻¹⁶ each; combined with the code proof, this is conclusive.
- **Slots CONFIRMED blank/invalid on 2/2 samples:** RAM sums are 251, −5, 250 (never 0), and content is only the §4.3 marker `0xFF`s plus zeroes and the erased trailer block. `FUN_0802f3e4` would flag all three invalid — consistent with a freshly initialised (or never-saved) EEPROM image.
- **Probe cross-check:** `PACKET.md`'s mutation probe hit file offset `0x8` — the high byte of the file-order checksum — and the game reverted to blank and rewrote the save. That is the `FUN_0802ef8c` sum failure → `FUN_0802efe8` reinit path, observed externally. (The probe's "candidate checksum spans `0x8`, `0xC`" resolve as: `0x8` = checksum high byte; `0xC` = the counter-like byte whose change forced the checksum compensation.)

## 5. Complete Field Map Table

Conventions: **Offset (hex)** is the EEPROM/`.sav` file offset (the deliverable's canonical offset). **RAM Mirror Addr** gives the record-relative RAM offset as `HDR+n` / `SLT+n` because absolute bases are unresolved `_DAT_` literals (UNKNOWN — see §1); the intra-block byte reversal of §4.3 maps file byte `block+ b` to RAM byte `block + (7-b)`, which is noted per field where it matters. Writers/Readers use the function addresses of §3. Observed values list `cap-00 → cap-01` when they differ.

| Offset (hex) | Size | Type / Endianness | RAM Mirror Addr | Writers / Callers | Readers | Observed Values in .sav | Confidence | How Mapped & Updated |
|---|---:|---|---|---|---|---|---|---|
| `0x00` | 8 | ascii (file order); RAM bytes reversed | HDR+0x00 (base unresolved) | `0x0802f484` (template copy via `0x08028688`, then `0x0800cb88`); `0x0802ef20` (conditional rewrite) via `0x0801bcb4` ← `0x08024198` | `0x0802ef8c` (8-byte compare + sum), `0x0802ef20` (10×u32 compare vs EEPROM copy) | `300ABG2I` in both files | CONFIRMED_VERIFIED | Static template field. Never mutated by traced gameplay code; only rewritten wholesale on reinit or when the RAM header differs from EEPROM. |
| `0x08` | 2 | bytes; RAM `u16_le` at HDR+0x0E read as file BE | HDR+0x0E (file bytes are its reversed pair) | `0x0802ef20` (`*(i16*)(hdr+0xE) = -FUN_0802f460(hdr,0x28)` after zeroing); `0x0802f484` (`hdr[7] = -sum`) | `0x0802ef8c` (whole-record sum must be 0); `0x0802f460` callers generally | cap-00 `20 F6` (0x20F6); cap-01 `1F F6` (0x1FF6) | CONFIRMED_VERIFIED | Header checksum (§4.2/§4.4). Recomputed and stored on every header flush; suppress-write compare in `0x0802ef20` means it only hits EEPROM when another header byte changed. File offset 0x8 is its high byte — the `PACKET.md` probe offset. |
| `0x0C` | 1 | u8 | HDR+0x0B (high byte of RAM word 5) | Unknown direct writer; changed between captures, with checksum compensation applied by `0x0802ef20`-style flush (inferred) | `0x0802ef8c`/`0x0802f460` via record sum only (no direct reader in corpus) | `0x00 → 0x01` | HYPOTHESIS | Counter/flag candidate: incremented once between the two consecutive captures while everything else in the header stayed fixed and the checksum absorbed `-0x100`. No traced function reads it semantically; gameplay meaning UNKNOWN. Mapped purely from the byte diff + checksum algebra (§4.4). |
| `0x0E` | 2 | bytes; RAM `u16_le` 0x0709 at HDR+0x08 | HDR+0x08 | `0x0802f484` (template); conditional rewrite `0x0802ef20` | Record sum only (no direct reader in corpus) | `07 09` in both files (RAM word 1801) | HYPOTHESIS | Static-looking header word: identical in both captures, part of the template sum. Candidates (version/build stamp, packed pair 7/9) are unprovable from this corpus; do not edit without checksum repair (§6). File bytes are the reversed RAM pair (§4.3). |
| `0x0A` | 2 | bytes (zero) | HDR+0x0C..0x0D (RAM word 6) | `0x0802f484` template; `0x0802ef20` conditional rewrite | Record sum only | `00 00` both | UNKNOWN | Reserved/zero word inside the checksummed header. Only known property: covered by the checksum. |
| `0x10` | 24 | bytes (zero) | HDR+0x10..0x27 (RAM words 8–19) | `0x0802f484` template; `0x0802ef20` conditional rewrite | Record sum only | All `0x00` both | UNKNOWN | Reserved tail of the 40-byte header. `FUN_0801bcb4`'s packed-settings copies touch destination offsets 8–13 of an unresolved-base struct (§3.4 Chain C); if that struct is this header, sub-fields may live at HDR+0x08..0x0D — but in these samples that whole range is the static `07 09` word plus zeroes, so no settings encoding can be extracted. |
| `0x28` | 144 | bytes (slot payload, first 18 blocks) | SLT+0x00..0x8F (shared scratch buffer at `*(global+0x28)`, base unresolved) | Blank/init only in corpus: `0x0802efe8` via `0x0800cb88(base, 0x90, buf)`. **No gameplay slot writer exists in the corpus** (§3.4) | `0x0802f410` → `0x0800cb20(base, 0x98, buf)`; checksum `0x0802f3e4` → `0x0802f460(buf, 0x98)`; deserialise `func_0x0801b788` (body absent) | All `0x00` except marker `0xFF`s: slot0 file-rel {7}, slot1 {6,7}, slot2 {5,6,7} (RAM bytes 0..k = `0xFF`, rest `0x00`) | CONFIRMED_STATIC (geometry/blank pattern CONFIRMED_VERIFIED; payload semantics UNKNOWN) | Readers always fetch `0x98`; the init writer stores `0x90`. Blank RAM image is all-zero with a cumulative leading `0xFF` marker byte per slot index (§4.3). Any real payload layout must be recovered at runtime (§6 F6) — none is present in these samples. A slot-checksum word at SLT+0x0E (file `base+0x08`, BE pair) is a HYPOTHESIS by header symmetry only; its blank value here is `0x0000` and no writer proves its position. |
| `0xB8` | 8 | bytes (erased trailer of slot 0) | SLT+0x90..0x97 | Nobody (never written; init writes only `0x90`) | `0x0802f410` reads it; `0x0802f3e4` sums it | `FF FF FF FF FF FF FF FF` both | CONFIRMED_VERIFIED | Slot 0 last block. Contributes eight `0xFF` bytes (RAM same, palindromic block) to the slot sum — one reason blank slots cannot sum to 0. Same structure at `0x150` (slot 1) and `0x1E8` (slot 2). |
| `0xC0` | 144 | bytes (slot 1 payload) | SLT+0x00..0x8F | As slot 0 (base `0x28 + 1×0x98`) | As slot 0 | All `0x00` except file-rel `0xFF` at {6,7} (RAM marker bytes 0–1) | CONFIRMED_STATIC / semantics UNKNOWN | Identical blank/init pattern to slot 0 row. |
| `0x150` | 8 | bytes (erased trailer of slot 1) | SLT+0x90..0x97 | Nobody | Read + summed as slot 0 trailer | `FF`×8 both | CONFIRMED_VERIFIED | See `0xB8` row. |
| `0x158` | 144 | bytes (slot 2 payload) | SLT+0x00..0x8F | As slot 0 (base `0x28 + 2×0x98`) | As slot 0 | All `0x00` except file-rel `0xFF` at {5,6,7} (RAM marker bytes 0–2) | CONFIRMED_STATIC / semantics UNKNOWN | Identical blank/init pattern to slot 0 row. |
| `0x1E8` | 8 | bytes (erased trailer of slot 2) | SLT+0x90..0x97 | Nobody | Read + summed as slot 0 trailer | `FF`×8 both | CONFIRMED_VERIFIED | See `0xB8` row. |
| `0x1F0` | 16 | bytes (tail) | — (no RAM mirror; never transferred) | Nobody in corpus | Nobody in corpus | `FF`×16 both | CONFIRMED_VERIFIED (as unused) | Remainder of the 512-byte EEPROM after slot 2 (`0x1F0..0x1FF`). No traced call computes an offset ≥ `0x1F0`; exhaustive size grep finds only `0x28`/`0x90`/`0x98` transfers. |

Notes on the table: (1) Every header field is covered by the §4.2 checksum, so "Readers: record sum only" means the byte is integrity-checked on every boot even when no code consumes it directly. (2) The settings-pack operations in `FUN_0801bcb4`/`FUN_0801bc94` (§3.4) write offsets 4–13 of structs whose bases are unresolved; they are **not** double-counted above as header writes, and resolving whether they alias HDR+0x04..0x0D is an open question (§6). (3) `PACKET.md`'s profile ranges (`0x150–0x157`, `0x15D–0x15F`, `0x1E8–0x1FF`, etc.) are aggregates over its wider 6-file cohort; the two files actually present here show the cleaner per-slot patterns tabulated above.

## 6. Save Fuzzing & Counterfactual Verification Plan

General repair procedure (needed by every mutation below that touches a checksummed record). To repair the **header** after editing file bytes: transform the 40-byte header to RAM order (`RAM[j] = file_block[7-(j mod 8)] + block_base` per 8-byte block), set RAM word 7 (bytes `0x0E..0x0F`) to 0, compute `S = Σ i16_le` over the 20 words with signed 16-bit wrap, store `-S` little-endian at RAM `0x0E`, transform back (same reversal), and confirm the whole-record RAM sum is 0 with the §4.4 script before booting. To attempt **slot** repair (hypothesis H-slot, §5): the same procedure over 152 bytes with the checksum word assumed at SLT+0x0E; if the game still rejects the slot, repeat with the checksum word at each other word index in turn (76 candidates) — acceptance at exactly one index proves its position. No paired `.ss` save states exist in this workspace (`states/` is empty, `PACKET.md` §2), so every prediction below is phrased for cold-boot reload of the mutated `.sav` (the `PACKET.md` probe methodology: boot screenshot vs loaded screenshot, plus whether the file is rewritten). Emulator-side, also watch the shared scratch buffer and validity bools if a debugger is available; without `.ss` files, file-rewrite and title/menu behaviour are the observables.

| ID | Offset (file) | Mutation | Checksum repair? | Predicted observable effect |
|---|---|---|---|---|
| F1 | `0x00` | Flip one magic byte (e.g. `0x33→0x32`) **with** header checksum repaired | Yes | Header still rejected at boot if the 8-byte compare in `FUN_0802ef8c` is a true magic check: game reinitialises (default header + blank slots rewritten, file returns to a cap-00-like image, loaded-save visual delta lost). If instead the game loads normally, the compare is not a magic gate (see F2) and §4.1 must be downgraded — this is the discriminating test. |
| F2 | `0x00` | Flip one magic byte **without** repair | No (deliberately broken) | Rejection via the checksum path alone (sum ≠ 0 fires before/regardless of the compare). Same blank-revert observable as F1; comparing F1 vs F2 outcomes isolates whether magic is independently enforced. |
| F3 | `0x08` | `0x20→0x21` (checksum high byte; replicates the `PACKET.md` probe at the same offset) | No | Proven prediction: integrity failure → revert to blank, save rewritten, visual delta on revert. Already confirmed once by the packet probe; repeating it validates the harness before F1/F4–F6. |
| F4 | `0x0C` | Set counter-like byte `0x00→0x02` (cap-00 base), repair checksum (`0x08` pair recomputed: stored becomes `0x1EF6`-family value per §4.4 algebra) | Yes | If the byte is a pure counter/flag with no range check: game loads identically to cap-01-class images and the file is **not** rewritten on boot (flush suppression in `FUN_0802ef20`). If boot rewrites it back to `0x00/0x01` or clamps it, a validator exists in the absent deserialiser — record the rewritten value. Incrementing to `0xFF` in a follow-up tests for overflow/wrap semantics. |
| F5 | `0x28` (slot 0 RAM byte 0 via file `0x2F`) | Clear the blank marker (`0xFF→0x00` at file `0x2F`), then repair slot 0 under H-slot (checksum word at SLT+0x0E ⇒ file `0x30` pair) | Yes (slot, hypothetical) | If H-slot and the marker are the only blockers: `FUN_0802f3e4` flips slot 0 valid; `FUN_0802f37c` then calls `func_0x0801b788` — observe any crash, empty-slot menu entry, or new-game state. If still invalid, iterate the checksum-word index (see repair procedure) and/or restore the marker: acceptance requiring the marker proves it is a present-flag, acceptance without it proves it is inert padding. |
| F6 | `0x28..0xBF` | Write a structured probe payload into slot 0 (RAM-domain ascending bytes `00 01 02 …` transformed to file order), repair slot checksum per F5, boot, trigger any in-game save, dump the `.sav` | Yes (slot) | Ground-truth capture of the missing gameplay slot writer (§3.4): whichever bytes the game overwrites reveal the true payload field layout, the true checksum-word index (the one word that changes to re-zero the sum), and the writer's flush size (`0x90` vs `0x98` — check whether the trailer block at `0xB8` survives). This single experiment resolves the report's main open questions. |
| F7 | `0xB8` (slot 0 trailer) | Zero the erased trailer (`FF×8 → 00×8`), no other change | No (observe), then Yes | Without repair: slot remains invalid (already invalid) — expect no behavioural change; this confirms the trailer is summed, not ignored, only in combination with F5 (a repaired slot whose trailer is then re-`FF`ed without re-repair must flip back to invalid, changing the RAM sum by the trailer's contribution). |
| F8 | `0x1F0` | Fill the 16-byte tail with `0x41` | No | No observable change predicted (no code addresses ≥ `0x1F0`, no checksum covers it): game boots and plays identically and does not rewrite the tail. Any rewrite or behavioural delta falsifies the §2 geometry and implies an unmapped region. |
| F9 | `0x0E` | Change static word file bytes `07 09 → 07 0A`, repair checksum | Yes | If load behaviour, language/options defaults, or version display changes, HDR+0x08 is a live settings/version field (follow up by sweeping `0x0709` values); if nothing changes across menus, it is a passive template stamp. Pair with toggling the options action traced in `FUN_08024198` and dumping the header to see which RAM bytes the settings pack (`FUN_0801bcb4`) actually moves — this also settles whether its destination aliases the header. |
| F10 | Whole file | Truncate/extend the `.sav` (256 B / 1024 B) | No | Emulator-level control: the game code only ever addresses 64 blocks; a 1024 B image must behave like the 512 B one (upper half ignored), and a truncated image must fail reads (`FUN_0800cb20` returns 0 → `FUN_0802efe8` treats header as invalid → reinit attempt). Confirms the 512-byte geometry is a code property, not just a file property. |

Safety note: all mutations must be applied to copies of the `.sav` files, keeping `cap-00`/`cap-01` pristine as the checksum oracle; every repaired image should be re-validated with the §4.4 script (header RAM sum == 0) before any boot test, so that a rejection can be attributed to the mutated field rather than to a repair arithmetic error.

---

*End of report. Machine-readable counterpart: `save-format.json` (schema `gbakit-save-research/1`). All findings above derive solely from the workspace corpus listed in the header block; where the corpus is silent (slot payload semantics, absolute RAM bases, `func_0x0801b788`), this report says so instead of extrapolating.*

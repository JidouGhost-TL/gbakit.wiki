> **[← Back to Racing Gears Advance](Racing-Gears-Advance)** · **[Save Data Index](Save-Data)** · Release Key: `BRAP-r0-af12ef0d39364078` · Confidence: `MEDIUM`

**Sample save file:** [download `.sav` (512 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/racing-gears-advance/racing-gears-advance.sav) — raw battery-save dump captured from clean-room emulation.

**Machine-readable format schema:** [save-format.json](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/racing-gears-advance/save-format.json) (`gbakit-save-research/1`).

# Clean-Room Save Format Report — Racing Gears Advance (Europe) (En,Fr,De,Es,It) [BRAP]

Release key: `BRAP-r0-af12ef0d39364078` · ROM SHA-256: `af12ef0d393640784705d261139262345c7d2a65c523d65c9ad604fc36f54923`

All findings below were derived exclusively from the files in this workspace: `ghidra/decompiled.c` (187
trace-guided decompiled functions), `ghidra/save_related_functions.c` (seed extract), `ghidra/callgraph.json`,
and the two real `.sav` binaries in `saves/`, cross-referenced against public GBA hardware behavior
(SRAM/Flash `0x0E000000`, EEPROM `0x0D000000` via DMA3 `0x040000D4`, EWRAM/IWRAM). No third-party game-specific
research was consulted.

## 1. Executive Summary & Overall Confidence

**Overall confidence: MEDIUM.**

Proven (`CONFIRMED_VERIFIED` / `CONFIRMED_STATIC`):
- The save medium is **EEPROM, 512 bytes, organized as 64 fixed 8-byte records** — confirmed both by the
  decompiled low-level driver (loop bound `0x40`, stride `8`) and by the real `.sav` file size (512 bytes).
- The complete **hardware I/O call chain** from the DMA3 bit-serial driver up through a dirty-bitmap-gated
  "save all / load all" API, including a write-then-read-back-verify-with-retry loop.
- A **bit-packed field arena** (`FUN_080220fc`/`FUN_080221b0`, "SetBits"/"GetBits") sits on top of the raw
  512-byte EEPROM mirror and transparently marks the owning 8-byte EEPROM record dirty whenever a field inside
  it is written — this is *the* mechanism that turns individual field writes into partial EEPROM flushes.
- A **4-byte ASCII magic signature `"dNoB"` (bytes `64 4E 6F 42`) at file offset `0x04`** is read, compared
  against a fixed constant, and re-written by a "reset all slots" routine — confirmed present in both the
  decompiled boot-check code and the real `.sav` bytes.
- A **repeating 40-byte slot table of 12 entries starting at file offset `0x14`**, each entry beginning with a
  4-byte field that a dedicated routine (`FUN_0801ccb8`) explicitly initializes to the sentinel value
  `0xFFFFFFFF` — confirmed structurally (offsets match exactly) and confirmed in the real `.sav` (all 12 fields
  read back as `0xFFFFFFFF`, i.e. still "unpopulated").

Open / not proven (`HYPOTHESIS` / `UNKNOWN`):
- The **exact checksum algorithm and its exact covered byte range**. Code exists (`FUN_0801c224` verify,
  `FUN_0801c278` recompute) that reads a stored 32-bit value and compares it to an XOR-fold
  (`FUN_080221f0`) of a derived bit range, and the bit-offset arithmetic for the *per-slot* case matches the
  12-slot table exactly — but the arithmetic for the *global* case depends on two unresolved linker constants
  (`_DAT_08022224`, `_DAT_08022224`'s pair), so the precise covered range could not be pinned down, and a
  brute-force Python XOR-fold search against the one available non-blank `.sav` did **not** reproduce the
  value stored at the candidate global-checksum offset (see §4). This is reported as a negative result, not a
  confirmed algorithm.
- The real-world *meaning* of individual fields (what the 12-entry table represents — most likely a
  best-times/leaderboard table given the genre and the "0xFFFFFFFF = empty slot" convention, but this is a
  plausibility judgment, not a proven fact) and of the small header fields at `0x08`–`0x13`.
- Only **two** `.sav` samples exist in the workspace, one of which (`cap-00`) is a fully blank/erased EEPROM
  (all `0xFF`). A single non-blank sample is not enough to statistically confirm field boundaries by
  byte-variance; all field boundaries below come from the decompiled code, with the `.sav` used only to check
  consistency, not to independently discover them.

## 2. Physical Media, Slot Geometry & Redundancy

| Property | Value | Evidence |
|---|---|---|
| Media | EEPROM, 512 bytes (4Kbit) | `FUN_080220b4`/`FUN_08022268` loop bound `0x40` (64) × record stride `8` bytes = 512; matches both `.sav` files' exact size (512 bytes) |
| EEPROM geometry selector | `FUN_0802edd0(4)` called before every load (`FUN_080222c8`) | `param_1 == 4` branch sets the active EEPROM backend function-pointer table; `0x40` and "other" branches exist for different geometries but are not exercised by this title's call sites |
| Record count / size | 64 records × 8 bytes | `FUN_080220b4` (load-all): `do { func_0x0802ee98(bVar1, iVar3); iVar3 += 8; bVar1++; } while (bVar1 < 0x40);` |
| RAM mirror size | ≥ `0x208` bytes (0x200 data + 8 bytes dirty-bitmap) | `FUN_080220fc` indexes a 2×32-bit dirty bitmap at `base+0x200`; `FUN_0802222c` writes `0xFFFFFFFF` to both words at `base+0x200` |
| Slots / copies | **1** logical save image occupying the whole 512 bytes (no A/B redundant copy of the whole buffer) | No second 512-byte region or duplicate EEPROM index range appears anywhere in the traced call chain; `FUN_08022268`/`FUN_080220b4` only ever address records `0`–`63` |
| Intra-buffer redundancy | A 4-byte value at file `0x08–0x0B` is duplicated verbatim at `0x0C–0x0F` in the one non-blank sample (`0xAAB40000` both times) | Observed directly in `saves/cap-01-future-1.sav`; see §4/§5. Likely a mirrored stat field rather than whole-buffer redundancy |
| Generation/sequence counter | Not identified | No incrementing counter field was found in the traced code; the magic field at `0x04` is a fixed constant check, not a generation counter |
| Selection rule | N/A — single image | There is only one buffer; "selection" reduces to pass/fail of the magic check (§3/§4) |
| Dirty/partial-write mechanism | 64-bit (2×32-bit word) **dirty bitmap** at mirror offset `0x200`, one bit per 8-byte EEPROM record | `FUN_080220fc` sets bit `(bit_offset >> 6) & 0x1f` in word `(bit_offset >> 11)` of the bitmap whenever the underlying 32-bit storage word actually changes; `FUN_08022268` (save-all) only flushes records whose bit is set, then zeroes both bitmap words |

## 3. Save Writer, Reader & Caller-Chain Architecture

All addresses below are as recovered by Ghidra from the trace-guided decompilation (Thumb code, `0x08xxxxxx`
region). Caller edges were obtained two ways: (a) `ghidra/callgraph.json`, and (b) manual `grep` of
`ghidra/decompiled.c` for literal call-site text, because the callgraph only captures a subset of edges — calls
written in the decompilation as `func_0x....()` (likely PLT-style thunks/veneers in the trace capture) are
**not** present as edges in `callgraph.json` even though the call is visible in the C text. This discrepancy is
noted so the gap is not mistaken for "no callers".

### 3.1 Hardware I/O driver layer

- **`0x0802ee18` — `DmaEepromXfer(dst_or_src_ptr, port, count)`.**
  IME-guarded (disables/restores the IRQ-enable-register-adjacent flag at the start/end), programs a DMA3-style
  transfer (writes `param_1`/`param_2` into two consecutive MMIO-adjacent globals, writes `param_3 | 0x80000000`
  into a third — the classic "enable" bit pattern for a GBA DMA control word), then busy-waits on a status
  register bit (`& 0x8000`) before returning via a tail-call jump table Ghidra could not fully recover.
  Callers (per `callgraph.json` and text): `0x0802ee98`, `0x0802ef5c` (2-hop).

- **`0x0802ee98` — `EepromReadRecord(index, dst8bytes)`.**
  Builds a 2-bit **read** opcode (`"11"`) + address bitstream (width taken from a config byte at
  `*_DAT_0802ef44 + 8`, consistent with 6 address bits for 64 records = 2^6), sends it to `0x0D000000` via
  `FUN_0802ee18(cmd_buf, 0x0D000000, N+3)`, then clocks 68 bits **back** from `0x0D000000` into a stack buffer
  via `FUN_0802ee18(0x0D000000, cmd_buf, 0x44)`, discards the 4 leading dummy bits, and packs the remaining 64
  bits MSB-first into 4×16-bit words written to `dst8bytes`. This is the per-record EEPROM **read**.
  Caller: `0x0802f0bc` (per `callgraph.json`); also called directly 64× from `0x080220b4` as
  `func_0x0802ee98(record_index, dest_in_ram)` (text-only edge, not in `callgraph.json`).

- **`0x0802ef5c`, wrapped by `0x0802ef48` — `EepromWriteRecord(index, src8bytes, retry_frames=1)`.**
  Builds a **write** opcode (`"0","1"`) + 64 data bits (from `src8bytes`) + address bits + terminator, sends the
  whole thing in one `FUN_0802ee18(cmd_buf, 0x0D000000, N+0x43)` DMA burst, then polls EEPROM-busy bit 0 at
  `0x0D000000` with a scanline-count (`VCOUNT`-style, wraps at `0xE4` = 228, the GBA's scanline count per
  frame) software timeout of `0x88` units, returning an error code (`uRam0802f084`) on timeout. `param_3`
  (always `1` from the wrapper) enables one extra timeout-cycle retry inside the function itself.
  Callers: `0x0802ef48` only, in turn called from `0x08022078` (text-only edge).

- **`0x0802f0bc` — `EepromVerifyRecord(index, expected8bytes)`.**
  Calls `FUN_0802ee98(index, local_buf)` (i.e. performs a fresh **read-back**) and then compares the 4×16-bit
  words of `local_buf` against `expected8bytes`; returns `0x8000` on the first mismatch, else `0`.
  This is the read-back half of a write-verify pair, not an independent reader.

- **`0x0802edd0(mode)` — EEPROM geometry/backend selector.** `mode==4` selects the function-pointer set used
  by the rest of this layer (consistent with the 512-byte/64-record geometry actually exercised); `mode==0x40`
  and the default branch select other (unused by the traced call sites) backends.

### 3.2 Record-level write-verify-retry and bulk save/load orchestration

- **`0x08022078` — `WriteRecordVerified(index, src8bytes)`.** `for (attempt = 0; attempt < 3; attempt++) { if
  (!EepromWrite(index, src) && !EepromVerify(index, src)) return success; } return failure;` — i.e. write, then
  independently read back and compare, retrying the whole write+verify pair up to 3 times before giving up.
  Caller: `0x08022268`.

- **`0x08022268` — `SaveAll()` (top-level save entry, no traced caller — invoked from untraced game/menu
  logic).** Calls `FUN_08021fd8()` (pre-save guard, see below), then for each of the 64 records checks bit
  `index` of the 64-bit dirty bitmap at `ram_mirror_base + 0x200`; if set, calls `WriteRecordVerified(index,
  ram_mirror_base + index*8)`. After the loop it **zeroes both dirty-bitmap words**, then calls
  `FUN_0802202c()` (post-save housekeeping).

- **`0x080220b4` — `LoadAll()`.** Calls `FUN_08021fd8()`, then unconditionally reads all 64 records
  (`EepromReadRecord(i, ram_mirror_base + i*8)` for `i` in `0..63`) with **no verify/retry** (a plain read,
  unlike the save path), then zeroes the 2-word region at a second global (`_DAT_080220f8`, likely a scratch
  pointer reused for the dirty bitmap after a fresh load), then calls `FUN_0802202c()`.
  Caller: `0x080222c8`.

- **`0x080222c8` — `Load()` (top-level load entry, no traced caller).** Calls `func_0x0802edd0(4)` (select
  the 512-byte EEPROM geometry) then `LoadAll()`.

- **`0x08021fd8` — pre-save/-load guard.** Checks bit `0x10` of a status word at a known RAM struct offset
  `0x224`; if clear, writes `0` to a "busy" byte at offset `0x208` of a related struct; if set, writes `1` to
  that byte, copies one byte from offset `0x0` to offset `0x60`, and calls `func_0x080240c4()` (an
  un-traced, presumably audio/VBlank-sync routine). This gates re-entrant saves/loads, it is **not** part of
  the data format itself.

- **`0x0802202c` — post-save/-load housekeeping.** Clears a pending/queue pointer, copies one word between two
  globals, and conditionally fires two callbacks (`func_0x08023e58(2)`, `func_0x08023cd0(byte)`) that look like
  sound-effect triggers (constant `2` = SFX id) gated on a per-struct flag at offset `0x208`. **Not** a
  checksum or integrity routine despite running on every save/load.

### 3.3 Bit-packed field arena (the layer the game logic actually touches)

- **`0x080221b0` — `GetBits(bit_offset, bit_count)`.** Generic ≤32-bit little-endian bit-field reader out of
  the RAM mirror, handling the case where the field straddles a 32-bit word boundary.

- **`0x080220fc` — `SetBits(bit_offset, bit_count, value)`.** The write counterpart. After writing, it
  compares the new word value to the old one; **only if the word actually changed** does it set the
  corresponding dirty bit (`(bit_offset >> 11)`-th word, `(bit_offset >> 6) & 0x1f`-th bit) in the 64-bit dirty
  bitmap at `mirror_base + 0x200`. Because each dirty bit is one 32-bit mirror word apart by `(bit_offset>>6)`
  and the EEPROM record stride is 8 bytes = 64 bits = exactly the granularity this indexing scheme divides the
  buffer into, **one dirty bit ⇔ one EEPROM record**, which is how a single `SetBits()` call anywhere in the
  game ends up flushing exactly the right 8-byte EEPROM record on the next `SaveAll()`.

- **`0x080221f0` — `XorFoldWords(bit_offset, range_param)`.** XORs together every 32-bit mirror word from the
  one containing `bit_offset` through an end word computed as
  `((range_param * 0x800 + GLOBAL_CONST) >> 0x10) - start_word + 1` words later. This is the only
  arithmetic/accumulator routine found in the traced code that touches multiple mirror words at once, and is
  the strongest candidate for "the checksum function" (see §4).

- **`0x0802222c` — `ResetBuffer()`.** Calls `func_0x0802e938(stack_byte, base, len)` (an un-traced
  zero/clear helper — signature matches a `memset`-style call) against the whole mirror, then sets **both**
  64-bit dirty-bitmap words to `0xFFFFFFFF` (mark every record dirty, forcing a full 64-record flush on the
  next `SaveAll()`). This is the "format/new game" primitive.

### 3.4 Integrity check & "new game" callers (how the in-RAM struct gets mutated before a flush)

- **`0x0801cd14` — `BootCheck()` (no traced caller — this is effectively `main()`'s save-subsystem init).**
  1. `Load()` — pulls all 64 EEPROM records into the RAM mirror.
  2. `GetBits(0, 0x20)` (the 4-byte field at RAM-mirror-relative bit 0) is compared against a fixed constant
     `_DAT_0801cd50`; on mismatch, calls `ResetAllSlots()` (`0x0801ccb8`, below) — i.e. **this is the magic
     signature check**.
  3. `VerifyChecksum(0, 0)` (`0x0801c224`, global case) is checked; if it fails, applies default settings
     (`0x0801c3e0`) and clears an additional pointer/flag pair; otherwise proceeds to two un-traced
     continuation routines (`func_0x0801c350`, `func_0x0801c45c`), presumably "continue with loaded save".

- **`0x0801ccb8` — `ResetAllSlots()`.** Calls `ResetBuffer()` (mark-all-dirty + zero-clear), then
  `SetBits(0, 0x20, GLOBAL_MAGIC_CONST)` (**re-writes the magic signature**), `SetBits(0x40, 0x20,
  0xFFFFFFFF)` (invalidates the global checksum field), then loops 12 times writing `SetBits(0x80 + n*0x140,
  0x20, 0xFFFFFFFF)` for `n = 0..11` — **invalidating all 12 per-slot checksum fields** of the slot table
  described in §5. This is the clean-room-confirmed "format new save" routine.

- **`0x0801c224(is_slot, slot_or_0)` — `VerifyChecksum`.** If `is_slot==0`: reads the stored 32-bit value at
  bit `0x40` and compares it to `XorFoldWords(0x60, 0x73)`. If `is_slot!=0`: reads the stored value at bit
  `0x80 + slot*0x140` (**exactly** the per-slot sentinel field from §3.3/§5) and compares it to
  `XorFoldWords((0x80 + slot*0x140) | 0x20, (0x80 + slot*0x140) + 0x140)` — i.e. "does this slot's checksum
  equal the XOR-fold of the 36 bytes immediately following it". Callers: `0x0801cc40`, `0x0801cd14`.

- **`0x0801c278(is_slot, slot_or_0)` — `RecomputeChecksum`.** Mirror image of the above: computes the same
  `XorFoldWords(...)` and `SetBits()`s it back into the same stored-checksum field. Callers: `0x0801c2c0`,
  `0x0801c434` (both settings-mutation routines that end with "recompute the global checksum after changing a
  setting field").

- **`0x0801cc40(out_ptr5bytes)` — scans all 12 slots, keeping the minimum of some per-slot byte for each of 5
  categories, but only for slots whose `VerifyChecksum(1, n)` passes.** This is consistent with (but does not
  prove) a "best of N records across slots" leaderboard-style scan; no traced caller.

- **`0x0801c3e0` — writes 8 fixed default values** into the settings region (`SetBits`-adjacent direct byte/word
  stores at mirror offsets `0x1ae`, `+2`, `0x1b0`, `0x1b4`, `0x1b6`, `0x1b8`, `0x1ba`) used by the difficulty/
  settings logic in `0x0801c2c0`/`0x0801c3e0`'s own call site. Caller: `0x0801cd14` (checksum-fail path only).

## 4. Magic Signature & Checksum / Integrity — Python Verification

**Magic signature — CONFIRMED_VERIFIED.**

```
offset=0x04, size=4, ascii="dNoB" (bytes 64 4E 6F 42)
```

```python
>>> d1 = open('saves/cap-01-future-1.sav','rb').read()
>>> d1[4:8].hex(), d1[4:8]
('644e6f42', b'dNoB')
```
Matches `FUN_0801cd14`'s `GetBits(0, 0x20)` boot-time comparison and `FUN_0801ccb8`'s re-write of the same
field. `cap-00-future-0.sav` is fully blank (all `0xFF`, no magic present yet), confirming this field is
written by game code, not present at EEPROM erase state.

**Checksum — mechanism CONFIRMED_STATIC, exact field/range NOT verified (negative result below).**

The per-slot checksum *location* formula from `FUN_0801c224`/`FUN_0801ccb8` is internally self-consistent and
was checked directly against the real `.sav`:

```python
>>> import struct
>>> d1 = open('saves/cap-01-future-1.sav','rb').read()
>>> word = lambda d,o: struct.unpack_from('<I', d, o)[0]
>>> for n in range(12):
...     off = 0x14 + n*0x28   # bit (0x80+n*0x140) from base = file offset 4
...     print(n, hex(off), hex(word(d1, off)))
0 0x14 0xffffffff
1 0x3c 0xffffffff
2 0x64 0xffffffff
3 0x8c 0xffffffff
4 0xb4 0xffffffff
5 0xdc 0xffffffff
6 0x104 0xffffffff
7 0x12c 0xffffffff
8 0x154 0xffffffff
9 0x17c 0xffffffff
10 0x1a4 0xffffffff
11 0x1cc 0xffffffff
```
All 12 fields read back exactly `0xFFFFFFFF` — the literal sentinel `ResetAllSlots()` writes. This **confirms
the offset/stride arithmetic** (`0x14 + n*0x28` for `n=0..11`) but, because the value is the untouched
reset-sentinel rather than a computed value, it does **not** confirm the XOR-fold formula itself (a correct and
an incorrect implementation of `XorFoldWords` would both leave this field at `0xFFFFFFFF` if the slot was never
subsequently populated by gameplay).

Attempting to confirm the **global** checksum field (bit `0x40` → file offset `0x0C`) failed:

```python
>>> word(d1, 0x0c), word(d1, 0x08)
(0xaab40000, 0xaab40000)   # identical — looks like a mirrored stat, not a checksum
>>> acc = 0
>>> for off in range(0x10, 0x200, 4): acc ^= word(d1, off)
>>> hex(acc)
'0x0'
>>> acc == word(d1, 0x0c)
False
```
No contiguous word-aligned XOR-fold starting at file offset `0x10` reproduces the value stored at `0x0C`, and
the value at `0x0C` is bit-for-bit identical to the preceding word at `0x08`, which is much more consistent
with a **mirrored/duplicated data field** (common GBA integrity pattern: store a value twice and compare
copies, rather than checksum it) than with an XOR-fold checksum. The exact second operand of
`XorFoldWords(0x60, 0x73)` could not be resolved from the decompiled text because it depends on an unresolved
external constant (`_DAT_08022224`), so this is reported as `HYPOTHESIS` for the mechanism and `UNKNOWN` for
the exact covered range — **not** `CONFIRMED_VERIFIED`.

## 5. Complete Field Map Table

All RAM-mirror bit offsets below are relative to `ram_mirror_base`, which the evidence places at
**file offset `0x04`** (i.e. `ram_mirror_base == save_buffer + 4`; see §3.4/§4 derivation — the magic-field
match at bit 0 only works with this +4 base, and the 12-slot stride match is exact under the same base).

| Offset (hex, file-relative) | Size | Type / Endianness | RAM Mirror Addr (bit, from base) | Writers / Callers | Readers | Observed Values in `.sav` | Confidence | How Mapped & Updated |
|---|---|---|---|---|---|---|---|---|
| `0x00–0x03` | 4 | bytes/unknown | n/a (outside bit-packed arena) | Unknown — never targeted by `SetBits`/`GetBits` in traced code | Unknown | `00 00 00 00` (cap-01); `FF FF FF FF` (cap-00, blank) | `UNKNOWN` | Falls before `ram_mirror_base`; not reached by any traced `GetBits`/`SetBits` bit-offset (all start ≥ bit 0 = file `0x04`). Could be EEPROM-record-0 metadata outside the bitfield API, or dirty-bitmap spillover. Observed zero only after first write. |
| `0x04–0x07` | 4 | ASCII / magic | bit `0x00`, width `0x20` | `SetBits(0,0x20,CONST)` in `ResetAllSlots` (`0x0801ccb8`) | `GetBits(0,0x20)` in `BootCheck` (`0x0801cd14`) | `64 4E 6F 42` = `"dNoB"` | `CONFIRMED_VERIFIED` | Code comparison + exact byte match in real `.sav`; blank in cap-00 |
| `0x08–0x0B` | 4 | u32 LE (likely gameplay stat) | bit `0x20`? (not directly targeted by any traced `SetBits` call) | Unknown (not in traced call set) | Unknown | `0xAAB40000` | `HYPOTHESIS` | Identical to `0x0C-0x0F`; inferred to be a mirrored copy of a stat field based on the duplicate value, not from a specific traced writer |
| `0x0C–0x0F` | 4 | u32 LE | bit `0x40`, width `0x20` | `SetBits(0x40,0x20,0xFFFFFFFF)` in `ResetAllSlots`; `RecomputeChecksum(0,0)`→`SetBits(0x40,...)` in `0x0801c2c0`/`0x0801c434` | `GetBits(0x40,0x20)` in `VerifyChecksum(0,0)` (`0x0801c224`) | `0xAAB40000` (not `0xFFFFFFFF`, so it was recomputed/overwritten after reset by later gameplay in this capture) | `CONFIRMED_STATIC` (location/role), `HYPOTHESIS` (actual algorithm, see §4) | Traced read+write call sites; XOR-fold formula could not be reproduced against the real byte, so treat as "a checksum-shaped field with unconfirmed algorithm" rather than "mirrored stat" despite the coincidental match with `0x08` |
| `0x10–0x13` | 4 | u32 LE | bit `0x60` | `SetBits(0,0x20,...)` default init region start (`0x0801c3e0`, offsets relative there differ) | `GetBits` as start of `XorFoldWords(0x60,...)` range | `00 00 00 00` | `HYPOTHESIS` | Start of the data range the global-checksum XOR-fold is claimed to cover; not independently confirmed |
| `0x14–0x17`, `0x3C–0x3F`, `0x64–0x67`, `0x8C–0x8F`, `0xB4–0xB7`, `0xDC–0xDF`, `0x104–0x107`, `0x12C–0x12F`, `0x154–0x157`, `0x17C–0x17F`, `0x1A4–0x1A7`, `0x1CC–0x1CF` | 4 each (×12) | u32 LE, per-slot checksum/sentinel | bit `0x80 + n*0x140`, width `0x20`, `n=0..11` | `SetBits(0x80+n*0x140,0x20,0xFFFFFFFF)` in `ResetAllSlots`; `RecomputeChecksum(1,n)` in game logic (untraced call site) | `GetBits(...)` in `VerifyChecksum(1,n)` (`0x0801c224`), consumed by `0x0801cc40`'s leaderboard-style scan | All 12 read back exactly `0xFFFFFFFF` | `CONFIRMED_VERIFIED` (offset/stride and sentinel value), `HYPOTHESIS` (XOR-fold algorithm, unverified since never recomputed in this sample) | Offset formula derived from `FUN_0801ccb8`/`FUN_0801c224` bit-offset arithmetic; cross-checked byte-for-byte against the real `.sav` — exact match |
| `0x18–0x3B`, `0x40–0x63`, `0x68–0x8B`, `0x90–0xB3`, `0xB8–0xDB`, `0xE0–0x103`, `0x108–0x12B`, `0x130–0x153`, `0x158–0x17B`, `0x180–0x1A3`, `0x1A8–0x1CB`, `0x1D0–0x1F7` | 36 each (×12) | bytes, per-slot body | bits `(0x80+n*0x140)+0x20` through `+0x140` | Unknown specific writer in traced code (menu/gameplay logic not covered by the 187-function trace) | `XorFoldWords` inside `VerifyChecksum(1,n)` | All `00` in the one non-blank sample (never populated) | `HYPOTHESIS` | Byte range inferred from the checksum-coverage arithmetic in `FUN_0801c224`; content/semantics (e.g. "best lap time" entry for a racing game) is a plausibility guess based on genre, not proven |
| `0x1F8–0x1FF` | 8 | bytes | beyond last slot's 0x140-bit span | Unknown | Unknown | `00 00 00 00 00 00 00 00` | `UNKNOWN` | Trailing bytes after the 12th slot; not targeted by any traced call |
| mirror `+0x200..+0x207` (RAM only, not in the 512-byte EEPROM image) | 8 | bitmap, 2×u32 | n/a | `SetBits` (per-write dirty flag); `ResetBuffer` (force-all); cleared by `SaveAll`/`LoadAll` | Iterated by `SaveAll` | n/a (RAM-only, not persisted to EEPROM) | `CONFIRMED_STATIC` | Directly read from the arithmetic in `FUN_080220fc`/`FUN_0802222c`/`FUN_08022268`; this region does not exist in the 512-byte `.sav` file itself, only in the larger in-RAM mirror struct |

## 6. Save Fuzzing & Counterfactual Verification Plan

All mutations below are to be applied to a copy of a `.sav` loaded from a paired **pre-save** `.ss` state (per
project retention rules, every `.sav` capture should have paired `sav-XX-pre.ss`/`sav-XX-post.ss`), then
reloaded from the matching **post-mutation** state to observe the effect, with the original bytes always
preserved.

1. **Magic-field corruption (offset `0x04`, 4 bytes).** Flip any bit in `64 4E 6F 42`. *Prediction:*
   `BootCheck` (`0x0801cd14`) fails the `GetBits(0,0x20) == CONST` check and calls `ResetAllSlots()` —
   expect a full factory-reset on next boot (magic restored to `"dNoB"`, all 12 slot-checksum fields reset to
   `0xFFFFFFFF`, dirty bitmap forced to `0xFFFFFFFF`, and a full 64-record EEPROM flush on the next `SaveAll`).
   No checksum repair is needed for this test since the reset path rewrites the field itself.

2. **Global "checksum" field corruption (offset `0x0C`, 4 bytes) without touching `0x08`.** Set `0x0C-0x0F` to
   a value that differs from `0x08-0x0B`. *Prediction A (mirrored-stat hypothesis):* if some other gameplay
   system reads/validates `0x08`/`0x0C` as redundant copies, expect visibly wrong stat display or a
   silent fallback to the `0x08` copy. *Prediction B (checksum hypothesis):* if `VerifyChecksum(0,0)` actually
   gates on this field, expect `BootCheck` to take the "defaults" branch (`0x0801c3e0`) without a full slot
   reset. Distinguishing A vs B is the actual point of this test — it directly resolves the open question in
   §4. No repair needed; this test's job is to observe which branch fires.

3. **Per-slot checksum corruption (any of the 12 offsets `0x14+n*0x28`, currently `0xFFFFFFFF`).** Set to any
   value other than `0xFFFFFFFF` while leaving the 36-byte body all-zero. *Prediction:* `VerifyChecksum(1,n)`
   should now read the stored (non-sentinel) value and compare it against `XorFoldWords` of an all-zero 36-byte
   body, i.e. against `0x00000000`. Unless the injected value happens to be `0`, this should **fail**
   verification, which per `0x0801cc40`'s scan should cause that slot to be excluded from whatever
   best-of-N computation it feeds. This test confirms/refutes both the checksum algorithm and the leaderboard
   hypothesis simultaneously. *Repair:* to make the slot appear valid, set the field to `0x00000000` (XOR-fold
   of an all-zero range is `0`) and observe whether it is then accepted — a clean, falsifiable repair-and-retest.

4. **Populate one slot body then corrupt its checksum.** Requires actual in-game play to populate a slot (the
   workspace has no second non-blank sample to derive the real algorithm from directly), then: (a) dump the
   `.sav`, (b) compute `XorFoldWords`-equivalent over the 36-byte body in Python using several candidate
   algorithms (plain 32-bit-word XOR fold; byte-sum; XOR fold with a different end-word count derived from
   reversing the `(range_param*0x800+C)>>0x10` formula for a few plausible `C`), (c) check which candidate
   matches the stored field — this is the concrete follow-up that would finally convert §4's `HYPOTHESIS` to
   `CONFIRMED_VERIFIED`. (d) Then corrupt one byte of the body and confirm the game now flags/ignores the slot.

5. **Dirty-bitmap bypass test.** From a save with at least one dirty record pending, hard-power-cycle (or
   reset-state) *before* `SaveAll` runs, then reload. *Prediction:* because `SetBits` only marks dirty records,
   and `SaveAll` only flushes dirty records, any field change made since the last successful `SaveAll` that
   never reached a `SaveAll` call should be lost on reload — this validates the dirty-bitmap-gated partial-write
   model in §3.3 is actually load-bearing and not just a write-amplification optimization that always ends up
   flushing everything anyway.

6. **Write-verify-retry exhaustion.** Not practically fuzzable from `.sav` bytes alone (it is a runtime EEPROM
   timing/retry behavior, not a stored-data property) — flagged here as an **open question** requiring an
   emulator-level EEPROM-busy-bit injection fault, out of scope for pure `.sav` byte fuzzing.

**Aggregate screenshot/state budget for any follow-up capture run:** ≤8 screenshots, ≤4 save states, per
project retention rules — tests 1–3 above (the field-level ones) do not require new captures beyond what
exists; only test 4 (populate-then-corrupt) requires a fresh bounded capture round.

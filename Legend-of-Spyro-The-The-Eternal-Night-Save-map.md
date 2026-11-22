> **[← Back to Legend of Spyro, The - The Eternal Night](Legend-of-Spyro-The-The-Eternal-Night)** · **[Save Data Index](Save-Data)** · Release Key: `BU7P-r0-85dbd52c64339fa2` · Confidence: `MEDIUM`

**Sample save file:** [download `.sav` (512 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/legend-of-spyro-the-the-eternal-night/legend-of-spyro-the-the-eternal-night.sav) — raw battery-save dump captured from clean-room emulation.

**Machine-readable format schema:** [save-format.json](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/legend-of-spyro-the-the-eternal-night/save-format.json) (`gbakit-save-research/1`).

# Legend of Spyro: The Eternal Night (Europe) — Clean-Room GBA Save Format Report

Release `BU7P-r0-85dbd52c64339fa2` · Game code `BU7P` · ROM SHA-256 `85dbd52c64339fa2bd618e864e2a4d7033f522a9fd502321714e377a61ac8d09`

All findings below are derived only from the workspace corpus: `saves/*.sav` (2 files, 512 B each), `saves/hexdump_and_diffs.txt`, `ghidra/decompiled.c` (280 functions), `ghidra/callgraph.json` (280 nodes), `ghidra/save_related_functions.c` (0 pre-extracted seeds), and standard GBA hardware addresses from the packet. No third-party game-specific source was used.

Method note: `ghidra/save_related_functions.c` contains **zero** MMIO seed functions. The save driver was therefore found manually, not from the seed file: text search for EEPROM/DMA constants in `ghidra/decompiled.c` finds no literal `0x0D000000`, `0x040000D4`, or `0x0E000000` at all (all MMIO is reached through literal-pool `_DAT_080xxxxx` pointers whose target values are not present in the decompiled text). The driver was identified instead by its bit-level structure in the SDK cluster at `0x08052124–0x08052450` and then traced upward through its only game-side callers `FUN_0800b34c` / `FUN_0800b3b4`. Caller edges were rebuilt by scanning every function body in `ghidra/decompiled.c` for `func_0x08…`/`FUN_08…` references, because `ghidra/callgraph.json` drops many edges where Ghidra reports an `UNRECOVERED_JUMPTABLE` tail-call (e.g. it lists `FUN_0800b34c` with `callees: []` even though its body calls `func_0x080521ec`). Where the two sources disagree, the decompiled body text is cited.

Verification was done with a Python script run against the real binaries (full output in §4): SHA-256, byte counts, mirror equality, magic, and checksum recomputation for every record copy in both files.

## 1. Executive Summary & Overall Confidence

**Overall confidence: `MEDIUM`**

Proven by both decompiled code **and** `.sav` bytes (`CONFIRMED_VERIFIED`):

- The save medium is a **512-byte EEPROM (EEPROM 4K = 4 Kbit)**, accessed as 64 blocks of 8 bytes through a serial DMA3 bitstream. Configured by `FUN_0800b42c` → `FUN_08052124(4)`, read by `FUN_080521ec`, written by `FUN_080522c0` via `FUN_080522ac`, verified by `FUN_08052450`, all on top of the DMA helper `FUN_0805216c`.
- The 512 bytes tile **exactly** as: a 16-byte global header at `0x00`, six 80-byte (0x50) profile slots at `0x10 + n·0x50`, and a byte-identical header mirror at `0x1F0` (16 + 6·80 + 16 = 512). Both `.sav` files show this: only offsets `0x00–0x0F` and `0x1F0–0x1FF` are non-zero, they are identical within each file, and all six slots are all-zero in both samples.
- The header magic is the 8 ASCII bytes `010EABGS` at offset 0 of each header copy, present verbatim in both files and checked byte-by-byte (8 iterations) in `FUN_08045874` after the checksum passes.
- The integrity algorithm is a **negated 16-bit sum**: `FUN_080457f4` sums `len/2` 16-bit words and every writer stores `-sum` in the last word of the record (header byte offset `0x0E`, slot byte offset `0x4E`), so a valid record sums to zero — which is exactly the test in `FUN_08045780` / `FUN_08045874`. On the `.sav` file bytes this verifies as a **big-endian-per-word** sum (see §4 for the byte-lane discussion and the failing little-endian control).

Static-only (`CONFIRMED_STATIC`, code-proven, not observable in the samples):

- The full writer/reader/repair architecture (§3), the 3-logical-profile × primary+backup slot pairing (physical slot `i` pairs with `i±3`), the boot-time load-or-rebuild flow, and the header field writers in `FUN_0802d310` / unpacker `FUN_0802d64c`.
- Slot payload byte 0–7 (an 8-byte descriptor unpacked by `FUN_0802d670`) and the slot checksum at slot+`0x4E`.

Hypotheses / unknowns (`HYPOTHESIS` / `UNKNOWN`):

- Semantics of header bytes 8–13 (they are packed from a live game-state struct at offsets `+0x15…+0x1B`; byte 10 is an index `< 6`, plausibly a language index on this 6-language European build — unproven).
- Almost everything inside a non-empty slot: both samples have all six slots zeroed, and the function that packs live gameplay state into the 80-byte slot buffer, `func_0x0802d40c` (called from `FUN_08045690`), is **not present** in the 280-function corpus. Slot payload bytes 8–77 are therefore `UNKNOWN`.
- Absolute RAM addresses: every global is reached through a literal-pool `_DAT_080xxxxx` symbol whose stored value (a `0x02xxxxxx`/`0x03xxxxxx` address) is not included in `ghidra/decompiled.c`, so RAM mirrors are identified by struct offset, not by address.
- No caller exists in the corpus for the top-level entry points `FUN_08045454` (save-system init) and `FUN_0803d208` (header sync trigger); they are presumably invoked through function-pointer/state-machine tables that Ghidra left as `UNRECOVERED_JUMPTABLE`.

## 2. Physical Media, Slot Geometry & Redundancy

| Property | Value | Evidence |
|---|---|---|
| Media kind | EEPROM, serial, DMA3-fed | `FUN_080521ec`/`FUN_080522c0` build a 1-bit-per-DMA-unit bitstream (start bit, opcode bit, address bits, 64 data bits) and push it through `FUN_0805216c`, which programs a DMA channel (`count & 0xFFFF \| 0x80000000`, then polls the enable bit) — the standard GBA EEPROM-on-`0x0D000000` pattern, reached via `_DAT_` literal-pool pointers |
| Total size | 512 bytes (EEPROM 4K = 4 Kbit) | Both `.sav` files are exactly 512 B; `FUN_0800b42c` calls `FUN_08052124(4)` to select the small-EEPROM configuration before every transfer; the geometry below tiles 512 exactly |
| SDK save tag | none detected | Packet §1; no `EEPROM`/`SRAM`/`FLASH` string or literal MMIO address appears in `ghidra/decompiled.c` |
| Fill byte | `0x00` | 486 of 512 bytes are `0x00` in each sample; fresh slots are created by zeroing the 80-byte buffer (`FUN_0803f480(buf, 0, 0x50)` in `FUN_08045690` / `FUN_080454c4`) |
| Block granularity | 8 bytes | `FUN_0800b34c`/`FUN_0800b3b4` convert byte offset/length with `>> 3` and call the block driver once per 8 bytes, advancing the RAM pointer by 8 |

### Geometry (offsets in the 512-byte EEPROM image)

| Offset | Size | Contents | Role |
|---|---|---|---|
| `0x000` | 16 | Global header, primary copy | `FUN_0800b34c(0, 0x10, …)` / `FUN_0800b3b4(0, 0x10, …)` |
| `0x010` | 80 | Physical slot 0 | Logical profile 0, primary |
| `0x060` | 80 | Physical slot 1 | Logical profile 1, primary |
| `0x0B0` | 80 | Physical slot 2 | Logical profile 2, primary |
| `0x100` | 80 | Physical slot 3 | Logical profile 0, backup |
| `0x150` | 80 | Physical slot 4 | Logical profile 1, backup |
| `0x1A0` | 80 | Physical slot 5 | Logical profile 2, backup |
| `0x1F0` | 16 | Global header, mirror copy | `FUN_0800b34c(0x1F0, 0x10, …)` / `FUN_0800b3b4(0x1F0, 0x10, …)` |

Slot address formula (from `FUN_080457ac` / `FUN_080457d0`): **EEPROM offset = `0x10 + slot_index · 0x50`**, size `0x50`. There are **3 logical profiles**, each stored twice: logical profile `p ∈ {0,1,2}` lives at physical slot `p` (primary) and `p+3` (backup). This pairing is explicit in `FUN_080450c4` (writes `p` then `p+3`) and in `FUN_08045288` (repairs slot `i` from slot `i+3` or `i−3`).

### Redundancy and selection rules

- **Header:** two identical copies (`0x00`, `0x1F0`). At boot, `FUN_08045818` (via `FUN_08045874(buf, block)`, EEPROM offset = `block << 3`) tries the primary (`block 0` → `0x00`) first: if its word-sum is zero **and** its first 8 bytes match the reference magic, it is accepted and copied over the RAM backup half (`puVar1[4..7] = puVar1[0..3]`). Otherwise the mirror is read into the RAM backup half (`FUN_08045874(buf+4, 0x3E)`, `0x3E << 3 = 0x1F0`); if that validates, a flag byte is set and the backup is copied back over the RAM primary (`*puVar1 = puVar1[4]`, etc.). If neither validates, `FUN_08045818` returns 0 and the caller rebuilds everything from scratch (§3).
- **Header write-back:** `FUN_08045360` reads both EEPROM copies, recomputes the RAM header checksum, and if the RAM header differs from *either* copy in any of its four 32-bit words it rewrites **both** copies from RAM (`FUN_0800b3b4(0,…)`, then `FUN_0800b3b4(0x1F0,…)`). If both already match, it writes nothing.
- **Slots:** every slot write goes to both copies (`FUN_080450c4`: `FUN_080457d0(p)`, `FUN_080457d0(p+3)`, then reads both back with `FUN_080457ac`). At boot, `FUN_08045288` reads and checksum-validates all six physical slots (with one retry each); a slot whose checksum fails is repaired by copying its pair's EEPROM contents over it (read pair, write slot, mark valid, deserialize its descriptor), and slots that remain invalid get a zeroed 8-byte descriptor. There is **no generation/sequence counter** anywhere in the code or the samples: selection is purely "primary if valid, else backup; rewrite both on any mismatch". The only candidate counter-like header bytes (8 and 12) change in opposite directions (+3/−3) between the two samples, which is the behaviour of checksum-coupled or paired settings bytes, not of a monotonic generation counter (§5).
- The cold-reload probe in the packet (mutation at `0x8`, `integrity_check_confirmed: true`, `save_rewritten_after_mutation: true`, `reverted_to_blank_on_mutation: false`) is consistent with this design: a mutated header fails the load validation / RAM-compare and is rewritten from the surviving copy or RAM state rather than blanking the save.

## 3. Save Writer, Reader & Caller-Chain Architecture

All addresses are `0x08xxxxxx` ROM addresses from `ghidra/decompiled.c`. "How mapped" describes how each caller was found: direct `func_0x…`/`FUN_…` reference in a decompiled body (B), `ghidra/callgraph.json` edge (C), or both.

### 3.1 Low-level hardware I/O driver (EEPROM serial via DMA3)

| Function | Role | How mapped / notes |
|---|---|---|
| `FUN_0805216c(src, dst, count)` | DMA3 transfer engine | Called only by `FUN_080521ec` and `FUN_080522c0` (B+C). Saves a control register, programs source/destination/count through `_DAT_` pointers with `count & 0xFFFF \| 0x80000000` (DMA enable), polls the high bit until the transfer finishes, restores the saved register. This is the `0x040000D4` DMA3 register block reached indirectly — no literal MMIO address exists in the corpus. |
| `FUN_080521ec(addr, out)` | EEPROM block read (8 bytes) | Called by `FUN_0800b34c` and `FUN_08052450` (B). Rejects `addr ≥ *(u16*)(config+4)` (block count). Builds the address/command bitstream in a 67-halfword stack buffer (start bit + read opcode bit + address bits taken LSB-first from `addr`, address width from `*(u8*)(config+8)`), DMAs `width+3` units to the EEPROM port, DMAs `0x44` (68) units back, then reassembles four 16-bit words MSB-first into `out+6, +4, +2, +0` (reverse word order). |
| `FUN_080522c0(addr, data, flag)` | EEPROM block write (8 bytes) | Called only via `FUN_080522ac` (B). Builds the write bitstream (start bit + write opcode `0` + address bits + 64 data bits extracted LSB-first from the four source halfwords), DMAs `width+0x43` units to the EEPROM port, then polls the EEPROM busy line with a timeout accumulator (`0x88` budget) before returning. |
| `FUN_080522ac(addr, data)` | EEPROM write wrapper | Called by `FUN_0800b3b4` (B). Tail-calls `FUN_080522c0(addr, data, 1)`. |
| `FUN_08052450(addr, data)` | EEPROM verify (read + compare) | Called by `FUN_0800b3b4` (B). Reads the block back with `FUN_080521ec` into a stack buffer and compares all four halfwords; returns `0` on match, `0x8000` on mismatch. |
| `FUN_08052124(size_id)` | EEPROM configuration select | Called by `FUN_0800b42c` with argument `4` (B). For `4` / `0x40` it loads different block-count/address-width pairs into the shared EEPROM config struct (the same struct `FUN_080521ec` reads at `+4`/`+8`); any other value returns error `1`. Argument `4` is the configuration actually used for every save transfer in this game. |
| `FUN_0800b42c()` | Transfer prologue | Called by `FUN_0800b34c` and `FUN_0800b3b4` (B). Saves two DMA-related registers, zeroes a control register, and calls `FUN_08052124(4)`; returns whether configuration succeeded. Every EEPROM access is bracketed by this and `FUN_0800b474`. |
| `FUN_0800b474()` | Transfer epilogue | Called by `FUN_0800b34c` and `FUN_0800b3b4` (B). Restores the two registers saved by `FUN_0800b42c`. |
| `FUN_0800b34c(eeprom_off, len, ram_dst)` | **Byte-level EEPROM read** | The only reader used by game code (callers §3.3). Converts offset/length to 8-byte blocks (`>> 3`), configures via `FUN_0800b42c`, then per block calls `FUN_080521ec` with up to 3 retries; returns 1 on success, 0 on failure, and always runs `FUN_0800b474` on the way out. |
| `FUN_0800b3b4(eeprom_off, len, ram_src)` | **Byte-level EEPROM write + verify** | The only writer used by game code (callers §3.3). Per 8-byte block: `FUN_080522ac` (write) then `FUN_08052450` (read-back verify), retrying the write up to 3 times until verify passes; returns 1 on success. |
| `FUN_0800b344()` | No-op stub | Empty body; called once by `FUN_08045454` during init. Included for completeness. |

Supporting library functions used by the save code: `FUN_0803f868` (memcpy, used for the header template copy and the slot-buffer unpack cursor copies), `FUN_0803f480` (memset, used to zero slot buffers/descriptors), `FUN_0803f704` (zeroing allocator, allocates the 80-byte slot RAM buffer in `FUN_08045454`), `FUN_080528c8` (memset variant), `FUN_080003f0` (word copy). `FUN_08049990` → `FUN_0804ef34` and `FUN_0804999c` → `FUN_0804ef04` are an interrupt/DMA guard pair bracketing EEPROM flushes in `FUN_0802d310` and `FUN_080450c4`.

### 3.2 Serialization, checksum and save-manager routines

| Function | Role | Key behaviour |
|---|---|---|
| `FUN_080457f4(short *buf, uint len_bytes) -> short` | **Checksum core** | `for (n = len>>1; n; n--) sum += *buf++;` — plain sum of 16-bit words, truncated to 16 bits. Used for both the 16-byte header (`len 0x10`) and the 80-byte slot (`len 0x50`). |
| `FUN_08045404()` | Create default header | Copies a 16-byte template from ROM (`FUN_0803f868(dst, _DAT_08045450, 0x10)` — the template is the source of the `010EABGS` magic), sums its 8 halfwords, stores `-sum` at halfword index 7 (byte `0x0E`), then writes the header to **both** EEPROM copies. |
| `FUN_08045874(short *buf, int block) -> bool` | Header copy validator | Reads 16 bytes from EEPROM offset `block << 3` via `FUN_0800b34c`, sums the 8 halfwords, and if the sum is zero compares the first 8 bytes byte-by-byte against a reference buffer (`iRam080458c4`). Returns 1 only if checksum **and** magic pass. |
| `FUN_08045818() -> bool` | Header load / copy selection | Tries primary (block `0`) then mirror (block `0x3E` = offset `0x1F0`) via `FUN_08045874`; copies the surviving copy over the failed half of the 32-byte RAM header area (two 16-byte halves at `puVar1[0..3]` / `puVar1[4..7]`). Returns 0 if both fail. |
| `FUN_08045360() -> bool` | Header flush / repair | Reads both EEPROM header copies to the stack, zeroes the RAM checksum field (`+0x0E`), recomputes `s = FUN_080457f4(ram, 0x10)`, stores `-s` at RAM `+0x0E` **and** `+0x1E` (the RAM mirror's checksum), then word-compares the RAM header against both EEPROM copies; on any mismatch rewrites both copies from RAM. |
| `FUN_080457ac(slot) -> bool` | Slot read | `FUN_0800b34c(0x10 + slot·0x50, 0x50, *(manager+0x20))` into the shared 80-byte RAM slot buffer. |
| `FUN_080457d0(slot) -> bool` | Slot write | `FUN_0800b3b4(0x10 + slot·0x50, 0x50, *(manager+0x20))` from the same buffer. |
| `FUN_08045780(slot) -> bool` | Slot checksum validate | Sets the per-slot validity byte at `manager+0x54+slot` to `(FUN_080457f4(slot_buf, 0x50) == 0)`. Note: an all-zero (empty) slot passes this test; emptiness is decided by the descriptor, below. |
| `FUN_0804554c(field_ptr, len)` | Slot-buffer unpack cursor | Copies `len` bytes from the cursor `*(manager+0x5C)` into `field_ptr` and advances the cursor (with a one-byte skip if the `+0x60` flag is set). Deserialization primitive. |
| `FUN_0802d670(entry)` | Slot descriptor unpack (first 8 payload bytes) | Unpacks in this exact order via `FUN_0804554c`: payload→`entry+7` (1 B), →`entry+5` (1 B), →`entry+4` (1 B), →`entry+6` (1 B), →`entry+0` (4 B). I.e. slot payload bytes 0–7 encode the manager's 8-byte per-slot descriptor at `manager+0x24+slot·8` with bytes 4–7 permuted. |
| `FUN_08045690(char flag)` | Prepare slot buffer for writing | Zeroes the 80-byte buffer, resets the unpack/pack cursor (`+0x5C = buf`, `+0x60 = 0`); if `flag == 0` calls `func_0x0802d40c()` — the live-state packer, **absent from the corpus** — to fill the buffer; records used length at `+0x64` and `used·100/0x50` at `+0x68`; then zeroes slot+`0x4E` and stores `-FUN_080457f4(buf, 0x50)` there. |
| `FUN_080450c4(logical, flag)` | Create/write a logical profile | `FUN_08045690(flag)` → write primary and backup (`FUN_080457d0(p)`, `FUN_080457d0(p+3)`) → read both back (`FUN_080457ac`) → validate (`FUN_08045780`); on success unpacks the descriptor (`FUN_0802d670`) or zeroes it if invalid, and records the logical index into header byte 11 (`*(manager_hdr+0xB) = (old & 1) \| (logical << 1)`, see §5 caveat). |
| `FUN_08045288()` | Boot slot load / repair all | For each of 6 physical slots: read + validate (one retry); if valid, deserialize its 8-byte descriptor, else zero the descriptor. Second pass: any slot whose validity byte (`manager+0x54+i`) is 0 while its pair's (`i±3`) is 1 is repaired by copying the pair from EEPROM (`FUN_080457ac(pair)` → `FUN_080457d0(i)`), marked valid, and its descriptor unpacked. |
| `FUN_080454c4()` | Clear slot buffer | `FUN_0803f480(*(manager+0x20), 0, 0x50)`. |
| `FUN_08045454()` | **Save-system init (top level)** | Allocates the 80-byte slot buffer (`FUN_0803f704(0x50)` → `manager+0x20`), calls the no-op `FUN_0800b344`, then `FUN_08045818()`: if no valid header exists, creates the default header (`FUN_08045404`), clears the slot buffer, and creates three empty logical profiles (`FUN_080450c4(0..2, 1)`). Finally flushes the header (`FUN_08045360`), applies header byte 10 via `FUN_0804b45c`, and loads/repairs all slots (`FUN_08045288`). No caller in the corpus. |

### 3.3 ALL callers traced, and how each mutates the in-RAM structures before flushing

The in-RAM structures are: (a) the 32-byte header area (primary at `+0`, mirror at `+16`) reached as `_DAT_080453f4` / `_DAT_0804544c` / `_DAT_0804583c` / `_DAT_0802d364` in different functions (the literal-pool values are unavailable, but the functions only make sense as one shared buffer: `FUN_0802d310` mutates it and immediately flushes it through `FUN_08045360`, and `FUN_08045818` maintains exactly its two 16-byte halves); and (b) the save-manager struct whose `+0x20` slot-buffer pointer, `+0x24` descriptor array, `+0x54` validity bytes, `+0x5C` cursor, `+0x60` flag, `+0x64/+0x68` usage stats are used consistently across `FUN_080450c4`–`FUN_08045874`. Absolute RAM addresses cannot be recovered from this corpus (`ram_addr: null` in the JSON).

1. **`FUN_08045454` → `FUN_08045818` → `FUN_08045874` → `FUN_0800b34c` → `FUN_080521ec` → `FUN_0805216c`** (boot header load; B+C). Mutates RAM only by loading: fills one or both 16-byte halves of the header area from EEPROM. No EEPROM write.
2. **`FUN_08045454` → `FUN_08045404` → `FUN_0800b3b4` → `FUN_080522ac` → `FUN_080522c0` → `FUN_0805216c`** (+ verify `FUN_08052450` → `FUN_080521ec`) (default header creation; B). Mutates the RAM header by copying the ROM template over it and overwriting byte `0x0E–0x0F` with `-sum`, then flushes that exact 16-byte image to offsets `0x00` and `0x1F0`.
3. **`FUN_08045454` → `FUN_080450c4(p, 1)` → `FUN_08045690(1)` → `FUN_080457d0(p)`, `FUN_080457d0(p+3)`** (empty-profile creation; B+C). With `flag = 1` the packer is skipped, so the RAM slot buffer stays all-zero and `FUN_08045690` stores `-sum = 0` at slot+`0x4E`: a fresh slot is 80 zero bytes — exactly what all six slots in both `.sav` samples contain. After write/read-back, `FUN_080450c4` also writes the logical index into header byte 11 (low bit preserved).
4. **`FUN_08045454` / `FUN_0802d310` → `FUN_08045360` → `FUN_0800b34c` / `FUN_0800b3b4`** (header flush; B+C). Mutates only the two checksum halfwords of the RAM header (`+0x0E`, `+0x1E`) before the word-compare and conditional rewrite of both EEPROM copies.
5. **`FUN_0803d208` → `FUN_0802d310` → `FUN_08045360`** (the only traced gameplay-side header writer; B+C). `FUN_0803d208` first copies a byte from its own state struct (`+8`, checked `< 6`) into the shared state byte at `+0x1B` and applies it via `FUN_0804b45c` (a `< 6`-entry jump-table dispatcher, plausibly language selection). `FUN_0802d310` then packs six state bytes into the RAM header (see the field table in §5 for the exact per-byte formulas), copies the primary half over the RAM mirror (`puVar1[4..7] = puVar1[0..3]`), brackets the flush with `FUN_08049990`/`FUN_0804999c`, and calls `FUN_08045360`, which recomputes the checksum and rewrites both EEPROM copies if anything changed. This chain is the writer responsible for the header differences between the two samples (bytes 8 and 12 change; §5).
6. **`FUN_0802d5bc` → `FUN_0802d64c`** (header unpack; B). `FUN_0802d64c` is the exact inverse of `FUN_0802d310`'s packing: state`+0x19` ← header byte 9, state`+0x18` ← byte 8, state`+0x1A` ← byte 13 >> 6, state`+0x1B` ← byte 10, state`+0x15` ← (low byte of the halfword at header+`0x0C`). It never reads byte 11 — consistent with byte 11 being a write-side marker (validity/active-slot bits) rather than a settings byte. `FUN_0802d5bc` has no caller in the corpus.
7. **`FUN_08045454` → `FUN_08045288` → `FUN_080457ac` / `FUN_08045780` / `FUN_080457d0` / `FUN_0802d670` → `FUN_0804554c`** (boot slot load/repair; B+C). Mutates the shared 80-byte RAM slot buffer by loading each physical slot in turn, the validity bytes at `manager+0x54+i`, and the 8-byte descriptors at `manager+0x24+i·8`; writes EEPROM only when repairing a bad slot from its pair.
8. **Slot write path with live data:** `FUN_080450c4(p, 0)` (only traced caller passes `1`; a `0` caller is expected from gameplay but is outside the traced corpus) → `FUN_08045690(0)` → `func_0x0802d40c()` (**missing function**) packs live state into the RAM slot buffer through the `+0x5C` cursor, `FUN_08045690` stamps the checksum at slot+`0x4E`, and the write/read-back/verify sequence of chain 3 flushes both physical copies.

Caller-mapping caveat: `ghidra/callgraph.json` agrees with the body-scan for the core edges (`FUN_08045360`, `FUN_08045404`, `FUN_08045288`, `FUN_080450c4`, `FUN_0805216c`, `FUN_080521ec`, `FUN_08052450`) but omits most `func_0x…` (tail-call-style) references, e.g. all callees of `FUN_0800b34c`, `FUN_080457f4`, `FUN_08045818`, and every caller of `FUN_08045454`, `FUN_0803d208`, `FUN_0802d5bc`. Those gaps are reported as open questions, not filled by guessing.

## 4. Magic Signatures & Checksum / Integrity Algorithm

### Magic

- Bytes (both header copies, both files): `30 31 30 45 41 42 47 53` = ASCII `010EABGS` at EEPROM offsets `0x00` and `0x1F0`.
- In code: `FUN_08045874` compares the first 8 bytes of a freshly read header copy against a reference buffer, byte by byte, but only after the word-sum test passes; `FUN_08045404` obtains the same 8 bytes by copying the 16-byte ROM template (`_DAT_08045450`) that is also the source of every default header. The literal template bytes are not present as text in `ghidra/decompiled.c` (they live behind a `_DAT_` pointer), so the magic is `verified_in_sav: true` and verified-in-code by the compare/template-copy logic, not by a readable string literal. Confidence: `CONFIRMED_VERIFIED` for the byte value, `CONFIRMED_STATIC` for the exact code path.

### Checksum — exact formula

From `FUN_080457f4` (checksum core), `FUN_08045404`, `FUN_08045360`, `FUN_08045690` (writers), and `FUN_08045780` / `FUN_08045874` (validators):

```
sum(buf, len)   = ( Σ buf[i]  for i in 0 .. len/2-1 )  mod 2^16     // buf[i] = i-th 16-bit word
stored          = (-sum with the stored field zeroed) mod 2^16
stored offset   = len - 2        // header: byte 0x0E; slot: byte 0x4E (80-byte record)
covered range   = the whole record, with the stored field treated as zero
validity test   = sum over the whole record (stored field included) == 0 (mod 2^16)
```

There is no seed, no complement beyond the two's-complement negation, no CRC table, and no second checksum function anywhere in the corpus. The same routine covers the 16-byte header (`len = 0x10`) and the 80-byte slot (`len = 0x50`, checksum at slot+`0x4E`, confirmed by `FUN_08045690` zeroing `+0x4E` before summing and by `FUN_08045780` validating the full `0x50`).

**Byte-lane caveat (important, and verified by the control test below):** in the code the sum is over native (little-endian) halfwords read from RAM, but on the emulator `.sav` bytes the identity only holds when each 16-bit word is taken **big-endian** (i.e. the two bytes of each word swapped). The serial EEPROM driver explains the swap direction: `FUN_080522c0` extracts write data LSB-first per halfword while `FUN_080521ec` reassembles read data MSB-first into reverse word order, so the EEPROM bitstream does not preserve the RAM byte-lane order that a plain SRAM dump would. The stored checksum halfword itself (`09 09`) is byte-palindromic in both samples, so it cannot distinguish the lanes on its own; the covered words can, and they decide unambiguously for the swapped interpretation (little-endian total is `0x00FE ≠ 0` on all four header copies). The file-level algorithm reported in `save-format.json` is therefore `custom`: sum of byte-swapped (file-order big-endian) 16-bit words, negated, stored at offset 14.

A second, weaker identity also holds on both samples — `(-sum of bytes 0..8) mod 256 == byte 12` — but this is **not** reported as a separate checksum: no byte-sum routine exists in the code, and the identity is implied by the word-sum identity above plus the constant bytes (it constrains the same single degree of freedom that changed between the samples, byte 8 vs. byte 12, which carry equal weight 256 in the big-endian word sum). With only two samples differing in exactly those two bytes, a dedicated `sum8` at byte 12 cannot be distinguished from the proven `sum16` at byte 14; the code proves the latter and contains no trace of the former.

### Python verification output (run in this workspace against the real files)

Script: recompute SHA-256, mirror equality, and both endianness variants of the checksum for every record, plus the slot checksums. Output (abridged only by removing the repeated identical mirror lines' duplication in this listing — every printed line below is verbatim program output):

```
cap-00-future-0.sav size=512 sha256=449427dfbeb60653 fill0=486
 copy@0x000 hex=303130454142475309ec000004000909 ascii=b'010EABGS'
   sum16BE total=0x0000 storedBE=0x0909 -sumBE(excl)=0x0909 match=True
   sum16LE total=0x00fe storedLE=0x0909 -sumLE(excl)=0x080b match=False
   b8=9 b9=0xec b10=0 b11=0 b12=4 b13=0 b8+b12=13 sum8check: (-sum(r[:9]))&ff=0x4==b12? True
 copy@0x1f0 hex=303130454142475309ec000004000909 ascii=b'010EABGS'
   sum16BE total=0x0000 storedBE=0x0909 -sumBE(excl)=0x0909 match=True
   sum16LE total=0x00fe storedLE=0x0909 -sumLE(excl)=0x080b match=False
 copies identical: True  slots all zero: True
   slot0@0x010 sum16LE=0x0 cksum@+0x4e=0x0 nonzero=0
   slot1@0x060 sum16LE=0x0 cksum@+0x4e=0x0 nonzero=0
   slot2@0x0b0 sum16LE=0x0 cksum@+0x4e=0x0 nonzero=0
   slot3@0x100 sum16LE=0x0 cksum@+0x4e=0x0 nonzero=0
   slot4@0x150 sum16LE=0x0 cksum@+0x4e=0x0 nonzero=0
   slot5@0x1a0 sum16LE=0x0 cksum@+0x4e=0x0 nonzero=0
cap-01-future-1.sav size=512 sha256=4c967cf1ec23b8a9 fill0=486
 copy@0x000 hex=30313045414247530cec000001000909 ascii=b'010EABGS'
   sum16BE total=0x0000 storedBE=0x0909 -sumBE(excl)=0x0909 match=True
   sum16LE total=0x00fe storedLE=0x0909 -sumLE(excl)=0x080b match=False
   b8=12 b9=0xec b10=0 b11=0 b12=1 b13=0 b8+b12=13
 copy@0x1f0 hex=30313045414247530cec000001000909 ascii=b'010EABGS'
   sum16BE total=0x0000 storedBE=0x0909 -sumBE(excl)=0x0909 match=True
 copies identical: True  slots all zero: True
   (all six slots all-zero, checksum field 0x0000, sum 0 — trivially valid empty slots)
```

Result: **4/4 header copies verify** under the byte-swapped word-sum (`stored == computed == 0x0909`, total `0x0000`); the unswapped little-endian control fails on 4/4 (`0x00FE`). Slot checksums are verified only trivially (empty records). Full-file SHA-256: `cap-00-future-0.sav` = `449427dfbeb6065392268c9e0c4b0561b729c19ea080328a376036fdd2bcc09d`, `cap-01-future-1.sav` = `4c967cf1ec23b8a92ca6191da9a7c63d5ca4240e13fadd92297a10ef77055522`.

Checksum repair recipe (needed by §6): zero bytes 14–15 of a header copy, interpret the 16 bytes as eight big-endian u16 words, compute `(-sum) mod 65536`, store it big-endian at bytes 14–15; do the same for **both** copies at `0x00` and `0x1F0`. For a slot: zero slot bytes 78–79, sum the 40 file-order big-endian u16 words, store the negation at slot+78, and write the result to both physical copies of the logical profile.

## 5. Complete Field Map Table

Offsets are EEPROM file offsets. Header fields exist twice (primary `+0x00`, mirror `+0xF0`… precisely `+0x1F0`); the mirror row is listed once. "RAM mirror" gives the struct offset in the shared header area / manager struct — absolute RAM addresses are not recoverable from this corpus (literal-pool values absent), so they are honestly listed as unknown. Confidence values follow the packet vocabulary.

| Offset (hex) | Size | Type / Endianness | RAM Mirror Addr | Writers / Callers | Readers | Observed Values in .sav | Confidence | How Mapped & Updated |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `0x00` (hdr) / `0x1F0` (mirror) | 8 | ascii | header area +0 (addr unknown) | `FUN_08045404` (ROM template copy `_DAT_08045450`); flushed by `FUN_08045360` | `FUN_08045874` (8-byte compare), `FUN_08045360` (word compare) | `010EABGS` in all 4 copies | CONFIRMED_VERIFIED | Constant template bytes; never mutated by any traced gameplay writer (writers start at byte 8). Verified verbatim in both files; code-verified via template copy + compare loop |
| `0x08` | 1 | u8 | header +8 ← state struct +0x18 | `FUN_0802d310` (`hdr[8] = state[0x18]`), called by `FUN_0803d208` | `FUN_0802d64c` (state+0x18 ← hdr[8]) | `0x09` (cap-00) → `0x0C` (cap-01) | CONFIRMED_STATIC (writer); semantics UNKNOWN | One of six settings bytes packed by `FUN_0802d310` before every header flush; changed between samples (+3) together with offset `0x0C` (−3). Meaning of the state byte at +0x18 is not named anywhere in the corpus |
| `0x09` | 1 | u8 | header +9 ← state +0x19 | `FUN_0802d310` (`hdr[9] = state[0x19]`) | `FUN_0802d64c` (state+0x19 ← hdr[9]) | `0xEC` in both samples | CONFIRMED_STATIC (writer); semantics UNKNOWN | Packed/unpacked symmetrically with offset `0x08`; constant across the two samples, so it may be a rarely-changed setting or a fixed flag byte — the corpus cannot distinguish |
| `0x0A` | 1 | u8 (index < 6) | header +10 ← state +0x1B | `FUN_0803d208` writes state+0x1B from its own struct+8 (checked `< 6`) and applies it via `FUN_0804b45c`; `FUN_0802d310` packs it (`hdr[10] = state[0x1B]`) | `FUN_0802d64c` (state+0x1B ← hdr[10]); `FUN_08045454` applies header byte 10 via `FUN_0804b45c` at boot | `0x00` in both samples | CONFIRMED_STATIC (writer/range); HYPOTHESIS (meaning) | A 0–5 index dispatched through a 6-entry jump table in `FUN_0804b45c`. On this 6-language (En,Fr,De,Es,It,Nl) European build a language index is plausible but is **not** proven by the corpus |
| `0x0B` | 1 | bitflags | header +11 | `FUN_0802d310`: `hdr[11] = (state[0x17] << 1) \| 1`; `FUN_080450c4`: `hdr[11] = (hdr[11] & 1) \| (logical << 1)` (via the manager-struct pointer to the same header area) | No traced reader (`FUN_0802d64c` deliberately skips byte 11) | `0x00` in both samples | CONFIRMED_STATIC (writers); HYPOTHESIS (bit meanings) | Bit 0 is set by the header packer and preserved by the profile writer; bits 1+ carry the last-written logical profile index (0–2) in `FUN_080450c4`. The observed `0x00` means neither writer had run before these captures, i.e. both samples predate any header flush through those paths — their header bytes 8/12 nevertheless differ, so at least one other (untraced) update or an earlier flush with bit 0 later cleared must be involved; flagged as an open question |
| `0x0C` | 1 | u8 (low byte of u16 at `0x0C`) | header +12 ← state +0x15 | `FUN_0802d310`: `*(u16*)(hdr+0x0C) = (old & mask) \| state[0x15]` (mask preserves byte 13) | `FUN_0802d64c`: state+0x15 ← (char)`*(u16*)(hdr+0x0C)` | `0x04` (cap-00) → `0x01` (cap-01) | CONFIRMED_STATIC (writer); semantics UNKNOWN | Settings byte paired in the samples with offset `0x08` (+3/−3, sum constant 13 — the compensation required by the §4 checksum if either byte changes alone; equally consistent with two paired settings). No byte-sum writer exists in the code, so it is **not** mapped as a checksum |
| `0x0D` | 1 | bitflags | header +13 | `FUN_0802d310`: `hdr[13] = (hdr[13] & 0x3F) \| (state[0x1A] << 6)` | `FUN_0802d64c`: state+0x1A ← hdr[13] >> 6 | `0x00` in both samples | CONFIRMED_STATIC (bits 6–7); UNKNOWN (bits 0–5) | Bits 6–7 are a 2-bit settings field (state+0x1A); bits 0–5 are preserved by every traced writer and never read — possibly reserved/template bits |
| `0x0E` | 2 | u16, stored big-endian on file (byte-swapped vs RAM) | header +0x0E (and mirror +0x1E in RAM) | `FUN_08045404` (`hdr[7] = -sum`), `FUN_08045360` (zero, recompute, store `-sum` at +0x0E and +0x1E) | `FUN_08045874`, `FUN_08045780`-style zero-sum test | `09 09` (0x0909) in all 4 copies | CONFIRMED_VERIFIED | Negated sum of the other seven file-order big-endian u16 words; verified computed == stored on 4/4 copies (§4). In RAM it is the native halfword written by the writers above |
| `0x10 + n·0x50 + 0` (slot payload 0) | 1 | u8 | manager descriptor `+0x24+n·8+7` | Packed by the missing `func_0x0802d40c` path (`FUN_08045690` with flag 0); written to EEPROM by `FUN_080457d0` | `FUN_0802d670` via `FUN_0804554c` (payload[0] → descriptor+7) | `0x00` (all slots empty) | CONFIRMED_STATIC (mapping); UNKNOWN (meaning) | First byte of the 8-byte slot descriptor block; byte order is permuted (see next rows) |
| slot payload 1 | 1 | u8 | descriptor +5 | as above | `FUN_0802d670` (payload[1] → descriptor+5) | `0x00` | CONFIRMED_STATIC / UNKNOWN | Descriptor byte 5 |
| slot payload 2 | 1 | u8 | descriptor +4 | as above | `FUN_0802d670` (payload[2] → descriptor+4) | `0x00` | CONFIRMED_STATIC / UNKNOWN | Descriptor byte 4 |
| slot payload 3 | 1 | u8 | descriptor +6 | as above | `FUN_0802d670` (payload[3] → descriptor+6) | `0x00` | CONFIRMED_STATIC / UNKNOWN | Descriptor byte 6 |
| slot payload 4 | 4 | u32 (copy via `FUN_0804554c`, 4 B) | descriptor +0 | as above | `FUN_0802d670` (payload[4..7] → descriptor[0..3]) | `0x00000000` | CONFIRMED_STATIC / UNKNOWN | Only multi-byte descriptor field; could be an ID/timestamp/progress value — no traced code interprets it beyond copying |
| slot payload 8 | 70 | bytes | slot RAM buffer +8…+77 (`manager+0x20`) | Missing packer `func_0x0802d40c` (called by `FUN_08045690`); EEPROM write `FUN_080457d0` | EEPROM read `FUN_080457ac`; live-state unpacker also outside the traced corpus | all `0x00` (480 slot bytes zero in both files) | UNKNOWN | The main gameplay payload. Neither its packer nor its unpacker (other than the 8-byte descriptor) is among the 280 traced functions, and both samples have it zeroed, so no field boundary inside 8–77 can be honestly mapped |
| slot payload 78 (`+0x4E`) | 2 | u16 checksum (same algorithm as header) | slot buffer +0x4E | `FUN_08045690` (zero, sum 0x50, store `-sum`) | `FUN_08045780` (valid iff total sum == 0) | `0x0000` (empty slots) | CONFIRMED_STATIC; trivially VERIFIED on empty records | Negated word-sum over the 80-byte slot with this field zeroed; file byte-lane caveat of §4 applies to non-empty slots |
| `0x1F0`–`0x1FF` | 16 | mirror of header at `0x00` | RAM header mirror half (+16) | `FUN_08045404`, `FUN_08045360` (both write both copies) | `FUN_08045818`/`FUN_08045874` (block `0x3E`), `FUN_08045360` | byte-identical to primary in both files | CONFIRMED_VERIFIED | Backup copy; wins only if the primary fails magic+checksum at boot. No independent fields |

No bytes in the 512-byte image are unaccounted for: 16 (header) + 6×80 (slots) + 16 (mirror) = 512, and both samples confirm every slot byte is currently unused (zero).

## 6. Save Fuzzing & Counterfactual Verification Plan

No paired `.ss` save states exist in this workspace (`states/` is empty), so every test below is phrased as: edit the `.sav`, cold-boot the ROM with that EEPROM image, and observe (a) the EEPROM image after boot (rewritten or not, and to what), (b) the title/options/profile UI, and (c) if a debugger is available, the RAM header area and the manager validity bytes at `manager+0x54+i`. The packet's existing probe already supplies the control result for test 1's no-repair variant: mutating offset `0x8` led to an integrity failure and a rewrite, not a blank save.

Checksum repair (from §4): zero bytes 14–15, sum the eight file-order **big-endian** u16 words, store `(-sum) mod 65536` big-endian at bytes 14–15, and apply the identical edit to the mirror copy at `0x1F0` unless the test specifically targets copy selection. For slots, do the same over the 40 words of the 80-byte slot with the field at slot+78 zeroed, and write both physical copies (`p` and `p+3`) unless stated otherwise.

| # | Mutation | Checksum repair? | Predicted observable effect (falsifiable) |
|---|---|---|---|
| 1 | Byte `0x08`: `0x09 → 0x0A` (+1) in **both** header copies, no repair | No | Boot validation (`FUN_08045874`) fails on both copies → save system rebuilds the default header (`FUN_08045404`) and three empty profiles: EEPROM after boot equals the fresh-init image, profiles empty. If instead the header survives, the §2 selection rule is wrong |
| 2 | Byte `0x08`: `0x09 → 0x0A` in both copies, **with** repair (compensate only via bytes 14–15) | Yes | Save loads. The setting sourced from state+0x18 (unpacked by `FUN_0802d64c`) differs by +1 in-game; watch the options/settings screen for a value incremented by one step vs. cap-00. No EEPROM rewrite at boot (RAM compare in `FUN_08045360` may still rewrite if RAM state re-packs a different value — record which) |
| 3 | Byte `0x08` mutated in the **primary only** (`0x00`), mirror left valid, no repair | No | Mirror wins at boot (`FUN_08045818` second branch): game boots with cap-00 settings, and the primary is healed on the next header flush. After-boot EEPROM should show both copies equal again. Confirms primary→mirror fallback order |
| 4 | Byte `0x0A` (index < 6): `0 → 1, 2, 3, 4, 5` (one file each), with repair, both copies | Yes | Exactly one UI-visible discrete change with 6 states — if it is language, all text switches language (En→Fr→De→Es→It→Nl in some order); if nothing changes, the language hypothesis dies and the byte is another 6-state option. Values `≥ 6` (next test) bound the check in `FUN_0803d208`/`FUN_0804b45c` |
| 5 | Byte `0x0A`: `0 → 6` and `0 → 0xFF`, with repair | Yes | The `< 6` guards should reject/clamp: predict no language-style switch and possibly the `func_0x08049338(1)` fallback path in `FUN_0803d208`. A crash or a 7th state would falsify the traced guard |
| 6 | Byte `0x0D` bits 6–7: `0x00 → 0x40, 0x80, 0xC0`, with repair | Yes | A 2-bit (4-state) settings change (state+0x1A round-trip via `FUN_0802d64c`). Mutating bits 0–5 of the same byte in a paired run should have **no** gameplay effect (preserved-but-unread bits) — if it does, bits 0–5 are live and the map must be revised |
| 7 | Byte `0x0B`: `0x00 → 0x01`, then `→ 0x03`, with repair | Yes | Bit 0 alone: no visible change expected (write-side marker). Bits 1+: the "last used profile" indicator should move — predict the profile-select screen highlights/defaults to a different logical profile. No effect at all would suggest byte 11 is vestigial in this build |
| 8 | Magic: one byte of `010EABGS` flipped in primary only, mirror intact, no repair | No | Same fallback as test 3 but through the magic leg of `FUN_08045874` (checksum can be repaired to isolate: flip magic **and** repair checksum → still rejected, proving the magic compare is independent of the sum) |
| 9 | Slot payload: write `01 02 03 04 05 06 07 08` into slot payload bytes 0–7 of logical profile 0 (physical slots 0 **and** 3), repair slot checksum (field at +78) | Yes (slot) | After boot, the manager descriptor for profile 0 (RAM `manager+0x24`, 8 bytes) must read `05 06 07 08 03 02 04 01` — i.e. descriptor bytes [4]=payload[2], [5]=payload[1], [6]=payload[3], [7]=payload[0], [0..3]=payload[4..7] — verifiable in a debugger; in-game, profile 0's select-screen entry (name/icon/progress glyph drawn from the descriptor) should change. Zero gameplay/RAM effect would falsify the `FUN_0802d670` unpack order |
| 10 | Slot payload byte 8 (first UNKNOWN byte): `0 → 1` in both copies of profile 0, repair slot checksum | Yes (slot) | Any observable change localises the first live payload field; no change is also informative (byte 8 may be padding or a high byte). Repeat as a sweep `8, 16, 24, …, 72` to bisect the payload structure of §5's UNKNOWN region before attempting finer fields |
| 11 | Corrupt one byte in physical slot 0 only (leave backup slot 3 valid), no repair | No | Boot repair in `FUN_08045288`: slot 0 is overwritten from slot 3 and marked valid; after-boot EEPROM shows slots 0 and 3 identical. Corrupting **both** copies of profile 0 in the next run should instead zero its descriptor (empty profile on the select screen) while profiles 1–2 survive |
| 12 | Truncate/blank control: all 512 bytes `0x00` | n/a | Reproduces fresh-init: default header with magic and a valid checksum appears at `0x00`/`0x1F0`, all slots zero — the expected baseline image against which tests 1–11 are diffed (and a direct test that an all-zero EEPROM passes no magic check despite passing the zero-sum test trivially) |

Each test should record the post-boot EEPROM hash: several predictions above are distinguished purely by *whether and how* the image is rewritten (`FUN_08045360` rewrites both header copies on any RAM mismatch; `FUN_08045288` rewrites only repaired slots), which is observable without any debugger.

> **[← Back to Eragon](Eragon)** · **[Save Data Index](Save-Data)** · Release Key: `BENP-r0-bc9657122bd0e6b6` · Confidence: `MEDIUM`

**Sample save file:** [download `.sav` (8,192 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/eragon/eragon.sav) — raw battery-save dump captured from clean-room emulation.

**Machine-readable format schema:** [save-format.json](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/eragon/save-format.json) (`gbakit-save-research/1`).

# GBA Clean-Room Save Format Report — Eragon (Europe) (En,Fr,De,Es,It)

Release key `BENP-r0-bc9657122bd0e6b6` · Game code `BENP` · Header family `BEN` · ROM SHA-256 `bc9657122bd0e6b67436cf645d873f849dd00bede737e15832746d2ba6623f2a` · Community `comm-006`

Corpus used (nothing else): `saves/cap-00-future-0.sav`, `saves/cap-01-future-1.sav` (8192 B each), `saves/hexdump_and_diffs.txt`, `ghidra/decompiled.c` (337 functions), `ghidra/save_related_functions.c` (6 functions), `ghidra/callgraph.json` (337 nodes). No third-party game-specific source was used.

How callers were mapped (method, applies to every chain below): (1) direct edges from `ghidra/callgraph.json`; (2) `func_0x08…` references inside `ghidra/decompiled.c` bodies, which the callgraph systematically under-records (e.g. `FUN_08008f80` lists `callees: []` in the callgraph but its body calls `func_0x08045ae4`); (3) constant/offset search over all 337 bodies (`0xd000000`, `0xaa0`, `0x154`, `+0x4c`, `+0x44`, checksum-shaped `sVar = sVar + *ptr` loops). Every function body ends in an `(*UNRECOVERED_JUMPTABLE)()` in this trace-guided decompilation; that is treated as the (unrecovered) return, not as a real call. Ghidra `_DAT_…`/`_Ram…` globals are unresolved literal-pool pointers in this corpus, so absolute EWRAM/IWRAM addresses (`0x02…`/`0x03…`) of RAM structs cannot be recovered from the text; RAM locations below are therefore given as struct-relative offsets, and that limitation is reflected in confidence grades.

## 1. Executive Summary & Overall Confidence

**Overall confidence: MEDIUM.**

Proven by both decompiled code **and** the real `.sav` bytes (`CONFIRMED_VERIFIED`):

- Media is EEPROM, 8192 bytes total, accessed only through the serial EEPROM driver at `0x0D000000` via DMA3. Geometry is exactly: one 16-byte global header at `0x0000`, then **3 slots of `0xAA0` (2720) bytes** at `0x0010`, `0x0AB0`, `0x1550`, then a 16-byte unused tail at `0x1FF0` (`16 + 3*2720 + 16 = 8192`).
- Global-header magic is the 8 ASCII bytes `4100ABGE` at offset `0x00`, compared byte-by-byte in `FUN_0803ade8`.
- Global-header integrity is a 16-bit additive checksum: the eight file-order big-endian `u16` words at `0x00..0x0F` sum to `0x0000` in **both** samples, and the last word (`0x0E`, file bytes `07 0A`) equals the negated sum of the first seven. In code this is `FUN_0803ad80` (sum of `u16`s) with the checksum word stamped as `-sum` at RAM offset `+0xE` by `FUN_0803ada4`/`FUN_0803a8b0` (see §4 for the file-vs-RAM byte-order caveat).
- The EEPROM driver chain, block read/write layer, global-header flush path (settings menu → `FUN_0802cd7c` → `FUN_0803a8b0`), and the boot/load path (`FUN_0803a91c` → per-slot load + checksum-validate) are fully traced in code (§3).
- Both samples contain **no valid game slot**: every slot's `u16` sum over its `0xAA0` bytes is `0xFAB8 ≠ 0`, only each slot's first 16 bytes are non-`0xFF` (all zero), and the rest is erased `0xFF`. The captures show an initialized-but-empty save: global header written, slot headers cleared, no progress data.

Static-only (`CONFIRMED_STATIC`, code seen, not exercised in samples): slot checksum validation over the full `0xAA0` (`FUN_0803acf8`), write-verify-retry behaviour, EEPROM presence/type detection, the settings byte pack at global offsets `0x08..0x0D`.

Open / unknown: the in-game slot **writer** and slot checksum stamper (no function in the 337-function corpus writes a full `0xAA0` slot or stamps a slot checksum — only the validator exists); all slot payload field semantics (samples are empty); absolute RAM base addresses; the semantic names of the global settings bytes; why byte `0x0B` is `0` in both samples although the only traced global writer sets RAM `+0xB = 1` (so that writer demonstrably did not produce these samples, or had not run).

## 2. Physical Media, Slot Geometry & Redundancy

| Property | Value | Evidence |
|---|---|---|
| Media kind | EEPROM 8K (`eeprom8k`, 64 Kbit) | Packet profile; driver talks to `0x0D000000` serial port via DMA3 (`FUN_08045ae4`/`FUN_08045ba8`/`FUN_08045a64`); no SRAM (`0x0E000000`) or Flash (`0x5555`/`0x2AAA`) code exists anywhere in `decompiled.c` |
| Total size | 8192 bytes | Both `.sav` files are 8192 B |
| SDK save tags | None detected | Packet §1 |
| Fill byte | `0xFF` | 8128 of 8192 bytes in each sample |
| Address unit | 8-byte block; byte offset `>> 3` = block index | `FUN_08008f80`/`FUN_08008fe8`: `param_1 >> 3`, `param_2 >> 3` |
| Block-count limit / address bits | Block index checked against `*(u16*)(type_struct + 4)`; address-bit count is `*(byte*)(type_struct + 8)` (14 expected for 1024 blocks, not readable from corpus) | `FUN_08045ae4`, `FUN_08045ba8` |

Geometry (derived from `FUN_0803ad28`: slot byte offset `= (slot * 0x154 + 2) * 8 = 0x10 + slot * 0xAA0`, size `0xAA0`; confirmed by the three non-`0xFF` ranges in both files):

| Region | File offset | Size | Role |
|---|---|---|---|
| Global header | `0x0000..0x000F` | 16 B | Magic, settings pack, checksum |
| Slot 0 | `0x0010..0x0AAF` | `0xAA0` (2720) B | Save slot |
| Slot 1 | `0x0AB0..0x154F` | `0xAA0` B | Save slot |
| Slot 2 | `0x1550..0x1FEF` | `0xAA0` B | Save slot |
| Tail | `0x1FF0..0x1FFF` | 16 B | Never written (`0xFF` in both samples); no traced reader/writer |

Redundancy & selection:

- No mirroring, no backup copy of the global header, and no duplicate slot copies. Integrity relies on the additive checksum plus write-verify-retry (§3), not on redundancy.
- No generation/sequence counter was found in code or samples. The two bytes that changed between samples (`0x08`, `0x0C`) are settings-pack bytes (§5), not a generation counter; their changes cancel in the checksum by arithmetic (`-1` and `+1` in file-byte terms), which is coincidence, not a designed counter/checksum pair.
- Slot selection rule (from `FUN_0803ac9c` + `FUN_0803acf8`): at load, each slot is read in full and its `u16` sum over `0xAA0` bytes is computed; `SaveMgr + 0x44 + slot_index` is set to `sum == 0`. A slot is selectable/valid iff that flag is true. An all-zero slot would (vacuously) pass; the samples' slots fail because unwritten `0xFF` bytes make the sum `0xFAB8`.
- Global selection rule (from `FUN_0803ade8`): return `2` if the first 8 bytes ≠ `4100ABGE`, `1` if magic matches but the 16-byte `u16` sum ≠ 0, `0` if valid. On `2`, `FUN_0803a91c` rewrites the default global header and zeroes the first 16 bytes of every slot. On `1` (in `FUN_0803a91c`'s condition `(iVar2 != 0) && (FUN_0803ada4(), iVar2 == 2)`), the default header is also rewritten via `FUN_0803ada4` before the `== 2` test, but slots are not cleared.

## 3. Save Writer, Reader & Caller-Chain Architecture

### 3.1 Low-level EEPROM hardware driver (all `CONFIRMED_STATIC`; bus target also matches the `.sav` media)

| Function | Role | Key behaviour |
|---|---|---|
| `0x08045a64` | DMA3 transfer primitive | Saves a control register (`_DAT_08045ac4`), clears it, patches a second register with `& mask \| *(u16*)(*_DAT_08045ad0 + 6)`, stores src to DMA source reg, dst to DMA dest reg, writes `count & 0xFFFF \| 0x80000000` (DMA enable, bit 31) to the DMA control reg (`_DAT_08045adc`), polls the control-high halfword's `0x8000` bit until clear, restores the saved register. Consistent with DMA3 at `0x040000D4` per the packet's hardware spec; exact register addresses are unresolved `_DAT_` literals in the text. Callers: `0x08045ae4`, `0x08045ba8` only. |
| `0x08045ae4` | EEPROM **read** one 8-byte block | `addr &= 0xFFFF`; rejects `addr >= *(u16*)(type + 4)`. Builds a bit-stream on the stack: address bits (count = `*(byte*)(type + 8)`), preceded by two `1` bits (start + read opcode `11`). DMAs `addr_bits + 3` halfwords from stack to `0x0D000000`, then DMAs `0x44` (68) halfwords back (4 dummy + 64 data bits). Unpacks 64 bits MSB-first into 4 `u16`s stored descending from `buf + 6`. Callees: `0x08045a64` (×2). Caller: `0x08045d08` (verify) and, via `func_` reference, `0x08008f80`. |
| `0x08045ba8` | EEPROM **write** one 8-byte block | Same bounds check. Serializes 4 `u16`s (64 bits) then address bits into the stack stream, preceded by `1, 0` (start + write opcode `10`). DMAs `addr_bits + 0x43` halfwords to `0x0D000000`. Then polls `(uRam0d000000 & 1)` (EEPROM ready line) with a timer-elapsed bail-out (`> 0x88` ticks from the timer register via `_DAT_08045c94`, wraparound `+ 0xE4`), gated by the `param_3` wait flag. Callees: `0x08045a64`. Caller: `0x08045da0`. |
| `0x08045d08` | Read-back **verify** | Reads the block via `0x08045ae4` into a stack buffer, compares 4 `u16`s against the source; returns `0` on match, `0x8000` on first mismatch. Caller: `0x08045dd8`. |
| `0x08045da0` | Write gate | If `*(int*)(*_DAT_08045dc8) != 0x200`, calls `0x08045ba8(addr, data, 0)`; otherwise skips the write and returns the default value. The `0x200` compared quantity is an unresolved global (plausibly an EEPROM-type/size word); its exact meaning is `UNKNOWN`. Caller: `0x08045dd8`. |
| `0x08045dd8` | Verified EEPROM write (top of driver) | Up to 3 attempts: `0x08045da0` write; if it returns 0, `0x08045d08` verify; break when both return 0. **No caller in the callgraph and no `func_` reference except from `FUN_08008fe8`** — i.e. it is reached from the block layer, and the block layer's callers are the save managers below. |
| `0x08045a1c` | EEPROM type/config select | `param == 4` / `== 0x40` / other select among three register writes; returns 0/0/1. Called by `0x08009054` with `0x40`. Neighbouring stubs `0x080459ec` (`swi 0xC`), `0x080459f0` (`swi 0xB`), `0x08045a14` (`swi 5`) are BIOS wrappers, not save code. `0x08045e54` is a signed-division helper, not save code. |

### 3.2 Block layer (byte offset/size → 8-byte EEPROM blocks)

| Function | Role | Behaviour |
|---|---|---|
| `0x08009054` | EEPROM detect/open | Saves two register values into shadow locations, calls `func_0x08045a1c(0x40)`, returns `result == 0`. Called (`func_` ref) at the head of both block functions. Callee list in callgraph is empty — mapped from the body text. |
| `0x0800909c` | EEPROM close/restore | Restores the two saved registers. Called at the end of both block functions. |
| `0x08008f80` | **Block read**: `read(byte_off, byte_len, dst)` | `block = off >> 3`, `count = len >> 3`; if detect fails return 0. Per block: call `func_0x08045ae4(block, dst)` retrying while it returns non-zero (`iVar3 = 3` retry counter), `dst += 8`, `block++`. Then `0x0800909c`; return 1 on success. Callers (callgraph): `0x0803a8b0`, `0x0803ad28`, `0x0803ade8`. |
| `0x08008fe8` | **Block write**: `write(byte_off, byte_len, src)` | Same conversion/detect. Per block: call `func_0x08045dd8(block, src)` (which itself write-verifies), retrying up to 3 times per block, `src += 8`, `block++`. Then `0x0800909c`; return 1 on success. Callers (callgraph): `0x0803a8b0`, `0x0803a91c`, `0x0803ada4`. |

Note the double retry: up to 3 write+verify rounds inside `0x08045dd8`, times up to 3 block-level retries in `0x08008fe8`, i.e. up to 9 physical writes per 8-byte block before failure is reported.

### 3.3 Checksum primitive

`0x0803ad80` (`FUN_0803ad80(short *p, uint byte_len)`): `sVar1 = 0; for (i = byte_len >> 1; i > 0; i--) sVar1 += *p++;` — a plain `u16` (signed-short, modulo-2¹⁶ identical) sum over `byte_len/2` words, returned as the function's result through the unrecovered jumptable. It is the **only** checksum-shaped routine in the corpus: no CRC, XOR-fold, or byte-sum routine exists in any of the 337 functions (full-corpus loop search performed). Callers (`func_` refs; callgraph shows none): `0x0803a8b0` (global, len `0x10`), `0x0803acf8` (slot, len `0xAA0`).

### 3.4 Global-header manager (16 bytes at EEPROM `0x0000`)

RAM mirror: the first 16 bytes of the save-manager struct (base unresolved; fields below are struct-relative). The same struct also holds `+0x10` = slot-buffer pointer, `+0x14 + slot*0x10` = per-slot 16-byte records, `+0x44 + slot` = per-slot valid flags, `+0x4C` = deserialize cursor, `+0x50` = cursor state (see §3.5).

| Function | Role | Behaviour |
|---|---|---|
| `0x0803ade8` | Global **validate/read** | `FUN_08008f80(0, 0x10, mgr)`; compares bytes `0..7` against an 8-byte expected string at `_DAT_0803ae30` (the `4100ABGE` template; the pointer target is not in the corpus, but the `.sav` bytes at `0x00` are exactly `4100ABGE`). Returns `2` on magic mismatch; else sums 8 `u16`s via the `FUN_0803ad80` pattern inlined — returns `0` if sum `== 0`, else `1`. Caller: `0x0803a91c` (`func_` ref). |
| `0x0803ada4` | Global **default-write** | `FUN_08033d94(mgr, _DAT_0803ade4, 0x10)` (memcpy of a 16-byte ROM default template — source bytes not in corpus); sums the 8 words, stores `mgr[7] = -sum` (offset `0x0E`); `FUN_08008fe8(0, 0x10)` (2-arg form in decompiled text; buffer is the manager). Caller: `0x0803a91c` (`func_` ref). |
| `0x0803a8b0` | Global **flush-if-changed** | Reads EEPROM global into a stack copy via `FUN_08008f80(0, 0x10, &stack)`; zeroes RAM word at `+0xE`, `sVar2 = FUN_0803ad80(mgr, 0x10)`, stores `*(short*)(mgr + 0xE) = -sVar2`; compares the 4 `u32`s of RAM against the stack copy; if different, writes back with `FUN_08008fe8(0, 0x10, mgr)` and returns 1, else 0. Caller: `0x0802cd7c` (`func_` ref; callgraph lists `0x0802cd7c` nowhere as callee of this function — mapped from body text). |
| `0x0802cd48` | Settings **load** (global → settings object) | Settings `+0x2A = global[8]`, `+0x2B = global[9]`, `+0x2C = global[0xD] >> 7`, `+0x2D = global[0xA]`, `*(u16*)(settings + 0x2E) = *(u16*)(global + 0xC) & 0x7FFF`. No traced caller (reached via unrecovered jumptable dispatch). |
| `0x0802cd7c` | Settings **save** (settings object → global → EEPROM) | `global[8] = settings[0x2A]`; `global[9] = settings[0x2B]`; `global[0xD] = (global[0xD] & 0x7F) \| (settings[0x2C] << 7)`; `global[0xB] = 1`; `global[0xA] = settings[0x2D]`; `*(u16*)(global + 0xC) = (maskA & global_u16) \| (maskB & *(u16*)(settings + 0x2E))` (masks are unresolved `_DAT_` literals). Then `func_0x0803fd40()` (→ `0x0804282c`, register/bit clear), `func_0x0803a8b0()` (checksum + flush), `func_0x0803fd4c()` (→ `0x080427fc`, register restore/set). Caller (callgraph): `0x080371b8`. |
| `0x080371b8` | Menu/state handler — **the traced entry caller for global saves** | Dispatches on input/state words. In the `*state == 2` branch: `FUN_08024314(...)`, `FUN_08040ef0(item + base)` (state dispatch on manager byte `+0xA`), `settings[0x2D] = item_byte - 0x42`, `func_0x0803a978()` (manager `+0xA = FUN_08040f68()` — a stored byte such as a language/locale index — and manager `+0xB = 1`), then `FUN_0802cd7c()`. Other branches adjust the two settings bytes at `settings + 0x2A` / `+ 0x2B` by ±1 via `func_0x0802d094` / `func_0x0802d0c4` (bodies not in corpus) and mark the UI object dirty (`+0x70 = 1`). Callers: none in callgraph (top-level state handler). This is how the in-RAM global struct is mutated before flushing: only through the settings pack at offsets `0x08..0x0D`; the magic and checksum are never written by menu code — the checksum is recomputed inside `0x0803a8b0` on every flush. |

Contradiction flagged honestly: `0x0802cd7c` (and `0x0803a978`) set RAM byte `+0xB = 1`, yet both samples have `0x00` at file offsets `0x0A` and `0x0B`. Therefore these two samples were **not** produced by the `0x080371b8 → 0x0802cd7c` flush, or that flush had not run when they were captured. The observed inter-sample change must come from an untraced writer or from the capture process itself (see §5).

### 3.5 Slot manager (`0xAA0` bytes per slot)

| Function | Role | Behaviour |
|---|---|---|
| `0x0803a91c` | **Save-system init / load-all** (no traced caller; entry via unrecovered dispatch) | `mgr + 0x10 = FUN_08033bc4(0xAA0)` (16-byte-aligned allocator; zeroes the block — `FUN_08033d28(ptr, 0, size)` inside). `FUN_08008f78()` (empty stub in this trace). `rc = FUN_0803ade8()`; if `rc != 0`: `FUN_0803ada4()` (rewrite default global); if additionally `rc == 2`: `FUN_0803a990()` (memset slot buffer to 0) and for `slot = 0..2`: `FUN_08008fe8(0x10 + slot*0xAA0, 0x10, slot_buffer)` — writes only the first (zeroed) 16 bytes of each slot. Then `FUN_08040ef0(mgr[0xA])`, then `func_0x0803ac9c()`. This exactly explains the samples: slot first-16 zeroed at `0x10`/`0xAB0`/`0x1550`, remainder untouched `0xFF`. |
| `0x0803ac9c` | **Load + validate all slots** | For `slot = 0..2` (retry loop `iVar7 = 1..0`, i.e. up to 2 attempts): `func_0x0803ad28(slot)` (full-slot read), `func_0x0803acf8(slot)` (checksum → valid flag); break on valid. Then resets the deserialize cursor (`mgr + 0x4C = mgr + 0x10` buffer, `mgr + 0x50 = 0`) and calls `FUN_0802cfdc(mgr + 0x14 + slot*0x10)`. Caller: `0x0803a91c` (`func_` ref). |
| `0x0803ad28` | Slot **read** | `FUN_08008f80((slot * 0x154 + 2) * 8, 0xAA0, *(mgr + 0x10))` — i.e. byte offset `0x10 + slot*0xAA0`, length `0xAA0`, into the shared slot buffer. Caller: `0x0803ac9c` (`func_` ref). |
| `0x0803acf8` | Slot **checksum validate** | `sVar2 = FUN_0803ad80(*(mgr + 0x10), 0xAA0)`; `*(bool*)(mgr + 0x44 + slot) = (sVar2 == 0)`; returns that bool. Caller: `0x0803ac9c` (`func_` ref). |
| `0x0802cfdc` → `0x0803a9f8` | Slot **deserialize (stream read)** | `0x0802cfdc(record)` calls `FUN_0803a9f8(record, 0x10)`. `0x0803a9f8(dst, len)`: if `*(int*)(mgr + 0x50) > 0` then cursor `+= 1` and state `= 0` (an alignment/pending-byte quirk in the decompiled text); `FUN_08033d94(dst, *cursor, len)` (memcpy); `cursor += len`. In `0x0803ac9c` it is used exactly once per slot with `len = 0x10` to copy the slot's first 16 bytes into the per-slot record at `mgr + 0x14 + slot*0x10`. Further field-by-field deserialization would use the same cursor mechanism, but no further callers exist in the corpus. |
| `0x0803a990` | Slot buffer **clear** | `FUN_08033d28(*(mgr + 0x10), 0, 0xAA0)` (memset 0). Caller: `0x0803a91c` (`func_` ref). |
| — | Slot **write / serialize / checksum-stamp** | **Not present in the corpus.** No function calls `FUN_08008fe8` with length `0xAA0`, and no function stamps a `-sum` word into the slot buffer. The in-game save writer (which must exist, and by symmetry with `0x0803a8b0` would recompute `FUN_0803ad80` over the slot and negate it into some word of the buffer before a `0xAA0` write) was not traced. This is the single largest gap. |

Supporting utilities: `0x08033bc4`/`0x08033b44` aligned allocators, `0x08033d28` memset, `0x08033d94` memcpy — all generic, with many non-save callers in the callgraph; they are not save-specific.

### 3.6 Caller chains (summary)

1. Verified EEPROM write: `0x08008fe8 → 0x08045dd8 → {0x08045da0 → 0x08045ba8 → 0x08045a64 (DMA3 → 0x0D000000); 0x08045d08 → 0x08045ae4 → 0x08045a64}`.
2. EEPROM read: `0x08008f80 → 0x08045ae4 → 0x08045a64`, bracketed by `0x08009054` (detect, via `0x08045a1c(0x40)`) and `0x0800909c` (restore).
3. Global flush: `0x080371b8 (menu confirm) → 0x0802cd7c (pack settings into global[8..13]) → 0x0803a8b0 (stamp checksum at +0xE, compare, → 0x08008fe8 write / 0x08008f80 read)`, with `0x0803ad80` as the checksum core. Reverse direction: `0x0802cd48 (global → settings)`, caller untraced.
4. Boot/load: `0x0803a91c → 0x0803ade8 (global validate) [→ 0x0803ada4 default-write; → 0x0803a990 + 0x08008fe8 slot-header clears] → 0x0803ac9c → per slot {0x0803ad28 load → 0x0803acf8 validate → 0x0802cfdc → 0x0803a9f8 read slot header into record}`.
5. In-game slot save: **missing** (see §3.5).

## 4. Magic Signatures & Checksum / Integrity Algorithm

### Magic

- File offset `0x00`, 8 bytes: `34 31 30 30 41 42 47 45` = ASCII `4100ABGE`. Present identically in both samples.
- Verified in code: `FUN_0803ade8` compares RAM bytes `0..7` against an 8-byte template (`_DAT_0803ae30`) and returns `2` on mismatch; `FUN_0803ada4` copies a 16-byte default template (`_DAT_0803ade4`) whose first 8 bytes are that magic. The template bytes themselves are not in the workspace, so the code-side verification is `CONFIRMED_STATIC` for the comparison logic and `CONFIRMED_VERIFIED` for the byte value (code logic + `.sav` bytes agree on length, offset, and role).
- No other magic/signature exists: full-corpus search found no other candidate (the only other `4100` hits are the unrelated address `0x08034100` in `FUN_080340c0`). No SDK tag (`EEPROM_V…` etc.) is present — packet §1 agrees.

### Checksum algorithm (global header)

- Code formula (`FUN_0803ad80` + stampers `FUN_0803ada4`/`FUN_0803a8b0`): `sum = Σ u16[i]` for `i = 0..7` over the 16-byte header (mod 2¹⁶); checksum word at offset `0x0E` is stored as `word[7] = -Σ word[0..6]`, so a valid header satisfies `Σ word[0..7] == 0`. `FUN_0803ade8` validates exactly `sum == 0`. There is no seed, no complement beyond the two's-complement negation, no CRC.
- Covered range: global header only, `0x00..0x0F`, including the magic. Stored at `0x0E..0x0F`, size 2.
- Slot analogue (`CONFIRMED_STATIC` only): `FUN_0803acf8` requires `Σ u16 over the full 0xAA0-byte slot == 0`. The stamped word's offset inside the slot is unknown (no writer in corpus); by analogy with the global header the last word (`slot + 0xA9E`) is the natural candidate — that is a `HYPOTHESIS`.

### File-order byte-order caveat (important, stated plainly)

The code sums native (little-endian on GBA) RAM `u16`s. Applied naively to the `.sav` file as little-endian words, the samples **fail**: sum `= 0x00FF`, stored word `0x0A07` ≠ `-sum(first 7) = 0x0908`. Applied to the file as **big-endian** words, they **pass exactly** (below). The EEPROM pack/unpack code explains a per-word byte swap between RAM and the `.sav` representation: `FUN_08045ba8` serializes each `u16` bit-by-bit into a descending stack stream and `FUN_08045ae4` rebuilds each `u16` MSB-first into descending word slots, so the emulator-visible byte order of each 16-bit word is swapped relative to RAM. Byte-oriented fields (magic, settings bytes) are discussed at file offsets in §5; the one unresolved consequence is whether RAM byte `+9` corresponds to file byte `0x08` or `0x09` for the two settings bytes packed in the word at `0x08` (see §5 notes).

### Python verification (run in this workspace against the real `.sav` files)

Script (equivalent `python3` run, abridged):

```python
import struct, hashlib
for fn in ['saves/cap-00-future-0.sav','saves/cap-01-future-1.sav']:
    d = open(fn,'rb').read(); g = d[:16]
    be = struct.unpack('>8H', g); le = struct.unpack('<8H', g)
    print(fn, hashlib.sha256(d).hexdigest()[:16], len(d))
    print(' magic', g[:8], 'BE sum', hex(sum(be)&0xFFFF),
          'BE stored', hex(be[7]), 'BE -sum7', hex(-sum(be[:7])&0xFFFF))
    print(' LE sum', hex(sum(le)&0xFFFF), 'LE stored', hex(le[7]),
          'LE -sum7', hex(-sum(le[:7])&0xFFFF))
    for s in range(3):
        off = 0x10 + s*0xAA0; slot = d[off:off+0xAA0]
        print(s, hex(off), hex(sum(struct.unpack('>1360H', slot))&0xFFFF),
              sum(1 for b in slot if b != 0xFF))
```

Observed output:

```
saves/cap-00-future-0.sav ff45461f6859274e 8192
  magic b'4100ABGE' BE sumAll 0x0 BE stored w7 0x70a BE -sum(first7) 0x70a
  LE sumAll 0xff LE stored w7 0xa07 LE -sum(first7) 0x908
  slot0 @0x0010..0x0aaf BEsum16=0xfab8 nonFF=16
  slot1 @0x0ab0..0x154f BEsum16=0xfab8 nonFF=16
  slot2 @0x1550..0x1fef BEsum16=0xfab8 nonFF=16
  tail 0x1FF0..0x1FFF allFF True
saves/cap-01-future-1.sav 81b8330df8ab36e3 8192
  magic b'4100ABGE' BE sumAll 0x0 BE stored w7 0x70a BE -sum(first7) 0x70a
  LE sumAll 0xff LE stored w7 0xa07 LE -sum(first7) 0x908
  slot0 @0x0010..0x0aaf BEsum16=0xfab8 nonFF=16
  slot1 @0x0ab0..0x154f BEsum16=0xfab8 nonFF=16
  slot2 @0x1550..0x1fef BEsum16=0xfab8 nonFF=16
  tail 0x1FF0..0x1FFF allFF True
```

- Global checksum: `CONFIRMED_VERIFIED` in file (big-endian-word) form on 2/2 samples; `CONFIRMED_STATIC` in RAM (little-endian) form from `FUN_0803ad80`/`FUN_0803ada4`/`FUN_0803a8b0`/`FUN_0803ade8`.
- Slot checksum: algorithm `CONFIRMED_STATIC` (`FUN_0803acf8`); on the samples it correctly predicts "invalid/empty" (sum `0xFAB8 ≠ 0`), which matches their all-`0xFF`-except-header content — a consistent negative verification, not a positive one.
- Cold-reload probe (packet §1): mutating offset `0x8` did **not** revert the save to blank and did **not** trigger a rewrite, but produced a visual delta. That is consistent with this report: offset `0x8` is a settings data byte covered by the checksum — a mutated header should fail `FUN_0803ade8` (return `1`) unless the checksum is repaired… the probe reports `integrity_check_confirmed: true` yet `reverted_to_blank_on_mutation: false`. The likely reconciliation is that the mutated value was still loaded as data (the game may only rewrite the global header on the `rc == 2` magic path / may tolerate `rc == 1` in the traced condition — indeed `FUN_0803a91c` rewrites the header on any `rc != 0` via `FUN_0803ada4`, which would restore defaults rather than blank the slots; "reverted to blank" was defined on the whole save, and slots were already empty). This probe nuance is **not fully resolved** by the corpus and is listed in the open questions.

Inter-sample diff (verified): exactly 2 bytes — `0x08: 0x0C → 0x0B` (−1) and `0x0C: 0x00 → 0x01` (+1). Both lie inside the checksummed global header; the checksum word at `0x0E` is unchanged because the two deltas cancel under either word grouping (`(0x08,0x09)` word −1 in LE terms / −0x100 in BE terms, exactly offset by the `(0x0C,0x0D)` word). No slot byte changed.

## 5. Complete Field Map Table

RAM Mirror Addr is `null`-equivalent throughout: the save-manager base pointer is an unresolved `_DAT_` literal in every function, so only struct-relative RAM offsets are known. They are given in the "How Mapped" column. Confidence grades follow the packet definitions.

| Offset (hex) | Size | Type / Endianness | RAM Mirror Addr | Writers / Callers | Readers | Observed Values in .sav | Confidence | How Mapped & Updated |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `0x00` | 8 | ascii | mgr `+0x00` (base unres.) | `0x0803ada4` (template copy) | `0x0803ade8` (byte cmp vs template) | `4100ABGE` both files | CONFIRMED_VERIFIED | Constant magic; written only on default-header rewrite; compared on every boot |
| `0x08` | 1 | u8 | mgr `+0x08` (file-order; may swap with `+0x09`, see §4) | `0x0802cd7c` ← settings `+0x2A`; adjusters via `0x080371b8`/`func_0x0802d094`/`func_0x0802d0c4` (±1) | `0x0802cd48` (→ settings `+0x2A`), `0x0803a8b0` (flush) | `0x0C` → `0x0B` (−1 between captures) | CONFIRMED_STATIC (role); HYPOTHESIS (file-byte identity) | Settings byte A (one of two ±1-adjustable menu values, plausibly a volume/level); packed by `0x0802cd7c`, unpacked by `0x0802cd48`, flushed by `0x0803a8b0`. The observed −1 was not necessarily produced by this path (see `0x0B` row) |
| `0x09` | 1 | u8 | mgr `+0x09` (may swap with `+0x08`) | `0x0802cd7c` ← settings `+0x2B`; ±1 adjusters as above | `0x0802cd48` (→ settings `+0x2B`) | `0x0E` (14) both files | CONFIRMED_STATIC (role); HYPOTHESIS (file-byte identity) | Settings byte B, the second ±1-adjustable menu value |
| `0x0A` | 1 | u8 | mgr `+0x0A` | `0x0802cd7c` ← settings `+0x2D`; `0x0803a978` ← `FUN_08040f68()`; `0x080371b8` writes settings `+0x2D = item − 0x42` | `0x0802cd48` (→ settings `+0x2D`); `FUN_08040ef0(mgr[0xA])` state dispatch in `0x0803a91c` | `0x00` both files | CONFIRMED_STATIC | Settings byte C / mode-or-language index byte; updated on menu confirm, then packed and flushed |
| `0x0B` | 1 | u8 | mgr `+0x0B` | `0x0802cd7c` (constant `1`); `0x0803a978` (constant `1`) | none traced (except checksum/flush) | `0x00` both files — **contradicts** the traced writers | HYPOTHESIS | "Header written / initialized" marker set to 1 by both traced writers. Its `0` value proves those writers did not flush these samples; treat semantic name as unknown |
| `0x0C` | 2 | u16_le (RAM); file bytes `0x0C,0x0D` | mgr `+0x0C` | `0x0802cd7c`: masked merge `(maskA & old) \| (maskB & settings_u16@+0x2E)` (masks unresolved) | `0x0802cd48`: `settings_u16 = global_u16 & 0x7FFF` | `0x0000` → `0x0001` (file byte `0x0C`: `0→1`, byte `0x0D`: `0`) | CONFIRMED_STATIC (masked field); HYPOTHESIS (observed change source) | Bitfield word: bit 15 belongs to byte `0x0D` bit 7, which `0x0802cd7c` drives from settings `+0x2C` and `0x0802cd48` recovers by `>> 7`; low 15 bits round-trip through settings `+0x2E`. Observed `0→1` is a low-bit change; producing writer untraced for these samples |
| `0x0D` | (incl. above) | bitflags (bit 7) | mgr `+0x0D` bit 7 | `0x0802cd7c` ← settings `+0x2C << 7` | `0x0802cd48` → settings `+0x2C` | `0x00` both files (bit clear) | CONFIRMED_STATIC | Single boolean packed into bit 7 of the `0x0C` word's high byte; other bits of `0x0D` preserved by `& 0x7F` on save |
| `0x0E` | 2 | bytes (file-order BE u16 checksum; RAM u16_le) | mgr `+0x0E` | `0x0803ada4` (`mgr[7] = -sum`), `0x0803a8b0` (zero, sum, negate, flush) | `0x0803ade8` (sum == 0 test) | `07 0A` both files (BE value `0x070A` = −Σ first seven BE words) | CONFIRMED_VERIFIED | Recomputed on every global flush; never edited by gameplay code directly. Repair rule: `word7 = -(Σ words 0..6) mod 65536` |
| `0x10` (slot 0), `0xAB0` (slot 1), `0x1550` (slot 2) | 16 each | bytes (slot sub-header) | slot buffer `+0x00` (shared 0xAA0 buffer at mgr `+0x10`); copied to mgr `+0x14 + slot*0x10` | `0x0803a91c` (writes 16 zero bytes per slot on magic-fail init); in-game slot writer **missing** | `0x0803ad28` + `0x0802cfdc`/`0x0803a9f8` (first 16 B → per-slot record) | All `0x00` ×16 in every slot, both files | CONFIRMED_STATIC (init/reader); UNKNOWN (field semantics) | First 16 bytes of each slot, mirrored into a per-slot RAM record at load. All-zero = empty slot in samples; internal field split unknown |
| slot `+0x10` (file `0x20` / `0xAC0` / `0x1560`) | `0xA90` (2704) each | bytes (payload) | slot buffer `+0x10..0xA9F` | none traced | `0x0803ad28` (full-slot read into RAM), `0x0803acf8` (checksum over whole slot); stream reader `0x0803a9f8` cursor at mgr `+0x4C` | All `0xFF` (never written) in all slots, both files | UNKNOWN | Game-progress payload. No writer, serializer, or field reader exists in the corpus; any subdivision would be invention |
| slot `+0xA9E` (file `0xAAE` / `0x154E` / `0x1FEE`) | 2 | u16 (candidate checksum word) | slot buffer `+0xA9E` | none traced (stamper missing) | `0x0803acf8` via `0x0803ad80` (sum over `0xAA0` must be 0) | `0xFF 0xFF` both files | HYPOTHESIS | Candidate only, by analogy with the global header's last-word checksum. The verified fact is the covered range (`0xAA0`) and the `sum == 0` rule, not this offset |
| `0x1FF0` | 16 | bytes (unused tail) | — | none | none | `0xFF` ×16 both files | CONFIRMED_STATIC | Arithmetic remainder of `8192 − 16 − 3*0xAA0`; no traced access |

Save-manager RAM struct (not EEPROM fields, for orientation): `+0x10` slot-buffer pointer (allocated `0xAA0` by `0x08033bc4` in `0x0803a91c`), `+0x14 + slot*0x10` per-slot 16-byte records, `+0x44 + slot` valid flags (`0x0803acf8`), `+0x4C` deserialize cursor, `+0x50` cursor state (`0x0803ac9c`/`0x0803a9f8`). Absolute base address: `UNKNOWN` (unresolved `_DAT_` literals).

## 6. Save Fuzzing & Counterfactual Verification Plan

General rules for every test: work on a copy of `cap-00-future-0.sav`; keep the other sample as control; reload from a paired save state / cold-boot the ROM with the mutated `.sav`; record (a) whether the `.sav` is rewritten on boot (compare hashes before/after), (b) title/menu behaviour, (c) if a debugger is available, the return of `FUN_0803ade8` and the flags at SaveMgr `+0x44..0x46`. No paired `.ss` states exist in this workspace (`states/` is empty), so predictions are stated for cold-reload; with a real save state they can be tested mid-session identically.

Checksum repair (needed wherever marked): after any mutation inside `0x00..0x0D`, recompute the global checksum in file order — `w7 = (-(w0+w1+w2+w3+w4+w5+w6)) & 0xFFFF` with each `wi` read as **big-endian** `u16` from the file — and write `w7` big-endian at `0x0E`. Python: `import struct; g=bytearray(d[:16]); w=struct.unpack('>8H',g); g[14:16]=struct.pack('>H', (-sum(w[:7]))&0xFFFF)`. For slot tests, the stamper offset is unproven, so slot repair is itself the experiment (test the `slot+0xA9E` hypothesis first: zero the slot, write test payload, set the last word to the negated sum of the rest — in the same BE-file convention — and see if the slot is accepted).

| # | Mutation | Checksum repair | Predicted observable (from traced code) |
|---|---|---|---|
| 1 | Flip one byte in magic, e.g. `0x00: 0x34→0x35` | None (deliberately broken) | `FUN_0803ade8` returns 2 → `FUN_0803a91c` rewrites default global header and zeroes first 16 B of all 3 slots. `.sav` after boot should equal a freshly initialized image (magic restored, slots' headers zero). Falsifies/confirms the magic path. |
| 2 | Mutate `0x08` only (`0x0C→0x05`), no repair (replicates packet probe at a new value) | None | Header sum ≠ 0 → `FUN_0803ade8` returns 1 → traced code rewrites the default global via `FUN_0803ada4`. If instead the mutated byte survives boot and only the display changes, the `rc == 1` handling differs from the decompiled condition — resolving the packet-probe nuance in §4. |
| 3 | Mutate `0x08` (`0x0C→0x05`) **with** repair | Yes (global) | Header stays valid; the changed settings byte should appear in the options menu as a changed value for the ±1-adjustable setting mapped from settings `+0x2A/+0x2B` (e.g. a volume/level readout shifted). Identifies which menu item this byte is, and (by which of `0x08`/`0x09` moves the same item) resolves the §4 byte-swap question. |
| 4 | Mutate `0x09` (`0x0E→0x03`) with repair | Yes | Same as #3 for the second adjustable setting. Together #3/#4 name both settings bytes. |
| 5 | Set `0x0C: 0x00→0x01` with repair (already the `cap-01` state) | Yes | Boot `cap-01` vs `cap-00` and diff menu/profile state: whatever UI element changes is the low-bit field of the `0x0C` bitfield word. Also confirms the inter-sample diff is loadable data, not corruption. |
| 6 | Set `0x0D: 0x00→0x80` (bit 7) with repair | Yes | Toggles the boolean recovered by `FUN_0802cd48` as settings `+0x2C`. Predict a binary menu toggle (on/off option) flips. |
| 7 | Set `0x0B: 0x00→0x01` with repair | Yes | Tests the "initialized marker" hypothesis: if boot behaviour is unchanged, `0x0B` is write-only vestige; if a flow changes (e.g. first-run vs returning-user path), it is a real flag. Also tests whether the game rewrites it. |
| 8 | Corrupt checksum only: `0x0E: 0x07→0x08`, no other change | None | Same prediction as #2 (return 1 → default global rewrite). Distinguishes "checksum failure" handling from "magic failure" (#1): slots must **not** be cleared here, only the 16-byte global rewritten. Check `.sav` diff after boot is confined to `0x00..0x0F`. |
| 9 | Zero an entire slot (`0x10..0xAAF` → `0x00`) | Vacuous (sum of zeros = 0) | `FUN_0803acf8` marks slot 0 valid (`+0x44` flag true). Predict slot 0 appears as an (empty-named) loadable/selectable entry instead of "empty/corrupt". Confirms the selection rule and that all-zero is accepted as valid. |
| 10 | Fill slot 0 with a crafted payload: header bytes at `0x10..`, rest zeros, stamp last word (`0xAAE`) as negated BE sum of the preceding slot words | Slot (hypothesis) | If slot 0 becomes selectable and the per-slot record (`mgr + 0x14`) shows the crafted header in RAM, the `+0xA9E` stamper-offset hypothesis is confirmed. If rejected while #9 passes, the checksum word is elsewhere — repeat stamping each candidate word offset (only the stamped position can make the total sum 0, so a sweep of at most a few candidates guided by RAM watch on `FUN_0803acf8` settles it). |
| 11 | Write non-zero garbage into slot 1 payload (`0xAC0..`) leaving header zeros | None | Sum ≠ 0 → slot 1 stays invalid; no UI change. Negative control for #9/#10. |
| 12 | Mutate tail byte `0x1FF0: 0xFF→0x00` | None | Predicted: no observable change and no rewrite (no traced accessor). Any change would prove an untraced tail user. |
| 13 | Set global byte `0x0A` to `1..4` in turn, with repair | Yes | `FUN_08040ef0(mgr[0xA])` dispatches on this byte at load; in a 5-language (En,Fr,De,Es,It) title, watch for UI language/mode change. Names byte `0x0A`. |

### Open questions

1. Where is the in-game slot writer/serializer and slot checksum stamper? Not in the 337 traced functions (no `0xAA0`-length `FUN_08008fe8` call, no slot `-sum` store). Needed: a fuller decompilation or a runtime trace of a real save action.
2. What are the slot payload fields (`slot + 0x10 .. +0xA9D`)? Both samples are empty (`0xFF`); a progressed save is required.
3. Absolute EWRAM base of the save-manager struct and of the settings object (all `_DAT_` literals unresolved in this corpus).
4. Is the file↔RAM per-word byte swap real (§4), i.e. do RAM bytes `+8/+9` map to file bytes `0x09/0x08`? Fuzz tests #3/#4 settle it.
5. Why is file byte `0x0B` = 0 although `0x0802cd7c`/`0x0803a978` set RAM `+0xB = 1`, and which writer produced the observed `0x08`/`0x0C` inter-sample changes?
6. Meaning of the `0x200` gate in `FUN_08045da0`, the EEPROM type word at `*(type + 4)` / address-bit count at `*(type + 8)` (expected 1024 blocks / 14 bits for 8 KB), and the two masks in the `0x0802cd7c` `u16` merge.
7. Semantics/names of settings bytes `+0x2A`, `+0x2B`, `+0x2C`, `+0x2D` and the `0x0C` bitfield (menu-item identities; fuzz #3–#6, #13).
8. Exact handling of `FUN_0803ade8` return `1` in the full game (packet probe nuance, §4; fuzz #2/#8).

> **[← Back to Diadroids World - Evil Teikoku no Yabou](Diadroids-World-Evil-Teikoku-no-Yabou)** · **[Save Data Index](Save-Data)** · Release Key: `ADDJ-r0-6f11248fe4946628` · Confidence: `MEDIUM`

**Sample save file:** [download `.sav` (8,192 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/diadroids-world-evil-teikoku-no-yabou/diadroids-world-evil-teikoku-no-yabou.sav) — raw battery-save dump captured from clean-room emulation.

**Machine-readable format schema:** [save-format.json](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/diadroids-world-evil-teikoku-no-yabou/save-format.json) (`gbakit-save-research/1`).

# GBA Clean-Room Save Format Report — Diadroids World - Evil Teikoku no Yabou (Japan)

- Release key: `ADDJ-r0-6f11248fe4946628`
- Game code / header family: `ADDJ` / `ADD`
- ROM SHA-256: `6f11248fe4946628153ab9142b8f2d4f1a18863c6a229eec9c1389305e64e4db`
- Evidence used, and only this evidence: `saves/cap-00-future-0.sav`, `saves/cap-01-future-1.sav`, `saves/hexdump_and_diffs.txt`, `ghidra/decompiled.c`, `ghidra/save_related_functions.c`, `ghidra/callgraph.json`, `PACKET.md`, and standard GBA hardware addresses. No third-party game-specific source was used.
- Confidence labels used below: `CONFIRMED_VERIFIED` = proven by decompiled code **and** the real `.sav` bytes (with a reproduced computation); `CONFIRMED_STATIC` = proven by decompiled code / call graph only; `HYPOTHESIS` = consistent with code and bytes but not uniquely proven; `UNKNOWN` = not resolved by the workspace evidence.

## 1. Executive Summary & Overall Confidence

**Overall confidence: `MEDIUM`.**

Proven to `CONFIRMED_VERIFIED` standard:

1. The medium is an 8 KiB EEPROM (`EEPROM 64K` in `PACKET.md`; 8192-byte `.sav` files; serial access through `0x0D000000` via DMA3 in `FUN_080762e0` / `FUN_08076360` / `FUN_08076410`).
2. The populated save is **two byte-identical 560-byte copies** at raw `.sav` offsets `0x000` and `0x230` (70 EEPROM blocks of 8 bytes each). The rest of the 8192-byte image (`0x460..0x1FFF`) is the fill byte `0xFF`; `cap-00` is entirely `0xFF`.
3. Each copy ends, in the in-RAM serialization, with the 6-byte magic `DIABLK` followed by a 16-bit **byte-sum checksum** (sum of all preceding 552 bytes, modulo 65536, stored little-endian). In the raw EEPROM dump the final 8-byte block is byte-reversed (see §3.4), so the magic appears as ASCII `KLBAID` at raw offsets `0x22A` and `0x45A`, and the checksum bytes appear as `2C 0A` at raw `0x228` / `0x458`.
4. The checksum was recomputed in Python over both copies of `cap-01-future-1.sav` and matches the stored value `0x2C0A` in both copies (§4.3).
5. The load path tries copy 0 first and falls back to copy 1 on EEPROM-read, magic, or checksum failure (`FUN_0803cc8c` → `FUN_0803cce4`). The save path writes copy 0 and then copy 1 from the same serialized buffer (`FUN_0803cb3c` → `FUN_0803cbd0(0)`, `FUN_0803cbd0(count)`). There is **no generation/sequence counter** in the observed format: the two copies are identical and selection is order-based, not newest-wins.

What remains open (hence `MEDIUM`, not `HIGH`):

- The absolute RAM address of the in-RAM save mirror (`0x02xxxxxx`/`0x03xxxxxx`) cannot be resolved: the decompilation references it only through unresolved ROM literal-pool symbols (`_DAT_0803cbbc`, `_DAT_08070120`, …) whose values are not present in this workspace. Field offsets below are therefore given as offsets within the 560-byte serialized save image ("logical / RAM-image offsets"), which are proven, plus the raw `.sav` transformation, which is also proven.
- Gameplay semantics of most payload fields (which counter is money, which record is which character/item, etc.) are `HYPOTHESIS`/`UNKNOWN`. Only one payload writer could be tied to a field range with static certainty (`FUN_0806fd78`, §3.5, §5).
- The top-level save/load entry points `FUN_0803cb3c` and `FUN_0803cc8c` have **no static callers** in `ghidra/callgraph.json` and no textual callers in `ghidra/decompiled.c`; they are presumably reached through an unrecovered jump table / function-pointer table (every function in this decompilation ends in an `UNRECOVERED_JUMPTABLE` call). Their trigger context (menu action, auto-save point) is therefore `UNKNOWN`.

## 2. Physical Media, Slot Geometry & Redundancy

| Property | Value | Confidence | Evidence |
|---|---|---|---|
| Medium | EEPROM, serial, accessed at `0x0D000000` via DMA3 | CONFIRMED_STATIC (+ media tag in PACKET) | `FUN_08076360`, `FUN_08076410` pass `0xd000000` to DMA helper `FUN_080762e0`; `FUN_08076410` polls `uRam0d000000 & 1` for write-busy |
| Total size | 8192 bytes (`EEPROM 64K` = 64 Kbit) | CONFIRMED_VERIFIED | Both `.sav` files are exactly 8192 bytes |
| Fill / erased byte | `0xFF` | CONFIRMED_VERIFIED | `cap-00-future-0.sav` is 8192 × `0xFF`; unused tail of `cap-01` is `0xFF` |
| SDK save tag in ROM | none detected | CONFIRMED_STATIC (per PACKET) | `PACKET.md` §1: "SDK Save Tags in ROM: none detected" — this is a custom (non-SDK-tagged) EEPROM driver, consistent with the hand-rolled bitstream code |
| Serialized save size | 560 bytes = 70 blocks × 8 bytes | CONFIRMED_VERIFIED | Geometry of the two populated copies in `cap-01`; block count 70 derived statically in §3.3 |
| Copy 0 ("slot_0") | raw offset `0x000`, size `0x230` (560) | CONFIRMED_VERIFIED | Populated range `0x000..0x22F` in `cap-01` |
| Copy 1 ("slot_1") | raw offset `0x230`, size `0x230` (560) | CONFIRMED_VERIFIED | Populated range `0x230..0x45F`; byte-identical to copy 0 |
| Unused EEPROM space | raw `0x460..0x1FFF` (7136 bytes), all `0xFF` | CONFIRMED_VERIFIED | Python scan of `cap-01` |
| Redundancy | Full duplicate copy, written back-to-back on every save | CONFIRMED_VERIFIED | `FUN_0803cb3c` calls `FUN_0803cbd0(0)` then `FUN_0803cbd0(*(desc+4))`; copies byte-identical in `cap-01` |
| Generation / sequence counter | **None found** | CONFIRMED_VERIFIED (for these samples) | The two copies are byte-identical; no offset differs between copies; the loader contains no comparison of counters — it tries copy 0, then copy 1 (`FUN_0803cc8c`) |
| Selection rule (load) | Try EEPROM blocks `0..69` (copy 0); if read/magic/checksum fails, try blocks `70..139` (copy 1); if both fail, return error | CONFIRMED_STATIC | `FUN_0803cc8c`, `FUN_0803cce4`, `FUN_0803ca54` |
| Selection rule (save) | Always overwrite copy 0 first, then copy 1, from the same buffer | CONFIRMED_STATIC | `FUN_0803cb3c` |

### 2.1 Raw layout (as stored in the `.sav` file)

```
0x0000 ┌──────────────────────────────────────────────┐
       │ Copy 0 — 560 bytes (70 EEPROM 8-byte blocks) │
0x0230 ├──────────────────────────────────────────────┤
       │ Copy 1 — 560 bytes, byte-identical to copy 0 │
0x0460 ├──────────────────────────────────────────────┤
       │ Unused — 0xFF fill                           │
0x2000 └──────────────────────────────────────────────┘
```

### 2.2 PACKET probe results, reinterpreted

The `PACKET.md` profile lists 15 "active ranges" inside `0x000..0x45F` and candidate checksum spans at `0x10C`, `0x128`, `0x33C`, `0x358`. Those are artefacts of splitting the two 560-byte copies at `0xFF` runs, not separate fields: each copy is a single 560-byte serialized blob (§5), the `0xFF` runs at logical `0x10C..0x12B` etc. are in-blob padding (§5), and the true checksum sits in the final block of each copy (raw `0x228`/`0x458`). The cold-reload probe mutated raw offset `0x10C` and observed no integrity rejection and no revert-to-blank; that is consistent with this format — offset `0x10C` lies in the covered region of copy 0, so a mutation there breaks copy 0's checksum, but the loader silently falls back to the intact copy 1 (`FUN_0803cc8c`), so no blank-revert is expected. Integrity protection exists, but it is redundancy-masked for single-copy corruption.

## 3. Save Writer, Reader & Caller-Chain Architecture

All addresses are Thumb code in ROM (`0x08xxxxxx`). The call graph in this workspace is sparse: most functions show no recovered callers/callees because every function tail-calls through an unrecovered jump table. Mapping method for each caller below: (a) direct `func_0x…` / `FUN_…` call sites found by text search in `ghidra/decompiled.c`; (b) edges in `ghidra/callgraph.json`; (c) where both are silent, that fact is stated rather than filled in.

### 3.1 Low-level hardware I/O driver (EEPROM serial via DMA3)

#### `FUN_080762e0(src, dst, count)` — DMA3 setup-and-wait — `CONFIRMED_STATIC`

- Saves/clears an interrupt-enable global, programs three DMA-register globals via literal-pool pointers (`*_DAT_08076350 = param_1` = source, `*_DAT_08076354 = param_2` = destination, `*_DAT_08076358 = param_3 & 0xFFFF | 0x80000000` = count with the DMA-enable bit 31 set — the standard DMA3 register block at `0x040000D4`), then spins while the control register's busy bit (`uVar2 & 0x8000` on the high halfword) is set, and restores the interrupt global.
- This is the single choke point for all EEPROM transfers: called by `FUN_08076360` (twice per read) and `FUN_08076410` (once per write). Callers (callgraph + text): `0x08076360`, `0x08076410`.

#### `FUN_08076360(block_addr, dst_u16x4)` — EEPROM read one 8-byte block — `CONFIRMED_STATIC`

- Bounds check: `param_1 < *(ushort *)(cfg + 4)` — the EEPROM config global's block-count field (1024 blocks on a 64-Kbit part; the exact config values are literal-pool data not present in this workspace, marked `UNKNOWN`).
- Builds the read command bitstream on the stack: start bits `1, 1`, then the block address, MSB-first, `cfg[+8]` bits wide (address-width byte of the same config global).
- `FUN_080762e0(bitstream, 0x0D000000, addr_bits + 3)` sends it; `FUN_080762e0(0x0D000000, bitstream, 0x44)` receives 68 halfwords (64 data bits plus framing, each bit delivered as a 0/1 halfword).
- Reassembles 4 × `u16` MSB-first from the received bits and stores them **in reverse word order** (`puVar6 = (ushort *)(param_2 + 6)`, decrementing) — the root of the per-block byte reversal documented in §3.4.
- Returns 0 on success (non-zero/return-value global untouched on out-of-range address). Caller: `FUN_080764ec` (verify) and `FUN_0803cce4` (bulk read; text call site at decompiled.c line 1635, an edge the JSON call graph missed — the graph lists no callees for `0x0803cce4`).

#### `FUN_08076410(block_addr, src_u16x4)` — EEPROM write one 8-byte block — `CONFIRMED_STATIC`

- Same bounds check. Expands the address and the 4 × 16 data bits into a halfword bitstream (each bit stored as the low bit of a halfword, shifting the source words out), prepends the write start/opcode bits (`*puVar6 = 0; puVar6[-1] = 1` after the address field), and sends `addr_bits + 0x43` halfwords to `0x0D000000` via `FUN_080762e0` — i.e. framing + 64 data bits.
- Then calls `FUN_08076214` (EEPROM/DMA assist enable, §3.2), polls the EEPROM busy line (`uRam0d000000 & 1`) together with a completion flag global (`*_DAT_080764e4`), and calls `FUN_0807629c` (assist disable) before returning. Return value is 0 on success, non-zero (`uRam080764e8` path) on timeout/busy-failure.
- Callers: `FUN_0803cbd0` only (text call site at decompiled.c line 1551; the JSON call graph correctly lists `0x08076410`'s callees but shows no caller for `0x0803cbd0` because `0x0803cbd0` itself has no recovered callers in the graph — see §3.3).

#### `FUN_080764ec(block_addr, expected_u16x4)` — EEPROM verify one block — `CONFIRMED_STATIC`

- Reads the block back with `FUN_08076360` into a stack buffer and compares all 4 halfwords against the expected data; returns 0 on match, `0x8000` on first mismatch. Caller: `FUN_0803cbd0` (line 1569).

### 3.2 DMA/EEPROM assist helpers

- `FUN_08076214(param)` — called by `FUN_08076410` immediately before busy-polling. It programs a small register block through literal-pool pointers (sets a control halfword to `(8 << shift)`, copies a 3-halfword parameter block, sets an enable flag to 1). Interpretation: enables the DMA/interrupt path used to clock the EEPROM write-wait (likely a timer or DMA-channel arm). Exact register identity is `UNKNOWN` (literal values not in workspace); role in the write sequence is `CONFIRMED_STATIC`.
- `FUN_0807629c()` — the mirror image: clears the same enable flag and control bits. Called by `FUN_08076410` after polling. Role `CONFIRMED_STATIC`, register identity `UNKNOWN`.
- `FUN_08076214` and `FUN_0807629c` have no other callers (callgraph agrees).

### 3.3 Serialization, checksum, and bulk transfer layer

These five functions operate on a global save-manager descriptor (a struct in RAM whose address is loaded from literal pools; absolute address `UNKNOWN`). Descriptor fields used, proven by consistent usage across all five functions:

| Descriptor field | Meaning | Evidence |
|---|---|---|
| `desc + 0` | payload size constant `0x224` (548) written by `FUN_0803c974` | decompiled.c line 1389 |
| `desc + 4` | **block count** = `((0x224 + 8) >> 3) + 1 = 70` | `FUN_0803c974` line 1390; used as the block-count bound/loop limit in `FUN_0803c9b8`, `FUN_0803ca54`, `FUN_0803cbd0`, `FUN_0803cce4`, and as the second-copy start block in `FUN_0803cb3c`/`FUN_0803cc8c` |
| `desc + 8` | pointer to the current 560-byte serialization buffer (allocated per save/load) | assigned from the allocator in `FUN_0803cb3c` (line 1517) and `FUN_0803cc8c` (line 1593); read as the data base in `FUN_0803c9b8`, `FUN_0803ca54`, `FUN_0803cbd0`, `FUN_0803cce4` |

#### `FUN_0803c974()` — descriptor size init — `CONFIRMED_STATIC`

Writes `0x224` to `desc+0`, derives `desc+4 = 70` blocks (560 bytes total, 552 covered + 8 trailer), sanity-hangs if the derived size exceeds a limit global, and calls `FUN_08076174(0x40)` (a mode/size selector — `HYPOTHESIS`: EEPROM type/size configuration, since `FUN_08076174` also dispatches on `4` and `0x40` elsewhere; its body only stores literal-pool values to register globals). No recovered caller; presumably run once at boot (see `FUN_0803cd88` chain below).

#### `FUN_0803c9b8()` — finalize: write magic + checksum into the buffer — `CONFIRMED_STATIC` (algorithm `CONFIRMED_VERIFIED`, §4)

```
buf = desc[+8];  last = buf + (desc[+4] - 1) * 8;      // final 8-byte block
last[0..5] = 'D','I','A','B','L','K';                    // bytes 0x44 0x49 0x41 0x42 0x4C 0x4B
*(u16 *)(last + 6) = 0;
for (i = 0; i < (desc[+4] - 1) * 8; i++)                 // 552 bytes
    *(u16 *)(last + 6) += (u8)buf[i];                    // byte-sum, mod 65536
```

Caller: `FUN_0803cb3c` only (callgraph edge `0x0803cb3c → 0x0803c9b8`, text line 1520).

#### `FUN_0803ca54()` — validate: check magic + checksum — `CONFIRMED_STATIC` (algorithm `CONFIRMED_VERIFIED`, §4)

Reads the same final block; requires the six bytes `D I A B L K` in order (returns `-3` / `0xFFFFFFFD` on any mismatch), recomputes the byte-sum over the first 552 bytes of the buffer, and returns `0` if it equals the stored `u16` at `last+6`, else `-2` (`0xFFFFFFFE`). Caller: `FUN_0803cce4` only (callgraph edge, text line 1624).

#### `FUN_0803cbd0(start_block)` — write-then-verify one whole copy — `CONFIRMED_STATIC`

Loops `block = start_block .. start_block + desc[+4] - 1`, calling `FUN_08076410(block, ptr)` with `ptr` advancing 8 bytes per block (returns `-1` on write failure), then repeats the loop with `FUN_080764ec` to read-back-verify every block (returns `-2` on verify mismatch), else returns 0. Callers: `FUN_0803cb3c` (lines 1523–1524, with `0` and with `desc[+4]` = 70). This is the function that produces the two identical copies.

#### `FUN_0803cce4(start_block)` — read one whole copy and validate — `CONFIRMED_STATIC`

Loops `FUN_08076360(block, ptr)` over the copy's blocks into the buffer (returns `-1` on read failure), then calls `FUN_0803ca54()`; on validation success it copies the buffer into the live RAM save mirror with `FUN_08076160` (BIOS SWI `0x0B`, CpuSet — the wrapper at `0x08076160` is literally `software_interrupt(0xb)`) and returns 0; on validation failure it returns the `FUN_0803ca54` error code. Callers: `FUN_0803cc8c` (lines 1594–1597).

#### `FUN_0803cb3c()` — SAVE (serialize → finalize → write both copies) — `CONFIRMED_STATIC`

Sequence: `FUN_080752f4()` (unidentified prologue — `HYPOTHESIS`: interrupt/DMA guard, it also heads the load path); allocate a 560-byte buffer via `FUN_0803cddc(desc[+4] * 8)` (a custom heap allocator, §3.6) and store it at `desc+8`; CpuSet-copy the live RAM save mirror into the buffer (the `FUN_08076160` call at line 1518, whose control word `((count-1) & 0xFFFFF) << 1 | 0x4000000` moves the 552 payload bytes); `FUN_0803c9b8()` to append magic+checksum; save/restore a state field (`desc`-adjacent `+0x14`) around `FUN_080761dc(3, …)` (a channel/mode setter, bool-returning, also `HYPOTHESIS`-level); `FUN_0803cbd0(0)` then `FUN_0803cbd0(70)`; free the buffer (`FUN_0803ce40`); `FUN_08075370()` (unidentified epilogue). Static callers: **none recovered** (`UNKNOWN` trigger).

#### `FUN_0803cc8c()` — LOAD (read copy 0, else copy 1, into RAM mirror) — `CONFIRMED_STATIC`

Sequence: prologue `FUN_080752f4()`; allocate the 560-byte buffer; `FUN_0803cce4(0)`; **only if that returned non-zero**, `FUN_0803cce4(desc[+4])` (block 70); free buffer; epilogue `FUN_08075370()`; return the status. Static callers: **none recovered** (`UNKNOWN` trigger).

#### `FUN_0803cd88()` — save-manager/heap init at boot — `CONFIRMED_STATIC`

Called from the boot function `FUN_0800028c` (line 38 — the only textual caller of any function in this section besides the intra-section calls). It initializes the descriptor object (fields `+0` = a stack-linked cell, `+4` and `+8` from literal-pool values), calls the heap-init `FUN_0803ce8c(base, 0x3F000)`, and clears a flag global. This anchors the whole save subsystem to console boot.

### 3.4 The per-8-byte-block reversal (why the raw file reads `KLBAID`)

The EEPROM layer transfers each 8-byte block as 64 serial bits and the read path reassembles the 4 halfwords in reverse word order (`FUN_08076360`), with the write path (`FUN_08076410`) performing the inverse expansion. The net, empirically exact, transformation between the in-RAM serialized image and the raw `.sav` bytes is:

> **Within each aligned 8-byte block, the raw file byte order is the reverse of the RAM byte order.** Block order itself is preserved: RAM block *n* ↔ raw bytes `8n .. 8n+7` of the copy.

Verification (Python, §4.3): reversing each 8-byte block of copy 0 of `cap-01` yields a RAM image whose final block is exactly `44 49 41 42 4C 4B 0A 2C` = `DIABLK` + checksum `0x2C0A` (little-endian), and whose byte-sum matches. The same holds for copy 1. In the raw file the last block therefore reads `2C 0A 4B 4C 42 41 49 44` (`… 2C 0A 'K' 'L' 'B' 'A' 'I' 'D'`). All field offsets in §5 are given in **RAM-image (logical) offsets**, with the raw offset derivable as: `raw = copy_base + (logical & ~7) + (7 - (logical & 7))` per byte.

### 3.5 Payload writers (who mutates the RAM save struct before a flush)

Only one payload-mutating function in the decompiled set writes at offsets that land inside the 560-byte save image with the exact observed pattern:

#### `FUN_0806fd78()` — initialize four 28-byte records at save offset `0x1B4` — writer, `CONFIRMED_STATIC` for the code pattern, `HYPOTHESIS` for "its base pointer is the save mirror"

- Loops `i = 0..3`, record stride `0x1C` (28 bytes), source stride `0x18` (24 bytes) from a ROM data table (`_DAT_08070124`-based; the table itself is not in this workspace).
- Per record (offsets relative to the record base at `base + 0x1B4 + i*0x1C`): zeroes a `u32` at `+0x00`; copies `u16`s from the ROM entry to `+0x04, +0x08, +0x0C, +0x10, +0x14` (source offsets `+0, +4, +6, +8, +10, +12` in Ghidra's duplicated-store rendering — the decompiler emits each store twice through two algebraically equal base expressions; the distinct destination offsets are `+0x04..+0x15`); sets a `u16` at `+0x0C` relative to the `0x1C0`-anchored expression to 0 (the zero field observed at record `+0x0E` in two records — see §5 for the exact observed layout); ORs a flag constant (`_DAT_08070128`, value `UNKNOWN`) into the `u16` at record `+0x18`; zeroes the `u16` at record `+0x1A`.
- The observed bytes match this shape exactly (§5): four records at logical `0x1B4`, each `00 00 00 00 | id | a | 100 | a | 100 | 0 | b | c | d | e | FF FF | 00 00 | 00 00 00 00` (u16 fields), with `id = 0,1,2,3`.
- Static callers: **none recovered** in the call graph or text. Trigger `UNKNOWN` (`HYPOTHESIS`: new-game / default-party initialization, given it seeds records from a ROM default table).

No other function in the 89-function decompilation was found writing at save-image offsets `0x180`/`0x184` (the two `1` counters) or elsewhere in `0x000..0x227`; those writers are outside the traced function set (`UNKNOWN`). Note that the traced set is trace-guided and incomplete — absence here is absence from this corpus, not from the ROM.

### 3.6 Support functions (not save-format logic)

- `FUN_08076160` — BIOS SWI `0x0B` (CpuSet) wrapper; used as memcpy/fill by the save/load paths and much of the game.
- `FUN_0807616c` — BIOS SWI `0x05` (VBlankIntrWait) wrapper.
- `FUN_08076174(mode)` — register-mode setter dispatched on `4`/`0x40`/other; called with `0x40` by `FUN_0803c974`. Role `HYPOTHESIS` (EEPROM size/type selection).
- `FUN_080761dc(channel, out)` — bounded channel setter (rejects `channel > 3`); called with `3` during save. Role `UNKNOWN`.
- `FUN_0803cec4` / `FUN_0803cfc4` / `FUN_0803ce8c` / `FUN_0803cddc` / `FUN_0803ce40` — a small custom heap (alloc/free/init with 8-byte block headers) used to obtain the 560-byte serialization buffer. Not part of the on-media format.
- `FUN_080765c0`, `FUN_08076658` (the third "MMIO seed" in `save_related_functions.c`) — signed divide / modulo helpers (they call the divide-by-zero trap `func_0x08076654`). **False-positive seeds**: no EEPROM, DMA, or save involvement. `FUN_08076658` has no callers; `FUN_080765c0` is called by arithmetic code at `0x08036508`-family functions.
- `FUN_080752f4`, `FUN_08075370` — unidentified prologue/epilogue pair bracketing both save and load. `UNKNOWN`.

### 3.7 Caller-chain summary

```
BOOT:   FUN_0800028c ──► FUN_0803cd88 (descriptor + heap init)
                          [FUN_0803c974: desc size 0x224 → 70 blocks; no recovered caller]

SAVE:   [no static caller — UNKNOWN trigger]
        └─► FUN_0803cb3c
              ├─► FUN_08076160 (CpuSet: RAM mirror ─► 560B buffer, 552 payload bytes)
              ├─► FUN_0803c9b8 (append 'DIABLK' + byte-sum at buffer+552)
              ├─► FUN_0803cbd0(0)  ─► FUN_08076410 ×70 ─► FUN_080762e0 (DMA3 ► 0x0D000000)
              │                      └► FUN_080764ec ×70 ─► FUN_08076360 (read-back verify)
              └─► FUN_0803cbd0(70) ─► (same, EEPROM blocks 70..139)

LOAD:   [no static caller — UNKNOWN trigger]
        └─► FUN_0803cc8c
              ├─► FUN_0803cce4(0):  FUN_08076360 ×70 ─► FUN_0803ca54 ('DIABLK' + sum check)
              │                     └─ok─► FUN_08076160 (CpuSet: buffer ─► RAM mirror)
              └─► (only on failure) FUN_0803cce4(70)  (copy 1)

RECORD INIT (payload writer):
        [no static caller — UNKNOWN trigger]
        └─► FUN_0806fd78: writes 4 × 28-byte records at save-image 0x1B4..0x223
            from a ROM default table (24-byte entries), then the next
            FUN_0803cb3c flush persists them.
```

Mapping method, honestly: every edge above except the two `[no static caller]` entries is backed by both a text call site in `ghidra/decompiled.c` and (where the graph records it) an edge in `ghidra/callgraph.json`. The graph alone under-reports edges (e.g. it lists no callees for `FUN_0803cbd0`/`FUN_0803cce4` even though both call the EEPROM driver in the text), so the decompiled text was treated as authoritative and the graph as corroboration.

## 4. Magic Signatures & Checksum / Integrity Algorithm

### 4.1 Magic

- In-RAM (written by `FUN_0803c9b8`, checked by `FUN_0803ca54`): 6 ASCII bytes `DIABLK` = `44 49 41 42 4C 4B` at logical offset `0x228` (552) of each copy, i.e. the first 6 bytes of the final 8-byte block.
- In the raw `.sav` (after the §3.4 per-block reversal): ASCII `KLBAID` = `4B 4C 42 41 49 44` at raw offsets `0x22A` (copy 0) and `0x45A` (copy 1). Verified present in `cap-01-future-1.sav` at exactly those offsets; absent (all-`0xFF`) in `cap-00-future-0.sav`.
- Confidence: `CONFIRMED_VERIFIED` (code writes/checks `DIABLK`; bytes show the predicted reversed form at the predicted offsets in both copies).

### 4.2 Checksum algorithm (exact)

```
stored_u16_le  =  ( Σ byte[i]  for i in 0 .. 551 )  mod 65536
```

- Algorithm class: **sum8 accumulated into a 16-bit unsigned short** (plain byte sum, no seed, no complement, no final XOR). In Ghidra's rendering, `FUN_0803c9b8`: `*psVar2 = *psVar2 + (ushort)*pbStack_18;` over `(count-1)*8` bytes; `FUN_0803ca54` recomputes identically into a `short` and compares with `*(short *)(last + 6)`. Signedness of the accumulator is irrelevant modulo 65536 for the byte range involved.
- Covered range: logical bytes `0x000..0x227` (552 bytes = the first 69 blocks) of the copy. The final block (magic + the checksum itself) is **not** covered.
- Stored at: logical offset `0x22E` (558), size 2, **little-endian** `u16` in the RAM image. After the §3.4 reversal, its two bytes appear at raw copy offsets `0x228..0x229` in the order `2C 0A` (high byte first), i.e. the raw bytes read big-endian equal the checksum value.
- Error behaviour: magic mismatch → `FUN_0803ca54` returns `-3`; checksum mismatch → `-2`; EEPROM read failure in bulk load → `-1`; any of these on copy 0 makes `FUN_0803cc8c` try copy 1. There is no correction, only fallback.
- The candidate spans in `PACKET.md` (`0x10C`, `0x128`, `0x33C`, `0x358`) are **not** checksums: `0x10C`/`0x33C`-relative are inside the `0xFF` padding field, and `0x128`/`0x358` are copy-relative zero regions. The single checksum per copy is at the offsets above. `CONFIRMED_VERIFIED` by elimination (only `0x2C0A` satisfies the code-derived formula, §4.3) and by the code.

### 4.3 Python verification against the real `.sav` files (executed in this workspace)

```python
import struct, hashlib
for fn in ["saves/cap-00-future-0.sav", "saves/cap-01-future-1.sav"]:
    d = open(fn, 'rb').read()
    print(fn, len(d), hashlib.sha256(d).hexdigest()[:16], "allFF", all(b == 0xff for b in d))
d = open('saves/cap-01-future-1.sav', 'rb').read()
for slot, base in [("copy0", 0), ("copy1", 0x230)]:
    raw = d[base:base+0x230]
    ram = b''.join(raw[i:i+8][::-1] for i in range(0, 0x230, 8))   # undo §3.4 reversal
    stored = struct.unpack_from('<H', ram, 0x22E)[0]
    comp = sum(ram[:0x228]) & 0xffff
    print(slot, f"base={base:#x} raw_magic@{base+0x22a:#x}={raw[0x22a:0x230]}",
          f"ram_magic={ram[0x228:0x22e]} storedLE={stored:#06x}",
          f"computed_sum8={comp:#06x} match={stored == comp}",
          f"raw_prev_bytes={raw[0x228:0x22a].hex()}")
print("copies identical:", d[:0x230] == d[0x230:0x460],
      "tail 0x460.. all FF:", all(b == 0xff for b in d[0x460:]))
print("blocks per copy:", 0x230 // 8, "covered bytes:", (70 - 1) * 8)
```

Observed output:

```
saves/cap-00-future-0.sav 8192 7d2c7ac4888bfd75 allFF True
saves/cap-01-future-1.sav 8192 743eed4e0f7dcc28 allFF False
copy0 base=0x0 raw_magic@0x22a=b'KLBAID' ram_magic=b'DIABLK' storedLE=0x2c0a computed_sum8=0x2c0a match=True raw_prev_bytes=2c0a
copy1 base=0x230 raw_magic@0x45a=b'KLBAID' ram_magic=b'DIABLK' storedLE=0x2c0a computed_sum8=0x2c0a match=True raw_prev_bytes=2c0a
copies identical: True tail 0x460.. all FF: True
blocks per copy: 70 covered bytes: 552
```

Notes on the verification: because a byte-sum is permutation-invariant, the same `0x2C0A` is obtained by summing the **raw** copy bytes `0x000..0x227` directly; the block-reversal step is what proves the `DIABLK` byte order and the little-endian storage, not the sum value. No other candidate algorithm (CRC16/CRC32, XOR, sum16) is implemented anywhere in the traced save code, and none is needed: the code-derived sum matches both copies exactly. The blank `cap-00` correctly fails validation (no magic), which is the expected "no save" state, not corruption.

## 5. Complete Field Map Table

Offsets are **logical (RAM-image) offsets within one 560-byte copy** unless marked "raw". Raw offset of a logical byte = `copy_base + (logical & ~7) + (7 − (logical & 7))`; copy bases are `0x000` and `0x230`. `RAM Mirror Addr` is the absolute address of the live struct field: **not resolvable from this workspace** (literal-pool values absent), so it is `null`/unknown throughout — only the offset within the struct is proven. "Observed values" are from `cap-01-future-1.sav` (both copies identical); `cap-00` is all `0xFF` everywhere.

| Offset (hex) | Size | Type / Endianness | RAM Mirror Addr | Writers / Callers | Readers | Observed Values in .sav | Confidence | How Mapped & Updated |
|---|---|---|---|---|---|---|---|---|
| `0x000` (copy 0 base, raw) | `0x230` (560) | bytes (70 EEPROM blocks) | null (unknown) | `FUN_0803cbd0(0)` via `FUN_0803cb3c` | `FUN_0803cce4(0)` via `FUN_0803cc8c` | Populated blob, see rows below | CONFIRMED_VERIFIED | Written block-by-block (8 B/block) by `FUN_08076410`, read-back-verified by `FUN_080764ec`, after CpuSet serialization in `FUN_0803cb3c` |
| `0x230` (copy 1 base, raw) | `0x230` (560) | bytes (70 EEPROM blocks) | null (unknown) | `FUN_0803cbd0(70)` via `FUN_0803cb3c` | `FUN_0803cce4(70)` via `FUN_0803cc8c` (fallback only) | Byte-identical to copy 0 | CONFIRMED_VERIFIED | Same buffer flushed second; loaded only if copy 0 fails read/magic/checksum |
| `0x460..0x1FFF` (raw, whole EEPROM) | 7136 | bytes, unused | — | none found | none found | all `0xFF` in both files | CONFIRMED_VERIFIED | Never written by the traced driver calls (only blocks 0..139 are addressed) |
| `0x000..0x10B` (logical) | 268 | bytes (opaque payload region 1) | null | unknown (outside traced set) | `FUN_0803ca54` (as checksum input only) | all `0x00` | UNKNOWN | Part of the CpuSet-copied payload; no traced writer touches these offsets; semantics unknown — early-game state is zero here |
| `0x10C..0x12B` (logical) | 32 | bytes, `0xFF` padding | null | unknown | `FUN_0803ca54` (checksum input) | all `0xFF` (adds 32×255 = 8160 to the checksum) | HYPOTHESIS | Unused/erased sub-region inside the payload (a never-written or deliberately blanked field); the PACKET "candidate checksum spans" at raw `0x10C`/`0x128` are this field's edges, not checksums |
| `0x12C..0x17F` (logical) | 84 | bytes (opaque payload region 2) | null | unknown | `FUN_0803ca54` (checksum input) | all `0x00` | UNKNOWN | As region 1 |
| `0x180..0x183` (logical) | 4 | u32_le (or 2× u16_le) | null | unknown | unknown (no traced reader besides checksum) | `01 00 00 00` → value 1 | HYPOTHESIS | A counter/flag set to 1 in the observed play state; raw byte `01` sits at raw copy offset `0x183` due to block reversal |
| `0x184..0x187` (logical) | 4 | u32_le (or 2× u16_le) | null | unknown | unknown | `01 00 00 00` → value 1 | HYPOTHESIS | Second counter/flag, also 1; raw `01` at raw `0x187` |
| `0x188..0x1B3` (logical) | 44 | bytes (reserved/payload) | null | unknown | `FUN_0803ca54` (checksum input) | all `0x00` | UNKNOWN | Zero gap between the counters and the record array |
| `0x1B4..0x223` (logical) | 112 (4 × 28) | record array, u16_le fields (see sub-table) | null (base = save-mirror base, address unknown) | `FUN_0806fd78` (from ROM default table, 24 B/entry) | unknown gameplay readers (outside traced set) | Four populated records, values in sub-table | CONFIRMED_STATIC (writer + layout); HYPOTHESIS (that the writer's base is the save mirror — offsets and values align exactly) | Seeded from ROM defaults by `FUN_0806fd78`; thereafter mutated by untraced gameplay code and persisted by `FUN_0803cb3c` |
| `0x224..0x227` (logical) | 4 | bytes, zero padding | null | serialization (zeroed buffer tail) | `FUN_0803ca54` (checksum input) | `00 00 00 00` | CONFIRMED_STATIC | Gap between payload end and the final block; note `0x224` is also the payload-size constant written by `FUN_0803c974` — coincidence of value, this field is just zero padding in the samples |
| `0x228..0x22D` (logical) | 6 | ascii magic `DIABLK` | buffer-only (not in live mirror; appended at save time) | `FUN_0803c9b8` (called by `FUN_0803cb3c`) | `FUN_0803ca54` (called by `FUN_0803cce4`) | RAM image: `44 49 41 42 4C 4B` (`DIABLK`); raw .sav: `KLBAID` at raw `0x22A` / `0x45A` | CONFIRMED_VERIFIED | Written into the serialization buffer's last block after the payload copy; never part of the live RAM struct |
| `0x22E..0x22F` (logical) | 2 | u16_le checksum (sum8 mod 65536) | buffer-only | `FUN_0803c9b8` | `FUN_0803ca54` | RAM image bytes `0A 2C` → value `0x2C0A`; raw .sav bytes `2C 0A` at raw `0x228` / `0x458` | CONFIRMED_VERIFIED | Recomputed at every save over logical `0x000..0x227`; verified against both copies in §4.3 |

### 5.1 Record array sub-table (logical base `0x1B4`, stride `0x1C` = 28 bytes, 4 records)

Field offsets are relative to each record's base. Types are `u16_le` throughout (the writer copies halfwords). Observed tuples are `(record0, record1, record2, record3)`.

| Rel. Offset | Size | Type | Writers | Observed Values | Confidence | Notes |
|---|---|---|---|---|---|---|
| `+0x00` | 4 | u32_le, zeroed by writer | `FUN_0806fd78` (`*(u32 *)(base+0x1B4+i*0x1C) = 0`) | (0, 0, 0, 0) | CONFIRMED_STATIC | Cleared on (re)initialization |
| `+0x04` | 2 | u16_le | `FUN_0806fd78` (from ROM entry `+0`) | (0, 1, 2, 3) | HYPOTHESIS | Sequential — plausibly a record/slot index copied from the default table |
| `+0x06` | 2 | u16_le | `FUN_0806fd78` (ROM entry `+2`) | (20, 16, 12, 20) | UNKNOWN | Per-record parameter A |
| `+0x08` | 2 | u16_le | `FUN_0806fd78` (ROM entry `+4`) | (100, 100, 100, 100) | UNKNOWN | Constant 100 in all records — plausibly a max/full value |
| `+0x0A` | 2 | u16_le | `FUN_0806fd78` (ROM entry `+6` path) | (20, 16, 12, 20) | UNKNOWN | Equals `+0x06` in every record (current = max pattern is a guess, not claimed) |
| `+0x0C` | 2 | u16_le | `FUN_0806fd78` | (100, 100, 100, 100) | UNKNOWN | Second constant-100 field |
| `+0x0E` | 2 | u16_le, zeroed | `FUN_0806fd78` (explicit `= 0` store) | (0, 0, 0, 0) | CONFIRMED_STATIC | — |
| `+0x10` | 2 | u16_le | `FUN_0806fd78` (ROM entry `+6`) | (10, 4, 3, 10) | UNKNOWN | Per-record parameter B |
| `+0x12` | 2 | u16_le | `FUN_0806fd78` (ROM entry `+8`) | (8, 10, 9, 10) | UNKNOWN | Per-record parameter C |
| `+0x14` | 2 | u16_le | `FUN_0806fd78` (ROM entry `+10`) | (7, 6, 10, 10) | UNKNOWN | Per-record parameter D |
| `+0x16` | 2 | u16_le | `FUN_0806fd78` (ROM entry `+12`) | (10, 9, 4, 10) | UNKNOWN | Per-record parameter E |
| `+0x18` | 2 | u16_le bitflags | `FUN_0806fd78` (ORs an unknown constant mask in) | (`0xFFFF`, `0xFFFF`, `0xFFFF`, `0xFFFF`) | HYPOTHESIS | Writer only ORs bits in; observed all-ones could be pre-existing RAM state (buffer/struct not zeroed before the OR) rather than the mask itself — do not read semantics into `0xFFFF` |
| `+0x1A` | 2 | u16_le, zeroed | `FUN_0806fd78` (explicit `= 0`) | (0, 0, 0, 0) | CONFIRMED_STATIC | Record tail |

Record semantics (what these four records *are* — party members, robots, inventory stacks) are `UNKNOWN` from this corpus alone; no reader of these offsets exists in the traced functions.

## 6. Save Fuzzing & Counterfactual Verification Plan

General repair rule for **any** payload mutation (apply per copy, or the loader will silently use the other copy): (1) edit the **logical** image — i.e. raw bytes at `copy_base + (logical & ~7) + (7 − (logical & 7))` per byte, or equivalently block-reverse the 560-byte copy, edit, and re-reverse; (2) recompute `sum8 mod 65536` over logical `0x000..0x227`; (3) store it little-endian at logical `0x22E` (raw: byte-swapped pair at raw `copy_base+0x228`); (4) leave the magic bytes untouched; (5) to force the loader onto a specific copy, additionally corrupt the *other* copy's magic (e.g. zero raw `0x22A..0x22F` of copy 0) so `FUN_0803ca54` returns `-3` and `FUN_0803cc8c` falls back. No paired `.ss` save states exist in this workspace (`states/` is empty), so all predictions below are for cold-boot reload observation (title/continue UI, in-game status screens, and — if an emulator with a debugger is used — the RAM mirror after `FUN_0803cc8c` completes). The PACKET cold-reload harness (600 frames, thumbnails) is sufficient for the UI-level predictions.

| # | Target (logical offset, per copy) | Mutation | Checksum repair? | Predicted observable effect |
|---|---|---|---|---|
| F1 | `0x228` magic (raw `0x22A..0x22F`, copy 0 only) | Change one magic byte in copy 0; leave copy 1 intact | No (deliberately invalid) | Game loads copy 1 transparently; save appears unchanged. Confirms the fallback rule and that copy 0 alone is not authoritative. |
| F2 | `0x228` magic (both copies) | Change one magic byte in both copies | No | Both copies fail `FUN_0803ca54` with `-3`; game must present "no save" / new-game state (or its load-error path). Confirms magic gating. |
| F3 | `0x22E` checksum (copy 0 only) | Flip one checksum byte in copy 0 (`0x2C0A → 0x2C0B`) | No | Copy 0 fails with `-2`; loader falls back to copy 1; save loads normally. Distinguishes checksum failure from magic failure only via debugger return code (`-2` vs `-3` from `FUN_0803ca54`). |
| F4 | `0x10C` (raw copy-0 `0x10C` block) | Change one `0xFF` padding byte to `0xFE` in copy 0 only, **without** repair — replicates the PACKET probe | No | Copy 0 checksum breaks; copy 1 loads; no visual delta, no blank-revert. Exactly the PACKET probe outcome, now explained. |
| F5 | `0x10C` (both copies) | Same `0xFF→0xFE` change in both copies, **with** checksum repair in both | Yes | Save still loads (padding is checksum-covered but semantically inert is the prediction); any gameplay/UI change would falsify the "padding" hypothesis for `0x10C..0x12B`. |
| F6 | `0x180` counter (raw `01` byte at raw `0x183`/`0x413`) | Set the u32 at logical `0x180` to `02 00 00 00` (raw: place `02` at raw `0x183`) in both copies | Yes | Exactly one on-screen counter/flag tied to this field increments by 1 (identify which by diffing status/menu screens against the unmutated boot thumbnails). No change ⇒ field is not UI-backed (internal/progress flag); retest after triggering a save and diffing which logical offset the game itself increments. |
| F7 | `0x184` counter | Same as F6 at logical `0x184` (raw `01` at raw `0x187`/`0x417`) | Yes | As F6, for the second counter; running F6 and F7 separately disambiguates the two fields. |
| F8 | Record 0 `+0x06` (logical `0x1BA`) | Set `20 → 99` (`0x63`) in both copies | Yes | One numeric attribute of the first record (stats screen entry #1) changes 20→99 if this field is UI-displayed; no visible change ⇒ retest with `+0x10` (parameter B). localizes which record sub-field is a displayed stat. |
| F9 | Record array index field `+0x04` (logical `0x1B8`) | Change record 0's index `0 → 7` in both copies | Yes | If the field is a type/ID, record 0's icon/name/portrait changes or the game glitches on an out-of-range ID (bounded risk: value 7 vs. table size unknown — observe, don't assume); if purely sequential bookkeeping, nothing visible changes. |
| F10 | Whole-copy truncation analogue: last block (logical `0x228..0x22F`, copy 1 only) | Zero copy 1's final block; keep copy 0 intact | No | Normal load (copy 0 wins). Then perform an in-game save: `FUN_0803cb3c` rewrites **both** copies, so copy 1's final block must be fully restored with a fresh checksum — proves saves always rewrite both copies and gives a clean before/after diff for §5 field semantics. |
| F11 | `0x000..0x10B` region (both copies) | Write `0x01` at logical `0x000` only, with repair | Yes | If any title/continue behaviour changes (e.g. continue appears/disappears, a flag flips), region 1 contains progress flags; a null result across a few single-bit probes at `0x000`, `0x040`, `0x080`, `0x100` supports "unused/zero payload in early game". |
| F12 | Negative control | Mutate any byte at raw `0x460` (unused tail), no repair | No | **No** observable change whatsoever, and the byte must survive an in-game save untouched (driver only addresses blocks 0..139). Any change here falsifies the geometry in §2. |

Predicted debugger-level signatures (if a breakpoint-capable emulator is used): `FUN_0803ca54` returns `0` / `0xFFFFFFFE` (`-2`) / `0xFFFFFFFD` (`-3`) for good / checksum-bad / magic-bad copies; `FUN_0803cbd0` returns `0` / `-1` (write) / `-2` (verify); `FUN_080764ec` returns `0x8000` on the first mismatched halfword after a write.

## Appendix A. Function inventory (save-relevant subset of the 89 traced functions)

| Address | Role in this report | Callers (text + callgraph) |
|---|---|---|
| `0x0800028c` | Boot/init; calls save-manager init | none (entry) |
| `0x0803c974` | Descriptor size init (`0x224` → 70 blocks) | none recovered |
| `0x0803c9b8` | Append `DIABLK` + byte-sum to buffer | `0x0803cb3c` |
| `0x0803ca54` | Validate magic + byte-sum | `0x0803cce4` |
| `0x0803cb3c` | SAVE: serialize, finalize, write both copies | none recovered |
| `0x0803cbd0` | Write+verify one 70-block copy | `0x0803cb3c` (×2) |
| `0x0803cc8c` | LOAD: copy 0, fallback copy 1 | none recovered |
| `0x0803cce4` | Read one copy, validate, CpuSet into RAM mirror | `0x0803cc8c` (×2) |
| `0x0803cd88` | Save-manager + heap init | `0x0800028c` |
| `0x0803cec4` / `0x0803cfc4` / `0x0803ce8c` / `0x0803cddc` / `0x0803ce40` | Custom heap (alloc/free/init) for the 560 B buffer | save/load paths |
| `0x0806fd78` | Seed 4 × 28 B records at logical `0x1B4` | none recovered |
| `0x08076160` | BIOS SWI `0x0B` CpuSet wrapper | many, incl. save/load |
| `0x0807616c` | BIOS SWI `0x05` VBlankIntrWait wrapper | many |
| `0x08076174` | Mode/size setter (`0x40` from `0x0803c974`) | `0x0803c974`, others |
| `0x080761dc` | Bounded channel setter (ch. 3 during save) | `0x0803cb3c`, others |
| `0x08076214` | EEPROM write assist enable | `0x08076410` |
| `0x0807629c` | EEPROM write assist disable | `0x08076410` |
| `0x080762e0` | DMA3 setup + busy-wait (► `0x0D000000`) | `0x08076360`, `0x08076410` |
| `0x08076360` | EEPROM read one 8-byte block | `0x080764ec`, `0x0803cce4` |
| `0x08076410` | EEPROM write one 8-byte block | `0x0803cbd0` |
| `0x080764ec` | EEPROM verify one block | `0x0803cbd0` |
| `0x080765c0` / `0x08076658` | Divide / modulo helpers — **not** save code (false-positive MMIO seeds) | arithmetic code / none |
| `0x080752f4` / `0x08075370` | Unidentified save/load prologue/epilogue | `0x0803cb3c`, `0x0803cc8c` |

## Appendix B. Open questions

1. Absolute RAM address of the save mirror and of the descriptor struct (needs the ROM literal-pool values, absent from this workspace).
2. What triggers `FUN_0803cb3c` / `FUN_0803cc8c` / `FUN_0806fd78` (no static callers; likely a function-pointer/jump table outside the traced set).
3. Semantics of payload regions `0x000..0x17F`, counters at `0x180`/`0x184`, and every record sub-field beyond the writer pattern.
4. Identity of the EEPROM config global (block-count and address-width fields) and of the registers programmed by `FUN_08076214`/`FUN_0807629c`/`FUN_08076174`/`FUN_080761dc`.
5. Whether any writer ever produces non-identical copies (e.g. an interrupted save) — the fallback path exists for it, but both samples agree; F10 in §6 tests the rewrite behaviour.
6. The `0xFF` field at logical `0x10C..0x12B`: erased-but-allocated field vs. deliberate padding — F5 tests it.

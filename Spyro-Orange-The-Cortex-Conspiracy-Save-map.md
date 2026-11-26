> **[← Back to Spyro Orange - The Cortex Conspiracy](Spyro-Orange-The-Cortex-Conspiracy)** · **[Save Data Index](Save-Data)** · Release Key: `BSTE-r1-974ff2bab4e5d7d2` · Confidence: `MEDIUM`

**Sample save file:** [download `.sav` (512 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/spyro-orange-the-cortex-conspiracy/spyro-orange-the-cortex-conspiracy.sav) — raw battery-save dump captured from clean-room emulation.

**Machine-readable format schema:** [save-format.json](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/spyro-orange-the-cortex-conspiracy/save-format.json) (`gbakit-save-research/1`).

# Spyro Orange — The Cortex Conspiracy (USA) (Rev 1) — Clean-Room GBA Save Format Report

Release key: `BSTE-r1-974ff2bab4e5d7d2` · ROM SHA-256 `974ff2bab4e5d7d20e42184ab4c179cf3d0beda247648ad102d4a3b80b0dd3c9` · Game code `BSTE`

All findings below are derived only from the workspace corpus: the two 512-byte `.sav` binaries in saves/, `ghidra/decompiled.c`, `ghidra/save_related_functions.c`, `ghidra/callgraph.json`, and standard GBA hardware facts stated in `PACKET.md`. No third-party game wiki, decompilation, or cheat table was used.

## 1. Executive Summary & Overall Confidence

**Overall confidence: MEDIUM** (core on-disk format: HIGH; individual gameplay-field semantics: LOW–MEDIUM).

Proven by both decompiled code **and** `.sav` bytes (verified):

- The save medium is **EEPROM, 512 bytes total** (`EEPROM 4K` in the packet), accessed as 8-byte (4×u16) serial blocks through DMA3 to the EEPROM window at `0x0D000000`.
- The emulator `.sav` file is **not** a direct byte image of the in-RAM save buffer. Each 8-byte EEPROM block is stored **byte-reversed** in the file: logical (RAM) offset `r` maps to file offset `(r & ~7) + (7 - (r & 7))`. Undoing that reversal is required before any field, magic, or checksum interpretation.
- The logical image is an 8-byte global/config record followed by **three profile slots of 160 bytes (0xA0) each**, at logical offsets 8, 168 (0xA8), and 328 (0x148), ending exactly at 488 (0x1E8). The remaining file bytes (0x1E8–0x1FF) are `0xFF` (unwritten/erased EEPROM).
- Each profile carries a u32 header word at +0x00 and a **CRC-16 (poly 0x1021, MSB-first, init 0x0000, no reflection, no final XOR — i.e. CRC-16/XMODEM with zero seed) over profile bytes +0x00..+0x9B**, stored little-endian at +0x9C. This was verified in Python against all three slots in both files (6/6 match; see §4).
- Header magics (logical, little-endian u32): global record `0xC0DE611D`, occupied profile `0xC0DE612D`, empty/initialised profile template `0x3F219ED2`. The empty template has a valid CRC (`0x0FF8`) but is treated as empty by the validator because its header differs from the occupied-profile value expected by the validation routine.

Static-only (code-proven, not directly observable in the two samples):

- The full writer/reader/caller architecture in §3, including the write-if-dirty flush with read-back verification and up-to-3 write+verify retries.
- Profile field writers/readers in `FUN_080226dc` (game state → profile) and `FUN_080228a8` (profile → game state). Field offsets are code-proven; what each field *means* in gameplay terms (which getter in the `FUN_08014exx`/`FUN_080149xx` families corresponds to which game concept) is not recoverable from this corpus alone.

Hypotheses / unknowns (explicitly not proven):

- Exact gameplay semantics of most profile payload fields (names below are structural, not semantic).
- The exact value of the EEPROM block-count global dereferenced in `FUN_0800a850`/`FUN_0800a8d0` (`*_DAT_0800a880` / `*_DAT_0800a908`). The corpus shows at least 61 blocks (488 bytes) are meaningful; whether the driver transfers 61 or 64 blocks is unresolved (see §2).
- The absolute EWRAM address of the save buffer. All `*_DAT_080xxxxx` values in the decompilation are ROM literal-pool addresses whose pointed-to RAM addresses are not present in the corpus, so RAM mirrors are given as offsets from the save-buffer base, not absolute `0x02xxxxxx` addresses.
- Whether the occupied-profile header `0xC0DE612D` is slot-independent (only slot 0 is occupied in the samples, so a slot-dependent variant cannot be excluded — see §5).

A note on the packet's mutation probe: the probe mutated file offset `0xC`, reported `integrity_check_confirmed: true`, `save_rewritten_after_mutation: true`, and a visual delta. File `0xC` maps under the block-reversal to logical offset `0x0B`, i.e. the most-significant byte of profile 0's header word, which is both magic-checked and CRC-covered. That is exactly the behaviour expected if the header+CRC validation in `FUN_08022bb4` fails and the slot is re-initialised/rewritten — corroborating the code analysis.

## 2. Physical Media, Slot Geometry & Redundancy

| Property | Value | Evidence |
|---|---|---|
| Media kind | EEPROM (`eeprom512`) | Packet media probe + EEPROM serial driver at `0x0D000000` in `ghidra/save_related_functions.c` |
| Total size | 512 bytes (4 Kbit) | Both `.sav` files are 512 bytes; EEPROM address is one 8-byte block index |
| SDK save tags | none detected | Packet corpus metadata |
| Erased/unwritten byte | `0xFF` | File bytes 0x1E8–0x1FF are `0xFF` in both samples (logical tail likewise `0xFF`) |
| File↔logical mapping | Byte-reverse within each 8-byte block: `file = block_base + (7 - (r & 7))` | Discovered by CRC brute-force; proven by 6/6 CRC matches (§4) and by the driver bit order (§3) |
| Meaningful logical length | 488 bytes (0x1E8) = 61 EEPROM blocks | Layout below sums to 488; byte 0x1E8 is the first `0xFF` tail byte in both files |
| Save slots/copies | 1 global record + 3 profile slots; no duplicate/backup copy of any profile | Slot count constant `3` passed to `FUN_080191a0(..., 3)`; stride `0xA0` in `FUN_080191a0`/`FUN_080191fc` |

Logical layout (offsets are in the reversed, i.e. RAM/EEPROM-logical, image; file offsets are obtained by reversing each 8-byte block):

| Region | Logical offset | Size | File offset of first byte | Notes |
|---|---|---|---|---|
| Global/config record | 0 (0x00) | 8 | 7 (block 0 reversed) | Header `0xC0DE611D`, counter byte at +4 |
| Profile slot 0 | 8 (0x08) | 160 (0xA0) | 15 | Occupied in both samples (empty template in cap-00, populated in cap-01) |
| Profile slot 1 | 168 (0xA8) | 160 (0xA0) | 175 | Empty template in both samples |
| Profile slot 2 | 328 (0x148) | 160 (0xA0) | 335 | Empty template in both samples |
| Unwritten tail | 488 (0x1E8) | 24 | 488 | All `0xFF` in both samples |

Redundancy and selection rules:

- There is **no mirroring or backup copy**: each profile exists exactly once. Integrity relies on the per-profile header word plus CRC-16 (§4), and on the write path verifying each EEPROM block after writing (`FUN_0803b2c4`, §3).
- There is **no generation/sequence counter** spanning slots. The only counter-like field is the global record byte at logical +4 (value `0x01` in both samples), which `FUN_080314c4` increments (via `FUN_0800026a(value + 1, 0x18)`, i.e. an increment reduced with modulus-like helper bound `0x18`) before flushing. With both samples showing `0x01`, the modulus and exact semantics remain `HYPOTHESIS`.
- Slot selection is by explicit index, not by scanning for the newest valid copy: `FUN_080191fc(index)` returns `profile_base + index * 0xA0`, and callers iterate indices 0..2 (`FUN_08028f60` loop `while (iVar2 + 1 < 3)`; `FUN_080191a0` loop over `*param_1` = 3 slots).
- On load (`FUN_080191a0`), each slot is validated (`FUN_08022be4` → `FUN_08022bb4`); a slot that fails header or CRC validation is re-initialised in RAM to the empty template (`FUN_08022c04`: zero-fill, empty header `0x3F219ED2`, freshly computed CRC). The same treatment applies to the global record (`FUN_08022c3c` check, `FUN_08022c50` re-init). Empty-template slots therefore remain "invalid" to the occupied-header check by design — that is how an empty slot is represented. This distinction (empty header vs. occupied header) is `CONFIRMED_STATIC` from the three distinct header-writing routines (`FUN_08022c04`, `FUN_080226dc`, `FUN_08022c50`) and `CONFIRMED_VERIFIED` for the byte values.
- Transfer-length open question: `FUN_0800a8d0` (load) and `FUN_0800a850` (flush) loop over a block count stored in a global (`*_DAT_0800a908` / `*_DAT_0800a880`) whose value is not in the corpus. 61 blocks covers everything meaningful; 64 blocks would also copy the trailing 24 bytes (RAM garbage / `0xFF`) harmlessly. The report and JSON therefore record the meaningful length (488) and flag the exact count as unknown rather than guessing.

## 3. Save Writer, Reader & Caller-Chain Architecture

### 3.1 How callers were mapped

`ghidra/callgraph.json` (314 nodes) records only direct `FUN_` calls. The EEPROM routines are mostly reached through Ghidra's `func_0x........` alias form, which the callgraph omits — e.g. `FUN_0803b164` and `FUN_0803b31c` appear as orphans (no callers) in the JSON. Every chain below was therefore built by combining (a) callgraph edges, (b) textual `func_0x........(...)` references in `ghidra/decompiled.c`, and (c) the pre-extracted seed file `ghidra/save_related_functions.c`. Line citations are to `ghidra/decompiled.c` unless stated otherwise.

### 3.2 Low-level hardware I/O driver (EEPROM serial via DMA3)

| Function | Role | Evidence |
|---|---|---|
| `0x0803b020` | DMA3 transfer engine: programs DMA source/destination/count (count ' | 0x80000000' = enable) via pointer globals, busy-waits on the DMA busy bit, restores interrupt state · ghidra/save_related_functions.c:9; callees of both EEPROM routines per callgraph |
| `0x0803b0a0` | EEPROM **read** one block: serialises the block address MSB-first into a stack bit array (one u16 per bit), DMA-writes address+start bits to `0x0D000000`, DMA-reads `0x44` halfwords back, reassembles 4×u16 MSB-first into the caller's buffer | Seed file lines 40–91; literal `0xd000000` at lines 68–69 |
| `0x0803b164` | EEPROM **write** one block: expands the 4 data u16s and the address into a stack bit array (data sent as serial bitstream), DMA-writes `addr_bits + 0x43` halfwords to `0x0D000000`, then polls the EEPROM busy line (`uRam0d000000 & 1`) with a timer-based timeout (threshold `0x88`) | Seed file lines 98–181; literal `0xd000000` at line 144 |
| `0x0803b150` | Write wrapper: `FUN_0803b164(addr, buf, wait=1)` | decompiled.c:9084 |
| `0x0803b2c4` | Verify: EEPROM-read a block (`FUN_0803b0a0`) and compare all 4 u16s against RAM; returns `0x8000` on mismatch | Seed file lines 188–221 |
| `0x0803b31c` | Verified write: up to 3 attempts of write (`FUN_0803b150`) then verify (`FUN_0803b2c4`); returns final status | Seed file lines 226–245 |

The serial bit order explains the file format: the driver emits/consumes bits starting from the high end of each block, and the emulator's `.sav` capture stores each 8-byte block byte-reversed relative to the RAM stream. Hence the §2 mapping. There is no SRAM (`0x0E000000`) or Flash (`0x5555`/`0x2AAA`) code anywhere in the corpus — searches for those constants return no save-related hits.

### 3.3 Block-level save manager

| Function | Role | Behaviour |
|---|---|---|
| `0x0800a8d0` | **Load** (deserialize from EEPROM) | Loops EEPROM block addresses 0,1,2,… calling `func_0x0803b0a0(addr, ram_ptr)` (decompiled.c:1016), advancing the RAM pointer by 8 bytes per block, until the global block count is reached or a read fails. Returns success flag. |
| `0x0800a850` | **Flush** (serialize to EEPROM, write-if-dirty) | For each block: EEPROM-reads it into a stack buffer (decompiled.c:985), compares the 4 u16s against RAM; on any mismatch calls `func_0x0803b31c(addr, ram_ptr)` (decompiled.c:989) to write+verify with retries. Returns aggregate success. This is why untouched empty slots are not rewritten on every save. |
| `0x0800a90c` | EEPROM geometry setup | Called once from `FUN_080191a0` with argument `0x1000`; stores `0x1000 >> 6 = 64` into a global and calls `func_0x0803afd8(4)`. Consistent with a 512-byte EEPROM addressed in 8-byte blocks (64 blocks) — the strongest hint that the transfer count may be 64 rather than 61 (see §2 open question). |

Both manager functions bracket their EEPROM access with the same interrupt/DMA guard sequence (`FUN_08000b4c`, `FUN_08000cf0`, `FUN_08000f90` on entry; `FUN_08000b28`, `FUN_08000cd4`, `FUN_08000f74` on exit) inside their callers `FUN_08018fa0`/`FUN_080190c0`.

### 3.4 Mid-level save-system functions

| Function | Role | Key behaviour |
|---|---|---|
| `0x080190c0` | Load entry | Guarded wrapper calling `FUN_0800a8d0(buffer_base + 0xC)` (decompiled.c:2474). The `+0xC` skips the 12-byte in-RAM save-manager header (count + two pointers, set up by `FUN_080191a0`), so EEPROM logical offset 0 corresponds to RAM `save_struct + 0xC`. |
| `0x08018fa0` | Flush entry | Lazily initialises the save struct (`FUN_080191a0(struct, 3)` if a flag is clear), then calls `FUN_0800a850(buffer_base + 0xC)` (decompiled.c:2434) under the same guards. Returns flush success. |
| `0x080191a0` | Save-system init | Sets slot count = 3, `struct[1] = struct + 0xC` (global record pointer), `struct[2] = struct + 0x14` (profile array pointer) (decompiled.c:2496–2498); calls `FUN_0800a90c(0x1000)`, loads EEPROM (`FUN_080190c0`), then validates/re-inits the global record (`FUN_08022c3c`/`FUN_08022c50`) and each of the 3 profiles (`FUN_08022be4`/`FUN_08022c04`) at stride `0xA0` (decompiled.c:2506–2516). |
| `0x080191fc` | Get profile pointer | Lazy-init, then returns `*(struct + 8) + index * 0xA0` (decompiled.c:2535) — the source of the 0xA0 stride in the file layout. |
| `0x0801922c` | Get global-record pointer | Lazy-init, then returns `*(struct + 4)` — the pointer stored in `struct[1]`, i.e. the global record (decompiled.c:2553). |
| `0x08022bb4` | Profile validation | Returns 1 iff header u32 equals the occupied-profile magic **and** `FUN_08031520(0, profile, 0x9C)` equals the u16 at profile+0x9C (decompiled.c:4177–4178). |
| `0x08022be4` | Profile invalid check | Returns `FUN_08022bb4(...) ^ 1` (decompiled.c:4192): 0 = valid, 1 = invalid/empty. |
| `0x08022bf0` | CRC compute helper | Returns `(u16)FUN_08031520(0, profile, 0x9C)` (decompiled.c:4204). |
| `0x08022c04` | Initialise empty profile | Zero-fills the profile (BIOS copy/fill helper `func_0x0803b368`, SWI stub at `0x0803b368`), writes empty header `0x3F219ED2`, stores CRC at +0x9C (decompiled.c:4221–4223). |
| `0x08022c3c` / `0x08022c50` | Global-record check / init | `FUN_08022c3c` tests whether the global header differs from `0xC0DE611D`; `FUN_08022c50` writes that header and zeroes the byte at +4 (decompiled.c:4254, 4265–4266). Note both samples have +4 = `0x01`, i.e. the byte was later set by the counter path below, not left at the init value. |
| `0x08022c34` / `0x08022c38` | Global counter byte write/read | Write/read the byte at global-record+4 (decompiled.c:4233, 4243). |
| `0x08031520` | CRC-16 engine | Table-driven MSB-first CRC: `crc = (crc << 8) ^ table[((crc >> 8) ^ byte)]`, seed passed by caller (always 0 at call sites), length `0x9C` for profiles (decompiled.c:5368–5415). Table base `_DAT_080315ec` is not in the corpus; the polynomial was identified as 0x1021 by verification (§4). |

### 3.5 Serialization: game state ↔ profile (`FUN_080226dc` / `FUN_080228a8`)

`FUN_080226dc(profile, game_state)` (decompiled.c:3836) builds a profile in RAM:

- `profile[1]` (+0x04) ← `FUN_08014e14(game)`, `profile[2]` (+0x08) ← `FUN_08014e10(game)` — both only when `FUN_08014e04(game) == 0`; `FUN_08014e14` itself selects between game offsets +0x14/+0x1E8 based on game +0x28, `FUN_08014e10` reads game +0x18.
- `profile[3]` (+0x0C) ← `FUN_08014bd8(game)` = game u32 at +0x20; `profile[4]` (+0x10) ← `FUN_08014e08(game)` = game u32 at +0x30.
- `FUN_08022b10(profile, game)` fills the region starting at profile+0x14 (reads 5 groups × up to 15 entries, decompiled.c:4124–4162).
- Bytes +0x28..+0x2F ← `FUN_080149b8(game, 0..7)`; bytes +0x30..+0x39 ← `FUN_08014994(game, pair 0..4, 0/1)`; bytes +0x3A..+0x3B ← `FUN_08014978(game, 0/1)` (decompiled.c:3862–3905 approx.).
- Bytes +0x3C,+0x3D ← `FUN_08022a38(profile)`: values derived from `func_0x08029ab4()`/`func_0x08029ab0()` shifted `>> 4` (decompiled.c:4011–4017). In cap-01 both are `0x0C`.
- Block +0x44, 6 units ← `FUN_08001e48(game + 0xC, profile + 0x44, 6)` (copy helper).
- Block +0x60, 14 units ← `FUN_08007214(FUN_08014bd0(game) = game + 0x19C, profile + 0x60, 0xE)`.
- Finally writes the occupied header (`*profile = magic`, decompiled.c:3907 approx.) and the CRC at +0x9C via `FUN_08022bf0`.

`FUN_080228a8(profile, game_state)` (decompiled.c:3913) is the exact reverse: it pushes profile u32s +0x04/+0x08/+0x0C/+0x10 back through `FUN_08014db0`/`FUN_08014dac`/`FUN_08014bdc`/`FUN_08014dd8`, copies +0x44 back to game+0xC (`FUN_08001ea4`), replays the +0x28..+0x3B bytes through `func_0x080149c4`/`func_0x080149a4`/`func_0x08014984` setters, restores the +0x60 block via `FUN_08007238(..., profile + 0x60, 0xE)`, calls `FUN_08022a6c` (the inverse of the +0x14 region filler) and `FUN_08022a14` (pushes +0x3C/+0x3D back out, shifted `<< 4`).

The in-RAM struct that gets mutated before flushing is therefore: the save struct's global record (counter byte via `FUN_08022c34`) and the selected 160-byte profile inside the save struct's profile array. `FUN_080191fc(slot)` provides the pointer; `FUN_080226dc` rewrites the whole profile and recomputes its CRC; `FUN_08018fa0` → `FUN_0800a850` then writes only the EEPROM blocks whose contents differ from what is already stored.

### 3.6 Caller chains (entry → EEPROM)

1. **Boot/load chain:** `FUN_08032f18` (top-level init) → … → first use of `FUN_080191fc` / `FUN_0801922c` → `FUN_080191a0(struct, 3)` → `FUN_0800a90c(0x1000)` + `FUN_080190c0` → `FUN_0800a8d0` → `func_0x0803b0a0` (per block) → `FUN_0803b020` (DMA3) → `0x0D000000`. Then header/CRC validation and empty-slot re-init as in §3.4.
2. **Gameplay save chain:** `FUN_080139d4` (per callgraph; decompiled.c:1592 area) → `func_0x08028f60(...)` is the slot-screen path below; the direct save path is `FUN_08013420(obj, slot)` (decompiled.c:1489): it obtains the profile via `func_0x080191fc(slot)`; if `FUN_08022be4` reports the slot invalid it serializes with `func_0x080226dc(profile, game)` and flushes with `func_0x08018fa0()` (decompiled.c:1511–1512) → `FUN_0800a850` → per-dirty-block `func_0x0803b31c` → `FUN_0803b150` → `FUN_0803b164` → `FUN_0803b020`. If the slot is valid it instead deserializes with `func_0x080228a8(profile, game)` (load-into-game branch, decompiled.c:1503) and does not flush. (Which branch fires depends on runtime state; the code paths are as cited.)
3. **Slot-select / load-screen chain:** `FUN_08028f60` (decompiled.c:4423) loops slot indices 0..2: `FUN_080191fc(idx)` → `FUN_08022be4(profile)`; valid slots are deserialized via `FUN_080228a8` into a scratch game state (decompiled.c:4458–4463), invalid slots fall back to default-content construction. 
4. **Counter/flush chain:** `FUN_08032f18` → `FUN_080314c4` (decompiled.c:5341, called at decompiled.c:5880) → `FUN_0801922c()` (global record), reads its +4 byte (`FUN_08022c38`), writes back an incremented value (`FUN_08022c34(global, FUN_0800026a(value + 1, 0x18))`), then flushes via `FUN_08018fa0()` (decompiled.c:5349–5354). This is the only writer of the global record besides init.
5. **Flush chain (shared):** `FUN_08018fa0` → `FUN_0800a850` → {`func_0x0803b0a0` read-compare; `func_0x0803b31c` verified write → `FUN_0803b150`/`FUN_0803b164` write, `FUN_0803b2c4` → `FUN_0803b0a0` verify} → `FUN_0803b020` DMA3.

Callgraph caveats: `FUN_080226dc` and `FUN_08031520` show no callers in the JSON because their call sites use the `func_` alias form (e.g. decompiled.c:4204, 1511); the chains above use those textual references and say so. Conversely the JSON does confirm the manager edges `FUN_08018fa0 → FUN_0800a850`, `FUN_080190c0 → FUN_0800a8d0`, `FUN_080191a0 → {FUN_0800a90c, FUN_080190c0}`, `FUN_080314c4 → {FUN_0801922c, FUN_08022c34, FUN_08022c38, FUN_08018fa0}`, and `FUN_08032f18 → FUN_080314c4`.

## 4. Magic Signatures & Checksum / Integrity Algorithm

### 4.1 The block-reversal (read this first)

Raw `.sav` bytes do not verify under any standard checksum until each 8-byte block is reversed. Working in the logical image (file block-reversed) makes header, fields, and CRC all line up with the decompiled offsets. All offsets in §4–§5 are logical unless explicitly marked "file".

### 4.2 Magics / header words

| Location (logical) | Value (u32 LE) | Bytes (logical) | Written by | Checked by | Verified in .sav |
|---|---|---|---|---|---|
| Global record +0x00 (logical 0) | `0xC0DE611D` | `1D 61 DE C0` | `FUN_08022c50` | `FUN_08022c3c` | Yes — both files |
| Occupied profile +0x00 | `0xC0DE612D` | `2D 61 DE C0` | `FUN_080226dc` (final `*profile = magic`) | `FUN_08022bb4` | Yes — cap-01 slot 0 |
| Empty profile +0x00 | `0x3F219ED2` | `D2 9E 21 3F` | `FUN_08022c04` | (fails occupied check ⇒ slot treated as empty) | Yes — cap-00 all slots; cap-01 slots 1–2 |

The `0xC0DE61xx` family resemblance between the global (`…1D`) and profile (`…2D`) headers is noted as an observation only; the corpus contains exactly one occupied profile, so whether the last byte varies by slot index is unknown.

### 4.3 Checksum algorithm

- **Algorithm:** CRC-16, MSB-first, polynomial `0x1021`, initial value `0x0000`, no input/output reflection, no final XOR (CRC-16/XMODEM parameters with zero seed). Name in JSON: `crc16` (formula detailed there).
- **Code proof:** `FUN_08031520(seed, data, len)` at decompiled.c:5368 implements `crc = (crc << 8) ^ table[((crc >> 8) ^ byte)]` with the table at `_DAT_080315ec`; all profile call sites pass `seed = 0` and `len = 0x9C`: `FUN_08022bb4` (decompiled.c:4178), `FUN_08022bf0` (decompiled.c:4204, used by both `FUN_08022c04` and `FUN_080226dc` after writing the header).
- **Covered range:** profile bytes +0x00 through +0x9B inclusive (156 bytes), i.e. header and all payload, excluding the CRC itself.
- **Stored at:** profile +0x9C, u16 little-endian (logical). Bytes +0x9E..+0x9F are outside the CRC and are `0x0000` in all samples.
- **File locations of the stored CRC** (for hex-editor use): slot 0 → file bytes 0xA2–0xA3 (byte-swapped by the block reversal: logical `F8 0F` appears as file `0F F8`); slot 1 → file 0x142–0x143; slot 2 → file 0x1E2–0x1E3. These match the packet's "candidate checksum spans" at 0xA2/0x142/0x1E2.

### 4.4 Python verification output (actual run in this workspace)

Script (run as `python3 /tmp/verify.py`; logic reproduced in the JSON evidence and §6):

```python
def ram_image(raw):  # undo per-8-byte-block reversal
    out = bytearray(len(raw))
    for i in range(0, len(raw), 8):
        out[i:i+8] = raw[i:i+8][::-1]
    return bytes(out)

def crc16(data, init=0):  # poly 0x1021, MSB-first, no xorout
    c = init
    for b in data:
        c ^= b << 8
        for _ in range(8):
            c = ((c << 1) ^ 0x1021) & 0xFFFF if c & 0x8000 else (c << 1) & 0xFFFF
    return c
```

Output:

```text
cap-00-future-0.sav: raw_sha_note len=512 global_magic=0xc0de611d global_byte4=1
  slot0 logical_off=8 magic=0x3f219ed2 computed_crc=0x0ff8 stored_crc=0x0ff8 match=True
  slot1 logical_off=168 magic=0x3f219ed2 computed_crc=0x0ff8 stored_crc=0x0ff8 match=True
  slot2 logical_off=328 magic=0x3f219ed2 computed_crc=0x0ff8 stored_crc=0x0ff8 match=True
cap-01-retained-3.sav: raw_sha_note len=512 global_magic=0xc0de611d global_byte4=1
  slot0 logical_off=8 magic=0xc0de612d computed_crc=0xbb87 stored_crc=0xbb87 match=True
  slot1 logical_off=168 magic=0x3f219ed2 computed_crc=0x0ff8 stored_crc=0x0ff8 match=True
  slot2 logical_off=328 magic=0x3f219ed2 computed_crc=0x0ff8 stored_crc=0x0ff8 match=True
```

6/6 slot CRCs verify, including the non-trivial occupied slot (`0xBB87` over a populated payload), which rules out a constant or a zero-seed artefact. The global record has no checksum (only the header-word check in `FUN_08022c3c`).

## 5. Complete Field Map Table

Conventions: offsets are **logical** (RAM/EEPROM image). File offset = reverse-within-8-byte-block of the logical offset (e.g. logical 0x9C in slot 0 is at logical image 0xA4, stored in the file at bytes 0xA2–0xA3 in swapped order). "RAM mirror" is given relative to the save buffer base `B` (= in-RAM save struct + 0xC); the absolute EWRAM address of `B` is not recoverable from the corpus (see §1). Profile fields are shown for slot 0; slots 1–2 repeat at +0xA0 stride. Confidence values use the required vocabulary.

| Offset (hex, logical) | Size | Type / Endianness | RAM Mirror Addr | Writers / Callers | Readers | Observed Values in .sav | Confidence | How Mapped & Updated |
|---|---|---|---|---|---|---|---|---|
| 0x00 (global +0x00) | 4 | u32_le header/magic | B+0x00 | `FUN_08022c50` (init); chain: `FUN_080191a0` (decompiled.c:2431/2532 lazy init) | `FUN_08022c3c` via `FUN_080191a0` | `0xC0DE611D` in both files | CONFIRMED_VERIFIED | Constant written on init; validated on load; mismatch ⇒ re-init |
| 0x04 (global +0x04) | 1 | u8 counter-like byte | B+0x04 | `FUN_08022c34`, called by `FUN_080314c4` (← `FUN_08032f18`) with `FUN_0800026a(old+1, 0x18)`; zeroed by `FUN_08022c50` on init | `FUN_08022c38` via `FUN_080314c4` | `0x01` in both files | CONFIRMED_STATIC | Increment-and-flush on each `FUN_080314c4` run; semantics/modulus (bound 0x18 in the helper call) not observable from two samples |
| 0x05 (global +0x05) | 3 | bytes | B+0x05 | none found (init only) | none found | `FF FF FF` in both files | HYPOTHESIS | Unused/erased padding inside the 8-byte global record; never written by any traced writer |
| 0x08 (slot0 +0x00) | 4 | u32_le header/magic | B+0x08 | `FUN_080226dc` (occupied `0xC0DE612D`); `FUN_08022c04` (empty `0x3F219ED2`) | `FUN_08022bb4` via `FUN_08022be4` (`FUN_080191a0`, `FUN_08028f60`, `FUN_08013420`) | cap-00: `0x3F219ED2`; cap-01: `0xC0DE612D` | CONFIRMED_VERIFIED | Header written last during serialization, before CRC recompute; load validates header+CRC together |
| 0x0C (slot0 +0x04) | 4 | u32_le | B+0x0C | `FUN_080226dc` ← `FUN_08014e14(game)` (game +0x14 or +0x1E8, gated by `FUN_08014e04`) | `FUN_080228a8` → `FUN_08014db0` | `0x00000000` in both files (slot 0) | CONFIRMED_STATIC | Copied verbatim game↔profile during (de)serialization |
| 0x10 (slot0 +0x08) | 4 | u32_le | B+0x10 | `FUN_080226dc` ← `FUN_08014e10(game)` = game +0x18 (same gate as above) | `FUN_080228a8` → `FUN_08014dac` | `0x00000000` in both files | CONFIRMED_STATIC | Copied verbatim game↔profile |
| 0x14 (slot0 +0x0C) | 4 | u32_le | B+0x14 | `FUN_080226dc` ← `FUN_08014bd8(game)` = game +0x20 | `FUN_080228a8` → `FUN_08014bdc` | `0x00000000` in both files | CONFIRMED_STATIC | Copied verbatim game↔profile |
| 0x18 (slot0 +0x10) | 4 | u32_le | B+0x18 | `FUN_080226dc` ← `FUN_08014e08(game)` = game +0x30 | `FUN_080228a8` → `FUN_08014dd8` | `0x00000000` in both files | CONFIRMED_STATIC | Copied verbatim game↔profile |
| 0x1C (slot0 +0x14) | 20 | bytes / 5×u32_le region | B+0x1C | `FUN_08022b10(profile, game)` called from `FUN_080226dc` (5 groups × ≤15 entries) | `FUN_08022a6c` called from `FUN_080228a8` | cap-00: all zero. cap-01: `20 80 00 00 00 80 00 00 00 80 00 00 00 80 00 00 00 00 00 00` (u32s `0x00008020, 0x00008000, 0x00008000, 0x00008000, 0`) | CONFIRMED_STATIC | Table-driven copy between profile+0x14 words and game-side entry tables (`FUN_08014cd4`/`FUN_08014bf0`/`FUN_08014c38`); internal entry semantics unknown — treat as opaque 20-byte region for fuzzing |
| 0x30 (slot0 +0x28) | 8 | u8 × 8 | B+0x30 | `FUN_080226dc` ← `FUN_080149b8(game, 0..7)` | `FUN_080228a8` → `func_0x080149c4` setters | all zero in both files | CONFIRMED_STATIC | Per-index byte getters/setters between game state and profile |
| 0x38 (slot0 +0x30) | 10 | u8 × 10 | B+0x38 | `FUN_080226dc` ← `FUN_08014994(game, pairs 0..4 × 0/1)` (offsets +0x30..+0x39) | `FUN_080228a8` → `func_0x080149a4` setters | all zero in both files | CONFIRMED_STATIC | Paired byte flags copied game↔profile |
| 0x42 (slot0 +0x3A) | 2 | u8 × 2 | B+0x42 | `FUN_080226dc` ← `FUN_08014978(game, 0/1)` | `FUN_080228a8` → `func_0x08014984` setters | `00 00` in both files | CONFIRMED_STATIC | Byte pair copied game↔profile |
| 0x44 (slot0 +0x3C) | 2 | u8 x 2 | B+0x44 | `FUN_08022a38` (from `func_0x08029ab4()`/`func_0x08029ab0()`, each `>> 4`), called at end of `FUN_080226dc` | `FUN_08022a14` (values `<< 4` pushed out), called from `FUN_080228a8` | cap-00: `00 00`; cap-01: `0C 0C` | CONFIRMED_STATIC | Two nibble-scaled values captured at save time, restored `<<4` at load; exact gameplay meaning unknown. File bytes 0x42-0x43 in cap-01 |
| 0x46 (slot0 +0x3E) | 6 | bytes | B+0x46 | none found | none found | all zero in both files | UNKNOWN | CRC-covered gap between +0x3D fields and +0x44 block; no traced writer |
| 0x4C (slot0 +0x44) | 24 | bytes (6 units, unit size unstated) | B+0x4C | `FUN_080226dc` via `FUN_08001e48(game+0xC, profile+0x44, 6)` | `FUN_080228a8` via `FUN_08001ea4(game+0xC, profile+0x44, 6)` (decompiled.c:3926) | all zero in both files | CONFIRMED_STATIC | Block copy game+0xC <-> profile+0x44; unit semantics unknown |
| 0x64 (slot0 +0x5C) | 4 | bytes | B+0x64 | none found | none found | all zero in both files | UNKNOWN | CRC-covered gap between +0x44 block and +0x60 block |
| 0x68 (slot0 +0x60) | 56 | bytes (14 units) | B+0x68 | `FUN_080226dc` via `FUN_08007214(game+0x19C, profile+0x60, 0xE)` | `FUN_080228a8` via `FUN_08007238(game+0x19C, profile+0x60, 0xE)` (decompiled.c:3978) | cap-00: all zero. cap-01: u32le pattern `0x04280001` at +0x60 and +0x7C, byte `0x0F` at +0x6B and +0x87 | CONFIRMED_STATIC | 14-unit block copy; cap-01 sets sub-offsets +0x60,+0x62,+0x63,+0x6B,+0x7C,+0x7E,+0x7F,+0x87 |
| 0xA0 (slot0 +0x98) | 4 | bytes | B+0xA0 | none found | none found | all zero in both files | UNKNOWN | Last 4 CRC-covered bytes; no traced writer |
| 0xA4 (slot0 +0x9C) | 2 | u16_le CRC-16 | B+0xA4 | `FUN_08022c04`, `FUN_080226dc` via `FUN_08022bf0` | `FUN_08022bb4` via `FUN_08022be4` | cap-00: `0x0FF8` (all slots); cap-01 slot0: `0xBB87`, slots 1-2: `0x0FF8` | CONFIRMED_VERIFIED | CRC-16 poly 0x1021 seed 0 over profile +0x00..+0x9B; verified 6/6 (section 4). File: slot0 bytes 0xA2-0xA3, slot1 0x142-0x143, slot2 0x1E2-0x1E3 (block-reversed) |
| 0xA6 (slot0 +0x9E) | 2 | bytes | B+0xA6 | none found | none found | `00 00` in all slots/files | HYPOTHESIS | Post-CRC padding to 0xA0 stride; outside CRC range |
| 0xA8 (slot1 +0x00) | 160 | profile slot 1 (same layout as slot 0) | B+0xA8 | same as slot 0, via `FUN_080191fc(1)` | same as slot 0 | Empty template in both files (header `0x3F219ED2`, CRC `0x0FF8` verified) | CONFIRMED_VERIFIED | Stride 0xA0 from `FUN_080191a0`/`FUN_080191fc`; see slot-0 rows |
| 0x148 (slot2 +0x00) | 160 | profile slot 2 (same layout as slot 0) | B+0x148 | same as slot 0, via `FUN_080191fc(2)` | same as slot 0 | Empty template in both files (header `0x3F219ED2`, CRC `0x0FF8` verified) | CONFIRMED_VERIFIED | Stride 0xA0; ends at logical 488 (0x1E8) |
| 0x1E8 | 24 | bytes (unwritten tail) | B+0x1E8 | none | none | `0xFF` x 24 in both files | CONFIRMED_VERIFIED | Erased EEPROM beyond the 488-byte meaningful image; whether the driver transfers these bytes is unknown (section 2) |

Notes on the table: the "RAM Mirror Addr" column is relative because the corpus never materialises the absolute EWRAM base (all `_DAT_080xxxxx` literal-pool targets are absent). Every profile offset repeats at +0xA0 for slots 1-2. File offsets must be computed with the section 2 block-reversal; the most error-prone conversion is the CRC (logical slot0 +0x9C at image 0xA4 appears as file bytes 0xA2-0xA3 byte-swapped).

## 6. Save Fuzzing & Counterfactual Verification Plan

No paired `.ss` save states exist in this corpus (`states/` is empty), so the plan below is written to be executed as soon as states are captured. Every mutation is specified in **logical** offsets; the repair procedure converts back to file form.

**Universal checksum-repair procedure:** (1) byte-reverse each 8-byte block of the `.sav` to obtain the logical image; (2) apply the mutation at the logical offset; (3) if the mutation touches any profile byte in +0x00..+0x9B, recompute CRC-16 (poly 0x1021, init 0, MSB-first) over that profile's 156 covered bytes and store it u16le at profile+0x9C; (4) re-reverse each 8-byte block and write the `.sav`; (5) boot from the paired save state, letting `FUN_080191a0` load and validate, and observe UI, gameplay state, and (if a debugger is available) the save buffer in RAM and subsequent EEPROM rewrite activity (`FUN_0800a850` writes only dirty blocks, so an unexpected rewrite is itself a signal).

| # | Target (logical) | Mutation | Checksum repair? | Predicted observable effect |
|---|---|---|---|---|
| F1 | Slot 0 CRC, image 0xA4 (profile +0x9C), 2 bytes | Set stored CRC to `0x0000`, payload untouched | No (this is the fault) | `FUN_08022bb4` fails; slot treated as empty/default on load, then re-initialised/rewritten. Reproduces the packet probe behaviour at file 0xC in controlled form. Negative control for all other tests. |
| F2 | Slot 1 header, image 0xA8 (profile +0x00), 4 bytes | Write occupied header bytes `2D 61 DE C0` into the empty slot 1 | Yes, over slot 1 +0x00..+0x9B | Slot 1 changes from "empty" to a valid zeroed profile: slot-select screen (`FUN_08028f60`) deserializes it via `FUN_080228a8`. Tests the header-vs-CRC division of labour. |
| F3 | Slot 0 profile +0x3C/+0x3D, image 0x44, 2 bytes | Increment both bytes `0x0C` -> `0x0D` | Yes | Restored values (`<< 4` in `FUN_08022a14`) change by 16 each; expect a timing/display quantity fed by the `func_0x08029ab4/0x08029ab0` counterparts to shift while all other restored state is identical to the control load. |
| F4 | Slot 0 profile +0x14 region, image 0x1C, 20 bytes | Set exactly one byte inside the region | Yes | Exactly one entry in the 5x15 `FUN_08022a6c` table copy differs after load; compare full game-state RAM against the control load to localise which entry/group the byte belongs to. |
| F5 | Global counter, image 0x04, 1 byte | Set to `0x17` (one below the 0x18 bound passed to `FUN_0800026a`) | No (global record has no checksum) | Next `FUN_080314c4` run increments it; observing wrap-to-0 vs. 0x18 distinguishes modulo-24 from clamp/other semantics. Header check still passes. |
| F6 | Slot 0 profile +0x60 block, image 0x68, 56 bytes | Zero the whole 14-unit block | Yes | Load restores zeros to game +0x19C (`FUN_08007238`); state fed from that block resets while the +0x44 block's state (game +0xC) is preserved. Isolates the two block copies. |
| F7 | Slot 0 profile +0x04 u32, image 0x0C, 4 bytes | Write `0x00000001` | Yes | Exactly the `FUN_08014db0`-restored game field changes on load; diffing game RAM vs. control identifies that field's in-RAM location and downstream UI/gameplay effect. Repeat for +0x08/+0x0C/+0x10 as needed. |
| F8 | Unwritten tail, image 0x1E8, 24 bytes | Write non-`0xFF` garbage | No | Predicted no effect if the meaningful length is 488; any behavioural change or EEPROM rewrite of the tail would prove the driver transfers 64 blocks and the tail is live RAM data. Resolves the section 2 open question. |

**Controls and pass criteria:** every fuzz boot must be paired with an unmodified-file control boot from the same save state. A prediction counts as confirmed only if (a) the CRC/header validation outcome matches (slot accepted vs. re-initialised), and (b) the observed RAM/UI delta is confined to the predicted path. Mutations F1 and F2 need no save state to sanity-check offline: the repaired/failed CRCs can be re-verified with the section 4 Python before booting.

**Open questions carried into fuzzing:** gameplay semantics of the `FUN_08014exx`/`FUN_080149xx` fields; unit size of the +0x44 6-unit copy; entry semantics of the +0x14 table region and +0x60 block; whether the occupied header varies by slot; the global counter's exact modulus; the driver's true block count (F8); and the absolute EWRAM base of the save buffer (recoverable from a debugger during any fuzz boot).

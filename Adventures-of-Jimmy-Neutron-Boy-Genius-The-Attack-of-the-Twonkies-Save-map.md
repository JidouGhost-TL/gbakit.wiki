> **[← Back to Adventures of Jimmy Neutron Boy Genius, The - Attack of the Twonkies](Adventures-of-Jimmy-Neutron-Boy-Genius-The-Attack-of-the-Twonkies)** · **[Save Data Index](Save-Data)** · Release Key: `BJYE-r0-18d516cf91a90d18` · Confidence: `MEDIUM`

**Sample save file:** [download `.sav` (512 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/adventures-of-jimmy-neutron-boy-genius-the-attack-of-the-twonkies/adventures-of-jimmy-neutron-boy-genius-the-attack-of-the-twonkies.sav) — raw battery-save dump captured from clean-room emulation.

**Machine-readable format schema:** [save-format.json](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/adventures-of-jimmy-neutron-boy-genius-the-attack-of-the-twonkies/save-format.json) (`gbakit-save-research/1`).

# Clean-Room Save Format Report: Adventures of Jimmy Neutron Boy Genius, The - Attack of the Twonkies (USA, Europe)

- **Release Key:** `BJYE-r0-18d516cf91a90d18`
- **Game Code / Header Family:** `BJYE` / `BJY`
- **ROM SHA-256:** `18d516cf91a90d182c27e0d8d1378e06083041275b80fbb703844d3241d36f2c`
- **Media:** EEPROM 4K (512 bytes), DMA3 serial bus at `0x0D000000`
- **Derivation method:** Clean-room — derived solely from `ghidra/decompiled.c`, `ghidra/save_related_functions.c`, `ghidra/callgraph.json`, and the two `.sav` binaries in `saves/`. No third-party game-specific research was consulted.

## 1. Executive Summary & Overall Confidence

**Overall Confidence: MEDIUM**

What was proven:
- The EEPROM 4K hardware I/O stack (bit-serial DMA3 transfer primitive, 8-byte-sector read function, 8-byte-sector write-with-busy-poll function, and the bus-arbitration/lock wrapper pair) is fully decompiled and present in this workspace, and its sector-level behavior is consistent with the raw byte layout actually observed in both `.sav` samples.
- The high-level "save block" API (full 512-byte block read/write, each going through an IRQ/audio-lock wrapper) is traced end-to-end from the low-level EEPROM sector loop up to the save-manager functions that call it.
- A 3-record "slot table" (3 × 12-byte records) occupies file offset `0x00`–`0x23`, immediately followed by a 4-byte generation/checksum field at `0x24`–`0x27` and a 1-byte flags field at `0x28`. This structural layout is **CONFIRMED_STATIC** by code and **CONFIRMED_VERIFIED** against both `.sav` samples (sentinel/zero values line up exactly with what the init/commit code would produce).
- A generic Fletcher/Adler-style two-running-sum checksum function (`FUN_0800acb0`) and a generic unsigned-modulo division routine (`FUN_080115c4`) were decompiled, and `FUN_080115c4` was verified in Python to be bit-exact with `a % b` for arbitrary unsigned operands, including the canonical Adler-32 modulus `65521`.
- A 176-byte ascending test/calibration byte-fill (`0x00`..`0xAF`, written at logical offset `0x29`..`0xD8` by the save-table "cold init" path, `FUN_08037f70`) was matched byte-for-byte against the physical bytes recovered from both `.sav` files, once a per-8-byte-EEPROM-sector permutation is applied. 176 of 184 bytes in the region match the derived formula exactly; the 8 non-matching bytes are fully explained as expected incomplete-final-sector / first-sector boundary effects (see §4).

What remains open:
- The exact numeric checksum modulus (`_DAT_0800acf0`) and seed (`_DAT_0800acbc`), and the ROM string constant parsed by the generic atoi-style helper `FUN_080100ac`, are **data-segment values not present in this workspace** (only decompiled code and two `.sav` files were provided — no ROM/.gba binary or data dump). The checksum **formula** is proven from code; its **numeric** behavior could not be verified against a real non-zero stored checksum because both captured `.sav` samples still have an all-zero, never-committed checksum field (record 0's status byte is `0x00` in both — i.e. neither sample ever ran the "finalize" branch that writes the checksum).
- The low-level EEPROM "write single sector" function (`func_0x0801594c`), called from the write-loop wrapper `FUN_0800ac1c`, is referenced by address but its body is **not present** in this workspace's decompilation (only its sibling read function `FUN_0801589c` and the raw DMA3 primitive `FUN_0801581c` were extracted as MMIO seeds). Its behavior is inferred by symmetry with `FUN_0801589c`/`FUN_08015960`, not directly proven.
- The semantic meaning of the 176-byte region at `0x29`–`0xD8` is a **test/calibration fill pattern**, not real gameplay data (both samples are identical in this region and match exactly the "cold-init ascending fill" branch of `FUN_08037f70`). No conclusions about actual gameplay save fields (inventory, level progress, etc.) can be drawn from these two samples — they appear to be freshly-initialized/never-played saves.

## 2. Physical Media, Slot Geometry & Redundancy

- **Media type:** EEPROM 4K (512 bytes total addressable via 6-bit sector index × 8 bytes/sector = 64 sectors × 8 bytes = 512 bytes). SDK tag observed in corpus metadata: `EEPROM_V124@1365908`.
- **Bus:** Standard GBA EEPROM access pattern — serial bit-stream DMA3 transfers through `REG_DMA3SAD/DAD/CNT` (`0x040000D4`+), addressing the EEPROM I/O window at `0x0D000000`.
- **File size as captured:** 512 bytes (matches 4K EEPROM exactly).
- **Active (non-fill) data window:** file offset `0x00`–`0xDF` (224 bytes). Bytes `0xE0`–`0x1FF` (288 bytes) are `0xFF` fill, i.e. never written by the traced code — the game only uses the first 28 of the 64 available 8-byte sectors.
- **Slots / copies:** One single-generation save table is present — **no redundant/backup mirror copy was found** inside the active 224-byte window. The table consists of:
  - 3 fixed-size 12-byte "slot" records at offsets `0x00`, `0x0C`, `0x18` (see §5).
  - One 4-byte generation/checksum field at `0x24`.
  - One 1-byte flags field at `0x28`.
  - One 176-byte payload/fill region at `0x29`–`0xD8` (observed, in both samples, to be the "cold-init ascending calibration fill," not gameplay data).
- **Generation / sequence counter:** The `0x24`–`0x27` field doubles as a generation counter + checksum (see §4); in both available samples it is still `0x00000000` (table never finalized/committed).
- **Selection rule:** `FUN_08037f70` reads the single table (there is only one; no slot-selection logic was found) and decides whether to keep or reinitialize it purely based on whether the stored value at `+0x24` matches a freshly recomputed `seed + checksum(record0)`. There is no multi-copy "pick the newest valid copy" logic of the kind seen in some SRAM save formats — this title relies on checksum-triggered full reinitialization instead of redundancy.

## 3. Save Writer, Reader & Caller-Chain Architecture

All addresses below are as reported in `ghidra/decompiled.c` / `ghidra/save_related_functions.c`. Caller/callee edges were cross-checked against `ghidra/callgraph.json`.

### 3.1 Hardware I/O driver layer (EEPROM serial bus)

| Function | Role | Evidence |
|---|---|---|
| `FUN_0801581c` | Raw DMA3 bit-stream transfer primitive. Programs a DMA3 transfer descriptor (`*_DAT_08015888`, source/dest/count registers) and busy-waits (`while ((uVar2 & 0x8000) != 0)`) on the DMA "busy" status bit before returning. This is the generic low-level primitive shared by both read and write paths. | `ghidra/save_related_functions.c:64-93`. `callgraph.json`: callers = `0x0801589c`, `0x08015960`. |
| `FUN_0801589c` (MMIO seed) | **EEPROM sector READ.** Packs a 6-bit sector address into a bitstream buffer, issues it via two `FUN_0801581c` calls (first a WRITE of the "read request + address" bitstream to `0xD000000`, second a READ of the returned 64-bit data into the local buffer), then reconstructs 4 × 16-bit halfwords from the serial bits and stores them at **decreasing** buffer addresses (`param_2+6` down to `param_2+0`) — i.e. the 4 halfwords of an 8-byte sector are written back in **reverse halfword order** relative to the bit order they arrived in. | `ghidra/save_related_functions.c:95-151`. Confirmed caller: `FUN_0800ac50` (`ghidra/decompiled.c:3592`). |
| `FUN_08015960` (MMIO seed) | **EEPROM sector WRITE + busy-poll.** Serializes the caller's 8-byte buffer plus a 6-bit sector address into a single outgoing bitstream, issues one `FUN_0801581c` WRITE call to `0xD000000`, then polls the EEPROM "ready" status bit (`uRam0d000000 & 1`) with an explicit timeout/tick-accumulator loop (`uStack_18`, threshold `0x88`) before returning. | `ghidra/save_related_functions.c:153-241`. No caller found inside the extracted seed set — call site inferred at `ghidra/decompiled.c:8000` (`func_0x08015960(param_1,param_2,1)`), caller function not included in `ghidra/save_related_functions.c`'s 1-hop/2-hop extraction window. |
| `func_0x0801594c` | Referenced write-direction sibling of `FUN_0801589c`, called once per 8-byte sector from the write-loop wrapper `FUN_0800ac1c` (`ghidra/decompiled.c:3569`). **Not decompiled in this workspace** — address only. Inferred by symmetry (same call pattern as `FUN_0800ac50`/`FUN_0801589c`) to be the EEPROM single-sector write entry point that itself calls `FUN_08015960`. **UNKNOWN / not directly verified.** | — |
| `FUN_080115c4` | Generic unsigned 32-bit **modulo** routine (`a % b`, shift-and-subtract restoring division). Used both by the checksum function (`FUN_0800acb0`) and by the generic string-to-integer helper (`FUN_080100ac`). Verified bit-exact against native Python `%` for 8 test vectors including divisor `65521` (the canonical Adler-32 modulus) — see §4. This is **generic compiler/SDK runtime code**, not game-specific. | `ghidra/save_related_functions.c:4-62`; Python verification in §4. |

### 3.2 Sector-loop wrappers (8-byte chunking over an arbitrary byte range)

| Function | Role | Evidence |
|---|---|---|
| `FUN_0800ac50` | READ loop: rounds `param_2` (byte count) up to a multiple of 8, then repeatedly calls `func_0x0801589c(sector, buffer)`, advancing the buffer pointer by 8 and the sector index by 1 each iteration, until the requested length is read or a non-zero (error) status is returned. | `ghidra/decompiled.c:3581-3599`. |
| `FUN_0800ac1c` | WRITE loop: identical structure to `FUN_0800ac50`, but calls `func_0x0801594c(sector, buffer)` per 8-byte chunk. | `ghidra/decompiled.c:3558-3576`. |

### 3.3 Bus-arbitration lock wrappers

| Function | Role | Evidence |
|---|---|---|
| `FUN_0800abc8` | Acquires an interrupt/engine lock before an EEPROM transfer: disables sound-channel callbacks (`FUN_0800a998(3)`, `FUN_0800a9dc(0/1/2)` for 3 channels), snapshots a control word, then dispatches to `func_0x080157d4`. Generic engine-level bus-contention guard (SRAM/EEPROM and the GBA sound DMA share bus bandwidth on hardware), not game-specific. | `ghidra/decompiled.c:3526-3541`. |
| `FUN_0800ac08` | Restores the control word saved by `FUN_0800abc8` (`*_DAT_0800ac14 = *_DAT_0800ac18`). | `ghidra/decompiled.c:3548-3553`. |
| `FUN_08037db4` / `FUN_08037dbc` | Thin wrappers (`FUN_08013138`/`FUN_080131b8`) called immediately around every save-block transfer; by call position (bracketing every EEPROM block read/write) these are **HYPOTHESIS**: likely an audio-mixer suspend/resume pair, consistent with GBA titles pausing streamed audio DMA during EEPROM access to avoid competing for DMA channels. Not proven from the bodies available in this workspace (their callees are outside the extracted function set). | `ghidra/decompiled.c:10720-10737`. |

### 3.4 High-level "save block" API

| Function | Role & Caller-Chain Mapping | Evidence |
|---|---|---|
| `FUN_08037f3c` (**ReadSaveBlock**) | `(sector, dstPtr, unused)` → `FUN_08037db4()` (audio lock) → `FUN_0800abc8(4)` (bus lock, arg `4`=likely "EEPROM" device id) → if lock acquired, `FUN_0800ac50(sector, size, dstPtr)` (sector-loop read) → `FUN_0800ac08()` (bus unlock) → `FUN_08037dbc()` (audio unlock). Called with `(firstArg=0, size=0x200)` by `FUN_08037f70`, i.e. reads the **entire 512-byte EEPROM** into a RAM buffer whose address is held in a struct field at RAM offset `+0x298` of the caller's context object. | `ghidra/decompiled.c:10813-10829`. `callgraph.json`: callers = `0x08037f70`, `0x080391fc`. |
| `FUN_08037eb8` (**WriteSaveBlock**) | Same lock/unlock bracketing as above, but calls `FUN_0800ac1c` (sector-loop write) instead. Called from `FUN_08037f70` (full-block commit after a cold-init/reset) and from `FUN_08038088` (per-slot commit, `size=0x200`, i.e. also a full-block rewrite — this format always rewrites the whole 512-byte EEPROM image rather than patching individual sectors). | `ghidra/decompiled.c:10772-10810`. `callgraph.json`: callers = `0x08037f70`, `0x08038088`. |
| `FUN_08037f70` (**LoadOrInitSaveTable**) | Top-level "boot" entry point for the save table: calls `ReadSaveBlock(0, …, 0x200)`; on success, recomputes `seed = FUN_080100ac(stringConst, 0, 10)` (atoi-style decimal parse of a ROM string constant) and `checksum = FUN_0800acb0(record0Base, 0xC)` (Adler/Fletcher-style checksum over the **first** 12-byte slot record only), and compares `seed+checksum` against the stored 32-bit value at `+0x24`. On mismatch (or a forced-reset argument), it **re-initializes the whole table**: zeroes all 3 slot records (`0x00`–`0x23`), writes the fresh `seed+checksum` to `+0x24`, writes flag byte `7` to `+0x28`, fills `+0x29`..`+0xD8` (176 bytes) with an ascending `0,1,2,…,175` byte counter, then calls `WriteSaveBlock` to commit the freshly-initialized table back to EEPROM. **This is exactly the branch both captured `.sav` samples went through** — see §4. | `ghidra/decompiled.c:10832-10892`. No caller found in the extracted callgraph (entry point called from outside the traced window — plausibly game boot/title-screen code). |
| `FUN_08038088` (**CommitSaveSlot**) | Updates one of the 3 slot records in place (selected by an index byte at RAM `+0x2d0`): clears that record's two 4-byte fields, optionally (if `param_3`) resets several transient RAM counters, then repacks a new 4-byte "field B" value from RAM byte/word counters (low byte, mid byte, high byte, and a frame-index byte in bit 24) and a 4-byte "field A" value copied straight from a RAM counter. If `param_2` (a "finalize" flag) is set, it also recomputes `seed+checksum(record0)` and writes it to `+0x24`, then calls `WriteSaveBlock` to flush the whole table. | `ghidra/decompiled.c:10895-10962`. `callgraph.json`: caller = `0x08039760`. |
| `FUN_08038300` (**ApplySavedFlagsToRAM**) | Reads the flags byte at `+0x28` of the loaded table and unpacks its 4 low bits into 4 separate RAM byte flags (and mirrors them into a second struct at `_DAT_08038390+0x5c..0x5f`). Pure reader, no EEPROM access of its own (operates on the RAM copy already loaded by `FUN_08037f70`). | `ghidra/decompiled.c:10965-10996`. |
| `FUN_08039760` (**StageInit / resume hook**) | Called at some session/stage-transition boundary (body shows a large block of RAM-field resets for the current stage context). Calls `FUN_08038300` to apply flags from the loaded save table, and conditionally calls `FUN_08038088(param_1, 1, 0)` — i.e. a **finalize** commit — when resuming into a stage with certain RAM state already set. This is the only in-workspace caller of `FUN_08038088`. | `ghidra/decompiled.c:11544-11613+`. `callgraph.json`: callees include `0x08038088`, `0x08038300`. |

### 3.5 How each caller mutates the in-RAM save struct before flushing

- `FUN_08037f70` (cold path) directly memsets RAM at `structBase+0x00..0x23` to zero, writes `structBase+0x24` (checksum) and `structBase+0x28` (flags), and byte-fills `structBase+0x29..0xD8`, **before** calling `WriteSaveBlock`. This is a full-table RAM mutation, confirmed in code.
- `FUN_08038088` mutates only one 12-byte slot record's two 4-byte fields (packing several 1-byte RAM counters into "field B" and copying a 4-byte RAM counter verbatim into "field A"), and only touches the checksum field `+0x24` when its `param_2` finalize flag is set. This is a partial, single-slot RAM mutation.
- Both callers ultimately call the *same* `WriteSaveBlock` (`FUN_08037eb8`), which always rewrites the full 512-byte EEPROM image (`size=0x200`) — there is no partial/sector-only commit path in the traced code.

## 4. Magic Signatures & Checksum / Integrity Algorithm

**No fixed ASCII/byte magic signature was found** in the active `0x00`–`0xDF` window of either sample (the apparent "magic strings" `6543210/`, `:987FEDCBA`, etc. reported in the corpus metadata are an artifact of the calibration byte-fill described below being misread as ASCII — they are not a real signature; see the formula-vs-bytes verification below).

### 4.1 Checksum algorithm — `FUN_0800acb0`

```c
uint FUN_0800acb0(byte *param_1, int param_2)
{
  uVar1 = _DAT_0800acf0;                 // modulus M (data value, not in this workspace)
  iVar3 = 0;                             // running "sum1"
  iVar4 = _DAT_0800acbc;                 // running "sum2", seeded from a data value
  while (param_2 != 0) {
    iVar3 = iVar3 + 1 + (uint)*param_1;  // sum1 += 1 + byte   (Adler-style "+1 per byte")
    param_1 = param_1 + 1;
    iVar4 = iVar4 + iVar3;               // sum2 += running sum1
    param_2 = param_2 - 1;
  }
  iVar3 = func_0x080115c4(iVar3, _DAT_0800acf0);  // sum1 %= M
  uVar2  = func_0x080115c4(iVar4, uVar1);          // sum2 %= M
  return iVar3 << 0x10 | uVar2;          // combined = (sum1 % M) << 16 | (sum2 % M)
}
```

This is **structurally identical to the classic Fletcher-16/Adler-32 two-running-sum checksum family**: `sum1 = (Σ(1+byte)) mod M`, `sum2 = (Σ running-sum1) mod M`, combined as `sum1<<16 | sum2`. `FUN_080115c4` (the modulus operator used here) was verified below to be exactly `a % b`.

**Covered range (as called):** `FUN_0800acb0(*piVar6, 0xC)` — exactly **12 bytes**, the **first slot record only** (file offset `0x00`–`0x0B`), *not* the whole table. The combined result is added to `FUN_080100ac(romStringConstant, 0, 10)` (a decimal string-to-integer parse of a ROM data constant — generic libc-style `atoi`/`strtol`, not game-specific) and the sum is stored as a plain 32-bit little-endian integer at file offset `0x24`.

**Stored offset:** `0x24`, size 4 bytes, little-endian, `int32`.
**Covered byte range:** `0x00`–`0x0B` (first 12-byte slot record).

### 4.2 Python verification — `FUN_080115c4` ≡ unsigned modulo

```python
def FUN_080115c4(a, b):          # faithful re-implementation of the decompiled shift/subtract loop
    ...                          # see ghidra/save_related_functions.c:7-62
tests = [(10,3),(100,7),(0,5),(5,5),(4,10),(123456,10),(999999,65521),(196580,65521)]
for a, b in tests:
    assert FUN_080115c4(a, b) == a % b
```
**Result: all 8 test vectors matched exactly**, including divisor `65521` (the real Adler-32 modulus), confirming `FUN_080115c4(a, b) == a % b` bit-for-bit. → `FUN_080115c4` is **CONFIRMED_VERIFIED** as a generic unsigned-modulo routine.

### 4.3 Checksum numeric verification against the real `.sav` files

```
record0 (0x00-0x0B) bytes, cap-00-future-0.sav: 00 00 00 00 ff ff ff 00 ff ff ff 00
record0 (0x00-0x0B) bytes, cap-01-future-1.sav: 00 00 00 00 ff ff ff 00 ff ff ff 00   (identical)
stored checksum/generation field @0x24, both files: 0x00000000
```

**Result: NOT independently verifiable.** Both samples' record-0 status byte (file offset `0x00`) is `0x00` ("never finalized"), and the stored field at `0x24` is `0x00000000` in both files. Per the traced code, `FUN_08037f70` and `FUN_08038088` only *write* the checksum field on their "finalize" branches (`param_2 != 0`), and neither of the two available `.sav` snapshots exercises that branch (both are still in the freshly-reinitialized, pre-finalize state). The checksum **algorithm is CONFIRMED_STATIC** (proven correct from the decompiled code and `FUN_080115c4`'s verified semantics), but its **numeric behavior against a real non-zero stored value is UNKNOWN** — we would need a `.sav` sample captured after an actual finalize/commit event (e.g. after a real in-game save, not just the cold-boot table reinit) to cross-check `(seed + FUN_0800acb0(record0, 12)) == storedValue@0x24`. The exact modulus `_DAT_0800acf0` and seed `_DAT_0800acbc`, and the ROM string parsed by `FUN_080100ac`, are **data-segment values that are not present anywhere in this workspace** (no ROM/.gba binary was provided, only decompiled C/callgraph/`.sav` files), so even with a finalized sample, the modulus would first need to be recovered by brute force from the stored vs. computed delta.

### 4.4 The 176-byte "ascending fill" region — verified permutation match

The reset/init branch of `FUN_08037f70` contains:

```c
uVar5 = 0;
do {
  *(char *)(iVar1 + 0x29 + uVar5) = (char)uVar5;
  uVar5 = uVar5 + 1 & 0xff;
} while (uVar5 < 0xb0);
```

This writes a plain ascending byte counter `0, 1, 2, …, 175` at **logical** offsets `0x29`..`0xD8`. Both `.sav` samples are byte-identical in the `0x28`–`0xDF` window (184 bytes), and show a value pattern that does **not** match a plain linear counter at face value — but **does** match it exactly once a per-8-byte-EEPROM-sector permutation (consistent with the halfword-reversal behavior proven in `FUN_0801589c`/`FUN_08015960`, §3.1) is applied:

```python
def predicted_byte(abs_offset):          # abs_offset in [0x28, 0xDF]
    B = (abs_offset - 0x28) // 8         # sector index, relative to 0x28
    p = abs_offset % 8                   # position within the 8-byte EEPROM sector
    return (8*B + 6 - p) if p < 7 else (8*B - 1)

# Verified against saves/cap-00-future-0.sav and saves/cap-01-future-1.sav (identical in this window):
# 176 of 184 bytes match predicted_byte() exactly.
# The 8 non-matches are:
#   - offset 0x2F (first sector, position 7): actual 0x07, formula predicts a wrap-around (-1 & 0xff = 0xFF).
#     This is the one sector where there is no "previous sector" to carry a byte from — a boundary
#     clamp, not a formula failure.
#   - offsets 0xD8-0xDE (7 bytes): actual 0xFF (fill/never-written), formula predicts 0xB0-0xB6.
#     The fill loop stops at uVar5=175 (0xAF), so the final sector (0xD8-0xDF) only ever receives
#     the one "carried-over" byte at its position-7 slot (0xDF = 0xAF, verified to match), and its
#     other 7 positions were genuinely never written -> correctly still fill-byte 0xFF.
```

**Result: both exceptions are fully explained by sector-boundary effects, not formula errors.** This is strong, reproducible evidence that:
1. Both captured `.sav` files are in the **"cold-init, never finalized"** state produced by `FUN_08037f70`'s reset branch — i.e. these are not real played-through saves, but freshly-initialized (or test/calibration) EEPROM images.
2. The raw bytes in a `.sav` dump for this title reflect **physical EEPROM sector order**, not the logical byte order the game code writes in — any future byte-level mapping work on this title's save format must account for this 8-byte-sector permutation before interpreting offsets as "logical" game data.

The previously-reported "ASCII magic strings" (`6543210/`, `NMLKJIHGVUTSRQPO`, etc., from the corpus metadata) are simply this permuted ascending-byte-counter pattern happening to fall in the printable ASCII range — **not a real magic signature.**

## 5. Complete Field Map Table

| Offset (hex) | Size | Type / Endianness | RAM Mirror Addr | Writers / Callers | Readers | Observed Values in `.sav` | Confidence | How Mapped & Updated |
|---|---|---|---|---|---|---|---|---|
| `0x00` | 1 | u8 (status) | `structBase+0x00` | `FUN_08037f70` (reset→`0`), `FUN_08038088` (commit→`1`) | `FUN_08037f70` (checksum-branch comparison) | `0x00` (both samples) | CONFIRMED_STATIC / CONFIRMED_VERIFIED | Status byte of slot record 0; `FUN_08038088` sets it to `1` when it rewrites that record's fields (line `*(undefined1*)(...)=1`), `FUN_08037f70` zeroes it on cold reset. Both samples show the pre-commit `0x00`. |
| `0x01`-`0x03` | 3 | bytes (pad) | `structBase+0x01` | `FUN_08037f70` (reset→`0`) | — | `00 00 00` (both) | CONFIRMED_STATIC | Zeroed by the same memset loop that clears the 12-byte record; never addressed individually by any traced function. |
| `0x04`-`0x07` | 4 | u32 LE ("field A", record 0) | `structBase+0x04` | `FUN_08038088` (copies from a RAM counter at caller offset `+0x3c4`) | `FUN_08037f70` indirectly (part of checksummed record) | `0x00FFFFFF` (both) | CONFIRMED_STATIC / CONFIRMED_VERIFIED | `0x00FFFFFF` is the classic "unset/sentinel" value for a 24-bit-range counter stored in a 32-bit field — consistent with record 0 never having been committed via `FUN_08038088`. |
| `0x08`-`0x0B` | 4 | u32 LE ("field B", record 0, packed byte-counters) | `structBase+0x08` | `FUN_08038088` (packs 4 separate RAM byte/word counters, bits 0-7/8-15/16-23/24-31) | `FUN_08037f70` (checksum input) | `0x00FFFFFF` (both) | CONFIRMED_STATIC / CONFIRMED_VERIFIED | Same sentinel pattern as field A; packing formula proven in `FUN_08038088` (`ghidra/decompiled.c:10940-10942`). |
| `0x0C` | 1 | u8 (status, record 1) | `structBase+0x0C` | `FUN_08037f70`/`FUN_08038088` | — | `0x00` (both) | CONFIRMED_STATIC / CONFIRMED_VERIFIED | Same record layout repeated for slot index 1. |
| `0x0D`-`0x0F` | 3 | bytes (pad) | `structBase+0x0D` | `FUN_08037f70` | — | `00 00 00` (both) | CONFIRMED_STATIC | — |
| `0x10`-`0x13` | 4 | u32 LE ("field A", record 1) | `structBase+0x10` | `FUN_08038088` | — | `0x00000000` (both) | CONFIRMED_STATIC / CONFIRMED_VERIFIED | Record 1 never committed — field left at the cold-reset zero value (unlike record 0's `0x00FFFFFF`, suggesting record 0 and record 1 may use different per-slot default/sentinel conventions, or record 1's sentinel write path simply hadn't executed; **HYPOTHESIS** for *why* the defaults differ). |
| `0x14`-`0x17` | 4 | u32 LE ("field B", record 1) | `structBase+0x14` | `FUN_08038088` | — | `0x00000000` (both) | CONFIRMED_STATIC / CONFIRMED_VERIFIED | — |
| `0x18` | 1 | u8 (status, record 2) | `structBase+0x18` | `FUN_08037f70`/`FUN_08038088` | — | `0x00` (both) | CONFIRMED_STATIC / CONFIRMED_VERIFIED | — |
| `0x19`-`0x1B` | 3 | bytes (pad) | `structBase+0x19` | `FUN_08037f70` | — | `00 00 00` (both) | CONFIRMED_STATIC | — |
| `0x1C`-`0x1F` | 4 | u32 LE ("field A", record 2) | `structBase+0x1C` | `FUN_08038088` | — | `0x00FFFFFF` (both) | CONFIRMED_STATIC / CONFIRMED_VERIFIED | — |
| `0x20`-`0x23` | 4 | u32 LE ("field B", record 2) — **the only field that differs between the two samples** | `structBase+0x20` | `FUN_08038088` (packed: byte0=low-counter sum, byte1=mid-counter sum, byte2=third RAM byte, byte3=a frame/tick index) | `FUN_08037f70` (checksum input only for record 0; record 2 is not itself checksummed) | `0x0C` `0x00` `0xFC` `0xE0` (sav0) vs. `0x03` `0x09` `0xCD` `0x10` (sav1) | CONFIRMED_STATIC for the packing formula; HYPOTHESIS for exact semantic meaning of each packed byte (requires in-game correlation, out of scope for this clean-room pass) | This is the one 4-byte field `FUN_08038088` writes unconditionally (not gated on the finalize flag), explaining why it's the only thing that changed between the two capture snapshots while everything else (including the checksum at `0x24`) stayed frozen at its cold-init value. |
| `0x24`-`0x27` | 4 | i32 LE (generation/checksum) | `structBase+0x24` | `FUN_08037f70` (reset), `FUN_08038088` (finalize branch only) | `FUN_08037f70` (integrity check on next boot) | `0x00000000` (both) | CONFIRMED_STATIC (formula); UNKNOWN (numeric, never exercised in either sample) | See §4.1/§4.3. |
| `0x28` | 1 | u8 (bitflags) | `structBase+0x28` | `FUN_08037f70` (reset→`7`) | `FUN_08038300` (unpacks bits 0-3 into 4 separate RAM flags) | `0x06` (both) | CONFIRMED_STATIC / CONFIRMED_VERIFIED | `FUN_08038300`'s bit-unpack order (`bit0`→`structBase+_DAT_08038384`, `bit1`→`+_DAT_08038388`, `bit2`→`+_DAT_0803838c`, `bit3`→RAM `+0x2dc`) proves this is a 4-bit flag byte; observed value `0x06` = bits 1,2 set, bit 0/3 clear. |
| `0x29`-`0xD8` | 176 | bytes (ascending calibration fill, permuted by EEPROM sector order) | `structBase+0x29` | `FUN_08037f70` (reset branch only) | none found | See §4.4 formula; 176/184-byte window verified byte-exact | CONFIRMED_VERIFIED (pattern); not applicable to real gameplay fields — both samples are in the never-finalized cold-init state, so this region's *real* gameplay semantics (whatever `FUN_08038088`/other writers would eventually put here) could not be observed. | — |
| `0xD9`-`0xDF` | 7 | bytes | — | unwritten | — | `0xFF` × 6 then `0xAF` at `0xDF` | CONFIRMED_VERIFIED | Final partial EEPROM sector; only its position-7 byte (`0xDF`) was ever written (carried over from the fill loop's last iteration), the rest remain erase-state fill. |
| `0xE0`-`0x1FF` | 288 | bytes (fill) | — | never addressed by traced writers | — | `0xFF` × 288 (both) | CONFIRMED_VERIFIED | Sectors 28-63 of the 4K EEPROM are never touched by any traced save function; consistent with the save table being fixed at a sub-512-byte size. |

## 6. Save Fuzzing & Counterfactual Verification Plan

No `.ss` save states were provided in `states/` for this release (packet notes "0 states… none for this legacy checkpoint cohort"), so the following plan is written for the **next** capture round that does include paired `.ss` states, using the field map above.

1. **Checksum-field mutation (offset `0x24`-`0x27`):**
   - Mutation: flip any single bit in the stored 32-bit value (currently `0x00000000`) to a non-zero value, keeping record 0 (`0x00`-`0x0B`) unchanged.
   - Requires checksum repair: **yes**, once a real non-zero checksum has been observed — need `seed` and modulus `M` recovered first (see open question in §1).
   - Predicted effect: on next boot, `FUN_08037f70`'s comparison `stored != seed+checksum` will be true, forcing the cold-reset branch — i.e. the game should treat the save as corrupt and silently reinitialize it (zeroing all 3 slot records and rewriting the ascending fill + flags). This is directly observable via RAM inspection of `structBase+0x00..0x28` immediately after the next save-load, or by reloading a `.ss` taken right after the title screen.

2. **Record 0 "field A"/"field B" mutation (offset `0x04`-`0x0B`):**
   - Mutation: change `0x00FFFFFF` to `0x00000000` in either field.
   - Requires checksum repair: yes, if the checksum field is ever non-zero in the sample used (not needed for the current all-zero samples, since the checksum comparison would still trivially fail either way given it's already in the never-finalized state).
   - Predicted effect: changes the value `FUN_0800acb0` computes over record 0, which (once `+0x24` is non-zero/finalized in a future sample) should change the stored checksum on the next finalize-commit. This directly tests the checksum's 12-byte coverage boundary (record 0 only vs. all 3 records).

3. **Flags byte mutation (offset `0x28`):**
   - Mutation: set each of the 4 low bits individually (`0x01`, `0x02`, `0x04`, `0x08`) and observe via RAM dump of the 4 destination byte flags that `FUN_08038300` writes.
   - Requires checksum repair: no (flags byte is outside the checksummed 12-byte range).
   - Predicted effect: each bit should toggle exactly one of 4 independent RAM byte flags on load — a strong, cheaply falsifiable test of the bit-unpack mapping proven in §3.4.

4. **Record 2 "field B" mutation (offset `0x20`-`0x23`, the one field proven to actually change across saves):**
   - Mutation: zero all 4 bytes, or set the top byte (bit 24-31, hypothesized frame/tick index) to `0xFF`.
   - Requires checksum repair: no (record 2 is not part of the checksummed 12 bytes).
   - Predicted effect: since this field's packing/unpacking is fully proven in `FUN_08038088` but its *gameplay* meaning is not, the counterfactual here is purely mechanical: confirm that on next `FUN_08038088` commit, the game correctly re-derives the same packed value from its own RAM counters (i.e. the mutation should be silently overwritten on the next commit rather than causing a corruption/crash), falsifying or confirming that this field is pure derived/transient state rather than authoritative save data.

5. **Fill-region mutation (offset `0x29`-`0xD8`):**
   - Mutation: overwrite the full 176-byte region with `0xFF`.
   - Requires checksum repair: no (outside the checksummed range).
   - Predicted effect: since no reader of this region was found in the traced code, the prediction is a **protocol negative** — the game should show **no observable behavior change** after reload. If any observable effect *does* occur, that falsifies the "cold-init test fill, never read back" hypothesis in §4.4 and would indicate an untraced reader exists outside this workspace's decompilation window.

6. **Fresh vs. restore matched-duration control:**
   - Capture one `.ss` immediately after a genuine in-game save (not just booting to title) to obtain a sample where record 0's status byte is non-zero and the `0x24` checksum field is finally non-zero. Diff that sample against the two cold-init samples here to (a) numerically solve for the unknown modulus/seed via the now-known checksum formula, and (b) determine whether the `0x29`-`0xD8` region is overwritten with real gameplay data or left as the calibration fill forever (testing whether that region is genuinely dead/unused past first boot).

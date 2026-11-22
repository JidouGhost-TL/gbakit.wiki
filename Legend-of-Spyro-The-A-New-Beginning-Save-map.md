> **[← Back to Legend of Spyro, The - A New Beginning](Legend-of-Spyro-The-A-New-Beginning)** · **[Save Data Index](Save-Data)** · Release Key: `B3YP-r0-0dc54e9f679d2dd6` · Confidence: `MEDIUM`

**Sample save file:** [download `.sav` (8,192 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/legend-of-spyro-the-a-new-beginning/legend-of-spyro-the-a-new-beginning.sav) — raw battery-save dump captured from clean-room emulation.

**Machine-readable format schema:** [save-format.json](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/legend-of-spyro-the-a-new-beginning/save-format.json) (`gbakit-save-research/1`).

# Legend of Spyro: A New Beginning (Europe) — Clean-Room GBA Save Format Report

- Release key: `B3YP-r0-0dc54e9f679d2dd6`
- Game code / header family: `B3YP` / `B3Y`
- ROM SHA-256: `0dc54e9f679d2dd65a509e27977eac4c1bd5dc401707b6260b06ccb29fa91b8a`
- Community: `comm-003`
- Evidence corpus only: `saves/cap-00-future-0.sav`, `saves/cap-01-future-1.sav`, `saves/hexdump_and_diffs.txt`, `ghidra/decompiled.c` (298 functions), `ghidra/callgraph.json`, `ghidra/save_related_functions.c`. No third-party game data was used.
- Sample hashes (recomputed in this workspace): `cap-00-future-0.sav` = `5b860119645f8f72fd77e36744d367c7e0361775a6c4620961caf081471ed4b2`, `cap-01-future-1.sav` = `f64477a261f1063b94fca49c965e81776e1b49571439a1c1070f91a7ebdc8216`. Both are 8192 bytes.

> Terminology used throughout: **file offset** = byte offset in the `.sav` EEPROM image. **RAM offset** = byte offset inside the in-RAM buffer that the game reads/writes before the EEPROM byte-order transform (Section 4.3). The two differ per 8-byte block, and confusing them invalidates checksum and field offsets. All field offsets in the tables are given in both forms where they differ.

---

## 1. Executive Summary & Overall Confidence

**Overall confidence: MEDIUM.**

What is proven to a high standard (code + both `.sav` binaries agree, byte-for-byte):

- Physical media is **EEPROM, 8192 bytes (64 Kbit)**, accessed as 1024 blocks of 8 bytes through the serial EEPROM window at `0x0D000000` via DMA3. No SRAM (`0x0E000000`) or Flash command sequence (`0x5555/0x2AAA`) save path exists in the traced corpus.
- Layout is **3 independent save slots of 640 bytes each** (`0x000`, `0x280`, `0x500`), each split into a 32-byte header + 608-byte payload, plus **one global/config block** at `0x780` (32-byte header + 16-byte data at `0x7A0`). Bytes `0x7B0–0x1FFF` are unused and are `0xFF` in both samples.
- The EEPROM driver stores each 8-byte block **byte-reversed** relative to the RAM buffer. This transform was not assumed: it was derived from the driver bit assembly and then proven against known default values (Section 4.3).
- The integrity algorithm is a custom **rotate-left-1-and-add hash** (`h = ROL32(h,1) + byte`, seed `0xAA55A5A5`) implemented in `FUN_0806f1c0`. The seed is not printed in the decompilation (it is an unresolved literal-pool value `_DAT_0806f1dc`); it was recovered by inverting the hash from the stored values and then verified forward on **8 independent regions** (3 slots + 1 global, × 2 files). Every one matches. See the verbatim Python output in Section 4.4.
- All three slots in both captures are **identical blank/default slots** (created by the new-game initialiser). The only difference between the two captures is 5 bytes, all inside the global block: its data field at RAM `+0x00` changed `0xFFFF → 0x0000`, and its header checksum at file `0x788` was recomputed accordingly. This is exactly the mutation span flagged in `PACKET.md` (`0x788–0x78A`, `0x7A6–0x7A7`), and it confirms the global checksum covers the 16-byte global data block and nothing else.
- Boot behaviour on a corrupt global checksum is corroborated by the packet probe: mutating file offset `0x788` (the first stored-checksum byte of the global header) caused the save to be treated as blank and rewritten. That matches the code path in `FUN_080192d8` / `FUN_080002f4` (Section 3.4).

What keeps the overall rating at MEDIUM rather than HIGH:

- The **payload unpacker `0x08019a50`** (called by the slot loader after a successful checksum) has **no body in the corpus** — it is a `func_0x08019a50` call site only, with no `FUN_08019a50` definition among the 298 functions. The pack direction (`FUN_08019958`) is fully mapped, so payload field *positions* are known, but the reverse assignment into live game state cannot be quoted line-by-line.
- The **global-save writer `FUN_08019c80` has no caller in the corpus**, and the ordinary in-game slot-save trigger (the menu/save-point code that would call `FUN_0801969c` during play) is likewise absent: in the traced set `FUN_0801969c` is only reached from the blank-slot creator `FUN_08019b5c`. The trace-guided 298-function corpus simply did not execute those paths. Their absence is reported, not filled in.
- **Absolute RAM mirror addresses are not recoverable** from the supplied decompilation. Every RAM pointer is an unresolved Ghidra placeholder (`_DAT_08019xxxx`, `psRam…`, `uRam…`); the literal-pool values were not exported. Fields are therefore mapped by buffer-relative offset (header `+0x0C`, payload `+0x26`, game-struct `+0x20`, …), which is exact, instead of by a fabricated `0x02xxxxxx`/`0x03xxxxxx` address.
- The **gameplay semantics** (names/meanings) of most payload fields are unknown. Positions, types, writers, default values and observed values are mapped; labels such as health/level/progress are *not* guessed. Both samples contain only default-state slots, so no non-default field value has ever been observed in a `.sav`.

Confidence vocabulary used in the field table: `CONFIRMED_VERIFIED` = code and `.sav` bytes both prove it; `CONFIRMED_STATIC` = decompiled code proves it, no `.sav` observation distinguishes it; `HYPOTHESIS` = plausible inference, explicitly flagged; `UNKNOWN` = position known (or region present) but meaning/writer unresolved.

---

## 2. Physical Media, Slot Geometry & Redundancy

### 2.1 Media

| Property | Value | Evidence |
|---|---|---|
| Kind | EEPROM (`eeprom8k` in the JSON schema vocabulary) | Driver talks to `0x0D000000` (`0xd000000` in `FUN_0807a528`/`FUN_0807a5ec`); `PACKET.md` records `EEPROM 64K`; file size 8192 |
| Size | 8192 bytes = 1024 blocks × 8 bytes | Both `.sav` files are exactly 8192 bytes; driver block index is `(byte_offset >> 3)` in `FUN_08072b44`/`FUN_08072bf0` |
| SDK save tags in ROM | none detected | `PACKET.md`; no ASCII magic was found in either `.sav` (see Section 4.1) |
| Fill / erased byte | `0xFF` | Dominant byte in both files; unused tail `0x7B0–0x1FFF` is all `0xFF` (verified by script) |
| Bus path | EEPROM serial bitstream via DMA3 (`0x040000D4` register block) | `FUN_0807a4a8` programs DMA source/destination/count through pointer-indirect registers and waits on the enable/busy bit; callers pass `0x0D000000` as one endpoint |

There is no second save technology in the corpus: no byte-copy loop targeting `0x0E000000` (SRAM) and no Flash unlock sequence (`0x5555`/`0x2AAA` writes) is associated with any save caller. The two other seed functions in `ghidra/save_related_functions.c`, `FUN_0807a964` and `FUN_0807aaac`, are **false positives** — they are signed/unsigned modulo helpers (they call the division-by-zero trap `func_0x0807a92c`) and never touch the EEPROM window. They are excluded from the save path.

At boot, `FUN_080002f4` calls `func_0x08072abc()`, which sets the EEPROM-ready flag (`*_DAT_08072abc… = 1` via `*_DAT_08072acc`) and calls `FUN_08072b30` → `FUN_0807a460(0x40)`, selecting the `0x40` EEPROM-type parameter block. The driver reads two fields from that block: a `u16` at `+4` used as the exclusive upper bound for block indices (capacity in 8-byte blocks) and a `u8` at `+8` used as the serial address-bit count (read command length = bits+3, write command length = bits+0x43). The numeric contents of the selected block are not in the exported decompilation, so the bit count is not quoted; the capacity it must describe is fixed by the 8192-byte image (1024 blocks). The public read/write wrappers `FUN_08072ae8` / `FUN_08072b0c` refuse to run (return `-1`) while the ready flag is zero.

### 2.2 Geometry

```
0x0000 ┌──────────────────────────────┐
       │ Slot 0 header   (0x20 bytes) │
0x0020 │ Slot 0 payload  (0x260 = 608)│
0x0280 ├──────────────────────────────┤
       │ Slot 1 header   (0x20 bytes) │
0x02A0 │ Slot 1 payload  (0x260 = 608)│
0x0500 ├──────────────────────────────┤
       │ Slot 2 header   (0x20 bytes) │
0x0520 │ Slot 2 payload  (0x260 = 608)│
0x0780 ├──────────────────────────────┤
       │ Global header   (0x20 bytes) │
0x07A0 │ Global data     (0x10 = 16)  │
0x07B0 ├──────────────────────────────┤
       │ Unused — all 0xFF            │
0x2000 └──────────────────────────────┘
```

Slot stride and split are not inferred from the hexdump alone; they are the literal constants in the code:

- Slot base = `slot_index * 0x280`, header length `0x20`, payload length `0x260` — used identically in the saver `FUN_0801969c` (`func_0x08072b0c(param_1 * 0x280, …, 0x20)` then `… + 0x20, …, 0x260`), the loader `FUN_08019754` (same offsets via `func_0x08072ae8`), the blank-slot creator `FUN_08019b5c`, and the slot prober `FUN_080197d0`.
- Global header at `0x780` (length `0x20`) and global data at `0x7A0` (length `0x10`) — used in `FUN_080192d8`, `FUN_08019c1c`, `FUN_08019c80`.
- In RAM the four 32-byte headers (3 slots + global) sit consecutively in one descriptor array inside the boot/global struct: slot descriptors at struct `+0xCC`, `+0xEC`, `+0x10C`, and the global header buffer at struct `+0x12C` (= decimal 300, the pointer passed to `FUN_080192d8` and `FUN_08019c1c` from `FUN_080002f4`). Per-slot status words live separately at struct `+0xDC`, `+0xFC`, `+0x11C` and are **not** stored in the EEPROM image.

### 2.3 Redundancy, counters, selection rule

- **No mirroring and no backup copy exists.** Each slot is written exactly once per save (header block(s), then payload blocks); there is no A/B ping-pong region, no second copy of the global block, and no cross-slot duplication in code or in the image. The fact that all three slots are byte-identical in both captures is because all three hold the same *default* state, not because they mirror each other.
- **Generation/sequence counter:** header RAM `+0x08` (`u32`) is a per-save counter. `FUN_0801969c` updates it on every slot save (increment-style update with an ASCII-digit-flavoured overflow path involving `':'`/`0x3A` — see the honesty note in Section 5), `FUN_08019b5c` resets it to 0 for a blank slot, and `FUN_080197d0` treats values `< 0x65` (101) on a distinct fast path. Observed value in every slot of both samples: `0`. The global header leaves this field at `0xFFFFFFFF` (it is never initialised for the global block; only its checksum word is written).
- **Validity flag:** header RAM `+0x10` (`u32`). `FUN_0801969c` sets it to `1` while saving a real slot; `FUN_08019b5c` writes the slot once through that path and then rewrites it with `+0x08 = 0` and `+0x10 = 0`, so a blank slot on disk carries flag `0`. Observed: `0` in all slots (all blank). The global header again leaves it `0xFFFFFFFF`.
- **Selection rule (boot):** `FUN_08019848` zeroes the three RAM descriptors (`0x60` bytes), probes each slot with `FUN_080197d0`, and records a status per slot: `-1` if the header read or the full load/checksum fails, otherwise `0` or `1` depending on a string comparison of the header buffer (`func_0x0806e918`, body absent from the corpus) and a word at descriptor `+0x14`. `FUN_080002f4` then (a) if the global load failed **and** all three slots report `-1`, creates the global defaults (`FUN_08019c1c`) and three blank slots (`FUN_08019b5c` ×3); (b) independently, re-creates any individual slot whose status, read as unsigned, is `> 1` — in practice the `-1` (invalid) case, since the only other values assigned are `0` and `1`. There is no "pick newest by counter" arbitration between slots anywhere in the corpus; the player-facing choice among slots is outside the traced code.

---

## 3. Save Writer, Reader & Caller-Chain Architecture

### 3.0 How callers were mapped (method, read this first)

Two evidence sources were cross-checked for every edge, because neither is complete alone:

1. **`ghidra/callgraph.json`** (298 nodes) records only a subset of edges. Example of its blind spot: it lists `0x0807a81c` (the verified EEPROM write) with **no callers at all**, and lists `0x08072b44`'s callees as only `0x0806ae84`, `0x08072924`, `0x08072930`.
2. **Textual call sites in `ghidra/decompiled.c`.** Ghidra emits two spellings: `FUN_080xxxxx` for the defining/calling-convention-recovered form and `func_0x080xxxxx` for calls through the unrecovered tail-jump. Searching for `func_0x0807a81c` finds the real call inside `FUN_08072bf0` (line 8698) that the JSON graph missed. Every caller claim below was produced by enumerating *both* spellings, attributing each call site to its enclosing `// 080xxxxxx` function header, and then confirming the edge against the JSON graph where the graph does contain it. Edges found only textually are marked "(textual; absent from callgraph.json)".

A second systematic caveat: many `FUN_` bodies end in `(*UNRECOVERED_JUMPTABLE)(…)` — Ghidra could not recover the Thumb tail-branch, so return values and later arguments are often missing from the printed prototypes (e.g. `FUN_08072b0c` prints one parameter but is called with four). Argument roles below are therefore taken from the *call sites*, which preserve all four registers, not from the broken prototypes.

`_DAT_`/`psRam`/`uRam` symbols are unresolved literal-pool placeholders. Where a function's behaviour depends on such a value (checksum seed, EEPROM type block, string constants), that dependence is stated and the value is either recovered from the `.sav` bytes (seed) or left explicitly unknown.

### 3.1 Low-level hardware I/O driver (EEPROM serial via DMA3)

| Address | Role | Callers (mapped) | Notes |
|---|---|---|---|
| `0x0807a4a8` | DMA3 transfer primitive | `0x0807a528`, `0x0807a5ec` (callgraph + textual) | Programs DMA source (`param_1`), destination (`param_2`) and count/control (`param_3 & 0xFFFF \| 0x80000000`, i.e. enable bit in the high halfword) through pointer-indirect registers consistent with the DMA3 block at `0x040000D4`; saves/clears a DMA control word first and spins while the busy/enable bit (`0x8000` in the high halfword) is set. One endpoint is always `0x0D000000` in its callers. |
| `0x0807a528` | EEPROM read one 64-bit block | `0x0807a74c` (verify-read); also called directly by `0x08072b44` (textual, line 8650; absent from callgraph.json) | Rejects `block >= *(u16*)(typeblock+4)`. Builds a per-bit `u16` array on the stack: command bits `1,1`, then the block address MSB-first (`*(u8*)(typeblock+8)` bits), DMA-out to `0x0D000000` (length bits+3), DMA-in `0x44` halfwords, then reassembles 64 bits MSB-first into four `u16`s stored **backwards** from `dst+6`. |
| `0x0807a5ec` | EEPROM write one 64-bit block | `0x0807a7e4` (callgraph + textual) | Same bound check. Serialises the four source `u16`s MSB-first (64 bits), prepends command `1,0` + address bits and a trailing `0`, DMA-out (length bits+`0x43`), then polls the EEPROM window bit 0 for write-complete with a timer-assisted timeout (counter limit `0x88`, timer registers via `_DAT_0807a6d8`-family pointers), honouring the `param_3` wait flag. |
| `0x0807a74c` | Verify: read block and compare 4×`u16` | `0x0807a81c` (callgraph + textual) | Returns `0x8000` on first mismatching halfword, `0` if all four match. |
| `0x0807a7e4` | Write gate | `0x0807a81c` (callgraph + textual) | Skips the physical write when `*(int*)*_DAT_0807a80c == 0x200` (512) — i.e. a size field of the EEPROM type block gates writing; the exact type-block layout is unresolved, so this is reported as a static gate, not interpreted further. Otherwise forwards to `FUN_0807a5ec(block, src, 0)`. |
| `0x0807a81c` | **Write one block with verify + retry (top of driver)** | `0x08072bf0` (textual, line 8698; callgraph.json wrongly shows no callers) | Up to 3 attempts: `FUN_0807a7e4`, and on success `FUN_0807a74c`; returns the first non-zero error or `0`. This is the write primitive every save ultimately funnels through. |
| `0x0807a460` | EEPROM type select | `0x08072b30` ← `0x08072abc` ← boot `0x080002f4` | `param == 4` / `param == 0x40` / other select among three type-block pointers. Boot uses `0x40` (via `FUN_08072b30`). |
| `0x08072b44` | **Byte-range EEPROM read** `(byte_offset, dst, byte_len, *err)` | `0x08072ae8` (textual; callgraph shows no callers for either) | Takes bus lock (`FUN_08072924`, `FUN_0806ae84(1)`), loops `block = (offset>>3) + i` calling `FUN_0807a528` per 8 bytes, advances `dst += 8`, releases lock (`FUN_08072930`, `FUN_0806ae84(0)`), writes `0`/error to `*err`, returns `0`/`-1`. |
| `0x08072bf0` | **Byte-range EEPROM write** `(byte_offset, src, byte_len, *err)` | `0x08072b0c` (textual) | Mirror of the read: loops calling `FUN_0807a81c` per 8-byte block with the same lock/unlock pairing and error-word protocol (several raw error codes are remapped through unresolved constants before being stored to `*err`). |
| `0x08072ae8` | Public read gate | Slot/global loaders: `0x080192d8`, `0x08019754`, `0x080197d0` (textual) | Returns `-1` immediately if the ready flag (`*_DAT_08072afc`) is 0, else forwards all four arguments to `FUN_08072b44`. (Printed prototype shows one argument due to the unrecovered jump table; call sites prove four.) |
| `0x08072b0c` | Public write gate | Slot/global savers: `0x0801969c`, `0x08019b5c`, `0x08019c1c`, `0x08019c80` (textual) | Same ready-flag gate, forwards to `FUN_08072bf0`. |
| `0x08072ad0` / `0x08072adc` | Lock acquire / release wrappers | Every save/load function in §3.2 (textual) | Thin wrappers over `FUN_08072b3c`/`FUN_08072b40` (empty bodies in the corpus — the real work is in the unrecovered tail target). Called in pairs bracketing each EEPROM transaction. Their inner semantics (interrupt masking vs. DMA mutex) cannot be quoted from the corpus and are not guessed. |
| `0x08072924` / `0x08072930`, `0x0806ae84` | Bus lock/unlock helpers inside the byte-range loops | `0x08072b44`, `0x08072bf0` (callgraph + textual) | `FUN_08072924` thunks to `func_0x08078f24`, `FUN_08072930` to `func_0x080783c8`; `FUN_0806ae84(1/0)` sets/clears a control word and masks bits in a register at `+10`. Bodies of the leaf targets are not usefully recovered; role assigned by position only (`CONFIRMED_STATIC` as lock pairing, semantics `UNKNOWN`). |

Non-save neighbours that must not be confused with the driver: `FUN_0807a42c/430/43c/440` are BIOS SWI wrappers (`software_interrupt` 0x0B/6/0x12/0x11); `FUN_0807a964`/`FUN_0807aaac` are modulo helpers (§2.1); `FUN_0807a85c/860/864` are unrelated thunks (the latter is called by `0x0807c310`, outside the save path).

### 3.2 Serialization, checksum, and save-manager functions

| Address | Role | Callers (mapped) | Behaviour (from decompiled body) |
|---|---|---|---|
| `0x0806f1c0` | **Checksum** `(byte *data, int len) → u32` | `0x080192d8`, `0x0801969c`, `0x08019754`, `0x08019b5c`, `0x08019c1c`, `0x08019c80` (textual; also the single most-referenced save helper) | `h = _DAT_0806f1dc` (seed, unresolved in text; recovered as `0xAA55A5A5` from the binaries, §4); per byte: `h = ROL32(h,1) + byte`. Full formula and proof in §4. |
| `0x08019958` | **Pack** game struct → 608-byte payload buffer | `0x0801969c`, `0x08019b5c` (callgraph + textual) | Copies selected fields from the live game struct (`_DAT_08019a4c`-relative) into the payload buffer (`_DAT_08019a48`-relative) at scrambled offsets, including a 58-byte straight copy `game+0x8C…+0xC5 → payload+0x38…+0x71`. Exact offset map is the basis of the field table (§5). It writes only the offsets listed there; the rest of the payload buffer keeps its previous (zeroed) contents. |
| `0x08019a50` | **Unpack** payload buffer → game struct | `0x08019754` only (textual, line 860) | **No body in the corpus.** Called only after the payload checksum verifies. Its field assignments therefore cannot be quoted; the pack map is the only serialization evidence. |
| `0x080194e0` | Initialise game struct to new-game defaults + zero a 608-byte buffer | `0x08019b5c` only (callgraph + textual) | Writes ~80 default fields into the game struct (e.g. `u16@+0x20 = 250`, `u8@+0x22 = 10`, `u16@+0x28 = 200`, `u8@+0x2A = 7`, `u16@+0x2C = 120`, `u8@+0x2E = 5`, bytes `+0x38…+0x3B = 0xFF`, `u16@+0x4E = 4`, `u32@+0x64 = 1`, `u32@+0x6C = 0xC0`, `u32@+0x70 = 0x3F`), clears struct regions and finally `FUN_0807c954(buf, 0, 0x260)` (memset). These defaults are the ground truth that proves the byte-order transform (§4.3) and most `Observed Values` in §5. |
| `0x0801969c` | **Save slot** `(slot, header_buf)` | `0x08019b5c` only, in the corpus (textual) | If `slot == -1`, returns `-1`. Updates header counter at `+0x08` (see §5), calls `FUN_08019958` (pack), sets `header+0x10 = 1`, computes `header+0x0C = FUN_0806f1c0(payload_buf, 0x260)`, then writes header (`0x20` @ `slot*0x280`) and payload (`0x260` @ `+0x20`) via the gated writer, bracketed by `FUN_08072ad0`/`FUN_08072adc`. |
| `0x08019754` | **Load slot (full)** `(slot, header_buf)` | `0x080197d0` only (callgraph + textual) | Reads header and payload (into `_DAT_080197c0` buffer); if `header+0x0C == FUN_0806f1c0(payload, 0x260)` calls the missing unpacker `func_0x08019a50` and returns `0`, else `-1`. |
| `0x080197d0` | **Probe/validate slot** `(slot, header_buf)` | `0x08019848` ×3 (callgraph + textual) | Reads header only; on counter `< 0x65` returns `0` without touching the payload; otherwise delegates to `FUN_08019754` and, depending on the counter branch, rewrites the header or zeroes the counter. (The tail branches pass through the unrecovered jump table, so the exact return-value wiring of the last two branches is `CONFIRMED_STATIC` for the reads/writes but the final status arithmetic is not quoted beyond what `FUN_08019848` observes.) |
| `0x08019848` | **Probe all slots at boot** `(global_struct)` | Boot `0x080002f4` (textual, line 78) | Zeroes descriptors, runs `FUN_080197d0` for slots 0/1/2, and records status `-1`/`0`/`1` at struct `+0xDC`/`+0xFC`/`+0x11C` (with descriptor `+0x08` as a scratch word on the failure path). Also uses the absent-bodied string compare `func_0x0806e918(header_buf, <unresolved string>)`. |
| `0x08019b5c` | **Create blank slot** `(slot, header_buf)` | Boot `0x080002f4` ×6 (textual, lines 82–94) | Zeroes `header+0x0C/+0x14/+0x08/+0x10`, copies an unresolved constant block into the header via `FUN_0806e8c4` (thunk → `FUN_0806e968` → `func_0x0807cae4`, body not recovered — most consistent with a short string/name copy starting at header `+0`), runs defaults (`FUN_080194e0`) + pack (`FUN_08019958`) + save (`FUN_0801969c`), then resets `header+0x08 = 0`, `header+0x10 = 0`, recomputes the checksum over the payload buffer, and writes header+payload a second time. The second write is what lands on disk for a blank slot. |
| `0x080192d8` | **Load global block** `(global_header_buf = struct+0x12C)` | Boot `0x080002f4` (textual, line 79) | Zeroes a 16-byte scratch, reads global header (`0x780`, `0x20`) and global data (`0x7A0`, `0x10`); on checksum match (`header+0x0C == FUN_0806f1c0(data, 0x10)`) clamps data fields (`i16@+2` → [0,2]; via a `short*` alias: `i16@+0` → [0,5], `i32@+4` → [0,0x100], `i32@+8` → [0,0x100]) and returns `0`, else `-1`. The slew of `func_0x08043b98` calls in this body are no-op stubs in the corpus (`FUN_08043b98` is an empty function) and carry no save semantics. |
| `0x08019c1c` | **Create default global block** `(global_header_buf)` | Boot `0x080002f4` (textual, line 80, only when global load failed and all slots are invalid) | Builds the 16-byte default data (`u16@+0 = <unresolved _DAT_08019c7c>`, `u16@+2 = 1`, `u32@+4 = 0xC0`, `u32@+8 = 0x100`, rest 0), stores its checksum into `header+0x0C`, writes header (`0x780`) + data (`0x7A0`). Note it does **not** clear the rest of the header buffer — which is why the on-disk global header is `0xFF` everywhere except the checksum word (§5). |
| `0x08019c80` | **Save global block** `(global_header_buf)` | **none in the corpus** | Copies two live values (`*_DAT_08019cd0`, `*_DAT_08019cd4` dereferences) into global data `+4` and `+8`, recomputes `header+0x0C`, writes header+data. Exactly the writer needed to explain the `cap-00 → cap-01` global change, but its invoking menu/options code was not traced. |
| `0x080002f4` | Boot / main init (save-relevant excerpt) | entry (called from reset path, outside corpus) | Calls `func_0x08072abc()` (EEPROM identify + ready flag), `FUN_08019848` (probe slots), `FUN_080192d8` (load global), conditionally `FUN_08019c1c` + `FUN_08019b5c`×3 (factory-init), and per-slot `FUN_08019b5c` for any invalid slot. Everything else in this large function (video, audio, game loop) is out of scope. |

Support thunks referenced above: `FUN_0807c954` is a word-optimised `memset` (defined in the corpus); `FUN_08069724` → `FUN_08069d64` → `FUN_0807c954` is the `memset` wrapper used to zero descriptors; `FUN_0806e8c4` → `FUN_0806e968` → `func_0x0807cae4` is an unrecovered copy routine (target body present as `FUN_0807cae4` but reached only through two jump-table thunks; its save-relevant use is the header copy in `FUN_08019b5c`).

### 3.3 Caller chains (end-to-end)

**Chain A — factory init / blank-slot creation (fully traced, matches both samples byte-for-byte):**
`FUN_080002f4` (boot) → `FUN_08019848` (probe; all slots invalid on a blank/corrupt EEPROM) + `FUN_080192d8` returns `-1` → `FUN_08019c1c` (global defaults) and `FUN_08019b5c(slot, desc)` → `FUN_080194e0` (game defaults) → `FUN_08019958` (pack) → `FUN_0801969c` (counter/flag/checksum) → `FUN_08072b0c` → `FUN_08072bf0` → `FUN_0807a81c` → `FUN_0807a7e4` → `FUN_0807a5ec` → `FUN_0807a4a8` (DMA3 → `0x0D000000`), with verify via `FUN_0807a74c` → `FUN_0807a528`. `FUN_08019b5c` then rewrites header+payload with counter/flag zeroed. *RAM fields mutated before flush:* the entire game struct (defaults), the payload buffer (pack), header `+0x08/+0x0C/+0x10`. This chain provably produces the observed image: default payload values (§4.3), header counter 0, flag 0, checksum `0xF5E045D3`.

**Chain B — normal slot save (partially traced):** `… (in-game trigger absent from corpus) …` → `FUN_0801969c(slot, header)` → pack (`FUN_08019958`, which snapshots the *current* game struct fields listed in §5 into the payload buffer) → header counter update, `+0x10 = 1`, checksum → gated EEPROM write (same tail as Chain A). *RAM fields mutated before flush:* payload buffer (all pack offsets), header `+0x08`, `+0x0C`, `+0x10`. No other traced function writes slot payload bytes.

**Chain C — slot load (fully traced except the last step):** menu/boot → `FUN_080197d0` (header probe) → `FUN_08019754` → gated EEPROM read (`FUN_08072ae8` → `FUN_08072b44` → `FUN_0807a528` → `FUN_0807a4a8`) → checksum compare (`FUN_0806f1c0`) → `func_0x08019a50` (unpack, **body missing**). *RAM fields mutated:* header buffer, payload read buffer (`_DAT_080197c0`); game-struct writes happen inside the missing unpacker and are inferred only as the inverse of the pack map.

**Chain D — global load (fully traced):** `FUN_080002f4` → `FUN_080192d8(struct+0x12C)` → gated reads of `0x780`/`0x7A0` → checksum compare → clamps written back into the RAM copy of the global data (`+0`→[0,5] via alias, `+2`→[0,2], `+4`/`+8`→[0,0x100]). No EEPROM write occurs on this path; clamped values reach the EEPROM only on the next global save.

**Chain E — global save (writer traced, trigger absent):** `… (options/settings trigger absent) …` → `FUN_08019c80(header)` → global data `+4`, `+8` refreshed from live globals → checksum → gated write of `0x780`/`0x7A0`. This is the only traced writer that recomputes the global checksum, and therefore the only candidate explanation in the corpus for the observed `cap-00 → cap-01` change (data `+0` already clamped to 0 in RAM by Chain D, then flushed by Chain E — the `+0` part of that explanation is a `HYPOTHESIS`, since `FUN_08019c80` itself writes only `+4`/`+8`).

### 3.4 What the boot code does with a bad checksum (ties to the packet probe)

`FUN_080192d8` returns `-1` if the global header checksum does not match the 16 data bytes. `FUN_080002f4` responds as in §2.3: full factory-init only if every slot is also invalid; otherwise each invalid slot is individually re-blanked. The packet's cold-reload probe (single-byte mutation at file `0x788`, i.e. inside the stored global checksum; save observed rewritten and boot observed blank) is consistent with this code: the mutated global block can no longer validate. The probe's stronger claim ("reverted to blank") involves UI behaviour outside the traced functions and is recorded as probe metadata, not as a code-proven fact.

---

## 4. Magic Signatures & Checksum / Integrity Algorithm

### 4.1 Magic signatures

**There is no magic signature.** No ASCII string, no constant byte pattern, and no SDK tag is stored in the save image: both samples contain no printable run in the active ranges (`PACKET.md`: `ascii_magic_strings: []`), and no save function in the corpus compares any payload/header byte against a constant signature. Validity is established *solely* by (a) the EEPROM read succeeding, (b) the header checksum matching the covered block, and (c) boot-time range clamps. The nearest things to magic, listed to prevent misidentification:

- Header bytes that are `0xFF` (slot header RAM `+0x01…+0x07`, `+0x18…+0x1F`; almost the entire global header) are **uninitialised/stale buffer contents**, not a signature — the writers never set them (slot headers) or never clear them (global header). An emulator or tool must not validate them.
- The checksum **seed** `0xAA55A5A5` (§4.2) is a ROM-side constant. It never appears in the `.sav`.
- `FUN_08019848` string-compares the header buffer against an unresolved constant (`func_0x0806e918(iVar4, uRam08019894)`). Because neither the string nor the compare body is in the corpus, this is recorded as an open question (§6 of the JSON / report §5 notes), **not** as a magic: in both samples header RAM byte `+0` is `0x00` for slots (empty-string-like) and `0xFF` for the global header, and all three slots validate as blank.

### 4.2 Checksum formula (exact)

Decompiled proof, `FUN_0806f1c0` (`ghidra/decompiled.c`, function header at `// 0806f1c0`):

```c
void FUN_0806f1c0(byte *param_1, int param_2)
{
  uVar2 = _DAT_0806f1dc;                 /* seed: literal-pool, unresolved in export */
  for (; param_2 != 0; param_2 = param_2 + -1) {
    if ((uVar2 & 0x80000000) == 0) {
      iVar1 = uVar2 << 1;
    } else {
      iVar1 = uVar2 * 2 + 1;
    }
    uVar2 = iVar1 + (uint)*param_1;
    param_1 = param_1 + 1;
  }
  (*UNRECOVERED_JUMPTABLE)(uVar2);       /* returns uVar2 */
}
```

Restated exactly, over unsigned 32-bit arithmetic:

```
h ← SEED
for each byte b in covered_range (in RAM-buffer order, increasing offset):
    h ← ROL32(h, 1) + b        (mod 2^32)
stored ← h  as u32 little-endian at header RAM +0x0C
```

The `if/else` is precisely a rotate-left by 1: `h*2+1` when the top bit is set re-inserts it at bit 0; plain `h<<1` otherwise. It is **not** a CRC (no polynomial/table), not a plain sum (the rotate makes it position-sensitive), and not byte-swapped: the addition uses the byte value zero-extended, and the stored word is little-endian *in the RAM buffer* (its file bytes are then subject to §4.3).

- **Seed recovery:** `_DAT_0806f1dc` is not exported, so the seed was recovered algebraically. The step `h' = ROL(h,1) + b` is invertible (`h = ROR(h' − b, 1)`), so running the *stored* value backwards through the known covered bytes yields the required seed for each region. All eight regions (3 slots + global, both files) independently yield **`0xAA55A5A5`** — an unmistakably deliberate constant (`AA 55 A5 A5`) — and the forward check with that seed then matches every stored value (§4.4). Confidence: `CONFIRMED_VERIFIED`.
- **Instances:** the identical function/instance pattern is used twice: (1) slot checksum — covers the 608-byte RAM payload, stored at slot-header RAM `+0x0C`; (2) global checksum — covers the 16-byte RAM global data, stored at global-header RAM `+0x0C`. Call sites: `FUN_0801969c`/`FUN_08019754`/`FUN_08019b5c` for slots (length `0x260`), `FUN_080192d8`/`FUN_08019c1c`/`FUN_08019c80` for global (length `0x10`). There is no other checksum, CRC, or integrity field anywhere in the save path.

### 4.3 The EEPROM byte-order transform (prerequisite for any verification)

The checksum and every multi-byte field are defined over the **RAM buffer**, but the `.sav` does not store the RAM buffer linearly. Within **each 8-byte block, the file bytes are the reverse of the RAM bytes**:

```
file[block*8 + i] = ram[block*8 + (7 − i)]      for i in 0..7
```

(The transform is an involution: applying it again restores the RAM image.)

Why this happens, from the driver: `FUN_0807a528` reassembles the 64 serial bits into four `u16`s stored backwards from `dst+6`, and `FUN_0807a5ec` serialises with the complementary stack-reversed bit order; the emulator's EEPROM image records the serial block in wire order. The mechanism detail matters less than the empirical proof, which is independent of it:

- Global data defaults (`FUN_08019c1c`) in RAM little-endian are `SS SS 01 00 C0 00 00 00 | 00 01 00 00 00 00 00 00` (`u16@+2=1`, `u32@+4=0xC0`, `u32@+8=0x100`). Reversing each 8-byte block gives `00 00 00 C0 00 01 SS SS | 00 00 00 00 00 00 01 00`. The files contain exactly `00 00 00 C0 00 01 FF FF | 00 00 00 00 00 00 01 00` (cap-00) and `… 00 01 00 00 | …` (cap-01) — matching with `SS SS = FF FF` then `00 00`. No linear or halfword-swapped interpretation matches.
- Slot payload defaults: pack places `u16 250` at payload RAM `+0x02` and `0xFF` bytes at `+0x04…+0x07`. RAM block 0 is therefore `00 00 FA 00 FF FF FF FF`; reversed, the file must start (at payload file offset) `FF FF FF FF 00 FA 00 00`. Both files do (file `0x20`: `ff ff ff ff 00 fa 00 00`). Likewise payload RAM `+0x26 = 10`, `+0x2C = 200`, `+0x2E = 7`, `+0x30 = 120`, `+0x32 = 5` appear in the file at the reversed positions `0x41=0x0A`, `0x4B=0xC8`, `0x49=0x07`, `0x57=0x78`, `0x55=0x05` — all confirmed.
- A checksum computed over the **raw file bytes without** applying this transform does **not** match (`0x3096329B` vs stored `0xF5E045D3` for slot 0, both files). Any tool that checksums the raw `.sav` will wrongly condemn every valid save.

Consequences for offsets: a RAM offset `r` inside an 8-byte block starting at `B` appears at file offset `B + (7 − (r − B))`. In particular the stored checksum (RAM header `+0x0C`, block `0x08–0x0F`, position 4 within its block) appears at file header offset `0x08` — which is why the packet probe's sensitive byte is file `0x788` (global header `0x780 + 8`), and why a naive reading of the header at file `+0x0C` finds `0x00000000`/`0xFFFFFFFF` instead of a checksum.

### 4.4 Python verification against the real `.sav` files (verbatim output)

Script (run in this workspace; also the reference implementation for §6 repairs):

```python
import struct, hashlib
M = 0xFFFFFFFF
def rol(x): return ((x << 1) | (x >> 31)) & M
def unx(d):  # undo the 8-byte-block reversal: .sav bytes -> RAM image
    out = bytearray()
    for i in range(0, len(d), 8): out += d[i:i+8][::-1]
    return bytes(out)
def cksum(data, seed=0xAA55A5A5):
    h = seed
    for b in data: h = (rol(h) + b) & M
    return h
for name in ["saves/cap-00-future-0.sav", "saves/cap-01-future-1.sav"]:
    d = open(name, 'rb').read()
    print(f"{name} sha256={hashlib.sha256(d).hexdigest()}")
    for slot in range(3):
        base = slot * 0x280
        hdr = unx(d[base:base+0x20]); pay = unx(d[base+0x20:base+0x280])
        stored = struct.unpack_from('<I', hdr, 0xC)[0]; comp = cksum(pay)
        print(f" slot{slot} stored=0x{stored:08x} computed=0x{comp:08x} match={stored==comp} "
              f"ctr={struct.unpack_from('<I', hdr, 8)[0]} validflag={struct.unpack_from('<I', hdr, 16)[0]}")
    hdr = unx(d[0x780:0x7a0]); dat = unx(d[0x7a0:0x7b0])
    stored = struct.unpack_from('<I', hdr, 0xC)[0]; comp = cksum(dat)
    print(f" global stored=0x{stored:08x} computed=0x{comp:08x} match={stored==comp} data_ram={dat.hex(' ')}")
    raw = cksum(d[0x20:0x280])
    print(f" slot0 raw-file-no-untransform computed=0x{raw:08x} "
          f"match={raw == struct.unpack_from('<I', unx(d[0:0x20]), 0xC)[0]}")
```

Observed output (actual run):

```
saves/cap-00-future-0.sav sha256=5b860119645f8f72fd77e36744d367c7e0361775a6c4620961caf081471ed4b2
 slot0 stored=0xf5e045d3 computed=0xf5e045d3 match=True ctr=0 validflag=0
 slot1 stored=0xf5e045d3 computed=0xf5e045d3 match=True ctr=0 validflag=0
 slot2 stored=0xf5e045d3 computed=0xf5e045d3 match=True ctr=0 validflag=0
 global stored=0xa66b0a95 computed=0xa66b0a95 match=True data_ram=ff ff 01 00 c0 00 00 00 00 01 00 00 00 00 00 00
 slot0 raw-file-no-untransform computed=0x3096329b match=False
saves/cap-01-future-1.sav sha256=f64477a261f1063b94fca49c965e81776e1b49571439a1c1070f91a7ebdc8216
 slot0 stored=0xf5e045d3 computed=0xf5e045d3 match=True ctr=0 validflag=0
 slot1 stored=0xf5e045d3 computed=0xf5e045d3 match=True ctr=0 validflag=0
 slot2 stored=0xf5e045d3 computed=0xf5e045d3 match=True ctr=0 validflag=0
 global stored=0xa5abca95 computed=0xa5abca95 match=True data_ram=00 00 01 00 c0 00 00 00 00 01 00
 slot0 raw-file-no-untransform computed=0x3096329b match=False
```

Result: **8/8 checksums verify** (3 slots + 1 global × 2 files), the inter-file delta is fully explained (global data RAM `+0x00`: `FF FF → 00 00`; global stored checksum `0xA66B0A95 → 0xA5ABCA95`; slot regions untouched), and the negative control confirms the §4.3 transform is mandatory. In file bytes, the stored slot checksum appears as `F5 E0 45 D3` at each slot's file `+0x08` (e.g. `0x008`, `0x288`, `0x508`) and the global checksum as `A6 6B 0A 95` (cap-00) / `A5 AB CA 95` (cap-01) at file `0x788`.

---

## 5. Complete Field Map Table

Reading guide: **File Offset** is the `.sav` offset (for slot fields, slot 0 is shown; add `slot*0x280` for slots 1–2). **RAM Offset** is the offset in the RAM buffer the code operates on (slot header buffer, payload buffer, or global buffers). The two are related by the §4.3 per-block reversal; multi-byte fields are little-endian *in RAM*. **RAM Mirror Addr** is `null`/unknown throughout: the corpus exports no literal-pool values, so no honest absolute `0x02…/0x03…` address can be given — buffer identity is stated instead (e.g. "payload buffer `_DAT_08019a48`-relative"). `G+xx` = offset in the live game struct (`_DAT_0801968c`/`_DAT_08019a4c`-relative; the two symbols denote the same struct in different functions). Observed values are identical in both files unless a cap-00→cap-01 difference is shown. Writers/Readers use the function addresses of §3.

| Offset (hex) | Size | Type / Endianness | RAM Mirror Addr | Writers / Callers | Readers | Observed Values in .sav | Confidence | How Mapped & Updated |
|---|---|---|---|---|---|---|---|---|
| File `0x000` (RAM hdr `+0x00`) | 1 | `u8` / byte string start | null (slot header buf) | `0x08019b5c` via `0x0806e8c4` copy | `0x08019848` via `0x0806e918` compare (body absent) | `0x00` (RAM); file byte is reversed-block position, slot hdr file `0x007` = `0x00` | CONFIRMED_STATIC | First byte of the header copy in `FUN_08019b5c`; compared as a string at boot. Content/source constant unresolved — treated as a name/label field start, meaning `UNKNOWN`. |
| File `0x001–0x006` (RAM hdr `+0x01–+0x07`) | 7 | `bytes` | null (slot header buf) | none traced (stale) | none traced | `0xFF` ×7 (RAM and file) | CONFIRMED_VERIFIED | Never written by any traced writer; retains erased EEPROM content. Must not be validated. Presumed remainder of the header copy/string area — `HYPOTHESIS` for that interpretation only. |
| File `0x008` (RAM hdr `+0x08`) | 4 | `u32_le` (in RAM) | null (slot header buf `+0x08`) | `0x0801969c` (increment-style update), `0x08019b5c` (reset 0) | `0x080197d0` (`< 0x65` test) | RAM `0x00000000`; file bytes `F5…` here are the *checksum* (next row) due to block reversal — see note below table | CONFIRMED_STATIC | Save counter/sequence. Updated on each slot save; blank slots reset to 0. Exact increment arithmetic involves an unresolved string buffer (`_DAT_080196c8`, `':'` check) and is not quoted beyond "incremented, reset to 0 when blank". |
| File `0x008–0x00B` bytes (RAM hdr `+0x0C`) | 4 | `u32_le` (in RAM) | null (slot header buf `+0x0C`) | `0x0801969c`, `0x08019b5c` | `0x08019754`, `0x080197d0` path | RAM value `0xF5E045D3`, file bytes `F5 E0 45 D3` at `0x008` | CONFIRMED_VERIFIED | **Slot payload checksum** (§4.2) over RAM payload `0x260` bytes. Recomputed on every save after packing; verified 6/6 (3 slots × 2 files). |
| File `0x00C` (RAM hdr `+0x10`) | 4 | `u32_le` (in RAM) | null (slot header buf `+0x10`) | `0x0801969c` (=1), `0x08019b5c` (=0 final) | boot/status logic via `0x08019848` descriptors | `0` (blank) in all slots, both files | CONFIRMED_VERIFIED | Occupied/valid flag: 1 during a real save, rewritten to 0 for a blank slot. File `+0x0C` reads 0 because of the block reversal (RAM `+0x10` block starts at file `0x010` reversed; value 0 in either view). |
| File `0x010` (RAM hdr `+0x14`) | 4 | `u32_le` (in RAM) | null (slot header buf `+0x14`) | `0x08019b5c` (=0) | `0x08019848` (`descriptor+0x14` via struct `+0xE0`-family check) | `0` in all slots | CONFIRMED_STATIC | Zeroed for blank slots; consulted (with the string compare) when `FUN_08019848` assigns status 0 vs 1. Meaning `UNKNOWN`. |
| File `0x014–0x017` (RAM hdr `+0x18–+0x1B` via reversal) | 4 | `bytes` | null | none traced | none traced | `0xFF` (as RAM `+0x18…+0x1F` group) | CONFIRMED_VERIFIED | Uninitialised header tail (with next row). |
| File `0x018–0x01F` (RAM hdr `+0x18–+0x1F`) | 8 | `bytes` | null (slot header buf) | none traced (stale) | none traced | `0xFF` ×8 | CONFIRMED_VERIFIED | Never written by traced code; erased content carried through header writes. Must not be validated. |
| File `0x020` (Payload RAM `+0x00`) | 2 | `u16_le` (RAM) | null (payload buf); source `G+0x34` | `0x08019958` (pack) | `0x08019a50` (unpack, body absent) | RAM `0x0000` (file block `FF FF FF FF 00 FA 00 00` reversed) | CONFIRMED_STATIC | Pack: `payload_u16[0] = game_u16(G+0x34)`. Default (`FUN_080194e0`) `G+0x34 = 0`. Gameplay meaning `UNKNOWN`. |
| Payload RAM `+0x02` (file `0x025` byte `0xFA`) | 2 | `u16_le` (RAM) | null (payload buf); source `G+0x20` | `0x08019958` | `0x08019a50` (absent) | RAM `250` (`0x00FA`) both files | CONFIRMED_VERIFIED | Pack: `payload_u16[1] = game_u16(G+0x20)`; default 250 proves transform + pack simultaneously. Meaning `UNKNOWN` (a tuned default, likely a stat/parameter — not named). |
| Payload RAM `+0x04` | 4 | `bytes` (4×`u8`) | null (payload buf); source `G+0x38…+0x3B` | `0x08019958` | `0x08019a50` (absent) | `FF FF FF FF` both files | CONFIRMED_VERIFIED | Pack copies `G+0x38,+0x39,+0x3A,+0x3B` byte-wise to payload `+0x04…+0x07`; defaults set all four to `0xFF` (`FUN_080194e0`). Sentinel-like (`-1` bytes); meaning `UNKNOWN`. |
| Payload RAM `+0x08` | 4 | `bytes` (4×`u8`) | null (payload buf); source `G+0x3C…+0x3F` | `0x08019958` | `0x08019a50` (absent) | `00 00 00 00` | CONFIRMED_STATIC | Pack copies `G+0x3C…+0x3F` to payload `+0x08…+0x0B`; defaults 0. Meaning `UNKNOWN`. |
| Payload RAM `+0x0C` | 3 | `bytes` | null (payload buf) | none in pack map (retains zeroed buffer) | none traced | `00 00 00` | CONFIRMED_STATIC | Gap in the pack map between the `+0x0B` copy and the `+0x0F` copy; zero because `FUN_080194e0` zeroes the 608-byte buffer. Meaning `UNKNOWN`. |
| Payload RAM `+0x0F` | 1 | `u8` | null (payload buf); source `G+0x45` | `0x08019958` | `0x08019a50` (absent) | `0x00` | CONFIRMED_STATIC | Pack: `payload[0x0F] = game_u8(G+0x45)`; default 0. Meaning `UNKNOWN`. |
| Payload RAM `+0x10–+0x17` | 8 | `bytes` | null (payload buf) | none in pack map | none traced | all `0x00` | CONFIRMED_STATIC | Pack-map gap; zero-filled buffer region. Meaning `UNKNOWN`. |
| Payload RAM `+0x18` | 8 | `bytes` (8×`u8`) | null (payload buf); source `G+0x14…+0x1B` | `0x08019958` | `0x08019a50` (absent) | all `0x00` | CONFIRMED_STATIC | Pack copies `G+0x14…+0x1B` to payload `+0x18,+0x19,+0x1A,+0x1B,+0x1C,+0x1D,+0x1F,+0x20` (note: source bytes interleaved with the `u16` copies below in the code, destinations as listed in §3.2). Defaults 0. Meaning `UNKNOWN`. |
| Payload RAM `+0x1F–+0x21` (see note) | 3 | `u8` ×3 | null (payload buf); source `G+0x1A…+0x1C` | `0x08019958` | `0x08019a50` (absent) | `0x00` each | CONFIRMED_STATIC | Continuation of the byte-copy group above (`+0x1F=G+0x1A`, `+0x20=G+0x1B`, `+0x21=G+0x1C` in code order). Overlaps the previous row's destination list by design of the decompiled assignments; the table lists each payload byte once here to avoid double-counting `+0x18…+0x1E`. Meaning `UNKNOWN`. |
| Payload RAM `+0x22` | 1 | `u8` (constant) | null (payload buf) | `0x08019958` (writes literal 0) | `0x08019a50` (absent) | `0x00` | CONFIRMED_STATIC | Pack explicitly stores 0 at payload byte `+0x22` (`*(payload+0x11 as u16*) byte`). Reserved/padding byte. |
| Payload RAM `+0x23–+0x25` | 3 | `bytes` | null (payload buf) | none in pack map | none traced | `00 00 00` | CONFIRMED_STATIC | Pack-map gap before the `u16` group. Meaning `UNKNOWN`. |
| Payload RAM `+0x26` | 2 | `u16_le` (zero-extended `u8`) | null (payload buf); source `G+0x22` | `0x08019958` | `0x08019a50` (absent) | RAM `10` (file byte `0x0A` at `0x041`) | CONFIRMED_VERIFIED | Pack: `payload_u16[0x13] = (u16)game_u8(G+0x22)`; default 10. Meaning `UNKNOWN`. |
| Payload RAM `+0x28` | 2 | `u16_le` | null (payload buf); source `G+0x24` | `0x08019958` | `0x08019a50` (absent) | `0` | CONFIRMED_STATIC | Pack: `payload_u16[0x14] = game_u16(G+0x24)`; default 0. Meaning `UNKNOWN`. |
| Payload RAM `+0x2A` | 2 | `u16_le` (zero-extended `u8`) | null (payload buf); source `G+0x26` | `0x08019958` | `0x08019a50` (absent) | `0` | CONFIRMED_STATIC | Pack: `payload_u16[0x15] = (u16)game_u8(G+0x26)`; default 0. Meaning `UNKNOWN`. |
| Payload RAM `+0x2C` | 2 | `u16_le` | null (payload buf); source `G+0x28` | `0x08019958` | `0x08019a50` (absent) | RAM `200` (`0x00C8`; file byte `0xC8` at `0x04B`) | CONFIRMED_VERIFIED | Pack: `payload_u16[0x16] = game_u16(G+0x28)`; default 200. Meaning `UNKNOWN`. |
| Payload RAM `+0x2E` | 2 | `u16_le` (zero-extended `u8`) | null (payload buf); source `G+0x2A` | `0x08019958` | `0x08019a50` (absent) | RAM `7` (file byte at `0x049`) | CONFIRMED_VERIFIED | Pack: `payload_u16[0x17] = (u16)game_u8(G+0x2A)`; default 7. Meaning `UNKNOWN`. |
| Payload RAM `+0x30` | 2 | `u16_le` | null (payload buf); source `G+0x2C` | `0x08019958` | `0x08019a50` (absent) | RAM `120` (`0x0078`; file byte `0x78` at `0x057`) | CONFIRMED_VERIFIED | Pack: `payload_u16[0x18] = game_u16(G+0x2C)`; default 120. Meaning `UNKNOWN`. |
| Payload RAM `+0x32` | 2 | `u16_le` (zero-extended `u8`) | null (payload buf); source `G+0x2E` | `0x08019958` | `0x08019a50` (absent) | RAM `5` (file byte at `0x055`) | CONFIRMED_VERIFIED | Pack: `payload_u16[0x19] = (u16)game_u8(G+0x2E)`; default 5. Meaning `UNKNOWN`. |
| Payload RAM `+0x34` | 2 | `u16_le` | null (payload buf); source `G+0x30` | `0x08019958` | `0x08019a50` (absent) | `0` | CONFIRMED_STATIC | Pack: `payload_u16[0x1A] = game_u16(G+0x30)`; default 0. Meaning `UNKNOWN`. |
| Payload RAM `+0x36` | 2 | `u16_le` (zero-extended `u8`) | null (payload buf); source `G+0x32` | `0x08019958` | `0x08019a50` (absent) | `0` | CONFIRMED_STATIC | Pack: `payload_u16[0x1B] = (u16)game_u8(G+0x32)`; default 0. Meaning `UNKNOWN`. |
| Payload RAM `+0x38` | 58 | `bytes` | null (payload buf); source `G+0x8C…+0xC5` | `0x08019958` (loop copy) | `0x08019a50` (absent) | all `0x00` (58 bytes) in both files | CONFIRMED_STATIC | Pack loop: `payload[0x38+i] = game[0x8C+i]` for `i < 0x3A`. Largest single payload field; defaults zero it (struct clear in `FUN_080194e0`). Internal subdivision `UNKNOWN` — prime fuzzing territory (§6). |
| Payload RAM `+0x72` | 4 | `bytes` | null (payload buf) | none in pack map | none traced | `00 00 00 00` | CONFIRMED_STATIC | Pack-map gap between the 58-byte copy (ends `+0x71`) and the `u16` at `+0x76`. Meaning `UNKNOWN`. |
| Payload RAM `+0x76` | 2 | `u16_le` | null (payload buf); source `G+0x36` | `0x08019958` | `0x08019a50` (absent) | `0` | CONFIRMED_STATIC | Pack: `payload_u16[0x3B] = game_u16(G+0x36)`; default 0. Meaning `UNKNOWN`. |
| Payload RAM `+0x78–+0x25F` | 488 | `bytes` | null (payload buf) | none in pack map (zeroed buffer only) | `0x0806f1c0` (checksum covers it) | all `0x00` in both files | CONFIRMED_VERIFIED | Never written by the packer; zero in every observed slot, yet fully covered by the checksum (so corruption here still invalidates the slot). Reserved/unused payload tail. Any future format extension would live here. |
| File `0x780` (Global hdr RAM `+0x00–+0x07`) | 8 | `bytes` | null (global header buf, struct `+0x12C`) | none traced (stale) | `0x080192d8` (reads, ignores) | `FF` ×8 | CONFIRMED_VERIFIED | Global header buffer is never initialised; only `+0x0C` is ever written. Erased content. |
| File `0x788–0x78B` (Global hdr RAM `+0x0C`) | 4 | `u32_le` (in RAM) | null (global header buf `+0x0C`) | `0x08019c1c`, `0x08019c80` | `0x080192d8` | cap-00 RAM `0xA66B0A95` (file `A6 6B 0A 95`); cap-01 RAM `0xA5ABCA95` (file `A5 AB CA 95`) | CONFIRMED_VERIFIED | **Global data checksum** (§4.2) over the 16-byte RAM global data. The packet probe byte `0x788` is its first file byte. Verified 2/2, delta explained. |
| File `0x78C–0x79F` (Global hdr RAM `+0x08`, `+0x10–+0x1F`) | 20 | `bytes` | null (global header buf) | none traced (stale) | `0x080192d8` (reads header, uses only `+0x0C`) | `FF` ×20 (includes RAM counter `+0x08` = `0xFFFFFFFF` and flag `+0x10` = `0xFFFFFFFF`) | CONFIRMED_VERIFIED | Counter/flag fields exist in the shared header layout but are meaningless for the global block; never written. Do not interpret the global `0xFFFFFFFF` counter as a generation value. |
| File `0x7A0` (Global data RAM `+0x00`) | 2 | `i16_le` (RAM) | null (global data buf) | `0x08019c1c` (default from unresolved const); in-RAM clamp by `0x080192d8`; flush by `0x08019c80` | `0x080192d8` (clamp [0,5] via `short*` alias) | cap-00 RAM `-1` (`FF FF`); cap-01 RAM `0` | CONFIRMED_VERIFIED (values) / HYPOTHESIS (history) | Small-range setting (clamped 0–5 on load). Cap-00 stores the pre-clamp sentinel `-1`; cap-01 stores 0. Explanation that Chain D clamped the RAM copy to 0 and Chain E later flushed it is a `HYPOTHESIS` (the `+0` writer on the save path is not in `FUN_08019c80`'s body). Semantic name `UNKNOWN` (0–5 range only). |
| Global data RAM `+0x02` (file `0x7A5` area) | 2 | `i16_le` (RAM) | null (global data buf) | `0x08019c1c` (=1) | `0x080192d8` (clamp [0,2]) | `1` in both files | CONFIRMED_VERIFIED | Small-range setting (0–2). Default 1. Semantic name `UNKNOWN`. |
| Global data RAM `+0x04` (file `0x7A3` byte `0xC0`) | 4 | `i32_le` (RAM) | null (global data buf) | `0x08019c1c` (=`0xC0`), `0x08019c80` (refresh from live global) | `0x080192d8` (clamp [0,0x100]) | `192` (`0xC0`) in both files | CONFIRMED_VERIFIED | Mid-range setting (0–256). Default and observed 192. Semantic name `UNKNOWN`. |
| Global data RAM `+0x08` | 4 | `i32_le` (RAM) | null (global data buf) | `0x08019c1c` (=`0x100`), `0x08019c80` (refresh from live global) | `0x080192d8` (clamp [0,0x100]) | `256` (`0x100`; file byte `0x01` at `0x7AE` region) in both files | CONFIRMED_VERIFIED | Mid-range setting (0–256). Default and observed 256 (at clamp maximum). Semantic name `UNKNOWN`. |
| Global data RAM `+0x0C` | 4 | `u32_le` (RAM) | null (global data buf) | `0x08019c1c` (zero via buffer clear) | none traced (checksum covers it) | `0` in both files | CONFIRMED_STATIC | Unused tail of the 16-byte global data; still checksum-covered. |
| File `0x7B0–0x1FFF` | 6224 | `bytes` | — (no RAM mirror) | none | none | all `0xFF` in both files (verified) | CONFIRMED_VERIFIED | Beyond the highest written EEPROM offset (`0x7B0`). No traced function reads or writes here. Erased/unused EEPROM space. |

Notes on the table:

1. **Slot-header file offsets are given for slot 0.** Because of the §4.3 reversal, the *file* positions of the counter, checksum and flag inside each 32-byte header are: counter RAM `+0x08` ↔ file bytes `0x0B,0x0A,0x09,0x08` within the block (value `0` in samples, so indistinguishable), checksum RAM `+0x0C` ↔ file `+0x08…+0x0B` in file order `F5 E0 45 D3`, flag RAM `+0x10` ↔ file `+0x17…+0x10` reversed block (value 0). Tools should operate on the un-reversed RAM image and re-reverse on write (§6 gives the exact procedure); patching "file offset `0x0C`" directly corrupts the header.
2. The payload byte-copy group (`+0x18…+0x22`) is transcribed in code order in the `FUN_08019958` row text; the decompiled assignments interleave byte and halfword stores to the same buffer, and the table rows for `+0x18` and `+0x1F–+0x21` together enumerate each destination byte exactly once. Any byte in `+0x18…+0x22` not explicitly listed takes the value stated in its row group (all observed `0`).
3. Game-struct default offsets that are **not** packed (e.g. `G+0x4E=4`, `G+0x64=1`, `G+0x6C=0xC0`, `G+0x70=0x3F`, the `G+0x168…` arrays cleared in `FUN_080194e0`) never reach the EEPROM. They are live-state initialisation only and are deliberately absent from the field map; a tool must not expect them at any file offset.
4. No field in either sample takes a non-default value except global data `+0x00`. Every "Observed Values" entry is therefore simultaneously the default value; the table says so where `FUN_080194e0`/`FUN_08019c1c` proves the default.

---

## 6. Save Fuzzing & Counterfactual Verification Plan

**Corpus limitation, stated plainly:** `states/` is empty for this packet (0 paired save states), so the plan below is written against the `.sav` files plus a fresh emulator boot (as in the packet's cold-reload probe), not against a supplied `.ss`. Each test: mutate the `.sav`, boot/reload, and record (a) whether the slot/global still validates, (b) the observable UI/game effect, (c) the RAM payload/header after load if a debugger is available. Predictions marked **[code]** follow directly from §3; predictions marked **[probe]** extrapolate the packet probe; anything else is a genuine open prediction to be measured, not asserted.

**Mandatory checksum-repair procedure** (needed by every test that must still validate): work on the RAM image, never on raw file bytes.

```
1. ram = unreverse_each_8byte_block(sav_bytes)          # §4.3 transform
2. edit ram at RAM offsets (header/payload/global as in §5)
3. if payload edited: ram[slot_hdr+0x0C .. +0x10] = LE32( rol_add_checksum(ram[slot_payload .. +0x260], seed=0xAA55A5A5) )
   if global data edited: ram[global_hdr+0x0C ..] = LE32( rol_add_checksum(ram[0x7A0 .. +0x10], seed=0xAA55A5A5) )
   (file offsets for the RAM image are the linear ones: slot s payload RAM starts at s*0x280+0x20 in the un-reversed image)
4. sav_bytes = unreverse_each_8byte_block(ram)          # same operation, it is an involution
5. write sav_bytes (8192 bytes, tail beyond 0x7B0 left as 0xFF)
```

Tests that intentionally break integrity skip step 3. A repair is proven correct *before* booting by re-running the §4.4 verifier on the mutated file (all `match=True` required).

| # | Target (file → RAM) | Mutation | Checksum repair? | Predicted observable effect |
|---|---|---|---|---|
| F1 | Global checksum, file `0x788` (RAM gbl hdr `+0x0C` low byte) | Flip one bit (`A6→A7` on cap-00), no repair | No | **[code+probe]** Global load fails (`FUN_080192d8` → `-1`). With slots valid, boot proceeds without factory-init; packet probe additionally observed blank-boot + save rewrite. Record whether the global block is rewritten (expect a later `FUN_08019c80` flush to restore a valid checksum over the *clamped* data, changing global data `+0x00` to `0` if it was `-1`). Control: repair the checksum instead and confirm normal boot. |
| F2 | Slot 0 checksum, file `0x008` (RAM slot0 hdr `+0x0C`) | Flip one bit, no repair; slots 1–2 untouched | No | **[code]** `FUN_080197d0(0)` → full load → checksum mismatch → status `-1` → boot re-blanks slot 0 only (`FUN_08019b5c(0, …)`), slots 1–2 survive. Observable: slot 0 returns to defaults (verify file afterwards: slot 0 checksum back to `0xF5E045D3`, counter/flag 0), other slots byte-identical. |
| F3 | Slot 1 payload tail, RAM payload `+0x100` (file: block-reverse to slot1 file `0x2A0+…`) | Set one byte `0x00→0x01`, no repair | No | **[code]** Same invalidation as F2 but for slot 1, proving the checksum covers the never-written payload tail (`+0x78…+0x25F`). If the slot *survives*, the covered-range claim is falsified — this is the sharpest falsification test in the plan. |
| F4 | Same byte as F3 | `0x00→0x01`, **with** repair | Yes | **[code]** Slot validates and loads. No gameplay change is predicted (tail is unused by the packer); any visible change would reveal a reader outside the pack/unpack map (e.g. inside the missing unpacker). Record UI/state verbatim. |
| F5 | Slot 0 valid flag, RAM hdr `+0x10`: `0→1` | Set flag on a blank slot, repair not applicable (header not checksummed — confirm this!) | No (header bytes are outside both covered ranges) | **[code]** Header-only edit must *not* invalidate the slot (no checksum covers the header). Prediction: boot now treats slot 0 as occupied/real (`FUN_08019848` status path) while its payload is still defaults. Observable: save-select UI shows slot 0 as an existing game. If instead the slot is rejected, a header validation beyond the corpus exists. |
| F6 | Slot 0 counter, RAM hdr `+0x08`: `0→1`, then `0→0x65` (101), then `0→0x64` (100) | Three separate files | No | **[code]** `< 0x65` takes the header-only fast path in `FUN_080197d0` (payload not loaded at probe time); at/above the threshold the full-load branch runs. Observable discriminator: with counter `101` and a *deliberately* corrupted payload checksum, F6 predicts different boot handling than with counter `100`. Measures the counter semantics the corpus leaves ambiguous. |
| F7 | Payload defaults, RAM payload `+0x02` (`250→251`), `+0x26` (`10→11`), `+0x2C` (`200→201`), `+0x30` (`120→121`) — one file each | +1 each, with repair | Yes | **[open]** Each slot must still validate and load via the missing unpacker into `G+0x20/+0x22/+0x28/+0x2C` respectively. No semantic prediction is made (meanings unknown); the measurement *is* the semantics probe: record any change in stats, timers, positions, or menus on load. A crash/hang on any of them indicates the unpacker range-checks that field. |
| F8 | Payload sentinel bytes, RAM payload `+0x04…+0x07` (`FF FF FF FF → 00 00 00 00`) | With repair | Yes | **[open]** Tests whether the `-1` sentinels (from `G+0x38…+0x3B`) gate any "empty/none" logic after unpack. Record load success and any newly-appearing entries/objects. |
| F9 | Payload 58-byte block, RAM payload `+0x38…+0x71` | Walk a single `0x01` byte across all 58 positions (58 files, scripted), with repair | Yes | **[open]** Systematic semantics sweep of the `G+0x8C…+0xC5` copy region — the largest unknown field. Any position producing a visible/RAM change subdivides the block; positions with no effect are candidates for flags/counters packed at other widths. Automate with the §4.4 verifier as the pre-boot gate. |
| F10 | Global settings ranges: RAM gbl data `+0x00` (`0→5`, `0→6`, `0→-1`), `+0x02` (`1→2`, `1→3`), `+0x04` (`192→256`, `192→257` low-byte edit), `+0x08` (`256→0`) — one file each | With global repair | Yes | **[code]** Out-of-range values must be clamped on load to [0,5]/[0,2]/[0,256]/[0,256] respectively in the RAM copy (`FUN_080192d8`), without invalidating the block. Observable: the corresponding settings UI (whichever screens show 0–5 / 0–2 / 0–256 values) displays the clamped value, and a subsequent global save persists the clamped, not the mutated, value. In-range edits should persist verbatim. This test also identifies the settings semantics by which UI control moves. |
| F11 | Global data `+0x00` history test: start from cap-00 (`-1`), boot once, save global via any settings change, dump `.sav` | No direct mutation | n/a | **[hypothesis test]** Predicts (Chain D+E hypothesis, §5) the flushed value is `0` (post-clamp), reproducing cap-01 exactly, including checksum `0xA5ABCA95`. If the flushed value is `-1` again, the hypothesis is falsified and the `+0` writer lies elsewhere. |
| F12 | Unused tail, file `0x7B0`, `0x1000`, `0x1FFF` | `FF→00`, no repair | No | **[code]** No effect whatsoever predicted (no reader, no checksum coverage). Any boot difference falsifies the geometry claim. |
| F13 | Header string byte, RAM slot0 hdr `+0x00` (`0x00→0x41` 'A') and bytes `+0x01…` | No repair (header uncovered) | No | **[open]** Tests the unresolved `FUN_08019848` string compare: if boot status for slot 0 flips (slot hidden/rejected/re-blanked), the header start is a validated label; if nothing changes, the compare is cosmetic (e.g. display name). Record save-select rendering of slot 0. |
| F14 | Cross-slot transplant: copy slot 0 header+payload (file `0x000–0x27F`) over slot 2 (`0x500–0x77F`) on cap-00 | Whole-block copy (transform-safe, since both slots share geometry) | No (checksums travel with the payload) | **[code]** Both slots must validate (checksums are position-independent — the hash has no slot salt). Observable: two identical blank slots offered. A rejection would reveal per-slot binding outside the corpus. |

General counterfactual discipline for every test: (i) keep an unmutated control boot; (ii) change exactly one variable per file (F9's walk is one *position* per file); (iii) verify the mutated file with §4.4 *before* booting so "game rejected it" is never confused with "repair script broke it"; (iv) after booting, re-dump the `.sav` — the game's own rewrite (or refusal to rewrite) is itself the primary evidence for F1/F2/F5/F11; (v) record negative results: a predicted invalidation that does *not* happen falsifies the corresponding §3/§4 claim and outranks any positive confirmation.

---

*End of report. Companion machine-readable deliverable: `save-format.json` (schema `gbakit-save-research/1`). Open questions are enumerated there and cross-referenced in §1/§5 above: the missing unpacker body (`0x08019a50`), the missing string-compare body and constant (`0x0806e918`), the absent in-game save trigger and global-save caller, all absolute RAM mirror addresses, the EEPROM type-block numeric fields, the exact counter-increment arithmetic in `FUN_0801969c`, and the gameplay semantics of every payload/global field.*

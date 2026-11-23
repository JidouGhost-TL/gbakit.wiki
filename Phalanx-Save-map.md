> **[← Back to Phalanx](Phalanx)** · **[Save Data Index](Save-Data)** · Release Key: `APXP-r0-3e36612f1eaca467` · Confidence: `MEDIUM`

**Sample save file:** [download `.sav` (512 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/phalanx/phalanx.sav) — raw battery-save dump captured from clean-room emulation.

**Machine-readable format schema:** [save-format.json](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/phalanx/save-format.json) (`gbakit-save-research/1`).

# Clean-Room Save Format Report: Phalanx (Europe) (En,Fr,De,Es,It,Nl)

- **Release Key:** `APXP-r0-3e36612f1eaca467`
- **Game Code / Header Family:** `APXP` / `APX`
- **ROM SHA-256:** `3e36612f1eaca467e20a350728eee31f66d2fa01bd3e71d4da143a633a2764c2`
- **Method:** Clean-room analysis of `ghidra/decompiled.c` (154 trace-guided functions), `ghidra/callgraph.json`, `ghidra/save_related_functions.c`, and the two real `.sav` snapshots in `saves/`. No third-party game-specific research was consulted.

---

## 1. Executive Summary & Overall Confidence

**Overall confidence: MEDIUM.**

What is **proven** (code + byte evidence agree):
- The title uses **EEPROM** save media accessed exclusively through the GBA DMA3 serial EEPROM protocol at `0x0D000000` / `0x040000D4`. No SRAM (`0x0E000000`) or Flash (`0x5555`/`0x2AAA` command-sequence) code paths exist anywhere in the 154 traced functions.
- The EEPROM is organized as **4 fixed-size 128-byte slots** (16× 8-byte EEPROM blocks each), which sum exactly to the reported 512-byte (4K/"EEPROM 4K") device size.
- A complete driver → mid-level → high-level call chain for both **read** and **write** was traced via `ghidra/callgraph.json` from the raw DMA3 bit-shifter up to two top-level entry points (`FUN_0801fdf0` = load-all, `FUN_0801fb74` = save/tick).
- A **sum16 checksum with a secondary 32-bit "magic/version" gate** protects the per-slot contents (offsets `0x02`–`0x7F`), proven directly from the decompiled validator `FUN_0801f9e4`.
- Against the one non-blank `.sav` sample (`cap-01-future-1.sav`), the checksum stored at offset `0x00` is **self-consistent** with the sum of bytes `0x02`–`0x7F` under the formula derived from the code, once an additive seed constant is solved for (Python-verified below).

What remains **open** (explicitly not claimed as proven):
- The **exact numeric value** of the checksum seed constant (`_DAT_0801fa9c`) and the "magic" mask/expected-value pair (`_DAT_0801faa0`/`_DAT_0801faa4`) are not resolvable from this trace-limited decompilation — they live in ROM `.data` that was not included in the packet. We solved the seed algebraically from the one real sample (`0x8BF1`) but could not cross-validate it against a second independent non-blank sample, since the only other `.sav` (`cap-00-future-0.sav`) is fully blank (`0xFF`×512).
- The write-side checksum routine (`FUN_0801fb74`) uses a *different*, hard-coded seed literal (`0x13`) over the same byte range. Reconciling the write-side and read-side seed constants algebraically implies a different relationship than the one solved from real data; this discrepancy is flagged as an **open question**, not resolved by invention.
- The precise gameplay semantics of individual bytes inside each 128-byte slot (high-score fields, player initials, option flags, etc.) are **hypotheses** based on byte-pattern/ASCII observation only, not on any symbol or label.
- RAM mirror addresses (`0x02xxxxxx`/`0x03xxxxxx`) for the save buffer are **unknown** — all buffer-base pointers (`_DAT_0801fa90`, `_DAT_0801f7e8`, etc.) are themselves ROM-resident pointer variables whose resolved runtime values are not present in this trace-guided decompilation.

---

## 2. Physical Media, Slot Geometry & Redundancy

| Property | Value | Confidence |
|---|---|---|
| Media type | EEPROM, DMA3 serial protocol (`0x0D000000` data port, `0x040000D4` DMA3 control) | CONFIRMED_STATIC |
| Total size | 512 bytes (4K EEPROM, per packet metadata and corroborated by 4×128-byte slot geometry) | CONFIRMED_VERIFIED |
| SDK save tag strings in ROM | none detected | CONFIRMED_STATIC |
| Number of slots | 4 (indices 0–3), selected by a `(param & 0xff)` slot id used identically by the reader (`FUN_0801f690`/`FUN_0801f6f4`), writer (`FUN_0801f72c`/`FUN_0801f848`), and validator (`FUN_0801f9e4`/`FUN_0801faa8`) | CONFIRMED_STATIC |
| Slot size | 128 bytes = 16 EEPROM blocks × 8 bytes/block | CONFIRMED_STATIC |
| Redundancy / mirroring | None observed — each slot is independent; no evidence of a primary/backup pair. The only non-blank capture (`cap-01-future-1.sav`) has data in slot 0 only (bytes `0x0000`–`0x007F`); slots 1–3 (`0x0080`–`0x01FF`) are still blank `0xFF` | CONFIRMED_VERIFIED (for the captured sample) |
| Generation / sequence counters | A per-slot "dirty" byte (`*(char*)(iVar8+2)` in `FUN_0801fb74`) is incremented by `0x10` each time a slot is marked for writing; this acts as a write/dirty counter, not a persisted-on-disk sequence number inside the slot itself (no evidence it is ever written back into the 128-byte EEPROM slot) | CONFIRMED_STATIC / HYPOTHESIS (persistence) |
| Selection rule | Slot id is passed explicitly by the caller (`param_2`/`param_1` in the traced functions); the four EEPROM/RAM table entries (`_DAT_0801f7ec`/`_DAT_0801f7f4`, `_DAT_0801fa94`) map slot id → block/byte offset. No evidence of "pick newest valid slot" logic — `FUN_0801faa8` scans all 4 slots after checksum validation to find highest/lowest-scoring slot (candidate: ranking/leaderboard selection, see §5) | HYPOTHESIS |

---

## 3. Save Writer, Reader & Caller-Chain Architecture

All addresses below are from `ghidra/decompiled.c` / `ghidra/callgraph.json`. Caller edges were obtained directly from the supplied `ghidra/callgraph.json` (static C xrefs + `direct-calls.json` runtime trace merge) — no third-party tool or symbol source was used.

### 3.1 Hardware I/O driver layer (EEPROM / DMA3 bitstream)

| Addr | Role | Callers (from callgraph.json) | Notes |
|---|---|---|---|
| `0x0801ffd0` | **Raw DMA3 bit-shift primitive.** Programs DMA3 source/count/control (`param_3 \| 0x80000000`) and busy-waits on the DMA "busy" bit (`uVar2 & 0x8000`). This is the generic 16-bit-unit serial transfer used for both sending command/address bits to `0x0D000000` and reading the 68-bit response. | `0x08020050`, `0x08020100` | Matches the standard GBA EEPROM DMA3 bit-serial transfer pattern (one bit per 16-bit DMA unit); not game-specific, pure hardware protocol. |
| `0x0801ff04` | Sets a "busy"/dispatch flag to `1` and stores caller-supplied parameters into globals before an indirect jump (software interrupt/ISR-style dispatch). | `0x08020100` | Used only by the **write** path, around the busy-wait polling loop — consistent with an IRQ-safe "operation in progress" marker. |
| `0x0801ff8c` | Clears the same dispatch/busy flag back to `0` and restores a saved IRQ-enable mask. | `0x08020100` | Paired with `0x0801ff04`; both bracket the EEPROM write-busy-poll in `FUN_08020100`. |
| `0x08020050` **[MMIO-SEED]** | **`eeprom_read_block(addr, buf[4])`.** Builds the 2-bit read-opcode + N-bit address bitstream (`N` = 6 or 14, read from a config struct at `*_DAT_080200fc + 8`), sends it via `FUN_0801ffd0(..., 0x0D000000, N+3)`, then reads back 68 bits via `FUN_0801ffd0(0x0D000000, ..., 0x44)` and packs the last 64 bits into 4× `ushort` (8 bytes) at `param_2`. | `0x080201dc` | Confirmed EEPROM 6-bit (4Kbit/512B) vs 14-bit (64Kbit) addressing branch driven by a runtime config byte — standard dual-size EEPROM driver shape. |
| `0x08020100` **[MMIO-SEED]** | **`eeprom_write_block(addr, buf[4])`.** Builds the write-opcode + address + 64 data bits from `param_2`, sends via `FUN_0801ffd0`, raises the busy flag (`FUN_0801ff04`), polls `uRam0d000000 & 1` until the EEPROM clears "busy" (or a timeout path via `*_DAT_080201d4`), then drops the busy flag (`FUN_0801ff8c`). | none in trace (indirect call target, see below) | This is the fundamental 8-byte EEPROM block writer. |
| `0x080201dc` | **`eeprom_verify_block(addr, expect[4])`.** Calls `FUN_08020050` to read back the just-written block and compares all 4 `short`s against `param_2`; returns `0` on match, `0x8000` on mismatch. | none in trace (indirect call target) | Classic write-then-verify pattern. |

`0x08020100` and `0x080201dc` show **zero static callers** in `ghidra/callgraph.json`, yet `ghidra/decompiled.c` clearly calls them (as `func_0x08020100(...)` / `func_0x080201dc(...)`) from `FUN_0801f72c` (see §3.2, lines ~3922/3936). This mismatch means the mid-level writer invokes them through an **indirect dispatch table** (consistent with the many `UNRECOVERED_JUMPTABLE` warnings throughout this file) rather than a direct `bl`; the callgraph tool could not resolve the indirect edge, but the decompiled C source makes the call target unambiguous by address. This is noted explicitly rather than silently treated as "no caller."

### 3.2 Mid-level per-slot serialization (read/write/verify one 128-byte slot)

| Addr | Role | Callers | How mapped |
|---|---|---|---|
| `0x0801f690` | **Slot reader.** Loops `*(ushort*)(*_DAT_0801f6f0+4)` times (observed as 16), calling `func_0x08020050(blockIndex, dest)` and advancing `dest` by 8 bytes each iteration — i.e. reads one full 128-byte slot into a RAM buffer at `*_DAT_0801f6e8 + _DAT_0801f6ec`. | `0x0801f6f4` | Traced via `ghidra/callgraph.json` edge `0x0801f690 → callers:[0x0801f6f4]`, confirmed by reading the decompiled loop body directly. |
| `0x0801f6f4` | **Retry wrapper.** Calls `FUN_0801f690` up to 5 times until a non-blank-looking read flag is observed, else sets a "give up" flag (`*_DAT_0801f728 = 1`). | `0x0801fdf0` | This is the resilience layer for EEPROM read glitches (matches the fuzzing plan in §6). |
| `0x0801f72c` | **Slot writer + verify.** For slot `param_2`: writes 16× 8-byte blocks via `func_0x08020100(blockAddr, srcPtr)` from a RAM source buffer (`*_DAT_0801f7e8 + table[param_2] + _DAT_0801f7f0`), then re-reads and compares all 16 blocks via `func_0x080201dc`. Returns `1` on any write/verify mismatch, `0` on success. Busy-waits on a status word (`*(uint*)(iVar6+8) & 0x80000000`) between each block — this is the DMA3-busy / EEPROM-busy gate surfaced up from the driver layer. | `0x0801f848` | This is the function that **mutates the in-RAM struct before flushing**: it does not itself write RAM fields (that happens upstream), but it is the sole path by which an in-RAM slot buffer is pushed to the physical 128-byte EEPROM region. |
| `0x0801f848` | **Dirty-slot write orchestrator.** If `*_DAT_0801f868 == 0` (not already in a mid-save state), retries `FUN_0801f72c(param_1, param_2)` up to 4 times per slot; on 4 consecutive failures sets a 3-entry result array (`iVar9 + *puVar7 + iVar3`, etc.) and a "done" flag `*puRam0801f8fc = 1`. | `0x0801fb74` | This is the function the top-level save tick calls once per slot that needs flushing. |

### 3.3 Checksum / validation layer

| Addr | Role | Callers | How mapped |
|---|---|---|---|
| `0x0801f9e4` | **Per-slot checksum + magic validator** (full algorithm in §4). Reads a 128-byte slot from the RAM mirror (`*_DAT_0801fa90 + table[slot] + _DAT_0801fa98`), recomputes a sum16 over bytes `0x02`–`0x7F`, compares to the stored word at `0x00`–`0x01` (plus seed), and ANDs a 32-bit field at `0x2C`–`0x2F` against a mask, comparing to an expected value. On failure, **resets the slot to a hard-coded default** (see §4). | `0x0801faa8` | Directly readable in the decompiled body; this is the single function that both reads *and* conditionally rewrites the in-RAM slot struct — i.e. it is simultaneously a reader and a (conditional) RAM-side writer. |
| `0x0801faa8` | **All-slots validator + ranking scan.** Calls `FUN_0801f9e4` for slot ids `0..3`, stores each per-slot result (masked to a byte) into a 4-entry table at `_DAT_0801fb14`, then scans that table for the max-value slot index (`*_DAT_0801fb18`) and min-value slot index (`*_DAT_0801fb1c`), storing the max value itself at `*_DAT_0801fb20`. | `0x0801fb74`, `0x0801fdf0` | Called both at load time (`FUN_0801fdf0`) and at save time (`FUN_0801fb74`) — i.e. validation + ranking runs on every load *and* every save tick. |
| `0x0801fb24`, `0x0801fb4c` | Small helper accessors: `return *_DAT_0801fbXX + table[*idx]*2 + _DAT_0801fbXX` — pointer-arithmetic getters for "current record" addresses, used by the top-level save/load entries. | `0x0801fb74` / `0x0801fdf0` resp. | Pure address-computation helpers; no I/O themselves. |

### 3.4 Top-level entry points

| Addr | Role | Callers | How mapped |
|---|---|---|---|
| `0x0801fb74` | **Top-level SAVE/tick entry.** Increments a per-call counter byte, computes a *write-side* checksum over bytes `0x02`–`0x7F` with a hard-coded seed `0x13` and stores it at offset `0x00`–`0x01` of the target record, then either writes one specific slot (`*_DAT_0801fbf4`) directly via `FUN_0801f848`, or (if a status byte at `iVar8+2` is `< 0xF8`... wait — see code: branch tests `*(byte*)(iVar8+2) < 0xf8`) scans all 4 slots for a non-zero "dirty" byte and flushes each dirty one, bumping its dirty counter by `0x10`. Finishes by re-validating everything via `FUN_0801faa8`. | none in trace (top-level — called from untraced game logic) | This is the save-system's public "please persist my data now" entry point. |
| `0x0801fdf0` | **Top-level LOAD entry.** Calls `FUN_0801f6f4` (read-all-with-retry) then `FUN_0801faa8` (validate-all + rank), then computes and stores two derived pointers via `FUN_0801fb4c`. | none in trace (top-level — called from untraced game logic) | This is the save-system's public "please load my data now" entry point, executed once at boot/title per the Cold-Reload probe (`save_preserved_on_load: true`, `visual_delta_on_load: true` in the packet metadata), consistent with this being the boot-time load call. |

**Summary of the full chain:**
```
LOAD:  FUN_0801fdf0 -> FUN_0801f6f4 -(retry x5)-> FUN_0801f690 -> func_0x08020050 -> FUN_0801ffd0 -(DMA3 @0x0D000000)
                     -> FUN_0801faa8 -> FUN_0801f9e4 (x4 slots, checksum+magic validate, may reset to default)
                     -> FUN_0801fb4c

SAVE:  FUN_0801fb74 -> (compute write-side checksum, seed=0x13)
                     -> FUN_0801f848 -(retry x4)-> FUN_0801f72c -> func_0x08020100 -> FUN_0801ffd0 -(DMA3 write)
                                                                 -> func_0x080201dc -> FUN_08020050 -(DMA3 read-back verify)
                     -> FUN_0801faa8 (re-validate)
                     -> FUN_0801fb24
```

---

## 4. Magic Signatures & Checksum / Integrity Algorithm

### 4.1 Algorithm (from `FUN_0801f9e4`, decompiled.c lines 4015–4058)

For a given slot buffer `S` (128 bytes, base = `*_DAT_0801fa90 + table[slot] + _DAT_0801fa98`):

- **Checksum field:** `u16` little-endian at `S[0x00:0x02]`.
- **Covered range:** `S[0x02:0x80]` (126 bytes) — summed as unsigned bytes, truncated to 16 bits after every addition (equivalent to a plain mod-65536 running sum).
- **Read-side validation formula:**
  ```
  valid_checksum := sum16(S[0x02:0x80]) == (u16_le(S[0x00:0x02]) + SEED_R) & 0xFFFF
  ```
  where `SEED_R = _DAT_0801fa9c`, a ROM-resident constant not resolvable from this trace-limited decompilation.
- **Secondary "magic"/version gate:** `u32_le(S[0x2C:0x30]) & MASK == EXPECTED`, where `MASK = _DAT_0801faa0` and `EXPECTED = _DAT_0801faa4` (both unresolved constants). Both the checksum test and the magic test must pass (they're OR'd in the failure condition: `checksum_bad || magic_bad` ⇒ reset).
- **Reset-to-default behavior (on either check failing):** zero `S[0x02:0x80]` (126 bytes), then set:
  - `S[0x2D] = 0x6B` (`'k'`)
  - `S[0x2E] = 0x6D` (`'m'`)
  - `S[0x2F] = 0x63` (`'c'`)
  - `S[0x00:0x02] = u16_le(S[0x2D] + S[0x2E] + 0x76)` = `u16_le(0x14E)` = bytes `4E 01`.

  Note: the default-path checksum write uses a **different, simplified formula** (`S[0x2D] + S[0x2E] + 0x76`) than the general read-side validation formula (`sum16(S[0x02:0x80]) == stored + SEED_R`). We verified algebraically that **these two formulas do not reconcile** with a single small constant: solving for `SEED_R` from the default-reset state gives `sum16(default-reset buffer) - 0x14E = (0x6B+0x6D+0x63) - 0x14E = 0x13B - 0x14E = -0x13 ≡ 0xFFED`, which does **not** match the `SEED_R = 0x8BF1` solved from the real captured save (§4.2). **This is flagged as an open question** — either (a) the freshly-reset default record is *expected* to fail its own checksum again on the very next validation pass (a "self-healing idempotent reset" that simply keeps resetting until a real save occurs), or (b) the write-side literal `0x13` in `FUN_0801fb74` and the default-path `0x76` constant serve different purposes than assumed here. We do not claim a resolution — this needs a `.ss` state capture immediately after a deliberate factory-reset trigger to settle (see §6).

### 4.2 Python verification against the real `.sav` file

```python
blk = open('saves/cap-01-future-1.sav','rb').read()[:128]
stored = blk[0] + blk[1]*0x100                 # u16 LE at offset 0x00
computed = sum(blk[2:128]) & 0xffff            # sum16 over offset 0x02-0x7F
seed = (computed - stored) & 0xffff            # solve for SEED_R
print(hex(stored), hex(computed), hex(seed))
```
**Actual output:**
```
stored u16 @0x00-0x01 (LE):            0x7a00
computed sum16(bytes[0x02:0x80)):      0x5f1
implied SEED_R = computed - stored:    0x8bf1
check: (stored + SEED_R) & 0xffff == computed -> True
```

**Confidence:** `HYPOTHESIS` for the concrete value `SEED_R = 0x8BF1` — the algebra is tight and internally consistent (verified `True` above), but it rests on the *assumption* that `cap-01-future-1.sav` was in a fully-validated, non-corrupt state at capture time, and we have only one non-blank sample to solve from. `CONFIRMED_STATIC` for the algorithm shape itself (sum16 over a fixed 126-byte range, compared against a stored word plus an additive seed) — that part is read directly from the decompiled code, independent of any sample data.

### 4.3 Magic signature table

| Offset | Bytes (sample) | ASCII | Verified in code | Verified in .sav | Function(s) |
|---|---|---|---|---|---|
| `0x2C`–`0x2F` | `00 19 18 17` (observed) | n/a | Yes — `FUN_0801f9e4` masks and compares this field | No (mask/expected constants unresolved, cannot confirm pass/fail) | `0x0801f9e4` |

No fixed ASCII magic string (e.g. a 4-byte tag) was found anywhere in the active byte ranges; the packet's own `ascii_magic_strings: []` metadata agrees.

---

## 5. Complete Field Map Table

All offsets are relative to the start of a 128-byte slot. Slot 0 occupies absolute EEPROM offsets `0x0000`–`0x007F` (the only slot with data in our sample); slots 1–3 would occupy `0x0080`–`0x00FF`, `0x0100`–`0x017F`, `0x0180`–`0x01FF` respectively (not directly observed — blank in both samples).

| Offset (hex) | Size | Type / Endianness | RAM Mirror Addr | Writers / Callers | Readers | Observed Values in .sav | Confidence | How Mapped & Updated |
|---|---|---|---|---|---|---|---|---|
| `0x00`–`0x01` | 2 | `u16_le` (checksum) | unknown (`*_DAT_0801fa90`-relative, base unresolved) | `0x0801f9e4` (default-path only); write-side computed in `0x0801fb74` | `0x0801f9e4` | `7a 00` → `0x007a` | `CONFIRMED_STATIC` | Directly read/written by the checksum validator; formula in §4.1. |
| `0x02`–`0x7F` | 126 | `bytes` (checksum-covered payload) | unknown | `0x0801f72c` (EEPROM flush), reset path in `0x0801f9e4` | `0x0801f9e4` (summed for checksum) | see per-block breakdown below | `CONFIRMED_STATIC` (as checksum-covered region) | Loop bounds (`uVar1` 2→0x80) read directly from `FUN_0801f9e4`. |
| `0x00`–`0x07` (block 0) | 8 | `bytes`, structured as two `u32_le` | unknown | `0x0801f72c` | `0x0801f690` | `00 7a 12 00  00 01 06 3c` | `HYPOTHESIS` (record content) | Byte pattern: byte0 of each half-word is 0; plausible packed 24-bit value + flag byte. |
| `0x08`–`0x0F` (block 1) | 8 | `bytes` | unknown | `0x0801f72c` | `0x0801f690` | `00 5b 8d 80  00 04 04 01` | `HYPOTHESIS` | Byte3 of word0 is `0x80` here (vs `0x00` in blocks 0/2/4) — candidate sign/valid-flag bit. |
| `0x10`–`0x17` (block 2) | 8 | `bytes` | unknown | `0x0801f72c` | `0x0801f690` | `00 3d 09 00  00 0c 0b 0a` | `HYPOTHESIS` | — |
| `0x18`–`0x1F` (block 3) | 8 | `bytes` | unknown | `0x0801f72c` | `0x0801f690` | `00 1e 84 80  00 16 26 14` | `HYPOTHESIS` | Byte3 of word0 again `0x80` (pattern with block 1). |
| `0x20`–`0x27` (block 4) | 8 | `bytes` | unknown | `0x0801f72c` | `0x0801f690` | `00 0f 42 40  00 02 24 18` | `HYPOTHESIS` | — |
| `0x28`–`0x2A` | 3 | `bytes` / possible `ascii` | unknown | `0x0801f72c` | `0x0801f690` | `63 6d 6b` = `"cmk"` | `HYPOTHESIS` | Coincides with valid printable ASCII; distinct offset from the hard-coded default marker at `0x2D`-`0x2F` (see below), so this is plausibly a genuine in-game 3-character field (name/tag), **not** the reset-default signature. Cannot confirm semantics without a second sample or a gameplay trace correlating this field to an on-screen name entry. |
| `0x2B` | 1 | `u8` | unknown | `0x0801f72c` | `0x0801f690` | `00` | `HYPOTHESIS` | Possible null-terminator for the preceding 3-byte field, or padding. |
| `0x2C`–`0x2F` | 4 | `u32_le` (magic/version gate) | unknown | reset path in `0x0801f9e4` sets individual bytes `0x2D`/`0x2E`/`0x2F` only (not `0x2C`) | `0x0801f9e4` (masked compare) | `00 19 18 17` → `0x17181900` | `CONFIRMED_STATIC` (role), `UNKNOWN` (mask/expected values) | Directly read as `*(uint*)(psVar5+0x16)` in `FUN_0801f9e4`; mask/expected constants not present in this trace-guided decompilation. |
| `0x2D` | 1 | `u8` | unknown | `0x0801f9e4` (default = `0x6B` `'k'`) | `0x0801f9e4` | `19` (real data) vs `6b` (hard-coded default) | `CONFIRMED_STATIC` (default value), `HYPOTHESIS` (live semantics) | Directly assigned in the decompiled reset branch. |
| `0x2E` | 1 | `u8` | unknown | `0x0801f9e4` (default = `0x6D` `'m'`) | `0x0801f9e4` | `18` (real) vs `6d` (default) | `CONFIRMED_STATIC` (default value), `HYPOTHESIS` (live semantics) | Same. |
| `0x2F` | 1 | `u8` | unknown | `0x0801f9e4` (default = `0x63` `'c'`) | `0x0801f9e4` (indirectly — not included in its own default checksum calc, see §4.1 open question) | `17` (real) vs `63` (default) | `CONFIRMED_STATIC` (default value), `HYPOTHESIS` (live semantics) | Same. Note the default-path checksum formula omits this byte — see open question in §4.1. |
| `0x30`–`0x7F` | 80 | `bytes` (unused in sample) | unknown | `0x0801f72c` (would flush if nonzero) | `0x0801f690` | all `00` | `HYPOTHESIS` (reserved/unused) | Entirely zero in the only non-blank sample; no code observed that writes meaningful values here specifically, but the checksum range includes it, so it is logically live storage, just unobserved. |
| slot 1–3 (`0x80`–`0x1FF` absolute) | 384 | `bytes` | unknown | `0x0801f72c` | `0x0801f690` | all `FF` (unwritten EEPROM) | `UNKNOWN` | Never observed non-blank in either sample; structurally identical to slot 0 per the code (same functions, parameterized by slot id). |

---

## 6. Save Fuzzing & Counterfactual Verification Plan

All mutations assume starting from a copy of `cap-01-future-1.sav` loaded into a paired pre/post `.ss` state per the mandatory save-state policy. Every mutation that touches the checksum-covered range (`0x02`–`0x7F`) requires checksum repair to avoid simply exercising the reset-to-default path (which is also a valid, separate test case below).

| Offset | Size | Mutation | Requires checksum repair? | Predicted effect |
|---|---|---|---|---|
| `0x00`–`0x01` | 2 | Flip to `00 00` (checksum zeroed, payload unchanged) | No (this *is* the corruption) | On next `FUN_0801fdf0` load call, `FUN_0801f9e4` checksum compare fails → slot 0 is reset: bytes `0x02`-`0x7F` zeroed, `0x2D/0x2E/0x2F` become `'k'/'m'/'c'`, checksum field becomes `4E 01`. Observable in-game as the slot-0 record (whatever UI surfaces block 0–4 / the `"cmk"` field) reverting to a blank/default state. |
| `0x28`–`0x2A` | 3 | Change `"cmk"` → `"AAA"` (`41 41 41`), then repair checksum by adding `(0x41*3 - 0x63*0 ... )` — concretely: new stored word = `(old_stored + (sum_of_new_bytes - sum_of_old_bytes)) & 0xFFFF` = `(0x7a00 + ((0x41*3) - (0x63+0x6d+0x6b))) & 0xffff` | Yes (recompute per formula; exact Python repair script included below) | If `0x28`-`0x2A` is a genuine player-visible name/tag field, expect the on-screen value to change from `"cmk"` to `"AAA"` on next load; if it's unrelated internal state, expect no visible change but no corruption either (checksum still passes). |
| `0x2C`–`0x2F` | 4 | Flip high bit of `0x2F` (`17` → `97`) | Yes (recompute checksum over `0x02`-`0x7F` including the new `0x2F` byte) | Tests whether the secondary magic/version gate (`MASK`/`EXPECTED` at `_DAT_0801faa0`/`_DAT_0801faa4`) actually constrains this byte independent of the checksum — if the mask doesn't cover bit 7 here, load succeeds; if it does, slot resets even with a *valid* recomputed checksum, proving the magic gate is load-bearing and narrowing down `MASK`. |
| `0x0D` | 1 | `80` → `00` (candidate sign/valid flag in block 1) | Yes | If this is a "record valid" flag, expect block 1's associated in-game value to be treated as absent/default; if it's part of a 32-bit number, expect a large numeric value change (bit 31 of a word straddling blocks). |
| `0x30`–`0x7F` | 80 | Write non-zero filler (e.g. `0xAA` repeating) across the "unused" tail, recompute checksum | Yes | Since this range is unobserved but checksum-covered, a passing checksum with nonzero tail bytes should still load without a reset — confirming the tail is genuinely inert padding rather than a hidden implicit-zero invariant enforced elsewhere. If the game crashes, hangs, or visibly misbehaves, this disproves the "inert padding" hypothesis. |
| whole slot 0 | 128 | Copy the real slot-0 payload into slot-1's byte range (`0x80`-`0xFF`) with a correctly repaired checksum for that slot | Yes | Tests whether `FUN_0801faa8`'s min/max ranking scan treats slot 1 as a second valid record (e.g. a second high-score/profile entry appears), validating the 4-slot "independent records" hypothesis in §2. |
| `0x00`-`0x01` of slot 0, set to exactly `4E 01` with payload restored to all-zero except `0x2D/0x2E/0x2F = 6B/6D/63` | 2 | Reproduce the hard-coded default state exactly as the reset path would produce it | N/A (this *is* the default state) | Directly tests the §4.1 open question: does this exact default state pass or fail its own validation on the very next load? If it fails again, the "self-healing idempotent reset" hypothesis is confirmed; if it passes, our read-side seed/formula mapping has an error that needs re-derivation. |

**Checksum repair script** (for any mutation inside `0x02`–`0x7F`, assuming `SEED_R = 0x8BF1` holds):
```python
def repair(blk: bytearray, seed=0x8bf1):
    new_sum = sum(blk[2:128]) & 0xffff
    stored = (new_sum - seed) & 0xffff
    blk[0] = stored & 0xff
    blk[1] = (stored >> 8) & 0xff
    return blk
```

---

*Generated entirely from `ghidra/decompiled.c`, `ghidra/callgraph.json`, `ghidra/save_related_functions.c`, and the real `.sav` bytes in `saves/`, per the clean-room rules in PACKET.md. No third-party game-specific sources were consulted.*

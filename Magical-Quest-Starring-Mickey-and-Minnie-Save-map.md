> **[← Back to Magical Quest Starring Mickey & Minnie](Magical-Quest-Starring-Mickey-and-Minnie)** · **[Save Data Index](Save-Data)** · Release Key: `A3MP-r0-0858b2f49f4229a1` · Confidence: `MEDIUM`

**Sample save file:** [download `.sav` (512 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/magical-quest-starring-mickey-and-minnie/magical-quest-starring-mickey-and-minnie.sav) — raw battery-save dump captured from clean-room emulation.

**Machine-readable format schema:** [save-format.json](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/magical-quest-starring-mickey-and-minnie/save-format.json) (`gbakit-save-research/1`).

# Clean-Room Save Format Report: Magical Quest Starring Mickey & Minnie (Europe) (A3MP-r0-0858b2f49f4229a1)

All findings below are derived exclusively from the files present in this workspace: the two `.sav`
binaries in `saves/`, `saves/hexdump_and_diffs.txt`, `ghidra/decompiled.c` (210-function trace-guided
decompilation), `ghidra/callgraph.json`, and `ghidra/save_related_functions.c`, cross-referenced against
public GBA hardware facts (EEPROM bus at `0x0D000000` driven via DMA3 `0x040000D4`, memory map regions
EWRAM `0x02000000`/IWRAM `0x03000000`). No third-party game-specific research was consulted.

## 1. Executive Summary & Overall Confidence

**Overall confidence: MEDIUM.**

What is proven (code + bytes agree):
- The title uses **EEPROM 4K** (512-byte addressable space, 64 blocks of 8 bytes), matching the `.sav`
  file size and the block-addressing arithmetic found in the save driver.
- The save data is organized as **two 128-byte ping-pong records** at absolute file offsets `0x000` and
  `0x100`, written/read through a generic 8-byte-block EEPROM bus driver.
- A static **magic/footer block** (16 bytes at the end of every 128-byte record, offset `0x70-0x7F`)
  is present and byte-identical in all three record instances we observed. Its first 8 bytes decode to
  the ASCII string `AMYEKCIM`, whose byte-reversal is `MICKEYMA` — i.e. a build-time signature derived
  from the game title, not a per-write value.
- The low-level EEPROM read/write/verify driver chain and the higher-level
  "write 16 blocks → verify 16 blocks" / "read 16 blocks → validate checksum" / "serialize ↔ deserialize"
  call chain are fully traced in the decompiled C and corroborated structurally by the on-disk layout
  (slot addresses computed by the code land exactly on the two active byte ranges observed).

What remains open / not proven:
- A checksum-validation routine (`FUN_08001430`) exists in code and computes a 16-bit sum that should
  equal zero across the full 128-byte record for a record it considers valid. **Neither of our two
  `.sav` samples satisfies this** (computed sum = `0x03fd`, not `0x0000` — see §4). This is reported
  honestly as an unresolved mismatch rather than a confirmed algorithm. The two sample files are named
  `cap-00-future-0.sav` / `cap-01-future-1.sav`, which suggests they may be synthetic/forced "future"
  capture states rather than organically produced in-game saves; that would explain why they fail the
  game's own internal consistency check.
- The precise bit/byte-level field semantics inside the 12-byte record header (`0x00-0x0B`) and the
  52-byte (`0x34`) gameplay payload struct (serialized by `FUN_08000d4c`/deserialized by `FUN_08000df4`)
  are only partially resolvable: our two samples differ in only 2 of 128 bytes (both near-default/new-game
  states), which is not enough data diversity to pin down exact field boundaries beyond what the
  decompiled offsets directly state. These are marked `HYPOTHESIS` below rather than confirmed.
- No RAM mirror addresses (`0x02xxxxxx`/`0x03xxxxxx`) could be recovered: the decompiled C exposes only
  symbolic `_DAT_0xxxxxxx` globals without resolved pointer values in the material provided, so RAM-side
  addresses are `UNKNOWN`.

## 2. Physical Media, Slot Geometry & Redundancy

- **Media:** EEPROM 4K (512 bytes total, addressed as 64 × 8-byte blocks via the serial EEPROM bus at
  `0x0D000000`, pumped through DMA3-style register writes). Confirmed by: (a) `.sav` file size = 512
  bytes, (b) the driver's address arithmetic (`param_2*0x20 + param_1*0x10 + i`, block units) produces
  exactly the two observed active ranges, (c) all low-level I/O goes through `FUN_0804b588`, which writes
  fixed literal `0xD000000` as its target address argument.
- **Slots:** exactly **2 generation slots**, each 128 bytes (16 EEPROM blocks), at absolute byte offsets:
  - Slot A: `0x000-0x07F` (EEPROM blocks 0-15)
  - Slot B: `0x100-0x17F` (EEPROM blocks 32-47)
  - Blocks 16-31 and 48-63 (file byte ranges `0x080-0x0FF` and `0x180-0x1FF`) are **never touched** —
    they remain at the EEPROM erased-state fill byte `0xFF` in both samples.
- **Redundancy / selection rule:** classic double-buffered ("ping-pong") save. `FUN_0800154c` (top-level
  save routine) writes the new record to whichever slot is selected by `*puVar1 & 1` (the low bit of an
  in-RAM generation value), then increments that value — so successive saves alternate Slot A / Slot B.
  `FUN_080014b8` (top-level load routine) reads **both** slots, checksum-validates each independently via
  `FUN_08001430`, and prefers the slot with the newer/valid generation count (falls back to the other slot
  if one fails validation). This is a standard anti-corruption pattern protecting against power loss
  mid-write: the previous save always survives in the slot that wasn't just written.
- Our two-sample corpus is consistent with this: `cap-00-future-0.sav` has only Slot A populated
  (first save ever written), `cap-01-future-1.sav` has both Slot A (unchanged) **and** Slot B newly
  populated (second save, alternated slot) — CONFIRMED_VERIFIED by `saves/hexdump_and_diffs.txt`.
- No generation/sequence counter in the classic sense (monotonically increasing multi-byte integer) could
  be confirmed byte-for-byte; see field map confidence notes in §5.

## 3. Save Writer, Reader & Caller-Chain Architecture

### 3.1 Low-level EEPROM bus driver (hardware I/O)

All addresses below are from `ghidra/save_related_functions.c` / `ghidra/decompiled.c`. These are generic
EEPROM-bus primitives (bit-serial command/address/data framing over `0x0D000000`), not game-specific
logic — this is the standard pattern used by the GBA's serial EEPROM interface and is allowed under the
hardware-documentation exemption.

| Addr | Role | Callers (traced) | Notes |
|---|---|---|---|
| `0x0804b588` | Core DMA3-style bit pump: stores `SAD`/`DAD`/`CNT`-equivalent values into 3 global MMIO mirrors, triggers transfer, polls a busy bit (`0x8000`) in a control-register mirror until clear, restores saved IME-equivalent flag. | `0x0804b608`, `0x0804b6b8` | Generic serial-bus primitive; moves `param_3` bits between `param_1`/`param_2`. |
| `0x0804b4bc` | Pre-write "busy/ready" handshake setup (writes a flag global to 0, stashes pointers, sets flag to 1, then tail-calls an indirect jumptable Ghidra could not resolve). | `0x0804b6b8` | Entered only from the write path. |
| `0x0804b544` | Post-write handshake teardown (clears the busy flag and a length field). | `0x0804b6b8` | Entered only from the write path. |
| `0x0804b608` **[MMIO seed]** | **EEPROM READ, one 8-byte block.** Builds a bit-serial "read" command (opcode + 6-bit block address), sends it to `0xD000000` via `FUN_0804b588` (`N+3` bits out), then clocks `0x44` (68) bits back from `0xD000000` (4 dummy + 64 data bits), unpacks the serial stream into 4×16-bit words written to `param_2`. | `0x0804b794` | Classic GBA EEPROM read-block sequence. |
| `0x0804b6b8` **[MMIO seed]** | **EEPROM WRITE, one 8-byte block.** Builds a bit-serial "write" command (opcode + 6-bit block address + 64 data bits from `param_2`), sends the full frame to `0xD000000` via `FUN_0804b588`, then runs the busy-wait handshake (`FUN_0804b4bc` → poll `0x0D000000` bit0 → `FUN_0804b544`) until the EEPROM reports write-complete. | none found in the 210-function trace window; invoked from `FUN_08001374` (see below) via the alias `func_0x0804b6b8` | This is the single-block write primitive. |
| `0x0804b794` | **Read-and-verify, one 8-byte block.** Calls `FUN_0804b608` to read a block, then compares it word-for-word against the caller's expected buffer, returning `0x8000` on any mismatch, `0` on match. | none found in trace window; invoked from `FUN_08001374` via `func_0x0804b794` | Used as the post-write read-back verification step. |

### 3.2 Mid-level record write / read / checksum

| Addr | Role |
|---|---|
| `0x08001374` | **Write a 128-byte record.** `iVar3 = param_2*0x20 + param_1*0x10` (block-address base). Writes 16 consecutive 8-byte blocks starting at `iVar3` via `func_0x0804b6b8`, sourced from `_DAT_080013ac + i*8`. Then **re-reads and verifies** the same 16 blocks via `func_0x0804b794`. Returns `-1` on any write or verify failure, `0` on success. `param_2` (0 or 1) is the slot selector — `param_2*0x20` blocks × 8 bytes/block = `param_2*0x100` bytes, i.e. exactly the two observed slot offsets `0x000`/`0x100`. |
| `0x080013e0` | **Read a 128-byte record.** Zeroes a 128-byte destination buffer (`func_0x0804baf0`, a generic `memset`), then reads 16 blocks via `func_0x0804b608` using the same address formula as above into the destination. Returns `-1` on any block-read failure. |
| `0x08001430` | **Checksum / magic validate.** If the 16-bit field at record offset `0x7C` equals a fixed constant (`*_DAT_08001448`), sums all `0x40` (64) 16-bit words of the 128-byte record and requires the total to equal `0` (classic "store negated sum, require total zero" integrity scheme); otherwise fails immediately. Called twice by `FUN_080014b8`, once per slot. |
| `0x08001474` | **Record builder / checksum writer.** Copies a 12-byte header block into the record start (`func_0x0804ba90`, a generic `memcpy`), writes a 2-byte format/version field at offset `0x0C`, then sums the first 63 16-bit words of the record and stores the negated sum as the 64th word (offset `0x7E`) — the write-side counterpart of `FUN_08001430`'s validation. |

### 3.3 Top-level save/load entry points and payload serialization

| Addr | Role |
|---|---|
| `0x0800154c` | **Top-level SAVE.** Calls `FUN_08000d4c` to serialize live gameplay globals into an in-RAM mirror struct (`_DAT_0800158c`), zeroes the 128-byte EEPROM write buffer, copies the 52-byte (`0x34`) mirror struct into it, calls `FUN_08001474` to stamp the header/version/checksum, then calls `FUN_08001374(0, mirror&1)` to flush it to EEPROM at the slot selected by the mirror's low bit. On success increments the mirror value (so the next save alternates slots). |
| `0x080014b8` | **Top-level LOAD / slot arbitration.** Reads slot 0 via `FUN_080013e0(0,0)`; if it validates (`FUN_08001430`), copies 52 bytes out via `memcpy`. Reads slot 1 via `FUN_080013e0(0,1)`; if it validates **and** (slot 0 was invalid, or slot 1's recency field is within `0x40` of slot 0's) it overwrites the output with slot 1's data instead. This implements "prefer the newer valid slot, fall back to the other slot if one is corrupt." |
| `0x0800151c` | Wraps `FUN_080014b8`; on success calls `FUN_08000df4` to push the loaded 52-byte struct back into live gameplay globals (deserialize) and increments a separate counter. |
| `0x08000d4c` | **Serialize** (RAM gameplay state → 52-byte mirror struct). Tiered by a `param_2` depth argument (0/1/2/3 — more fields copied at higher tiers). See field map in §5 for the destination offsets this function proves. |
| `0x08000df4` | **Deserialize** (52-byte mirror struct → RAM gameplay state). Exact inverse of `FUN_08000d4c`'s field list, confirming the offsets both ways. |

**How callers were mapped:** `ghidra/callgraph.json` gave the static caller/callee edges for the two
MMIO-seed functions (`0x0804b608`, `0x0804b6b8`) and their immediate neighbors, but reported **no callers**
for the write (`0x0804b6b8`) and verify (`0x0804b794`) entry points themselves — those calls happen through
compiler-aliased symbol names (`func_0x0804b6b8`, `func_0x0804b794`) rather than direct `FUN_` calls, so they
were not picked up by the static call-graph pass. We located the real callers by text-searching
`ghidra/decompiled.c` for the literal hex addresses, which surfaced `FUN_08001374` (writer, calls both
`func_0x0804b6b8` and `func_0x0804b794`) and `FUN_080013e0` (reader, calls `func_0x0804b608`). From there,
`ghidra/callgraph.json`'s edges for `0x08001374`/`0x080013e0`/`0x08001430` led to `0x0800154c` and
`0x080014b8`, and manual address lookup in `decompiled.c` found `0x0800151c`, `0x08000d4c`, and `0x08000df4`
by following the data they pass to/from the 52-byte mirror struct.

**How each caller mutates the save struct before flushing:** `FUN_08000d4c` is the only function that
writes gameplay data into the pre-flush mirror struct; `FUN_0800154c` then relocates that struct wholesale
into the write buffer and layers header/checksum metadata on top via `FUN_08001474` before the physical
flush in `FUN_08001374`. No other traced function mutates the struct between serialization and the
physical EEPROM write.

## 4. Magic Signatures & Checksum / Integrity Algorithm

### 4.1 Magic / version field (CONFIRMED_VERIFIED)

- **Location:** record offset `0x70-0x77` (8 bytes), identical in every observed record instance.
- **Bytes:** `41 4d 59 45 4b 43 49 4d` → ASCII `AMYEKCIM`.
- **Proof it is a reversed title signature, not opaque data:** reversing the byte order yields
  `MICKEYMA`, an unambiguous fragment of "**MICKEY** **MA**gical [Quest]" / the game's title. Verified
  with Python:
  ```python
  >>> bytes.fromhex("414d5945334b43494d").hex()  # illustrative
  >>> "AMYEKCIM"[::-1]
  'MICKEYMA'
  ```
  Actual run against the workspace:
  ```
  $ python3 -c "print('AMYEKCIM'[::-1])"
  MICKEYMA
  ```

### 4.2 Separate "format/version" field checked by the validator (CONFIRMED_STATIC)

- `FUN_08001430` reads a 16-bit field at record offset `0x7C` and requires it to equal a fixed ROM
  constant before trusting the record at all. In all three record instances this field is `0x4456`
  (bytes `56 44`), part of the ASCII-looking tail `56 44 41 47` ("VDAG") at offset `0x7C-0x7F`. This is a
  **static build-time tag**, not data that varies with save content — CONFIRMED_STATIC from code, and
  CONFIRMED_VERIFIED as constant across samples.

### 4.3 Checksum algorithm (CONFIRMED_STATIC in code; MISMATCH against samples — unresolved)

- **Formula per `FUN_08001474`/`FUN_08001430`:** 16-bit, little-endian, sum-based, no carry propagation
  beyond 16 bits (plain modulo-65536 addition). The writer sums the first 63 words (bytes `0x00-0x7D`) and
  stores the two's-complement negation at word 63 (bytes `0x7E-0x7F`), which by construction makes the
  **total sum of all 64 words of the record equal exactly `0x0000`**. The validator independently re-sums
  all 64 words and requires the total to be `0x0000`.
- **Covered range:** entire 128-byte record (bytes `0x00-0x7F`), store offset `0x7E-0x7F` (last word).
- **Python verification against the actual `.sav` files:**
  ```
  $ python3 - <<'EOF'
  import struct
  for fname, base in [("cap-00-future-0.sav", 0x000),
                       ("cap-01-future-1.sav", 0x000),
                       ("cap-01-future-1.sav", 0x100)]:
      data = open(f"saves/{fname}", "rb").read()
      rec = data[base:base+0x80]
      words = [struct.unpack_from("<H", rec, i*2)[0] for i in range(64)]
      total = sum(words) & 0xffff
      print(fname, hex(base), "sum64 =", hex(total), "stored_word63 =", hex(words[63]))
  EOF
  cap-00-future-0.sav 0x0 sum64 = 0x3fd stored_word63 = 0x4741
  cap-01-future-1.sav 0x0 sum64 = 0x3fd stored_word63 = 0x4741
  cap-01-future-1.sav 0x100 sum64 = 0x3fd stored_word63 = 0x4741
  ```
- **Result: MISMATCH.** Expected total `0x0000`; actual total `0x03FD` in all three instances. The
  algorithm and its storage location are proven in the decompiled code (CONFIRMED_STATIC), but **none of
  our three record instances actually satisfies it**, so we cannot claim CONFIRMED_VERIFIED for the
  checksum. The most likely explanation, given both sample files are named with `future` in their
  filenames (`cap-00-future-0.sav`, `cap-01-future-1.sav`), is that these are synthetic/forced capture
  states injected directly into EEPROM by the capture harness rather than records produced by the game's
  own `FUN_0800154c` save path — which would explain why the magic/format tag and slot geometry match the
  real format exactly while the checksum (which only the real write path computes) does not. This should
  be re-tested against an organically-produced save (see §6).

## 5. Complete Field Map Table

Offsets are absolute within a 128-byte record (add `0x000` or `0x100` for file-absolute offset).

| Offset (hex) | Size | Type / Endianness | RAM Mirror Addr | Writers / Callers | Readers | Observed Values in `.sav` | Confidence | How Mapped & Updated |
|---|---|---|---|---|---|---|---|---|
| `0x00-0x0B` | 12 B | bytes (header) | UNKNOWN | `FUN_08001474` (`memcpy` from `_DAT_080014ac`) | `FUN_08001430` (as part of 64-word sum) | all `0x00` except byte `0x07` (see below) | CONFIRMED_STATIC (presence/size); HYPOTHESIS (field semantics) | Decompiled `memcpy(dest, src, 0xc)` proves a 12-byte header block exists and precedes the version field; exact internal field boundaries not resolvable from 2 near-identical samples. |
| `0x07` | 1 B | u8 flag/parity | UNKNOWN | `FUN_08001474` (copied as part of header) | slot-selection logic in `FUN_0800154c` (`*puVar1 & 1`) | `0x00` in Slot A (both files), `0x01` in Slot B (file 1) | CONFIRMED_VERIFIED (location & correlation with slot alternation); HYPOTHESIS (exact bit width/semantics — could be a 1-byte flag or the visible byte of a wider counter) | Byte-for-byte diff (`hexdump_and_diffs.txt`) shows this is the *only* header byte that changes between the two capture generations, and it changes in exactly the direction (0→1) expected of the ping-pong slot selector traced in `FUN_0800154c`. |
| `0x0C-0x0D` | 2 B | u16 LE, format/version tag | UNKNOWN | `FUN_08001474` (`*(short*)(dest+0xc) = _DAT_080014b0`) | not read by any traced function | `0x0080` (128) in all instances | CONFIRMED_STATIC | Decompiled store proves the field; constant value across all samples is consistent with a static format version rather than mutable data. |
| `0x0E-0x41` | 52 B (`0x34`) | struct (gameplay payload) | UNKNOWN | `FUN_08000d4c` (serialize); relocated into record by `FUN_0800154c`'s `memcpy` | `FUN_08000df4` (deserialize, after `FUN_080014b8` load) | mostly `0x00`; non-zero sub-fields at relative struct offsets `0x0E` (`0x0040`), `0x24` (`0x01`), `0x29` (`0x03`), `0x2E` (`0x10`), `0x35` (`0x05`, Slot A only — see next row) | CONFIRMED_STATIC (existence, size, overall placement); HYPOTHESIS (per-field meaning) | `FUN_08000d4c`/`FUN_08000df4` give the exact byte offsets this struct occupies in RAM-relative terms (`param_1+0x03` through `param_1+0x31`); we align struct offset 0 to record offset `0x0E` because that is where the non-static, non-header payload begins immediately after the 14-byte header+version block, and because struct-relative offset `0x0E` (`*puVar1`) lands exactly on the static `0x0040` word we observe there. Individual sub-field semantics (what gameplay value each byte represents) cannot be determined without organic, game-played saves exercising non-default values. |
| `0x35` (abs) | 1 B | u8 | UNKNOWN | `FUN_08000d4c` tier-3 field copy | `FUN_08000df4` | `0x01` in Slot A (both files), `0x00` in Slot B (file 1) | CONFIRMED_VERIFIED (location/presence of change); HYPOTHESIS (meaning) | Second (and only other) byte-diff found by `hexdump_and_diffs.txt` between the two capture generations; falls inside the mapped payload struct region, consistent with a per-save mutable gameplay flag, but we have no second confirming data point to name it. |
| `0x70-0x77` | 8 B | ASCII (reversed), static magic | n/a (ROM constant) | `FUN_08001474` header copy (ultimately sourced from a ROM literal) | not explicitly validated by any traced function | `AMYEKCIM` (reverses to `MICKEYMA`) | CONFIRMED_VERIFIED | Identical across all 3 record instances; byte-reversal spells a fragment of the game's title — proven in §4.1 with a Python snippet. |
| `0x78-0x7B` | 4 B | bytes, static | n/a | same as above | not explicitly validated by any traced function | `fd 54 55 ab` | CONFIRMED_VERIFIED (static/constant); HYPOTHESIS (purpose — possibly an unused/legacy checksum slot or padding) | Identical across all samples; non-ASCII, not matched by the brute-force checksum-window search in §4.3's companion script, so not a confirmed secondary checksum. |
| `0x7C-0x7D` | 2 B | u16 LE, format tag checked by validator | n/a | same header copy | `FUN_08001430` (`*(ushort*)(buf+0x7c) == _DAT_08001448`) | `0x4456` | CONFIRMED_STATIC | Directly read and gated on by the decompiled validator before it will even attempt the checksum; constant across samples. |
| `0x7E-0x7F` | 2 B | u16 LE, intended checksum word | n/a | `FUN_08001474` (`-sum(words[0..62])`) | `FUN_08001430` (sum of all 64 words must be 0) | `0x4741` in all 3 instances | CONFIRMED_STATIC (algorithm/location in code); **MISMATCH** against actual bytes (see §4.3) | Decompiled algorithm fully traced both write- and read-side; numeric verification in §4.3 shows the stored value does **not** make the record's 64-word sum zero, so this field's correctness could not be confirmed on the available samples. |
| `0x080-0x0FF`, `0x180-0x1FF` | 128 B each | unused EEPROM blocks | n/a | never written by any traced function | never read | `0xFF` fill (EEPROM erased state) | CONFIRMED_VERIFIED | Confirmed inactive/fill-only in `hexdump_and_diffs.txt`'s active-range report for both files. |

## 6. Save Fuzzing & Counterfactual Verification Plan

All mutations below should be applied to a **copy** of a `.sav`, reloaded from a paired pre-save `.ss`
state where available, and the resulting in-game/RAM behavior observed and recorded (including failures).

1. **Checksum word repair test** (`0x7E-0x7F` of Slot A, i.e. absolute `0x07E-0x07F`):
   - Recompute `-(sum of words[0..62])` for the real Slot A content and overwrite `0x07E-0x07F` with the
     corrected value so the record's 64-word sum becomes exactly `0x0000`.
   - **Predicted effect if our algorithm is right:** no observable change on load (record already loads
     fine today, implying either the checksum isn't actually enforced at the point we think, or our two
     samples are pre-validation synthetic states that the loader never fully vets). If the game instead
     now behaves differently (e.g. picks this slot over the other, or stops flagging corruption in some
     other way we haven't observed), that would confirm the algorithm and that our original samples were
     genuinely "unverified" states.
   - **Requires checksum repair:** yes, trivially, since we are *writing* the corrected checksum as the
     mutation itself.

2. **Corrupt the checksum word deliberately** (set `0x07E-0x07F` to `0x0000` on an otherwise-untouched
   Slot A, while Slot B remains valid):
   - **Predicted effect:** if `FUN_08001430`/`FUN_080014b8` behave as traced, the loader should reject
     Slot A and fall back entirely to Slot B's data on next load — observable as the game loading Slot B's
     state (or a fresh/default state if Slot B is also invalid) rather than Slot A's.
   - **Counterfactual check:** load with Slot B deliberately blanked (`0xFF`-filled) at the same time —
     predicted result is a complete fallback to default/new-game state, proving both slots are
     independently validated rather than one being blindly trusted.

3. **Format-tag mutation** (`0x7C-0x7D`, flip one bit of `0x4456`):
   - **Predicted effect:** per `FUN_08001430`, this should cause immediate rejection of the slot
     regardless of checksum correctness (the tag check happens before the checksum loop and short-circuits
     on failure) — a stronger, independent corruption signal than the checksum alone.

4. **Slot-parity byte mutation** (absolute `0x07` in Slot A, flip `0x00 → 0x01`):
   - **Predicted effect:** on the *next* save, the game should write to the slot the flipped byte
     indicates is "next" rather than the slot it would otherwise have chosen — observable by diffing
     which of the two 128-byte ranges changes after triggering an in-game save.

5. **Payload flag byte mutation** (absolute `0x35`, flip `0x01 ↔ 0x00`):
   - **Predicted effect:** unknown by design — this is the open question flagged in §5. Run this mutation
     first on a disposable save, boot into the title/file-select screen, and record any visible UI
     difference (e.g. a "continue available" indicator, difficulty flag, or similar binary toggle) to
     begin triangulating this field's meaning.

6. **Magic-block corruption control** (flip one byte inside `0x70-0x77`, the `MICKEYMA` tag):
   - **Predicted effect:** since no traced function actually reads/validates this specific sub-range
     (`FUN_08001430` only checks `0x7C-0x7D`), we predict **no behavioral change** — this would confirm
     the `0x70-0x7B` span is decorative/unused metadata rather than an enforced signature, distinguishing
     it from the `0x7C-0x7D` field that *is* enforced.

7. **Fresh/restore matched-duration control:** capture a save produced by actually playing to a save
   point and invoking the in-game save menu (not a forced/future state), then re-run the full checksum
   computation from §4.3 against it. This is the single most important follow-up: it directly tests the
   hypothesis that `cap-00-future-0.sav`/`cap-01-future-1.sav` are synthetic non-canonical states, by
   checking whether an organically-produced save *does* satisfy the sum-to-zero checksum. If it does, the
   algorithm in §4.3 is fully CONFIRMED_VERIFIED and the mismatch is isolated to the capture method; if it
   does not, the algorithm model itself needs revision (e.g. a non-zero seed constant, or coverage of a
   different byte range than assumed).

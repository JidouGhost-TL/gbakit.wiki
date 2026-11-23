> **[← Back to Legend of Zelda, The - A Link to the Past & Four Swords](Legend-of-Zelda-The-A-Link-to-the-Past-and-Four-Swords-AZLP)** · **[Save Data Index](Save-Data)** · Release Key: `AZLP-r0-12fbb8aaafe63b08` · Confidence: `MEDIUM`

**Sample save file:** [download `.sav` (8,192 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/legend-of-zelda-the-a-link-to-the-past-and-four-swords-azlp/legend-of-zelda-the-a-link-to-the-past-and-four-swords-azlp.sav) — raw battery-save dump captured from clean-room emulation.

**Machine-readable format schema:** [save-format.json](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/legend-of-zelda-the-a-link-to-the-past-and-four-swords-azlp/save-format.json) (`gbakit-save-research/1`).

# Clean-Room Save Format Report: The Legend of Zelda — A Link to the Past & Four Swords (Europe) (AZLP)

Release key: `AZLP-r0-12fbb8aaafe63b08` · ROM SHA-256: `12fbb8aaafe63b0822c49bc776c097e40c211cd3b7f918a3e30ab08140e37b3c`

All findings below are derived exclusively from `ghidra/decompiled.c`, `ghidra/callgraph.json`, `ghidra/save_related_functions.c`, and the real save binary `saves/cap-00-future-0.sav` in this workspace, cross-checked with standard public GBA hardware specs (SRAM/Flash `0x0E000000`, EEPROM `0x0D000000` via DMA3 `0x040000D4`, EWRAM `0x02000000`, IWRAM `0x03000000`). No third-party game-specific research was consulted.

## 1. Executive Summary & Overall Confidence

**Overall confidence: MEDIUM.**

What is **proven** (code + byte evidence agree):

- The cartridge uses a **64Kbit (8192-byte) EEPROM**, accessed exclusively through a DMA3 serial-bitstream driver chain rooted at `0x0813700c`/`0x0813708c`/`0x0813713c`/`0x08137218`/`0x08137270`.
- The EEPROM is organized as **two byte-for-byte identical 4096-byte halves** (`0x0000-0x0FFF` primary, `0x1000-0x1FFF` backup/mirror). This is proven directly from the `.sav` bytes (full-half comparison) and matches the redundant dual-bank write/verify logic in `FUN_08068784`/`FUN_08068610`.
- A 4-byte sentinel, byte pattern `54 49 4E 49` (ASCII `"TINI"`), appears at six fixed offsets in each half (`0x40, 0x50, 0x60, 0x70, 0x90, 0xB0`). This is simply the little-endian encoding of the 32-bit constant `0x494E4954`, which read big-endian spells `"INIT"` — i.e. a classic "slot initialized" magic word, byte-swapped by the GBA's little-endian stores.
- There is a verified **boot-time / repair call chain**: `FUN_0801180c(slot)` (slots `0,1,2`) → `FUN_080685cc`/`FUN_080685f8` (bank-1 / bank-2 status check, via `FUN_08068884`) → on failure, `FUN_08068730(slot)` (rewrite both banks from the RAM mirror) or `FUN_0801164c(slot)` (zero + reformat the RAM-side slot struct). The same repair primitive `FUN_08068730` is also invoked from `FUN_080686a8`, which validates the **global/options slot (index 3)** and cascades repair to slots `0,1,2` if slot 3 is corrupt in **both** banks.
- A single capture (`saves/cap-00-future-0.sav`) is an **"initialized but never played" save**: only the identification/sentinel bytes above have been written; no gameplay-progress payload exists in this sample.

What remains **open / not provable from this single sample**:

- The per-field **checksum/integrity algorithm** referenced by `FUN_08068af0` (two's-complement-style `u16+u16==0x10000` check, with an alternate bitmask-compare branch) cannot be exercised: it operates on slot payload regions that are still all `0xFF` in this capture. A full byte-level scan for a matching `u16` pair found **zero candidates** (verification run in §4).
- The exact ROM-resident constants `_DAT_08068b04`, `_DAT_08068b14`, `uRam08068b08`, `_DAT_08068b40` that `FUN_08068af0` compares against are not present in the decompiled excerpt provided, so the precise comparison values are unresolved (`UNKNOWN`).
- The human-readable meaning of the large scrambled ASCII block at offset `0x00` (`"T KNIL AAP EHT OS 4 & TS46,SDROWTF4SS%"`) is only partially decodable: individual substrings reverse cleanly to recognizable English fragments (`KNIL`→`LINK`, `EHT`→`THE`, `SDROW`→`WORDS`), but no single whole-string or per-word reversal rule reproduces a complete, self-consistent phrase from the bytes we have. This is reported as a **HYPOTHESIS**, not a confirmed decode.
- No gameplay-slot (player save file) payload has ever been written in the available sample, so fields beyond the six sentinel tags and the one populated 16-byte table block at `0xE0` are `UNKNOWN`.

## 2. Physical Media, Slot Geometry & Redundancy

| Property | Value | Evidence |
|---|---|---|
| Save media | EEPROM, 64Kbit (8192 bytes) | PACKET.md metadata; `.sav` file size = 8192 bytes; GBA EEPROM accessed at `0x0D000000` via DMA3 (`0x040000D4`) per standard hardware spec |
| Total logical halves | 2 × 4096 bytes | `data[0:0x1000] == data[0x1000:0x2000]` verified byte-identical (§4 script output) |
| Redundancy model | Full-half mirror (backup copy at `+0x1000`) + per-field dual-copy-with-fallback inside each half | `FUN_08068b4c`/`FUN_08068c3c` write each 8-byte EEPROM block to a primary address and, if primary write+verify fails, to a secondary address offset `+8`, for **each** of the two halves (bit 0 = half A at `addr`/`addr+8`, bit 1 = half B at `addr+0x1000`/`addr+0x1000+8`) |
| EEPROM block size | 8 bytes (4 × 16-bit words) | `FUN_0813708c`/`FUN_0813713c` always operate on 4-word (8-byte) blocks, matching the GBA EEPROM hardware block size |
| Slot table | RAM-side descriptor table, 8 entries × 12 bytes, indexed by `param_1 & 7` | `FUN_08068bdc`: `return (param_1 & 7) * 0xc + _DAT_08068bf4;` |
| Slots observed in use | `0, 1, 2` = player save files; `3` = global/options/config slot | `FUN_0801180c` is called with `0,1,2` from a loop (callgraph: callers at `0x08011294`-adjacent boot routine); `FUN_080686a8` explicitly calls `func_0x08068bdc(3)` |
| Generation/sequence counter | Not identified | No incrementing counter field was found; the only non-text, non-`0xFF` bytes outside the two text/sentinel groups are the 16-byte table at `0xE0`, which does not change between the two mirrored halves |
| Selection rule (primary vs backup) | Backup (`+0x1000`) is read/verified only as a fallback when the primary half fails checksum/compare; `FUN_08068884`/`FUN_08068784` always try half A first, then half B | Control flow in `FUN_08068784` (lines ~3634-3691 of `ghidra/decompiled.c`) and `FUN_08068884` (lines ~3694-3776) |

Per-slot physical byte footprint (derived from the gaps between sentinel tags in the populated half — confidence `CONFIRMED_STATIC` for existence of per-slot sizing, `HYPOTHESIS` for exact byte counts since no boundary byte explicitly declares slot length in this sample):

| Slot index (hypothesis) | Sentinel offset | Stride to next sentinel | Notes |
|---|---|---|---|
| 0 | `0x40` | `0x10` (16 bytes) | player file 1 |
| 1 | `0x50` | `0x10` (16 bytes) | player file 2 |
| 2 | `0x60` | `0x10` (16 bytes) | player file 3 |
| 3 | `0x70` | `0x20` (32 bytes, gap to `0x90`) | larger — plausibly the global/options slot validated by `FUN_080686a8` |
| 4 (?) | `0x90` | `0x20` (32 bytes, gap to `0xB0`) | unidentified — `UNKNOWN` |
| 5 (?) | `0xB0` | — | unidentified — `UNKNOWN` |

The region `0x00-0x28` (and its mirror `0x1000-0x1028`) is a separate 40-byte block that precedes all sentinels and is **not** part of the 8-entry/12-byte RAM table; it is the only block containing free-form (non-repeating) text and a 2-byte tail value `AC DB`, discussed in §4.

## 3. Save Writer, Reader & Caller-Chain Architecture

### 3.1 Low-level hardware I/O driver (EEPROM serial DMA3 bitstream)

All physical EEPROM access funnels through one primitive:

- **`FUN_0813700c(src, dst, count)`** — raw DMA3 transfer. Disables/restores the global interrupt-enable flag (`_DAT_0813706c`), programs DMA3 source (`_DAT_0813707c`=`src`), destination (`_DAT_08137080`=`dst`), and count|enable (`_DAT_08137084` = `count & 0xffff | 0x80000000`), then busy-polls the DMA control register (`*(ushort*)(*_DAT_08137078+6)`, bit `0x8000`) until the transfer completes. This is the textbook GBA DMA3-driven EEPROM bit-serial transfer pattern (EEPROM is addressed one bit per DMA "unit" at `0x0D000000`).

Built on top of it:

- **`FUN_0813708c(param_1, param_2)`** `[MMIO-SEED]` — **EEPROM READ** of one 8-byte block. Builds a 2-bit "READ" command + address bitstream in a stack buffer sized by an address-bit-width field read from a descriptor (`*(byte*)(*_DAT_08137138+8)`, 6 or 14 bits depending on EEPROM size — here 14, since this is the 64Kbit/1024-block variant), sends it via `FUN_0813700c(stack, 0x0D000000, bits+3)`, then reads back `0x44` (68) bits via `FUN_0813700c(0x0D000000, stack, 0x44)` (4 dummy bits + 64 data bits), and unpacks them MSB-first into 4 × 16-bit words at `param_2+6, param_2+4, param_2+2, param_2`.
- **`FUN_0813713c(param_1, param_2)`** `[MMIO-SEED]` — **EEPROM WRITE** of one 8-byte block. Builds a 2-bit "WRITE" command + address bits + the 64 data bits taken from `param_2` (4 words), sends the whole stream via `FUN_0813700c(stack, 0x0D000000, bits+0x43)`, calls `FUN_08136f40` (interrupt-mode setup / a jump-table-driven helper that overlaps a global dispatch structure — exact semantics `HYPOTHESIS`, but it always precedes the busy-wait), then polls `uRam0d000000 & 1` (the EEPROM **busy** bit, standard behavior: write cycle takes ~10 ms) until clear or until `_DAT_08137210` signals timeout, and finally calls `FUN_08136fc8` (cleanup/re-arm, mirror image of `FUN_08136f40`).
- **`FUN_08137218(param_1, param_2)`** — **READ + COMPARE**: calls `FUN_0813708c` into a 4-word stack buffer and compares all 4 words against `param_2` (the data that was supposed to have been written); returns `0x8000` on any mismatch, else `0`. This is the write-verify step.
- **`FUN_08137270(param_1, param_2)`** — top-level **"write with retry"**: loops up to 3 times calling `FUN_0813713c` (write) then `FUN_08137218` (verify); breaks on first clean verify, otherwise retries. This is the only EEPROM write entry point used by everything above it; it has no callers in the static graph but is reached indirectly through `func_0x08137270` from `FUN_08068c3c` (see below) — resolved via text search of `ghidra/decompiled.c`, not the callgraph JSON alone.

### 3.2 Block-level read/write/verify wrappers (8-byte-block loops over arbitrary length)

- **`FUN_08068bf8(param_1, param_2, param_3)`** — loops `FUN_0813708c` (read-only, no verify) over `ceil(param_3/8)` 8-byte blocks starting at EEPROM block index `param_1>>3`[wait: `param_1 & 0xffff) >> 3`], copying into RAM at `param_2`. Fails fast (returns success=1/0) and is itself called with `param_2`/`param_2+8` and `param_2+0x1000`/`param_2+0x1000+8` variants by `FUN_08068a30` and `FUN_08068884` (see §3.3) — this is where the **"try primary, then fallback-within-half"** redundancy is implemented on the *read* side.
- **`FUN_08068c3c(param_1, param_2, param_3)`** — loops `FUN_08137270` (write+verify+retry) over the same 8-byte blocks; on a failing block it performs **one extra corrective write** using a fallback buffer (`uRam08068c70`) before reporting overall failure. This is the *write* counterpart.
- **`FUN_08068c8c(param_1, param_2, param_3)`** — loops `FUN_08137218` (read+compare only, no write) — a pure **verify** pass used to decide whether a rewrite is needed without mutating EEPROM.

### 3.3 Caller chain and in-RAM mutation before flush

- **`FUN_08068b4c(param_1, param_2, param_3)`** — the per-"half" write dispatcher. `param_1` bit 0 → write half A (`param_2`/`param_2+8` fallback) via `FUN_08068c3c`; bit 1 → write half B (`param_2+0x1000`/`param_2+0x1000+8`) via `FUN_08068c3c`. Called by:
  - `FUN_08068730(slot)` — **repair primitive**: fetches the slot's table row via `FUN_08068bdc(slot|4)` and `FUN_08068bdc(slot)`, then calls `FUN_08068b4c(3, ..., src=_DAT_08068780)` twice (once per candidate address field in the row) — i.e. it flushes whatever is **currently sitting in the fixed RAM source address `_DAT_08068780`** straight to EEPROM, for both halves. This is how a corrupted slot gets "healed": the RAM struct for that slot (populated earlier by gameplay code or zeroed by `FUN_0801164c`) is blindly re-flushed.
  - `FUN_08068784(param_1, param_2)` — the general "commit RAM buffer `param_2` to slot `param_1`" writer: computes a running checksum over the RAM source via `FUN_08068578` (summed into `sStack_1c`, negated into `sStack_1a` — see §4), then writes half A (verify via `FUN_08068c3c`, with the `puVar5[2] != uRam08068880` sentinel-compare guarding a fallback), then half B similarly. Invoked as `func_0x08068784(7, param_1)` by **`FUN_08068610(param_1)`**, the public "SAVE" entry point.
- **`FUN_08068610(0x3000000)`** is called directly from `FUN_08011294` (a small IWRAM byte-setting mutator at `0x08011294`, clamping `cRam03000005` to the range `[2,6]`→`2`) **whenever that setting changes** — i.e. a global option byte living in IWRAM at `0x03000000` is persisted to EEPROM slot encoded by the low 3 bits of the address argument (`0x3000000 & 7 == 0`) on every change. This is a concrete, traced example of "RAM mutation → flush" for the **global/options slot**.
- **`FUN_08068884(param_1, param_2)`** mirrors `FUN_08068784` but for **loading**: reads half A via `FUN_08068bf8`, runs an integrity check via `func_0x080689e0` (not in the provided seed set — only its call site is visible), and on success calls `func_0x08136e44(&uStack_24, param_2, *puVar4>>2 | 0x5000000)` to copy the validated data into the live RAM struct (address `0x05000000`-tagged argument is almost certainly a mis-decompiled/overlapping symbol for an EWRAM/struct pointer, not literal PRAM — flagged `HYPOTHESIS`). Called as `func_0x08068884(7, param_1)` from **`FUN_08068624(param_1)`**, the public "LOAD" entry point.
- **`FUN_080685cc(slot)`** / **`FUN_080685f8(slot)`** — thin wrappers that call `func_0x08068884(slot)` / `func_0x08068884(slot|4)` to get a tri-state status (`0`=blank/never written, `1`=valid, `-1`/`2`=corrupt) for half A and half B respectively, without necessarily copying data into the live struct (argument list differs from the full-load call). Both are called from **`FUN_0801180c(slot)`**, the boot-time per-slot validator for `slot ∈ {0,1,2}`:
  - status `-1` (both halves bad, or contradictory) → `FUN_08068730(slot)` (blind re-flush of current RAM defaults to both EEPROM halves).
  - status `0` (slot never initialized) → `FUN_0801164c(slot)` (zero a 0x40-byte and a 0x10-byte RAM struct for the slot via `FUN_0800bb2c` (memset-style), set two flag bytes at struct offset `0x24`/`0x25` to `1` — these two `01 01` bytes match the first two bytes of the populated `0xE0` table block in the real `.sav`).
  - status `1` (valid) → fall through, no repair/reformat needed.
- **`FUN_080686a8(void)`** — the **global-slot consistency check**, called independently of the per-save-file boot loop: fetches table row 3, verifies both halves via `FUN_08068c8c`, and if **both** halves fail, cascades `FUN_08068730(2)`, `FUN_08068730(1)`, `FUN_08068730(0)` (repair all three player slots) before repairing slot 3 itself via two `FUN_08068c3c` calls. This indicates slot 3 is treated as authoritative/foundational for slots 0-2 (plausibly a shared checksum seed, language/region flag, or file-table index that the player slots depend on).

All of the above is **CONFIRMED_STATIC** (read directly from `ghidra/decompiled.c` control flow and cross-checked against `ghidra/callgraph.json` caller/callee lists). The *semantic* labels ("player slot", "options slot", "boot validator") are inferences from structure and naming context, not from any external documentation, and are marked `HYPOTHESIS` in the field map where the label itself (not just the existence of the field) is asserted.

## 4. Magic Signatures & Checksum / Integrity Algorithm

### 4.1 Magic signatures

| Offset(s) | Bytes (hex) | ASCII | Status |
|---|---|---|---|
| `0x40, 0x50, 0x60, 0x70, 0x90, 0xB0` (+ `0x1000` mirror) | `54 49 4E 49` | `"TINI"` | `CONFIRMED_VERIFIED` — present and byte-identical in all 6 locations and both halves; this is the little-endian store of the 32-bit constant `0x494E4954`, which read as a big-endian ASCII word is `"INIT"`. Classic "slot initialized" sentinel. |
| `0x00` (+ `0x1000` mirror), 38 bytes | `54 20 4B 4E 49 4C 20 41 41 50 20 45 48 54 20 4F 53 20 34 20 26 20 54 53 34 36 2C 53 44 52 4F 57 54 46 34 53 53 25` | `"T KNIL AAP EHT OS 4 & TS46,SDROWTF4SS%"` | `CONFIRMED_VERIFIED` (bytes exist, identical in both halves) but decode is `HYPOTHESIS`: substrings `KNIL`→`LINK`, `EHT`→`THE`, `SDROW`→`WORDS` reverse to recognizable English; no single consistent whole-string or per-word reversal rule was found that reproduces one coherent phrase from 100% of the bytes (see verification script output below). Likely a scrambled build/version/title identification tag; exact content and purpose: `UNKNOWN`. |
| `0xE0` (+`0x1000` mirror), 16 bytes | `01 01 02 00 54 46 34 53 00 00 4B 4E 49 4C 04 00` | `"....TF4S..KNIL.."` | `CONFIRMED_VERIFIED` presence. `KNIL` at offset `0xEA` is again `LINK` reversed. The leading `01 01` matches the two flag bytes `FUN_0801164c` sets at struct offsets `0x24`/`0x25` of a freshly-formatted slot RAM struct, suggesting this 16-byte block is the committed form of that struct (`CONFIRMED_STATIC` for the `01 01` correlation, `HYPOTHESIS` for the rest of the field meanings). |

### 4.2 Checksum/integrity algorithm

Two candidate integrity mechanisms were located in code, **neither of which could be exercised against real non-sentinel data** because the only available sample has not had any gameplay data written to it.

**(a) `FUN_08068af0` — table-row validity/complement check:**

```c
undefined4 FUN_08068af0(ushort *param_1)
{
  uVar2 = *(uint *)(param_1 + 2);              // 32-bit field at byte offset +4
  if (uVar2 == _DAT_08068b04) {                // compares against an unresolved ROM constant
      if ((uint)*param_1 + (uint)param_1[1] == 0x10000)   // u16[0] + u16[1] == 0x10000  (two's-complement pair)
          return 2;
      return 0;
  } else {
      uVar1 = (uVar2 <= _DAT_08068b04) ? uRam08068b08 : _DAT_08068b14;
      if (uVar2 == uVar1 && (param_1[1] & *param_1) == _DAT_08068b40)
          return 1;
      return 0;
  }
}
```

This is a **two-branch validator**: branch 1 checks that the first two 16-bit words of an 8-byte EEPROM block sum to exactly `0x10000` (i.e. `word[1]` is the 16-bit two's-complement negation of `word[0]` — a classic `checksum = -value` integrity pair), gated by a 32-bit tag field at `+4` matching an unresolved constant `_DAT_08068b04`. Branch 2 performs a **bitwise AND equality** check against another unresolved constant `_DAT_08068b40`, gated by the tag field matching one of two other unresolved globals. **The three comparison constants (`_DAT_08068b04`, `_DAT_08068b14`/`uRam08068b08`, `_DAT_08068b40`) are not defined anywhere in the provided `ghidra/decompiled.c`/`ghidra/callgraph.json` excerpt** — they live in a ROM data region outside the supplied trace, so their numeric values are `UNKNOWN`.

**(b) `FUN_08068578`-based running sum (seen inlined in `FUN_08068784`):**

```c
sStack_1c = FUN_08068578(&uStack_18, 4);      // checksum seed over a 4-byte constant block
sStack_1c = sVar4 + FUN_08068578(param_2, *puVar5);  // + checksum over the payload buffer
sStack_1a = -sStack_1c;                        // store negated sum alongside
```

`FUN_08068578` itself is not in the extracted seed set, so its internal algorithm (straight sum vs. CRC vs. XOR) is `UNKNOWN`; what is visible is that the **result and its negation are both computed and presumably stored as a value/complement pair** — structurally consistent with the `u16+u16==0x10000` check in `FUN_08068af0`.

**Python verification against `saves/cap-00-future-0.sav`:**

```
=== Mirror verification (primary 0x0000-0x0FFF vs backup 0x1000-0x1FFF) ===
Full 4096-byte halves identical: True

=== INIT magic (0x494E4954 LE -> bytes 54 49 4E 49) presence check ===
0x40 True
0x50 True
0x60 True
0x70 True
0x90 True
0xb0 True

=== FUN_08068af0-style two's-complement (u16[0]+u16[1]==0x10000) scan over all non-fill bytes ===
non-fill byte offsets in primary half: ['0x0' .. '0x27', '0x40'..'0x43', '0x50'..'0x53', '0x60'..'0x63',
  '0x70'..'0x73', '0x90'..'0x93', '0xb0'..'0xb3', '0xe0'..'0xef']
No two's-complement (value + complement == 0x10000) u16 pairs found anywhere in the populated half.
```

**Conclusion:** `CONFIRMED_STATIC` for the existence of a two's-complement-style integrity check in code; `UNKNOWN`/not yet observed for its applicability to this sample, because this save has never had its complement-checked payload region written (it is a sentinel-only, "freshly initialized" save). A sample containing actual gameplay progress (a played, saved game) is required to locate and verify the real checksum field offset(s).

## 5. Complete Field Map Table

| Offset (hex) | Size | Type / Endianness | RAM Mirror Addr | Writers / Callers | Readers | Observed Values in `.sav` | Confidence | How Mapped & Updated |
|---|---|---|---|---|---|---|---|---|
| `0x0000` | 38 B | ASCII (scrambled) | Unknown (`_DAT_0806872c`-class RAM source, not individually traced) | `FUN_08068784`→`FUN_08068c3c`→`FUN_08137270` chain (inferred — not a block whose exact caller was individually isolated) | `FUN_08068c8c` (verify-only) via `FUN_080686a8` using table slot indices below `3` is plausible but unconfirmed for this specific block | `54 20 4B 4E...53 25` (`"T KNIL AAP EHT OS 4 & TS46,SDROWTF4SS%"`) | `HYPOTHESIS` | Byte range identified from `.sav` diff; text decode inconclusive (§4.1); writer/reader attribution inferred from position relative to table slot 3's expected address range, not individually traced |
| `0x0026-0x0027` | 2 B | `u16_le` (possible checksum/seq) | — | — | — | `AC DB` (`0xDBAC`) | `UNKNOWN` | Trailing non-`0xFF` bytes immediately after the text block; could not be matched to the `FUN_08068af0` complement formula against any neighboring `u16` (scan negative) |
| `0x0028-0x003F` | 24 B | fill | — | — | — | all `0xFF` | `CONFIRMED_VERIFIED` | Direct byte read |
| `0x0040-0x0043` | 4 B | `u32_le` magic | Slot 0 header | `FUN_08068610`/`FUN_08068784` (slot 0 commit path, inferred from table index) | `FUN_080685cc`/`FUN_080685f8`/`FUN_0801180c(0)` | `54 49 4E 49` (`"INIT"` magic) | `CONFIRMED_VERIFIED` (bytes), `HYPOTHESIS` (slot-0 attribution) | Position matches table-row-0 sentinel per `FUN_08068bdc` stride (`slot*0x10` pattern observed in data, not an explicit constant read from code) |
| `0x0044-0x004F` | 12 B | fill | Slot 0 payload (unwritten) | — | — | all `0xFF` | `UNKNOWN` | No gameplay data written in this sample |
| `0x0050-0x0053` | 4 B | `u32_le` magic | Slot 1 header | same pattern as slot 0 | same pattern as slot 0 | `"INIT"` | `CONFIRMED_VERIFIED` / `HYPOTHESIS` (slot label) | Same reasoning as `0x0040`, slot index 1 |
| `0x0054-0x005F` | 12 B | fill | Slot 1 payload (unwritten) | — | — | all `0xFF` | `UNKNOWN` | — |
| `0x0060-0x0063` | 4 B | `u32_le` magic | Slot 2 header | same pattern | same pattern | `"INIT"` | `CONFIRMED_VERIFIED` / `HYPOTHESIS` | Same reasoning, slot index 2 |
| `0x0064-0x006F` | 12 B | fill | Slot 2 payload (unwritten) | — | — | all `0xFF` | `UNKNOWN` | — |
| `0x0070-0x0073` | 4 B | `u32_le` magic | Slot 3 header (global/options) | `FUN_080686a8` (explicitly fetches table row 3) | `FUN_080686a8` via `FUN_08068c8c` | `"INIT"` | `CONFIRMED_VERIFIED` (bytes + explicit slot-3 code reference) | `FUN_080686a8` is the only function that explicitly calls `func_0x08068bdc(3)`, directly tying this sentinel to the global/options slot |
| `0x0074-0x008F` | 28 B | fill | Slot 3 payload (unwritten) | — | — | all `0xFF` | `UNKNOWN` | — |
| `0x0090-0x0093` | 4 B | `u32_le` magic | Unidentified slot (≥4) | unknown | unknown | `"INIT"` | `CONFIRMED_VERIFIED` (bytes) / `UNKNOWN` (slot label) | Not individually tied to a traced function call; inferred only from table-stride pattern |
| `0x0094-0x00AF` | 28 B | fill | — | — | — | all `0xFF` | `UNKNOWN` | — |
| `0x00B0-0x00B3` | 4 B | `u32_le` magic | Unidentified slot (≥5) | unknown | unknown | `"INIT"` | `CONFIRMED_VERIFIED` (bytes) / `UNKNOWN` (slot label) | Same as `0x0090` |
| `0x00B4-0x00DF` | 44 B | fill | — | — | — | all `0xFF` | `UNKNOWN` | — |
| `0x00E0` | 1 B | `u8` flag | struct offset `+0x24` (per `FUN_0801164c`) | `FUN_0801164c` (`*(u8*)(base+0x24)=1`) | unknown | `01` | `CONFIRMED_STATIC` (value/offset match to `FUN_0801164c`) | `FUN_0801164c` sets exactly this flag byte to `1` when formatting a fresh slot; byte position and value match |
| `0x00E1` | 1 B | `u8` flag | struct offset `+0x25` | `FUN_0801164c` (`*(u8*)(base+0x25)=1`) | unknown | `01` | `CONFIRMED_STATIC` | Same function, adjacent flag byte |
| `0x00E2-0x00E3` | 2 B | `u16_le` | unknown | unknown | unknown | `02 00` → `0x0002` | `UNKNOWN` | No code reference isolated for this exact offset |
| `0x00E4-0x00E7` | 4 B | ASCII | unknown | unknown | unknown | `54 46 34 53` (`"TF4S"`) | `HYPOTHESIS` | Forward-readable 4-char tag (`T`,`F`,`4`,`S`); plausibly an internal game-mode/variant ID abbreviation; not confirmed against code |
| `0x00E8-0x00E9` | 2 B | `u16_le` | unknown | unknown | unknown | `00 00` | `UNKNOWN` | — |
| `0x00EA-0x00ED` | 4 B | ASCII (reversed) | unknown | unknown | unknown | `4B 4E 49 4C` (`"KNIL"` = `"LINK"` reversed) | `HYPOTHESIS` | Same reversed-word pattern as the `0x0000` block's `KNIL` occurrence |
| `0x00EE-0x00EF` | 2 B | `u16_le` | unknown | unknown | unknown | `04 00` → `0x0004` | `UNKNOWN` | — |
| `0x00F0-0x0FFF` | 3856 B | fill | Slots ≥6 / unused capacity | — | — | all `0xFF` | `UNKNOWN` | Never written in this sample |
| `0x1000-0x1FFF` | 4096 B | mirror of `0x0000-0x0FFF` | Backup EEPROM half | `FUN_08068b4c` bit-1 path (half B writes) | `FUN_08068bf8`/`FUN_08068c8c` half-B reads/verifies | byte-identical to primary half | `CONFIRMED_VERIFIED` | Direct byte comparison: `data[0:0x1000] == data[0x1000:0x2000]` |

## 6. Save Fuzzing & Counterfactual Verification Plan

All mutations below should be applied to a **copy** of `saves/cap-00-future-0.sav`, loaded via the paired pre/post `.ss` save states once a boot-time load has been captured (no `.ss` states exist yet in `states/` for this release — this is a prerequisite action, not yet performed).

1. **Sentinel corruption (single slot, single half):**
   - Mutation: flip one byte of the slot-0 sentinel at `0x0040` (e.g. `54→00`), leaving `0x1040` intact.
   - Requires checksum repair: No (no checksum covers this region per current evidence; purely a magic-compare).
   - Predicted effect: On next boot, `FUN_0801180c(0)` → `FUN_080685cc(0)` should report half-A invalid while `FUN_080685f8(0)` (half B) still reports valid → expect **no visible gameplay change**, but `FUN_08068730(0)` should fire and silently rewrite `0x0040` back to `54 49 4E 49` from the (intact) in-RAM/half-B state. Observable via a post-boot `.sav` diff showing the byte self-healed.

2. **Sentinel corruption (both halves of one slot):**
   - Mutation: flip the same byte at both `0x0040` and `0x1040`.
   - Predicted effect: Both `FUN_080685cc(0)`/`FUN_080685f8(0)` report failure → status `-1` path → `FUN_08068730(0)` rewrites **both** halves from whatever default/zeroed struct is in RAM at boot (likely producing a "new file" / blank-slate player file rather than self-healing prior progress, since no valid source remains). This is the key experiment to determine whether full dual-corruption is recoverable or destructive.

3. **Global slot (index 3) dual corruption — cascade test:**
   - Mutation: corrupt both `0x0070` and `0x1070`.
   - Predicted effect per `FUN_080686a8`: triggers `FUN_08068730(2)`, `FUN_08068730(1)`, `FUN_08068730(0)` **in addition to** repairing slot 3 — i.e. corrupting only the global slot should cause all three player slots to be rewritten too. This is a strong, falsifiable, counterintuitive prediction worth testing first.

4. **Trailing tail-value mutation at `0x0026-0x0027` (`AC DB`):**
   - Mutation: change `AC DB` → `00 00`, both halves.
   - Requires checksum repair: Unknown — this is exactly the candidate field the checksum scan in §4 failed to validate against any neighboring pair, so this experiment doubles as a checksum-location probe.
   - Predicted effect: if this is in fact a checksum/counter consumed somewhere outside the traced functions, expect either a visible load failure (text block treated as corrupt) or no effect (if it is inert/unused in this build). Either outcome narrows the hypothesis.

5. **`TF4S`/`KNIL` tag swap at `0xE4`/`0xEA`:**
   - Mutation: swap the two 4-byte tags' positions.
   - Predicted effect: if these are independent identifiers (game-mode tag vs. reversed-word tag) consumed by distinct, unrelated checks, expect no crash but possibly a different reported "mode" on boot (if any UI surfaces it) or silent ignoring; if they are checked as a pair, expect `FUN_08068af0`-style validation to fail and trigger repair.

6. **Baseline/control — re-save without mutation:**
   - Fresh/restore repeat: load `cap-00-future-0.sav` unmodified, let the title-screen boot sequence run to completion, and re-dump EEPROM. Predicted effect: byte-identical output (no incidental re-randomization), establishing the negative control for all mutation experiments above.

Each experiment above has a concrete, observable, falsifiable prediction and a matched non-mutated control (#6), per the project's experimental-design requirements. None of these have been executed yet — this section is a plan, not a result.

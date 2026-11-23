> **[← Back to AGB Aging Cartridge](AGB-Aging-Cartridge)** · **[Save Data Index](Save-Data)** · Release Key: `TCHK-r0-61f4222cb17fc0ac` · Confidence: `MEDIUM`

**Sample save file:** [download `.sav` (8,192 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/agb-aging-cartridge/agb-aging-cartridge.sav) — raw battery-save dump captured from clean-room emulation.

**Machine-readable format schema:** [save-format.json](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/agb-aging-cartridge/save-format.json) (`gbakit-save-research/1`).

# Clean-Room Save Format Report — AGB Aging Cartridge (World) (v1.0) (Test Program)

- Release Key: `TCHK-r0-61f4222cb17fc0ac`
- Game Code / Header Family: `TCHK` / `TCH`
- ROM SHA-256: `61f4222cb17fc0ac49f8779298433c293f52266a23722965575ceceb150d8a7c`
- Media (SDK tag): EEPROM, SDK tag string `EEPROM_V110` at ROM offset `1271784`

All findings below are derived exclusively from `ghidra/decompiled.c`, `ghidra/save_related_functions.c`,
`ghidra/callgraph.json`, and the raw bytes of `saves/cap-00-future-0.sav` / `saves/cap-01-future-1.sav`
(plus `saves/hexdump_and_diffs.txt`), cross-referenced only against public, generic GBA hardware behavior
(EEPROM serial protocol over `0x0D000000` via DMA3 `0x040000D4`, BIOS IRQ masking conventions). No
third-party game-specific research was consulted.

## 1. Executive Summary & Overall Confidence

**Overall Confidence: MEDIUM-HIGH**

What was **proven** (code + byte evidence agree):

- The title uses a **6-bit-addressed, 8-byte-block EEPROM** (block address `< 0x40`, i.e. 64 blocks × 8
  bytes = **512 bytes** of addressable save space), not the full 8 KiB that the generic `EEPROM 64K`
  media tag and the 8192-byte `.sav` container imply. The container is simply padded/oversized relative to
  what this ROM's driver ever addresses — only the first `0x200` (512) bytes are ever touched, exactly
  matching the tool's own "active range" observation (`0x0001..0x0200`).
- **Block 0** (file offset `0x00..0x07`) holds a constant 8-byte **validity/magic tag**. It is byte-identical
  in both capture snapshots and decodes, when the 7 content bytes are read back-to-front, to the ASCII
  text `"EEPROM "`. This is checked with a `strcmp`-style routine (`FUN_0800ff1c`) against a ROM-resident
  constant and auto-repaired (rewritten) on mismatch.
- **Block 1** (file offset `0x08..0x0F`) holds an 8-byte **mode/identity tag** that is blank (`0xFF`×8,
  i.e. factory-erased EEPROM) in `cap-00` and becomes the reversed ASCII text `"LCDUNIT"` in `cap-01`. The
  byte-diff between the two capture files is *exactly* these 8 bytes — nothing else in either file differs.
  The writer that produces this transition (`FUN_080003b4`) and the full caller chain down to the DMA3
  bit-serial EEPROM driver were traced statically.
- There is **no checksum, CRC, or additive integrity field anywhere in the traced save path**. Integrity is
  enforced purely by exact-match string comparison against fixed ROM constants, with the save engine
  reconstructing/rewriting the block whenever the comparison fails.

What remains **open** (static-only or unknown):

- The exact ROM-resident string constants compared against (`_DAT_0800021c`, `_DAT_08000234`,
  `_DAT_0800024c`, `_DAT_08000264`, `_DAT_0800027c`, and the block-0 magic `_DAT_0800d164`) are referenced
  only as data pointers in the decompilation — their literal byte contents are not present in the supplied
  `.c`/callgraph files, so we cannot prove *which* of the 5 candidate identity tags maps to which numeric
  mode index, beyond the one tag ("LCDUNIT") we can directly observe mutating into the `.sav` file.
  Only two capture snapshots are present, and only 1 of 64 possible 8-byte blocks is observed in a non-blank
  state beyond block 0, so blocks `0x02..0x3F` remain **UNKNOWN** (never observed non-blank).
- The precise bit-count breakdown inside the DMA3 bit-serial transfers (`FUN_0800f78c` calls with `9`,
  `0x44`, `0x49`, `0x80000000`-tagged lengths) is consistent with, but not independently provable beyond,
  the publicly documented GBA EEPROM read/write serial protocol (2 start bits + 6-bit address + 64 data bits
  + 1 stop bit for writes; 2+6+1 request / 4 dummy + 64 data bits response for reads). We rely on this
  generic, publicly-documented hardware protocol (not game-specific research) to interpret the bit counts.

## 2. Physical Media, Slot Geometry & Redundancy

| Property | Value | Evidence |
|---|---|---|
| Media kind | EEPROM, 6-bit block addressing (512 B addressable) | `param_1 < 0x40` guards in `FUN_0800f810`/`FUN_0800f960`/`FUN_0800fae8`/`FUN_0800d03c`/`FUN_0800d0c4` |
| `.sav` container size | 8192 bytes | `saves/*.sav` file size |
| Addressable save space actually used | 512 bytes (`0x000`–`0x1FF`) | 64 blocks × 8 bytes; matches tool-reported active range `0x0001..0x0200` |
| Block size | 8 bytes | `undefined1 auStack_10 [8]` buffers throughout `FUN_0800d130`/`FUN_080001e4`/`FUN_080003b4`; `asStack_20[4]` (4×16-bit=8 bytes) in `FUN_0800fae8` |
| Fill byte (unwritten EEPROM) | `0xFF` | Observed in both `.sav` files outside active range, and in block 1 of `cap-00` before it is written |
| Slots observed in use | Block 0 (validity tag), Block 1 (mode/identity tag) | Direct byte inspection + call sites `FUN_0800d0c4(0,...)`/`FUN_0800d03c(0,...)` (block 0) and `FUN_0800d0c4(1,...)`/`FUN_0800d03c(1,...)` (block 1) |
| Redundancy / mirroring | **None observed.** Each block is a single copy; no second copy or generation counter was found anywhere in the traced code or in the 512-byte active region. | Absence of any second write to the same logical data at a different block address in the traced functions |
| Selection rule | Not a multi-save-slot game in the traditional sense — this is a **factory/engineering diagnostic test program**. Block 0 is a fixed validity sentinel; Block 1 selects which hardware sub-test/mode the aging cartridge resumes into. | Title string ("Test Program"), `FUN_080001e4` dispatch returning mode index 0–5, `FUN_080003b4` mode-set writer |

## 3. Save Writer, Reader & Caller-Chain Architecture

### 3.1 Low-level hardware I/O driver (EEPROM serial bitstream over DMA3, `0x0D000000`)

| Addr | Role | Notes |
|---|---|---|
| `0x0800f78c` | **Core DMA3 bit-serial transfer primitive.** `FUN_0800f78c(src, dst, bitcount)` stores src/dst/`bitcount\|0x80000000` into MMIO-adjacent globals and performs an indirect ("could not recover jumptable") call — consistent with the standard GBA DMA3-triggered EEPROM serial transfer idiom (transfers `bitcount` bits between CPU memory and `0x0D000000`). | Leaf driver primitive; no further decomposition possible from this decompilation. |
| `0x0800f960` | **EEPROM block WRITE.** Serializes an 8-byte (4×u16) buffer `param_2` into a 73-bit stream (`2` start bits `11` + `6`-bit block address `param_1` + `64` data bits + `1` stop bit), transmits it via `FUN_0800f78c(buf, 0x0D000000, 0x49)` (0x49=73 bits), asserts/maintains the write-enable condition via `FUN_0800f690`, busy-waits on bit 0 of `0x0D000000` (ready flag) using `FUN_0800f774` as the poll body, then tears down via `FUN_0800f718`. | `0x49` = 73 = 2+6+64+1, exactly the documented GBA EEPROM write bit count for 6-bit (512-byte) addressing. |
| `0x0800f810` | **EEPROM block READ.** Builds a 9-bit request (`2` start bits + `6`-bit address + `1` stop bit) via `FUN_0800f78c(req, 0x0D000000, 9)`, then clocks in the `0x44`=68-bit response (4 dummy bits + 64 data bits) via `FUN_0800f78c(0x0D000000, resp, 0x44)`, and deserializes the 64 response bits into 4×u16 words written to `param_2+6` descending. | `9` = 2+6+1 request bits; `0x44`=68 = 4+64 response bits — matches the documented GBA EEPROM read protocol. |
| `0x0800f690` | Write-enable / status-prep helper called at the start of `FUN_0800f960`'s write sequence. | Supporting primitive, no independent save semantics. |
| `0x0800f718` | Write-sequence teardown/restore helper called at the end of `FUN_0800f960`. | Supporting primitive. |
| `0x0800f774` | Busy-wait poll body invoked in `FUN_0800f960`'s ready-wait loop. | Supporting primitive. |
| `0x0800fd2c` | Software 32-bit unsigned division/shift routine. Flagged by the extraction tool as an MMIO-seed candidate but **contains no MMIO/EEPROM access whatsoever** — it is a generic compiler-support division helper with no callers in the traced graph. **Excluded from the save-format mapping as a false positive.** | No bus/MMIO touch in the decompiled body. |

### 3.2 Verify-after-write wrapper

- **`0x0800fae8` — `EepromWriteVerify(block, expected_data)`**: calls `FUN_0800f810(block, readback_buf)`
  (READ) into an uninitialized local, then compares the 4×16-bit words of `readback_buf` against
  `expected_data` word-by-word; returns `0x8000` on first mismatch, `0` if all 4 words match.
  Caller: `FUN_0800d03c` only (traced via `ghidra/callgraph.json`).

### 3.3 Mid-level block Read/Write wrappers (IRQ-safe, device-type-selecting)

| Addr | Role | How mapped |
|---|---|---|
| `0x0800d0c4` | **`ReadBlock(block, out_buf)`.** Disables IRQ context via `FUN_0800bcc4`, selects EEPROM device-type handle 0 via `FUN_0800f640(0, &_DAT_0800d120)`, calls `FUN_0800f810` (low-level READ), restores IRQ state via `FUN_0800bd88`. | Direct call-site read in decompiled body; confirmed sole callee is the READ primitive. |
| `0x0800d03c` | **`WriteAndVerifyBlock(block, in_buf)`.** Same IRQ-disable/device-select bracket, calls `FUN_0800f960` (low-level WRITE) then `FUN_0800fae8` (verify-by-readback), ORs failure bits (`2`=write path nonzero, `4`=verify mismatch) into a status word, restores IRQ state, returns status. | Call sites confirmed in `ghidra/callgraph.json` (`callers: ["0x0800d130"]`) and directly in `FUN_080001e4`'s use of the sibling read path plus `FUN_080003b4` (see below) calling it as `func_0x0800d03c`. |
| `0x0800bcc4` / `0x0800bc64` / `0x0800bc94` | IRQ-disable-and-save-state helper triple (classic `REG_IME`/`REG_IE`-style save/restore idiom — saves current interrupt-enable state, clears it, and snapshots pending IRQ-handler slots before the EEPROM transfer). | Standard GBA BIOS-adjacent idiom; generic, not game-specific. |
| `0x0800bd88` | Restores the state saved by `0x0800bcc4` after the transfer completes. | Paired with `0x0800bcc4` in every I/O wrapper. |
| `0x0800f640` | Selects a save-device-type handle (index `<4`, i.e. one of SRAM/Flash512/Flash1M/EEPROM-style driver vtables) by index and returns its pointer through an out-parameter. Called with index `0` immediately before every low-level transfer. | Confirms a generic multi-backend SDK save abstraction underlies the EEPROM path used here. |

### 3.4 High-level callers: validity check, mode-dispatch, and mode-set — every traced caller

**`0x0800d130` — `CheckAndRepairMagic()`** (top of the save subsystem; no static callers found in
`ghidra/callgraph.json` — it is almost certainly invoked indirectly from the title's boot/init sequence via
the same kind of indirect jumptable seen throughout this binary):
```
FUN_0800d0c4(0, buf)                       // read block 0 (validity tag) into buf
if (strcmp(MAGIC_CONST, buf) != 0) {       // FUN_0800ff1c
    build_tag(buf, MAGIC_CONST)             // FUN_0800fedc — formats the canonical tag into buf
    if (FUN_0800d03c(0, buf) != 0)          // write+verify block 0
        return 1;   // repaired/initialized
}
return 0;           // already valid, no repair needed
```
*How mapped:* direct body inspection; both read and write targets are block **0**, matching the file offset
(`0x00`) of the constant tag byte-identical across both `.sav` samples. The in-RAM struct mutated is the
8-byte stack buffer `buf` itself — this routine has no persistent RAM mirror beyond the stack; it is a
pure validate-and-flush operation, not a cached-RAM-then-flush design.

**`0x080001e4` — `ReadModeIndex()`**, called from `0x080001a0` (which gates on a hardware/BIOS condition
`(~*_DAT_080001cc & 0x3ff) == 0x300` before deciding whether to call it at all):
```
if (FUN_08000290() == 0) {                  // ROM header/title sanity check (unrelated to save; no EEPROM access)
    if (FUN_0800d130() == 1) return 3;       // magic was just repaired -> default mode index 3
    FUN_0800d0c4(1, buf);                    // read block 1 (mode/identity tag)
    if      (strcmp(TAG1, buf)==0) return 1;
    else if (strcmp(TAG2, buf)==0) return 2;
    else if (strcmp(TAG3, buf)==0) return 3;
    else if (strcmp(TAG4, buf)==0) return 4;
    else if (strcmp(TAG5, buf)==0) return 5;
    else return -1;                          // unrecognized tag
} else return 0;
```
*How mapped:* direct body inspection of `FUN_080001e4`; block index `1` passed to `FUN_0800d0c4` matches
file offset `0x08`, exactly the offset of the observed `"LCDUNIT"` tag mutation. The five `_DAT_*`
constants are the five known mode identities; their literal text is **not present** in the supplied
decompilation (data section not dumped), so only the mapping *mechanism* is `CONFIRMED_STATIC` — the
specific index↔string pairing beyond the one observed ("LCDUNIT") is `UNKNOWN`.

**`0x080003b4` — `SetModeTag(mode_index)`** (the writer that actually produces the observed `cap-00`→`cap-01`
mutation):
```
void SetModeTag(int mode_index) {
    switch (mode_index) {
      case 1: build_tag(buf, _DAT_080003e0); break;
      case 2: build_tag(buf, uRam080003f0);  break;
      case 3: build_tag(buf, uRam08000400);  break;
      case 4: build_tag(buf, uRam08000410);  break;
    }
    status = FUN_0800d03c(1, buf);           // write+verify block 1
    if (status != 0) { ... drives on-screen UI feedback / further hardware test loop ... }
}
```
*How mapped:* direct body inspection; the only write target in this function is block **1**
(`FUN_0800d03c(1, buf)`), and `buf` is populated exclusively by `FUN_0800fedc` from one of four candidate
mode-name constants selected by `param_1`. This is the exact and only writer we traced for file offset
`0x08..0x0F`, and its invocation is consistent with the observed diff (blank→`"LCDUNIT"`). The subsequent
code (`FUN_0800bf0c`, `FUN_0800c554`, polling on `iRam08000444`, writing `puRam080004e0`/`puRam080004a0`
structures) drives on-screen diagnostic UI/controller-state feedback for the aging-test harness and does
**not** touch EEPROM further — it is downstream UI, not additional save data.

**RAM mirror note:** no persistent EWRAM/IWRAM (`0x02xxxxxx`/`0x03xxxxxx`) staging structure for the save
data was found anywhere in the traced functions. Every read/write wrapper operates directly on an 8-byte
**stack** buffer (`auStack_10`/`auStack_94`/`buf`) that is filled immediately before a single `ReadBlock`/
`WriteAndVerifyBlock` call and discarded on return. This is consistent with the small (512-byte), two-field
nature of this title's save data — there is no larger in-RAM "save struct" to mirror.

## 4. Magic Signatures & Checksum / Integrity Algorithm

**No checksum, CRC, sum, or XOR integrity field exists anywhere in the traced save path.** Every
integrity/validity check found in `ghidra/decompiled.c` is an exact-match string comparison
(`FUN_0800ff1c`, a word-optimized `strcmp`) between the stored 8-byte block and a fixed ROM constant,
with automatic reconstruction (not rejection) on mismatch — see §3.4.

### Magic tag encoding (verified against both `.sav` files)

Both observed tags store their ASCII content **byte-reversed**, preceded by a `0x00` byte, inside an
8-byte block:

- Block 0, bytes `0x00..0x07`: `00 20 4D 4F 52 50 45 45`. Bytes `0x01..0x07` reversed read as ASCII
  `"EEPROM "` (trailing space). Identical in **both** `.sav` files.
- Block 1, bytes `0x08..0x0F`: `0xFF`×8 in `cap-00` (unwritten EEPROM); `00 54 49 4E 55 44 43 4C` in
  `cap-01`. Bytes `0x09..0x0F` reversed read as ASCII `"LCDUNIT"`.

This reversed-string layout is consistent with `FUN_0800fedc`'s construction pattern: it invokes a
formatting helper (`func_0x08010050`) to write the candidate tag into the buffer, then unconditionally
sets the buffer's first byte to `0` (`*apuStack_6c[0] = 0;`) — i.e., the formatter writes the string
right-to-left into the buffer and the wrapper null-terminates the "front" (lowest address) afterward,
yielding the observed `00` + reversed-ASCII pattern.

### Python verification (run against the actual `.sav` files in `saves/`)

```python
import hashlib

def load(path):
    with open(path, "rb") as f:
        return f.read()

d0 = load("saves/cap-00-future-0.sav")
d1 = load("saves/cap-01-future-1.sav")

slot0_d0, slot0_d1 = d0[0:8], d1[0:8]
slot1_d0, slot1_d1 = d0[8:16], d1[8:16]

print("slot0 identical across captures:", slot0_d0 == slot0_d1)              # True
print("slot0 bytes:", slot0_d0.hex())                                        # 00204d4f52504545
print("slot0 reversed ASCII (bytes 1..7):", bytes(reversed(slot0_d0[1:8])))  # b'EEPROM '

print("slot1 cap-00 (unwritten):", slot1_d0.hex())                           # ffffffffffffffff
print("slot1 cap-01:", slot1_d1.hex())                                       # 0054494e5544434c
print("slot1 reversed ASCII (bytes 9..15):", bytes(reversed(slot1_d1[1:8]))) # b'LCDUNIT'

print("only-diff check:", [i for i in range(len(d0)) if d0[i] != d1[i]])
# -> [8, 9, 10, 11, 12, 13, 14, 15]  (exactly block 1, nothing else)
```

**Actual output when run in this workspace:**
```
slot0 identical across captures: True
slot0 bytes: 00204d4f52504545
slot0 reversed ASCII (bytes 1..7): b'EEPROM '
slot1 cap-00 (unwritten): ffffffffffffffff
slot1 cap-01: 0054494e5544434c
slot1 reversed ASCII (bytes 9..15): b'LCDUNIT'
only-diff check: [8, 9, 10, 11, 12, 13, 14, 15]
```

This is **CONFIRMED_VERIFIED**: the only bytes that ever change between the two capture snapshots are
exactly the 8 bytes of block 1, and both block 0 and block 1 decode cleanly under the reversed-ASCII
hypothesis derived from the `FUN_0800fedc` code path.

## 5. Complete Field Map Table

| Offset (hex) | Size | Type / Endianness | RAM Mirror Addr | Writers / Callers | Readers | Observed Values in `.sav` | Confidence | How Mapped & Updated |
|---|---|---|---|---|---|---|---|---|
| `0x00` | 1 | `u8` (fixed `0x00`) | none (stack buf only) | `0x0800d130` → `0x0800fedc` → `0x0800d03c`(0) → `0x0800f960` | `0x0800d130` → `0x0800d0c4`(0) → `0x0800f810` | `0x00` in both files | CONFIRMED_VERIFIED | Leading null byte produced by `FUN_0800fedc`'s `*apuStack_6c[0]=0` after formatting; identical in both samples |
| `0x01..0x07` | 7 | `bytes` (reversed ASCII, "EEPROM "-pattern validity tag) | none | same as above | same as above | `20 4D 4F 52 50 45 45` → reversed `"EEPROM "` | CONFIRMED_VERIFIED | Decoded directly from `.sav` bytes (reversed ASCII); write/compare path traced in `FUN_0800d130` via `strcmp` (`FUN_0800ff1c`) against `_DAT_0800d164` |
| `0x08` | 1 | `u8` (fixed `0x00` when written; `0xFF` when unwritten EEPROM) | none | `0x080003b4` → `0x0800fedc` → `0x0800d03c`(1) → `0x0800f960` | `0x080001e4` → `0x0800d0c4`(1) → `0x0800f810` | `0xFF` (cap-00, unwritten) / `0x00` (cap-01, written) | CONFIRMED_VERIFIED | Same leading-null pattern as block 0, confirmed by direct diff between the two `.sav` snapshots |
| `0x09..0x0F` | 7 | `bytes` (reversed ASCII mode/identity tag; one of ≤5 ROM-constant values) | none | `0x080003b4` (switch on `mode_index` 1–4, selecting one of 4 candidate constants `_DAT_080003e0`/`uRam080003f0`/`uRam08000400`/`uRam08000410`) | `0x080001e4` (classifies against 5 constants `_DAT_0800021c..0800027c`, returns index 1–5 or `-1`, or `3` if block was just repaired) | `0xFF`×7 (cap-00) → `54 49 4E 55 44 43 4C` → reversed `"LCDUNIT"` (cap-01) | CONFIRMED_VERIFIED (mutation + mechanism) / HYPOTHESIS (which numeric mode_index ↔ "LCDUNIT", since literal constant bytes are not present in the supplied decompilation) | Byte-diff between `cap-00`/`cap-01` isolates exactly this field; writer/reader call chain fully traced in code |
| `0x10..0x1FF` | 496 | `bytes` (unknown fields, blocks 2–63) | unknown | unknown (never observed written in either sample) | unknown | `0xFF` (unwritten) in both files | UNKNOWN | Never touched in either of the two captures; no writer for block indices ≥2 was found in the supplied decompilation |
| `0x200..0x1FFF` | 7680 | padding | n/a | n/a (driver never issues block addresses ≥`0x40`) | n/a | `0x00` in both files | CONFIRMED_STATIC | Explained by the hard `param_1 < 0x40` guard present in every low-level EEPROM function; this region is outside the addressable 512-byte EEPROM space entirely — it is container padding, not save data |

## 6. Save Fuzzing & Counterfactual Verification Plan

All mutations below should be tested by writing the modified bytes into a copy of `cap-01-future-1.sav`
(the only sample with a non-blank block 1), then reloading from the `pre`/`post` paired save states once
those states exist for this title (the `states/` directory in this workspace is currently empty — no
paired `.ss` captures were supplied for this packet; this is itself an open item to flag back to the
capture harness per the paired-save-state requirement).

| Offset | Size | Mutation | Checksum repair needed? | Predicted observable effect |
|---|---|---|---|---|
| `0x08` | 1 | Flip `0x00` → `0xFF` (restore to "unwritten" leading byte while leaving `0x09..0x0F` = `"LCDUNIT"` reversed bytes intact) | No (no checksum exists) | `strcmp` in `0x080001e4` will fail to match any of the 5 known tags (leading byte mismatch) → function returns `-1` (unrecognized mode); boot flow should fall through to whatever the caller does for unrecognized mode (untested — flag as open question) |
| `0x09..0x0F` | 7 | Zero out (`0x00`×7), keep `0x08`=`0x00` | No | Tag becomes an 8-byte all-zero string; `strcmp` against all 5 known constants should fail (unless a constant happens to be empty-string) → predict mode index `-1`, same as above |
| `0x08..0x0F` | 8 | Restore to all `0xFF` (simulate fresh/never-written EEPROM) | No | `0x0800d0c4(1, buf)` reads back `0xFF`×8; none of the `strcmp` checks in `0x080001e4` will match → predict `-1` (first-boot/blank mode); this is the *reset-to-factory* counterfactual and is the highest-value, lowest-risk fuzz target |
| `0x00..0x07` | 8 | Corrupt any single byte of the block-0 validity tag (e.g. `0x04`: `0x4F`→`0x00`) | No, but triggers **auto-repair**: `FUN_0800d130`'s `strcmp` will fail, causing the engine to immediately rebuild and rewrite the canonical tag back to `0x00 20 4D 4F 52 50 45 45` on next boot | On reload, block 0 should silently self-heal to the original bytes; block 1 should be unaffected. This is a **matched-duration fresh/restore control**: capture a `.ss` immediately after this boot to confirm the repair write actually happened (predict a new, distinct save-state RAM snapshot showing the EEPROM-write IRQ-disable bracket executing once) |
| `0x10..0x1FF` | any | Write non-`0xFF` garbage into any never-observed block (e.g. block 2, offset `0x10..0x17`) | No (no writer/reader was traced for these blocks in the supplied code, so no checksum can exist for them either) | **Protocol negative control**: since no traced function ever issues a block address ≥2, this mutation should have **zero observable effect** on boot/mode-dispatch behavior. Any observed effect would falsify the "only blocks 0–1 are used" conclusion in §2 and should be treated as a high-priority follow-up (it would imply an untraced writer/reader exists, e.g. gated by a hardware condition — note `0x080001a0`'s `(~*_DAT_080001cc & 0x3ff) == 0x300` BIOS-id gate — that was not exercised during this title's capture) |
| `0x200..0x1FFF` | any | Write garbage anywhere in this region | No | **Protocol negative control**: region is outside the `param_1<0x40`-gated 512-byte address space entirely; predict absolutely no behavioral effect, confirming this is inert container padding rather than save data |

### Open questions to resolve with further evidence

1. What are the literal ROM-constant strings at `_DAT_0800021c`, `_DAT_08000234`, `_DAT_0800024c`,
   `_DAT_08000264`, `_DAT_0800027c` (the 5 mode-tag candidates in `0x080001e4`) and at `_DAT_080003e0`,
   `uRam080003f0`, `uRam08000400`, `uRam08000410` (the 4 writer-side candidates in `0x080003b4`)? A ROM
   rodata dump (not supplied in this packet) would let us map numeric `mode_index` 1–4 directly to tag text
   beyond the single observed `"LCDUNIT"` case.
2. What triggers `0x0800d130`/`0x080001e4`/`0x080003b4` at runtime (their callers are empty in
   `ghidra/callgraph.json`, consistent with indirect/jumptable dispatch throughout this binary)? Tracing an
   actual emulator execution trace through the indirect call sites would confirm the boot-time ordering
   assumed in §3.4.
3. Are blocks `0x02..0x3F` ever written during longer play sessions of the aging/diagnostic test suite
   (e.g. per-subsystem pass/fail logs)? Only 2 short capture snapshots were available in this packet; a
   longer multi-subsystem test run would be needed to observe this.
4. Is the `(~*_DAT_080001cc & 0x3ff) == 0x300` gate in `0x080001a0` a hardware revision/BIOS-version check
   that could unlock additional save paths on different hardware revisions? Untested here.

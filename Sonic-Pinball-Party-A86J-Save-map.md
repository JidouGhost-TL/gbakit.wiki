> **[← Back to Sonic Pinball Party](Sonic-Pinball-Party-A86J)** · **[Save Data Index](Save-Data)** · Release Key: `A86J-r0-cd45bf565840e4b3` · Confidence: `MEDIUM`

**Sample save file:** [download `.sav` (65,536 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/sonic-pinball-party-a86j/sonic-pinball-party-a86j.sav) — raw battery-save dump captured from clean-room emulation.

**Machine-readable format schema:** [save-format.json](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/sonic-pinball-party-a86j/save-format.json) (`gbakit-save-research/1`).

# GBA Save Format Reverse-Engineering Report — Sonic Pinball Party (Japan) (En,Ja,Fr,De,Es,It)

Clean-room analysis derived strictly from this workspace: `saves/*.sav` (2 binaries),
`saves/hexdump_and_diffs.txt`, `ghidra/decompiled.c` (129 functions),
`ghidra/save_related_functions.c` (5 MMIO seeds + neighbours), and
`ghidra/callgraph.json`, plus standard GBA hardware facts (Flash/SRAM window
`0x0E000000`, EWRAM `0x02000000`, IWRAM `0x03000000`, WAITCNT `0x04000204`).
No third-party game-specific source was used.

- Release key: `A86J-r0-cd45bf565840e4b3` · Game code `A86J` · ROM SHA-256 `cd45bf565840e4b32e40e9262acf66ca15be072d5191447e326e48ad2de41565`
- Samples: `cap-00-future-0.sav` (SHA-256 `823781071753ba55…`), `cap-01-future-1.sav` (SHA-256 `08eb3c3ba59e36c1…`)

## 1. Executive Summary & Overall Confidence

**Overall confidence: MEDIUM** (on-disk layout: HIGH; field semantics and RAM addressing: LOW–MEDIUM).

Proven by both decompiled code **and** `.sav` bytes (`CONFIRMED_VERIFIED`):

- Media is **Flash 512Kbit (64 KiB)**, SDK tag `FLASH512_V131`, fill/erased byte `0xFF`.
- The save image is a **ring of 10 rotating 4 KiB (0x1000) sectors** at file offsets
  `0x0000, 0x1000, …, 0x9000`; the remaining `0xA000–0xFFFF` is never used by this format.
- Every sector starts with the 8-byte ASCII magic **`SONIC_PB`** and a **64-bit
  little-endian sequence counter** at `+0x08`. The loader picks the valid sector
  with the largest sequence; the writer writes sector `(sequence − 1) mod 10`.
  This is directly observed: `cap-00` contains only sector 0 (seq 1); `cap-01`
  adds sector 1 (seq 2), byte-identical except byte `0x08`.
- The only integrity check is a **16-bit byte-sum of the first 4 bytes only**
  (`'S'+'O'+'N'+'I' = 0x0139`), stored **big-endian at sector offset `0xFFE`**.
  It matches on all 3 valid copies in the corpus; a full-block sum does **not**
  match. This is a near-constant magic-derived check word, **not** a payload CRC:
  sequence, configuration and all high-score bytes are outside its coverage.
- Default/factory contents (magic, seq = 1, field `0x14` = 100, seven config
  u16s, three byte arrays, u16s at `0xCC/0xCE/0xD0`, and four factory
  high-score tables of 20 entries each: scores 1 000 000 000 down to
  50 000 000 in steps of 50 000 000 with 3-letter names) are fully reconstructed
  from `FUN_080494cc`/`FUN_08030e8c` and match the samples byte for byte.

Static-only (`CONFIRMED_STATIC`): the writer/reader call chains, the
pending-update flag at `+0x11`, the deferred save in `FUN_08049d50`, and the
RAM-mirror staging performed by the loader.

Open / unknown: the exact RAM mirror address of the save struct (Ghidra emits
unresolved `_DAT_08049xxx` pointer constants, so no `0x02xxxxxx`/`0x03xxxxxx`
address is honestly assignable — every `ram_addr` in `save-format.json` is
therefore `null`); the *meanings* of most header fields; the exact opcodes
behind two RAM-driver thunks; whether ring sectors 2–9 are populated in
longer play (only sectors 0–1 observed).

## 2. Physical Media, Slot Geometry & Redundancy

| Property | Value | Evidence |
|---|---|---|
| Media kind | Flash 512Kbit (`flash512`) | Packet metadata `FLASH512_V131@2922596`; Flash command sequences (`0xAA@0x5555`, `0x55@0x2AAA`, `0x90`/`0x80`/`0x30`/`0xA0`/`0xF0`) at `0x0E000000` in `FUN_0805ff48`, `FUN_080605b4`, `FUN_08060650` |
| Total size | 65 536 bytes (0x10000) | Both `.sav` files are 65 536 bytes |
| Erased/fill byte | `0xFF` | All unused sectors are uniformly `0xFF` |
| Sector (slot) size | 0x1000 (4 096) bytes | Every read/write call passes size `0x1000` (`FUN_0806019c(...,0x1000)`, `FUN_08060300(...,0x1000)`); copies occur at 0x1000-aligned file offsets |
| Number of slots | **10** rotating sectors (offsets `0x0000`–`0x9000`) | Loader `FUN_08048dd0` loops `sector < 10`; writer computes `(seq−1) mod 10` via `FUN_08060ef8` |
| Bytes `0xA000–0xFFFF` | Unused (always `0xFF` in samples) | No code path addresses sector ≥ 10 |
| Generation counter | u64 LE at sector `+0x08` (low u32 `+0x08`, high u32 `+0x0C`) | `FUN_080494cc` sets 1/0; `FUN_08049644` increments with carry; observed 1 → 2 |
| Selection rule | Among sectors with valid magic **and** valid check word, choose the largest 64-bit sequence; if none, factory-initialise | `FUN_08048dd0` scan + max-sequence loop; fallback call to `FUN_080492e8` |
| Redundancy model | Write-to-next-sector ring (never overwrites the last good copy in place) | Sector for seq *n* is `(n−1) % 10`; `cap-00`→`cap-01` diff is exactly the addition of sector 1 |

There is **no separate backup/global-config slot**: all 10 sectors are
identical-format generations of the same 0x1000 struct. The PACKET profile's
"active range `0x0–0x1FFF`" is simply sectors 0–1 of this ring in `cap-01`.

One caveat on the selection rule: the loader's max-sequence comparison is
`(seq_high != 0) || (best_low < seq_low)`, which can mishandle high-word/wrap
cases. This is noted as an open question and a fuzzing target (Section 6).

## 3. Save Writer, Reader & Caller-Chain Architecture

### 3.1 Low-level Flash driver (AgbFlash-style, executed from RAM)

The driver is copied from ROM to RAM by `FUN_08060138` and invoked through
unrecovered jumptable thunks at `0x08060894–0x080608d0`; consequently several
low-level roles are proven by their command sequences and call patterns
rather than by recovered bodies.

| Addr | Role | What it does |
|---|---|---|
| `0x0805ff48` | Identify | Unlock `0xAA@0x5555`/`0x55@0x2AAA`, command `0x90`, reads maker/device IDs at `0x0E000000`, then `0xF0` reset (issued twice); also calls `FUN_08060138` to stage the RAM driver |
| `0x08060424` | Identify wrapper | Sets WAITCNT bits (`\| 3`), calls `0x0805ff48`, scans the flash-type table (entry `+0x28` id/name field), copies the matched 0x14-byte device descriptor to globals; called by `0x08048d98` |
| `0x08060138` | Driver staging | Copies the RAM-resident flash driver stub from ROM into a stack/RAM buffer |
| `0x0806019c` | **ReadFlash** | `(sector, offset, dst, size)`; flash address = `(sector << device_shift) + offset + 0x0E000000`, dispatched via thunk `0x080608a0`; for 128 KiB parts (size word `== 0x20000`) first switches bank via `FUN_0805ff24` (sector `>> 4`, in-sector `& 0xF`) |
| `0x08060300` | **WriteFlash** | `(sector, src, size)`; same address computation, source/destination swapped relative to ReadFlash; always called with size `0x1000` by the save paths |
| `0x080605b4` | EraseFlashSector | Sector `< 0x10` only: unlock, `0x80`, unlock again, `0x30` at the sector address, then poll/verify via `0x080608a0`. No direct static caller — reached through the RAM thunk layer |
| `0x08060650` | Program unit | Unlock, `0xA0` program command, writes one unit and verifies; not used by the 0x1000 save path (static-only) |
| `0x0806000c` | Type select | Called as `FUN_0806000c(3, &out)` before every save/init write; selects flash type/timeout profile (name-level semantics are a hypothesis, call pattern is `CONFIRMED_STATIC`) |
| `0x0806089c` | Pre-write thunk | Invoked up to 3 times before each WriteFlash; write proceeds only when it returns 0 — the erase-and/or-verify step (exact opcode unrecovered) |
| `0x08060898` | Init thunk | Called once per sector 0–9 during factory init (`FUN_080492e8`) — per-sector erase/prepare (hypothesis on exact opcode) |
| `0x0805feb8` | Copy (BIOS SWI `0x0B`, CpuSet) | Used as memcpy to stage score tables between the RAM working table (`+0x1E0`) and the save struct (`+0x22C`) |

There is **no EEPROM/DMA3 path and no SRAM byte-copy path** for this format:
all save traffic goes through the Flash window `0x0E000000`.

### 3.2 Checksum, serialisation and orchestration functions

| Addr | Role | Summary |
|---|---|---|
| `0x0804971c` | Checksum | Sums exactly 4 bytes from the save-struct base into an `s16` (Section 4) |
| `0x080494cc` | Factory init / serialise | Clears the struct, writes magic, seq = 1, `+0x14` = 100, config defaults (Section 5), stages factory score tables via `0x08030e8c` + `0x0805feb8`, then computes and stores the check word |
| `0x08030e8c` | Default score builder | Builds 4 tables × 20 entries in the RAM working buffer: score pair = 1 000 000 000 − 50 000 000·i (64-bit), name chars at entry `+8` |
| `0x08048dd0` | **LoadSave / deserialise** | See chain below |
| `0x080492e8` | Factory write | Prepares sectors 0–9 (`0x08060898`), builds defaults (`0x080494cc`), writes sector 0 (`0x08060300`, size 0x1000) with up to 3 pre-write attempts |
| `0x08049644` | **SaveGame / flush** | Increments the 64-bit sequence, recomputes the check word, sector = `(seq−1) % 10` (`0x08060ef8`, a 64-bit modulo helper — not a checksum), `0x0806000c(3,…)`, up to 3× (`0x0806089c` then `0x08060300`) |
| `0x080498f4` | Save trigger | Copies RAM `+0x6E0` → RAM `+0x72C` (u16), then if a global flag is non-zero calls SaveGame. No static caller in `callgraph.json` — reached via jumptable/state dispatch |
| `0x08049d50` | Deferred save | If struct byte `+0x11 != 0` and `FUN_0805dbdc()` ≤ a threshold global: stores that value at `+0x14`, clears `+0x11`, calls SaveGame. Also invoked at the end of LoadSave |
| `0x0803a09c` | Config mirror | After load: if a flag word is 0, installs the default 7 u16s; otherwise copies struct `+0x18..0x24` into a RAM u16 array |
| `0x08060ef8` | 64-bit modulo | Used only for `(seq−1) % 10` ring-sector selection |

### 3.3 ALL traced caller chains

**How callers were mapped.** Direct `func_0x…`/`FUN_…` call sites in
`ghidra/decompiled.c` were extracted and cross-checked against
`ghidra/callgraph.json` (129 nodes). Where Ghidra ends a function with an
`UNRECOVERED_JUMPTABLE` indirect jump, the callee is reported as
static/hypothesis rather than verified. RAM-struct mutations are read from
the assignment statements in each caller's body; file offsets equal struct
offsets because the whole 0x1000 struct is flushed verbatim.

1. **Boot → Load.** `FUN_08006ef4` (boot/init main) calls `FUN_08048dd0` at
   `decompiled.c` line 2477, after early hardware init.
   `FUN_08048dd0` first calls `FUN_08048d98`, which zeroes the RAM save
   buffer and identifies the chip (`FUN_08060424` → `FUN_0805ff48`).
2. **Load scan.** `FUN_08048dd0` calls `FUN_0806019c(sector, 0, ram_buf,
   0x1000)` for sectors 0–9. Per sector it compares the first 8 bytes
   against `SONIC_PB`, then requires `FUN_0804971c()` to equal the
   big-endian word at `+0xFFE`. Valid sectors compete on the 64-bit
   sequence at `+0x08`; the winner is re-read into the RAM struct.
3. **Load staging (how the loader mutates RAM).** `*(global) = *(struct +
   0x14)`; byte-copies `+0x30..0x35` (6 B), `+0x36..0x39` (4 B) and
   `+0x3A..0x49` (16 B) to three RAM arrays; stages the four score tables
   from struct `+0x22C` to the RAM working table `+0x1E0` via
   `FUN_0805feb8` (20 entries × 4 tables); copies u16 `+0xCC` → RAM
   `+0x80`, `+0xCE` → RAM `+0x82`, and one further u16 (hypothesised
   `+0xD2`) → RAM `+0x6E0`; calls `FUN_0803a09c` (config mirror) and
   finally `FUN_08049d50` (flush any pending update).
4. **No valid sector → factory init.** `FUN_08048dd0` calls
   `FUN_080492e8`, which prepares sectors 0–9, builds the default struct
   with `FUN_080494cc`, and writes sector 0. (Also reached directly when
   flash identification in `FUN_08048d98` fails, after a `FUN_080494cc`
   build in RAM only.)
5. **Explicit save.** `FUN_080498f4` (jumptable entry, no static caller)
   mirrors RAM `+0x6E0` → `+0x72C` and, if its global flag is set, calls
   `FUN_08049644` (SaveGame).
6. **Deferred save.** `FUN_08049d50` — called from LoadSave and as a
   standalone jumptable entry — is the only caller besides `0x080498f4`
   of SaveGame: it writes a freshly computed value (`FUN_0805dbdc()`,
   semantics untraced) into struct `+0x14`, clears the pending flag
   `+0x11`, and flushes.

No other function in the 129-function decompilation writes the save
struct: a search for the struct-relative offsets `0x22C`/`0x1E0`/`0x6E0`/
`0x72C` across `ghidra/decompiled.c` returns only the functions above.

## 4. Magic Signatures & Checksum / Integrity Algorithm

### 4.1 Magic

`SONIC_PB` (hex `53 4F 4E 49 43 5F 50 42`) at sector offset `0x00`, written
by `FUN_080494cc` (8-byte copy into struct `+0`) and compared byte-by-byte
(first 8 bytes) by `FUN_08048dd0` for every candidate sector.
`verified_in_code = true`, `verified_in_sav = true` (present in all three
valid copies; the PACKET profile's `9SONIC_PB` string is this magic
preceded by the preceding byte in ROM, not a file signature).

### 4.2 Checksum — exact algorithm

Decompiled proof, `FUN_0804971c` (`decompiled.c`
lines 3616–3632):

```c
short FUN_0804971c(void) {
  byte *pbVar3 = (byte *)*_DAT_0804973c;   // save-struct base
  short sVar1 = 0; ushort uVar2 = 0;
  do { sVar1 = sVar1 + (ushort)*pbVar3; pbVar3 = pbVar3 + 1; uVar2 = uVar2 + 1; }
  while (uVar2 < 4);
  return sVar1;
}
```

- **Formula:** `s = (b[0] + b[1] + b[2] + b[3]) & 0xFFFF` — a plain byte
  sum over **covered range `[0x000, 0x004)` only**, no seed, no complement,
  no XOR/CRC.
- **Storage:** big-endian split by both writers — `FUN_080494cc` and
  `FUN_08049644` store `(s >> 8)` at one `_DAT`-relative offset and
  `(s & 0xFF)` at the next; the only location in the samples matching
  that hi/lo pattern is sector offset **`0xFFE` (hi) / `0xFFF` (lo)**.
  The loader reconstructs it as `CONCAT11(byte@0xFFE, byte@0xFFF)`.
- Because `b[0..3]` is the constant `SONI`, the stored value is the
  constant **`0x0139`** (`0x53+0x4F+0x4E+0x49 = 313`) for every valid save
  this game can produce. It is a magic-derived check word, not an
  integrity check over the payload.

### 4.3 Python verification against the real `.sav` files

Run in this workspace (`python3`, `struct`); output reproduced verbatim:

```
cap-00-future-0.sav size 65536 sha256 823781071753ba55
 sector0 off=0x0000 seq=1 stored@0xFFE=0x0139 sum(b[0:4])=0x0139 match=True full_sum=0xD2C7 full_match=False
 sector1..9: magic_absent all_ff=True
cap-01-future-1.sav size 65536 sha256 08eb3c3ba59e36c1
 sector0 off=0x0000 seq=1 stored@0x0139 sum(b[0:4])=0x0139 match=True full_sum=0xD2C7 full_match=False
 sector1 off=0x1000 seq=2 stored@0xFFE=0x0139 sum(b[0:4])=0x0139 match=True full_sum=0xD2C8 full_match=False
 sector2..9: magic_absent all_ff=True
```

Reproduction snippet:

```python
import struct
d = open("saves/cap-01-future-1.sav","rb").read()
for sec in range(10):
    b = d[sec*0x1000:(sec+1)*0x1000]
    if b[:8] == b"SONIC_PB":
        stored = struct.unpack_from(">H", b, 0xFFE)[0]  # big-endian at 0xFFE
        print(sec, hex(stored), hex(sum(b[0:4]) & 0xFFFF), stored == (sum(b[0:4]) & 0xFFFF))
```

The falsification column matters: the full-block sums (`0xD2C7`/`0xD2C8`,
which even differ between seq 1 and seq 2) do **not** equal the stored
word, ruling out whole-sector coverage; the 4-byte sum matches on all
three copies. Confidence: **CONFIRMED_VERIFIED**.

## 5. Complete Field Map Table

Offsets are sector-relative (add the sector base `0x0000, 0x1000, …,
0x9000` for absolute file offsets). “RAM Mirror Addr” is `—` throughout:
the Ghidra dump leaves the struct base in unresolved `_DAT_` constants,
so no EWRAM/IWRAM address can be honestly assigned (see Open Questions in
`save-format.json`). Writers/readers use `FUN_` addresses; `494cc` =
`FUN_080494cc` (factory init), `49644` = `FUN_08049644` (SaveGame),
`48dd0` = `FUN_08048dd0` (LoadSave).

| Offset (hex) | Size | Type / Endianness | RAM Mirror Addr | Writers / Callers | Readers | Observed Values in .sav | Confidence | How Mapped & Updated |
|---|---|---|---|---|---|---|---|---|
| 0x000 | 8 | ascii | — | 0x080494cc | 0x08048dd0 | `SONIC_PB` (all 3 copies) | CONFIRMED_VERIFIED | 8-byte copy by init; loader byte-compare per sector |
| 0x008 | 8 | u64_le (2×u32_le) | — | 0x080494cc (=1), 0x08049644 (increment) | 0x08048dd0 | 1 (sector 0), 2 (sector 1) | CONFIRMED_VERIFIED | 64-bit increment w/ carry in SaveGame; loader picks max; writer sector=(seq−1)%10 |
| 0x010 | 1 | u8 | — | 0x080494cc (=0) | — | 0 | CONFIRMED_STATIC | Init store `*(u8*)(+0x10)=0` |
| 0x011 | 1 | u8 flag | — | 0x080494cc (=0), 0x08049d50 (clear) | 0x08049d50 | 0 | CONFIRMED_STATIC | Pending-update flag: if set, 0x08049d50 writes FUN_0805dbdc() to 0x14, clears it, saves |
| 0x012 | 2 | bytes | — | 0x080494cc (clear) | — | `00 00` | HYPOTHESIS | Struct padding; zero in all copies |
| 0x014 | 4 | u32_le | — | 0x080494cc (=100), 0x08049d50 | 0x08048dd0 | 100 | CONFIRMED_STATIC | Default 100; conditionally overwritten by 0x08049d50; loader copies to a RAM global. Meaning unknown |
| 0x018 | 2 | u16_le | — | 0x080494cc (=8) | 0x0803a09c | 8 | CONFIRMED_STATIC | Config array index 0; mirrored to RAM by 0x0803a09c after load |
| 0x01A | 2 | u16_le | — | 0x080494cc (=1) | 0x0803a09c | 1 | CONFIRMED_STATIC | Config index 1 |
| 0x01C | 2 | u16_le | — | 0x080494cc (=0x20) | 0x0803a09c | 32 | CONFIRMED_STATIC | Config index 2 |
| 0x01E | 2 | u16_le | — | 0x080494cc (=1) | 0x0803a09c | 1 | CONFIRMED_STATIC | Config index 3 |
| 0x020 | 2 | u16_le | — | 0x080494cc (=0x200) | 0x0803a09c | 512 | CONFIRMED_STATIC | Config index 4 |
| 0x022 | 2 | u16_le | — | 0x080494cc (=0x100) | 0x0803a09c | 256 | CONFIRMED_STATIC | Config index 5 |
| 0x024 | 2 | u16_le | — | 0x080494cc (=2) | 0x0803a09c | 2 | CONFIRMED_STATIC | Config index 6 |
| 0x026 | 10 | bytes | — | 0x080494cc (clear) | — | all 0x00 | HYPOTHESIS | Reserved |
| 0x030 | 6 | bytes | — | 0x080494cc (`01 01 00 01 00 00`) | 0x08048dd0 | `01 01 00 01 00 00` | CONFIRMED_STATIC | Per-byte defaults in init; loader copies +0x30..0x35 to a RAM array. Per-byte meaning unknown |
| 0x036 | 4 | bytes | — | 0x080494cc (clear) | 0x08048dd0 | all 0x00 | CONFIRMED_STATIC | Loader copies +0x36..0x39 to a second RAM array |
| 0x03A | 16 | bytes | — | 0x080494cc (clear) | 0x08048dd0 | all 0x00 | CONFIRMED_STATIC | Loader copies +0x3A..0x49 to a third RAM array |
| 0x04A | 130 | bytes | — | 0x080494cc (clear) | — | all 0x00 | UNKNOWN | Reserved; no traced reader/writer |
| 0x0CC | 2 | u16_le | — | 0x080494cc (=1) | 0x08048dd0 | 1 | CONFIRMED_STATIC | Loader copies → RAM struct +0x80 |
| 0x0CE | 2 | u16_le | — | 0x080494cc (=1) | 0x08048dd0 | 1 | CONFIRMED_STATIC | Loader copies → RAM struct +0x82 |
| 0x0D0 | 2 | u16_le | — | 0x080494cc (=1) | — | 1 | CONFIRMED_STATIC | Init store only |
| 0x0D2 | 2 | u16_le | — | 0x080494cc (=0, via unresolved `_DAT` offset) | 0x08048dd0, 0x080498f4 | 0 | HYPOTHESIS | Loader copies this u16 → RAM +0x6E0; 0x080498f4 mirrors RAM +0x6E0 → +0x72C pre-save. 0xD2 is the only free slot in the cluster; exact offset unprovable from `_DAT` stubs |
| 0x0D4 | 344 | bytes | — | 0x080494cc (clear) | — | all 0x00 | UNKNOWN | Reserved (RAM-side score working table sits at RAM +0x1E0, not here) |
| 0x22C | 320 | bytes (table 0) | — | 0x08030e8c + 0x080494cc | 0x08048dd0 | 20 entries, factory defaults | CONFIRMED_VERIFIED | Staged RAM +0x1E0 → struct +0x22C by 0x0805feb8; loader stages back |
| 0x36C | 320 | bytes (table 1) | — | 0x08030e8c + 0x080494cc | 0x08048dd0 | identical to table 0 | CONFIRMED_VERIFIED | Table stride 0x140 |
| 0x4AC | 320 | bytes (table 2) | — | 0x08030e8c + 0x080494cc | 0x08048dd0 | identical to table 0 | CONFIRMED_VERIFIED | Table stride 0x140 |
| 0x5EC | 320 | bytes (table 3) | — | 0x08030e8c + 0x080494cc | 0x08048dd0 | identical to table 0 | CONFIRMED_VERIFIED | Table stride 0x140 |
| 0x22C+entry·0x10 | 16 | entry: u64_le score @+0, char[8] name @+8 | — | 0x08030e8c | score-display code (outside traced set) | e0: 1000000000/`SON`, e1: 950000000/`TAI`, …, e19: 50000000/`SEG` | CONFIRMED_VERIFIED | Entry stride 0x10, 20 entries/table; names SON TAI KNU AMY CLA ELL NIG AMI BIN BON CHU REA WIS CHA PIA EGG RIO SHA ROU SEG (3 letters, NUL-padded); score high word always 0 in samples. All 80 entries parsed and identical across tables/copies |
| 0x72C | 210 | bytes | — | 0x080494cc (clear) | — | all 0x00 | UNKNOWN | Reserved. (RAM +0x72C is a working-struct offset in 0x080498f4, not this file offset) |
| 0x7FE | 2048 | bytes | — | 0x080494cc (clear) | — | all 0x00 | UNKNOWN | Zero tail of the 0x1000 sector image |
| 0xFFE | 2 | u16_be | — | 0x080494cc, 0x08049644 | 0x08048dd0 | `01 39` (0x0139) | CONFIRMED_VERIFIED | Hi byte @0xFFE, lo byte @0xFFF; value = sum of bytes [0,4). See Section 4 |

Field tiling check (performed in Python): the rows above cover
`0x000–0x1000` exactly once with no gaps or overlaps.

## 6. Save Fuzzing & Counterfactual Verification Plan

No paired `.ss` save states exist in this corpus (`states/` is empty), so
every test below is a `.sav`-only reload test: mutate a copy of
`cap-01-future-1.sav` (which has two valid generations), boot the ROM with
it, and observe (a) which generation's data the game presents, (b) whether
a new sector appears in the `.sav` after boot/save, and (c) score/config
screens. **Checksum repair rule (only needed for mutations inside
`[0x000,0x004)`):** recompute `s = sum(b[0:4]) & 0xFFFF`, write `s>>8` at
sector+0xFFE and `s&0xFF` at sector+0xFFF. All other mutations below are
predicted to need **no** repair — that prediction is itself the sharpest
test of the Section 4 coverage conclusion.

| # | Mutation (newest sector = sector 1, base 0x1000) | Repair? | Predicted observable |
|---|---|---|---|
| 1 | Byte 0x1000: magic `S`→`X` | No | Sector 1 rejected (magic compare); game loads sector 0 (seq 1) — older generation's data appears, no factory reset |
| 2 | Bytes 0x1FFE–0x1FFF: check word → `00 00` | No | Sector 1 rejected (check-word compare in `FUN_08048dd0`); fallback to sector 0. Proves the check word is consulted |
| 3 | Sector1 +0x08: seq low u32 2 → 0 (or sector0 seq → 99) | **No** | Selection flips to the sector with the now-largest sequence. If accepted without repair, sequence is proven outside checksum coverage |
| 4 | Sector1 +0x22C: table-0 entry-0 score 1000000000 → 2000000000 | **No** | **Key test:** edited score visible on the high-score screen after reload. Acceptance falsifies any whole-payload-checksum hypothesis; rejection would falsify Section 4 |
| 5 | Sector1 +0x234: name `SON`→`XXX` | No | Edited name shown in score table |
| 6 | Sector1 +0x18: config u16 8 → 9 (one at a time for +0x18..+0x24) | No | Accepted; exactly one option/setting changes on the options screen — identifies each config u16's meaning |
| 7 | Sector1 +0x14: 100 → 42 | No | Accepted; loader copies it to a RAM global — watch which counter/display changes. Identifies field 0x14 |
| 8 | Sector1 +0x11: 0 → 1 | No | On boot, `FUN_08049d50` may overwrite +0x14, clear the flag and immediately flush: a **new sector** (sector 2, seq 3) appears in the `.sav` after a single boot with no gameplay save |
| 9 | Erase sector 1 entirely (fill 0x1000–0x1FFF with `0xFF`) | No | Fallback to sector 0; the next in-game save recreates sector 1 with seq 2 |
| 10 | Corrupt magic in **both** populated sectors | No | No valid sector → `FUN_080492e8` factory init: sector 0 rewritten with seq 1, field 100, factory score tables; all progress lost. Distinguishes reset-to-default from fallback-to-older |
| 11 | Crafted sequence wrap: sector0 seq = `0xFFFFFFFF_FFFFFFFF`, sector1 seq = 1 | No | Tests the loader's '(high!=0) ·  · (best_low<seq_low)' comparison edge case; record which sector is chosen and whether the next save wraps to sector 0 |
| 12 | Fill sectors 2–9 with copies of sector 1 but seq = 3..10 | No (each copy already has a valid check word) | Loader must pick seq 10 (sector 9); next save computes `(11−1)%10 = 0` and overwrites sector 0. Proves the full 10-sector ring beyond the two observed generations |
| 13 | Truncate/extend the `.sav` (32 KiB / 128 KiB) | No | Media-size handling probe: format only ever addresses sectors 0–9 (0xA000 bytes); observe whether the emulator/Flash layer still loads sectors 0–1 identically |

Predictions 3–7 all rest on the verified fact that the check word covers
only bytes `0,4)`; any unexpected rejection localises the error to that
conclusion, while acceptance converts the corresponding `CONFIRMED_STATIC`
field semantics into observed behaviour. Tests 1, 2 and 10 separately pin
the magic gate, the check-word gate and the factory-reset path.

## Appendix — Method & Corpus Integrity

- All 129 functions in `ghidra/decompiled.c` and every node/edge of
  `ghidra/callgraph.json` were enumerated; save-relevant functions were
  identified via the `0x0E000000` MMIO seeds in
  `ghidra/save_related_functions.c` and via calls to the Flash driver
  from the `0x08048xxx–0x08049xxx` orchestration cluster.
- `.sav` analysis (sizes, SHA-256, sector scan, field parsing, 80 score
  entries, checksum verification, field-tiling check) was executed in
  Python in this workspace; decisive output is quoted in Section 4.3.
- Confidence labels follow the packet: `CONFIRMED_VERIFIED` = code +
  `.sav` bytes; `CONFIRMED_STATIC` = decompiled code only; `HYPOTHESIS`
  = reasoned but unproven; `UNKNOWN` = no evidence beyond zero bytes.
- Machine-readable companion: [save-format.json
  (`gbakit-save-research/1`, validated with `python3 -m json.tool`).

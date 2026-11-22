> **[← Back to Sims, The - Bustin' Out](Sims-The-Bustin-Out)** · **[Save Data Index](Save-Data)** · Release Key: `ASIE-r1-c1fc9976b968336f` · Confidence: `MEDIUM`

**Sample save file:** [download `.sav` (8,192 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/sims-the-bustin-out/sims-the-bustin-out.sav) — raw battery-save dump captured from clean-room emulation.

**Machine-readable format schema:** [save-format.json](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/sims-the-bustin-out/save-format.json) (`gbakit-save-research/1`).

# GBA Save Format Report — Sims, The - Bustin' Out (USA) (En,Fr,De,Es,It,Nl) (Rev 1)

Release key: `ASIE-r1-c1fc9976b968336f` · Game code: `ASIE` · ROM SHA-256: `c1fc9976b968336f7f65ba8a13d5e796e41908d047ee1aa6b247ca4222e76427`

Clean-room basis: only `saves/*.sav`, `saves/hexdump_and_diffs.txt`, `ghidra/decompiled.c` (260 functions), `ghidra/save_related_functions.c`, `ghidra/callgraph.json`, and standard GBA hardware addresses supplied in `PACKET.md`. No third-party game data was used.

## 1. Executive Summary & Overall Confidence

**Overall confidence: MEDIUM.**

Proven by both decompiled code AND `.sav` bytes (`CONFIRMED_VERIFIED`):

- The save medium is a 64-Kbit (8,192-byte) serial EEPROM accessed through DMA3 at `0x0D000000`, in 8-byte blocks. The low-level bit-bang/DMA driver, block read/write wrappers, and verify-retry logic are fully traced (Section 3).
- The 16-byte global header at file offset `0x0000` starts with the 8-byte ASCII magic `0000EISA` and ends with a 16-bit additive checksum at `0x000E` such that the sum of the eight big-endian `u16` words in the header is `0 mod 65536`. This was recomputed in Python against both sample saves and matches exactly (Section 4). The little-endian interpretation fails (`0x01FE`), which independently confirms the driver's MSB-first bit assembly.
- The EEPROM is partitioned into one 16-byte header plus four 2,040-byte save slots, followed by 16 unused bytes. The geometry arithmetic in code (`slot * 0xFF + 2` blocks, `0xFF` blocks per slot) reproduces the exact non-`0xFF` spans observed in both `.sav` files.

Static-only (`CONFIRMED_STATIC`, code-proven but not exercisable on the samples):

- Each 2,040-byte slot is validated by the same additive `u16` sum over `0x7F8` bytes; a valid slot must sum to zero, so its final `u16` is the negated partial sum.
- On a blank/invalid header the game writes a default header and writes only the first 5 blocks (40 zero bytes) of each slot. Both samples are exactly in this freshly-initialised state: every slot fails its checksum (`0xFC18`) and is therefore treated as empty.

Open / unknown:

- **No populated slot exists in the corpus.** Both saves contain only the initialised header and zero stubs; all gameplay fields inside the 2,040-byte slot payloads are `UNKNOWN`. Any field map inside a slot would be fabrication.
- **No full-slot gameplay writer was recovered** among the 260 decompiled functions. The only slot writes traced are the 40-byte initialisation stubs. The full-slot flush presumably calls the same block writer with `(slot*0xFF+2, 0xFF, buffer)`, but no such static call site survives Ghidra's unrecovered-jumptable tails. This is stated plainly rather than invented.
- Exact EWRAM addresses of the RAM mirrors cannot be resolved: the decompilation references them only through unresolved ROM literal pointers (`_DAT_0803xxxx`). RAM addresses are therefore reported as `null`/unresolved.
- Header bytes `0x08-0x0D` changed between the two captures in a checksum-compensating way, but their semantic meaning (counters vs. settings) is a hypothesis only.

## 2. Physical Media, Slot Geometry & Redundancy

| Property | Value | Evidence |
|---|---|---|
| Media kind | EEPROM 64-Kbit (`eeprom8k`) | `PACKET.md`; driver DMAs a serial bitstream to/from `0x0D000000` in `FUN_0804ca54`/`FUN_0804cb18` |
| Total size | 8,192 bytes (1,024 blocks × 8 bytes) | Both `.sav` files are 8,192 bytes; block-count limit is read from the EEPROM config struct in the driver |
| SDK save tag in ROM | none detected | `PACKET.md` |
| Fill / erased byte | `0xFF` | Dominant byte in both saves; never-written regions remain `0xFF` |
| Block size | 8 bytes (4 × `u16`) | `FUN_080380cc`/`FUN_080380fc` advance the RAM pointer by 8 and the block address by 1 per iteration |
| Header | Blocks 0-1, file `0x0000-0x000F` (16 bytes) | `FUN_080380cc(0,2,...)` / `FUN_080380fc(0,2,...)` |
| Slot count | 4 slots × 255 blocks (2,040 bytes) | `FUN_08037f7c`: `FUN_080380cc(slot*0xFF+2, 0xFF, buf)`; `FUN_08037cec` initialises 4 slots |
| Unused tail | Blocks 1022-1023, file `0x1FF0-0x1FFF` (16 bytes, all `0xFF`) | Geometry arithmetic; verified `0xFF` in both saves |
| Redundancy | None. No mirror/backup copy of header or slots exists in the layout | Offsets are fully accounted for: 2 + 4×255 + 2 = 1,024 blocks |
| Generation/sequence counter | None identified | No second copy to select between; validity is checksum-only |
| Selection rule | A slot is offered/loaded only if its 2,040-byte additive checksum sums to zero (`FUN_08037f4c` sets a per-slot valid flag); otherwise its 40-byte menu descriptor is zeroed (`FUN_08037c70`) | Code; both samples have all four slots invalid/empty |

Slot layout (file offsets in the emulator `.sav` image, which stores EEPROM blocks consecutively in block-address order):

| Region | Blocks | File offset | Size |
|---|---|---|---|
| Global header | 0-1 | `0x0000-0x000F` | 16 B |
| Slot 0 | 2-256 | `0x0010-0x0807` | 2,040 B |
| Slot 1 | 257-511 | `0x0808-0x0FFF` | 2,040 B |
| Slot 2 | 512-766 | `0x1000-0x17F7` | 2,040 B |
| Slot 3 | 767-1021 | `0x17F8-0x1FEF` | 2,040 B |
| Unused | 1022-1023 | `0x1FF0-0x1FFF` | 16 B |

Observed active (non-`0xFF`) spans in both saves — header `0x0000-0x0037` (trailing zeros of slot 0's stub run into the header span), then 40 zero bytes at each slot start (`0x0808`, `0x1000`, `0x17F8`, and slot 0 at `0x0010`) — match this geometry byte-for-byte, including the 5-block (40-byte) initialisation stub written by `FUN_08037cec`.

There is no backup slot, no A/B ping-pong, and no sequence counter. Integrity relies solely on the additive checksum per region; a corrupted slot is simply treated as empty, and a corrupted header triggers full re-initialisation (Section 3).

## 3. Save Writer, Reader & Caller-Chain Architecture

All addresses are ROM addresses (`0x08xxxxxx`). The call graph in `ghidra/callgraph.json` is incomplete for this cluster because most functions end in `UNRECOVERED_JUMPTABLE` tails; caller mapping below therefore combines `callgraph.json` edges with direct `func_0x...` call sites in `ghidra/decompiled.c` (the method used for every caller listed: text search for the callee's `func_0x` name, then reading the enclosing function body).

### 3.1 Low-level hardware I/O driver (EEPROM via DMA3)

#### `FUN_0804c9d4` — DMA3 transfer primitive

- Signature: `FUN_0804c9d4(src, dst, count_halfwords)`.
- Saves a timing/IRQ global, masks a control register with a timing value taken from the EEPROM config struct (`*(u16*)(cfg+6)`), writes `src`/`dst` to the DMA3 source/destination registers and `count | 0x80000000` (DMA enable, 16-bit unit) to the DMA3 control register (the `0x040000D4` register block supplied in `PACKET.md`; the literal pointers are unresolved `_DAT_0804ca44/48/4c`), then busy-waits on the DMA busy bit (`0x8000` of the control high halfword) and restores the saved global.
- Callers: `FUN_0804ca54`, `FUN_0804cb18` (both in `callgraph.json` and in the decompiled bodies).

#### `FUN_0804ca54` — EEPROM read one 8-byte block

- Signature: `FUN_0804ca54(block_addr, ram_dst)`. Returns a status global via the jumptable tail.
- Masks the address to 16 bits and rejects `block_addr >= *(u16*)(cfg+4)` (the device block count, 1,024 for this 8 KB part).
- Builds the read command bitstream on the stack, most-significant bit first: the address bits (count = `*(u8*)(cfg+8)`, the device address-bit count; 10 bits address 1,024 blocks — the exact config value lives in ROM and is not in this workspace, so the bit count is a strongly-supported inference from the 8,192-byte size, marked accordingly in the JSON), followed by the two leading `1` bits written explicitly (`*puVar5 = 1; puVar5[-1] = 1`).
- DMAs `addr_bits + 3` halfwords to `0x0D000000`, then DMAs `0x44` (68) halfwords back from `0x0D000000` (64 data bits plus turn-around/dummy bits).
- Reassembles the four destination `u16`s MSB-first (`uVar4 = uVar4 << 1 | *puVar5 & 1`, 16 iterations each), storing them from `ram_dst+6` downwards. This MSB-first assembly is why the on-disk checksum verifies big-endian (Section 4).
- Sole caller: `FUN_080380cc` (block-read loop) and `FUN_0804cc78` (verify) — see `callgraph.json`: callers `0x0804cc78` only at this level; the block loop call is visible in the `FUN_080380cc` body.

#### `FUN_0804cb18` — EEPROM write one 8-byte block

- Signature: `FUN_0804cb18(block_addr, ram_src_u16x4, wait_flag)`.
- Expands each of the four source `u16`s into 16 stack bits (MSB-first), appends the address bits, and prefixes the bits `0` then `1` (the write opcode pair, mirror image of the read's `1,1`).
- DMAs `addr_bits + 0x43` (67) halfwords to `0x0D000000` — 64 data bits plus address/command overhead.
- Then polls the EEPROM busy line by reading `0x0D000000 & 1`, using a timer global (`_DAT_0804cc04`, wrap `0xE4`, budget `0x88`) to time out; the `wait_flag` parameter controls whether it waits for the ready edge. This is the serial EEPROM's write-cycle wait.
- Caller: `FUN_0804cd10` only (`callgraph.json` and body).

#### `FUN_0804cc78` — verify one block after write

- Reads the block back via `FUN_0804ca54` into a stack buffer and compares all four `u16`s against the source; returns `0` on match, `0x8000` on the first mismatch.
- Caller: `FUN_0804cd48` only.

#### `FUN_0804cd10` — write wrapper (device-type gate)

- If the config device-type word is not `0x200` (i.e. not the small 512-byte EEPROM geometry), it calls `FUN_0804cb18(addr, data, 0)` and returns its status. For this title the non-`0x200` path is the operative one.
- Caller: `FUN_0804cd48` only.

#### `FUN_0804cd48` — write-with-verify, retry ×3

- Up to three attempts of `FUN_0804cd10` + (on success) `FUN_0804cc78` verify; breaks on a verified write, otherwise returns the error status. This is the only entry point the block layer uses for writes, so every byte that reaches the EEPROM is write-verified up to three times.
- Caller: `FUN_080380fc` only (visible in its body; `callgraph.json` lists no caller for `0x0804cd48` because the block functions' own edges were not recovered — the textual call site is decisive).

#### `FUN_0804c98c` — EEPROM timing/type configuration

- Called as `FUN_0804c98c(0x40)` from the bus-lock function; the `4` / `0x40` / other branches select different timing globals. Treated as the SDK's EEPROM access-timing setup applied before a block transfer burst.

#### `FUN_0803812c` / `FUN_0803815c` — bus lock / unlock

- `FUN_0803812c` saves a control global, applies a mask (`(short)_DAT_08038158`), zeroes a control halfword, and calls `FUN_0804c98c(0x40)`. `FUN_0803815c` restores the saved global. Every multi-block read/write burst is bracketed by this pair, consistent with protecting the DMA3/EEPROM bus from concurrent users.

### 3.2 Block layer

#### `FUN_080380cc` — read N blocks

`FUN_080380cc(start_block, block_count, ram_dst)`: locks the bus, loops `FUN_0804ca54(block, dst); dst += 8; block++`, unlocks. Textual callers (mapped by searching `func_0x080380cc`):

- `FUN_08037f7c` — load one full slot: `FUN_080380cc(slot*0xFF+2, 0xFF, *(mgr+0x10))`.
- `FUN_08037fb4` — read current header into a stack buffer for comparison.
- `FUN_08038074` — read header for validation.

#### `FUN_080380fc` — write N blocks

Identical loop over `FUN_0804cd48`. Textual callers:

- `FUN_08037cec` — initialisation: `FUN_080380fc(block, 5, buf)` for `block = 2, 257, 512, 767` (first 40 bytes of each slot).
- `FUN_08038034` — write the default header (blocks 0-1).
- `FUN_08037fb4` — flush the RAM header mirror (blocks 0-1).

### 3.3 Checksum, header and slot managers

#### `FUN_08038010` — additive `u16` checksum

`FUN_08038010(short *buf, uint byte_len)`: sums `byte_len/2` consecutive `u16`s into a 16-bit accumulator and returns it. This is the sole integrity primitive; there is no CRC, XOR-fold, or complement table anywhere in the traced save cluster. Callers: `FUN_08037f4c`, `FUN_08037fb4`, and inline open-coded copies of the same loop in `FUN_08038034` and `FUN_08038074`.

#### `FUN_08038034` — create default header

Copies a 16-byte ROM template (`FUN_08027b5c`, a memcpy, copies `0x10` bytes from `_DAT_08038070`) into the header RAM mirror (`_DAT_0803806c`), sums its eight `u16`s, stores `-sum` into word 7 (byte offset `0x0E`), and writes blocks 0-1 via `FUN_080380fc(0,2,...)`. Because the template's word 7 is summed before being overwritten, the template must carry `0x0000` there for the stored total to be zero; the observed saves satisfy `sum == 0` (Section 4). Sole caller: `FUN_08037cec` (blank-header path).

#### `FUN_08038074` — validate header

Reads blocks 0-1 into a RAM buffer, sums the eight `u16`s; if the sum is zero it byte-compares the first 8 bytes against the expected magic string (two 8-byte operands `iRam080380c4`/`iRam080380c8`, one being the freshly read bytes and the other the ROM constant). Returns 1 only if both the checksum and the magic match. Sole caller: `FUN_08037cec`.

#### `FUN_08037fb4` — recompute checksum and flush header

Reads the on-EEPROM header into a stack array; zeroes word 7 of the RAM header mirror (`_DAT_08037ff4`, offset `+0xE`), computes `FUN_08038010(mirror, 0x10)`, stores the negated sum at `+0xE`; then, **only if the mirror's first `u32` equals the EEPROM header's first `u32`** (the `0000` half of the magic), writes the mirror back with `FUN_080380fc(0,2,...)` and returns 1. Sole caller: `FUN_0802417c`.

**How the caller mutates RAM before flushing:** `FUN_0802417c` runs `FUN_080450a0(*(mgr+0xC))` (selects/applies a byte-sized global setting), then `FUN_08037d3c`, then IRQ-ish helpers `FUN_08041390`/`FUN_0804139c` bracketing the flush. `FUN_08037d3c` writes two bytes into the manager struct — `*(u8*)(mgr+10) = FUN_080450dc()` (a getter returning a byte global, the same value family set by `FUN_080450a0`) and `*(u8*)(mgr+11) = 1` — immediately before `FUN_08037fb4` recomputes the header checksum and writes the header. This chain is therefore the traced path by which a settings/config change reaches the EEPROM header, and it explains the `PACKET.md` mutation probe: mutating header byte `0x08` leaves the magic's first word intact, so this flush path can rewrite/repair the header rather than reverting to blank. Mapping manager offsets `+10/+11` onto `.sav` bytes `0x0A/0x0B` is **not** proven (the manager base pointer is unresolved), so those two header bytes remain `HYPOTHESIS` in the field map.

#### `FUN_08037f7c` — load one slot

`FUN_080380cc(slot*0xFF+2, 0xFF, *(mgr+0x10))`: reads 255 blocks (2,040 bytes) into the shared heap work buffer. Caller: `FUN_08037c70` only.

#### `FUN_08037f4c` — validate one slot

Computes `FUN_08038010(*(mgr+0x10), 0x7F8)` and stores `sum == 0` as a boolean at `mgr+0xB4+slot`. Caller: `FUN_08037c70` only.

#### `FUN_08037d54` — zero the slot work buffer

`FUN_08027af0(*(mgr+0x10), 0, 0x7F8)` (a memset). Caller: `FUN_08037cec` only.

#### `FUN_08037c70` — enumerate all four slots at boot

For each slot 0-3: loads it (`FUN_08037f7c`) and validates it (`FUN_08037f4c`); if the per-slot valid flag (`mgr+0xB4+slot`) is zero it zeroes that slot's 40-byte (`0x28`) descriptor with `FUN_08027af0`, otherwise it records the buffer pointer at `mgr+0xBC`, clears `mgr+0xC0`, and calls the out-of-cluster descriptor parser `func_0x0801bbac(descriptor)` (not among the 260 bodies; its role — filling the menu descriptor from the loaded buffer — is inferred from its single argument and position, and is labelled as such). Sole caller: `FUN_08037cec`.

#### `FUN_08037cec` — save-system boot initialisation

Allocates the zeroed 2,040-byte work buffer (`FUN_0802798c(0x7F8)`, a malloc-and-zero helper) and stores it at `mgr+0x10`. Validates the header (`FUN_08038074`); on failure it creates the default header (`FUN_08038034`), zeroes the work buffer (`FUN_08037d54`), and writes the first 5 blocks of each of the four slots from the zeroed buffer. It then applies the byte setting (`FUN_080450a0(*(u8*)(mgr+10))`) and enumerates the slots (`FUN_08037c70`). No caller is listed in `callgraph.json` (boot entry via an unrecovered jumptable); it is the root of the save-system chain.

### 3.4 Caller-chain summary

```text
Boot:        FUN_08037cec ─┬─ FUN_08038074 (validate header) ─ FUN_080380cc ─ FUN_0804ca54 ─ FUN_0804c9d4 (DMA3 @0x0D000000)
                           ├─ [invalid] FUN_08038034 (default header) ─ FUN_080380fc ─ FUN_0804cd48 ─ FUN_0804cd10 ─ FUN_0804cb18 ─ FUN_0804c9d4
                           │            FUN_08037d54 (zero buffer) + 5-block stub write per slot
                           └─ FUN_08037c70 ─ per slot: FUN_08037f7c (load) + FUN_08037f4c (checksum) ─ descriptor or zeroed descriptor

Settings:    FUN_0802417c ─ FUN_080450a0 / FUN_08037d3c (mutate manager bytes +10,+11) ─ FUN_08037fb4 (re-checksum + flush header blocks 0-1)

Block I/O:   FUN_080380cc/FUN_080380fc ─ FUN_0803812c lock ─ per block FUN_0804ca54 / FUN_0804cd48 ─ FUN_0803815c unlock
```

Support routines: `FUN_08027b5c` (memcpy), `FUN_08027af0` (memset), `FUN_0802798c` (zero-allocating malloc), `FUN_0802790c` (plain malloc, used elsewhere). No SRAM byte-copy loop, no Flash `0x5555/0x2AAA` command sequence, and no `0x0E000000` access exists anywhere in the save cluster — consistent with the EEPROM medium.

**Missing writer:** no function in the corpus calls `FUN_080380fc(slot*0xFF+2, 0xFF, ...)` to flush a full populated slot, and no function was found that serialises gameplay state into the 2,040-byte buffer or sets a slot's final checksum word. Either that writer sits behind an unrecovered jumptable edge, or saving a populated slot reuses a path not exercised by these boot-time captures. This is the largest open question (Section 6 of the JSON).

## 4. Magic Signatures & Checksum / Integrity Algorithm

### 4.1 Magic signature

- Bytes (file offset `0x00`, 8 bytes): `30 30 30 30 45 49 53 41` — ASCII `0000EISA`.
- Verified in code: `FUN_08038074` byte-compares the first 8 header bytes after a successful checksum, and `FUN_08037fb4` compares the first `u32` (`0000`) before allowing a header flush.
- Verified in `.sav`: present verbatim at offset 0 of both samples.
- Note the byte order: read as ASCII it is `0000EISA` (the game code `ASIE` byte-reversed within its word, a side effect of the MSB-first EEPROM bit order); no other ASCII magic exists in either file.

### 4.2 Checksum algorithm

- **Algorithm:** 16-bit ones'-complement-style additive checksum. Sum all `u16` words of the covered region modulo 65536; the stored final word is the two's-complement negation of the partial sum, so the total including the stored word is exactly `0x0000`.
- **Word order:** big-endian relative to the `.sav` byte stream. The driver assembles each `u16` MSB-first (`uVar4 = uVar4 << 1 | bit`), so the first byte of each pair is the high byte in the file image. The little-endian sum of the sample headers is `0x01FE ≠ 0`, while the big-endian sum is `0x0000` — decisive.
- **Formula:** `stored = (- Σ words[0..n-2]) mod 65536`; validity: `Σ words[0..n-1] mod 65536 == 0`.
- **Decompiled proof:**
  - `FUN_08038010`: `sVar1 = 0; do { sVar1 += *param_1++; } while (--count); return sVar1;` over `byte_len/2` words.
  - `FUN_08038034` (header creation): sums the eight header words, then `_DAT_0803806c[7] = -sVar1;`.
  - `FUN_08037fb4` (header flush): `*(u16*)(mirror+0xE) = 0; sVar2 = FUN_08038010(mirror, 0x10); *(short*)(mirror+0xE) = -sVar2;`.
  - `FUN_08038074` (header validation): open-coded sum of eight words, valid iff `sVar1 == 0`.
  - `FUN_08037f4c` (slot validation): `*(bool*)(mgr+0xB4+slot) = (FUN_08038010(buf, 0x7F8) == 0);`.

### 4.3 Covered ranges and stored offsets

| Checksum | Covered file range | Covered words | Stored offset | Stored size |
|---|---|---|---|---|
| Header checksum | `0x0000-0x000F` (all 16 header bytes) | 8 × `u16` BE | `0x000E` (word 7) | 2 bytes BE (`FF 80`) |
| Slot checksum (per slot) | Slot base .. slot base + `0x7F7` (2,040 bytes) | 1,020 × `u16` BE | Slot base + `0x7F6` (final word) — inferred: the whole 2,040 bytes are summed and the writer must negate into the last word; no populated sample or slot-writer code confirms the exact stored word position | 2 bytes |

### 4.4 Python verification against the real `.sav` files

Script (run in the workspace):

```python
import struct, glob
for fn in sorted(glob.glob("saves/*.sav")):
    d = open(fn, 'rb').read()
    be = struct.unpack('>8H', d[:16])
    print(fn)
    print(f"  magic ascii: {d[0:8]!r}")
    print(f"  header BE u16: {[f'{x:#06x}' for x in be]}")
    print(f"  sum(BE x8) mod 0x10000 = {sum(be)&0xffff:#06x}  (expect 0x0000)")
    print(f"  stored cksum @0x0E BE = {be[7]:#06x}  computed -sum(first7) = {(-sum(be[:7]))&0xffff:#06x}  match={be[7]==(-sum(be[:7]))&0xffff}")
    print(f"  sum(LE x8) = {sum(struct.unpack('<8H', d[:16]))&0xffff:#06x}  (LE fails, confirms BE/bit-MSB-first)")
    for s in range(4):
        off = 16 + s*2040; seg = d[off:off+2040]
        bsum = sum(struct.unpack('>1020H', seg)) & 0xffff
        print(f"  slot{s} off={off:#06x} BE1020sum={bsum:#06x} valid(sum==0)={bsum==0} first40zero={seg[:40]==bytes(40)} tail_all_FF={set(seg[40:])=={0xff}}")
    print(f"  tail blocks1022-1023 @0x1ff0 all FF: {set(d[0x1ff0:])=={0xff}}")
```

Observed output:

```text
saves/cap-00-future-0.sav
  magic ascii: b'0000EISA'
  header BE u16: ['0x3030', '0x3030', '0x4549', '0x5341', '0x0796', '0x0000', '0x0000', '0xff80']
  sum(BE x8) mod 0x10000 = 0x0000  (expect 0x0000)
  stored cksum @0x0E BE = 0xff80  computed -sum(first7) = 0xff80  match=True
  sum(LE x8) = 0x01fe  (LE fails, confirms BE/bit-MSB-first)
  slot0 off=0x0010 BE1020sum=0xfc18 valid(sum==0)=False first40zero=True tail_all_FF=True
  slot1 off=0x0808 BE1020sum=0xfc18 valid(sum==0)=False first40zero=True tail_all_FF=True
  slot2 off=0x1000 BE1020sum=0xfc18 valid(sum==0)=False first40zero=True tail_all_FF=True
  slot3 off=0x17f8 BE1020sum=0xfc18 valid(sum==0)=False first40zero=True tail_all_FF=True
  tail blocks1022-1023 @0x1ff0 all FF: True
saves/cap-01-future-1.sav
  magic ascii: b'0000EISA'
  header BE u16: ['0x3030', '0x3030', '0x4549', '0x5341', '0x0696', '0x0000', '0x0100', '0xff80']
  sum(BE x8) mod 0x10000 = 0x0000  (expect 0x0000)
  stored cksum @0x0E BE = 0xff80  computed -sum(first7) = 0xff80  match=True
  sum(LE x8) = 0x01fe  (LE fails, confirms BE/bit-MSB-first)
  slot0 off=0x0010 BE1020sum=0xfc18 valid(sum==0)=False first40zero=True tail_all_FF=True
  slot1 off=0x0808 BE1020sum=0xfc18 valid(sum==0)=False first40zero=True tail_all_FF=True
  slot2 off=0x1000 BE1020sum=0xfc18 valid(sum==0)=False first40zero=True tail_all_FF=True
  slot3 off=0x17f8 BE1020sum=0xfc18 valid(sum==0)=False first40zero=True tail_all_FF=True
  tail blocks1022-1023 @0x1ff0 all FF: True
```

Interpretation:

- The header checksum is `CONFIRMED_VERIFIED` on both independent samples. The inter-sample diff (byte `0x08`: `07→06`, byte `0x0C`: `00→01`) exactly cancels in the BE sum (`-0x0100 + 0x0100 = 0`), leaving the stored checksum `0xFF80` unchanged — precisely the behaviour expected when a header field pair changes and the checksum is recomputed by `FUN_08037fb4`, and it matches the `PACKET.md` probe result (`integrity_check_confirmed: true`, mutation at `0x08` did not revert to blank).
- Every slot computes `0xFC18 ≠ 0`: 20 zero words contribute 0 and the 1,000 unwritten `0xFFFF` words sum to `0xFC18`. All four slots are therefore correctly recognised as empty by `FUN_08037f4c`, corroborating both the covered range (exactly 2,040 bytes — any other length would give a different residue) and the freshly-initialised state.

## 5. Complete Field Map Table

RAM mirror addresses are `null` throughout: the decompilation reaches every mirror through unresolved ROM literal pointers (`_DAT_0803xxxx`), and no ROM image is present in the workspace to resolve them. Offsets below are `.sav` file offsets (equivalently EEPROM byte offsets, since blocks are stored consecutively).

| Offset (hex) | Size | Type / Endianness | RAM Mirror Addr | Writers / Callers | Readers | Observed Values in .sav | Confidence | How Mapped & Updated |
|---|---|---|---|---|---|---|---|---|
| `0x0000` | 8 | ascii | null | `FUN_08038034` (template copy), `FUN_08037fb4` (flush, gated on first `u32`) | `FUN_08038074`, `FUN_08037fb4` | `0000EISA` in both files | CONFIRMED_VERIFIED | Magic. Written once from the ROM template at initialisation; compared byte-wise (8 B) in validation and by first `u32` before any flush |
| `0x0008` | 1 | u8 | null | unknown (header-mirror mutation before `FUN_08037fb4` flush in `FUN_0802417c` chain is the traced candidate path) | `FUN_08038074` (via checksum only) | `07` (cap-00), `06` (cap-01) | HYPOTHESIS | Changed by −1 between captures while byte `0x0C` changed +1, preserving the checksum. Semantics unknown; possibly a counter/settings byte paired with `0x0C`. Do not rely on it |
| `0x0009` | 1 | u8 | null | `FUN_08038034` (template) | checksum only | `96` in both files | CONFIRMED_STATIC | Constant in both samples and part of the checksummed template; never observed to change |
| `0x000A` | 2 | bytes | null | candidate: `FUN_08037d3c` writes manager bytes +10/+11 (`FUN_080450dc()` value, then `1`) immediately before the header flush — manager-base identity with the header mirror is unproven | checksum only | `00 00` in both files | HYPOTHESIS | If the manager base were the header mirror, a flush after `FUN_08037d3c` would have set `0x0B = 01`; both saves show `00`, so either the flush did not run after that write in these captures or the offsets are not header bytes |
| `0x000C` | 1 | u8 | null | unknown (same candidate flush path as `0x0008`) | checksum only | `00` (cap-00), `01` (cap-01) | HYPOTHESIS | Changed +1 between captures, exactly compensating `0x0008`. Semantics unknown |
| `0x000D` | 1 | u8 | null | `FUN_08038034` (template) | checksum only | `00` in both files | CONFIRMED_STATIC | Template/checksummed byte, never observed to change |
| `0x000E` | 2 | u16 BE (additive checksum) | null | `FUN_08038034`, `FUN_08037fb4` (zero, sum, store negation) | `FUN_08038074`, `FUN_08038010` | `FF 80` (BE `0xFF80`) in both files | CONFIRMED_VERIFIED | `stored = -(sum of BE words 0-6) mod 65536`; verified in Python on both files (Section 4.4) |
| `0x0010` (slot 0) | 2040 | bytes (internal layout unknown) | null (shared 0x7F8 work buffer at `mgr+0x10`) | Initialisation stub only: `FUN_08037cec` writes first 40 B as zeros; full-slot writer not recovered | `FUN_08037f7c` + `FUN_08037f4c` (load + checksum) | First 40 B `00`, remaining 2000 B `FF` | CONFIRMED_STATIC (geometry/stub); UNKNOWN (internal fields) | Empty slot. Checksum over the full 2040 B is `0xFC18 ≠ 0`, so the slot is rejected as empty. No populated sample exists to map internal fields |
| `0x0808` (slot 1) | 2040 | bytes (internal layout unknown) | null | Same as slot 0 | Same as slot 0 | First 40 B `00`, remaining 2000 B `FF` | CONFIRMED_STATIC / UNKNOWN | Same as slot 0 |
| `0x1000` (slot 2) | 2040 | bytes (internal layout unknown) | null | Same as slot 0 | Same as slot 0 | First 40 B `00`, remaining 2000 B `FF` | CONFIRMED_STATIC / UNKNOWN | Same as slot 0 |
| `0x17F8` (slot 3) | 2040 | bytes (internal layout unknown) | null | Same as slot 0 | Same as slot 0 | First 40 B `00`, remaining 2000 B `FF` | CONFIRMED_STATIC / UNKNOWN | Same as slot 0 |
| slot base + `0x7F6` | 2 | u16 BE (slot checksum, final word) | null | Full-slot writer not recovered; `FUN_08037f4c` requires the 1,020-word total to be 0 | `FUN_08037f4c` via `FUN_08038010(buf, 0x7F8)` | `FF FF` (unwritten) in all slots | HYPOTHESIS | Stored position inferred from the whole-region sum: the writer must place the negated partial sum in the last word. Unverified — no valid slot sample exists |
| `0x1FF0` | 16 | bytes (unused) | null | none traced | none traced | All `FF` in both files | CONFIRMED_STATIC | Blocks 1022-1023 are outside every traced read/write range (header 0-1, slots end at block 1021) |

## 6. Save Fuzzing & Counterfactual Verification Plan

No paired `.ss` save states ship in this workspace (`states/` is empty), so every test below is specified as: mutate the `.sav`, repair checksums where noted, boot/load in an emulator, and observe. Predictions derive strictly from the traced code.

**Checksum repair recipes (prerequisite for most tests):**

- Header: set bytes `0x0E-0x0F` to the BE `u16` value `(-(sum of BE u16 words at 0x00-0x0C)) & 0xFFFF`.
- Slot *s*: set the final two bytes at `slot_base + 0x7F6` to the BE `u16` value `(-(sum of the first 1,019 BE u16 words)) & 0xFFFF`, where `slot_base` is `0x0010 / 0x0808 / 0x1000 / 0x17F8`.

| # | Mutation | Checksum repair | Predicted observable effect | What it proves |
|---|---|---|---|---|
| 1 | Flip one bit at `0x0008`, no repair | None | Header still loads (magic intact, but sum ≠ 0 → `FUN_08038074` fails → full re-initialisation: header rewritten from template, all slots stubbed). Actually per the `PACKET.md` probe, a `0x08` mutation was *not* reverted — so the sharper prediction is: if re-initialisation occurs, the file returns to template values; if the `FUN_0802417c`→`FUN_08037fb4` flush runs first (first `u32` still `0000`), the header is re-checksummed in place and persists. Observing which happens discriminates the boot order | Whether header validation or the settings flush runs first at boot |
| 2 | Corrupt one magic byte at `0x0000`, repair header checksum | Header | `FUN_08038074` magic compare fails despite a valid sum → full re-initialisation to the template header | That the magic is checked independently of the checksum |
| 3 | Corrupt one magic byte at `0x0004` (`EISA` half), repair header checksum | Header | Same as #2 if the full 8-byte compare is operative; if the save survives, only the first-`u32` gate in `FUN_08037fb4` matters at flush time and `FUN_08038074`'s compare must be against the read bytes themselves (a decompilation ambiguity) | Resolves the `FUN_08038074` compare-operand ambiguity |
| 4 | Write a valid slot: fill slot 0 payload (`0x0010`) with a known non-zero pattern, repair slot checksum, leave header untouched | Slot 0 | Slot 0 becomes selectable/loadable in the menu (previously all slots empty); loading it must not crash and must consume the 2,040-byte buffer. Any name/descriptor shown is produced by the untraced `func_0x0801bbac` parser — record exactly which payload offsets affect the displayed descriptor to begin mapping the slot's internal layout | Slot validity rule; first probe of slot-internal structure |
| 5 | Same as #4 but omit the slot checksum repair | None | Slot 0 still shows as empty (valid flag at `mgr+0xB4` stays 0, descriptor zeroed) | That validity is checksum-only, with no per-field sanity checks on this path |
| 6 | Truncate/zero the final slot word only (`0x0806-0x0807` → `00 00`) on the valid slot from #4, no repair | None | Slot 0 becomes empty again | That the stored checksum sits in the final word (the `HYPOTHESIS` in Section 5) |
| 7 | Set header byte `0x0008` to `00` and `0x000C` to `07` (swap the observed deltas), repair header checksum | Header | If `0x08`/`0x0C` are counters/settings, some UI state (language, progress marker, or menu default) should differ between this file and cap-00; if nothing differs, they are likely opaque versioning bytes | Semantics of the only two observed mutable header bytes |
| 8 | Write `00` over the entire 8,192 bytes (blank EEPROM image) | None (blank) | Boot re-initialises: the resulting `.sav` should equal the template-derived state — header `0000EISA...FF80`-family bytes and 40 zero bytes at each slot start, `FF` elsewhere. Diffing the result against cap-00 isolates exactly which header bytes come from the ROM template vs. runtime state | Recovers the default header template, including the true values of bytes `0x08-0x0D` at birth |
| 9 | Set the unused tail `0x1FF0-0x1FFF` to `00` | None | No observable change whatsoever; file otherwise untouched by the game | That blocks 1022-1023 are truly unused |
| 10 | Damage one byte in slot 1's first 40 bytes on a file where slot 1 was made valid as in #4, repair only the header | None (slot left broken) | Only slot 1 disappears from the menu; slots 0/2/3 and the header are unaffected; no whole-save wipe | That slot integrity is independent per slot, with no global checksum |

Positive control for every test: boot the unmutated cap-00 file first and confirm the baseline (all slots empty, game proceeds past the save check), so a failed prediction is attributable to the mutation rather than the harness.

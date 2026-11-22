> **[← Back to Matantei Loki Ragnarok - Gensou no Labyrinth](Matantei-Loki-Ragnarok-Gensou-no-Labyrinth)** · **[Save Data Index](Save-Data)** · Release Key: `BMRJ-r0-b2aa51f3f655eb48` · Confidence: `MEDIUM`

**Sample save file:** [download `.sav` (512 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/matantei-loki-ragnarok-gensou-no-labyrinth/matantei-loki-ragnarok-gensou-no-labyrinth.sav) — raw battery-save dump captured from clean-room emulation.

**Machine-readable format schema:** [save-format.json](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/matantei-loki-ragnarok-gensou-no-labyrinth/save-format.json) (`gbakit-save-research/1`).

# GBA Save Format Report — Matantei Loki Ragnarok: Gensou no Labyrinth (Japan)

- Release key: `BMRJ-r0-b2aa51f3f655eb48`
- Game code / header family: `BMRJ` / `BMR`
- ROM SHA-256: `b2aa51f3f655eb48e0c62a0613b06d5f4d061a63e7f584ad0ec0358c462ef5e6`
- Community: `comm-002`
- Evidence used: `saves/cap-00-future-0.sav`, `saves/cap-01-future-1.sav`, `saves/hexdump_and_diffs.txt`, `ghidra/decompiled.c` (119 functions), `ghidra/save_related_functions.c`, `ghidra/callgraph.json`, and the cold-reload probe in `PACKET.md`.
- Clean-room rule: no third-party game-specific source was used.

## 1. Executive Summary & Overall Confidence

**Overall confidence: MEDIUM.**

Structure and integrity are proven to a high standard.
Field semantics are mostly unproven.
Both samples are near-blank, so most payload bytes are zero in every observed state.

Proven by both code and `.sav` bytes:

- The save medium is byte-serial EEPROM accessed at `0x0D000000` through DMA3.
- The physical file is 512 bytes.
- One save image starts at EEPROM block 0.
- The game writes 176 bytes (`0xB0`) and reads back only 144 bytes (`0x90`).
- The logical (in-RAM) image is not byte-identical to the physical EEPROM file.
  Each 8-byte EEPROM block is stored byte-reversed relative to the logical image.
- Logical offset `0x00` holds signature `0x1234` (little-endian `u16`).
- Logical offset `0x8C` holds `0x000B` in both samples.
- Logical offset `0x8E` is a writer-stamped validity signature.
  It is `0x0000` in the cleared save and `0x9797` in the committed save.
- There is **no stored data checksum** (no sum, XOR, or CRC over the payload) in the save path.
  Integrity is two signatures plus per-block read-back verification after writing.
- Mutating physical `0x88` in the probe reverted the save.
  Physical `0x88` is the high byte of the logical `0x8E` validity signature.
  That probe result matches the code path exactly.

Still open:

- Exact RAM addresses of the save buffers and game-state structs.
  The Ghidra export names literal-pool slots (`_DAT_08015ff8`, `_DAT_080004c4`, …) but does not export their values, so no `0x02xxxxxx`/`0x03xxxxxx` address can be stated honestly.
- Gameplay meaning of logical fields at `0x02`, `0x04`, `0x08`, and the 125-byte blob at `0x0C..0x88`.
  They are zero in both samples.
- Why the writer emits `0xB0` bytes while the reader consumes `0x90`.
  The trailing `0x20` bytes are written but never read by any traced reader.

Confidence split:

| Area | Confidence |
|---|---|
| Media, DMA/EEPROM driver, block geometry | HIGH |
| Logical↔physical byte mapping | HIGH |
| Signatures and absence of a data checksum | HIGH |
| Slot count and selection rule | HIGH |
| Individual payload field semantics | LOW |
| Exact RAM mirror addresses | LOW (not exported) |

## 2. Physical Media, Slot Geometry & Redundancy

### Media

- SDK tag in ROM (per packet): `EEPROM_V124@524712`.
- Observed media label: `EEPROM 4K`, i.e. 4 Kbit = 512 bytes.
- Both `.sav` files are exactly 512 bytes.
  - `cap-00-future-0.sav` SHA-256: `11979f0a06cd18e38e53e05eafa20cf19270d398d17f0749a82a9ea3aae875a7`
  - `cap-01-future-1.sav` SHA-256: `5f822d15e513657134f7cd80fcd9181bcd5ca3b75fd963729eb60f4cb5104a8b`
- Fill byte outside the written image is `0xFF`.
  Bytes `0xB0..0x1FF` are `0xFF` in both files (336/336 bytes verified in Python).

### Geometry

- EEPROM is transferred in 8-byte (64-bit) blocks.
- Bulk write length: `0xB0` = 176 bytes = 22 blocks, EEPROM block addresses `0..21`.
- Bulk read length: `0x90` = 144 bytes = 18 blocks, EEPROM block addresses `0..17`.
- Physical active range in the files: `0x00..0xAF`.
- Logical valid range: `0x00..0x8F`.
  The reader stops at `0x90`, which is exactly the end of the `0x8E` signature.
- Logical `0x90..0xAF` is written, never read, and zero in both samples.
  Treat it as buffer slack / reserved, not as a second slot.

### Logical ↔ physical mapping (verified)

Within each 8-byte block, physical order is the reverse of logical order:

```
physical_offset = block_base + (7 - (logical_offset mod 8))
block_base      = logical_offset & ~7
```

Equivalently: reverse every consecutive 8-byte group of the `.sav` to obtain the logical RAM image, and vice versa.

Two independent fields prove this mapping:

1. Logical `0x00..0x01` becomes physical `0x06..0x07` = `12 34`, giving logical LE `u16` `0x1234` — the value the writer stamps and the reader compares.
2. Logical `0x8C..0x8D` becomes physical `0x8A..0x8B` = `00 0B`, giving logical LE `u16` `0x000B` — exactly the default (`*(u16 *)(struct + 8) = 0xB`) that `FUN_080003d4` writes and `FUN_08015f98` copies to save offset `0x8C`.

A naive direct-offset reading misplaces both: it would put a fake magic at physical `0x06` and a fake field at physical `0x8A/0x8B`.
All offsets in the field map below are **logical** unless labelled physical.

### Slots, copies, counters, selection

- **One slot only.** Every traced bulk read and write uses EEPROM address `0`:
  - Load: `FUN_08015f84` → `FUN_08015df4(0, buffer, 0x90)`.
  - Save: `FUN_08015f98` / `FUN_0801600c` → `FUN_08015eb8(buffer, 0, 0xB0)`.
- No backup copy, mirror slot, or A/B ping-pong was found in code or bytes.
- No generation/sequence counter was found.
  No traced writer increments any save field.
  Logical `0x8C = 0x000B` is constant across both samples and is set as a literal default, so it is not a counter.
- Selection rule (there is only one candidate, so this is a validity rule, not a slot choice):
  1. Read 144 bytes.
  2. If logical `u16[0x00] != 0x1234`, zero the read buffer (`FUN_08015df4`).
  3. At boot, if logical `u16[0x8E] != <expected signature>`, discard, write a cleared save via `FUN_0801600c`, and reload (`FUN_08000408`).
  4. If `u16[0x8E]` matches, copy the 125-byte blob at logical `0x0C..0x88` into the RAM blob.

## 3. Save Writer, Reader & Caller-Chain Architecture

### How callers were mapped

Two sources were cross-checked:

- `ghidra/callgraph.json` (119 nodes).
- Textual call sites in `ghidra/decompiled.c` (`FUN_…` / `func_0x…` calls with line numbers).

The callgraph is incomplete for the high-level save functions.
For example it lists `FUN_08015eb8` with callees `[]`, while `decompiled.c:4735/4745` shows it calling the EEPROM write and verify functions (as `func_0x08018854` / `func_0x080189c8` stubs), and it lists `FUN_08015f98`/`FUN_0801600c` with no recorded caller for the former beyond the graph edge that does exist.
Where the two disagreed, the textual call site in `decompiled.c` was treated as authoritative and the callgraph as corroboration.
Unrecovered jumptables (`UNRECOVERED_JUMPTABLE`) hide some dispatch, so root functions with no static caller are identified as state-machine/table entries, not as dead code.

### Low-level hardware I/O

#### `FUN_08018724` — DMA3 transfer to/from EEPROM (`0x0D000000`)

```c
void FUN_08018724(undefined4 param_1 /*src*/, undefined4 param_2 /*dst*/, uint param_3 /*count*/)
{
  uVar1 = *_DAT_08018784; *_DAT_08018784 = 0;                 // save & clear IRQ/DMA ctrl
  *_DAT_08018788 = *_DAT_08018788 & (ushort)_DAT_0801878c
                 | *(ushort *)(*_DAT_08018790 + 6);           // DMA control bits
  *_DAT_08018794 = param_1;                                   // DMA3 source (0x040000D4 family)
  *_DAT_08018798 = param_2;                                   // DMA3 dest
  *_DAT_0801879c = param_3 & 0xffff | 0x80000000;             // DMA3 count + enable
  while ((*(ushort *)(_DAT_0801879c + 2) & 0x8000) != 0) {}    // poll busy
  *_DAT_08018784 = uVar1;                                     // restore
}
```

This is the only function that moves bits between RAM and `0x0D000000`.
Callers: `FUN_080187a4`, `FUN_08018868` (callgraph agrees).

#### `FUN_080187a4` — EEPROM read one 8-byte block

- Signature: `FUN_080187a4(uint block_addr, int out_buf)`.
- Bounds check: `block_addr < *(u16 *)(eeprom_type + 4)`.
- Builds the serial address bitstream on the stack (address bits shifted out MSB-first, then start bits `1,1`).
- Sends it with `FUN_08018724(stack, 0x0D000000, addr_bits + 3)`.
- Clocks data back with `FUN_08018724(0x0D000000, stack, 0x44)` (68 halfword transfers = 64 data bits + turnaround).
- Reassembles four `u16` words bit-by-bit (`uVar4 = uVar4 << 1 | *puVar5 & 1`) and stores them in reverse word order (`puVar6 = (ushort *)(param_2 + 6)`, decrementing).
  Together with the emulator's bit packing this produces the verified per-8-byte reversal between the logical image and the `.sav` file.

#### `FUN_08018868` — EEPROM write one 8-byte block; `FUN_08018854` — wrapper

- `FUN_08018868(uint block_addr, ushort *in_buf, char wait_flag)`.
- Expands each of the 4 input `u16`s into 16 serial bit cells, prepends the block address bits and start/stop cells (`*puVar6 = 0; puVar6[-1] = 1`).
- Sends `addr_bits + 0x43` cells via `FUN_08018724(stack, 0x0D000000, …)`.
- Then waits for the EEPROM programming cycle: it polls `0x0D000000 & 1` and a timer (`_DAT_08018954`), accumulating elapsed ticks and bailing out when the total exceeds `0x88`.
  That `0x88` is a **timeout tick count**, not a save offset and not a checksum constant. Do not confuse it with physical probe offset `0x88`.
- `FUN_08018854(param_1, param_2)` is a thin wrapper: `func_0x08018868(param_1, param_2, 1)`.

#### `FUN_080189c8` — write-verify (read-back compare)

- `FUN_080189c8(ushort block_addr, short *expected)`.
- Reads the block back with `FUN_080187a4(block_addr, stack[4])`.
- Compares all 4 `short`s; returns `0x8000` on first mismatch, `0` on success.
- Note: `FUN_08015eb8` calls it as `func_0x080189c8(uVar4, param_1)` using the block index as address.
  That is only correct because every caller passes EEPROM base `0`. It would verify the wrong blocks for a non-zero base; with base `0` it is exact.

#### False seeds excluded

- `FUN_08018b34` (listed as an MMIO seed in `save_related_functions.c`) is a signed remainder routine (`__modsi3`-style). It touches no MMIO and no save data.
- `FUN_08018a9c` is the matching signed divide, `FUN_08018a60/08018a64` are indirect-jump stubs, and `FUN_08018d3c` is a word-copy/`memcpy`-style routine used for RAM copies (e.g. `FUN_08001384` line 658), not for EEPROM I/O.
- `FUN_080186c8` is SWI `0x0B` (CPU set / interrupt helper) used by unrelated init code.

### Bulk reader / writer

#### `FUN_08015df4` — bulk EEPROM read + header signature check

```c
void FUN_08015df4(uint eeprom_addr, ushort *buf, uint len)
{
  uVar7 = (len & 0xffff) >> 3;                       // 8-byte blocks
  for (uVar5 = 0; uVar5 < uVar7; uVar5++) {
    sVar4 = func_0x080187a4((eeprom_addr & 0xffff) + uVar5, puVar6);
    if (sVar4 != 0) goto fail;
    puVar6 += 4;
  }
  if (*buf != _DAT_08015eb4) goto fail;               // signature at logical 0x00
  return;
fail:
  for (uVar5 = 0; uVar5 < (uVar7 << 2); uVar5++) buf[uVar5] = 0;   // zero whole buffer
}
```

Surrounding calls `func_0x08017324(0xe)` / `func_0x0801785c()` before and `func_0x08017358(0xe)` / `func_0x080178d8()` after are audio/IRQ guard operations (they appear around many unrelated hardware accesses), not save logic.
The save-relevant contract is: read blocks, then require `buf[0] == signature`, else return a zeroed buffer.

#### `FUN_08015eb8` — bulk EEPROM write + verify

```c
void FUN_08015eb8(undefined2 *buf, uint eeprom_addr, uint len)
{
  *buf = (short)_DAT_08015f80;                       // stamp signature at logical 0x00
  uVar6 = (len & 0xffff) >> 3;
  for (uVar4 = 0; uVar4 < uVar6; uVar4++) {          // write blocks
    uVar3 = func_0x08018854((eeprom_addr & 0xffff) + uVar4, puVar5);
    if ((uVar3 & 0xffff) != 0) goto done;
    puVar5 += 4;
  }
  for (uVar4 = 0; uVar4 < uVar6; uVar4++) {          // verify blocks
    uVar3 = func_0x080189c8(uVar4, buf);
    if ((uVar3 & 0xffff) != 0) break;
    buf += 4;
  }
done: /* restore guard state, return last status */
}
```

### Wrappers and serializers

| Function | Role | Key behaviour |
|---|---|---|
| `FUN_08015de4` | EEPROM init wrapper | `func_0x080186dc(0x40)` once at startup. `0x40` = 64 blocks = 512 bytes, matching the file size. |
| `FUN_080186dc` | SDK EEPROM type/config | Selects register set by size code (`4`, `0x40`, other). Static-only; exact register names not exported. |
| `FUN_08015f84` | Load wrapper | `FUN_08015df4(0, read_buffer, 0x90)`. No other logic. |
| `FUN_08015f98` | Serialize + save | Builds the 144-byte logical image (below), stamps validity signature, `FUN_08015eb8(image, 0, 0xB0)`, then `func_0x08017258(*(u16 *)(struct + 8))` (post-save notification keyed by the `0x000B` field). |
| `FUN_0801600c` | Clear + save | Same layout, but header fields and blob zeroed and validity signature written as `0`. Then the same `FUN_08015eb8(image, 0, 0xB0)`. |
| `FUN_080003d4` | RAM defaults init | Zeroes the 125-byte blob; sets game-state `+8 = 0x000B` and game-state `+10 = <literal _DAT_08000404>`. Runs before every load at boot. |

Serializer layout construction in `FUN_08015f98` (dest = save image `iVar1`, all offsets logical):

```c
*(u16 *)(iVar1 + 2)    = *(u16 *)(game_state + 0x76);
*(u32 *)(iVar1 + 4)    = *(u32 *)(game_state + 0x78);
*(u32 *)(iVar1 + 8)    = *(u32 *)(game_state + 0x7c);
for (u = 0; u < 0x7d; u++)                          // 125 bytes
  *(u8 *)(iVar1 + 0xC + u) = *(u8 *)(blob_src + u);
*(u16 *)(iVar1 + 0x8C) = *(u16 *)(game_state2 + 8);  // 0x000B by default
*(i16 *)(iVar1 + 0x8E) = (short)_DAT_08016008;       // validity signature stamp (constant load, no computation)
func_0x0801738c();                                    // guard
FUN_08015eb8(iVar1, 0, 0xB0);                         // stamps u16[0], writes + verifies
```

`FUN_0801600c` is identical except the `+2/+4/+8` fields and blob are written as `0` and `+0x8E` is written as `0`.
Offsets `0x89..0x8B` and `0x90..0xAF` are never written by either serializer; they retain whatever the static image buffer held (zero in both samples).

### Caller chains

#### Chain A — boot / load (verified in code)

```
FUN_080010e8 (main loop, root)
 ├─ func_0x08015de4() → func_0x080186dc(0x40)            EEPROM config, once
 └─ FUN_08000408 (boot state)
     ├─ FUN_080003d4()                                    RAM defaults: blob=0, state+8=0x000B
     ├─ func_0x08015f84() → FUN_08015df4(0, buf, 0x90)
     │    └─ func_0x080187a4(block) → FUN_08018724(…, 0x0D000000, …)   per block
     ├─ if (*(u16 *)(read_buf + 0x8E) == _DAT_080004c8)
     │    └─ copy 125 bytes read_buf+0x0C → RAM blob (iRam08000550)
     └─ else
          ├─ func_0x0801600c() → FUN_08015eb8(image, 0, 0xB0)   write cleared save
          └─ func_0x08015f84()                                  reload it
```

How mapped: `FUN_08000408` body at `decompiled.c:152-166`; callgraph confirms `080010e8 → 08000408` and `08000408 → 080003d4`.
RAM mutation in this chain: defaults are installed **before** the load, and the loaded blob overwrites the blob only when the `0x8E` signature passes.
If it fails, the cleared image (validity `0`) is written back, so the next boot takes the same branch and keeps the default (zero) blob — matching `cap-00`, which is exactly a cleared-save image that nevertheless carries the `0x1234` header because `FUN_08015eb8` stamps it unconditionally.

#### Chain B — committed save (verified in code)

```
FUN_08001b5c (root state loop)
 └─ FUN_08001384 (mode/state setup)
     └─ func_0x08015f98()  (decompiled.c:652, unconditional on the fall-through path)
         └─ FUN_08015eb8(image, 0, 0xB0)
             ├─ func_0x08018854(block, data) → func_0x08018868(block, data, 1) → FUN_08018724(…, 0x0D000000, …)
             └─ func_0x080189c8(block, image) → FUN_080187a4(block, stack)      read-back verify
```

How mapped: callgraph `08001b5c → 08001384`; textual call at `decompiled.c:652`.
`FUN_08001384` performs display/state setup (writes `0x1740`, `0x80E`, object flags `0xD50/0xDD0`, a table dispatch at `decompiled.c:631`) and then always serializes.
So the trigger context is **entering this state via `FUN_08001b5c`**, not a menu "Save" command that could be isolated further with the exported evidence.
RAM mutation before flush: none inside `FUN_08001384` touches the serialized game-state fields; it flushes whatever the game state already holds.

#### Chain C — game-state mutator that feeds the serializer (static, indirect entry)

```
(table/unrecovered-jumptable dispatch — no static caller in callgraph)
 └─ FUN_0800e3e8(param_1, param_2, param_3, param_4, param_5, param_6, …)
     ├─ *(u16 *)(game_state + 0x76) = display_struct[0x23]        → save 0x02
     ├─ *(u32 *)(game_state + 0x78) = param_6[2]                  → save 0x04
     │    where param_6[2] = (param_2 == -1) ? *(u32 *)(ram + 0xC) : (param_2 << 7)
     └─ *(u32 *)(game_state + 0x7c) = param_6[3]                  → save 0x08
          where param_6[3] = (param_3 == -1) ? *(u32 *)(ram + 0x10) : (param_3 << 7)
```

How mapped: textual writes at `decompiled.c:3317-3319`, matching the serializer's reads at `decompiled.c:4796-4798` offset-for-offset (`0x76/0x78/0x7C`).
`FUN_0800e3e8` does not itself call the save writer; the values are flushed on the next Chain-B save.
Its own entry is via unrecovered dispatch (callgraph callers: `[]`), so the gameplay trigger (likely a position/coordinate update, given the `<< 7` fixed-point scaling and the `-0x78`/`-0x50` screen-centring in the same function) is a hypothesis, not a verified label.
The analogous spawner `FUN_0801243c` calls `FUN_0800bdb4` with the same flag patterns but never touches the save state; it is a negative control, not a save caller.

#### Chain D — clear-save triggers

- Boot invalid-signature path: `FUN_08000408` → `FUN_0801600c` (Chain A).
- No other static caller of `FUN_0801600c` exists in the export.
  A user-facing "delete save" entry, if any, would have to arrive through an unrecovered jumptable and cannot be claimed.

## 4. Magic Signatures & Checksum / Integrity Algorithm

### Signatures

| Logical offset | Size | Value | Set by | Checked by | In `.sav` (physical) |
|---|---|---|---|---|---|
| `0x00` | `u16_le` | `0x1234` | `FUN_08015eb8`: `*buf = _DAT_08015f80` | `FUN_08015df4`: `*buf != _DAT_08015eb4` → zero buffer | bytes `12 34` at physical `0x06..0x07` |
| `0x8E` | `u16_le` | `0x9797` (committed) / `0x0000` (cleared) | `FUN_08015f98`: `*(i16 *)(image+0x8E) = (short)_DAT_08016008`; `FUN_0801600c` writes `0` | `FUN_08000408`: `*(u16 *)(read_buf+0x8E) == _DAT_080004c8` | bytes `97 97` at physical `0x88..0x89` (palindromic, same both ways) |

The literal-pool values (`_DAT_08015f80`, `_DAT_08015eb4`, `_DAT_08016008`, `_DAT_080004c8`) are not exported as numbers.
Their equality with the observed `0x1234` / `0x9797` is inferred from the `.sav` bytes plus the stamp/compare code shape, and is labelled accordingly in the field map.
The `0x9797` byte palindrome means this one field cannot by itself distinguish byte order; `0x1234` and `0x000B` carry the byte-order proof.

### There is no data checksum — proof

Three independent lines of evidence:

1. **Code:** neither serializer computes anything over the payload.
   `FUN_08015f98` copies fields and loads the `0x8E` value from a literal (`(short)_DAT_08016008`).
   There is no accumulation loop, table CRC, or XOR fold anywhere in `FUN_08015f98`, `FUN_0801600c`, `FUN_08015eb8`, or `FUN_08015df4`.
   The only load-side tests are the two signature compares above.
   The only other integrity mechanism is read-back verification in `FUN_080189c8`, which compares EEPROM content against RAM and stores nothing.
2. **Counterfactual in the samples:** the payloads of the two files are byte-identical except at logical `0x8E..0x8F`.
   Any data-dependent checksum over the same payload would have to take the same value in both files.
   The stored values differ (`0x0000` vs `0x9797`), and the difference tracks the **writer path** (clear vs serialize), not the data.
3. **Numeric verification:** every standard candidate computed over the logical image fails to reproduce `0x9797` (see output below).

Therefore the correct classification for the `checksums` entry in `save-format.json` is a custom two-signature validity scheme, not `sum8/sum16/crc`.
Anyone editing a save does **not** need to repair a checksum; they must preserve/restore the two signatures (see §6).

### Python verification output

Script (run in the workspace; de-reverses each 8-byte block, then tests candidates):

```python
import hashlib, pathlib, struct, functools, binascii
def derev(d):
    out = bytearray(len(d))
    for i in range(0, len(d), 8):
        b = d[i:i+8]; out[i:i+len(b)] = b[::-1]
    return bytes(out)
for name in sorted(p.name for p in pathlib.Path('saves').glob('*.sav')):
    d = pathlib.Path('saves', name).read_bytes(); L = derev(d)
    print(name, len(d), hashlib.sha256(d).hexdigest())
    print(" logical u16[0x00]=%#06x u16[0x8c]=%#06x u16[0x8e]=%#06x" % (
        struct.unpack_from('<H', L, 0)[0],
        struct.unpack_from('<H', L, 0x8c)[0],
        struct.unpack_from('<H', L, 0x8e)[0]))
    seg = L[:0x8e]
    print(" sum16(byte)=%04x sum16(u16)=%04x xor8=%02x crc_hqx(0)=%04x crc_hqx(FFFF)=%04x" % (
        sum(seg) & 0xffff,
        sum(struct.unpack('<71H', L[:0x8e])) & 0xffff,
        functools.reduce(lambda a, b: a ^ b, seg, 0),
        binascii.crc_hqx(seg, 0), binascii.crc_hqx(seg, 0xffff)))
    print(" tail 0xB0.. is all FF:", set(d[0xb0:]) == {0xff},
          " roundtrip:", derev(L) == d)
```

Observed output:

```
== cap-00-future-0.sav size=512 sha256=11979f0a06cd18e38e53e05eafa20cf19270d398d17f0749a82a9ea3aae875a7
 logical u16[0x00]=0x1234 u16[0x8c]=0x000b u16[0x8e]=0x0000
 sum16(byte)=0051 sum16(u16)=123f xor8=2d crc_hqx(0)=da9b crc_hqx(FFFF)=7cfe
 tail 0xB0.. is all FF: True  roundtrip: True
== cap-01-future-1.sav size=512 sha256=5f822d15e513657134f7cd80fcd9181bcd5ca3b75fd963729eb60f4cb5104a8b
 logical u16[0x00]=0x1234 u16[0x8c]=0x000b u16[0x8e]=0x9797
 sum16(byte)=0051 sum16(u16)=123f xor8=2d crc_hqx(0)=da9b crc_hqx(FFFF)=7cfe
 tail 0xB0.. is all FF: True  roundtrip: True
logical diff cap-00 -> cap-01: only 0x8E,0x8F (0x00 -> 0x97)
```

Stored vs computed:

| File | Stored @ logical `0x8E` | sum16 (bytes) | sum16 (u16) | xor8 | CRC16-CCITT(0) | CRC16-CCITT(FFFF) | Any match? |
|---|---|---|---|---|---|---|---|
| `cap-00-future-0.sav` | `0x0000` | `0x0051` | `0x123F` | `0x2D` | `0xDA9B` | `0x7CFE` | No |
| `cap-01-future-1.sav` | `0x9797` | `0x0051` | `0x123F` | `0x2D` | `0xDA9B` | `0x7CFE` | No |

The identical computed values on differing stored values are the decisive result.
Physical-file candidates were also tested (e.g. sum16 over physical `0x00..0x87` = `0x0046` in both files) with the same conclusion.

### Probe corroboration

Packet probe: mutation at physical `0x88`, `integrity_check_confirmed: true`, `reverted_to_blank_on_mutation: true`, `save_rewritten_after_mutation: true`, `visual_delta_after_mutation: false`.
Physical `0x88` maps to logical `0x8F`, the high byte of the `0x8E` validity signature.
Corrupting it makes Chain A take the invalid branch: cleared save written (`save_rewritten_after_mutation`), gameplay state remains the zero defaults (`visual_delta_after_mutation: false` on an already-blank profile).
This is fully consistent with the code and inconsistent with a payload-checksum reading, under which a mutation at a payload byte would have been the natural probe target.

## 5. Complete Field Map Table

Offsets are **logical** (RAM image). Physical offset = `block_base + (7 - (logical mod 8))`.
RAM mirror addresses cannot be resolved from this export (literal-pool values not included); the `_DAT_` slot that holds each pointer is given instead.

| Offset (hex) | Size | Type / Endianness | RAM Mirror Addr | Writers / Callers | Readers | Observed Values in .sav | Confidence | How Mapped & Updated |
|---|---|---|---|---|---|---|---|---|
| `0x00` | 2 | `u16_le` signature | read/write image via `_DAT_08015f94`, `_DAT_08015ff8` (value unexported) | `FUN_08015eb8` stamps `_DAT_08015f80` on every write (callers `FUN_08015f98`, `FUN_0801600c`) | `FUN_08015df4` compares `_DAT_08015eb4`, zeroes buffer on mismatch | `0x1234` both files (physical `12 34` @ `0x06`) | CONFIRMED_VERIFIED | Writer stamp + reader compare in code; value and byte order proven by de-reversed sav |
| `0x02` | 2 | `u16_le` | game-state `+0x76` via `_DAT_08015ffc` | Serializer `FUN_08015f98` copies state`+0x76`; state written by `FUN_0800e3e8` (`= display[0x23]`) | `FUN_08015df4` into read buffer; no traced gameplay reader | `0x0000` both | CONFIRMED_STATIC | Offset-for-offset copy `0x76 → 0x02` in `FUN_08015f98:4796`; semantics unknown (zero samples) |
| `0x04` | 4 | `u32_le` | game-state `+0x78` via `_DAT_08015ffc` | `FUN_08015f98` copies state`+0x78`; `FUN_0800e3e8` sets it `= param_6[2]` (`param_2<<7` or RAM fallback) | Read buffer only (traced) | `0x00000000` both | CONFIRMED_STATIC | `FUN_08015f98:4797` + `FUN_0800e3e8:3318`; fixed-point (`<<7`) flavour is inferred from the mutator |
| `0x08` | 4 | `u32_le` | game-state `+0x7C` via `_DAT_08015ffc` | `FUN_08015f98` copies state`+0x7C`; `FUN_0800e3e8` sets it `= param_6[3]` (`param_3<<7` or RAM fallback) | Read buffer only (traced) | `0x00000000` both | CONFIRMED_STATIC | `FUN_08015f98:4798` + `FUN_0800e3e8:3319` |
| `0x0C..0x88` | 125 (`0x7D`) | `bytes` blob | blob RAM via `_DAT_08016004` (save src), `iRam08000550` (load dest) | `FUN_08015f98` byte-copies blob → image; `FUN_080003d4` zeroes blob at boot; `FUN_0801600c` writes zeros | `FUN_08000408` copies image`+0x0C` → RAM blob iff `0x8E` signature passes | All `0x00` both files (125/125 bytes) | CONFIRMED_STATIC | Three matching `0x7D`-byte loops (`FUN_080003d4:105`, `FUN_08000408:161`, `FUN_08015f98:4805`); internal layout completely unknown |
| `0x89..0x8B` | 3 | `bytes` gap/padding | image buffer only | Nobody (serializer jumps `0x88 → 0x8C`) | Nobody traced | `0x00` both | UNKNOWN | Never written by either serializer; zero because the static image buffer is zero |
| `0x8C` | 2 | `u16_le` | game-state `+8` via `_DAT_08016000` | `FUN_08015f98`/`FUN_0801600c` copy state`+8`; `FUN_080003d4` sets state`+8 = 0x000B`; post-save `FUN_08017258(state+8)` notification | Read buffer; also used as post-save notify key | `0x000B` both files (physical `00 0B` @ `0x8A..0x8B`) | CONFIRMED_VERIFIED | Default literal in `FUN_080003d4:107`, copy in `FUN_08015f98:4806`, value proven in sav; meaning of `11` unknown (stage/mode index is a guess only) |
| `0x8E` | 2 | `u16_le` validity signature | image via `_DAT_08015ff8`; checked via `_DAT_080004c4 + 0x8E` | `FUN_08015f98`: `= (short)_DAT_08016008` (constant stamp); `FUN_0801600c`: `= 0` | `FUN_08000408` compares `_DAT_080004c8`; mismatch → clear-save + reload | `0x0000` (cap-00, cleared), `0x9797` (cap-01, committed) (physical @ `0x88..0x89`) | CONFIRMED_VERIFIED | Constant-load writer (no computation), boot compare, probe mutation at physical `0x88` reverts; literal equality `_DAT_08016008 == _DAT_080004c8 == 0x9797` inferred from sav, not exported |
| `0x90..0xAF` | 32 (`0x20`) | `bytes` trailing | image buffer only | Written to EEPROM by `FUN_08015eb8(len=0xB0)`; never populated by serializers | Nobody (reader length is `0x90`) | `0x00` both | HYPOTHESIS | Write/read length asymmetry (`0xB0` vs `0x90`) is verified; purpose (slack vs reserved) is not |
| `0xB0..0x1FF` | 336 | `bytes` unwritten EEPROM | — | Nobody | Nobody | `0xFF` fill both | CONFIRMED_VERIFIED | File inspection; EEPROM never addressed beyond block 21 |

## 6. Save Fuzzing & Counterfactual Verification Plan

General rules for every test:

- Work on a copy of `cap-01-future-1.sav` (the committed save). Keep `cap-00` as the cleared-save reference.
- Mutate **physical** offsets in the file. Convert with: `physical = (logical & ~7) + (7 - (logical & 7))`.
- **No checksum repair exists or is needed.** The only repair is signatures: logical `0x00 = 0x1234` (physical bytes @ `0x06..0x07` = `12 34`) and, for a save that should be accepted as committed, logical `0x8E = 0x9797` (physical @ `0x88..0x89` = `97 97`).
- Reload from a paired emulator state / cold boot and observe: (a) whether the file is rewritten, (b) whether it reverts to the `cap-00` cleared pattern, (c) RAM blob contents, (d) any gameplay/UI change.
  No `.ss` states were supplied in this packet (`states/` is empty), so predictions below are for cold-reload observation.

| # | Physical offset(s) | Mutation | Signature repair | Predicted effect (from code) |
|---|---|---|---|---|
| F1 | `0x07` (logical `0x00`, header signature high byte) | `0x34 → 0x35` | None (break it on purpose) | `FUN_08015df4` zeroes the read buffer → boot signature-2 test also fails → `FUN_0801600c` rewrites a cleared save; file converges to the `cap-00` pattern; no visual change on a blank profile |
| F2 | `0x88` (logical `0x8F`, validity signature high byte) | `0x97 → 0x96` | None | Reproduces the packet probe: save rejected, cleared save rewritten, state stays blank. Confirms physical↔logical mapping a second way |
| F3 | `0x89` (logical `0x8E`, validity signature low byte) | `0x97 → 0x00` | None | Same as F2. If F2 reverts but F3 does not (or vice versa), the field is not a plain `u16_le` compare — re-examine `FUN_08000408` |
| F4 | `0x88..0x89` | `97 97 → 00 00` on `cap-01` | None | File becomes byte-identical to a cleared save in the signature field; predicted boot behaviour identical to loading `cap-00` (clear-save rewrite is a no-op) |
| F5 | `0x8B` (logical `0x8C` low byte, the `0x000B` field) | `0x0B → 0x0C` | Keep both signatures intact | Save must still be **accepted** (no reader compares `0x8C`). Watch the post-save notify path `FUN_08017258(0x0C)` on the next save and any mode/stage-like UI change. A revert here would falsify the field map |
| F6 | `0x8A` (logical `0x8D`, high byte of `0x8C`) | `0x00 → 0x01` (logical `0x8C = 0x010B`) | Keep signatures | Same acceptance prediction as F5; distinguishes "small index" from "bitflags/version" readings of `0x8C` |
| F7 | `0x0B` (logical `0x0C`, first blob byte) | `0x00 → 0x01` | Keep signatures | Save accepted; blob byte lands in RAM blob at load (`FUN_08000408` copy). Observe RAM/UI for the first blob field. Sweep `0x0C, 0x20, 0x40, 0x60, 0x88` (logical) one at a time to bisect the blob's internal layout |
| F8 | `0x06` (logical `0x01`, header signature low byte) then repair | `0x12 → 0x99`, observe, then restore `0x12` | Restore signature | Broken phase must revert (as F1); repaired file must load as committed again. Proves no hidden checksum over the header, since a single-byte restore fully recovers acceptance |
| F9 | Any byte in physical `0x90..0xAF` (trailing written area) | `0x00 → 0xAA` | Keep signatures | Predicted **no effect at all**: reader never fetches blocks 18..21. Any gameplay change would mean an untraced reader exists — a major finding |
| F10 | Any byte in physical `0xB0..0x1FF` (`0xFF` region) | `0xFF → 0x00` | None | Predicted no effect; EEPROM is never addressed there (`FUN_08015de4` configured 64 blocks, image uses 22). Guards against emulator-level whole-file hashing theories |
| F11 | Logical `0x02` (physical `0x05`) | `0x00 → 0x01` | Keep signatures | Accepted. Tests the `state+0x76` field in isolation; compare RAM game-state `+0x76` after load — if RAM does not reflect it, this field is write-only telemetry, sharpening Chain C |
| F12 | Whole file | Substitute `cap-00` bytes but set physical `0x88..0x89 = 97 97` | Signature 2 forged | Boot must accept the (all-zero) blob as committed. Distinguishes "signature is the only gate" from any hidden payload validation |

Negative controls already in hand: the packet probe (F2 equivalent) reverted as predicted, and `cap-00` itself demonstrates that a `0x1234`-only save is preserved as a cleared image rather than crashing the boot path.

### Open questions

- Exact RAM addresses behind `_DAT_08015f94`, `_DAT_08015ff8`, `_DAT_08015ffc`, `_DAT_08016000`, `_DAT_08016004`, `_DAT_080004c4`, and `iRam08000550`. Resolving the literal pool (e.g. from the ROM or a fuller Ghidra export) would pin every `ram_addr` in the field map.
- Whether `_DAT_08016008` and `_DAT_080004c8` are literally `0x9797` in ROM, or whether `0x9797` is derived from a RAM variable at stamp time. The decompiled shape (constant load) favours a literal.
- Gameplay semantics of save fields `0x02`, `0x04`, `0x08`, `0x8C`, and the internal layout of the 125-byte blob. Both samples are zero there; a progressed save is needed.
- Why the image buffer / write length is `0xB0` when the logical format is `0x90`. Possibilities: fixed SDK buffer size, reserved expansion, or an unobserved second reader.
- The gameplay trigger names for `FUN_08001384` (committed-save state) and `FUN_0800e3e8` (game-state mutator). Both are reached through unrecovered dispatch in this export.
- Whether `FUN_080186dc(0x40)` also probes for EEPROM presence/type at runtime (its register writes are unexported), which would matter for behaviour on 8 Kbit parts.

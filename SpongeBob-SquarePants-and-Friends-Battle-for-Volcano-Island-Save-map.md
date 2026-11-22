> **[← Back to SpongeBob SquarePants and Friends - Battle for Volcano Island](SpongeBob-SquarePants-and-Friends-Battle-for-Volcano-Island)** · **[Save Data Index](Save-Data)** · Release Key: `BNVP-r0-6e37f1cb4eaf5067` · Confidence: `MEDIUM`

**Sample save file:** [download `.sav` (512 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/spongebob-squarepants-and-friends-battle-for-volcano-island/spongebob-squarepants-and-friends-battle-for-volcano-island.sav) — raw battery-save dump captured from clean-room emulation.

**Machine-readable format schema:** [save-format.json](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/spongebob-squarepants-and-friends-battle-for-volcano-island/save-format.json) (`gbakit-save-research/1`).

# SAVE-FORMAT-REPORT — SpongeBob SquarePants and Friends: Battle for Volcano Island (Europe) (En,Fr,De,Es,It,Nl)

- Release key: `BNVP-r0-6e37f1cb4eaf5067`
- Game code / header family: `BNVP` / `BNV`
- ROM SHA-256: `6e37f1cb4eaf5067363d63088995ea23730dac1a33f212066579e875d196df5f`
- Engine / SDK community: `comm-003`
- Corpus: `cap-00-future-0.sav`, `cap-01-future-1.sav`, `decompiled.c`, `save_related_functions.c`, `callgraph.json`
- Method note: all statements below are derived only from the workspace corpus plus standard GBA hardware addresses supplied in `PACKET.md`. No third-party game-specific source was used.

## 1. Executive Summary & Overall Confidence

**Overall confidence: `MEDIUM`.**

Proven by both code and `.sav` bytes (`CONFIRMED_VERIFIED`):

- The save medium is a 512-byte EEPROM (`EEPROM 4K`, 64 × 8-byte blocks) accessed serially through DMA3 to `0x0D000000`, not SRAM (`0x0E000000`) and not Flash sector commands (`0x5555`/`0x2AAA`).
- The 512 bytes are partitioned, without remainder, into three 152-byte (`0x98`) game slots and one 56-byte (`0x38`) global/config block at `0x1C8`.
- Every block header carries the 8-byte RAM magic `game002\0` (bytes `67 61 6D 65 30 30 32 00`). In the raw `.sav`, each 8-byte EEPROM block is byte-reversed, so the magic appears as `00 32 30 30 65 6D 61 67` — read naïvely as `\0` + `200emag`.
- The integrity algorithm is Bob Jenkins' lookup2 hash (the 9-step `mix` with shifts 13/8/13/12/16/5/3/10/15), initialised `a = b = 0x9E3779B9`, `c = 0x805`, returning final `c`, stored as a little-endian `u32` at header offset `+12` and computed over the payload only. It reproduces the stored value in **both** sample files exactly, for the 32-byte global payload (see §4 for the full Python verification output).
- All three game slots in both samples are empty (header status `0`, payload never written, payload region still `0xFF`). The global block is occupied (status `1`) and holds four clamped scalar fields.
- The transition between the two samples is fully explained in code: the global payload field at `+0` is a signed/clamped field with stored value `-1` (`0xFFFF`) in cap-00; the loader clamps it to `0`; the next global save rewrites the header+payload and the Jenkins hash changes accordingly. The only changed `.sav` bytes are the stored hash (physical `0x1D0..0x1D3`) and the physical image of that clamped field (`0x1E6..0x1E7`).

Proven by code only (`CONFIRMED_STATIC`):

- The slot payload integrity path (identical Jenkins hash, but over `0x80` bytes), slot-header repair-on-load, valid-slot counting, the factory-default global writer, and the settings-save writer.

Still open (`HYPOTHESIS` / `UNKNOWN`):

- The gameplay serializer that fills a 128-byte slot payload and writes it at `slot*0x98 + 0x18` does **not** occur in the 266 decompiled functions. No caller in the corpus writes slot payloads. Therefore the internal field layout of a populated game slot is unknown.
- The exact EWRAM/IWRAM addresses of the RAM mirrors are not recoverable: the decompilation references them only through unresolved literal-pool symbols (`_DAT_08033cf0`, `_DAT_08034010`, `uRam08033f20`, …), whose pointed-to values are not present in the workspace.
- The top-level callers of `FUN_08033ca0`, `FUN_08033f24`, `FUN_08033f8c`, `FUN_0803440c` and `FUN_0803447c` are not recoverable. Every such function ends in an `UNRECOVERED_JUMPTABLE`; their callers were reached through indirect/vtable dispatch that the corpus does not resolve, and `callgraph.json` lists them with `callers: []`.
- The gameplay meanings of global fields `+0/+2/+4/+8` are only constrained by their clamp ranges (see §5); names such as "language", "volume" are hypotheses, not proof.

Why not `HIGH`: the game's main per-slot payload format — the largest part of a real player's save — has no valid sample and no writer in the corpus. Everything around it (media, geometry, magic, hash, global block, driver stack) is verified.

## 2. Physical Media, Slot Geometry & Redundancy

### 2.1 Physical media

| Property | Value | Evidence |
|---|---|---|
| Kind | EEPROM, serial | Drivers build a bitstream and DMA it to/from `0x0D000000` (`FUN_08056334`, `FUN_080563f8` in `decompiled.c`) |
| Total size | 512 bytes (`EEPROM 4K`) | Both `.sav` files are 512 bytes; geometry (§2.2) exactly fills `0x200` |
| Block unit | 8 bytes (64 blocks) | Block read/write take an EEPROM block index; block byte offset is `index << 3` in callers (`(param_1 >> 3) + i`) |
| SDK save tag | none detected | `PACKET.md` §1; no `EEPROM`/`SRAM`/`FLASH` version string occurs in the decompilation |
| Erased / fill byte | `0xFF` | Unwritten slot-payload regions are all `0xFF` in both samples |
| Bus guard | Interrupts/bus are masked around transfers | `FUN_0803e5fc`/`FUN_0803e6b4` call `FUN_0803fdc8` (= `func_0x08054898`) before and `FUN_0803fdd4` (= `func_0x08053d3c`) plus `FUN_0803eda4(1/0)` around each block loop |
| Device selection | Descriptor-driven | `FUN_0803e5e0` → `FUN_0805626c(param)`: selects a device descriptor for sizes `4` / `0x40` / other; read/write guard on `block_index < *(u16 *)(descriptor + 4)` (block count), and the bitstream length uses `*(u8 *)(descriptor + 8)` (address-bit width). For a 512-byte part the address width is 6 bits and the block count is 64 |

There is no Flash unlock sequence (`0xAA @ 0x5555`, `0x55 @ 0x2AAA`), no SRAM byte-window copy at `0x0E000000`, and no WAITCNT-based Flash/SRAM bank switch in the save path; those alternatives are excluded by inspection, not assumed.

### 2.2 Slot geometry

The geometry is fixed by four constants in the loaders/writers: slot stride `0x98`, header size `0x18`, slot payload size `0x80`, global base `0x1C8` (= `3 × 0x98`), global payload offset `0x1E0` (= global base + `0x18`), global payload size `0x20`.

| Region | Logical EEPROM offset | Size | Header | Payload | State in both samples |
|---|---|---|---|---|---|
| Slot 0 | `0x000` | `0x98` (152) | `0x000..0x017` | `0x018..0x097` (`0x80`) | Empty; payload all `0xFF` |
| Slot 1 | `0x098` | `0x98` (152) | `0x098..0x0AF` | `0x0B0..0x12F` (`0x80`) | Empty; payload all `0xFF` |
| Slot 2 | `0x130` | `0x98` (152) | `0x130..0x147` | `0x148..0x1C7` (`0x80`) | Empty; payload all `0xFF` |
| Global / config | `0x1C8` | `0x38` (56) | `0x1C8..0x1DF` | `0x1E0..0x1FF` (`0x20`) | Occupied; see §5 |

`3 × 0x98 + 0x38 = 0x200 = 512`. There is no trailing free space.

### 2.3 Redundancy, mirroring, generation counters, selection rule

- **No mirroring / backup copies.** Each slot and the global block occur exactly once. No code reads a second copy, compares copies, or falls back. This is visible both in the address constants above and in the `.sav` images (each header occurs once per region; there is no duplicate global block).
- **No generation / sequence counter.** Header fields at `+8` and `+20` are constants in the samples (`0x00000000` for initialised slots, `0xFFFFFFFF` sentinel in the global header) and are not incremented by any writer. `FUN_0803440c`/`FUN_0803447c` do not touch them, and `FUN_08033f8c` resets them to `0`. If freshness arbitration were needed, it is not implemented here.
- **Validation status word instead of redundancy.** Header `+16` is a state value, not a counter: `0` = never written / empty slot, `1` = payload present and (for loads) hash-checked, `0xFFFFFFFF` = invalid (magic mismatch, hash mismatch, or out-of-range status ≥ 2, subject to the `FUN_080344dc` flag discussed in §3.4).
- **Selection rule (as coded).**
  - `FUN_08033f8c` loads the three slot headers (through `FUN_08033e98`) into a zeroed `0x48`-byte RAM array; any slot that fails validation is re-initialised in RAM and its 24-byte header alone is rewritten to EEPROM (empty-slot repair).
  - `FUN_08033f24` counts slots whose EEPROM header reads back and whose magic `strcmp` succeeds — note it does **not** check status or payload hash, so a header-valid but corrupt-payload slot counts as "present" here while `FUN_08033e98` would reject it.
  - The single global block is taken as-is; on hash success its payload fields are clamped in RAM (§3.4, §5). There is no alternative global copy to select.

## 3. Save Writer, Reader & Caller-Chain Architecture

### 3.1 How callers were mapped (method)

Two sources were combined, because either alone is incomplete:

1. `callgraph.json` provides reliable direct edges for the low-level driver stack (e.g. `0x080565b0 → {0x080563e4, 0x08056558}`, `0x08056334 → 0x080562b4`).
2. A text search over `decompiled.c` for `func_0x0803e5fc`, `func_0x0803e6b4`, `func_0x08052468`, `func_0x08052414`, `func_0x08052f20` recovers the high-level edges the callgraph misses. The callgraph lists `0x0803e5fc`/`0x0803e6b4` with no callees at all, yet their bodies plainly call `FUN_08056334`/`FUN_080565b0`; conversely almost every function terminates in an `UNRECOVERED_JUMPTABLE`, so callers reached only via function pointers (including all callers of the §3.4 entry points) cannot be enumerated from this corpus and are reported as unknown rather than guessed.

Wrapper functions at `0x08052414` (`strcpy` → `FUN_08058298`), `0x08052468` (`strcmp` → `FUN_0805823c`) appear in the decompilation with `void` prototypes and no visible arguments; their argument use below is reconstructed from the call sites and from the verified magic bytes, and their identity as string copy/compare is read from their callees' bodies.

### 3.2 Low-level hardware I/O driver

| Addr | Role | Behaviour |
|---|---|---|
| `0x080562b4` | DMA3 transfer engine | Saves the DMA3 enable/control state (`*_DAT_08056314 = 0` … restore), programs DMA3 source (`*_DAT_08056324 = param_1`), destination (`*_DAT_08056328 = param_2`) and count/control (`param_3 & 0xFFFF \| 0x80000000`, i.e. DMA enable), then spins while the DMA busy bit (`0x8000` in the high halfword) is set. This is the sole primitive moving bitstreams between a RAM/stack buffer and `0x0D000000`. Callers: `0x08056334`, `0x080563f8` (callgraph-verified). |
| `0x08056334` | EEPROM Read8 (one 8-byte block) | Masks block index to 16 bits, rejects `index ≥ block_count`. Builds the read command bitstream on the stack (leading `1,1` bits followed by the address bits, MSB first), DMAs `address_bits + 3` halfwords to `0x0D000000`, then DMAs `0x44` (68) halfwords back from `0x0D000000` and reconstructs four `u16` values by accumulating 16 serial bits (LSB of each received halfword) per word, writing them into the caller's 8-byte buffer in reverse word order. Caller: `0x08056558`. |
| `0x080563f8` | EEPROM Write8 (one 8-byte block) | Packs the caller's four `u16`s (64 bits, MSB first), followed by the block address bits, a `0` bit and a `1` start/stop bit, into a stack bitstream; DMAs `address_bits + 0x43` halfwords to `0x0D000000`; then polls the EEPROM busy line (`uRam0d000000 & 1`) against a hardware timer (`*_DAT_080564e4`, timeout budget `0x88` ticks) until the internal write cycle completes or the caller's wait flag (`param_3`) gives up. Caller: none direct — reached via `0x080563e4`. |
| `0x080563e4` | Write8 wrapper | Thin wrapper: `FUN_080563f8(block, data, wait=1)`. Caller: `0x080565b0`. |
| `0x08056558` | Verify8 | Reads the block back with `FUN_08056334` into a stack buffer and compares all four `u16`s; returns `0` on equality, `0x8000` on first mismatch. Caller: `0x080565b0`. |
| `0x080565b0` | Write + verify with retry | Up to 3 attempts of `FUN_080563e4` (write) followed by `FUN_08056558` (verify); returns the last non-zero error or `0`. This is the reliability mechanism compensating for the lack of backup copies. Caller: `FUN_0803e6b4` (text-traced). |
| `0x0805626c` | EEPROM device select | Selects the device descriptor (block count / address-bit width) for size codes `4`, `0x40`, or other; called by `FUN_0803e5e0`, which also records the chosen size in RAM. |
| `0x0803eda4` | Bus/EEPROM enable toggle | Sets an enable flag and, when enabling, masks two bits in a control register at offset `+10` (WAITCNT-style). Called with `1` before and `0` after every block read/write loop. |
| `0x0803fdc8` / `0x0803fdd4` | Transfer guards | Enter (`func_0x08054898`) / leave (`func_0x08053d3c`) wrappers bracketing every EEPROM block loop. |

Physical consequence for the `.sav` image: because Write8 serialises the four `u16`s MSB-first into the bitstream and Read8 reconstructs them in reverse word order, one logical 8-byte RAM block appears **byte-reversed** in the emulator's `.sav` dump. This is not a guess: reversing every 8-byte block of both samples turns the forward string `\0 200emag` into `game002\0`, turns header bytes `… 00 00 00 01` at `0x1DC` into status `01 00 00 00`, and turns the global payload into exactly the defaults hard-coded in `FUN_0803440c` (`2`, `0xC0`, `0x100`; §5). All offsets in this report are logical EEPROM/RAM offsets unless called "physical `.sav`".

### 3.3 Block (de)serialisation layer

| Addr | Role | Behaviour |
|---|---|---|
| `0x0803e5fc` | Block read | Signature `(byte_offset, ram_dst, byte_len, ushort *err_out)`. If the EEPROM-present flag is set: enters the guard, enables the bus, then loops `i = 0 .. len/8-1` calling `FUN_08056334((byte_offset >> 3) + i, ram_dst + 8*i)`. Any driver error is normalised into `*err_out` and returned as `-1`; success zeroes `*err_out` and returns `0`. |
| `0x0803e6b4` | Block write | Same shape, looping `FUN_080565b0((byte_offset >> 3) + i, ram_src + 8*i)` (write+verify+retry per block). |
| `0x08052414` | `strcpy` wrapper | Copies the ROM magic string into a header buffer (`→ FUN_08058298`). Used by every header writer. |
| `0x08052468` | `strcmp` wrapper | Compares a header buffer against the ROM magic string (`→ FUN_0805823c`). Used by every header reader; equality returns `0`. |
| `0x08052f20` | Jenkins lookup2 hash | Hashes a byte buffer of a given length; see §4. Callers: `FUN_08033ca0` (global payload, `0x20`), `FUN_08033e98` (slot payload, `0x80`), `FUN_0803440c`, `FUN_0803447c` (global payload, `0x20`). |
| `0x08052d9c` | Jenkins string hash | Same `mix`, length taken from `strlen`. Not part of the save-integrity path (used by resource/name code, e.g. `FUN_08052538` neighbourhood); listed to prevent confusing the two. |

There is no compression, encryption, byte-wise transform, or per-field serialiser between the RAM structs and EEPROM: block write copies the RAM header/payload bytes verbatim into Write8, and block read is its exact inverse. The only transform in the whole path is the bit-level serialisation inside the EEPROM driver itself, which manifests as the 8-byte block reversal in the physical file.

### 3.4 High-level callers and how each mutates the RAM save struct before flushing

RAM struct layouts (offsets are within the 24-byte header or within the payload):

- Header (`0x18` bytes): `+0` magic string (8 bytes, `game002\0`); `+8` `u16` field A; `+10` `u8` field B; `+11` `u8` field C; `+12` `u32` payload Jenkins hash; `+16` `u32` status (`0` empty, `1` occupied, `0xFFFFFFFF` invalid); `+20` `u32` field D.
- Global payload (`0x20` bytes): `+0` `i16` clamped `0..5`; `+2` `i16` clamped `0..2`; `+4` `i32` clamped `0..0x100`; `+8` `i32` clamped `0..0x100`; `+12..+31` zero/reserved in samples.
- Slot payload (`0x80` bytes): layout unknown (no writer, no valid sample).

| Caller | Chain (entry → driver) | Trigger context | RAM mutations before flush / after load |
|---|---|---|---|
| `0x08033f8c` LoadAllSlots + repair | `FUN_08033f8c → FUN_08033e98 → FUN_0803e5fc → FUN_08056334 → FUN_080562b4`; repair path `… → FUN_0803e6b4 → FUN_080565b0 → FUN_080563e4→FUN_080563f8 / FUN_08056558` | Boot / save-system init (its own caller is unresolved) | Zeroes the `0x48`-byte RAM slot-header array (`FUN_0804d348(...,0,0x48)`). For each of 3 slots calls `FUN_08033e98`. On failure (`-1`): in RAM sets header `+12=0`, `+20=0`, copies magic to `+0` (`FUN_08052414`, two ROM-string variants in the two branches), `+8 (u16)=0`, `+10=0`, `+11=0`, `+16=0`, `+12=0` again, then flushes **header only** via `FUN_0803e6b4(slot*0x98, header, 0x18)`. This is exactly the state of all three slots in both samples. |
| `0x08033e98` SlotLoad | `FUN_08033e98 → FUN_0803e5fc → FUN_08056334 → FUN_080562b4`; hash via `FUN_08052f20` | Called only by `FUN_08033f8c` (callgraph-verified) with `(slot_index, ram_header)` | No flush (reader). Reads header `0x18` at `slot*0x98`; checks magic (`FUN_08052468`); if status is `1`, reads `0x80` payload at `slot*0x98+0x18` into the shared RAM payload buffer (`uRam08033f20`) and compares `FUN_08052f20(payload,0x80)` with header `+12`; mismatch sets RAM header `+16 = 0xFFFFFFFF`. Returns `0` valid, `-1` invalid. Status `0` short-circuits: payload is not read, so an empty slot's `0xFF` payload is never interpreted. |
| `0x08033f24` CountValidSlots | `FUN_08033f24 → FUN_0803e5fc → FUN_08056334` | Menu / slot-picker support (own caller unresolved) | No flush. For each slot reads header `0x18` and increments a RAM counter byte (`*_DAT_08033f80`) only if read succeeds and magic matches. Does not check status or hash (see §2.3). |
| `0x08033ca0` GlobalLoad + clamp | `FUN_08033ca0 → FUN_0803e5fc → …Read8`; hash via `FUN_08052f20` | Boot / settings load (own caller unresolved) | No flush (reader). Reads global header `0x18 @ 0x1C8` into the caller-supplied RAM header and payload `0x20 @ 0x1E0` into the global payload buffer (`_DAT_08033cf0`). On read failure sets RAM header `+16 = 1`. On magic failure it consults `FUN_080344dc` (a one-byte game flag at `*_DAT_080344e8`, semantics unknown): flag clear sets RAM `+16 = 1`, flag set sets `+16 = 0xFFFFFFFF`, both returning `-1`. On hash mismatch: flag clear returns `-1` leaving the loaded status untouched; flag set first sets `+16 = 0xFFFFFFFF`. It returns `0` only on the hash-match path below. On hash match it clamps in RAM: payload `+2` (i16) to `0..2`; through a second pointer into the same payload buffer, `+0` (i16) to `0..5`, `+4` (i32) to `0..0x100`, `+8` (i32) to `0..0x100`. The cap-00 → cap-01 transition (`+0`: `-1 → 0`, hash rewritten) is this clamp followed by `FUN_0803447c`. |
| `0x0803440c` GlobalFactoryDefault | `FUN_0803440c → FUN_0803e6b4 → FUN_080565b0 → FUN_080563e4/FUN_08056558` (×2: header, payload) | First boot / factory reset (own caller unresolved) | Mutates RAM then flushes both parts: payload buffer (`_DAT_08034470`, `0x20`) is memset to `0` (`FUN_08058170`), then `+0 (i16) = (short)_DAT_08034474` (a ROM constant; the cap-00 value `-1` is consistent with this default), `+2 (u16) = 2`, `+4 (u32) = 0xC0`, `+8 (u32) = 0x100`. Header (caller-supplied): `+12 = 0`, `+16 = 1`, magic copied to `+0`, then `+12 = FUN_08052f20(payload, 0x20)`. Flushes header `0x18 @ 0x1C8` and payload `0x20 @ 0x1E0`. |
| `0x0803447c` GlobalSettingsSave | Same write chain as `FUN_0803440c` | Settings change / after-load re-save (own caller unresolved) | Copies two live setting globals into the payload buffer (`_DAT_080344cc`): `+4 = *_DAT_080344d0`, `+8 = *_DAT_080344d4` (the two `0..0x100` fields). Sets header `+16 = 1`, copies magic, recomputes `+12 = FUN_08052f20(payload, 0x20)`, flushes header + payload. Fields `+0/+2` and header `+8/+20` are left as loaded — which is why the global header `+8/+20` remain `0xFFFFFFFF` in the samples: no writer ever initialises them. |
| `0x080344dc` FlagGet | (leaf) | Consulted by both loaders on validation failure | Returns `(int)*_DAT_080344e8`. A boolean-ish game-state flag gating whether a bad magic forces "occupied" (`+16=1`) or "invalid" (`+16=0xFFFFFFFF`). Its producer is outside the corpus; treated as unknown. |

Missing writer (explicit gap): no function in the corpus computes a slot payload hash and calls `FUN_0803e6b4(slot*0x98+0x18, payload, 0x80)`. A populated-slot save path must exist in the full ROM (otherwise slots could never become occupied), but it is not among the 266 traced functions and must not be reconstructed from imagination.

## 4. Magic Signatures & Checksum / Integrity Algorithm

### 4.1 Magic signature

- RAM/logical bytes (8 bytes, at header `+0` in every slot and in the global block): `67 61 6D 65 30 30 32 00` = ASCII `game002` + NUL.
- Physical `.sav` bytes at each header start: `00 32 30 30 65 6D 61 67` (the 8-byte block reversed; naïve ASCII scan sees `\0` + `200emag`, which is the string reported in `PACKET.md`).
- Verified in code: writers copy this string with `FUN_08052414` (`strcpy` → `FUN_08058298`); readers compare with `FUN_08052468` (`strcmp` → `FUN_0805823c`) and treat equality (`0`) as valid. Call sites: `FUN_08033ca0`, `FUN_08033e98`, `FUN_08033f24`, `FUN_08033f8c`, `FUN_0803440c`, `FUN_0803447c`.
- Verified in `.sav`: present at logical offsets `0x000`, `0x098`, `0x130`, `0x1C8` in both files after per-block reversal (raw bytes above before reversal).

### 4.2 Checksum algorithm

- **Algorithm:** Bob Jenkins lookup2 (predecessor of hashlittle; not CRC, not a byte sum). Family is `custom` in JSON terms, described here exactly.
- **Function:** `FUN_08052f20(byte *data, uint length)` in `decompiled.c`. The sibling string hash `FUN_08052d9c` uses the identical mix.
- **State and constants:** `a = b = 0x9E3779B9` (the Jenkins golden-ratio constant, loaded from the same literal `_DAT_08052fd8` for both), `c = 0x805` (literal `_DAT_08052fdc`; the value `0x805` was recovered by exhaustive search over `c` with `a=b=0x9E3779B9` and then **independently confirmed on the second sample**, which played no part in the search — a chance match on both files is ~2⁻⁶⁴). Returns final `c` as `u32`.
- **Main loop** (while ≥ 12 bytes remain): `a += LE32(data+0); b += LE32(data+4); c += LE32(data+8); mix(a,b,c)`, where all arithmetic is mod 2³² and `mix` is exactly, in order:

```c
a -= b; a -= c; a ^= c >> 13;
b -= c; b -= a; b ^= a << 8;
c -= a; c -= b; c ^= b >> 13;
a -= b; a -= c; a ^= c >> 12;
b -= c; b -= a; b ^= a << 16;
c -= a; c -= b; c ^= b >> 5;
a -= b; a -= c; a ^= c >> 3;
b -= c; b -= a; b ^= a << 10;
c -= a; c -= b; c ^= b >> 15;
```

  This transliteration was machine-checked against the decompiled step sequence (shifts `13, 8, 13, 12, 16, 5, 3, 10, 15`) — the decompiled body performs the same operations with `b`/`c` pre-incremented by their data words, which is algebraically identical.
- **Tail:** `c += length`; then the remaining `r` bytes (`r = length mod 12`) are folded in as zero-padded little-endian words with Jenkins' fall-through masking (`r ≥ 9`: masked third word into `c`; `r ≥ 5`: masked second word into `b`; `r ≥ 1`: masked first word into `a`; `r = 8` adds both full words into `a`/`b` only), followed by one final `mix`. For both verified global payloads `r = 8` and the two tail words are zero, so the tail contribution is provably inert there; for a `0x80`-byte slot payload `r = 8` also, but the tail words will generally be non-zero.
- **Covered range:** payload only — global: the 32 RAM bytes at logical `0x1E0..0x1FF`; slot (static): the 128 RAM bytes at `slot*0x98+0x18 .. +0x98`. The header (including the magic) is **not** covered.
- **Stored location:** logical header `+12`, `u32` little-endian in RAM. Because the containing 8-byte block (`header+8..+15`) is reversed in the physical file, the stored hash appears in the `.sav` at physical `0x1D0..0x1D3` (global) as a big-endian-looking byte sequence (`B6 EE 6A 07` in cap-00) whose little-endian RAM value is `0xB6EE6A07`. The cold-reload probe in `PACKET.md` mutated physical `0x1D0` and the save was rejected and rewritten — consistent with this being the first (most significant) byte of the stored hash.
- **Decompiled proof (writers):** `FUN_0803440c`: `uVar2 = func_0x08052f20(puVar1, 0x20); *(undefined4 *)(param_1 + 0xc) = uVar2;` — `FUN_0803447c` identical. **(Readers):** `FUN_08033ca0`: `iVar4 = func_0x08052f20(iVar5, 0x20); if (*(int *)(param_1 + 0xc) == iVar4) { …clamp… }`; `FUN_08033e98`: `iVar3 = func_0x08052f20(uVar1, 0x80); if (*(int *)(param_2 + 0xc) != iVar3) *(u32 *)(param_2 + 0x10) = 0xFFFFFFFF;`
- **Alternatives excluded by test, not assertion:** CRC-32 (`zlib.crc32`), Jenkins one-at-a-time (JOAAT), FNV-1/1a, MurmurHash2/3, SuperFastHash, and 32-bit word sums over the raw, block-reversed, word-swapped, and bit-reversed payload representations, plus lookup2 with `c ∈ {0, 1, 0x9E3779B9, 0xDEADBEEF, 0xFFFFFFFF, …}` — none matches either sample. Only the formula above matches both.

### 4.3 Python verification output (actual, run in this workspace)

The script decodes each `.sav` to its RAM image by reversing every 8-byte block, then applies the §4.2 hash to the RAM global payload. Stored value is read at logical header `+12`.

```text
== saves/cap-00-future-0.sav sha256=06ccb140f1593a26 size=512
 slot0 @0x000 RAM magic=b'game002\x00' hdr+8=00000000 hdr+12 checksum=00000000 hdr+16 status=0 hdr+20=00000000 sav_hdr_bytes=00323030656d6167
 slot1 @0x098 RAM magic=b'game002\x00' hdr+8=00000000 hdr+12 checksum=00000000 hdr+16 status=0 hdr+20=00000000 sav_hdr_bytes=00323030656d6167
 slot2 @0x130 RAM magic=b'game002\x00' hdr+8=00000000 hdr+12 checksum=00000000 hdr+16 status=0 hdr+20=00000000 sav_hdr_bytes=00323030656d6167
 global @0x1c8 RAM magic=b'game002\x00' hdr+8=ffffffff hdr+12 checksum=b6ee6a07 hdr+16 status=1 hdr+20=ffffffff sav_hdr_bytes=00323030656d6167
 global payload RAM=ff ff 02 00 c0 00 00 00 00 01 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
 global payload fields u16+0=-1 u16+2=2 i32+4=192 i32+8=256
 CHECKSUM JenkinsLookup2(a=b=0x9e3779b9,c0=0x805) over RAM global payload 0x20B: computed=b6ee6a07 stored(logical hdr+12)=b6ee6a07 sav_bytes@0x1d0=b6ee6a07 match=True
 slot0 sav payload all FF: True
 slot1 sav payload all FF: True
 slot2 sav payload all FF: True
 mutation RAM payload+0 ^0xff -> recomputed=3a2db57f != stored b6ee6a07: True
== saves/cap-01-future-1.sav sha256=7b957593704c127c size=512
 slot0 @0x000 RAM magic=b'game002\x00' hdr+8=00000000 hdr+12 checksum=00000000 hdr+16 status=0 hdr+20=00000000 sav_hdr_bytes=00323030656d6167
 slot1 @0x098 RAM magic=b'game002\x00' hdr+8=00000000 hdr+12 checksum=00000000 hdr+16 status=0 hdr+20=00000000 sav_hdr_bytes=00323030656d6167
 slot2 @0x130 RAM magic=b'game002\x00' hdr+8=00000000 hdr+12 checksum=00000000 hdr+16 status=0 hdr+20=00000000 sav_hdr_bytes=00323030656d6167
 global @0x1c8 RAM magic=b'game002\x00' hdr+8=ffffffff hdr+12 checksum=939f3cdb hdr+16 status=1 hdr+20=ffffffff sav_hdr_bytes=00323030656d6167
 global payload RAM=00 00 02 00 c0 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
 global payload fields u16+0=0 u16+2=2 i32+4=192 i32+8=256
 CHECKSUM JenkinsLookup2(a=b=0x9e3779b9,c0=0x805) over RAM global payload 0x20B: computed=939f3cdb stored(logical hdr+12)=939f3cdb sav_bytes@0x1d0=939f3cdb match=True
 slot0 sav payload all FF: True
 slot1 sav payload all FF: True
 slot2 sav payload all FF: True
 mutation RAM payload+0 ^0xff -> recomputed=9c527323 != stored 939f3cdb: True
```

Counterfactual check included above: flipping one RAM payload byte in either file changes the computed hash away from the stored value, i.e. the verified formula is sensitive to the exact payload bytes, matching the probe result in `PACKET.md` (`integrity_check_confirmed: true`, mutation at `0x1D0`, save rewritten after mutation).

## 5. Complete Field Map Table

Conventions: "Offset" is the **logical** EEPROM/RAM offset (the address the game passes to `FUN_0803e5fc`/`FUN_0803e6b4`). To obtain the physical `.sav` byte for a logical byte inside an 8-byte block, reverse the block: `physical = block_base + 7 - (logical - block_base)`. Multi-byte fields are little-endian in RAM; in the physical file their bytes consequently appear reversed within each block. "RAM Mirror Addr" is `unknown` throughout: RAM buffers are referenced only by unresolved literal-pool symbols (e.g. `_DAT_08033cf0` global payload, `_DAT_08034010` slot-header array, `uRam08033f20` shared slot-payload buffer), and the pointed-to `0x02xxxxxx`/`0x03xxxxxx` values are not present in the workspace corpus. Writers/Readers use the function addresses of §3.

| Offset (hex) | Size | Type / Endianness | RAM Mirror Addr | Writers / Callers | Readers | Observed Values in .sav | Confidence | How Mapped & Updated |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `0x000` (also `0x098`, `0x130`, `0x1C8`) | 8 | ascii, NUL-terminated | unknown (header buffers) | `0x08033f8c`, `0x0803440c`, `0x0803447c` via `0x08052414` (strcpy) | `0x08033ca0`, `0x08033e98`, `0x08033f24` via `0x08052468` (strcmp) | Physical `00 32 30 30 65 6D 61 67` at all 4 headers, both files; logical `game002\0` | `CONFIRMED_VERIFIED` | Copied/compared as a C string at header `+0`; never checksummed |
| `0x008` per header (global logical `0x1D0`, physical `0x1D4..0x1D5`) | 2 | u16_le (field A) | unknown | `0x08033f8c` writes `0` (slots) | none identified | Slots `0x0000`; global physical bytes are the high half of stored hash — see next rows for the block sharing | `CONFIRMED_STATIC` | Set as `*(u16 *)(header+8) = 0` during slot repair; global writers never touch it |
| `0x00A` per header | 1 | u8 (field B) | unknown | `0x08033f8c` writes `0` | none identified | `0x00` slots; global in hash block | `CONFIRMED_STATIC` | `*(u8 *)(header+10) = 0` in slot repair |
| `0x00B` per header | 1 | u8 (field C) | unknown | `0x08033f8c` writes `0` | none identified | `0x00` slots; global in hash block | `CONFIRMED_STATIC` | `*(u8 *)(header+11) = 0` in slot repair |
| `0x00C` per slot header (`0x00C`, `0x0A4`, `0x13C`) | 4 | u32_le Jenkins lookup2 of slot payload | unknown | Slot-payload writer **not in corpus**; `0x08033f8c` resets to `0` | `0x08033e98` compares vs `0x08052f20(payload, 0x80)` | `0x00000000` in all slots, both files | `CONFIRMED_STATIC` | Stored at header `+12`; only checked when status = 1, which never occurs in the samples |
| `0x1D4` logical / `0x1D0..0x1D3` physical (global header `+12`) | 4 | u32_le Jenkins lookup2 of global payload | unknown (caller-supplied global header) | `0x0803440c`, `0x0803447c` via `0x08052f20(payload, 0x20)` | `0x08033ca0` | cap-00: RAM `0xB6EE6A07`, physical `B6 EE 6A 07`; cap-01: RAM `0x939F3CDB`, physical `93 9F 3C DB` | `CONFIRMED_VERIFIED` | Recomputed and stored on every global save; verified byte-exact on both samples (§4.3) |
| `0x010` per header (`0x010`, `0x0A8`, `0x140`, `0x1D8`) | 4 | u32_le status enum (`0` empty, `1` occupied, `0xFFFFFFFF` invalid) | unknown | `0x08033f8c` (`0`), `0x0803440c`/`0x0803447c` (`1`) | `0x08033e98` (branch on `< 2`, `!= 0`), `0x08033ca0` (`< 2`); set to `0xFFFFFFFF` on hash mismatch | Slots `0`; global `1` (physical block ends `00 00 00 01`) | `CONFIRMED_VERIFIED` | Written directly; the sole validity selector besides magic/hash |
| `0x014` per header (`0x014`, `0x0AC`, `0x144`, `0x1DC` logical) | 4 | u32_le (field D) | unknown | `0x08033f8c` writes `0` (slots) | none identified | Slots `0x00000000`; global `0xFFFFFFFF` | `CONFIRMED_STATIC` | Reset in slot repair; never initialised by global writers, hence sentinel persists in global |
| `0x018..0x097` / `0x0B0..0x12F` / `0x148..0x1C7` (slot payloads) | 128 each | bytes, unknown layout | unknown (shared buffer `uRam08033f20` on load) | **Not in corpus** | `0x08033e98` reads `0x80` only when status = 1, hashes whole buffer | All `0xFF` (never written) in both files, all slots | `UNKNOWN` | Payload is treated by known code only as an opaque 128-byte hash input; no field split is justified |
| `0x1E0` logical global payload `+0` (physical `0x1E6..0x1E7`) | 2 | i16_le, clamped `0..5` on load | unknown (global payload buffer `_DAT_08033cf0`) | `0x0803440c` default `(short)_DAT_08034474`; retained by `0x0803447c` | `0x08033ca0` clamps `-1→0`, `>5→5` (via second pointer into payload) | cap-00: `-1` (`0xFFFF`); cap-01: `0` | `CONFIRMED_VERIFIED` | The cap-00→cap-01 change is exactly this clamp + re-save; semantics (e.g. a 0..5 index such as language among the six title languages) are `HYPOTHESIS` only |
| `0x1E2` global payload `+2` (physical `0x1E4..0x1E5`) | 2 | i16_le / u16_le, clamped `0..2` on load | unknown | `0x0803440c` writes `2` | `0x08033ca0` clamps at payload `+2` | `2` in both files | `CONFIRMED_VERIFIED` | Set by factory default; clamped on every successful global load |
| `0x1E4` global payload `+4` (physical `0x1E0..0x1E3`) | 4 | i32_le, clamped `0..0x100` (0..256) on load | unknown | `0x0803440c` writes `0xC0` (192); `0x0803447c` copies `*_DAT_080344d0` | `0x08033ca0` clamps `(i32)(payload+4)` | `192` in both files | `CONFIRMED_VERIFIED` (value/clamp); semantics `HYPOTHESIS` | A 0..256 scalar (volume-like); live value copied from a settings global on each settings save |
| `0x1E8` global payload `+8` (physical `0x1EC..0x1EF` range of the block) | 4 | i32_le, clamped `0..0x100` (0..256) on load | unknown | `0x0803440c` writes `0x100` (256); `0x0803447c` copies `*_DAT_080344d4` | `0x08033ca0` clamps `(i32)(payload+8)` | `256` in both files | `CONFIRMED_VERIFIED` (value/clamp); semantics `HYPOTHESIS` | As previous row; at the clamp maximum in samples |
| `0x1EC..0x1FF` global payload `+12..+31` | 20 | bytes / reserved | unknown | `0x0803440c` memset `0` | hashed as part of payload | All `0x00` in both files | `CONFIRMED_STATIC` | Covered by the Jenkins hash but never written/read individually in the corpus |
| Global header `+8..+11` as a whole (`0x1D0` logical block low half) | 4 | u32_le sentinel | unknown | none (never initialised) | hashed? No — headers are not hash-covered | `0xFFFFFFFF` in both files | `CONFIRMED_STATIC` | Persists because `FUN_0803440c/7c` write only header `+0`, `+12`, `+16`; likely erased-EEPROM residue, not a counter (it never changes) |

Note on the global header `+8` field: its logical bytes `0x1D0..0x1D3` are shared in the same reversed 8-byte block as the stored hash. In the physical file the hash bytes occupy `0x1D0..0x1D3` and the `0xFFFFFFFF` field occupies `0x1D4..0x1D7`; this is why `PACKET.md` lists `0x1D0..0x1D3` as the candidate checksum span while the code stores at header `+12`. Both descriptions refer to the same four hash bytes under the two offset conventions.

## 6. Save Fuzzing & Counterfactual Verification Plan

No paired `.ss` save states exist in this workspace (`states/` is empty), so the following are concrete, ready-to-run tests for when a state paired with either `.sav` is available. General repair procedure for any payload mutation: (1) decode the `.sav` to the RAM image by reversing every 8-byte block; (2) edit the **RAM** field; (3) recompute `JenkinsLookup2(payload)` per §4.2 over the full payload (`0x20` global / `0x80` slot); (4) store the result little-endian at RAM header `+12`; (5) re-encode by reversing every 8-byte block again; (6) boot the paired state / cold-reload. Mutating the raw file without steps (3)–(5) is itself the negative control.

| # | Physical `.sav` offset(s) | Mutation | Checksum repair? | Predicted observable effect |
|---|---|---|---|---|
| F1 | `0x1D0` (hash MSB) | Flip one bit, no repair | No (negative control; replicates the `PACKET.md` probe) | Global load fails hash in `FUN_08033ca0`; settings revert/rewrite on next save; already observed: `reverted_to_blank_on_mutation`-style rewrite and `save_rewritten_after_mutation: true` |
| F2 | `0x1E6..0x1E7` (RAM global payload `+0`) | Set RAM `+0` to `3`, repair hash | Yes | Value survives load (inside clamp `0..5`); whichever 0..5-indexed global option it drives (language hypothesis) changes in UI, and the file is **not** rewritten on boot |
| F3 | `0x1E6..0x1E7` | Set RAM `+0` to `0x0100` (256), repair hash | Yes | On load, clamp forces RAM value to `0` (negative → 0 branch is for sign; test the `>5` branch specifically with `6..32767`); next global save rewrites the file to the clamped value, as cap-00 (`-1`) → cap-01 (`0`) did |
| F4 | `0x1E4..0x1E5` (payload `+2`) | Set RAM `+2` to `0`, then separately to `99`, repair hash | Yes | `0` persists; `99` is clamped to `2` on load and rewritten on next save — distinguishes a 3-state option from a counter |
| F5 | `0x1E0..0x1E3` (payload `+4`) | Set RAM `+4` to `0`, then to `128`, then to `0x7FFFFFFF`, repair hash | Yes | First two persist (audible/visual level change, if volume-like); the third clamps to `256` and is rewritten on next save |
| F6 | `0x1EC..0x1EF` (payload `+8`) | Set RAM `+8` to `0`, repair hash | Yes | Independent of F5: if only one of F5/F6 changes audio, they are separate channels (e.g. music vs SFX); if neither does, the volume hypothesis is falsified |
| F7 | `0x1C9` (inside physical magic, block `0x1C8`) | Change physical byte `0x32` (`'2'`) to `0x33`, no repair | No | `strcmp` fails in `FUN_08033ca0`; global treated per the `FUN_080344dc` flag; global fields reset/re-saved. Do the same at `0x001` (slot 0 magic): `FUN_08033f24` stops counting slot 0 while `FUN_08033f8c` rewrites its header empty |
| F8 | `0x1DF` (last physical byte of global status block; RAM status `+16` LSB) | Set RAM status to `0` with repaired-by-definition state (header not hashed, so no repair needed) | No | Global payload ignored as "empty" despite bytes present; factory/default path expected. Set RAM status to `2`: both loaders reject (`< 2` test fails) — confirms status is an enum, not a bitfield |
| F9 | Slot 0 payload `0x018..0x097` + header `0x00C` | Craft a synthetic occupied slot: RAM payload all `0x00`, set RAM header status `+16 = 1`, store `JenkinsLookup2(128 × 0x00)` at header `+12`, encode | Self-repaired by construction | Decisive test of the **static-only** slot hash: if the game accepts slot 0 (counts it in `FUN_08033f24`, does not rewrite it empty in `FUN_08033f8c`, shows it in the slot UI), the `0x80`-byte coverage and this report's tail handling are verified; if it is rejected, the slot path differs and §5's slot rows must be downgraded |
| F10 | Slot 0, as F9 but payload all `0x00` except last byte `0x01` | Same repair | Yes | Exercises the lookup2 tail (`128 mod 12 = 8`, non-zero tail words). Acceptance verifies the generic tail in §4.2, which the global samples (zero tail) cannot |
| F11 | `0x1D8..0x1DB` physical (field D / status-adjacent bytes) | Set RAM header `+20` to `0`, `1`, `0xFFFFFFFF` in turn | No (header unhashed) | If nothing observable ever changes, field D is confirmed dead/reserved; any change identifies the only unmapped header consumer |
| F12 | Whole file | Replace the `.sav` with 512 × `0xFF` (erased) | No | First boot must recreate all three slot headers (magic + zero fields) via `FUN_08033f8c` and the global block via the factory path; the result should converge to a file whose non-`FF` bytes are the four headers plus global payload — a full end-to-end check of §2/§5 |

### Open questions carried forward

1. What fills the 128-byte slot payload, and which (untraced) function serialises gameplay state into it and flushes it at `slot*0x98+0x18`?
2. What are the EWRAM/IWRAM addresses behind `_DAT_08033cf0`, `_DAT_08034010`, `uRam08033f20` and the caller-supplied global header? (Requires the ROM or a symbol map; not present in the workspace.)
3. Who calls `FUN_08033ca0`, `FUN_08033f24`, `FUN_08033f8c`, `FUN_0803440c`, `FUN_0803447c`, and what game events trigger them?
4. What does the `FUN_080344dc` flag (`*_DAT_080344e8`) represent, and who sets it?
5. What is the ROM constant `_DAT_08034474` written as the factory default for global payload `+0`? (The cap-00 stored value `-1` is consistent with it, but the constant itself is not in the corpus.)
6. What are the gameplay meanings of global payload fields `+0` (`0..5`), `+2` (`0..2`), `+4`/`+8` (`0..256`), and of header fields A/B/C/D? Fuzz tests F2–F6/F11 are designed to settle them.

> **[← Back to Cinderella - Magical Dreams](Cinderella-Magical-Dreams)** · **[Save Data Index](Save-Data)** · Release Key: `BCDP-r0-7d8f07b7b1ecec94` · Confidence: `MEDIUM`

**Sample save file:** [download `.sav` (512 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/cinderella-magical-dreams/cinderella-magical-dreams.sav) — raw battery-save dump captured from clean-room emulation.

**Machine-readable format schema:** [save-format.json](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/cinderella-magical-dreams/save-format.json) (`gbakit-save-research/1`).

# Cinderella - Magical Dreams (Europe) (En,Fr,De,Es,It) — Clean-Room GBA Save Format Report

- Release key: `BCDP-r0-7d8f07b7b1ecec94`
- Game code / header family: `BCDP` / `BCD`
- ROM SHA-256: `7d8f07b7b1ecec94fff6f34c12b919520215f38dd3f3cd7d4bb7008e12bf3c02`
- Engine / SDK community: `comm-020`
- Evidence used (workspace only): `PACKET.md`, `hexdump_and_diffs.txt`, `cap-00-future-0.sav`, `cap-01-future-1.sav`, `decompiled.c`, `save_related_functions.c`, `callgraph.json`. No third-party game data was used.

## 1. Executive Summary & Overall Confidence

**Overall confidence: MEDIUM** (format structure, geometry, driver and checksum: effectively HIGH; per-field gameplay semantics and the emulator byte-order transform: MEDIUM — see below).

Proven by both decompiled code and `.sav` bytes (`CONFIRMED_VERIFIED`):

- The game uses a **512-byte EEPROM (EEPROM 4K = 4 Kbit)**. Exactly one **72-byte (`0x48`) save image** is read from and written to EEPROM byte offset 0. There are no slots, no backup copy, no generation counter and no ASCII magic.
- Integrity is a **seeded byte-sum**: `stored_u32le = (0x12345678 + sum of all 72 image bytes with the checksum field zeroed) & 0xFFFFFFFF`, stored little-endian in the last 4 bytes of the image (RAM offset `+0x44`). This reproduces the stored value in `cap-01-future-1.sav` exactly (computed `0x1234627B` = stored `0x1234627B`); the blank `cap-00-future-0.sav` correctly fails the check, which is the code path that manufactures the defaults seen in `cap-01`.
- The complete writer/reader chain was traced from the game state machine down to the DMA3 EEPROM serial driver at `0x0D000000`.

Static-only (`CONFIRMED_STATIC`, code-proven, not independently observable in the two snapshots): exact EEPROM wire protocol details, the device-type selection, write-verify retry behaviour, and every caller trigger in §3.

Hypotheses / unknowns (`HYPOTHESIS`/`UNKNOWN`): the gameplay meaning of most persisted words (only their copy paths and a few sentinel/clamp behaviours are code-visible); whether the `.sav` file's per-8-byte-block byte reversal (see §2) is an emulator packing artefact or the true EEPROM cell order — the checksum sum is invariant under that permutation, so the checksum verdict does not depend on resolving it; the numeric RAM address of the heap-allocated game object (only the global pointer cell is visible in decompilation).

Corpus limits: only 2 snapshots, of which 1 is blank (all `0xFF`) and 1 is a valid early save. There are no paired `.ss` save states in this workspace (`states/` is empty), so §6 is a plan, not an executed result. `PACKET.md` §1's cold-reload probe (`integrity_check_confirmed: true`, mutation at `0x0` produced a visual delta, save preserved on load) is consistent with the checksum + load behaviour derived here, but was not re-executed.

## 2. Physical Media, Slot Geometry & Redundancy

| Property | Value | Evidence |
|---|---|---|
| Media kind | EEPROM, 512 bytes (`eeprom512`; "EEPROM 4K" = 4 Kbit) | `FUN_08005514` returns `0x200` for device type 0; `.sav` files are 512 bytes; driver talks to `0x0D000000` via DMA3 |
| SDK save tags in ROM | none detected | `PACKET.md` §1 |
| Fill / erased byte | `0xFF` | blank snapshot is 512 × `0xFF`; tail of valid snapshot is `0xFF` |
| Save image size | 72 bytes (`0x48`) | `FUN_0801ee34`/`FUN_0801ef34` both pass length `0x48` |
| Save image EEPROM offset | byte offset 0 (block 0) | both passes use offset argument `0` |
| EEPROM block size | 8 bytes (9 blocks: 0–8) | `FUN_08029674`/`FUN_0802971a` loop `(len+7)>>3` blocks of 8 bytes |
| Number of slots / copies | **1** (single image, no backup) | only offset-0/`0x48` accesses exist in the EEPROM cluster |
| Mirroring / redundancy | none, except write-verify with up to 3 attempts per 8-byte block (`FUN_08029be4`) | §3 |
| Generation / sequence counter | none | no counter field is incremented anywhere in the serialize path |
| Selection rule | not applicable (single copy). Validity rule: seeded byte-sum at image `+0x44` must match (see §4); on mismatch the loader substitutes factory defaults in RAM (it does **not** rewrite the EEPROM at load time) | `FUN_0801ee34` |
| Used range in `.sav` | file `0x00–0x47` (72 bytes); `0x48–0x1FF` remains `0xFF` in both snapshots | hexdump + Python scan |
| Active (non-`0xFF`) ranges, valid snapshot | `0x00–0x03`, `0x08–0x13`, `0x18–0x23`, `0x28–0x47` (60 bytes differ from blank; written `0x00` bytes count as active) | `hexdump_and_diffs.txt` |

### File layout vs. RAM layout (byte-order transform)

The decompiled serialize/deserialize code (`FUN_0801ef34`/`FUN_0801ee34`) works on a 72-byte RAM staging buffer whose last word (`+0x44`) is the checksum and whose words at `+0x30/+0x34` receive the small integers 7 and 8 on the default path. In the `.sav` file, the word `12 34 62 7B` sits at file offset `0x40`, not `0x44`, and the small integers appear as `00 00 00 08` / `00 00 00 07`. Reversing each 8-byte EEPROM block maps file ↔ RAM exactly and consistently:

- file block 8 `12 34 62 7B 00 00 00 00` → RAM `+0x40 = 0x00000000`, RAM `+0x44 = 0x1234627B` (little-endian checksum — matches the code offset and endianness);
- file block 6 `00 00 00 08 00 00 00 07` → RAM `+0x30 = 7`, `+0x34 = 8` (exactly the loader's default constants, in the code's order);
- file blocks 0/2/4 (`00 00 00 00 FF FF FF FF`) → RAM record first words `0xFFFFFFFF` (the loader's default "empty record" word).

This is consistent with the MSB-first serial bit order of the EEPROM driver (`FUN_08029a2c` builds its DMA source buffer backwards; `FUN_08029968` reconstructs words MSB-first) combined with how the emulator packs serial bits into the `.sav` file. It is labelled `HYPOTHESIS` at the transform level: the alternative (file is the literal RAM image, checksum is big-endian at `0x40`) contradicts the decompiled offsets/endianness and turns the `+0x30/+0x34` fields into `0x08000000`/`0x07000000`, which the game code treats as small integers everywhere. All field offsets in §5 are given in **both** domains. The checksum itself is a plain byte sum and is identical in both domains.

Defaults manufactured by the loader on checksum failure (`FUN_0801ee34`, decompiled lines 4745–4755): staging buffer zeroed (`FUN_0802a284`, a memset), then `+0x30 = 7`, `+0x34 = 8`, `+0x40 = 0x000000FF`, and the first word of each of the 3 records (`+0x00`, `+0x10`, `+0x20`) set to `0xFFFFFFFF`. The valid snapshot matches this default state except that `+0x40` is `0` instead of `0xFF` — explained by `FUN_080221cc` (lines 5616–5625): on first boot the game sees object field `+0x6C == 0xFF`, rewrites it to `0` and immediately saves. `cap-01-future-1.sav` is therefore best explained as the first-boot defaulted-then-saved image. This is an inference from code + bytes, not a directly observed boot.

## 3. Save Writer, Reader & Caller-Chain Architecture

How callers were mapped: (a) direct edges in `callgraph.json`; (b) textual `FUN_`/`func_0x` references in `decompiled.c` — necessary because several real calls are emitted as `func_0x08029674`-style tail/jumptable calls that the callgraph records as "no callers" for the EEPROM high-level wrappers (e.g. `FUN_08029674` and `FUN_0802971a` show `callers: []` in the graph but are called textually from `FUN_0801ef34` line 4866 and `FUN_0801ee34` line 4741); (c) constant tracking (`0x48` length, offset `0`, device type `0`) at each call site. Every `UNRECOVERED_JUMPTABLE` tail in this codebase is a return-by-jump, so callees listed from the decompiled bodies are the operative edges.

### 3.1 Low-level hardware I/O driver (EEPROM serial via DMA3)

| Addr | Role | Behaviour (decompiled proof) |
|---|---|---|
| `0x080298E8` | DMA3 transfer engine | Saves/restores an IRQ/DMA control word via `_DAT_08029948`-family pointers, programs DMA source (`_DAT_08029958` ← param_1), destination (`_DAT_0802995C` ← param_2) and count/control (`_DAT_08029960` ← `param_3 & 0xFFFF \| 0x80000000`, i.e. enable bit), then spins while the busy bit `0x8000` of the control high halfword is set. One endpoint is always `0x0D000000` (EEPROM bus) at its callers. This is the standard DMA3 register block at `0x040000D4` reached through ROM-resident pointer constants (the literal `0x040000D4` does not survive decompilation). |
| `0x08029968` | EEPROM read one 8-byte block | `param_1` = block address (masked 16-bit, range-checked against the device descriptor's block count at descriptor `+4`). Builds the address bitstream MSB-first on the stack (start/opcode words `1,1`), DMAs `addr_bits + 3` halfwords RAM→`0x0D000000`, then DMAs `0x44` (68) halfwords `0x0D000000`→RAM and reconstructs 4 × `u16` MSB-first into `param_2`. Callers: `0x08029B8C` only (plus the read loop in `0x0802971A` via `func_0x08029968`). |
| `0x08029A2C` | EEPROM write one 8-byte block | `param_1` = block address, `param_2` = 4 × `u16` source, `param_3` = wait-for-ready flag. Expands 64 data bits + address bits MSB-first into a stack bitstream (terminator words `0,1`), DMAs `addr_bits + 0x43` halfwords to `0x0D000000`, then polls the EEPROM busy bit (`uRam0d000000 & 1`) against a timer (threshold `0x88` ticks, counter wrap `0xE4`) and returns a status word. Callers: via wrapper `0x08029A18`. |
| `0x08029A18` | Write-block wrapper | Thin wrapper: `FUN_08029A2C(param_1, param_2, 1)` (wait enabled). Caller: `0x08029BE4`. |
| `0x08029B8C` | Verify one 8-byte block | Reads the block back via `FUN_08029968` into a stack buffer and compares 4 × `i16`; returns `0` on match, `0x8000` on mismatch. Caller: `0x08029BE4`. |
| `0x08029BE4` | Write-with-verify, retry ×3 | Up to 3 attempts of `FUN_08029A18` (write) followed by `FUN_08029B8C` (verify); stops on verified success, returns the last status. Caller: write loop in `FUN_08029674`. No static callers in the graph (called as `func_0x08029be4`). |
| `0x080298A0` | Select EEPROM device type | Stores one of two device-descriptor pointers (via `_DAT_080298B4`/`puRam080298C8`/`puRam080298E0` families) depending on whether its argument is `4` or `0x40`; the descriptor supplies block count (`+4`) and address-bit count (`+8`) used by `FUN_08029968`/`FUN_08029A2C`. Called only from `FUN_08029674`/`FUN_0802971A` (`func_0x080298a0(4)` for type 0, `(0x40)` for type 1). |
| `0x08005514` | EEPROM capacity query | Returns `0x200` (512) for type 0, `0x2000` (8192) for type 1, else 0. Called at the head of `FUN_08029674`/`FUN_0802971A`. The game always uses type 0 → 512-byte device, matching the `.sav` size. |

No SRAM (`0x0E000000`) byte-copy driver and no Flash `0x5555/0x2AAA` command sequence exists anywhere in the decompiled corpus; the only save-bus address is `0x0D000000`. This rules out SRAM/Flash media for this title.

### 3.2 High-level EEPROM byte-range API

| Addr | Role | Behaviour |
|---|---|---|
| `0x08029674` | EEPROM write bytes | Signature `(ctx, type, byte_offset, src, len)`. Calls `FUN_08005514`, takes/releases a lock via `FUN_0800A556`/`FUN_0800A54A` guarded by `FUN_0800A56E`, selects the device (`FUN_080298A0`), then for each of `(len+7)>>3` blocks: `memcpy` 8 bytes (`FUN_0802A2E0`) from `src + block*8` into a stack chunk and `FUN_08029BE4(block = byte_offset/8 + block, chunk)`. Returns 1 on success, 0 on first failed block. |
| `0x0802971A` | EEPROM read bytes | Mirror image: same prologue, then per block `FUN_08029968(block, stack_chunk)` followed by `memcpy` (`FUN_0802A2E0`) into `dst + block*8`. Returns 1/0. |
| `0x0800AA6A` | Checksum / hash dispatcher | Mode 0 (used by the save code): plain byte sum — `acc = seed; for each of len bytes: acc += byte` (32-bit). Mode 1 delegates to `func_0x0800552c` (not used by the save path; not further identified). Callers: `0x0801EE34`, `0x0801EF34` only. See §4. |
| `0x0802A284` | memset-zero | Used by the loader to zero the 72-byte staging buffer on checksum failure. |
| `0x0802A2E0` | memcpy | Used for the 8-byte block chunks and record copies. |
| `0x0802BB4C` / `0x0802BB30` | heap alloc / free | `func_0x0802bb4c(1, 0x48, 0, 0)` allocates the 72-byte staging buffer in both loader and saver; `func_0x0802bb30` frees it. (Names are decompiler placeholders; behaviour is alloc/free by usage.) |

### 3.3 Serialization / deserialization (game layer)

| Addr | Role | Behaviour |
|---|---|---|
| `0x0801EE34` | **Load + deserialize** (reader) | Allocates 72 bytes; `FUN_0802971A(ctx, type=0, offset=0, buf, 0x48)`; saves `stored = *(u32*)(buf+0x44)`, writes `0` there, recomputes `FUN_0800AA6A(0, buf, 0x48, seed=_DAT_0801F0D4)`. On mismatch: zero buffer, apply defaults (`+0x30=7`, `+0x34=8`, `+0x40=0xFF`, record first words `=0xFFFFFFFF`). Then copies into the game object: `obj+0x5C ← buf+0x30`, `obj+0x60 ← buf+0x34`, `obj+0x64 ← buf+0x38`, `obj+0x68 ← buf+0x3C`, `obj+0x6C ← buf+0x40`, and 3 records × 16 bytes `buf+0x00/0x10/0x20 → obj+0x18/0x28/0x38`. Frees the buffer. Sole caller: `0x0801EEDA`. |
| `0x0801EF34` | **Serialize + save** (writer) | Allocates 72 bytes; copies the game object back (`buf+0x30 ← obj+0x5C`, `+0x34 ← obj+0x60`, `+0x38 ← obj+0x64`, `+0x3C ← obj+0x68`, `+0x40 ← obj+0x6C`, records `obj+0x18/0x28/0x38 → buf+0x00/0x10/0x20`); computes `*(u32*)(buf+0x44) = FUN_0800AA6A(0, buf, 0x48, seed)` (the checksum field still holds its previous/zero value during computation in the fresh buffer — see §4 note); `FUN_08029674(ctx, type=0, offset=0, buf, 0x48)`; frees the buffer. Sole caller: `0x080221CC` (5 call sites, §3.4). |
| `0x0801EEDA` | Game-object constructor (load entry) | Allocates the `0x74`-byte game object (`func_0x0802bb80(0x74)`), stores it in the global pointer cell (`*_DAT_0801F0DC`), zeroes fields, runs sub-initialisers (`FUN_08004FFE`, `FUN_0800502A`, `FUN_08004FD6`, `FUN_08005044`) and finishes with `FUN_0801EE34(obj)` — i.e. **every game-object construction loads the save**. Caller: `0x08008274` (top-level init, as `func_0x0801eeda`). |
| `0x08008274` | Top-level init | Builds display/audio state, then constructs the game object via `FUN_0801EEDA` — the boot-time load entry point. No callers (entry). |

The game object (`0x74` bytes, heap-allocated; the global cell `*_DAT_0801F0DC` holds its address) is the in-RAM mirror. Its numeric EWRAM address (`0x02xxxxxx`) cannot be recovered from the decompiled text (all globals are unresolved ROM pointer constants), so §5 lists `ram_addr` as the object-relative offset rather than an absolute address. The 72-byte staging buffer is likewise a transient heap allocation, freed after each load/save.

### 3.4 ALL callers that mutate the in-RAM save struct before flushing

The only writer to EEPROM is `FUN_0801EF34`. Every path that changes persisted state funnels through the game object and then calls it. All such call sites are inside the main state machine `FUN_080221CC` (sole caller of `FUN_0801EF34` per callgraph and text), plus the load path above:

| # | Caller chain | Trigger context (from `FUN_080221cc` body) | RAM fields mutated before flush | How mapped |
|---|---|---|---|---|
| C1 | `0x08008274` → `0x0801EEDA` → `0x0801EE34` → `0x0802971A` → `0x08029968` → `0x080298E8` | Boot / game-object construction: EEPROM image is read and deserialized (or defaults manufactured on checksum failure). No EEPROM write. | Whole mirror: `obj+0x18..0x47` (3 records), `obj+0x5C,0x60,0x64,0x68,0x6C` | Callgraph edge `0801EEDA→0801EE34`; textual `func_0x0801eeda` in `FUN_08008274`; copy loops at decompiled lines 4757–4777 |
| C2 | `0x080221CC` → `0x0801EF34` → `0x0800AA6A` + `0x08029674` → `0x08029BE4` → `0x08029A18`/`0x08029A2C` → `0x080298E8` (write), `0x08029B8C` → `0x08029968` (verify) | First boot: `obj+0x6C == 0xFF` (unset sentinel from defaults) — the game forces `obj+0x6C = 0`, runs the selection menu `FUN_0801FE74(obj, &obj+0x6C, 0)`, then saves (lines 5616–5627) | `obj+0x6C` (`0xFF → 0`, then menu-chosen value 0–4 with wraparound in `FUN_0801FE74`) | Direct calls at lines 5617–5625; menu mutation of `*param_2` at lines 5243–5258 |
| C3 | `0x080221CC` → … → `0x0801EF34` (line 5661) | State-machine state 4 sub-menu (`func_0x08020152` loop) exits: choice 2 opens the same `FUN_0801FE74(obj, &obj+0x6C, 1)` selector, choice 3 calls `func_0x0801fa78`; the save at line 5661 runs **unconditionally** after the sub-menu loop | `obj+0x6C` (via selector); anything `func_0x0801fa78` changes (function not in the decompiled set — unresolved) | Lines 5649–5661 |
| C4 | `0x080221CC` → … → `0x0801EF34` (line 5668) | State `0xFF` handler: `func_0x0801f512(obj, &obj+0x70)` runs; if bit 8 of `obj+0x70` is set (`*(obj+0x70) << 0x17 < 0`), sets `obj+0x58 = 1` and saves | `obj+0x70` (not itself persisted), `obj+0x58` (not persisted — runtime flag), plus whatever `func_0x0801f512` wrote into the persisted fields (not in decompiled set) | Lines 5663–5669 |
| C5 | `0x080221CC` → … → `0x0801EF34` (line 5709) | End of a play round when returning to the non-title branch (`!bVar8`): marks progress | `obj+0x64 ← obj+0x64 \| 1` (bit 0 set) after `func_0x08020a9a(obj, 0)` | Lines 5706–5709 |
| C6 | `0x080221CC` → … → `0x0801EF34` (lines 5756, 5782) | Unlock/award: `func_0x08021080(obj, idx, …)` returns an id `≠ 0xFF` | `obj+0x64 ← obj+0x64 \| (1 << id)` (bitfield set), via `func_0x08020a9a(obj, id)` first | Lines 5752–5756 and 5778–5782 |
| C7 | `0x080221CC` → … → `0x0801EF34` (lines 5788, 5794) | Per-record progression: record word at `obj+0x18 + rec*0x10` compared against `0xC`/`0xFF` — if `> 0xC` it is reset to `0xFF` and saved (line 5788); else incremented by 1 and saved (line 5794). Also line 5720: `== 0xFF` → set to `0xD` before play (no immediate save; flushed by C6/C7 saves) | Record first words `obj+0x18/0x28/0x38 +0x00` (progression counter / sentinel — see §5 caveat) | Lines 5711–5720, 5784–5794 |
| C8 | `0x080221CC` (lines 5592–5593, 5632–5637) | Non-save mutations that set up later saves: `obj+0x6C` is pushed into a UI object (`*(char*)(*piRam080224e0 + 9)`) when `≠ 0xFF`; pointers to `obj+0x5C,0x60,0x64,0x68,0x70` are passed to the state machine helpers (`func_0x08021a08`, `func_0x08020716`, `func_0x08020152`, `func_0x08020c70`, `func_0x0802148a`) which read (and in unresolved cases may write) them | Potentially all persisted singles; the helper bodies `func_0x08020152`/`func_0x08020c70`/`func_0x0802148a`/`func_0x08020716` are **not in the 248-function decompiled set**, so their writes are an explicit evidence gap | Lines 5632–5701 |

Other relevant functions: `FUN_0801FE74` is the 5-entry selector UI that mutates `obj+0x6C` in place (values 0–4, wraparound, confirm/cancel handling) — it never touches EEPROM itself; `FUN_0801EFAE` (called from `FUN_0801FE74`'s exit path) tears down UI objects and calls `FUN_080290C8` — not a save writer. `FUN_080221CC` also calls `FUN_0801EF34` only at the five sites above; there is no autosave timer and no second writer anywhere in the corpus (the only `0x0D000000` references in all of `decompiled.c` are inside `FUN_08029968`/`FUN_08029A2C`).

## 4. Magic Signatures & Checksum / Integrity Algorithm

### Magic signatures

There is **no ASCII magic and no constant magic word** in the save image. `PACKET.md` reports `ascii_magic_strings: []`, and no constant-compare against the image exists in `FUN_0801EE34` other than the checksum. The bytes `12 34 62 7B` at file offset `0x40` look magic-like but are the **checksum value itself** for this particular (nearly-empty) image: `0x12345678 + 0xC03 = 0x1234627B`. On any other image content those 4 bytes will differ. The value `0x12345678` is the checksum **seed**, not stored magic.

### Checksum algorithm (exact)

- Function: `FUN_0800AA6A` mode 0 (decompiled lines 2999–3025), called from `FUN_0801EE34` (line 4744) and `FUN_0801EF34` (line 4864) with `(0, buf, 0x48, _DAT_0801F0D4)`.
- Formula: `acc = seed; for i in 0..71: acc = (acc + buf[i]) & 0xFFFFFFFF` — an 8-bit byte sum accumulated in 32 bits (equivalently `sum8` extended to 32 bits; **not** CRC, **not** XOR, no complement, no final negation).
- Seed: `_DAT_0801F0D4` is an unresolved ROM constant in the decompilation. Solving `stored − sum(image with checksum zeroed)` on the valid snapshot yields exactly **`0x12345678`**, the canonical test seed — this is treated as the seed value, verified on the sample below.
- Covered range: the full 72-byte image, RAM offsets `0x00–0x47` inclusive, with the 4 checksum bytes treated as `0`. In the loader this is explicit: `stored = *(u32*)(buf+0x44); *(u32*)(buf+0x44) = 0; computed = sum(buf, 0x48, seed)`. In the saver the fresh staging buffer's `+0x44` word is still zero at compute time (the buffer is newly allocated; note the code does not explicitly zero it — allocator behaviour is an assumption, see Open Questions).
- Stored at: RAM image offset `+0x44`, size 4, **little-endian u32**. In the `.sav` file domain (per-8-byte-block reversal, §2) those 4 bytes appear at file offset `0x40` in big-endian-looking order (`12 34 62 7B`).
- Decompiled C proof (verbatim logic):

```c
// FUN_0800aa6a (0x0800AA6A), mode 0 branch:
uVar3 = 0;
do {
  pbVar1 = (byte *)(param_2 + uVar3);
  uVar3 = uVar3 + 1;
  param_4 = (uint)*pbVar1 + param_4;   // param_4 starts as the seed
} while (uVar3 < param_3);             // param_3 = 0x48
// FUN_0801ee34: iVar8 = *(int *)(iVar1 + 0x44); *(u32 *)(iVar1 + 0x44) = 0;
//               iVar2 = FUN_0800aa6a(0, iVar1, 0x48, _DAT_0801f0d4);
//               if (iVar2 != iVar8) { /* zero + defaults */ }
// FUN_0801ef34: uVar3 = FUN_0800aa6a(0, iVar1, 0x48, _DAT_0801f0d4);
//               *(u32 *)(iVar1 + 0x44) = uVar3;
```

### Python verification against the real `.sav` files (executed in this workspace)

Script: `/tmp/verify_save.py` (byte-sum is permutation-invariant, so the block-reversal transform does not affect the result; the script applies it only to report RAM-domain fields).

```
saves/cap-00-future-0.sav: stored(RAM+0x44 LE)=0xffffffff computed=0x12345678+sum(0x48B,chk=0)=0x12349a34 match=False
saves/cap-01-future-1.sav: stored(RAM+0x44 LE)=0x1234627b computed=0x12345678+sum(0x48B,chk=0)=0x1234627b match=True
```

| File | Stored (RAM +0x44, LE) | Computed `0x12345678 + Σ bytes (chk=0)` | Match |
|---|---|---|---|
| `cap-00-future-0.sav` (blank, all `0xFF`) | `0xFFFFFFFF` | `0x12349A34` | **No — expected**: blank EEPROM fails integrity → loader manufactures defaults |
| `cap-01-future-1.sav` (valid) | `0x1234627B` | `0x1234627B` (image byte sum with checksum zeroed = `0xC03`) | **Yes — exact** |

The blank file failing is a positive control: it is exactly the input that drives `FUN_0801EE34` down the default-manufacturing branch whose constants (7, 8, `0xFFFFFFFF` record words) are visible, transformed, in the valid file.

## 5. Complete Field Map Table

Offsets are given as `file / RAM-image` (see §2 transform; records/singles below use RAM-image offsets in the first column pair). All multi-byte fields are `u32_le` in the RAM image. The RAM mirror is the heap game object (`obj`, address held in `*_DAT_0801F0DC`; absolute EWRAM address unrecoverable — `ram_addr` is therefore object-relative). Writers/readers list the game-layer functions; every write reaches EEPROM only via `FUN_0801EF34 → FUN_08029674`, every read only via `FUN_0801EE34 → FUN_0802971A`.

| Offset (hex) file/RAM | Size | Type / Endianness | RAM Mirror Addr | Writers / Callers | Readers | Observed Values in .sav | Confidence | How Mapped & Updated |
|---|---|---|---|---|---|---|---|---|
| `0x00 / 0x00` (rec0 word0) | 4 | u32_le | obj+0x18 | `FUN_0801EF34` (copy); mutated in `FUN_080221CC` C7 (increment / reset to `0xFF`, pre-set `0xD`) | `FUN_0801EE34` (copy); `FUN_080221CC` compares vs `0xC`/`0xFF`, clamps to `0xD` | RAM `0xFFFFFFFF` (file `00 00 00 00` at 0x04 after reversal — see §2) in cap-01; `0xFF`×4 in blank | CONFIRMED_STATIC (copy path); HYPOTHESIS (meaning) | Copied verbatim buf↔obj (`FUN_0801EE34` lines 4766–4777 loop, `FUN_0801EF34` lines 4851–4863). Loader default `0xFFFFFFFF`. Game treats the word as a small progression value (`==0xFF` sentinel, `>0xC` reset, `+1`) — width contradiction (`0xFFFFFFFF` vs `0xFF` compares) unresolved, see Open Questions |
| `0x04 / 0x04` (rec0 word1) | 4 | u32_le / unknown | obj+0x1C | `FUN_0801EF34` | `FUN_0801EE34` | 0 | UNKNOWN | Copied verbatim as part of the 16-byte record; no other access in the corpus |
| `0x08 / 0x08` (rec0 word2) | 4 | u32_le / unknown | obj+0x20 | `FUN_0801EF34` | `FUN_0801EE34` | 0 | UNKNOWN | Verbatim record copy only |
| `0x0C / 0x0C` (rec0 word3) | 4 | u32_le / unknown | obj+0x24 | `FUN_0801EF34` | `FUN_0801EE34` | 0 | UNKNOWN | Verbatim record copy only |
| `0x10 / 0x10` (rec1 word0) | 4 | u32_le | obj+0x28 | as rec0 word0 | as rec0 word0 | RAM `0xFFFFFFFF` | CONFIRMED_STATIC / HYPOTHESIS | Same record mechanism, index 1 (`rec*0x10` loops) |
| `0x14 / 0x14` (rec1 word1) | 4 | u32_le / unknown | obj+0x2C | `FUN_0801EF34` | `FUN_0801EE34` | 0 | UNKNOWN | Verbatim record copy only |
| `0x18 / 0x18` (rec1 word2) | 4 | u32_le / unknown | obj+0x30* | `FUN_0801EF34` | `FUN_0801EE34` | 0 | UNKNOWN | Verbatim record copy only (*object offset `obj+0x30` here is record space, distinct from staging-buffer `+0x30`) |
| `0x1C / 0x1C` (rec1 word3) | 4 | u32_le / unknown | obj+0x34* | `FUN_0801EF34` | `FUN_0801EE34` | 0 | UNKNOWN | Verbatim record copy only |
| `0x20 / 0x20` (rec2 word0) | 4 | u32_le | obj+0x38 | as rec0 word0 | as rec0 word0 | RAM `0xFFFFFFFF` | CONFIRMED_STATIC / HYPOTHESIS | Same record mechanism, index 2 |
| `0x24 / 0x24` (rec2 word1) | 4 | u32_le / unknown | obj+0x3C* | `FUN_0801EF34` | `FUN_0801EE34` | 0 | UNKNOWN | Verbatim record copy only |
| `0x28 / 0x28` (rec2 word2) | 4 | u32_le / unknown | obj+0x40* | `FUN_0801EF34` | `FUN_0801EE34` | 0 | UNKNOWN | Verbatim record copy only |
| `0x2C / 0x2C` (rec2 word3) | 4 | u32_le / unknown | obj+0x44* | `FUN_0801EF34` | `FUN_0801EE34` | 0 | UNKNOWN | Verbatim record copy only |
| `0x30 / 0x30` (single A) | 4 | u32_le | obj+0x5C | `FUN_0801EF34`; loader default `=7`; state-machine helpers via `&obj+0x5C` (C8) | `FUN_0801EE34` (`obj+0x5C ← buf+0x30`); `func_0x08020152`/`func_0x0802148a` take `&obj+0x5C` | RAM 7 (file BE-looking 8 at 0x30 is the reversed-domain artefact — §2) | CONFIRMED_STATIC | Direct word copy lines 4759/4845. Default 7 proves small-int semantics. Gameplay name unknown |
| `0x34 / 0x34` (single B) | 4 | u32_le | obj+0x60 | `FUN_0801EF34`; loader default `=8`; helpers via `&obj+0x60` | `FUN_0801EE34` (`obj+0x60 ← buf+0x34`); combined as `obj+0x5C + obj+0x60*0x10000` at line 5767 (packed pair) | RAM 8 | CONFIRMED_STATIC | Direct word copy lines 4760/4846. Default 8. The pair (A,B) is passed packed to `func_0x0800837a` — likely a coordinate/index pair; name unknown |
| `0x38 / 0x38` (single C, bitflags) | 4 | u32_le bitflags | obj+0x64 (obj+100) | `FUN_0801EF34`; `FUN_080221CC` C5 (`\|= 1`), C6 (`\|= 1<<id`) | `FUN_0801EE34` (`obj+0x64 ← buf+0x38`) | 0 | CONFIRMED_STATIC | Direct copy lines 4761/4847; bit-set sites lines 5708, 5755, 5781 prove bitflag semantics. Which bits map to which unlockables is UNKNOWN |
| `0x3C / 0x3C` (single D) | 4 | u32_le | obj+0x68 | `FUN_0801EF34`; helpers via `&obj+0x68` (`func_0x08020716` line 5646) | `FUN_0801EE34` (`obj+0x68 ← buf+0x3C`) | 0 | CONFIRMED_STATIC (copy); UNKNOWN (meaning) | Direct copy lines 4763/4849 |
| `0x44→file 0x40 / 0x40` (single E, selector) | 4 | u32_le | obj+0x6C | `FUN_0801EF34`; loader default `=0x000000FF`; `FUN_080221CC` C2 (`0xFF→0`), `FUN_0801FE74` selector (0–4 wraparound) | `FUN_0801EE34` (`obj+0x6C ← buf+0x40`); `FUN_080221CC` `==0xFF` sentinel test; mirrored to UI byte `+9` | RAM 0 | CONFIRMED_STATIC | Direct copy lines 4764/4850; sentinel + 5-value selector (0–4) proven at lines 5592, 5616, 5243–5258. Likely a language/profile index (5 languages in the title), but that identification is HYPOTHESIS — not asserted as fact |
| `0x40→file 0x44* / 0x44` (checksum) | 4 | u32_le sum | staging buf only (no obj field) | `FUN_0801EF34` via `FUN_0800AA6A` | `FUN_0801EE34` via `FUN_0800AA6A` | RAM `0x1234627B` (file bytes `12 34 62 7B` at file 0x40) | CONFIRMED_VERIFIED | §4. *File offset of the checksum bytes is 0x40; file 0x44 holds RAM `+0x40`'s bytes reversed (`00 00 00 00`) |
| `0x48–0x1FF` | 440 | bytes (unused) | — | nobody | nobody | all `0xFF` in both snapshots | CONFIRMED_VERIFIED | Never addressed: all EEPROM calls use offset 0, length `0x48`, on a 512-byte device |

## 6. Save Fuzzing & Counterfactual Verification Plan

No `.ss` save states exist in this workspace, so the reload oracle is: boot the ROM with a mutated `.sav`, let `FUN_0801EE34` run, and observe (a) whether defaults were manufactured (records `0xFFFFFFFF`, singles 7/8, selector `0xFF`→ first-boot flow), (b) the RAM mirror (`obj+0x18…`, `obj+0x5C…0x6C` via the global at `*_DAT_0801F0DC`), and (c) visible UI/gameplay deltas. Checksum repair for any mutation in RAM offsets `0x00–0x43`: recompute `stored = (0x12345678 + Σ 72 bytes with checksum word = 0) & 0xFFFFFFFF`, write it little-endian at RAM `+0x44`, then apply the per-8-byte-block reversal to obtain file bytes (or equivalently compute the sum directly on file bytes — the sum is identical — and place the 4 checksum bytes reversed into file block 8's first half). Predicted effects below are per the caller analysis in §3; each is falsifiable.

| # | Mutation (RAM offset) | Checksum repair? | Predicted observable effect |
|---|---|---|---|
| F1 | Checksum word (`+0x44`) += 1 (no other change) | No (deliberately broken) | Reload manufactures defaults: records empty, singles 7/8, selector forced through first-boot flow (`FUN_080221CC` C2). Proves the integrity gate and that no backup copy exists. Control: unmutated file must load normally. |
| F2 | Single A (`+0x30`): 7 → 0, then 7 → 255 (two runs) | Yes | Game starts with a different value for the (A,B) packed pair consumed at `FUN_080221cc` line 5767; expect a changed starting position/index or an out-of-range clamp/crash if 255 is invalid. Falsifies or confirms "small-int pair" semantics. |
| F3 | Single B (`+0x34`): 8 → 0 | Yes | Same pair as F2; changing B alone should move the high half of the packed `A + B*0x10000` argument — a visibly different effect from F2 confirms the packing. |
| F4 | Bitflags (`+0x38`): 0 → `0xFFFFFFFF`, then single bits `1<<0`, `1<<1`, `1<<5` | Yes | All-bits run should show every unlock/award governed by `obj+0x64` as unlocked; single-bit runs map bits to individual unlockables (C5/C6 set bits the same way). No visible change would falsify the bitflag reading. |
| F5 | Selector (`+0x40`): 0 → 4, then 0 → 5, then 0 → `0xFF` | Yes | 4 = last selector entry (menu wraps 0–4) — expect the 5th language/profile in UI; 5 = out-of-range probe (clamp, wrap or corrupt UI byte at `+9`); `0xFF` must trigger the first-boot forced-selection flow (C2) and an immediate re-save with `+0x40 = chosen value`. |
| F6 | Record 0 word0 (`+0x00`): `0xFFFFFFFF` → 0, then → 5, then → `0xFF` | Yes | Tests the width contradiction: 0/5 should behave as early progression values in the `FUN_080221CC` per-record loop (increment-on-success, reset above `0xC`); `0xFF` should be treated as the sentinel (pre-set to `0xD`). If `0xFFFFFFFF` and `0xFF` behave identically, the field is byte-wide in effect and the u32 store is incidental. |
| F7 | Record 1/2 word0 (`+0x10`/`+0x20`): one at a time → 3 | Yes | Confirms the 3 records are independent progression entries and identifies which on-screen entry each record drives. |
| F8 | Record word1–3 (`+0x04`…`+0x0C`): → `0xDEADBEEF` patterns | Yes | Expected: no gameplay change (verbatim-copied padding). Any change promotes that word from UNKNOWN and localises its reader outside the current corpus. |
| F9 | Single D (`+0x3C`) → 1 | Yes | `obj+0x68` is fed to `func_0x08020716` in state 3; expect a state-3-specific UI/progress change. No change ⇒ D is dormant in this build or consumed only by unresolved helpers. |
| F10 | Trailing byte (`file 0x48`) `0xFF` → `0x00`; and file block-8 byte swap (write checksum unreversed at file `0x44`) | n/a / No | `0x48` mutation must have zero effect (outside the 72-byte image — proves geometry). The unreversed-checksum file must fail integrity (defaults appear), proving the block-reversal transform and the stored location in one shot. |
| F11 | Whole-image zeroing except checksum recomputed over zeros | Yes | A "valid but empty" image: must load without default-manufacture (distinguishes "checksum valid" from "defaults" — records will be 0, not `0xFFFFFFFF`, singles 0, selector 0 with no first-boot flow). This is the cleanest discriminator between the checksum gate and content checks. |

General repair snippet (RAM domain, then transform to file domain):

```python
import struct
img = bytearray(ram_image_72_bytes)          # RAM domain
struct.pack_into('<I', img, 0x44, 0)
struct.pack_into('<I', img, 0x44, (0x12345678 + sum(img)) & 0xFFFFFFFF)
sav = bytearray(512)
for b in range(9):                            # per-8-byte-block reversal
    sav[b*8:b*8+8] = img[b*8:b*8+8][::-1]
sav[0x48:] = b'\xFF' * (512 - 0x48)
```

### Open Questions

1. Gameplay names for singles A–E, the 3 records' word1–3, and each bit of the `+0x38` bitflags — no string/UI evidence in the corpus names them; the "language index" reading of the selector (5 values, 5 title languages) is plausible but unproven.
2. Record word0 width contradiction: loader default stores `0xFFFFFFFF` (u32) while `FUN_080221CC` compares/increments it as if `0xFF`-sentinel small-int. F6 resolves this empirically.
3. The `.sav` block-reversal transform is inferred from code offsets + default constants + checksum placement jointly; F10's second half is the decisive test. (The checksum verdict itself does not depend on it.)
4. `_DAT_0801F0D4` (seed cell) and all `_DAT_` pointer contents are unresolved ROM constants in the decompilation; the seed value `0x12345678` is recovered arithmetically from the valid sample, not read from ROM.
5. `FUN_0801EF34` computes the checksum over a fresh heap buffer without explicitly zeroing `+0x44` first; correctness relies on the allocator returning a zeroed/fresh word there (or on the word's prior value being 0 in practice). One valid sample cannot distinguish these.
6. Helper bodies called with pointers to persisted fields (`func_0x08020152`, `func_0x08020c70`, `func_0x0802148a`, `func_0x08020716`, `func_0x0801f512`, `func_0x0801fa78`, `func_0x08021080`, `func_0x08020a9a`) are absent from the 248-function set; their reads/writes of the mirror are mapped only by call-site context (C3/C4/C8).
7. `FUN_0800AA6A` mode 1 (via `func_0x0800552c`) is unused by the save path and unidentified; the EEPROM device-type-1 (8192-byte) path is dead code for this title as far as the corpus shows.
8. Only one valid snapshot exists; field value ranges, progression maxima (`0xC`/`0xD` clamps suggest 13–14 steps) and bit assignments need the §6 experiments or more captures to confirm.

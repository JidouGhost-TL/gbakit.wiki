> **[← Back to LEGO Star Wars - The Video Game](LEGO-Star-Wars-The-Video-Game)** · **[Save Data Index](Save-Data)** · Release Key: `BLWE-r0-15f383f118a142fa` · Confidence: `MEDIUM`

# GBA Save Format — Clean-Room Reverse-Engineering Report

- Title: LEGO Star Wars - The Video Game (USA, Europe) (En,Fr,De,Es,It,Nl,Da)
- Release key: `BLWE-r0-15f383f118a142fa`
- Game code / header family: `BLWE` / `BLW`
- ROM SHA-256: `15f383f118a142fae39477874ba2dcfea4d6e0971bc18d697572d64a22daa743`
- Community: `comm-006`
- Sources used, and only those in the workspace: `PACKET.md`, `saves/cap-00-future-0.sav`, `saves/cap-01-future-1.sav`, `saves/hexdump_and_diffs.txt`, `ghidra/save_related_functions.c`, `ghidra/decompiled.c` (294 functions), `ghidra/callgraph.json`, plus standard GBA hardware addresses supplied in `PACKET.md`. No third-party wiki, decompilation, or cheat data was used.
- Method note on mapping: Ghidra output names most calls `func_0x........` and every function ends in an unrecovered jumptable tail-call. A caller was therefore mapped only when (a) the callee address literal appears in the caller's body in `ghidra/decompiled.c`, and/or (b) `ghidra/callgraph.json` lists the edge. Where the two disagree, the body text was treated as authoritative and the disagreement is stated. Global pointers appear as `_DAT_0801xxxx` / `_DAT_0804xxxx`: those hex values are ROM literal-pool addresses, not the RAM values loaded from them. The pointed-to RAM addresses are not present anywhere in the workspace, so no fixed `0x02xxxxxx`/`0x03xxxxxx` mirror address is claimed anywhere in this report.

## 1. Executive Summary & Overall Confidence

Overall confidence: **MEDIUM**.

Proven to **HIGH** confidence, by both decompiled code and the real `.sav` bytes:

- The save medium is a 512-byte EEPROM (`EEPROM 4K`, SDK tag `EEPROM_V124`, see §2), accessed as 64 blocks of 8 bytes through a serial bitstream clocked out/in by DMA3 to `0x0D000000` in [FUN_08047484](ghidra/decompiled.c:9599), [FUN_08047504](ghidra/decompiled.c:9630) and [FUN_080475c8](ghidra/decompiled.c:9704).
- The file layout is a 16-byte global header at `0x00`, followed by three contiguous 160-byte save slots at `0x10`, `0xB0`, `0x150`, and 16 unused bytes at `0x1F0`. This geometry is derived arithmetically from the block arguments in [FUN_08017f30](ghidra/decompiled.c) (`slot*0x14+2` blocks, `0x14` blocks), [FUN_08018064](ghidra/decompiled.c) / [FUN_08017fa8](ghidra/decompiled.c) (blocks 0–1 = header), and [FUN_080178a0](ghidra/decompiled.c) (slot start blocks 2, 22, 42, step `0x14`), and it matches the non-`0xFF` spans of both samples exactly.
- The 8-byte magic `7800OGEL` at offset `0x00`, and the 16-bit additive header checksum at offset `0x0E` (sum of the eight big-endian-interpreted words ≡ 0 mod 65536; stored word is the two's-complement negation of the sum of the other seven). The exact Python verification against both files is in §4: computed `0xFF80` = stored `0xFF80` in both samples; the little-endian interpretation was tested and fails in both, so the byte order claim is falsified-tested, not assumed.
- The complete low-level writer/reader/verify chain and the header load/create/flush chain (§3), including the fact that both available samples are in the "blank-initialised" state: header valid, and only the first 8 bytes of each slot ever written (all zero), with the remaining 152 bytes of each slot still at the `0xFF` fill. Consequently all three slots fail the game's own slot-validity sum (`0xFFB4 ≠ 0`, §4) and would be treated as empty/invalid on load.

What remains open, and why the overall grade is not HIGH:

- **No full-slot writer was found in the corpus.** The only traced writes to slot EEPROM space are the one-block blanking writes in `FUN_080178a0`. No traced function calls the multi-block writer with a 20-block count for a slot. The gameplay writer that serialises a populated 160-byte slot, and therefore the slot's internal field layout and the exact stored-checksum offset inside a slot, are **unknown** from this corpus. The trace-guided 294-function corpus presumably only contains code executed during the captures.
- Both samples are blank-state saves. No populated slot exists to map gameplay fields (progress, studs, characters, etc.) against. Every slot-payload field beyond "first block is zero in blank state" is `UNKNOWN`.
- The semantics of header bytes `0x08` and `0x0C`, the only two bytes that differ between the samples, are not written by any traced function other than the default-template copy. They are reported as observed values with `HYPOTHESIS`/`UNKNOWN` semantics (§5).
- The numeric RAM base of the save-manager struct cannot be recovered (see method note). RAM offsets *within* the struct are recovered; absolute RAM addresses are not.
- There are no paired `.ss` save states in this workspace (`states/` is empty), so §6 is a plan, not executed results. The `PACKET.md` cold-reload probe (mutation at `0x8` ⇒ integrity failure ⇒ save rewritten) is consistent with, and independently corroborates, the checksum in §4, but it is probe metadata, not a test run here.

`FUN_08047c5c`, listed as an MMIO seed in `ghidra/save_related_functions.c`, is a **false seed**: it is an integer divide/modulo helper (called as `func_0x08047c5c(uVar5, _DAT_080173ac)` from `FUN_0801731c`), touches no MMIO, and has no save role. It is excluded from the architecture below.

## 2. Physical Media, Slot Geometry & Redundancy

| Property | Value | Evidence |
|---|---|---|
| Media kind | EEPROM, 512 bytes total (`eeprom512`) | `PACKET.md` §1 (`EEPROM 4K`, `retained_sav_bytes: 512`); both `.sav` files are exactly 512 bytes; driver uses `0x0D000000` serial EEPROM access via DMA3, not `0x0E000000` SRAM/Flash |
| SDK tag | `EEPROM_V124@3148296` | `PACKET.md` §1 (tag string as found in ROM; the `@3148296` suffix is reproduced as given and is not interpreted further) |
| Fill / erased byte | `0xFF` (473 of 512 bytes in each sample) | Direct byte count, §4 output |
| Block geometry | 64 blocks × 8 bytes; one EEPROM access transfers one block = 4 × `u16` = 64 data bits | [FUN_08047504](ghidra/decompiled.c:9630) / [FUN_080475c8](ghidra/decompiled.c:9704) assemble/disassemble exactly 4 words per call; multi-block wrappers step the RAM pointer by 8 and the block index by 1 |
| Address width | Read from the EEPROM descriptor byte at `descriptor+8` in both driver functions; block index is bounds-checked against the `u16` at `descriptor+4` | `FUN_08047504`, `FUN_080475c8`. The descriptor values themselves are not in the workspace; a 64-block device implies a 6-bit block address, which is consistent with the stream lengths (address bits + 3 for read, address bits + 0x43 for write), but the descriptor bytes were not observed, so 6 bits is `CONFIRMED_STATIC` by arithmetic on stream lengths, not directly read |
| Header | Byte `0x00`–`0x0F`, blocks 0–1, 16 bytes | `FUN_0801811c(0,2,...)` / `FUN_08018198(0,2,...)` in `FUN_080180b4`, `FUN_08018064`, `FUN_08017fa8` |
| Slot 0 | Byte `0x10`–`0xAF`, blocks 2–21, 160 bytes (`0xA0`) | `FUN_08017f30`: start block `0*0x14+2 = 2`, count `0x14` |
| Slot 1 | Byte `0xB0`–`0x14F`, blocks 22–41, 160 bytes | start block `1*0x14+2 = 22` |
| Slot 2 | Byte `0x150`–`0x1EF`, blocks 42–61, 160 bytes | start block `2*0x14+2 = 42` |
| Unused tail | Byte `0x1F0`–`0x1FF`, blocks 62–63, 16 bytes, all `0xFF` in both samples | No traced reader/writer touches blocks 62–63; direct byte inspection |
| Redundancy / mirroring | **None found.** There is no backup copy, mirror, or A/B pair for the header or for any slot. Each region exists exactly once. Integrity rests solely on the additive checksums and on write-verify (§3, §4) | Exhaustive search of `ghidra/decompiled.c` for the EEPROM entry points: the only block ranges ever addressed are 0–1 (header), 2/22/42 (+20) (slots), and the 1-block blanking writes at 2/22/42 |
| Generation / sequence counters | **None proven.** No traced code maintains a generation counter or chooses between copies. Header bytes `0x08` and `0x0C` changed between captures in a checksum-compensating way (§4, §5) and are counter *candidates* only (`HYPOTHESIS`) | §5 |
| Selection rule | Header is loaded and validated first (`FUN_080180b4`). If invalid, a default header is created and every slot's first block is zeroed (`FUN_080178a0` → `FUN_08018064`). Then all three slots are loaded one after another into a shared 160-byte heap buffer and each is validity-flagged by its own additive sum (`FUN_08017eac` → `FUN_08017f30`, `FUN_08017ee8`, `FUN_080179c0`): valid ⇒ descriptor at manager `+0x14+8*slot` is activated; invalid ⇒ that 8-byte descriptor is zeroed. A byte at header/manager offset `+10` (file offset `0x0A`, value `0x00` in both samples) is passed to `FUN_0801d04c` as an index-like selector during load (`HYPOTHESIS`: current-slot/profile index) | §3, §5 |

Observed active spans corroborate the geometry: in both samples the only non-`0xFF` bytes are `0x00–0x17`, `0xB0–0xB7`, `0x150–0x157` — the header plus exactly the first block of each slot, which is precisely what the blank-initialisation path writes. The rest of each 160-byte slot is indistinguishable from never-written EEPROM, which is itself evidence that no populated slot write occurred before these captures.

## 3. Save Writer, Reader & Caller-Chain Architecture

All addresses are ROM addresses (`0x08xxxxxx`). "How mapped" states the evidence for each edge: **CG** = edge present in `ghidra/callgraph.json`, **TXT** = callee address literal present in the caller's body in `ghidra/decompiled.c`. The callgraph omits most `func_0x...` edges (e.g. it lists no callees for `FUN_0801811c`), so TXT is the primary evidence and CG is corroboration where present.

### 3.1 Low-level hardware I/O driver

#### [FUN_08047484 — DMA3 transfer engine](ghidra/decompiled.c:9599)

Signature: `FUN_08047484(src, dst, count)`. It saves an interrupt/DMA-enable halfword (`*_DAT_080474e4`), clears it, programs the DMA3 registers through the `_DAT_080474f4` (source), `_DAT_080474f8` (destination) and `_DAT_080474fc` (control/count) pointers with `count & 0xFFFF | 0x80000000` (DMA enable bit 31), applies a WAITCNT-related mask/or from `*_DAT_080474f0 + 6`, then busy-waits while bit `0x8000` of the control high halfword is set, and restores the saved enable value. One of the two addresses at every call site is `0x0D000000`, the GBA EEPROM serial data register/window. Callers (CG + TXT): `FUN_08047504`, `FUN_080475c8`. This is the standard Nintendo EEPROM-library DMA routine: the EEPROM is a 1-bit serial device, so each DMA halfword carries one serial bit in its LSB.

#### [FUN_08047504 — EEPROM read one block (8 bytes)](ghidra/decompiled.c:9630)

Signature: `FUN_08047504(block_index, ram_dst)`. Behaviour:

1. Masks the block index to 16 bits and bounds-checks it against the device block count at `descriptor+4`; on failure it returns the non-zero default `uRam08047520` (error).
2. Builds the read command bitstream on the stack: two `1` bits (start bit + read opcode MSB-first) followed by the block-address bits, most-significant bit first, count = byte at `descriptor+8`.
3. `FUN_08047484(stack, 0x0D000000, addr_bits + 3)` sends the command; `FUN_08047484(0x0D000000, stack, 0x44)` clocks back `0x44` = 68 halfwords (dummy bits plus 64 data bits).
4. Reassembles four `u16` words MSB-first from the received LSBs and stores them to `ram_dst .. ram_dst+7` (store pointer starts at `ram_dst+6` and decrements — word order within the block is handled by the library's bit ordering; see the byte-order discussion in §4).
5. Returns 0 on success.

Callers: `FUN_08047728` (CG + TXT) and `FUN_0801811c` (TXT; CG omits this edge).

#### [FUN_080475c8 — EEPROM write one block (8 bytes) + write-complete wait](ghidra/decompiled.c:9704)

Signature: `FUN_080475c8(block_index, ram_src, wait_flag)`. It expands the four source `u16`s and the block address into a serial bitstream terminated by `0, 1` (start + write opcode), sends `addr_bits + 0x43` halfwords (start + 2 opcode bits + address + 64 data bits) to `0x0D000000` via `FUN_08047484`, then polls the EEPROM data line (`uRam0d000000 & 1`) with a timeout accumulated from a timer register (`*_DAT_080476b4`, wrap `0xE4`, limit `0x88`) until the device signals write completion; with `wait_flag != 0` it waits for an additional cycle. Returns 0 on success, a non-zero library value on timeout. Callers: only via the wrapper `FUN_080475b4` (TXT).

#### [FUN_080475b4 — write-block wrapper](ghidra/save_related_functions.c:196)

Calls `func_0x080475c8(param_1, param_2, 1)` — i.e. always requests the write-complete wait. Caller: `FUN_08018198` (TXT).

#### [FUN_08047728 — EEPROM verify one block](ghidra/decompiled.c:9794)

Reads the block back with `FUN_08047504` into a 4-word stack buffer and compares all four `u16`s against the source buffer. Returns 0 on match, `0x8000` on first mismatch. Caller: `FUN_08018198` (TXT).

#### [FUN_0804743c — EEPROM access-mode set](ghidra/decompiled.c) , [FUN_08018220 — enter EEPROM access](ghidra/decompiled.c) , [FUN_0801826c — leave EEPROM access](ghidra/decompiled.c)

`FUN_08018220` saves a WAITCNT-class global (`*_DAT_0801825c = *_DAT_08018260`), writes a saved-state halfword, zeroes the control global, and calls `FUN_0804743c(4)`, whose `param == 4` branch stores a constant through `_DAT_08047450` — consistent with selecting the EEPROM wait-state/addressing mode before a burst of serial transfers. `FUN_0801826c` restores the saved global. Every multi-block transfer (§3.2) is bracketed by this pair. The exact register fields cannot be resolved further because the `_DAT_` values are not in the workspace (`CONFIRMED_STATIC` for the bracketing role, `UNKNOWN` for the exact bit fields).

There is **no** SRAM byte-copy driver, **no** Flash `0x5555`/`0x2AAA` command sequence, and **no** erase function anywhere in the save path; those alternatives from the packet template do not apply to this title. EEPROM "erase" is simply overwriting, and the only erase-like operation is the zeroing of slot first blocks in `FUN_080178a0`.

### 3.2 Multi-block transfer wrappers

#### [FUN_0801811c — read N blocks](ghidra/decompiled.c)

Signature: `FUN_0801811c(start_block, block_count, ram_dst)`. Calls `FUN_08018220`, then per block calls `FUN_08047504(block, dst)`, retrying a failing block while a counter starting at 3 has not run out (up to 4 attempts per block), advancing `dst += 8`, `block += 1`. Calls `FUN_0801826c` and returns `last_error == 0` as a boolean (1 = success). Callers (TXT): `FUN_08017f30`, `FUN_08017fa8`, `FUN_080180b4`. CG lists no callers/callees for this function — the edges are text-only, which is stated here rather than silently relying on the graph.

#### [FUN_08018198 — write N blocks with verify](ghidra/decompiled.c)

Same loop shape, but each block is written with `FUN_080475b4` and immediately verified with `FUN_08047728`; the block is retried while verify/write fails and the retry counter lasts. Callers (TXT): `FUN_080178a0` (count 1 per slot — blanking), `FUN_08017fa8` (count 2 — header), `FUN_08018064` (count 2 — header). **No caller passes a slot-sized count of 20.** That absence is the basis for the "no traced full-slot writer" finding in §1.

### 3.3 Checksum, serialisation and save-manager layer

The save manager is a RAM struct reached through several literal-pool pointers (`_DAT_0801790c`, `_DAT_08017a00`, `_DAT_08017f2c`, `_DAT_08017f6c`, `_DAT_08018024`, `_DAT_080180ac`, `_DAT_080180f0`). Their offsets are used identically (`+0x10` slot-buffer pointer, `+0x14` descriptors, `+0x2C` validity array), so they are treated as aliases for one manager object; whether they are literally the same pointer value cannot be proven from the workspace. Offsets below are offsets from that manager base. The first 16 bytes of the manager are the header's RAM mirror — proven by `FUN_08017fa8`, which checksums, compares and writes exactly those 16 bytes as EEPROM blocks 0–1.

#### [FUN_08018028 — sum16](ghidra/decompiled.c)

`FUN_08018028(ushort *p, uint byte_len)`: sums `byte_len >> 1` consecutive `u16` words, masking to 16 bits after each addition (`uVar1 = *param_1 + uVar1 & 0xFFFF`). Returns the 16-bit sum. This is the only checksum routine in the save path; there is no CRC, XOR-fold, or complement table anywhere in the traced save functions. Callers (CG + TXT): `FUN_08017ee8`, `FUN_08017fa8`, `FUN_08018064`, `FUN_080180b4`.

#### [FUN_08018064 — create default header and write it](ghidra/decompiled.c)

Copies a 16-byte ROM template (`_DAT_080180b0`, source of the `7800OGEL` magic and default field values) into the header mirror with the memcpy `FUN_08013828`, computes `sVar2 = FUN_08018028(mirror, 0x10)`, stores `*(short*)(mirror + 0xE) = -sVar2`, and writes blocks 0–1 with `FUN_08018198(0, 2, mirror)`. Caller: `FUN_080178a0` (TXT) on the invalid-header path. Note it does not explicitly zero offset `0x0E` before summing, unlike `FUN_08017fa8`; the stored result is still correct in both observed files (§4), which implies the template's checksum field contributes consistently — the template bytes themselves are not in the workspace, so this detail is `CONFIRMED_STATIC` for the algorithm and `UNKNOWN` for the template contents beyond the magic.

#### [FUN_080180b4 — validate header on load](ghidra/decompiled.c)

Reads blocks 0–1 into the header mirror (`FUN_0801811c(0, 2, mirror)`). Returns 0 (invalid) if the read fails **or** `FUN_08018028(mirror, 0x10) != 0`. Otherwise byte-compares the first 8 mirror bytes against the ROM constant at `pcRam08018118` (the magic) and returns 1 only if all 8 match. Caller: `FUN_080178a0` (TXT).

#### [FUN_08017fa8 — flush header if changed](ghidra/decompiled.c)

1. Reads the current EEPROM header into a 16-byte stack buffer: `FUN_0801811c(0, 2, &stack)`. If that read fails, returns failure without writing.
2. Mutates the RAM mirror: `*(u16*)(mirror + 0xE) = 0`, then `*(short*)(mirror + 0xE) = -FUN_08018028(mirror, 0x10)`.
3. Compares the mirror against the stack readback as four `u32`s; if identical, skips the write (returns success).
4. Otherwise writes blocks 0–1 with `FUN_08018198(0, 2, mirror)` (which itself write-verifies each block).

This is the **only traced writer of a checksummed save region**, and the only traced function that mutates header fields before flushing: it mutates exactly one field, the checksum at `+0xE`. No traced caller of `FUN_08017fa8` mutates any other header byte first — which is why the `0x08`/`0x0C` delta between samples (§5) cannot be attributed to a traced writer.

Caller (CG + TXT): `FUN_0802c960`, which executes `FUN_0801bd2c(); FUN_08017fa8(); FUN_0801bd50();`. `FUN_0801bd2c` and `FUN_0801bd50` are one-line wrappers around `func_0x08044420` / `func_0x080443f0`, neither of which is among the 294 decompiled functions, so their role (plausibly a lock/unlock or sound/task bracket) is `UNKNOWN`. `FUN_0802c960` itself has no callers in the callgraph and no textual caller; its trigger context (menu exit, autosave point, etc.) is `UNKNOWN`.

#### [FUN_080178a0 — save-manager initialisation / load orchestrator](ghidra/decompiled.c)

1. Allocates the shared slot buffer: `*(manager + 0x10) = FUN_080135d0(0xA0)` (heap allocator; `FUN_080135d0` aligns, calls the heap in `FUN_08013538`, and zero-fills via `FUN_080137a0`).
2. `iVar3 = FUN_080180b4()` — validate header (§3.3).
3. If invalid: `FUN_08018064()` (create + write default header), `FUN_08017948()` (zero the 160-byte slot buffer in RAM), then for each slot `n = 0,1,2`: `FUN_08018198(2 + 0x14*n, 1, slot_buffer)` — writes **one** zeroed block at each slot's start. This exactly produces the observed sample state.
4. Reads the selector byte `*(u8*)(manager + 10)` — i.e. header file offset `0x0A` — passes it to `FUN_0801d04c`, and copies it to a global byte at `_DAT_08017910 + _DAT_08017914`. `FUN_0801d04c` stores it through `_DAT_0801d07c` and indexes a table with `param * 4`, consistent with a current-profile/slot index (`HYPOTHESIS`).
5. Calls `FUN_08017eac()` to load all slots.

`FUN_080178a0` has no callers in the callgraph and no textual caller in the corpus; it is reached through an unrecovered jumptable/function-pointer path. Boot-time init is the natural reading, labelled `HYPOTHESIS` for the trigger, `CONFIRMED_STATIC` for the body.

#### [FUN_08017948 — zero slot buffer](ghidra/decompiled.c)

`FUN_080137a0(*(manager + 0x10), 0, 0xA0)` — memsets the shared slot buffer to zero. (`FUN_080137a0` is a byte-value fill routine.) Callers (CG records `FUN_08017f30`; TXT shows the call in `FUN_08017948`'s own definition and its use from `FUN_080178a0`): used on the blank-initialisation path before the one-block slot writes.

#### [FUN_08017f30 — load one slot into the shared buffer](ghidra/decompiled.c)

First zero-fills the shared buffer (`FUN_08017948();`, corroborated by the callgraph edge `0x08017f30 → FUN_08017948`), then calls `FUN_0801811c(slot*0x14 + 2, 0x14, *(manager + 0x10))`: reads the slot's full 20 blocks into the shared heap buffer, overwriting whatever slot was there before. Caller: `FUN_08017eac` (TXT).

#### [FUN_08017ee8 — slot validity flag](ghidra/decompiled.c)

Computes `sVar2 = FUN_08018028(*(manager + 0x10), 0xA0)` over the just-loaded slot buffer and writes `*(u32*)(manager + 0x2C + 4*slot) = (sVar2 == 0)`. So each slot carries the same sum-to-zero integrity rule as the header, over its full 160 bytes. Caller: `FUN_08017eac` (TXT).

#### [FUN_080179c0 — post-load per-slot activation](ghidra/decompiled.c)

If `*(manager + 0x2C + 4*slot) == 0` (invalid): memsets the 8-byte descriptor at `manager + 0x14 + 8*slot` to zero. Else: stores `*(manager + 0x3C) = *(manager + 0x10)`, `*(manager + 0x40) = 0`, and calls `func_0x0802c164(manager + 0x14 + 8*slot)`. `0x0802c164` is **not** among the 294 decompiled functions, so what activation does with the descriptor is `UNKNOWN`. Caller (CG + TXT): `FUN_08017eac`.

#### [FUN_08017eac — load all slots](ghidra/decompiled.c)

For `slot = 0,1,2`: `FUN_08017f30(slot); FUN_08017ee8(slot); FUN_080179c0(slot);`. Caller: `FUN_080178a0` (TXT). Because the slot buffer is shared, after this loop the buffer holds slot 2's data; per-slot state survives only in the descriptors at `manager+0x14` and validity flags at `manager+0x2C`.

### 3.4 Caller-chain summary

| Chain | Sequence | Trigger / notes |
|---|---|---|
| Boot / manager init | `? → FUN_080178a0 → FUN_080180b4 → FUN_0801811c → FUN_08047504 → FUN_08047484 (DMA3 → 0x0D000000)` | Entry caller not in corpus (unrecovered jumptable). Validates header |
| Blank re-init (invalid header) | `FUN_080178a0 → FUN_08018064 → FUN_08013828 (template memcpy) + FUN_08018028 + FUN_08018198 → FUN_080475b4 → FUN_080475c8 → FUN_08047484`, then `FUN_08017948` + `FUN_08018198(start,1,buffer)` ×3 slots | Produces exactly the observed sample state |
| Load all slots | `FUN_080178a0 → FUN_08017eac → {FUN_08017f30 → FUN_0801811c → FUN_08047504 → FUN_08047484; FUN_08017ee8 → FUN_08018028; FUN_080179c0} ×3` | Shared 160-byte heap buffer at `manager+0x10` |
| Header flush | `? → FUN_0802c960 → FUN_0801bd2c (?) ; FUN_08017fa8 → FUN_0801811c (readback) + FUN_08018028 (recompute) + FUN_08018198 (write+verify) → FUN_080475b4/FUN_08047728 → FUN_08047504/FUN_080475c8 → FUN_08047484 ; FUN_0801bd50 (?)` | Only traced checksummed writer. Mutates only header `+0xE` |
| Full populated-slot write | **Not present in corpus** | Open question, §5/§6 |

Excluded seed: `FUN_08047c5c` is an arithmetic divide/modulo helper with no MMIO access and no save role (see §1).

## 4. Magic Signatures & Checksum / Integrity Algorithm

### 4.1 Magic

- File offset `0x00`, 8 bytes: `37 38 30 30 4F 47 45 4C` = ASCII `7800OGEL`, present identically in both samples.
- Verified in code: `FUN_080180b4` byte-compares the first 8 bytes of the EEPROM-read header mirror against the ROM constant at `pcRam08018118` and rejects the header unless all 8 match; `FUN_08018064` installs those bytes from the ROM template at `_DAT_080180b0`. The constant bytes themselves are not reproduced in the decompiled text, so the code-side verification is `CONFIRMED_STATIC` (comparison exists, length 8, against a ROM constant) and the sav-side value is `CONFIRMED_VERIFIED`. Note the reversed-looking `OGEL`: that is the byte order as stored and as compared; no byte-swap is applied by the validation code, so `7800OGEL` is the on-media signature, not a display artefact to be "corrected" to `LEGO`.

### 4.2 Header checksum — exact algorithm

From [FUN_08018028](ghidra/decompiled.c) (sum), [FUN_08017fa8](ghidra/decompiled.c) and [FUN_08018064](ghidra/decompiled.c) (store), [FUN_080180b4](ghidra/decompiled.c) (validate):

- Algorithm: 16-bit additive sum (`sum16`), two's-complement negation on store. No seed, no final XOR, no CRC.
- Covered range: the entire region including the stored word — file bytes `0x00–0x0F` for the header (8 words). Validation succeeds iff `sum(words) & 0xFFFF == 0`.
- Store procedure (`FUN_08017fa8`, verbatim logic): set word at offset `0x0E` to 0, compute `s = sum16(region)`, store `(−s) & 0xFFFF` at offset `0x0E`.
- Stored offset/size: file offset `0x0E`, 2 bytes.
- **File byte order: big-endian per 16-bit word.** The decompiled sum operates on RAM `u16`s loaded from the mirror; the EEPROM driver assembles received bits MSB-first (`FUN_08047504`). When the 16 file bytes are interpreted as eight big-endian `u16`s, the rule holds exactly on both samples; interpreted as little-endian it fails on both (total `0x01FE ≠ 0`, computed negation `0x7F01 ≠` stored `0x80FF`). The endianness claim is therefore verified at the file level, and the RAM-level statement is: the checksum sums the eight `u16` words of the 16-byte mirror as assembled by the EEPROM read routine, in the order that makes the on-media bytes big-endian per word. A residual caveat: the driver's intra-block word ordering (stores start at `dst+6` and decrement in `FUN_08047504`) means a block-internal word permutation cannot be distinguished by an additive checksum (addition is commutative) or by the byte-wise magic compare if the ROM constant is stored in the same permuted order. File offsets in §5 are therefore the authoritative coordinate system; RAM-mirror offsets are stated as file-offset-equivalent, which is exactly how `FUN_08018064`/`FUN_08017fa8`/`FUN_080180b4` treat the mirror (template memcpy, `+0xE` store, 8-byte compare).

### 4.3 Slot checksum — exact algorithm (static)

`FUN_08017ee8` applies the identical routine to a slot: `FUN_08018028(slot_buffer, 0xA0) == 0` is the validity condition, i.e. the sum of the slot's 80 words must be 0 mod 65536. By analogy with the header, a writer must store the negated sum of the other 79 words in one word of the slot, most plausibly the last word (slot offset `0x9E`), but **no traced slot writer exists**, so the stored offset inside the slot is `HYPOTHESIS` (last word) and the sum rule itself is `CONFIRMED_STATIC`. On the blank samples every slot sums to `0xFFB4 ≠ 0` (four zero words from the blanked first block + 76 words of `0xFFFF`: `−76 mod 65536 = 0xFFB4`), so all three slots are invalid/empty under the game's own rule — verified numerically below.

### 4.4 Python verification output (executed against the real files)

Script: `/tmp/verify_save.py` (kept outside the deliverables; logic reproduced in the output). Run in this workspace:

```text
saves/cap-00-future-0.sav: len=512 sha256=c18a059881ae5d2785456eb7f46aac7b9019ef815d7879563cb59de8f71afffc
  header bytes: 37 38 30 30 4f 47 45 4c 04 85 00 00 00 00 ff 80  ascii=b'7800OGEL'
  BE words=['0x3738', '0x3030', '0x4f47', '0x454c', '0x485', '0x0', '0x0', '0xff80'] sum&0xffff=0x0000 storedBE@0x0E=0xff80 computed_neg_sum_others_BE=0xff80 MATCH=True
  LE words=['0x3837', '0x3030', '0x474f', '0x4c45', '0x8504', '0x0', '0x0', '0x80ff'] sum&0xffff=0x01fe storedLE@0x0E=0x80ff computed_neg_LE=0x7f01 MATCH=False
  slot0@0x010: sum80_BE=0xffb4 valid(sum==0)=False first8=0000000000000000 nonFF=8
  slot1@0x0b0: sum80_BE=0xffb4 valid(sum==0)=False first8=0000000000000000 nonFF=8
  slot2@0x150: sum80_BE=0xffb4 valid(sum==0)=False first8=0000000000000000 nonFF=8
  tail 0x1F0-0x1FF all FF: True, fill FF count=473/512
saves/cap-01-future-1.sav: len=512 sha256=17d9a6526b8519b7d0ec69289a49e3e7b1e1d4a1f1678cf6f7726af814bc1e12
  header bytes: 37 38 30 30 4f 47 45 4c 03 85 00 00 01 00 ff 80  ascii=b'7800OGEL'
  BE words=['0x3738', '0x3030', '0x4f47', '0x454c', '0x385', '0x0', '0x100', '0xff80'] sum&0xffff=0x0000 storedBE@0x0E=0xff80 computed_neg_sum_others_BE=0xff80 MATCH=True
  LE words=['0x3837', '0x3030', '0x474f', '0x4c45', '0x8503', '0x0', '0x1', '0x80ff'] sum&0xffff=0x01fe storedLE@0x0E=0x80ff computed_neg_LE=0x7f01 MATCH=False
  slot0@0x010: sum80_BE=0xffb4 valid(sum==0)=False first8=0000000000000000 nonFF=8
  slot1@0x0b0: sum80_BE=0xffb4 valid(sum==0)=False first8=0000000000000000 nonFF=8
  slot2@0x150: sum80_BE=0xffb4 valid(sum==0)=False first8=0000000000000000 nonFF=8
  tail 0x1F0-0x1FF all FF: True, fill FF count=473/512
diff: [('0x8', '0x4', '0x3'), ('0xc', '0x0', '0x1')]
```

Worked header check, sample 0: words BE `0x3738+0x3030+0x4F47+0x454C+0x0485+0x0000+0x0000 = 0x0080 (mod 65536)`; stored `0xFF80 = −0x0080`; total `0x0000`. Sample 1: `…+0x0385+0x0000+0x0100 = 0x0080`; stored again `0xFF80`; total `0x0000`. The two-sample delta (byte `0x08`: `04→03`, i.e. word-4 high byte −1 = `−0x0100`; byte `0x0C`: `00→01`, i.e. word-6 high byte +1 = `+0x0100`) nets to zero, so the same stored checksum remains correct in both files — consistent with a header flush through `FUN_08017fa8` recomputing the checksum after both fields changed (or with the fields having been written as a compensating pair). It also explains the `PACKET.md` probe: a single-byte mutation at `0x8` without that compensation breaks the sum, `FUN_080180b4` rejects the header, and the game rewrites a blank save — matching `integrity_check_confirmed: true`, `reverted_to_blank_on_mutation: true`.

Write-verify is the second integrity layer: every block written through `FUN_08018198` is read back and compared word-for-word by `FUN_08047728`, with retries. There is no redundancy copy to fall back to; a block that cannot be written/verified after retries simply makes the multi-block call return failure.

## 5. Complete Field Map Table

Coordinates are **file offsets** in the 512-byte `.sav`. "RAM Mirror Addr" is `null` throughout: the manager base pointer values are not in the workspace (§3.3); the RAM offset within the mirror/struct is given in the field name/evidence where known. Confidence values use the required vocabulary. Both samples are blank-state (§1), so "Observed Values" for slot payloads describe the blank state only.

| Offset (hex) | Size | Type / Endianness | RAM Mirror Addr | Writers / Callers | Readers | Observed Values in .sav | Confidence | How Mapped & Updated |
|---|---|---|---|---|---|---|---|---|
| `0x00` | 8 | ascii (`bytes`) | null (mirror `+0x00`) | `0x08018064` via template copy `0x08013828` from ROM `_DAT_080180b0`; flushed by `0x08017fa8`→`0x08018198` | `0x080180b4` (8-byte compare vs ROM `pcRam08018118`), `0x08017fa8` (readback compare) | `7800OGEL` in both files | CONFIRMED_VERIFIED | Code compares/copies exactly 8 bytes at mirror start; file bytes match in both samples |
| `0x08` | 1 | u8 | null (mirror `+0x08`) | No traced field writer; installed by `0x08018064` template copy, carried by `0x08017fa8` flush | `0x080180b4`/`0x08017fa8` only as part of the 16-byte checksummed/compare region | `0x04` (cap-00), `0x03` (cap-01) | HYPOTHESIS | High byte of header word 4 (BE `0x0485`→`0x0385`). Decremented between captures while `0x0C` incremented, net checksum-neutral. Counter-like, semantics unknown. Fuzz target §6 |
| `0x09` | 1 | u8 | null (mirror `+0x09`) | Template copy `0x08018064`; flush `0x08017fa8` | As above | `0x85` in both files | UNKNOWN | Low byte of header word 4. Constant across captures; no traced writer or semantic reader |
| `0x0A` | 1 | u8 | null (mirror `+0x0A`, read as `manager+10`) | Template copy `0x08018064`; flush `0x08017fa8` | `0x080178a0` reads `*(u8*)(manager+10)`, passes it to `0x0801d04c` (stores it and indexes a table by `value*4`) and copies it to a global byte | `0x00` in both files | HYPOTHESIS | Candidate current-slot/profile selector. Index-like use is static; that it selects among the 3 save slots is inferred, not proven |
| `0x0B` | 1 | u8 | null (mirror `+0x0B`) | Template copy `0x08018064`; flush `0x08017fa8` | Only as part of checksummed region | `0x00` in both files | UNKNOWN | High byte of header word 5 (BE `0x0000`). Reserved/zero in all evidence |
| `0x0C` | 1 | u8 | null (mirror `+0x0C`) | No traced field writer; template copy `0x08018064`; flush `0x08017fa8` | Only as part of checksummed region | `0x00` (cap-00), `0x01` (cap-01) | HYPOTHESIS | High byte of header word 6 (BE `0x0000`→`0x0100`). Incremented between captures, compensating `0x08`. Counter-like, semantics unknown |
| `0x0D` | 1 | u8 | null (mirror `+0x0D`) | Template copy `0x08018064`; flush `0x08017fa8` | Only as part of checksummed region | `0x00` in both files | UNKNOWN | Low byte of header word 6. Zero in all evidence |
| `0x0E` | 2 | u16, big-endian on media (sum word) | null (mirror `+0x0E`) | `0x08018064` (`=-sum16`), `0x08017fa8` (zero, recompute, `=-sum16`) | `0x080180b4` (validates total sum == 0), `0x08017ee8` (same routine for slots) | `FF 80` (`0xFF80`) in both files; computed `0xFF80` in both files | CONFIRMED_VERIFIED | §4: stored = `(−sum of other 7 BE words) & 0xFFFF`; total sum ≡ 0. LE interpretation falsified |
| `0x10` | 8 | bytes | null (slot buffer heap ptr at manager `+0x10`, block 2) | `0x080178a0` blank-init: `0x08018198(2,1,zeroed buffer)` after `0x08017948` memset | `0x08017f30`→`0x0801811c(2,0x14,buffer)` as part of slot 0 | `00×8` in both files | CONFIRMED_VERIFIED | First block of slot 0. Zero is the blank marker written by init; geometry from block arithmetic §2 |
| `0x18` | 152 | bytes (slot payload, unknown layout) | null (slot buffer `+0x08..`) | No traced writer (full-slot writer absent from corpus) | `0x08017f30` (full 160-byte slot read), `0x08017ee8` (validity sum) | All `0xFF` in both files (never written) | UNKNOWN | Slot 0 payload beyond the blanked first block. Internal fields unmappable without a populated sample or the missing writer |
| `0xAE`* | 2 | u16, big-endian on media (candidate) | null | No traced writer | `0x08017ee8` (total slot sum == 0 rule) | `FF FF` in both files | HYPOTHESIS | Candidate slot-0 checksum word at last word of slot (by header analogy). *Offset `0x10+0x9E = 0xAE`. Sum rule is CONFIRMED_STATIC; stored offset is not |
| `0xB0` | 8 | bytes | null (block 22) | `0x080178a0` blank-init: `0x08018198(22,1,zeroed buffer)` | `0x08017f30` slot 1 read (blocks 22–41) | `00×8` in both files | CONFIRMED_VERIFIED | First block of slot 1, as slot 0 |
| `0xB8` | 152 | bytes (slot payload, unknown layout) | null | No traced writer | `0x08017f30`, `0x08017ee8` | All `0xFF` in both files | UNKNOWN | Slot 1 payload, as slot 0 |
| `0x14E`* | 2 | u16 BE (candidate) | null | No traced writer | `0x08017ee8` | `FF FF` in both files | HYPOTHESIS | Candidate slot-1 checksum at `0xB0+0x9E`. As above |
| `0x150` | 8 | bytes | null (block 42) | `0x080178a0` blank-init: `0x08018198(42,1,zeroed buffer)` | `0x08017f30` slot 2 read (blocks 42–61) | `00×8` in both files | CONFIRMED_VERIFIED | First block of slot 2, as slot 0 |
| `0x158` | 152 | bytes (slot payload, unknown layout) | null | No traced writer | `0x08017f30`, `0x08017ee8` | All `0xFF` in both files | UNKNOWN | Slot 2 payload, as slot 0 |
| `0x1EE`* | 2 | u16 BE (candidate) | null | No traced writer | `0x08017ee8` | `FF FF` in both files | HYPOTHESIS | Candidate slot-2 checksum at `0x150+0x9E`. As above |
| `0x1F0` | 16 | bytes | null (blocks 62–63) | None traced | None traced | All `0xFF` in both files | UNKNOWN | Trailing EEPROM space never addressed by any traced function. Presumed unused |

Manager-RAM fields that are **not** stored in the `.sav` (listed so the RAM struct is not confused with the file): slot-buffer pointer at manager `+0x10` (heap, allocated by `FUN_080135d0(0xA0)` in `FUN_080178a0`); per-slot 8-byte descriptors at manager `+0x14 + 8*slot` (zeroed by `FUN_080179c0` for invalid slots, passed to the untraced `func_0x0802c164` for valid ones); per-slot validity `u32`s at manager `+0x2C + 4*slot` (written by `FUN_08017ee8`); activation pointers at manager `+0x3C`/`+0x40` (`FUN_080179c0`). None of these have file offsets.

Open questions carried to the JSON: (1) full populated-slot writer and slot payload layout; (2) exact stored-checksum offset inside a slot; (3) semantics of header bytes `0x08`, `0x09`, `0x0C`, `0x0D`, and confirmation that `0x0A` is the current-slot selector; (4) numeric RAM base of the manager struct and of the heap slot buffer; (5) entry callers of `FUN_080178a0` and `FUN_0802c960`, and the roles of `FUN_0801bd2c`/`FUN_0801bd50`/`func_0x08044420`/`func_0x080443f0`/`func_0x0802c164`; (6) EEPROM descriptor values (block count at `+4`, address-bit count at `+8`); (7) ROM template bytes at `_DAT_080180b0` beyond the magic, and the magic constant at `pcRam08018118` as stored in ROM (to close the intra-block word-order caveat in §4.2).

## 6. Save Fuzzing & Counterfactual Verification Plan

No `.ss` save states exist in this workspace, so none of these tests could be executed here. Each test starts from a copy of `cap-00-future-0.sav`, boots it, and observes (a) whether the save is accepted, rewritten, or blanked, (b) the resulting `.sav` bytes, and (c) any RAM/UI change. "Repair checksum" for the header means: set bytes `0x0E–0x0F` to `(−sum of the other seven big-endian words) & 0xFFFF`, big-endian. For a slot it means the candidate repair: set the slot's last two bytes (`base+0x9E`) to `(−sum of the other 79 big-endian words) & 0xFFFF` — labelled as testing the §5 hypothesis, since the slot stored offset is unproven.

| # | Offset(s) | Mutation | Checksum repair? | Predicted observable effect (from §3 code) |
|---|---|---|---|---|
| 1 | `0x00` | Flip one magic byte (e.g. `0x37→0x38`) | No | `FUN_080180b4` magic compare fails even though sum could be fixed separately ⇒ header rejected ⇒ `FUN_08018064` writes default header, slot first blocks re-zeroed; save returns to blank state. Distinguishes magic failure from checksum failure (compare with #2) |
| 2 | `0x08` | Single-byte change `0x04→0x05` | No | Sum ≠ 0 ⇒ `FUN_080180b4` rejects ⇒ blank re-init and save rewrite. This is the `PACKET.md` probe at `0x8`, already reported as `integrity_check_confirmed`; reproducing it confirms the covered range includes `0x08` |
| 3 | `0x08` | `0x04→0x05` | Yes (header) | Header must now be **accepted** (magic intact, sum 0). If the game then behaves differently or later rewrites `0x08`, byte `0x08` has gameplay semantics; if it survives untouched across a save cycle, it is passive data. Primary test for the counter hypothesis |
| 4 | `0x0C` | `0x00→0x02` | Yes (header) | Same acceptance prediction as #3. Running #3 and #4 separately tells whether `0x08` and `0x0C` are independent fields or a compensating pair maintained by an untraced writer |
| 5 | `0x0A` | `0x00→0x01`, then `0x00→0x02`, then `0x00→0x03` | Yes (header) | If `0x0A` is the current-slot selector (`FUN_080178a0` → `FUN_0801d04c(value*4 table)`), values 1/2 should select slot 1/2 (observable once any slot is populated, or via which slot's descriptor activates in RAM); value 3 tests out-of-range handling (clamp, ignore, or crash). No file change predicted on load itself |
| 6 | `0x0E` | Corrupt checksum byte `0xFF→0xFE` only | No | Sum ≠ 0 with all data bytes intact ⇒ rejection and blank rewrite. Proves the stored word participates in validation (rules out a data-only sum) |
| 7 | `0x10` (slot 0 block 0) | Fill slot 0 (`0x10–0xAF`) with a known ramp pattern `00 01 02 …` | Candidate slot repair at `0xAE` | If slot validity is sum-to-zero with the checksum in the last word, `FUN_08017ee8` flags slot 0 valid and `FUN_080179c0` activates its descriptor instead of zeroing it — observable as the game offering/loading slot 0, or at minimum not treating it as empty. If still invalid, the stored offset hypothesis is wrong; repeat the repair at each candidate word offset (start word `0x10`, word after first block `0x18`) to locate it |
| 8 | `0xB0` vs `0x10` | Copy the (repaired) populated slot 0 image from #7 over slot 1 at `0xB0–0x14F` | Candidate slot repair at `0x14E` | Slot 1 should become independently valid/selectable, proving slots are independent 160-byte regions with no cross-slot coupling and no generation counter. Also tests slot selection via #5 |
| 9 | `0x18` | In an otherwise untouched blank save, change one payload byte `0xFF→0x00` deep in slot 0 | No | Slot 0 sum changes from `0xFFB4` to `0xFFB3` — still invalid either way, so **no observable change** is predicted. This is the negative control proving blank-state slot bytes are not individually interpreted |
| 10 | `0x1F0` | Write `0x00` over the tail `0x1F0–0x1FF` | No | No traced reader addresses blocks 62–63 ⇒ no observable change and no rewrite predicted. Any reaction would reveal an untraced consumer of the tail |
| 11 | Whole file | Truncate/extend copy to 256 / 1024 bytes, and separately present an all-`0xFF` 512-byte file | No | All-`0xFF`: header sum = `8×0xFFFF & 0xFFFF = 0xFFF8 ≠ 0` and magic fails ⇒ blank re-init (the factory-first-boot path). Size variants test emulator/media handling only; the game-side prediction is undefined because the driver bounds-checks block indices, not file size |
| 12 | `0x09` | `0x85→0x86` | Yes (header) | Acceptance predicted (sum repaired). Any gameplay/visual delta attributes semantics to the constant-looking byte `0x09`; no delta strengthens "static template byte" reading |

Predictions that would falsify the core findings: if #2 is accepted, the checksum does not cover `0x08` and §4 is wrong; if #3 is rejected despite a correct big-endian repair, the stored offset or byte order is wrong; if #7 with repair at `0xAE` plus alternates never activates slot 0, the slot sum rule or the shared-buffer load path has been misread. Each fuzz result should be recorded as the new `.sav` hash plus which of `FUN_080180b4`-accept / blank-rewrite / `FUN_08017fa8`-flush occurred, inferred from whether the file was rewritten and to what.

---

*End of report. Companion machine-readable deliverable: [save-format.json](save-format.json). Verification script used for §4 was run from `/tmp/verify_save.py` and its output is reproduced verbatim above.*

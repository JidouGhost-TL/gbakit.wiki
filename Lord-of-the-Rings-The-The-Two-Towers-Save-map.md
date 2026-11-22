> **[← Back to Lord of the Rings, The - The Two Towers](Lord-of-the-Rings-The-The-Two-Towers)** · **[Save Data Index](Save-Data)** · Release Key: `ALPE-r0-0c74d49252fce1e7` · Confidence: `MEDIUM`

**Sample save file:** [download `.sav` (512 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/lord-of-the-rings-the-the-two-towers/lord-of-the-rings-the-the-two-towers.sav) — raw battery-save dump captured from clean-room emulation.

**Machine-readable format schema:** [save-format.json](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/lord-of-the-rings-the-the-two-towers/save-format.json) (`gbakit-save-research/1`).

# GBA Save Format Report — Lord of the Rings, The - The Two Towers (USA, Europe) (En,Fr,De,Es,It,Nl)

Release key: `ALPE-r0-0c74d49252fce1e7` · Game code `ALPE` · ROM SHA-256 `0c74d49252fce1e7ce76b89810cdced6b0d374e6bfcef8fe910891b09d80ac79`

Clean-room sources used only: `saves/*.sav`, `saves/hexdump_and_diffs.txt`, `ghidra/decompiled.c` (255 functions), `ghidra/save_related_functions.c`, `ghidra/callgraph.json`, and standard GBA hardware addresses given in `PACKET.md`. No third-party game-specific material was used.

## 1. Executive Summary & Overall Confidence

**Overall confidence: MEDIUM.**

Proven by both decompiled code and real `.sav` bytes (`CONFIRMED_VERIFIED`):

- The save medium is a 512-byte EEPROM image. Both samples are exactly 512 bytes, the SDK tag is `EEPROM_V122`, and the low-level driver talks to EEPROM at `0x0D000000` through DMA3.
- The first 32 bytes are a global header. On disk it starts with ASCII `30ABGROL`. After undoing the EEPROM driver's per-8-byte-block byte reversal, the RAM header starts with `LORGBA03`.
- The header integrity algorithm is a 16-bit additive checksum. The sum of the sixteen `u16` words in the RAM header is `0x0000` in both samples. The stored checksum is at RAM offset `0x1E`, which maps to file offset `0x18`. Python computed `0xF515` / `0xF415` versus stored `0xF515` / `0xF415`: exact match in both files.
- Mutating file byte `0x16` changes RAM header byte `0x11`. In the two samples that byte changes `0 -> 1` and the checksum word changes by the exact compensating amount. This also explains the packet probe: a mutation at `0x16` breaks the header sum, validation fails, and the game rewrites a blank/formatted save.

Static-only (`CONFIRMED_STATIC`):

- Four 120-byte save slots are loaded after the header. Each slot is read as fifteen 8-byte EEPROM blocks and validated with the same sum-to-zero rule over sixty `u16` words, plus a range check on the word at slot RAM offset `0x66`.
- The full caller chains for boot validation, header formatting, slot loading, and header flushing are traced below from direct `func_0x...` call sites in `ghidra/decompiled.c`, cross-checked against `ghidra/callgraph.json` where that graph captured the edge.

Open / hypothesis (`HYPOTHESIS` / `UNKNOWN`):

- All four slots are all-zero in both samples, so no populated slot field beyond the validator word at RAM `+0x66` can be named from bytes.
- No direct slot-write call (`FUN_08035838` with a slot start block) exists in the traced decompilation. The slot EEPROM writer is therefore not recovered. This is the main reason the overall rating is not `HIGH`.
- Exact numeric RAM base addresses cannot be recovered from this export. Ghidra left every `_DAT_...` literal unresolved, so RAM mirrors are given as struct offsets, not as `0x02...`/`0x03...` addresses.
- The exact EEPROM block numbers for slots are not literal-recovered. Sequential blocks `4, 19, 34, 49` fit the geometry exactly and are labelled hypothesis.

## 2. Physical Media, Slot Geometry & Redundancy

| Property | Value | Evidence | Confidence |
|---|---|---|---|
| Media kind | EEPROM, 512 bytes (`eeprom512`) | `PACKET.md` `EEPROM 4K`, SDK tag `EEPROM_V122@3307084`, 512-byte `.sav` files, driver uses `0x0D000000` + DMA3 | CONFIRMED_VERIFIED |
| File size | 512 bytes | Both `saves/*.sav` are 512 bytes | CONFIRMED_VERIFIED |
| Fill byte | `0x00` | Packet profile and hexdumps: everything outside the header is `0x00` | CONFIRMED_VERIFIED |
| EEPROM block size | 8 bytes | `FUN_08035804` / `FUN_08035838` advance the RAM pointer by 8 and the EEPROM address by 1 per iteration | CONFIRMED_STATIC |
| Block count | 64 blocks | 512 / 8; `FUN_08035754` writes `0x40` blocks in format path | CONFIRMED_STATIC |
| Global header | File `0x00-0x1F`, 32 bytes, EEPROM blocks 0-3 | `FUN_080357ac` and `FUN_08035670` read/write `(0, 4, ...)` | CONFIRMED_VERIFIED |
| Save slots | 4 slots × 120 bytes | `FUN_080355c0` loops slot index `0..3` with RAM stride `0x78`; `FUN_080356b8` reads `0xF` blocks per slot | CONFIRMED_STATIC |
| Slot file spans (hypothesis) | Slot 0 `0x20-0x97`, slot 1 `0x98-0x10F`, slot 2 `0x110-0x187`, slot 3 `0x188-0x1FF` | Sequential block hypothesis `4 + 15*n`; fills 512 exactly. Block table itself is at unresolved `_DAT_080356e8` | HYPOTHESIS |
| Redundancy / mirroring | None found | No second header copy, no A/B slot copy, and no duplicate-write path was found. `FUN_08035838` does write-then-verify per block, which is verification, not redundancy | CONFIRMED_STATIC |
| Generation / sequence counter | None found | No monotonic counter field was identified. Header RAM `+0x11` is a flag set to `1`, not a counter. No slot generation field is observable in blank slots | UNKNOWN |
| Selection rule | Header first; slots independent | Boot validates the header, formats the whole chip if invalid, restores the header settings byte, then loads each slot and accepts it only if its checksum and `+0x66` range check pass. There is no newest-copy selection because there is only one copy of each record | CONFIRMED_STATIC |

### EEPROM serialisation transform (critical for reading the `.sav`)

The EEPROM driver does not store RAM bytes in file order. Inside each 8-byte block, the read routine `FUN_08045dbc` reassembles sixteen 1-bit DMA samples at a time and stores the four resulting `u16` values backwards (`param_2 + 6`, then decrementing). Combined with MSB-first bit assembly, the net file-to-RAM transform proven by the checksum is:

```text
RAM byte at (block_base + i)  ==  file byte at (block_base + 7 - i),  for i in 0..7
```

In other words, reverse each 8-byte block to get the RAM image. Consequences verified in Section 4:

- File magic `30ABGROL` becomes RAM magic `LORGBA03`.
- RAM checksum word at header `+0x1E` appears at file offset `0x18` as big-endian-looking bytes (`F5 15` = RAM `u16 0xF515`).
- RAM header byte `+0x11` appears at file offset `0x16`. This is exactly the packet's mutation-probe offset.
- RAM header byte `+0x10` appears at file offset `0x17`.

Slot geometry in RAM is unaffected in size: each slot stays 120 bytes, only the byte order inside each 8-byte block changes.

## 3. Save Writer, Reader & Caller-Chain Architecture

### How callers were mapped

Two evidence sources were combined:

1. Direct call sites in `ghidra/decompiled.c`. Ghidra prints resolved direct calls as `func_0x080...(...)` inside the caller body. Every chain below was read from those bodies.
2. `ghidra/callgraph.json`. Where present, it confirms the same edges (for example `0x08045dbc -> 0x08045d3c`, `0x08045e6c -> {0x08045c70, 0x08045cf8, 0x08045d3c}`, `0x08045f48 -> 0x08045dbc`, `0x08035754 -> {0x0802abf4, 0x0802ac98, 0x0802ae10}`).

`ghidra/callgraph.json` is incomplete for the save subsystem: most functions from `0x0803557c` to `0x08035838` have empty caller/callee lists there, and almost every decompiled function ends in an `UNRECOVERED_JUMPTABLE` tail branch. Those tail branches hide callers that dispatch through function pointers or state tables. Where a caller is only reachable that way, this report says so instead of inventing an address. The top-level boot caller of `FUN_0803557c` and the menu caller of `FUN_08025f88` are in that unknown set.

### Low-level hardware I/O driver

| Function | Role | What it does |
|---|---|---|
| `FUN_08045bd0` (`0x08045bd0`) | EEPROM size select | Selects an EEPROM parameter set for argument `4`, another for `0x40`, and returns `1` for anything else. Called as `FUN_08045bd0(4)` at boot. The parameter-set contents are behind unresolved literals. |
| `FUN_08045c38` (`0x08045c38`) | EEPROM type select | If type index `<= 3`, stores it, points the current-type pointer at `table + index*4`, and returns the selected descriptor through the output pointer. Always called with type `2` by the save wrappers. Returns failure (`true`) for index `> 3`. |
| `FUN_08045d3c` (`0x08045d3c`) | DMA3 transfer | Saves and clears the DMA/interrupt control values behind its literals, writes source, destination, then `count \| 0x80000000` (DMA enable) to the DMA3 register group, and busy-waits while the control high bit is set. This is the `0x040000D4` DMA3 channel used for every EEPROM transfer. |
| `FUN_08045c70` (`0x08045c70`) | EEPROM DMA interrupt setup | Masks in the EEPROM/DMA interrupt bit (`8 << type_index`), copies a 3-`u16` handler/parameter block, and enables the transfer interrupt path. Called only by the write routine. |
| `FUN_08045cf8` (`0x08045cf8`) | EEPROM DMA interrupt teardown | Clears the same interrupt bit and restores the saved control word. Called at the end of the write routine. |
| `FUN_08045dbc` (`0x08045dbc`) | EEPROM read, one 8-byte block | If the block address is below the descriptor limit at `*(type + 4)`, it builds the address bitstream on the stack (address bits, then `1, 1` command bits), DMAs it to `0x0D000000` with length `addr_bits + 3`, then DMAs `0x44` halfwords back from `0x0D000000` and reassembles four `u16` values MSB-first, storing them backwards into the destination. Returns `0` on success by its tail value. |
| `FUN_08045e6c` (`0x08045e6c`) | EEPROM write, one 8-byte block | Expands the four source `u16` values plus the block address into a 1-bit-per-halfword stack bitstream ending in stop bits `0, 1`, DMAs `addr_bits + 0x43` halfwords to `0x0D000000`, arms the write-complete interrupt with `FUN_08045c70`, polls the EEPROM busy bit at `0x0D000000`, then tears down with `FUN_08045cf8`. |
| `FUN_08045f48` (`0x08045f48`) | EEPROM verify, one 8-byte block | Reads the block back with `FUN_08045dbc` into a stack buffer and compares four `u16` values. Returns `0` when all match, `0x8000` on the first mismatch. |

There is no SRAM byte-copy driver and no Flash `0x5555`/`0x2AAA` command sequence in the save path. The `0x08045bb4` function is a BIOS `software_interrupt(0xB)` helper used elsewhere for copies; it is not part of EEPROM save I/O.

### Buffer-level wrappers and checksum routines

| Function | Role | Contract |
|---|---|---|
| `FUN_08035804` (`0x08035804`) | EEPROM block read wrapper | Selects type `2`, then loops `count` times: `FUN_08045dbc(block, ram)`, `ram += 8`, `block += 1`. |
| `FUN_08035838` (`0x08035838`) | EEPROM block write wrapper | Selects type `2`, then loops `count` times: `FUN_08045e6c(block, ram)` followed by `FUN_08045f48(block, ram)` verify, `ram += 8`, `block += 1`. The decompiled wrapper does not branch on the verify result. |
| `FUN_08035730` (`0x08035730`) | Sum16 helper | Returns the `s16` sum of `byte_count / 2` consecutive `u16` values starting at the given pointer. Used with `0x20` for the header and `0x78` for slots. |
| `FUN_0802ae10` (`0x0802ae10`) | `memcpy` | Word-at-a-time copy when both pointers are 4-aligned, byte tail otherwise. |
| `FUN_0802abf4` (`0x0802abf4`) | Zeroing allocator | Allocates, then zeroes the block through `FUN_0802ad58`. This is why the format path writes zeroes outside the header. |
| `FUN_0802ac98` (`0x0802ac98`) | Free | Releases an allocation made by the allocator family. |
| `FUN_0802ab74` (`0x0802ab74`) | Allocator (non-zeroing variant) | Used by unrelated allocation sites; not used to build the save image. |

### Record-level functions

| Function | Role | Behaviour |
|---|---|---|
| `FUN_080357ac` (`0x080357ac`) | Header validator | Reads header blocks `(0, 4)` into the RAM header buffer via `FUN_08035804`, sums sixteen `u16` values, and returns `1` only if the sum is `0` **and** the first eight RAM bytes equal the eight-byte constant behind `iRam08035800` (the `LORGBA03` magic in RAM order). Otherwise returns `0`. |
| `FUN_08035754` (`0x08035754`) | Format / create blank save | Copies a 32-byte default header template (behind `_DAT_080357a8`) over the RAM header buffer, recomputes the checksum word at index `15` as `-sum`, allocates a zeroed 512-byte image with `FUN_0802abf4(0x200)`, copies only the 32-byte header into it, writes all `0x40` blocks with `FUN_08035838(0, 0x40, image)`, then frees the image. Net effect: valid header, all slots erased to zero. |
| `FUN_08035670` (`0x08035670`) | Header flush | Reads the on-EEPROM header checksum into a stack word, zeroes RAM header `+0x1E`, recomputes `-sum` over `0x20` bytes with `FUN_08035730`, stores it at `+0x1E`, and only if it differs from the EEPROM copy writes four blocks with `FUN_08035838(0, 4, ram_header)`. Returns whether a write was needed. |
| `FUN_080356b8` (`0x080356b8`) | Slot loader (one slot) | Looks up the slot's EEPROM start block in a `u16` table behind `_DAT_080356e8` indexed by `slot * 2`, sets a control bit (`\|= 0x2000`) on a register behind `_DAT_080356ec`, reads fifteen blocks with `FUN_08035804(start, 0xF, ram_dest)`, then clears that control bit. |
| `FUN_08035628` (`0x08035628`) | Slot validator | Computes `FUN_08035730(buf, 0x78)`. Returns the low byte of the `u16` at `buf + 0x66` only if the sum is `0` and `(u16)(word_at_0x66 - 0x1F) < 0x66` (i.e. the word is in `0x1F..0x84`). Otherwise returns `0`, which the loader treats as invalid/empty. |
| `FUN_080355c0` (`0x080355c0`) | Load all slots | For slot index `0..3`, destination is `slot_array_base + index * 0x78`, calls `FUN_080356b8(dest, index)` then `FUN_08035628(dest)`, and stops retrying that slot as soon as validation returns non-zero. As decompiled, the retry counter starts at `0`, so each slot gets one effective attempt; the loop shape suggests an intended retry that the compiler/decompiler reduced. |
| `FUN_08035658` (`0x08035658`) | Header field updater | Writes the current settings byte returned by `FUN_0803ea18` into RAM header `+0x10` and writes `1` into RAM header `+0x11`. This is the only traced mutation of header payload bytes before a flush. |
| `FUN_0803557c` (`0x0803557c`) | Save system boot init | Calls `FUN_08045bd0(4)`, `FUN_08045c38(2, &desc)`, then `FUN_080357ac()`. If validation returns `0`, calls `FUN_08035754()` to format. Then applies the header settings byte with `FUN_0803e9f8(header_byte_at_+0x10)` and loads all slots with `FUN_080355c0()`. |
| `FUN_08025f88` (`0x08025f88`) | Settings/header flush caller | See Chain B below. |

### Caller chains

**Chain A — boot validate, format if needed, load (CONFIRMED_STATIC).**
`[unknown indirect boot caller] -> FUN_0803557c -> { FUN_08045bd0(4), FUN_08045c38(2), FUN_080357ac -> FUN_08035804(0,4) -> FUN_08045dbc -> FUN_08045d3c, [if invalid] FUN_08035754 -> FUN_08035838(0,0x40) -> FUN_08045e6c + FUN_08045f48, FUN_0803e9f8(header+0x10), FUN_080355c0 -> FUN_080356b8 -> FUN_08035804(slot_start,0xF) and FUN_08035628 -> FUN_08035730 }`.
RAM mutation before flush: only in the format branch, where the whole RAM header is replaced by the default template and its checksum word is recomputed. In the valid branch no header bytes are changed at boot; the byte at RAM `+0x10` is read out and applied to the live settings global through `FUN_0803e9f8`, which also uses it as an index (`value * 4`) into a pointer table — consistent with a locale/language-style selector, but that meaning is a hypothesis.

**Chain B — header flush after a settings change (CONFIRMED_STATIC).**
`[unknown indirect caller] -> FUN_08025f88 -> FUN_0803e9f8(*(struct_at__DAT_08025fc0 + 8)), FUN_08035658, then if *(_DAT_08025fc4) == 0: FUN_0803dc34(0), FUN_08035670 -> FUN_08035838(0,4), FUN_0803dc34(saved_byte), FUN_0802b110(1); else FUN_0802b12c(...)`.
How the RAM struct is mutated before flushing: `FUN_08035658` first copies the live settings byte from `FUN_0803ea18` (`*_DAT_0803ea20`) into header RAM `+0x10` and sets header RAM `+0x11 = 1`. `FUN_08035670` then zeroes and recomputes the checksum at `+0x1E` and writes the four header blocks only when the new checksum differs from the one already on EEPROM. The surrounding `FUN_0803dc34(0)` / restore pair and the final `FUN_0803dca0(0x7A)` look like a display/blanking guard around the slow EEPROM write; their exact UI role was not pursued because it does not change save bytes. The trigger condition behind `*_DAT_08025fc4` is unresolved, so the gameplay event that calls `FUN_08025f88` is unknown.

**Chain C — checksum computation (CONFIRMED_STATIC).**
`FUN_08035730(buf, byte_count)` is called by `FUN_08035628` (slots, `0x78`), `FUN_08035670` (header flush, `0x20`), and inlined in equivalent open-coded loops inside `FUN_08035754` and `FUN_080357ac`. No other checksum algorithm (CRC, XOR, byte sum) exists in the traced save code.

**Missing chain — slot writer (UNKNOWN).**
Exhaustive text search of `ghidra/decompiled.c` finds only two `FUN_08035838` call sites: `(0, 0x40)` in format and `(0, 4)` in header flush. No call writes fifteen blocks at a slot start, and no function recomputes a slot checksum before writing. Either the slot writer dispatches through an unrecovered jump table / function pointer not present in this export, or populated slots are written by code outside the 255 traced functions. This report does not invent one.

## 4. Magic Signatures & Checksum / Integrity Algorithm

### Magic

- File offset `0x00`, 8 bytes: `33 30 41 42 47 52 4F 4C`, ASCII `30ABGROL`. Present identically in both samples.
- RAM form after reversing the first 8-byte block: `4C 4F 52 47 42 41 30 33`, ASCII `LORGBA03`.
- Code proof: `FUN_080357ac` reads the header, and only in the sum-valid branch compares eight bytes one at a time against the constant behind `iRam08035800`. Any mismatch returns `0` (invalid). The constant bytes themselves are behind an unresolved literal, so the code side proves an 8-byte magic comparison exists at RAM header offset `0`; identity with `LORGBA03` follows from the verified serialisation transform and the file bytes.

### Algorithm (exact)

```text
FUN_08035730(buf, byte_count):
    s = 0  (s16 accumulator, arithmetic modulo 2^16)
    for i in 0 .. (byte_count/2 - 1):
        s = (s + u16_le(buf + 2*i)) mod 2^16
    return s

Header store (FUN_08035754 and FUN_08035670):
    header_u16[15] = (- sum of header_u16[0..15] with word 15 treated through the
                      same accumulation; equivalently -sum of words 0..14 when
                      word 15 starts zeroed) mod 2^16
    -- stored at RAM offset 0x1E, little-endian in RAM.

Header validate (FUN_080357ac):  sum of all 16 words == 0  AND magic matches.
Slot validate   (FUN_08035628):  sum of all 60 words over 0x78 bytes == 0
                                 AND 0x1F <= u16 at slot+0x66 <= 0x84.
```

There is no CRC, no XOR fold, no complement beyond the arithmetic negation above, no seed, and no byte-sum variant in the save code. The on-file appearance differs only because of the Section 2 block-reversal transform: summing the file header as big-endian `u16` words also yields `0`, and the stored file word at `0x18` reads `0xF515` / `0xF415` big-endian, matching the RAM little-endian checksum at `+0x1E`.

Worked sample arithmetic (RAM image):

- `cap-00-future-0.sav`: words `4F4C 4752 4142 3330 0000 0000 FF07 00D4 0000 0000 0000 0000 0000 0000 0000 F515`, sum `0x0000`. Computed checksum `-sum(words 0..14) = 0xF515`, stored `0xF515`.
- `cap-01-retained-3.sav`: word 8 becomes `0x0100` (RAM byte `+0x11 = 1`), computed checksum `0xF415`, stored `0xF415`. The `+0x0100` increase is exactly cancelled by the `-0x0100` checksum change. This is the byte pair the packet lists as mutated ranges `0x16` and `0x18`.

### Python verification output (actually run in this workspace)

Script: reverse each 8-byte block to rebuild the RAM image, then check sums. Full output:

```text
cap-00-future-0.sav len 512 sha256 a06b013a5799ff78508e72c5ed460c912423c06c29cd338ab7680ee765cbca12
 file magic b'30ABGROL' RAM magic b'LORGBA03'
 RAM hdr words LE ['4F4C', '4752', '4142', '3330', '0000', '0000', 'FF07', '00D4', '0000', '0000', '0000', '0000', '0000', '0000', '0000', 'F515'] sum=0000
 file hdr words BE sum=0000 stored(file@0x18 BE)=F515 computed=F515 match=True
 RAM checksum stored@RAM0x1E=F515 computed(-sum others)=F515 match=True
 RAM fields: +0x0C..0x0F= 07ffd400  +0x10= 0  +0x11= 0
  slot0 file_off=0x020 RAM sum60=0000 allzero=True
  slot1 file_off=0x098 RAM sum60=0000 allzero=True
  slot2 file_off=0x110 RAM sum60=0000 allzero=True
  slot3 file_off=0x188 RAM sum60=0000 allzero=True
cap-01-retained-3.sav len 512 sha256 536600b1efabbcc526a220c43095c61bd3ce672725b0e0d202f1683a9e68fa86
 file magic b'30ABGROL' RAM magic b'LORGBA03'
 RAM hdr words LE ['4F4C', '4752', '4142', '3330', '0000', '0000', 'FF07', '00D4', '0100', '0000', '0000', '0000', '0000', '0000', '0000', 'F415'] sum=0000
 file hdr words BE sum=0000 stored(file@0x18 BE)=F415 computed=F415 match=True
 RAM checksum stored@RAM0x1E=F415 computed(-sum others)=F415 match=True
 RAM fields: +0x0C..0x0F= 07ffd400  +0x10= 0  +0x11= 1
  slot0 file_off=0x020 RAM sum60=0000 allzero=True
  slot1 file_off=0x098 RAM sum60=0000 allzero=True
  slot2 file_off=0x110 RAM sum60=0000 allzero=True
  slot3 file_off=0x188 RAM sum60=0000 allzero=True
  counterfactual file[0x16]=0x02 -> RAM hdr sum=0100 (invalid, expect format)
  repaired checksum RAM=F315 file bytes 0x18..0x19=f315 sum=0000
```

Reproduction command: `python3` with `byteswap` per block (`ram += data[o:o+8][::-1]`), `struct.unpack("<16H", ram[:32])`, compare `words[15]` with `(-sum(words[:15])) & 0xFFFF`. The slot sums are trivially zero on blank slots, so slot checksum correctness rests on code (`CONFIRMED_STATIC`), while the header checksum is `CONFIRMED_VERIFIED`.

Why the packet cold-reload probe behaved as reported: mutating file `0x16` flips RAM `+0x11` and breaks the sum, `FUN_080357ac` returns `0`, and `FUN_0803557c` calls `FUN_08035754`, which rewrites all 64 blocks with the default header and zeroed slots — a blank save, exactly matching `integrity_check_confirmed`, `save_rewritten_after_mutation`, and `reverted_to_blank_on_mutation`.

## 5. Complete Field Map Table

Offsets below are **file offsets** in the `.sav`. `RAM Mirror Addr` gives the save-struct offset (`header_base + n` or `slot_base + n`); the absolute `0x02...`/`0x03...` base is unrecoverable from this Ghidra export (all `_DAT_` literals unresolved) and is therefore listed as `null`-equivalent `struct+0xNN`. Every byte from `0x000` to `0x1FF` is covered without gaps.

| Offset (hex) | Size | Type / Endianness | RAM Mirror Addr | Writers / Callers | Readers | Observed Values in .sav | Confidence | How Mapped & Updated |
|---|---|---|---|---|---|---|---|---|
| `0x00-0x07` | 8 | ascii (file order `30ABGROL`; RAM order `LORGBA03`) | struct+0x00 (bytes reversed in block) | Default template copy in `FUN_08035754` (`0x08035754`) | `FUN_080357ac` (`0x080357ac`) byte-compare | `30ABGROL` in both files | CONFIRMED_VERIFIED | Validator compares 8 RAM bytes after header read; file bytes proven by both samples |
| `0x08` | 1 | u8 (RAM `+0x0F`, high byte of word 7) | struct+0x0F | Template in `FUN_08035754` | `FUN_080357ac` via checksum only | `0x00` in both | CONFIRMED_STATIC | Block-reversal transform; part of template word `0x00D4` |
| `0x09` | 1 | u8 (RAM `+0x0E`) | struct+0x0E | Template in `FUN_08035754` | Checksum only | `0xD4` in both | HYPOTHESIS | Constant template byte; no traced writer changes it; meaning unknown |
| `0x0A` | 1 | u8 (RAM `+0x0D`) | struct+0x0D | Template in `FUN_08035754` | Checksum only | `0xFF` in both | HYPOTHESIS | Constant template byte; together RAM `+0x0C..0x0F = 07 FF D4 00`; meaning unknown |
| `0x0B` | 1 | u8 (RAM `+0x0C`) | struct+0x0C | Template in `FUN_08035754` | Checksum only | `0x07` in both | HYPOTHESIS | Constant template byte; no traced updater |
| `0x0C-0x0F` | 4 | bytes (RAM `+0x08..+0x0B`, all zero) | struct+0x08 | Template / zeroed in `FUN_08035754` | Checksum only | `00 00 00 00` in both | UNKNOWN | Reserved/zero header word pair; no field writer traced |
| `0x10-0x15` | 6 | bytes (RAM `+0x12..+0x17` reversed; all zero here except mapping note) | struct+0x12 | None traced | Checksum only | `00 00 00 00 00 00` in both | UNKNOWN | Reserved header bytes between settings flag and checksum; no writer traced |
| `0x16` | 1 | u8 flag (RAM `+0x11`) | struct+0x11 | `FUN_08035658` (`0x08035658`) writes `1`, called by `FUN_08025f88` (`0x08025f88`) | `FUN_080357ac` via checksum; no direct payload reader traced | `0x00` in cap-00, `0x01` in cap-01 | CONFIRMED_VERIFIED | Only header payload byte that differs between samples; checksum compensates exactly. Set to `1` before every traced header flush; cap-00 (format template) still has `0` |
| `0x17` | 1 | u8 settings byte (RAM `+0x10`) | struct+0x10 | `FUN_08035658` copies `FUN_0803ea18()` (`0x0803ea18`) live byte in | `FUN_0803557c` passes it to `FUN_0803e9f8` (`0x0803e9f8`) at boot | `0x00` in both | CONFIRMED_STATIC | Boot applies it as a table index (`value*4`); locale/language-style selector is a hypothesis, value `0` in both samples |
| `0x18-0x19` | 2 | u16 checksum, big-endian on file; u16_le in RAM (`0xF515`/`0xF415`) | struct+0x1E | `FUN_08035754`, `FUN_08035670` (`0x08035670`) recompute `-sum` | `FUN_080357ac` (sum-zero), `FUN_08035670` (compare before write) | cap-00 `F5 15`, cap-01 `F4 15` | CONFIRMED_VERIFIED | Python match in Section 4; covers file `0x00-0x1F` (RAM header `0x20` bytes) |
| `0x1A-0x1F` | 6 | bytes (RAM `+0x18..+0x1D`, zero) | struct+0x18 | Template / zeroed | Checksum only | All `0x00` in both | UNKNOWN | Reserved header tail before checksum in RAM order |
| `0x20-0x97` | 120 | bytes, slot record (block-reversed per 8 bytes) | slot_array+0x00 (slot 0) | Slot writer not recovered (UNKNOWN); erased by `FUN_08035754` format | `FUN_080356b8` (`0x080356b8`) + `FUN_08035628` (`0x08035628`) via `FUN_080355c0` | All `0x00` in both | CONFIRMED_STATIC (geometry) / UNKNOWN (contents) | Fifteen EEPROM blocks; internal fields unobservable while blank. Validator word sits at RAM slot+0x66, i.e. file `0x20+0x60 = 0x80` (bytes `0x80-0x81`, block-reversed) |
| `0x98-0x10F` | 120 | bytes, slot record | slot_array+0x78 (slot 1) | Same as slot 0 | Same as slot 0 | All `0x00` in both | CONFIRMED_STATIC / UNKNOWN | Validator word at file `0x98+0x60 = 0xF8` |
| `0x110-0x187` | 120 | bytes, slot record | slot_array+0xF0 (slot 2) | Same as slot 0 | Same as slot 0 | All `0x00` in both | CONFIRMED_STATIC / UNKNOWN | Validator word at file `0x110+0x60 = 0x170` |
| `0x188-0x1FF` | 120 | bytes, slot record | slot_array+0x168 (slot 3) | Same as slot 0 | Same as slot 0 | All `0x00` in both | CONFIRMED_STATIC / UNKNOWN | Validator word at file `0x188+0x60 = 0x1E8` |

Slot-internal sub-map (applies at each slot base above, RAM offsets):

| Slot RAM Offset | Size | Type / Endianness | Meaning | Confidence |
|---|---|---|---|---|
| `+0x00-0x65` | 102 | bytes / u16_le words | Payload, never observed populated | UNKNOWN |
| `+0x66-0x67` | 2 | u16_le | Validator discriminant: must be in `0x1F..0x84`; low byte returned as validity/value by `FUN_08035628`. Could be a stage/level id; not proven | CONFIRMED_STATIC (check) / HYPOTHESIS (meaning) |
| `+0x68-0x77` | 16 | bytes / u16_le words | Payload tail including the checksum word. The checksum word index inside the slot was not isolated because the slot writer is missing and all samples are zero; by analogy with the header it is the last word (`+0x76`), but that is not proven | UNKNOWN |

## 6. Save Fuzzing & Counterfactual Verification Plan

No paired `.ss` save states exist in this workspace (`states/` is empty), so predictions are stated for reloading the mutated `.sav` with a cold boot in an emulator. `Repair` always means: rebuild the RAM image (reverse each 8-byte block), set the target RAM byte, recompute `header_u16[15] = (-sum of the other 15 words) & 0xFFFF` (or the 60-word slot equivalent), re-apply block reversal, and write the file back. In file terms for the header, the repaired checksum lands at bytes `0x18-0x19` (big-endian order of the RAM word).

| # | Mutation | Checksum Repair | Predicted Observable Effect |
|---|---|---|---|
| 1 | File `0x16`: `0x01 -> 0x02` in cap-01 (RAM header `+0x11 = 2`), no repair | None | Header sum becomes `0x0100` (verified in Section 4 script). Boot validation fails, game formats: save rewritten blank, header flag returns to `0`, slots zeroed, boot behaves as first-run. This reproduces the packet probe. |
| 2 | Same as #1, with repair (RAM checksum `0xF415 -> 0xF315`, file `0x18-0x19 = F3 15`) | Header checksum | Save must be accepted (sum returns to `0`). If the flag byte is only a dirty/valid marker, no visible change. Any UI difference versus cap-01 isolates the flag's meaning. |
| 3 | File `0x17`: `0x00 -> 0x01`, then `0x02`..`0x05` in separate runs (RAM `+0x10` settings byte), with repair each time | Header checksum | If the byte is a language/locale selector (hypothesis from `FUN_0803e9f8` table indexing), boot text language changes per value and out-of-range values risk a wrong table entry. No change at all would refute the locale hypothesis and point to an opaque settings id. |
| 4 | File `0x00`: `0x33 -> 0x32` (first magic byte), with header-checksum repair | Header checksum | Still rejected and formatted, because `FUN_080357ac` checks magic independently of the sum. Proves magic and checksum are separate gates. |
| 5 | File `0x0B`: `0x07 -> 0x08` (RAM `+0x0C` template byte), with repair | Header checksum | Accepted by integrity. Compare menus, defaults, and the settings byte behaviour against cap-00 to find what the `07 FF D4 00` template field controls. No visible change marks it as inert/version data. |
| 6 | Craft a non-blank slot 0: in the RAM image set slot `+0x66` word to `0x1F` (lowest valid), fill `+0x00-0x65` with a recognisable ramp, set the slot checksum word so the 60-word sum is `0`, write to file `0x20-0x97` with block reversal, header untouched | Slot checksum (60 words) | `FUN_08035628` must return `0x1F` instead of `0`, so the loader keeps slot 0 instead of treating it as empty. The continue/load UI should offer slot 0. Failure to appear means the slot checksum word position (assumed last word) or the block table hypothesis is wrong — that itself is the discriminating result. |
| 7 | Same crafted slot as #6 but set `+0x66` to `0x1E` and to `0x85` (just outside the valid window), with repair | Slot checksum | Both must be treated as empty/invalid despite a correct sum, proving the `0x1F..0x84` range gate independently of the checksum. |
| 8 | Corrupt one byte inside a crafted valid slot (e.g. file `0x30`) with no slot-checksum repair | None | That slot alone must be dropped as invalid on load while the header and other slots survive. There is no format-on-slot-failure path in the traced code, so the header must not be rewritten. |
| 9 | Zero the entire header (`0x00-0x1F = 0`) leaving crafted slots intact | None | Header sum still fails on magic, so boot formats the **whole** 512 bytes (`FUN_08035754` writes `0x40` blocks) and crafted slots are destroyed. Proves slots have no independent recovery path. |
| 10 | Swap the contents of slot 0 and slot 1 spans (`0x20-0x97` <-> `0x98-0x10F`) on a crafted two-slot save | None needed (each record stays internally valid) | If the EEPROM block-table hypothesis (sequential `4, 19, 34, 49`) is right, the two records swap menu positions. If positions do not swap, the table at `_DAT_080356e8` orders slots differently and the file spans must be remapped. |

Each test should record: whether the `.sav` was rewritten after boot (hash before/after), which header bytes changed, whether the title/continue UI offered each slot, and the settings/language state after boot. A mutation that is accepted but silently rewritten back indicates an additional flush-path normalisation in `FUN_08035670` (it writes only when the recomputed checksum differs, so accepted-but-rewritten implies a payload byte was normalised in RAM before the flush).

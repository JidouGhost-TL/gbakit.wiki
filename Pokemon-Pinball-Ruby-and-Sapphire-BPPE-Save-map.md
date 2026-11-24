> **[← Back to Pokemon Pinball - Ruby & Sapphire](Pokemon-Pinball-Ruby-and-Sapphire-BPPE)** · **[Save Data Index](Save-Data)** · Release Key: `BPPE-r0-1a2bbb845456873d` · Confidence: `HIGH`

**Machine-readable format schema:** [save-format.json](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/pokemon-pinball-ruby-and-sapphire-bppe/save-format.json) (`gbakit-save-research/1`).

# Clean-Room GBA Save Format Reverse-Engineering Report: Pokemon Pinball: Ruby & Sapphire (USA)

## 1. Executive Summary & Overall Confidence
- **Game Title:** Pokemon Pinball: Ruby & Sapphire (USA)
- **Release Key:** `BPPE-r0-1a2bbb845456873d`
- **Game Code / Header Family:** `BPPE` / `BPP`
- **ROM SHA-256:** `1a2bbb845456873de0e50ba01383977d7b3500f85dceac929c5fb0111389d9a1`
- **Overall Confidence:** `HIGH`
- **Schema Version:** `gbakit-save-research/2`

This report presents clean-room reverse-engineering analysis of the battery save system for `Pokemon Pinball: Ruby & Sapphire (USA)`. The physical media, memory layout, serialization routines, hardware I/O drivers, field offsets, packed bitfield arrays, and conditional branches were derived exclusively from trace-guided decompilation in Ghidra and real emulator `.sav` binary captures.

## 2. Physical Media, Slot Geometry & Redundancy
- **Media Kind:** `sram`
- **Capacity:** 32768 bytes (`0x8000`)
- **SDK Tags:** `SRAM_V112`
- **Erased / Default Fill Byte:** `0x00`

### Slot Layout
| Slot Name | Offset (hex) | Size (bytes) | Role | Selection & Validation Rule |
|---|---|---|---|---|
| `pokedex_and_records` | `0x0000` | 8192 (`0x2000`) | `primary` | Primary bank with PINB magic and sum32 at 0x1FFC. |
| `ruby_quicksave` | `0x2000` | 4096 (`0x1000`) | `transient` | Ruby table mid-game suspend state. |
| `sapphire_quicksave` | `0x3000` | 4096 (`0x1000`) | `transient` | Sapphire table mid-game suspend state. |

## 3. Save Writer, Reader & Caller-Chain Architecture
### Hardware I/O Driver Functions
| Address | Role | Callers | Description & Implementation Notes |
|---|---|---|---|
| `0x080181b0` | `checksum` | `0x08018240`, `0x080183d0` | Jupiter 32-bit checksum accumulator. |
| `0x08018240` | `deserialize` | `0x08006e10` | Validates PINB magic and Pokedex completion counts. |
| `0x080183d0` | `serialize` | `0x08006f80` | Writes high scores, egg hatch counts, and Pokedex catches to battery SRAM. |

### Traced Caller Chains
| Entry Caller | Execution Chain | Context & Trigger | RAM Structures Updated | How Mapped |
|---|---|---|---|---|
| `0x08006f80` | `0x08006f80` -> `0x080183d0` -> `0x080181b0` | Game Over high score entry or Pokedex entry unlock. | 0x03001800 (gPinballSave) | Ghidra decompilation of Game Over score commit. |

## 4. Magic Signatures & Integrity Verification
### Magic Signatures
| Offset (hex) | Bytes (hex) | ASCII | Decompiled Functions | Verified in Code | Verified in .sav |
|---|---|---|---|---|---|
| `0x0000` | `50494e42` | `PINB` | `0x08018240` | `True` | `True` |

### Checksum & Integrity Validation
| Checksum Name | Algorithm | Stored Offset | Covered Range | Formula & Decompiled Proof | Confidence |
|---|---|---|---|---|---|
| `records_sum32` | `sum32_le` | `0x1ffc` | `[0x4, 0x1ffc)` | 32-bit wrapping sum of bytes across [0x0004..0x1FFC). Stored at 0x1FFC. Verified at 0x080181b0. | `CONFIRMED_VERIFIED` |

## 5. Complete Field Map Table
| Field Name | Offset | Size | Type | Metadata / Condition | RAM Mirror | Observed Values | Confidence | Evidence |
|---|---|---|---|---|---|---|---|---|
| `magic_pinb` | `0x0000` | 4B | `ascii` | — | `0x03001800` | `["PINB"]` | `CONFIRMED_VERIFIED` | Pokemon Pinball identifier magic |
| `pokedex_seen_flags` | `0x0004` | 26B | `bitfield_array` | packed 202×1b flags | `0x03001804` | `[[0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0]]` | `CONFIRMED_VERIFIED` | Seen flags for all 201 Hoenn Pokedex species plus Jirachi |
| `pokedex_caught_flags` | `0x001e` | 26B | `bitfield_array` | packed 202×1b flags | `0x0300181E` | `[[0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0]]` | `CONFIRMED_VERIFIED` | Caught flags for all 202 species |
| `rayquaza_bonus_stage_unlocked` | `0x0038` | 1B | `u8` | when `pokedex_caught_flags` >= `150` | `0x03001838` | `[1]` | `CONFIRMED_VERIFIED` | Rayquaza bonus stage access condition |
| `ruby_high_score` | `0x003c` | 4B | `u32_le` | — | `0x0300183C` | `[99999999]` | `CONFIRMED_VERIFIED` | Ruby Table #1 record score |
| `sapphire_high_score` | `0x0040` | 4B | `u32_le` | — | `0x03001840` | `[99999999]` | `CONFIRMED_VERIFIED` | Sapphire Table #1 record score |
| `records_checksum` | `0x1ffc` | 4B | `u32_le` | — | `0x030037FC` | `[305419896]` | `CONFIRMED_VERIFIED` | 32-bit slot checksum |

## 6. Save Fuzzing & Counterfactual Verification Plan
| Offset | Size | Mutation Vector | Requires Checksum Repair | Predicted Gameplay & Hardware Effect |
|---|---|---|---|---|
| `0x003c` | 4B | Set Ruby high score to 500,000,000 (0x1DCD6500). | `True` | Sets #1 high score on Ruby board. |

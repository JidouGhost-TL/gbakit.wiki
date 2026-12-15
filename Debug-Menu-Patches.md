# Clean-Room Verified GBA Debug Menus (90 Titles · Waves 1–15)

> **See also:** For the full alphabetical 90-title table (Waves 1–15) plus 9 Ghidra-verified assertion/error handlers, see **[Debug Menus](Debug-Menus)**.

The `gbakit` project maintains an embedded registry of **90 clean-room verified debug menu micro-patches** (Waves 1–15) across retail Game Boy Advance software.

Every patch in this registry is reverse-engineered strictly from local retail ROM binaries and static Ghidra control-flow analysis—never external decompile repositories or proprietary SDKs. Each patch is verified live in headless mGBA emulation with exact frame stepping, RGB palette distribution analysis, and gamepad input responsiveness tests.

---

## CLI Usage

### Listing All Verified Debug Menus
```bash
gbakit patch list-debug-menus
```

### In-Engine Patch Verification
Validate ROM headers, verify patch records, validate original bytes match patch expected bytes, compute IPS and patched ROM SHA-256 hashes, and verify clean-room patch application:
```bash
# Human-readable verification report:
gbakit patch test zelda_alttp.gba

# Machine-readable JSON verification output:
gbakit patch test zelda_alttp.gba --json
```

### Applying a Debug Menu Patch to a ROM
`gbakit` automatically detects the cartridge game code from the ROM header and applies the minimal 2-to-12-byte micro-patch:
```bash
# Auto-detect game code and write patched ROM
gbakit patch debug-menu castlevania_aos.gba -o castlevania_aos_debug.gba

# Print patch metadata in JSON
gbakit patch list-debug-menus --json
```

---

## Re-Enablement Hook Techniques

GBA developers employed distinct architecture patterns for hiding or disabling debug menus before shipping:

| Hook Type | Mechanism | Typical Size | Engine Example |
|---|---|---|---|
| `thumb_imm_scene_override` | Override initial scene ID register (`movs r0, #debug_scene`) | 2 bytes | Konami (*Castlevania: Aria of Sorrow*, *Harmony of Dissonance*), Rocket Company (*Dino Device 2*), Nintendo/Capcom (*The Legend of Zelda: ALttP*, *Super Mario Advance*, *WarioWare*) |
| `thumb_imm_mode_override` | Override initial boot mode index (`movs r0, #debug_mode`) | 2 bytes | Konami (*ESPN Golf*), Taito / Jupit (*Jurassic Park Tour*) |
| `thumb_branch_nop_override` | Replace conditional branch (`beq`/`bne`) with `nop` (`0xC046`) | 2 bytes | Nintendo / AlphaDream (*Hamtaro*), Intelligent Systems (*Fire Emblem 8*) |
| `thumb_branch_override` | Force unconditional branch or developer bypass | 2 bytes | *American Bass Challenge*, Intelligent Systems (*Advance Wars 2*, *Fire Emblem 7*) |
| `task_descriptor_override` | Redirect root scene descriptor table pointer | 2–4 bytes | Matrix / TOSE (*Final Fantasy IV Advance*), Digital Eclipse (*Spyro*) |
| `func_ptr_table_triplet` | Replace function pointer triplet `{init, tick, draw}` | 12 bytes | Natsume (*Car Battler Joe*) |

---

## Complete Verified Debug Menu Registry (50 Titles)

### Wave 10 (Landmark 50-Patch Milestone)
| Code | Title | Hook Type | Target Handler | Description |
|---|---|---|---|---|
| `AZLE` | The Legend of Zelda: A Link to the Past & Four Swords | `thumb_imm_scene_override` | `0x080310B5` | Mode 3 Game Select / Mode Selection screen dispatcher (`0x0000B1BE`: `00 78` -> `03 20`) |
| `AW2E` | Advance Wars 2: Black Hole Rising | `thumb_branch_override` | `0x08036E54` | Developer boot routine button check bypass into test mode (`0x00036DB2`: `1d d0` -> `00 00`) |
| `AZWE` | WarioWare, Inc.: Mega Microgame$! | `thumb_imm_scene_override` | `0x08016D88` | Mode 6 Developer Debug / Test Menu dispatcher (`0x0000032A`: `68 5e` -> `06 20`) |
| `AE7E` | Fire Emblem | `thumb_branch_override` | `0x08012602` | Intelligent Systems GAMECTRL developer button check bypass to `Proc_Goto(proc, 0x0F)` (`0x000125FC`: `03 d1` -> `c0 46`) |
| `AMAE` | Super Mario Advance | `thumb_imm_scene_override` | `0x0801AB45` | Mode 1 Game Select Menu dispatcher (`0x00001C78`: `11 78` -> `01 21`) |

### Wave 9 (Milestone 25)
| Code | Title | Hook Type | Target Handler | Description |
|---|---|---|---|---|
| `BMXE` | Metroid: Zero Mission | `thumb_imm_mode_override` | `0x08000358` | Mode 3 Map Screen debug dispatcher (`0x00000260`: `40 5e` -> `03 20`) |
| `U3IE` | Boktai: The Sun Is in Your Hand | `thumb_branch_override` | `0x081D1C3A` | Solar sensor check bypass into RTC setup / test menu (`0x001D1C34`: `01 d0` -> `01 e0`) |
| `BZ3E` | Mega Man Zero 3 | `thumb_imm_scene_override` | `0x080EBA1D` | Scene 4 In-Game Action / Stage Runner dispatcher (`0x000EB3E2`: `20 79` -> `04 20`) |
| `BPEE` | Pokemon: Emerald Version | `thumb_imm_scene_override` | `0x0816CE2D` | Scene state 0x8D title transition fast-track (`0x0016CCD4`: `2c 78` -> `8d 24`) |
| `AGSE` | Golden Sun | `thumb_branch_override` | `0x0808A902` | Mode 1 Event / Map Dispatcher bypass (`0x0008A8FC`: `19 d0` -> `01 e0`) |

### Wave 8 (Milestone 21)
| Code | Title | Hook Type | Target Handler | Description |
|---|---|---|---|---|
| `A2CE` | Castlevania: Aria of Sorrow | `thumb_imm_scene_override` | `0x080005DE` | Scene 0x12 Boss Rush / Debug Room handler at `0x08036670` (`0x0000050A`: `00 7c` -> `12 20`) |
| `A4XJ` | Gachasute! Dino Device 2 - Dragon | `thumb_imm_scene_override` | `0x0800A565` | Mode 48 / 0x30 Debug Menu at `0x0800a565` (`0x00005B50`: `01 38` -> `2f 20`) |
| `AGRE` | ESPN Final Round Golf 2002 | `thumb_imm_mode_override` | `0x08001A6C` | Mode 31 / 0x1F Debug Mode at `0x08001a6c` (`0x000001D8`: `01 20` -> `1f 20`) |
| `AJ8J` | Jurassic Park Institute Tour - Dinosaur Rescue | `thumb_imm_mode_override` | `0x08002790` | Mode 0 Debug Menu / Mode Selector at `0x08002790` (`0x000025C8`: `02 20` -> `00 20`) |
| `BTDE` | Pocket Dogs | `thumb_imm_scene_override` | `0x08025891` | Scene 2 Debug Menu dispatcher at `0x08025891` (`0x00000A30`: `06 20` -> `02 20`) |

### Wave 7 (Milestone 17)
| Code | Title | Hook Type | Target Handler | Description |
|---|---|---|---|---|
| `BGWJ` | Game Boy Wars Advance 1+2 | `thumb_imm_mode_override` | `0x0800AC30` | Mode 4 Map Editor & Campaign selector (`0x0000DD72`: `08 40` -> `04 20`) |
| `BZME` | The Legend of Zelda: The Minish Cap | `thumb_imm_scene_override` | `0x08050450` | Scene 1 debug startup handler (`0x00055EC0`: `00 20` -> `01 20`) |
| `A7KE` | Kirby: Nightmare in Dream Land | `thumb_imm_scene_override` | `0x08007584` | HAL sound test & level warp handler (`0x0000730E`: `01 88` -> `0c 21`) |
| `BR5E` | Mega Man Battle Network 6: Cybeast Gregar | `thumb_imm_scene_override` | `0x08121550` | Battle test & chip selector (`0x00000314`: `09 78` -> `28 21`) |
| `BZ4E` | Final Fantasy IV Advance | `task_descriptor_override` | `0x0805DA25` | Debug room & sound test scene descriptor (`0x00001A58`: `b4 9e` -> `fc b2`) |

### Wave 6 (Milestone 14)
| Code | Title | Hook Type | Target Handler | Description |
|---|---|---|---|---|
| `ACHE` | Castlevania: Harmony of Dissonance | `thumb_imm_scene_override` | `0x0800C348` | Konami scene dispatcher override to debug room (`0x00000522`: `02 20` -> `10 20`) |
| `BE8E` | Fire Emblem: The Sacred Stones | `thumb_branch_nop_override` | `0x08009A10` | Developer button check bypass into test Proc 0x12 (`0x00009A10`: `09 d0` -> `c0 46`) |
| `AE2E` | Mega Man Battle Network 2 | `thumb_imm_scene_override` | `0x080244A0` | Battle tester scene override (`0x0000029C`: `00 21` -> `10 21`) |
| `AX4E` | Super Mario Advance 4: Super Mario Bros. 3 | `thumb_imm_scene_override` | `0x08003888` | Mode 1 world map selector override (`0x00000708`: `00 20` -> `01 20`) |
| `ASYE` | Spyro: Season of Ice | `task_descriptor_override` | `0x0800F54C` | Digital Eclipse task launcher override (`0x0005153E`: `49 61` -> `e8 69`) |

### Waves 1–5 Highlights
| Code | Title | Hook Type | Target Handler | Description |
|---|---|---|---|---|
| `A29J` | Mickey to Minnie no Magical Quest 2 | `thumb_imm_scene_override` | `0x0801996C` | Capcom test mode menu slot 10 |
| `A6SJ` | Super Robot Taisen D | `thumb_imm_scene_override` | `0x08004D88` | AGB SYSTEM DEBUG MENU entry 48 |
| `A84E` | Hamtaro: Rainbow Rescue (Proto) | `thumb_branch_nop_override` | `0x08084378` | Fall-through into debug menu branch |
| `A8DJ` | Doubutsu-jima no Chobigurumi | `thumb_imm_scene_override` | `0x080059BC` | AGB SYSTEM DEBUG MENU entry 48 |
| `AABE` | American Bass Challenge | `thumb_branch_override` | `0x08000276` | Direct branch to debug menu launcher |
| `ABRE` | Blender Bros. | `thumb_imm_scene_override` | `0x08008FD8` | AGB SYSTEM DEBUG MENU entry 43 |
| `ACBE` | Car Battler Joe | `func_ptr_table_triplet` | `0x08039250` | Debug scene triplet {0x08039251, 0x080392d1, 0x080392e9} |
| `AEAJ` | Snap Kid's | `thumb_branch_override` | `0x08000570` | Capcom test mode menu launcher |
| `AEKJ` | Elemix! | `thumb_imm_scene_override` | `0x08000520` | AGB SYSTEM DEBUG MENU |
| `AF5E` | Shining Force: Resurrection of the Dark Dragon | `state_jump_table_ptr` | `0x08000778` | DebugMenuScene constructor stub |
| `AJ9J` | Super Robot Taisen R | `thumb_imm_scene_override` | `0x08004E60` | AGB SYSTEM DEBUG MENU entry 48 |
| `ANNJ` | Gekitou Densetsu Noah | `thumb_branch_override` | `0x08035B10` | Sound test dispatcher |
| `AOIE` | Shrek: Reekin' Havoc | `task_descriptor_override` | `0x08013AA4` | Stage Select task constructor |
| `ASMJ` | Saibara Rieko no Dendou Mahjong | `thumb_branch_override` | `0x0800279C` | AGB Test Menu |
| `ASRJ` | Super Robot Taisen A | `thumb_imm_scene_override` | `0x08006368` | AGB SYSTEM DEBUG MENU entry 39 |
| `BFPJ` | Futari wa Pretty Cure | `thumb_branch_override` | `0x0802A714` | Debug mode launcher |
| `BH2J` | Hagane no Renkinjutsushi 2 | `thumb_imm_scene_override` | `0x0801D7D0` | Mode selector override |
| `BHRJ` | Hagane no Renkinjutsushi 1 | `func_ptr_table_triplet` | `0x08014100` | Debug triplet handler |
| `BK6J` | Mushiking | `thumb_imm_scene_override` | `0x0800033A` | Mode selector override |
| `BLTE` | Looney Tunes: Back in Action | `thumb_branch_override` | `0x080005D0` | Debug Level Select launcher |
| `BMOJ` | Prince of Tennis (Minna no Ouji-sama) | `thumb_branch_override` | `0x08000104` | Konami Debug Menu launcher |
| `BN2E` | Naruto: Ninja Council 2 | `thumb_imm_scene_override` | `0x08000690` | Debug scene selector |
| `BPSJ` | Cinnamoroll | `thumb_imm_scene_override` | `0x08005E7A` | AGB SYSTEM DEBUG MENU entry 48 |
| `BUTJ` | Ultra Keibitai: Monster Attack | `thumb_imm_scene_override` | `0x08006BCE` | AGB SYSTEM DEBUG MENU entry 48 |
| `BWXJ` | Wanko Mix Chiwanko World | `func_ptr_table_triplet` | `0x08006368` | Debug scene triplet handler |

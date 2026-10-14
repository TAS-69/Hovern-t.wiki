# Compatibility verification

**Verified on 14 October 2026: Minecraft 1.20.1, Fabric Loader 0.19.5, and legacy NeoForge 47.1.106.**

14 enchantment mods passed in 18 of 18 mod/loader profiles, covering **245 distinct enchantment identifiers**, **790 book offers**, and **5,584 assertions**. Identifiers shared by Fabric and NeoForge count once in the distinct total.

## Selection

I prioritized enchantment-focused projects from Modrinth's `enchant` search, ordered by downloads, with available 1.20.1 releases. The leading eligible selection covers Vein Mining, Enchanted Arsenal, Allurement, Majrusz's Enchantments, Enchanted Shulkers, Enchancement, Bullet Proof Enchant, Zenith Renewed, Enchantments Plus, and Soulbound. Apotheosis, Ensorcellation, Fabric Enchantments, and Extra Enchantments and Curses extend that coverage.

This is a popularity-informed selection, not a universal ranking across hosting sites. Download counts differ by platform and change over time. The [locked manifest](https://github.com/TAS-69/Hovern-t/blob/main/tests/compatibility/lock.json) preserves the selected versions, download sources, dependency files, and hashes.

Description helpers, table/transfer utilities, cosmetic book mods, and general content mods were excluded from the core selection. MC Dungeons Enchanting was checked and excluded after confirming that it registers no enchantments; its [project description](https://modrinth.com/mod/mc-dungeons-enchanting) explains that it changes how existing enchantments are obtained.

Supplementary project sources: [Apotheosis](https://www.curseforge.com/minecraft/mc-mods/apotheosis), [Ensorcellation](https://www.curseforge.com/minecraft/mc-mods/ensorcellation), and [Fabric Enchantments 1.0.0](https://www.curseforge.com/minecraft/mc-mods/fabric-enchantments/files/4765940).

## Results

| Mod | Loader | Version | Registered enchantments | Book offers | Assertions | Result |
| --- | --- | --- | ---: | ---: | ---: | --- |
| [Enchancement](https://modrinth.com/mod/enchancement) | fabric | 1.20-26 | 30 | 81 | 570 | PASS |
| [EnchantedShulkers](https://modrinth.com/mod/enchantedshulkers) | fabric | 1.2.4+1.20.1 | 5 | 12 | 87 | PASS |
| [Enchantments-Plus](https://modrinth.com/mod/enchantments-plus) | fabric | 1.2.2+1.20.1 | 19 | 53 | 374 | PASS |
| [Extra Enchantments and Curses](https://modrinth.com/mod/extra-enchantments-and-curses) | fabric | 1.8.1 | 34 | 84 | 591 | PASS |
| [Fabric Enchantments](https://www.curseforge.com/minecraft/mc-mods/fabric-enchantments) | fabric | 1.0.0 | 25 | 59 | 416 | PASS |
| [Majrusz's Enchantments](https://modrinth.com/mod/majruszs-enchantments) | fabric | 1.10.8 | 24 | 61 | 430 | PASS |
| [Soulbound Enchantment](https://modrinth.com/mod/soulbound-enchantment) | fabric | 1.0.0+1.20.1 | 1 | 3 | 24 | PASS |
| [Vein Mining](https://modrinth.com/mod/vein-mining) | fabric | 1.5.0+1.20.1 | 1 | 3 | 24 | PASS |
| [Zenith Renewed](https://modrinth.com/mod/zenith-renewed) | fabric | 2.0.2 | 25 | 66 | 465 | PASS |
| [Allurement](https://modrinth.com/mod/allurement) | neoforge | 4.0.0 | 10 | 26 | 185 | PASS |
| [Apotheosis](https://modrinth.com/mod/apotheosis) | neoforge | 7.4.8 | 25 | 66 | 465 | PASS |
| [[TACZ]Enchanted Arsenal](https://modrinth.com/mod/enchanted-arsenal) | neoforge | 1.0.1 | 10 | 25 | 178 | PASS |
| [Ensorcellation](https://modrinth.com/mod/ensorcellation) | neoforge | 5.0.2 | 31 | 85 | 598 | PASS |
| [Extra Enchantments and Curses](https://modrinth.com/mod/extra-enchantments-and-curses) | neoforge | 1.7.2 | 34 | 84 | 591 | PASS |
| [Majrusz's Enchantments](https://modrinth.com/mod/majruszs-enchantments) | neoforge | 1.10.8 | 24 | 61 | 430 | PASS |
| [Soulbound Enchantment](https://modrinth.com/mod/soulbound-enchantment) | neoforge | 1.0.0 | 1 | 3 | 24 | PASS |
| [TACZ Bullet Proof Enchant Add-on](https://modrinth.com/mod/tacz-bullet-proof-enchant-add-on) | neoforge | 2.0-1.20.1 | 5 | 15 | 108 | PASS |
| [Vein Mining](https://modrinth.com/mod/vein-mining) | neoforge | 1.5.0+1.20.1 | 1 | 3 | 24 | PASS |

## What was verified

Each profile launches a real Minecraft client with the released third-party mod JARs and required dependencies. The fixture enumerates the profile's registered modded enchantments and places books containing them in controlled offers on the actual vanilla merchant screen.

- Every registered modded enchantment, including any supplied by required dependencies: level 1, its maximum level, and an above-maximum level, where distinct.
- Names and levels from the actual registered enchantment, including curse and custom colors.
- Book data saved to NBT and loaded again before display.
- Multiple enchantments on one book.
- Every offer reaching the sidebar drawing code while the trade list scrolls.
- Collapse and expansion through real button clicks.
- Client screenshots of the first and last pages and both toggle states.

Some mods normalize requested levels. Enchancement's default single-level mode is one example. The evidence records both the requested and stored levels, and the expected label follows the book's actual stored value.

The development loader remaps published mod binaries for the client environment. Nested Fabric libraries are made available individually; fallback modules that alias an already-present library are omitted. Original JARs are also staged in the fixture's `libs` directory for libraries that discover their classes by scanning files. Third-party mod behavior is not patched for these checks.

## Other verification

The 1.20.1 vanilla fixture passed on both loaders, including scrolling, toggle hitboxes, the centered connected frame, and the automatic and dedicated resource-pack texture paths. The shared data suite has 19 checks for enchantment reading, missing registry data, multiple enchantments, live item changes, text motion, and layout.

The 1.2.0 version checks cover 23 Minecraft versions on both loaders, including 26.3. See [Minecraft version verification](Version-Compatibility) for their separate client and resource-pack results. The 14 third-party enchantment mods listed here were tested on **1.20.1**; these results do not imply that their releases for other Minecraft versions were tested.

Installable JARs are checked separately for metadata, the supplied icon, resource-loading dependencies, runtime mappings, and absence of test fixtures.

## Scope

These checks verify real mod registration and real client rendering using controlled merchant offers. They do not test naturally generated villager trade pools, enchantment effects in gameplay, multiplayer transactions, every combination of mods, or screens that replace the vanilla merchant screen.

Registered enchantments using Minecraft's ordinary book data are read automatically. Items using a private enchantment system outside that data format need a dedicated integration. Translation availability comes from the enchantment mod.

A startup failure or timeout does not count as a pass. A successful launcher exit without the fixture's explicit pass result does not count either.

## Reproduce

See [Development](Development) for the locked-profile commands. The [machine-readable evidence](https://github.com/TAS-69/Hovern-t/blob/main/tests/compatibility/evidence.json) contains every tested identifier, enchantment class, requested/stored level, display name, book data, and assertion totals.

## Screenshots

First and last pages from each successful profile are available below. The complete local run also saves collapsed and reexpanded states.

### Enchancement (fabric)

![Enchancement first-page.png](https://raw.githubusercontent.com/wiki/TAS-69/Hovern-t/images/fabric-enchancement-first-page.png)

![Enchancement last-page.png](https://raw.githubusercontent.com/wiki/TAS-69/Hovern-t/images/fabric-enchancement-last-page.png)

### EnchantedShulkers (fabric)

![EnchantedShulkers first-page.png](https://raw.githubusercontent.com/wiki/TAS-69/Hovern-t/images/fabric-enchantedshulkers-first-page.png)

![EnchantedShulkers last-page.png](https://raw.githubusercontent.com/wiki/TAS-69/Hovern-t/images/fabric-enchantedshulkers-last-page.png)

### Enchantments-Plus (fabric)

![Enchantments-Plus first-page.png](https://raw.githubusercontent.com/wiki/TAS-69/Hovern-t/images/fabric-enchantments-plus-first-page.png)

![Enchantments-Plus last-page.png](https://raw.githubusercontent.com/wiki/TAS-69/Hovern-t/images/fabric-enchantments-plus-last-page.png)

### Extra Enchantments and Curses (fabric)

![Extra Enchantments and Curses first-page.png](https://raw.githubusercontent.com/wiki/TAS-69/Hovern-t/images/fabric-extra-enchantments-and-curses-first-page.png)

![Extra Enchantments and Curses last-page.png](https://raw.githubusercontent.com/wiki/TAS-69/Hovern-t/images/fabric-extra-enchantments-and-curses-last-page.png)

### Fabric Enchantments (fabric)

![Fabric Enchantments first-page.png](https://raw.githubusercontent.com/wiki/TAS-69/Hovern-t/images/fabric-fabric-enchantments-first-page.png)

![Fabric Enchantments last-page.png](https://raw.githubusercontent.com/wiki/TAS-69/Hovern-t/images/fabric-fabric-enchantments-last-page.png)

### Majrusz's Enchantments (fabric)

![Majrusz's Enchantments first-page.png](https://raw.githubusercontent.com/wiki/TAS-69/Hovern-t/images/fabric-majruszs-enchantments-first-page.png)

![Majrusz's Enchantments last-page.png](https://raw.githubusercontent.com/wiki/TAS-69/Hovern-t/images/fabric-majruszs-enchantments-last-page.png)

### Soulbound Enchantment (fabric)

![Soulbound Enchantment first-page.png](https://raw.githubusercontent.com/wiki/TAS-69/Hovern-t/images/fabric-soulbound-enchantment-first-page.png)

### Vein Mining (fabric)

![Vein Mining first-page.png](https://raw.githubusercontent.com/wiki/TAS-69/Hovern-t/images/fabric-vein-mining-first-page.png)

### Zenith Renewed (fabric)

![Zenith Renewed first-page.png](https://raw.githubusercontent.com/wiki/TAS-69/Hovern-t/images/fabric-zenith-renewed-first-page.png)

![Zenith Renewed last-page.png](https://raw.githubusercontent.com/wiki/TAS-69/Hovern-t/images/fabric-zenith-renewed-last-page.png)

### Allurement (neoforge)

![Allurement first-page.png](https://raw.githubusercontent.com/wiki/TAS-69/Hovern-t/images/neoforge-allurement-first-page.png)

![Allurement last-page.png](https://raw.githubusercontent.com/wiki/TAS-69/Hovern-t/images/neoforge-allurement-last-page.png)

### Apotheosis (neoforge)

![Apotheosis first-page.png](https://raw.githubusercontent.com/wiki/TAS-69/Hovern-t/images/neoforge-apotheosis-first-page.png)

![Apotheosis last-page.png](https://raw.githubusercontent.com/wiki/TAS-69/Hovern-t/images/neoforge-apotheosis-last-page.png)

### [TACZ]Enchanted Arsenal (neoforge)

![[TACZ]Enchanted Arsenal first-page.png](https://raw.githubusercontent.com/wiki/TAS-69/Hovern-t/images/neoforge-enchanted-arsenal-first-page.png)

![[TACZ]Enchanted Arsenal last-page.png](https://raw.githubusercontent.com/wiki/TAS-69/Hovern-t/images/neoforge-enchanted-arsenal-last-page.png)

### Ensorcellation (neoforge)

![Ensorcellation first-page.png](https://raw.githubusercontent.com/wiki/TAS-69/Hovern-t/images/neoforge-ensorcellation-first-page.png)

![Ensorcellation last-page.png](https://raw.githubusercontent.com/wiki/TAS-69/Hovern-t/images/neoforge-ensorcellation-last-page.png)

### Extra Enchantments and Curses (neoforge)

![Extra Enchantments and Curses first-page.png](https://raw.githubusercontent.com/wiki/TAS-69/Hovern-t/images/neoforge-extra-enchantments-and-curses-first-page.png)

![Extra Enchantments and Curses last-page.png](https://raw.githubusercontent.com/wiki/TAS-69/Hovern-t/images/neoforge-extra-enchantments-and-curses-last-page.png)

### Majrusz's Enchantments (neoforge)

![Majrusz's Enchantments first-page.png](https://raw.githubusercontent.com/wiki/TAS-69/Hovern-t/images/neoforge-majruszs-enchantments-first-page.png)

![Majrusz's Enchantments last-page.png](https://raw.githubusercontent.com/wiki/TAS-69/Hovern-t/images/neoforge-majruszs-enchantments-last-page.png)

### Soulbound Enchantment (neoforge)

![Soulbound Enchantment first-page.png](https://raw.githubusercontent.com/wiki/TAS-69/Hovern-t/images/neoforge-soulbound-enchantment-first-page.png)

### TACZ Bullet Proof Enchant Add-on (neoforge)

![TACZ Bullet Proof Enchant Add-on first-page.png](https://raw.githubusercontent.com/wiki/TAS-69/Hovern-t/images/neoforge-tacz-bullet-proof-enchant-add-on-first-page.png)

![TACZ Bullet Proof Enchant Add-on last-page.png](https://raw.githubusercontent.com/wiki/TAS-69/Hovern-t/images/neoforge-tacz-bullet-proof-enchant-add-on-last-page.png)

### Vein Mining (neoforge)

![Vein Mining first-page.png](https://raw.githubusercontent.com/wiki/TAS-69/Hovern-t/images/neoforge-vein-mining-first-page.png)

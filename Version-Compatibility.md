# Minecraft version verification

**Verified on 2026-10-14 for Hovern't 1.2.0: 46/46 builds and real development-client profiles passed, with 3,171 client assertions.**

The 1.2.0 release covers all 23 stable Minecraft versions from 1.20.1 through 26.3. Each loader and game version has its own JAR. I keep 1.20.1 as the primary target.

The [machine-readable evidence](https://github.com/TAS-69/Hovern-t/blob/main/tests/versions/evidence.json) records package hashes, screenshot hashes, the controlled offers, exact loaders, and assertion counts.

The release source also passed all 46 build and package-verification jobs in the [GitHub build matrix](https://github.com/TAS-69/Hovern-t/actions/runs/38556315554).

| Minecraft | Java | Fabric Loader | NeoForge | Client checks |
| --- | ---: | --- | --- | --- |
| 1.20.1 | 17 | 0.19.5 | 1.20.1-47.1.106 | PASS on both loaders |
| 1.20.2 | 17 | 0.19.5 | 20.2.93 | PASS on both loaders |
| 1.20.3 | 17 | 0.19.5 | 20.3.8-beta | PASS on both loaders |
| 1.20.4 | 17 | 0.19.5 | 20.4.251 | PASS on both loaders |
| 1.20.5 | 21 | 0.19.5 | 20.5.21-beta | PASS on both loaders |
| 1.20.6 | 21 | 0.19.5 | 20.6.141 | PASS on both loaders |
| 1.21 | 21 | 0.19.5 | 21.0.167 | PASS on both loaders |
| 1.21.1 | 21 | 0.19.5 | 21.1.259 | PASS on both loaders |
| 1.21.2 | 21 | 0.19.5 | 21.2.1-beta | PASS on both loaders |
| 1.21.3 | 21 | 0.19.5 | 21.3.97 | PASS on both loaders |
| 1.21.4 | 21 | 0.19.5 | 21.4.158 | PASS on both loaders |
| 1.21.5 | 21 | 0.19.5 | 21.5.98 | PASS on both loaders |
| 1.21.6 | 21 | 0.19.5 | 21.6.20-beta | PASS on both loaders |
| 1.21.7 | 21 | 0.19.5 | 21.7.25-beta | PASS on both loaders |
| 1.21.8 | 21 | 0.19.5 | 21.8.54 | PASS on both loaders |
| 1.21.9 | 21 | 0.19.5 | 21.9.16-beta | PASS on both loaders |
| 1.21.10 | 21 | 0.19.5 | 21.10.64 | PASS on both loaders |
| 1.21.11 | 21 | 0.19.5 | 21.11.45 | PASS on both loaders |
| 26.1 | 25 | 0.19.5 | 26.1.0.19-beta | PASS on both loaders |
| 26.1.1 | 25 | 0.19.5 | 26.1.1.15-beta | PASS on both loaders |
| 26.1.2 | 25 | 0.19.5 | 26.1.2.116 | PASS on both loaders |
| 26.2 | 25 | 0.19.5 | 26.2.0.90 | PASS on both loaders |
| 26.3 | 25 | 0.19.5 | 26.3.0.76 | PASS on both loaders |

Some Minecraft versions only have upstream NeoForge beta builds. The table lists the exact builds I tested, including those beta versions.

## What the client checks cover

Each profile opens the actual vanilla merchant screen with controlled offers. It checks enchantment names and levels, curse and custom colors, multiple enchantments, an ordinary-item trade without a label, visible labels after scrolling, button arrows, collapse and expansion, scroll preservation, and horizontal centering.

Synthetic custom enchantments exercise the NBT, item-component, and registry-backed readers. Legacy NeoForge 1.20.1 uses the separate real enchantment-mod profiles for that coverage. Every native profile saves expanded, scrolled, collapsed, and re-expanded screenshots.

The fixtures run without a saved world or server. They verify the development client and controlled merchant screen. The released third-party mod profiles below provide separate integration evidence.

## Resource packs

**16/16 profiles passed**, adding 1,104 client assertions and 144 screenshot assertions. I tested both loaders with automatic merchant-texture extension and dedicated sidebar artwork on 1.20.5, 1.21.2, 1.21.6, and 26.3.

These versions cover the changes from direct texture drawing through render types, render pipelines, and GUI extraction. Screenshot checks confirm that both panels use the selected palette and that their join contains no mismatched vertical border.

## 1.20.1 enchantment-mod coverage

The 1.2.0 runtime classes for 1.20.1 match the published 1.1.0 classes byte for byte on both loaders. The existing [14-mod, 18-profile verification](Compatibility-Verification), covering 245 distinct enchantment IDs, 790 book offers, and 5,584 assertions, therefore applies to the same runtime code.

Third-party mod coverage is scoped to 1.20.1. The broader version matrix checks vanilla books and synthetic custom enchantments.

## Downloads and reproduction

All 46 packages are available in the [1.2.0 release](https://github.com/TAS-69/Hovern-t/releases/tag/v1.2.0), with direct links in [Downloads](Downloads). Choose the JAR for both your game version and loader. Published 1.0.0 and 1.1.0 packages remain available for Minecraft 1.20.1. Development artifacts are available from successful [Build workflow runs](https://github.com/TAS-69/Hovern-t/actions/workflows/build.yml), or through [source builds](Development).

See the [development guide](Development) for client, resource-pack, package, and third-party mod verification commands.

## Screenshots

### Fabric 26.3

![Fabric 26.3](https://raw.githubusercontent.com/wiki/TAS-69/Hovern-t/images/versions-fabric-26.3-expanded.png)

### NeoForge 26.3

![NeoForge 26.3](https://raw.githubusercontent.com/wiki/TAS-69/Hovern-t/images/versions-neoforge-26.3-expanded.png)

### Automatic merchant texture extension on Fabric 26.3

![Automatic merchant texture extension on Fabric 26.3](https://raw.githubusercontent.com/wiki/TAS-69/Hovern-t/images/versions-fabric-26.3-auto.png)

### Dedicated sidebar artwork on NeoForge 1.20.5

![Dedicated sidebar artwork on NeoForge 1.20.5](https://raw.githubusercontent.com/wiki/TAS-69/Hovern-t/images/versions-neoforge-1.20.5-custom.png)

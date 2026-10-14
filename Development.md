# Building and testing

Use JDK 25 to run Gradle. The wrapper downloads the target game's Java toolchain when needed: Java 17 for 1.20.1–1.20.4, Java 21 for 1.20.5–1.21.11, and Java 25 for 26.x.

## Build installable JARs

From the repository directory:

```powershell
.\gradlew.bat '-Pmc=1.20.1' '-Pplatform=fabric' collectJars
```

Installable files appear in `dist/1.2.0/`. The filename identifies the loader and Minecraft version. Replace `1.20.1` with any target from [`versions.json`](https://github.com/TAS-69/Hovern-t/blob/main/versions.json), and use `neoforge` for the other loader. Quote dotted `-Pmc` arguments in PowerShell so it passes the complete version to Gradle.

To build all 46 packages, write checksums, and inspect them:

```powershell
.\scripts\build-all.ps1
python tests\verify_jars.py dist\1.2.0
```

On Linux or macOS, use `bash ./gradlew` instead of `.\gradlew.bat`. Python 3.11 or newer is needed for the compatibility tools.

For a smaller selection, pass `-Versions '1.20.1','26.3'` and optionally `-Platforms fabric` to `build-all.ps1`. The workflow reads the same version matrix and builds each loader separately.

The package verifier checks the icon, exact game version, Java bytecode version, loader metadata, resource-pack format, embedded Fabric dependencies, runtime mappings, and absence of test fixtures. Release builds reject `-Pacceptance` and `-PversionAcceptance`.

## Data checks

Fabric's build runs shared enchantment-reader and layout checks. The 1.20.1 suite covers names and levels, multiple enchantments, curse formatting, custom registered enchantments, missing registry entries, live item changes, scrolling text, and sidebar geometry.

Versions 1.20.5 and newer have separate component-reader suites. These checks do not replace an in-game client run.

## Merchant-screen acceptance

The 1.20.1 client fixture opens an actual merchant screen with controlled offers, scrolls through them, clicks both toggle states, saves screenshots, and exits:

```powershell
.\gradlew.bat '-Pplatform=fabric' -Pacceptance :fabric:runClient
.\gradlew.bat '-Pplatform=neoforge' -Pacceptance :neoforge:runClient
```

Screenshots appear in each loader's `run/screenshots/` directory. No game save or server is needed. Resource-pack fixtures are described in the [resource-pack guide](Resource-Packs).

## Minecraft version checks

The version runner supports every target in `versions.json`:

```powershell
python tests\versions\run.py --phase client --loader fabric
python tests\versions\run.py --phase client --loader neoforge
```

Use `--mc 26.3` to select a single version, or repeat `--mc` for a selection. `--phase build` creates clean release packages instead of launching clients. `--skip-passed` reuses successful local results; omit it after a change that needs fresh verification. Build results are also tied to the mod version.

Each profile opens a real merchant screen with controlled book and ordinary-item offers. It checks names, levels, colors, multi-enchantment books, visible labels after scrolling, button arrows, collapse and expansion, preserved scroll position, and centering. A synthetic custom enchantment exercises the registry or component reader, except on legacy NeoForge 1.20.1, where the separate third-party mod profiles provide that coverage.

Results and four screenshots per profile appear in `build/versions/results/<loader>-<minecraft>/`. A successful process exit alone never counts as a pass. The client must write a successful fixture report and exit cleanly.

Run one target at a time per loader. Gradle shares launch files and compilation state between that loader's targets. The runner locks each loader to prevent overlapping invocations; it supports one job. Build and launch commands run outside the runner need the same care.

## Resource-pack checks

Install Pillow for screenshot color checks, then select a fixture skin:

```powershell
python -m pip install Pillow
python tests\versions\run.py --phase client --loader fabric --mc 26.3 --skin auto
python tests\versions\run.py --phase client --loader fabric --mc 26.3 --skin custom
```

Use `neoforge` for the other loader. The runner generates and selects the appropriate resource pack, repeats the client checks, and examines the screenshots. It verifies the expected sidebar and merchant background colors and the absence of a mismatched border at the join. The published version evidence covers both skins on both loaders for 1.20.5, 1.21.2, 1.21.6, and 26.3.

After all native client, skin, and clean build profiles pass, run `python tests\versions\export.py` to refresh the [machine-readable version evidence](https://github.com/TAS-69/Hovern-t/blob/main/tests/versions/evidence.json). First download both 1.1.0 JARs and their `SHA256SUMS.txt` from [Downloads](Downloads) into `build/releases/1.1.0/`. Export verifies those checksums and compares their runtime classes against the new 1.20.1 packages before carrying forward the earlier third-party verification.

## Real enchantment-mod verification

The [locked manifest](https://github.com/TAS-69/Hovern-t/blob/main/tests/compatibility/lock.json) records the exact mod files, required dependencies, source URLs, and SHA-512 hashes used for the published checks. Third-party JARs are downloaded from their original hosts and are not redistributed in this repository.

Prepare those exact profiles, then run them sequentially:

```powershell
python tests\compatibility\prepare.py --locked
python tests\compatibility\run.py
```

A working graphical desktop is required. The client launches a real game window for each profile. Results, screenshots, and launch logs appear under `build/compatibility/results/<profile>/`.

To run one profile:

```powershell
python tests\compatibility\run.py --profile fabric-vein-mining
```

`--skip-passed` skips existing successful results. Each profile has a six-minute timeout; a timeout or startup crash is recorded separately from an assertion failure. A successful process exit alone is never counted as a pass.

The fixture enumerates every registered modded enchantment in the isolated profile, including any from required dependencies, constructs books and merchant offers, checks names and colors against those enchantments, saves and reloads the book data, and verifies every offer reaches the sidebar's drawing code while scrolling. It also checks multi-enchantment books and clicks the collapse and expand buttons.

Some mods normalize requested enchantment levels. The fixture records both the requested and stored levels, then checks the book's actual stored value.

For a fresh selection from the hosting APIs, run `prepare.py` without `--locked`. Use `export.py` after a verification run to refresh the manifest and machine-readable evidence. Review changes before publishing them; available upstream releases and dependencies can change.

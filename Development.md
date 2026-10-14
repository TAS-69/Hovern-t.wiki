# Building and testing

Use JDK 25 to run Gradle. The wrapper downloads the target game's Java toolchain when needed: Java 17 for 1.20.1 and Java 25 for 26.3.

## Build installable JARs

From the repository directory:

```powershell
.\gradlew.bat -Pmc=1.20.1 collectJars
```

Installable files appear in `dist/1.0.0/`. The filename identifies the loader and Minecraft version. Replace `1.20.1` with `26.3` to build the experimental port.

To build both targets, write checksums, and inspect the packages:

```powershell
.\scripts\build-all.ps1
python tests\verify_jars.py dist\1.0.0
```

On Linux or macOS, use `bash ./gradlew` instead of `.\gradlew.bat`. Python 3.11 or newer is needed for the compatibility tools.

The package verifier checks the icon, metadata, resource-loading dependencies, runtime mappings, and absence of test fixtures. Release builds reject `-Pacceptance`.

## Data checks

Fabric's build runs shared enchantment-reader and layout checks. The 1.20.1 suite covers names and levels, multiple enchantments, curse formatting, custom registered enchantments, missing registry entries, live item changes, scrolling text, and sidebar geometry.

The 26.3 component reader has a separate data suite. These checks do not replace an in-game client run.

## Merchant-screen acceptance

The 1.20.1 client fixture opens an actual merchant screen with controlled offers, scrolls through them, clicks both toggle states, saves screenshots, and exits:

```powershell
.\gradlew.bat -Pplatform=fabric -Pacceptance :fabric:runClient
.\gradlew.bat -Pplatform=neoforge -Pacceptance :neoforge:runClient
```

Screenshots appear in each loader's `run/screenshots/` directory. No game save or server is needed. Resource-pack fixtures are described in the [resource-pack guide](Resource-Packs).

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

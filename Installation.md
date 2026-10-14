# Installation

Choose the Hovern't JAR matching **both your Minecraft version and loader**, then place it in your client's `mods` folder. Install one Hovern't JAR and restart Minecraft.

Get the published Minecraft 1.20.1 packages from [Downloads](Downloads). The [Build workflow](https://github.com/TAS-69/Hovern-t/actions/workflows/build.yml) also provides 1.2.0 development artifacts for successful builds. Choose the artifact matching both your Minecraft version and loader, then extract its JAR. [Build from source](Development) if you prefer.

The mod runs entirely on the client. Servers do not need to install it. Other players can use the same server without Hovern't.

## Supported versions

| Minecraft | Java | Availability |
| --- | --- | --- |
| 1.20.1 | 17 | Published 1.0.0 and 1.1.0; also included in 1.2.0 |
| 1.20.2, 1.20.3, 1.20.4 | 17 | 1.2.0 development packages |
| 1.20.5, 1.20.6, 1.21 through 1.21.11 | 21 | 1.2.0 development packages |
| 26.1, 26.1.1, 26.1.2, 26.2, 26.3 | 25 | 1.2.0 development packages |

Each version has separate Fabric and NeoForge JARs. Fabric requires Loader 0.19.5 or newer. See [Minecraft version verification](Version-Compatibility) for the exact NeoForge builds tested, including versions whose upstream loader is a beta release.

Hovern't embeds the small Fabric API modules needed to load its resources. A separate Fabric API installation is not required for Hovern't itself. Other mods may still require it.

## Using the sidebar

Open a villager trade screen. Book names appear automatically beside the offers, with their levels and curse or custom colors.

The header's **>** button collapses the sidebar. **<** expands it to the left. The complete frame stays centered, and toggling keeps the trade-list scroll position. This preference lasts until the game closes.

Books containing several enchantments display their names together. Long labels scroll back and forth after a short pause. No cursor gymnastics required.

## Troubleshooting

**A modded enchantment has no nameplate:** Hovern't reads Minecraft's stored enchantments and applied enchantments. Mods using registered enchantments and ordinary book data work automatically. An item with a separate enchantment system stored only in private data needs a dedicated integration. Include the mod version and the item's saved data in a [bug report](https://github.com/TAS-69/Hovern-t/issues).

**A different trading screen has no sidebar:** The integration targets the vanilla merchant screen. A mod that replaces it entirely needs a separate screen integration.

**A translated name is missing:** Hovern't uses the enchantment's own translated display name. Check whether the enchantment mod provides that translation for the selected language.

**The sidebar's artwork looks stretched:** Simple merchant textures extend automatically. Resource packs with detailed artwork can supply a [dedicated sidebar texture](Resource-Packs).

**The game reports the wrong Minecraft version or loader:** Check the JAR filename and remove duplicate Hovern't versions. The Fabric and NeoForge JARs are separate builds.

See [Compatibility Verification](Compatibility-Verification) for the exact tested versions and limits of those checks.

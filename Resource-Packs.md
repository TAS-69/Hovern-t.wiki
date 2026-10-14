# Resource-pack support

Hovern't follows the active merchant texture by default. Its outer border, top and bottom edges, and background come from `assets/minecraft/textures/gui/container/villager2.png` on 1.20.1, or `assets/minecraft/textures/gui/container/villager.png` on 1.20.2 and newer. The sidebar covers the old left border where the two panels meet, making the expanded interface one connected frame.

Minecraft's own button widget draws the expand/collapse control, so a pack's button textures apply as usual.

## Custom artwork

To paint the sidebar directly, add this file to your pack:

```text
assets/hovernt/textures/gui/sidebar.png
```

The logical image size is **194 × 166 pixels**. Higher-resolution images can use an exact multiple of that size. This texture replaces the automatic merchant-texture sampling while present.

The [SVG template](https://github.com/TAS-69/Hovern-t/blob/main/docs/sidebar-template.svg) provides a starting point. Export it as PNG at 194 × 166, or an exact resolution multiple, and put the PNG at the path above.

| Region | Behavior |
| --- | --- |
| Left 4 pixels | Preserved outer frame edge |
| Top and bottom 4 pixels | Preserved frame height; stretched horizontally |
| Interior | Stretched to fit the available sidebar width |
| Right edge | Open seam joining the merchant window; do not draw an outer vertical border here |

At its widest, the sidebar adds 190 pixels to the interface. Four extra pixels overlap the merchant window's previous left edge. On smaller screens, the interior narrows while the outer frame remains four pixels thick.

Keep the right edge's background, top border, and bottom border consistent with the merchant texture for a seamless join. Decorated or patterned backgrounds benefit from a dedicated sidebar texture because automatic sampling cannot infer a pack's intended extended artwork.

## Content positions

- Header: y = 0–16; toggle at x = 5, y = 3, size 16 × 12.
- Optional “Books” label: x = 26, y = 5, when the sidebar is wide enough.
- Seven offer rows: y = 17 + 20 × row, matching the native trade list.
- Enchantment text: x = 6, y = row start + 6.

Text uses Minecraft's font, normal GUI text colors, and the enchantments' custom or curse colors. A pack's font replacement applies automatically.

## Test fixtures

Two procedural example packs exercise both resource paths:

```powershell
python tests\create_resource_packs.py fabric\run\resourcepacks 1.20.1
```

`hovernt-test-auto` replaces only the native merchant texture. `hovernt-test-custom` also supplies the dedicated sidebar texture. Select either in the development client's resource-pack menu, then open the merchant fixture with `-Pacceptance`.

The optional final argument selects the Minecraft version and its resource-pack format. For newer versions, the [version acceptance runner](Development#resource-pack-checks) selects the pack, checks the sidebar and merchant colors, and verifies that the joining edge has no mismatched vertical border.


## Verified examples

The 1.2.0 version checks cover both texture paths on both loaders at four rendering boundaries: 1.20.5, 1.21.2, 1.21.6, and 26.3. See the [version results](Version-Compatibility) for the recorded checks.

Automatic extension from a replacement merchant texture:

![Automatic merchant-texture extension](https://raw.githubusercontent.com/wiki/TAS-69/Hovern-t/images/resource-pack-auto.png)

A dedicated sidebar texture with row artwork:

![Custom sidebar texture](https://raw.githubusercontent.com/wiki/TAS-69/Hovern-t/images/resource-pack-custom.png)

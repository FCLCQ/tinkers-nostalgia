# Resource pack sources and licensing

[中文](https://github.com/FCLCQ/tinkers-nostalgia/blob/main/docs/RESOURCE-PACK-SOURCES.md)

The distribution ships `CNFullTextures-CC.zip`, a redistributable build that bundles `LICENSES/MIT.txt` and `LICENSES/CC-BY-SA-4.0.txt`; its `pack.mcmeta` describes it as "工匠怀古全覆盖材质(可分发)".

## Contents

The pack has 3598 entries: 3593 assets across 36 namespaces (mainly `minecraft`, `botania`, `tconstruct`, `taiga`, `ironchest`, `twilightforest`, `conarm`), plus `pack.mcmeta`, `pack.png`, `CREDITS.txt` and the two license texts. Assets are included as-is from their sources.

Reconciled path by path: 2060 entries come from Backport Everything 1.12-1.12.2 v1.8 (CC BY-SA 4.0), 1490 from the main, addition and fix subpacks of ModernityExtra (MIT), and the remaining 43 were made for this pack (34 `zh_cn.lang` Chinese translations and 9 ironchest textures). Sound files are not included; of the language files only the Chinese translations are kept, other languages shipped by the source packs are not.

Overrides that conflict with Tinkers' Antique 2.13.0.x generated part textures or with Botania's texture domain, such as `assets/tconstruct/textures/items/` and `assets/botania/textures|models|blockstates/`, are excluded.

## License

The pack is distributed under CC BY-SA 4.0; MIT assets from ModernityExtra keep their original license, both reproduced under `LICENSES/`. Vanilla Minecraft assets remain copyright Mojang Studios and require attribution and share-alike on redistribution.

## Excluded sources

The FFD additional pack (no license file), Modernity Adjunct (LGPL), Fabric Chests (GPL-3.0) and Modernity-f3 (LGPL-3.0-only) are not included. New assets must have a compatible license and a recorded source and modification scope before inclusion.

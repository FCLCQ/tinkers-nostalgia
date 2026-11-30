# Tinkers' Nostalgia

[中文](https://github.com/FCLCQ/tinkers-nostalgia/blob/main/README.md)

A Tinkers' Construct 2 expansion pack on Minecraft 1.12.2 with Outlands, backporting modern content and bundling Tinkers add-ons as Tinkers' Construct 3 is still slow to update. Aimed at players who want to stay on Tinkers' Construct 2 while experiencing modern blocks, mobs, villages and Nether content.  
The pack replaces unmaintained or outdated mods with maintained branches and modern optimizations.

## Mod list

The full categorized list is in [MODS.md](docs/MODS.en.md), covering loader and libraries, Tinkers' Construct, backports, farming and food, world and adventure, interface and information, visuals and audio, optimization and fixes, and others, each with version and role.

## Repository layout

- `overrides/config/` mod configuration, 173 files taken from the instance (`splash.properties`, `shaders.properties` and `*.dat` caches excepted)
- `overrides/groovy/` GroovyScript scripts
- `overrides/resourcepacks/CNFullTextures-CC.zip` distributable merged pack; sources and licenses are in `CREDITS.txt` and `LICENSES/` inside the pack. The instance itself runs the untracked full pack `TNFulltextures.zip`
- `mods-list.txt`, `mods-manifest.json` mod list and hashes
- `pack-sources.json` download URLs and hashes for the mods
- `tools/build_pack.py` packaging script
- The shader pack ships with neither the repository nor the archive; see [NOTICE.en.md](NOTICE.en.md) for the Mellow 3.5 source and SHA-1, license text in `docs/licenses/Mellow-MIT.txt`
- Migration board from Cleanroom to Outlands:  
  [Cleanroom to Outlands](https://github.com/users/FCLCQ/projects/1)

## Installation

Requires Minecraft 1.12.2 and Outlands 2026.11.28-4.  
Supported launchers are listed in [LAUNCHERS.md](docs/LAUNCHERS.en.md).

1. Download the `.mrpack` from [Releases](https://github.com/FCLCQ/tinkers-nostalgia/releases) and import it in your launcher. `modrinth.index.json` lists 60 mods by URL and hash; the remaining 6 mods without a public download page are embedded under `client-overrides/mods/`, 66 in total. `client-overrides/` also holds the configuration, scripts and resource pack, and `LICENSE` plus both third-party notices sit at its root.
2. Switch the instance to Outlands 2026.11.28-4 after import. An mrpack `dependencies` block can only declare `minecraft`, so Outlands is not installed automatically.
3. Build manually: create a 1.12.2 Outlands 2026.11.28-4 instance, install every mod in `mods-list.txt`, then copy the directories under `overrides/` into the instance root.

## Local packaging

```bash
python3 tools/build_pack.py --mods /path/to/instance/mods --out dist --version 26.11.28
```

Produces `dist/TinkersNostalgia-<version>.mrpack` with the same layout as the launcher export; the internal name stays `[OTL]工匠怀古` while the file name is ASCII so it can be attached to a Release. Mods and the shader pack go into `files` in `modrinth.index.json`, with URLs and hashes from `pack-sources.json`; mods missing from that file are left out by default; add `--with-offline` to verify them against the manifest SHA-1 in the `--mods` directory and embed them under `client-overrides/mods/`. Configuration, scripts and resource packs come from git-tracked files only, so `splash.properties`, `shaders.properties`, `outlands_load_timings.dat` and `*.dat` caches stay out of the archive. Add `--format zip` for a plain archive. The archive places `LICENSE`, both language versions of the third-party notice and the license texts from `docs/licenses/` in the instance root and under `licenses/`.

## Mods embedded in the archive

The following mods have no directly downloadable CurseForge or Modrinth version. The build embeds them under `client-overrides/mods/` with `--with-offline` after checking them against the SHA-1 values in `mods-manifest.json`. All of their licenses permit redistribution; the license texts ship under `licenses/` in the archive.

| Mod | Role | License |
|---|---|---|
| Dynamic Surroundings (Outlands rebuild) | Ambient sound | MIT |
| OreLib (Outlands fix) | Library | MIT |
| Clear My Background | Clear GUI background | MIT |
| TAIGARR | Tinkers alloying addon | GPL-3.0 |
| Key Binding API shim | Key binding library, made for this pack | MIT |
| Tinkers' Evolution fix | Tinkers' Evolution, patched for Outlands and Java 25 | MIT variant |

## Compatibility

Fugue 0.24.4, Pulsar 0.6.2, Celeritas Extra 0.9.3  
cause a startup crash when updated; keep the current versions.

## Scripts

`overrides/groovy/` is split into `preInit/`, `init/` and `postInit/`. Run `/gs check`, then `Ctrl + R` or `/gs reload` for a hot reload; material registration in `init/` cannot be reloaded and requires a client restart.

## Contributing

Report problems through the repository issue templates with versions, logs and reproduction steps; report security issues privately as described in [SECURITY.md](.github/SECURITY.md); see [CONTRIBUTING.md](CONTRIBUTING.md) for the change workflow and requirements.

## License

Scripts, tools and documentation written by the author are MIT licensed (see `LICENSE`). The resource pack is CC BY-SA 4.0; see [NOTICE.en.md](NOTICE.en.md) for third-party sources and terms.

Pack author: Kaedegawaru Hatsuhare(KH)  
Development assistance: DeepSeek Harness  
Mods and resource packs remain the property of their respective authors.

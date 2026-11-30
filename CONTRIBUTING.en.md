# Contributing

[中文](https://github.com/FCLCQ/tinkers-nostalgia/blob/main/CONTRIBUTING.md)

## What to submit

- Mod updates: include the new file name, SHA-1 and source link; `mods-manifest.json` and `pack-sources.json` are updated together
- Config fixes: state the changed keys, the in-game behaviour and how it was verified
- GroovyScript changes: state the recipe or trait involved and the in-game verification result
- Resource packs and languages: state the source and license; assets under an incompatible license are not accepted
- Documentation fixes: typos, stale version numbers, dead links

## Flow

1. Open an issue first with environment details and a log excerpt.
2. In the pull request, list the changed files and how they were verified in game.
3. When mods are added or removed, update `mods-list.txt`, `mods-manifest.json`, `pack-sources.json` and `docs/MODS.md` together.

## Releases

Ship any change as a pre-release first. The body keeps only the change list and the checksum:

````markdown
## 变更

- What changed, why, and which mod or file it touches

## 校验

SHA-256 `sha256 of the attachment`
````

When more changes land in the same version that day, append an entry, re-upload the attachment and update the checksum to the new file. At the end of the day, promote the release from pre-release to Latest. Installation steps, the mod list and known limitations live in README and `docs/`, so they stay out of the release body.

## Not accepted

- Bulk formatting that only changes wording
- Assets without a stated source or license
- Features unrelated to the pack's goal

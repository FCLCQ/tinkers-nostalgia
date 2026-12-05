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

Ship changes as a pre-release first, with only a change list and a checksum in the body:

````markdown
## 变更

- What changed, why, and which mod or file it touches

## 校验

SHA-256 `sha256 of the attachment`
````

When more changes land that day, append an entry, re-upload the attachment and update the checksum. The version follows Outlands' date-based naming (Outlands `2026.11.28-4` maps to `26.11.28`) and runs at most one version ahead. Promote to a release once the last build of the matching Outlands date is in use and tested; only then add installation steps, the content list and known limitations. Release notes are written for players: keep only conclusions they need. Do not include test devices, memory or timing numbers, internal tuning, or a record of retiring self-built artifacts; for upstream work, state that the fix landed upstream instead of linking the pull request.

## Repository boundary

The repository is a public workspace: anything committed is visible to other players immediately. Decide what to keep by whether a reader needs it:

- Keep: build data (`mods-manifest.json`, `pack-sources.json`, `mods-list.txt` and hashes), documentation players need (installation, mod list, sources and licenses, known limitations), packaging scripts and release metadata
- Do not keep: absolute local paths, test device and hardware details, memory or timing numbers, personal save identifiers or account data, internal troubleshooting, records of retiring self-built artifacts, temporary backups and notes
- When the line is unclear, ask whether another player needs it; if not, keep it off the repository. The same applies to commit messages and release notes

## Not accepted

- Bulk formatting that only changes wording
- Assets without a stated source or license
- Features unrelated to the pack's goal

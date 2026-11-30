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

The pack version follows Outlands' date-based naming: Outlands `2026.11.28-4` corresponds to pack `26.11.28`. Running at most one version ahead is allowed: when the last build of Outlands' current date has shipped and no build for the next day exists yet, the pack may publish that next version as a pre-release so the numbering stays continuous, for example `26.11.29` while Outlands sits on `2026.11.28-4`. Skipping two versions is not allowed, for example `26.11.30` at that point. Once the pack attracts enough attention to be pushed periodically, drop this early release and wait for the matching Outlands build. Once it is confirmed that Outlands skipped a day, for example it never ships `2026.11.29` and the next build is already `2026.11.30`, move the version number to the one actually being followed without delay: delete the old pre-release, recreate it under the new number with the same change list and checksum, and never leave a number that corresponds to no Outlands build.

When more changes land in the same version that day, append an entry, re-upload the attachment and update the checksum to the new file. While the version is a pre-release the body keeps only those two sections; after promoting it to a release, add the remaining content, including installation steps, the content list and known limitations, matching README and `docs/`.

A pre-release becomes Latest only when both conditions hold:

- An Outlands build matching the pack's date is in use, and it is the last build of that day. `26.11.29` requires `2026.11.29`'s final build as its baseline; while Outlands has not published a build for that date, or the pack has not moved onto it, the version stays a pre-release. Check `<release>` in `https://nexus.jsdu.cn/repository/top/outlands/outlands/maven-metadata.xml` to see whether the last build of that day exists.
- The pack was tested on that Outlands build: the world loads, every mod loads, Tinkers' and resource pack content behave, and the log is free of errors.

Keep the release as a pre-release until both hold. Checking Outlands builds and upgrading the instance baseline is done by the maintainer, not automatically by the agent.

## Not accepted

- Bulk formatting that only changes wording
- Assets without a stated source or license
- Features unrelated to the pack's goal

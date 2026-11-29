# Upstream provenance

- **Source repository:** [Barty-Bart/motion-graphics](https://github.com/Barty-Bart/motion-graphics)
- **Source Skill path:** `skills/sound-effects/`
- **Skill entry:** [skills/sound-effects/SKILL.md](https://github.com/Barty-Bart/motion-graphics/blob/3d83d987d658601d8a1269eb691622bdcd427335/skills/sound-effects/SKILL.md)
- **Fixed upstream commit:** [`3d83d987d658601d8a1269eb691622bdcd427335`](https://github.com/Barty-Bart/motion-graphics/commit/3d83d987d658601d8a1269eb691622bdcd427335)
- **Skill-directory last update:** `2026-10-13T09:42:02Z` (UTC; path-scoped commit metadata)
- **License:** MIT for Skill code and documentation (repository-root `LICENSE`); the 109 bundled OGG files are individually listed as CC0 1.0 in `LICENSES.md` and `sfx/manifest.json`.
- **Synced at:** `2026-11-29T04:17:16.019Z` (UTC)

## Mirrored scope

The fixed upstream tree contains **117 files in `skills/sound-effects/`**: 8 UTF-8 text files and 109 binary OGG assets (2,381,752 bytes). The repository-root MIT `LICENSE` is also preserved, for **118 upstream files total**. All 109 OGG objects were fetched as base64 and written as Git blobs; each destination Git Blob SHA matched the source tree exactly. The text files and root license were also retained from the same fixed commit. The public `README.md` has one presentation-only adjustment: its preview image now points to the immutable upstream commit because the optional 4.88 MB demo GIF was not transferred (the binary fetch returned an empty payload). The GIF is not a runtime dependency.

The 103 alternatives in `sfx/manifest.json` are marked `CC0 1.0`; the six bundled default-kit sounds are separately listed in `LICENSES.md`. That file contains per-file source URLs and license records for all 109 bundled OGGs. The upstream maintainer states the Freesound CC0 status was checked on 2026-10-12; this run retained those declarations but did not independently revisit all 109 original source pages. Treat the file-level license table as upstream-provided evidence.

Mixkit assets are fetched at runtime by the upstream Skill and are expressly not bundled for redistribution. They were not copied into this package. No external music files, API credentials, or user media are included.

## Runtime notes

The upstream documentation lists ffmpeg and Python 3.10+ and describes installing librosa in a project-local virtual environment. This mirror is static only: no scripts were executed and no dependencies were installed.


## Optional documentation asset not copied

- **Source path:** `docs/sound-effects.gif`
- **Size:** 4,880,030 bytes
- **Upstream Git Blob SHA:** `88b082bc8e485cae80ede800781269d7e4424c37`
- **Reason:** the GitHub base64 file fetch returned an empty payload for this 4.88 MB optional demo image. It is outside the registered Skill subtree and is not a runtime dependency. The mirrored Skill README links to the immutable upstream URL instead.

# yuyamaru-cre Orca Plugins

An [Orca](https://github.com/stablyai/orca) plugin catalog for yuyamaru-cre's plugins. Orca reads `orca-catalog.json` from this repository.

No plugins are currently listed.

## Publishing a new release

1. Bump `version` in the plugin's `orca-plugin.json` and commit.
2. Tag the commit `v<version>`, and push the commit and the tag.
3. Run `orca plugin release-entry` on that commit.
4. Put the printed entry first in the plugin's `releases` in `orca-catalog.json`.
5. Commit and push this catalog.

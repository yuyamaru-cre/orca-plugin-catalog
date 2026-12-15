# yuyamaru-cre Orca Plugins

An [Orca](https://github.com/stablyai/orca) plugin catalog for yuyamaru-cre's plugins. Orca reads `orca-catalog.json` from this repository.

| Plugin | Description |
| --- | --- |
| [Agent Roles](https://github.com/yuyamaru-cre/orca-agent-roles) (`yuyamaru-cre.agent-roles`) | Starts Orca workers with the agent, model, effort and fast setting chosen per role in Settings. |

## Install

1. Add the catalog:

   ```sh
   orca plugin catalog add yuyamaru-cre/orca-plugin-catalog
   ```

   Orca prints the catalog's fingerprint and asks you to re-run the command with `--approve <fingerprint>`.

2. Install a plugin from it:

   ```sh
   orca plugin install yuyamaru-cre.agent-roles
   ```

   Re-run it with `--approve <fingerprint>` when Orca asks.

Plugins installed from this catalog update automatically when a new release is listed.

## Publishing a new release

1. Bump `version` in the plugin's `orca-plugin.json` and commit.
2. Tag the commit `v<version>`, and push the commit and the tag.
3. Run `orca plugin release-entry` on that commit.
4. Put the printed entry first in the plugin's `releases` in `orca-catalog.json`.
5. Commit and push this catalog.

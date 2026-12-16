# SDCodex Plugin Hub

The Plugin Hub is the catalog used by SDCodex to discover official plugins and check compatible releases. The app reads `plugins.json` to show available plugins in its in-app store; each entry links to the plugin's Git repository and declares its current published version.

## Catalog format

`plugins.json` contains a `core` record and a `plugins` array. Each plugin entry includes an id, display name, version, short description, and repository URL. Keep each version synchronized with the corresponding `plugin.json` manifest and the release commit on that plugin's default branch.

## Publishing a plugin

1. Update the plugin implementation and its `plugin.json` version.
2. Commit and push the plugin repository.
3. Update the matching entry in `plugins.json` and commit the catalog change.
4. If core compatibility changes, update the `core.version` entry as well.

Catalog descriptions should be concise and explain the user-facing function. Plugin READMEs should document setup, storage mounts, provider requirements, and operational behavior. SDCodex maintains separate repositories for the core and each official plugin; see the [core README](https://github.com/LainStable/SDCodex) for installation and links to plugin documentation.

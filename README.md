# Apex Explorer Releases

Public, artifact-only releases for Apex Explorer. The private development source is not published here.

## Install

1. Open the latest release.
2. Under **Assets**, download `apex-explorer-windows-x64.zip`. It is the only uploaded file you need.
3. Ignore GitHub's automatic **Source code (zip)** and **Source code (tar.gz)** links; they are snapshots of this download-page repository, not the Apex Explorer plugin.
4. Extract the ZIP into the vault's `.obsidian\plugins` folder.
5. Confirm `.obsidian\plugins\apex-explorer\manifest.json` exists.
6. Restart Obsidian and enable **Apex Explorer** under **Settings → Community plugins**.

## Use and update

Open **Settings → Apex Explorer** to configure the Explorer, calendar, terminal, and source-control features. The bundled helper supports classic Outlook calendar access. Terminal sessions require a one-time helper install from **Settings → Apex Explorer → System → Helper**.

For later releases, select **Settings → Apex Explorer → About → Update Apex Explorer**. The same ZIP updates the plugin and matching helper while preserving vault settings. Its embedded Ed25519-signed manifest verifies every installed file.

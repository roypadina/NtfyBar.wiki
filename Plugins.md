# Plugins

Plugins are small JavaScript packages that add conditions, actions and popups to [rules](Topics-and-Rules). They run in a sandbox.

![Settings, Plugins tab](https://raw.githubusercontent.com/roypadina/NtfyBar/main/docs/screenshots/settings-plugins.png)

## What a plugin can and cannot do

- It sees only the message that triggered it and that topic's label. Never your settings; topic names and server addresses are hidden from it (best-effort).
- It can only do what its permissions allow, after you agreed. You can switch each permission off later.
- It can never run commands, use the network, read your clipboard or files, change settings or subscribe to topics.

See [Permissions](Permissions) and [Plugin API](Plugin-API).

## Where plugins come from

- **Bundled.** Two ship with NtfyBar, off until you enable them: **ACK Button** (a popup that replies "ACK" to the sender's topic) and **JSON Fields** (match and display JSON messages).
- **The marketplace.** [NtfyBar-Plugins](https://github.com/roypadina/NtfyBar-Plugins) is the default. You can add other marketplaces (https URL) under **Settings › Plugins › Sources**.
- **A local folder.** Add one under **Sources › Add Folder…**. Good for writing your own.

Plugins from a local folder or a non-official marketplace are marked **Unverified source**.

## Install from the marketplace

1. **Settings › Plugins › Available › Refresh.** This is the only time NtfyBar contacts marketplaces.
2. **Install…** on a plugin.
3. NtfyBar downloads its files and checks each one against the SHA-256 published in the marketplace. If any file differs, nothing is installed.
4. A consent sheet lists every permission with the plugin's reason. **Allow and Enable** or Cancel.

![Consent sheet](https://raw.githubusercontent.com/roypadina/NtfyBar/main/docs/screenshots/consent.png)

## Use a plugin

Enable it under **Installed**. Local plugins show **Review and Enable…** first. Then add a rule under **Settings › Rules** and pick the plugin's condition or action.

## Manage

- **Enabled** toggle per plugin.
- Per-permission toggles, each with the plugin's reason.
- Errors are listed under the plugin.
- **Uninstall** for marketplace installs (this also deletes its stored data). Bundled plugins can only be disabled.
- **Reload Plugins** under Sources, after editing a local plugin or after a plugin was disabled for timeouts.
- An update that adds a permission asks for consent again.

## Write your own

See the [NtfyBar Plugins wiki](https://github.com/roypadina/NtfyBar-Plugins/wiki/Authoring).

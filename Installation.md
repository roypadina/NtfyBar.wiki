# Installation

## Requirements

- macOS 14 Sonoma or later
- Apple Silicon or Intel (universal app)
- An ntfy topic on [ntfy.sh](https://ntfy.sh) (free, no account) or on a [self-hosted](https://docs.ntfy.sh/install/) server

## Homebrew

```sh
brew install --cask roypadina/tap/ntfybar
```

## First launch

NtfyBar releases are self-signed with a stable identity, so permissions survive updates (not notarized, so first launch still needs Open Anyway). macOS may block it the first time. Do one of these:

- Right-click NtfyBar in `/Applications` and choose **Open**.
- Or run once:

  ```sh
  xattr -dr com.apple.quarantine "/Applications/NtfyBar.app"
  ```

macOS asks for notification permission on first launch. Allow it. See [Permissions](Permissions). A **Welcome** window then shows where the bell is, how to add a topic and the **Open at Login** switch (off until you switch it on).

## Update

NtfyBar 1.6.0 and later ask once whether to check for updates automatically; with your yes they check once a day and ask before installing a new version; tick **Automatically download and install updates** in that prompt to skip the question. Check by hand with **Check for Updates…** in the About window or Settings → About. An update installed this way needs no `xattr` step.

Homebrew works too:

```sh
brew upgrade --cask ntfybar
```

## Build from source

See [Building from source](Building-from-source).

## Uninstall

If you turned on **Open at Login**, switch it off first in **Settings › General**. Then:

```sh
brew uninstall --cask ntfybar
```

To remove your data too (`~/Library/Application Support/NtfyBar/`):

```sh
brew uninstall --zap --cask ntfybar
```

Next: [Usage](Usage).

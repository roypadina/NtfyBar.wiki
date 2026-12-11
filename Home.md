# NtfyBar

NtfyBar is a native macOS menu-bar client for [ntfy](https://ntfy.sh). It subscribes to your topics on ntfy.sh or your own server, keeps a searchable history, and lets each topic decide what happens: a normal notification, a popup that stays until you act, a copy to the clipboard, a shell command, or rules and plugins.

![An NtfyBar popup](https://raw.githubusercontent.com/roypadina/NtfyBar/main/docs/screenshots/popup.png)

- No account. Your topics, messages and rules stay on your Mac; update checks against GitHub run only if you allow them, and one anonymous usage report a day can be switched off ([Privacy](https://github.com/roypadina/NtfyBar#privacy)).
- macOS 14 Sonoma or later, Apple Silicon and Intel.
- Not an official ntfy app. See the [FAQ](FAQ).

## Install

```sh
brew install --cask roypadina/tap/ntfybar
```

More in [Installation](Installation).

## Pages

| Page | What is in it |
|---|---|
| [Installation](Installation) | Homebrew, first launch, update, uninstall |
| [Usage](Usage) | Add a topic, send a message, welcome window, menu, history, pause, quiet hours, open at login |
| [Topics and Rules](Topics-and-Rules) | Topic settings, commands, global shortcuts, rules, built-in conditions and actions |
| [The Popup](The-Popup) | What a popup shows, styles, buttons, flood guard |
| [Plugins](Plugins) | Install, enable and manage plugins |
| [Plugin API](Plugin-API) | Short reference for plugin authors |
| [Permissions](Permissions) | macOS permissions and plugin permissions |
| [Self-hosted servers](Self-hosted-servers) | Your own ntfy server, tokens, http and LAN |
| [Troubleshooting](Troubleshooting) | Common problems and logs |
| [FAQ](FAQ) | Short answers |
| [Building from source](Building-from-source) | Build, test, architecture |
| [Feature requests and contributing](Feature-requests-and-contributing) | How to ask, supporters first, PR rules |

Plugin authors: see the [NtfyBar Plugins wiki](https://github.com/roypadina/NtfyBar-Plugins/wiki).

## Support

NtfyBar is free and open source. If it saves you time, a coffee on [Ko-fi](https://ko-fi.com/roypadina) keeps the next one coming. ☕

Once in a while, NtfyBar asks too: a small receipt card a few seconds after you handle a notification, only after it has delivered more than 100 notifications, and at most 3 times a year. "Ask me in 2 weeks" snoozes it, and "Nope, don't ask again" keeps it away until the next major version. It never shows after a high-priority or urgent message, over another NtfyBar popup or while you type, hold a mouse button or have a menu open, and never takes keyboard focus.

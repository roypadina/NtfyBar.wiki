# Usage

## Add a topic

1. Click the bell in the menu bar, then **Settings… › Topics › +**.
2. Give the topic a label. Pick the server. Enter the topic name, the same one you use in the ntfy phone app or in your scripts. **Random** makes an unguessable one.
3. Choose what happens when a message arrives (see [Topics and Rules](Topics-and-Rules)).
4. Press **Save**, then **Send Test Message**.

![Settings, Topics tab](https://raw.githubusercontent.com/roypadina/NtfyBar/main/docs/screenshots/settings-topics.png)

Topic names work like passwords on a public server. Use long random ones.

## Send yourself a message

```sh
curl -H "Title: Backup done" -H "Tags: white_check_mark" -d "3.1 GB, no errors" ntfy.sh/<your topic>
```

Priority and tags work too:

```sh
curl -H "Title: Disk almost full" -H "Priority: urgent" -H "Tags: warning" -d "95% used" ntfy.sh/<your topic>
```

For headers, priorities (1 to 5, or `min` to `urgent`) and tag emoji, see the [ntfy publishing docs](https://docs.ntfy.sh/publish/).

## The menu

The bell shows an unread count. The menu has:

- the connection state
- your recent messages (click one to open its popup)
- **Mark All Read**
- **Pause Notifications**
- **History…**
- **Settings…**, **About NtfyBar**, **Support on Ko-fi**, **Quit**

## History

**History…** lists every message, with a topic filter and search. Double-click a row to show its popup. The context menu has Show Popup, Copy, Open Link and Mark Read. **Clear** removes one topic's history or all of it.

![History window](https://raw.githubusercontent.com/roypadina/NtfyBar/main/docs/screenshots/history.png)

Retention is set per topic in the topic editor.

## Pause

**Pause Notifications** for 15 min, 1 h, or until you resume. While paused, NtfyBar still stores messages but shows no notification or popup, plays no sound and runs no commands.

## Quiet hours

In **Settings › General** set a start and end time (HH:MM) and a maximum priority. Quiet hours cap the priority of everything NtfyBar itself publishes (rules and plugins). Ranges can cross midnight.

## While your Mac sleeps

NtfyBar reconnects automatically and asks the server for what you missed. See the [FAQ](FAQ). Missed messages become one summary notification ("N messages while away") instead of a flood. Rules, popups and commands do not run for them unless you turn on **process missed** for the topic.

## Launch at login

**Settings › General › Launch at login.**

## Settings tabs

General, Topics, Servers, Rules, Plugins, About. For servers see [Self-hosted servers](Self-hosted-servers).

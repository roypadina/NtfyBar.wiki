# Usage

## Add a topic

1. Click the bell in the menu bar, then **Settings… › Topics › +**.
2. Give the topic a label. Pick the server. Enter the topic name, the same one you use in the ntfy phone app or in your scripts. **Random** makes an unguessable one.
3. Set the plan: what you see, how long a popup stays and which sound; switch on **Handle important messages differently** for priority 4 and up (see [Topics and Rules](Topics-and-Rules)).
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

## Welcome window

The first time NtfyBar opens (and after the 1.5 update) a **Welcome** window shows where the bell is, how to add a topic and the **Open at Login** switch, with a first step that opens **Settings › Topics**. Open it again from **Settings › About › Welcome Guide…**.

Opening NtfyBar again while it runs (from Applications or Raycast) opens Settings. If the bell is hidden by the notch or a full menu bar, that is another way in.

## NtfyBar Guide and What's New

**NtfyBar Guide** in the bell's menu (also in **About** and **Settings › General**) opens a short paged tour: the menu, topics, a topic's plan, popups, shortcuts, rules and plugins, and History. It opens by itself once on a fresh install, after the Welcome window. **Skip**, **Esc** or the close button ends it on any page.

After an update that brings new features, a short **What's New** window shows them once. A launch at login opens nothing; instead the bell's menu marks **What's New in NtfyBar** as New until you open it.

## The menu

The bell shows an unread count. The menu has:

- the connection state
- your recent messages (click one to open its popup); **Copy Latest Message** and **Open Latest Link** are at the top of the list
- **Publish…** (see below)
- **Mark All Read**
- **Dismiss All Popups**
- **Pause Notifications**
- **History…**
- **Settings…**, **About NtfyBar**, **NtfyBar Guide**, **What's New in NtfyBar** (once a release has What's New pages), **Support on Ko-fi**, **Quit**

History, Publish, About and Welcome open as normal windows: NtfyBar shows in the Dock and Cmd-Tab while one is open and hides again when the last one closes.

## Shortcuts

Each topic can have three global shortcuts: **Copy latest message**, **Run command on latest message** (copies what your command prints, e.g. a 2FA code) and **Send clipboard to this topic**. Set them in **Settings › Topics › Shortcuts**; no Accessibility permission needed. See [Topics and Rules › Shortcuts](Topics-and-Rules#shortcuts).

## Publish

NtfyBar can send too, not only receive.

- **Send clipboard to this topic** (a per-topic [shortcut](#shortcuts), since 1.9.0; it replaces the menu's Send Clipboard item) sends what you copied: copied files (one message each, up to 20), else a copied picture as `clip.png`, else the text.
- **Publish…** opens a window: topic, title, extra tags, priority, a message and files (**Add…** or drop them from Finder onto the window, not the Message box). The message goes first, then each file as its own message. If a send fails midway, the status says how many went out; sending again repeats those.
- Text up to 4,000 bytes is a normal message; up to 2,000 bytes it also gets a **Copy** button in the ntfy phone app. Longer text is sent byte-exact as the file `clip.txt`. Files over 100 MB are refused before upload.
- Every message carries the sender tag `ntfybar-mac` first, then your tags; the title defaults to the Mac's name. Change them under `publish` in `config.json` (`deviceTag`, `title`). Other devices can use that tag to ignore your messages, and NtfyBar ignores its own messages when they come back.
- A topic your server only lets you read answers "not allowed on this topic".
- Receiving long text: on a topic set to copy or download, a `clip.txt` or `attachment.txt` (plain text up to 1 MB, which is how long text arrives from NtfyBar or the ntfy phone app) is copied and shown as text, not as a file.

## History

**History…** lists every message, with a topic filter and search. Double-click a row to show its popup. The context menu has Show Popup, Copy, Open Link and Mark Read. **Clear** removes one topic's history or all of it.

![History window](https://raw.githubusercontent.com/roypadina/NtfyBar/main/docs/screenshots/history.png)

Retention is set per topic in the topic editor.

## Pause

**Pause Notifications** for 15 min, 1 h, or until you resume. While paused the bell is crossed out. NtfyBar still stores messages but shows no notification or popup, plays no sound and runs no commands.

## Quiet hours for sending

In **Settings › General** set a start and end time (HH:MM) and a maximum priority. Quiet hours cap the priority of everything NtfyBar itself publishes (rules and plugins). Ranges can cross midnight.

Only for messages NtfyBar sends — rules, plugins, Publish and test messages. Incoming messages are not affected: use Pause, or give the topic a quieter plan.

## While your Mac sleeps

NtfyBar reconnects automatically and asks the server for what you missed. See the [FAQ](FAQ). Messages from the last 5 minutes are handled as usual (copied, rules and commands run, popup shown). Older ones become one summary notification ("N messages while away") instead of a flood; rules, popups and commands do not run for them unless you turn on **process missed** for the topic. A message NtfyBar already received once (for example one you cleared from History), and messages a topic received before you added it or switched it on, are summed up too, never handled as live, unless the topic processes missed messages.

## Open at Login

**Settings › General › Open at Login** (or the switch in the Welcome window). It shows the real state of the login item. If macOS needs your approval it offers **Allow in Login Items…**, and a copy that is not in Applications is reported instead of registered. NtfyBar does not add itself to your login items on first launch (installs that already have it keep it).

## Settings tabs

General, Topics, Servers, Rules, Plugins, About. For servers see [Self-hosted servers](Self-hosted-servers).

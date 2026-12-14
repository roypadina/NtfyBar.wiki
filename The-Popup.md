# The Popup

![An NtfyBar popup](https://raw.githubusercontent.com/roypadina/NtfyBar/main/docs/screenshots/popup.png)

A popup is a floating panel that does not steal focus from the app you are typing in. Several at once arrive as one group. A popup shows:

- the topic label and time
- the priority as a colour, an icon and a word
- the title and the message (markdown is rendered; long text is cut with **Show more**)
- the message's tags (as emoji in the title)
- an attachment line (name and size)
- buttons

## Styles

**Settings › General › Popup style** picks a style for each priority. **Preview** shows a sample popup in that style;
its buttons only close it. **Restore Defaults** brings back the default.

| Style | Looks like | Default for |
|---|---|---|
| **Thread** | one panel of chat bubbles for every topic, grouped by topic, newest first; × dismisses them all; a long Thread scrolls | min, low and default |
| **Hairline** | a flat card, always open | high and urgent |
| **Capsule** | a one-line pill with the filled button and **…**; opens when you point at or click it | — |
| **Island** | a dark tab under the menu bar with the title; opens when you point at or click it | — |

Popups without a priority, like a plugin's or the flood notice, follow their colour: warning counts as High,
critical as Urgent. Every style shows the priority as an icon and a word, never by colour alone, and honours
Increase Contrast, Reduce Transparency and Reduce Motion. VoiceOver announces each new popup.

![The Thread: two topics in one panel](https://raw.githubusercontent.com/roypadina/NtfyBar/main/docs/screenshots/thread.png)

## Several popups at once: one group

A single popup shows in its own style. When several popups would be on screen together, they
arrive as **one group**: one panel with a header ("4 messages · 1 urgent"), one row per message, newest
first, at most five rows plus **+N more** (opens History). Thread messages sit below the rows as bubbles.

- **Click a row** to open its message and buttons; clicking another row closes the one you opened. Urgent rows
  start open and close only when you click them. A closed row keeps its main button and **…** for the rest.
- **Dismiss All** in the header dismisses every message (also the rows under **+N more**); every row has its own ✕ that dismisses just that message without opening it, and dismissing the last row closes the group.
- **Messages in a group** (Settings › General › Popup style): **Click to expand** (default) or **Always expanded**.
- Pointing at the group never changes its size. It keeps its place and only grows or shrinks downward, so popups
  never move each other.

![A group of three messages with Dismiss All in the header and a ✕ on every row](https://raw.githubusercontent.com/roypadina/NtfyBar/main/docs/screenshots/group.png)

## Behaviour

- **Timeout.** Set in the topic's plan (Close the popup after; important messages can have their own): Stays, 5 s … 5 min. The countdown pauses while the pointer is over it. *Stays* means it stays until dismissed. In a group each row has its own countdown. The Thread starts its countdown again with each new message and uses the longest timeout of its messages; one message set to Stays keeps the whole Thread.
- **Level.** Floating (above your windows) or over full-screen apps.
- **Position.** Top centre or top right.
- **Group.** One panel for every topic, placed by the first popup's position; a second popup joins it (see above). A tall group scrolls under its header.
- **Sound.** Set in the topic's plan (important messages can have their own); plays with the popup or the notification.

A topic can use a plugin card instead of this popup (Settings › Topics › Popup › Style), for example Alert Card. The card's own parameters decide its timing and look; the sound still comes from the plan.

## Buttons

| Button | What it does |
|---|---|
| Copy file, Download, Open folder | shown when the message has an attachment. Download saves it to `~/Downloads/NtfyBar` (a name that exists gets ` (2)`); Copy file downloads it if needed and puts it on the clipboard: images paste as a picture, other files paste as a file in Finder. Open folder selects the saved file in Finder, or opens `~/Downloads/NtfyBar` if it has not been saved. The server's sign-in goes only to that server, never to external attachment links. |
| Buttons from the message | `view` actions open a link (shown with ↗), `http` actions send a request (shown with ⇄). Hover to see the target host. |
| Copy | copies the message |
| Open | opens the message's click URL (http/https only) |
| Dismiss | closes the popup |
| Rule button | the one optional extra button from a **Show popup** rule action |
| Plugin buttons | up to three, from a plugin popup |

Buttons that come from the message are written by the sender. They never get the filled button. ntfy's Android `broadcast` actions do not apply on a Mac and are hidden. If there are too many buttons, extra ones go into a **More** menu.

Pressing a link button or Open marks the message read. A failed `http` button shows "Failed ✗".

## No keyboard shortcuts

Since 1.11.0 popups have no keyboard shortcuts: use their buttons, or **Dismiss All Popups** in the bell's menu.

## Flood guard

More than 5 live messages on one topic within 10 seconds count as a burst. Further notifications and popups collapse into one notice ("Lots of messages") and one counting popup with an **Open History** button, until the burst ends.

Pausing and quiet hours are described in [Usage](Usage).

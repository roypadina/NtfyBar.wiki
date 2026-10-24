# Topics and Rules

## What a topic can do

Per topic, pick any combination:

- macOS notification
- NtfyBar popup (see [The Popup](The-Popup))
- copy the message to the clipboard
- download the message's attachment to `~/Downloads/NtfyBar`, and optionally copy that file to the clipboard (text first, the file a second later; files over 100 MB are skipped)
- run your own shell command

Other topic options: label, server, popup settings, process missed messages, history retention.

## Commands

A topic (or a rule) can run a shell command with `/bin/zsh` in your home folder. The message is never pasted into the command. It arrives in environment variables and on stdin.

| Variable | Contains |
|---|---|
| `NTFY_MESSAGE`, `NTFY_TITLE` | message text and title |
| `NTFY_PRIORITY`, `NTFY_TAGS`, `NTFY_CLICK` | priority 1 to 5, comma-separated tags, click URL |
| `NTFY_ID`, `NTFY_TIME`, `NTFY_JSON` | message id, unix time, the full message JSON |
| `NTFY_TOPIC`, `NTFY_TOPIC_LABEL` | the topic name and your label |

```sh
say "$NTFY_TITLE"                                  # speak the title
jq -r .message <<< "$NTFY_JSON" >> ~/ntfy.log      # append the text to a log
```

Rules for safe commands:

- Always quote the variables.
- Never paste them into code another interpreter runs (`eval`, `sh -c "…$NTFY_MESSAGE…"`, `osascript -e "…"`). Anyone who can post to your topic controls that text.
- Commands time out after 30 s by default and run one at a time per topic.
- On timeout NtfyBar stops the shell, not any background processes it started.

## Rules

![Settings, Rules tab](https://raw.githubusercontent.com/roypadina/NtfyBar/main/docs/screenshots/settings-rules.png)

**Settings › Rules.** Every enabled rule whose conditions match runs, top to bottom. A rule can:

- be limited to some topics (empty means any topic)
- match **all** or **any** of its conditions
- skip the topic's own notification and popup (**Skip topic defaults**)

A rule with no conditions never matches. Messages that arrive while you were away do not run rules unless the topic processes missed messages. Rules live in `rules.json`; **Edit rules file…** opens it.

### Built-in conditions

| Name | Matches when |
|---|---|
| Priority | priority `>=`, `==` or `<=` a value (1 to 5) |
| Title contains | case-insensitive text in the title |
| Title matches regex | regular expression on the title |
| Message contains | case-insensitive text in the body |
| Message matches regex | regular expression on the body |
| Has tag | the message carries a tag |
| Has click URL | the message has a click URL |
| Has attachment | the message has an attachment |
| Message is JSON | the body is a JSON object or array |

Regex runs on the first 8 KB of text with a time limit. A pattern that takes too long counts as no match and is logged.

### Built-in actions

| Name | Does |
|---|---|
| Show notification | posts a macOS notification |
| Show popup | shows the popup, with optional timeout, level, position and one extra button |
| Copy to clipboard | copies the message, title, click URL, JSON or a template |
| Run command | runs a shell command (same rules as above), with timeout and notify-on-failure |
| Open click URL | opens the message's click URL (http/https only) |
| Open URL | opens a URL built from a template (http/https only) |
| Publish message | publishes to one of your topics, from templates |
| Run Shortcut | runs a macOS Shortcut with the message as input |
| Play sound | plays a system sound (for example Glass, Basso, Ping) |
| Skip topic defaults | suppresses the topic's own notification, popup, copy and command |

### Templates

Template fields accept `{title}`, `{message}`, `{priority}`, `{tags}`, `{click}`, `{topicLabel}`, `{id}` and `{time}`. In URL templates the values are URL-encoded.

Example: an **Open URL** action with `https://example.com/search?q={title}`.

### Plugins in rules

Plugins add their own conditions and actions to the same lists, shown as "Plugin name › Provider". See [Plugins](Plugins).

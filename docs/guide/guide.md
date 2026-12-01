# Chattler User Guide

*For Chattler 1.7 · Windows 10 and 11*

Chattler is a fast, modern Twitch chat client for Windows. Watch and take part in many Twitch chats at once, see 7TV, BetterTTV and FrankerFaceZ emotes, and - if you're a moderator - keep busy chats clean with one-click tools, AutoMod in the chat, a live staff history and per-user monitoring.

---

## Contents

1. [At a glance](#at-a-glance)
2. [Install and log in](#install-and-log-in)
3. [A tour of the window](#a-tour-of-the-window)
4. [Tutorial: your first 10 minutes](#tutorial-your-first-10-minutes)
5. [Chatting](#chatting)
6. [Channel points](#channel-points)
7. [Emotes and badges](#emotes-and-badges)
8. [Highlights and alerts](#highlights-and-alerts)
9. [User cards](#user-cards)
10. [Moderation](#moderation)
11. [AutoMod](#automod)
12. [Window options](#window-options)
13. [Just for one channel](#just-for-one-channel)
14. [Settings reference](#settings-reference)
15. [Keyboard shortcuts and mouse tricks](#keyboard-shortcuts-and-mouse-tricks)
16. [Updates](#updates)
17. [Privacy](#privacy)
18. [Troubleshooting and FAQ](#troubleshooting-and-faq)

---

## At a glance

| Area | What you get |
|---|---|
| **Layout** | Tabs, each holding one or more side-by-side chats ("splits"). Resize splits, drag them around, reorder tabs, and put tabs along the top or down the left. |
| **Chat** | Live chat with recent history, replies, first-time-chatter highlights, sub and raid notices, deleted-message handling, clickable links and search. Stays smooth in chats with thousands of people. |
| **Channel points** | Redemptions show up in chat. In your own channel you see the reward name and cost. |
| **Emotes** | Twitch emotes plus 7TV, BetterTTV and FrankerFaceZ (each can be switched off), including zero-width emotes that stack. Emote picker and Tab completion. |
| **Live info** | Each chat shows live status, viewers, uptime, game and title. Tabs show a green dot when someone in them is live. |
| **Highlights** | Your name plus your own list of words, with a ding, a coloured bar, taskbar flashing and desktop notifications - each one optional. |
| **User cards** | Click any name: profile, their recent messages, pin, move and resize the card, monitor them with a colour, and (for mods) moderation and staff history. |
| **Moderation** | One-click delete, timeout and ban on every line (with Undo), timeout lines that say which mod did it, chat pauses while you hover, chat modes, slash commands, **Staff history** and **Monitor user**. |
| **AutoMod** | Held messages appear right in the chat with **Allow** and **Deny**, the reason they were held, and the flagged words underlined. |
| **Suspicious users** | Likely ban evaders and monitored people stand out in red; restricted people’s hidden messages are shown to moderators. |
| **Window** | Background-only transparency, a pin that locks the window in place and keeps it on top, and three themes. |
| **Updates** | Installs updates by itself. |

---

## Install and log in

### Install

1. Go to **[chattler.net](https://chattler.net/#download)** and click **Download**.
2. Run **Chattler-Setup.exe**.
3. Windows may say **"Windows protected your PC"** because the installer isn't code-signed. Click **More info → Run anyway**.
4. Chattler installs for your Windows account only (no admin needed) and opens. From then on, find **Chattler** in your Start Menu.
5. A new install starts with **every switch in Settings off** - no sounds, no notifications, no third-party emotes, no plugins. Open **Settings** (the cog, or Ctrl+,) and turn on what you want. The [Settings reference](#settings-reference) lists the lot.

### Log in

Chattler starts on a **Welcome to Chattler** screen.

1. Click **Log in with Twitch**.
2. Your browser opens Twitch with a code already filled in. Click **Authorize**. (If Twitch asks for the code, Chattler shows it.)
3. That's it - Chattler opens.

You only log in once; Chattler renews your login in the background. To switch accounts, use **Settings → Account → Log out**.

---

## A tour of the window

```
┌───────────────────────────────────────────────────────────────────────────┐
│ ≡  [Tab A] [Tab B • ] +                  ● you          - ▢ ✕            │  ← title bar
│ 📌 Pin 🛡 Mod actions ★ Subs 🔔 Highlights 🎥 Streamer                ⚙ │  ← toolbar
├───────────────────────────────────┬───────────────────────────────────────┤
│ (◉) Channel LIVE 1,514 watching · 2h 14m │ (◉) Other channel  Offline     │  ← split headers
│ Game · Title…               🔨🛡🔍⊞✕│                          🔍 ⊞ ✕       │
│ Followers only · 10m              │                                       │  ← chat modes
│ 🗑 10m 🔨 20:53 name: message      │ 20:53 name: message                   │  ← chat
│ …                                 │ …                                     │
│ [ Send a message…            ☺ ] │ [ Send a message…              ☺ ]    │  ← message box
│ ◔ 1,240 msgs/min    Chattler 1.0  │ ◔ 12 msgs/min        Chattler 1.0     │  ← meter, version
└───────────────────────────────────┴───────────────────────────────────────┘
```

**Title bar, left to right**

- **Logo**, **tabs** and **+** (new tab) - unless you've moved tabs to the left.
- **Restart to update** - appears when a new version has downloaded.
- **Connection dot** - green when connected (hover for details).
- **Your account** - your Twitch avatar and name.

**Toolbar, the row below the tabs**

- **📌 Pin** - lock the window in place and keep it on top.
- **🛡 Mod actions** - opens the [Mod actions](#mod-actions) panel under the chat.
- **★ Subs** - opens the [Subs window](#subs).
- **🔔 Highlights** - opens the [Highlights window](#highlights-window).
- **💬 Mod chat** - opens the [Mod chat](#mod-chat) panel for the channel you moderate, with a count of anything unread.
- **💬 Whispers** - opens the [Whispers panel](#whispers), with a count of anything unread.
- **🎥 Streamer** - [Streamer mode](#streamer-mode-in-the-toolbar): hides your name and login codes, and silences sounds and notifications.
- **⚙ Settings**.

**Chat meter, under each message box**

Roughly how many messages a minute that chat is getting. Each chat has its own, so with splits you can see at a glance which one is moving. It refreshes every 5 seconds, turns amber when a chat is busy (300+ a minute) and red when it's flooding (1,500+).

On the right of the same line is the **version you're on**, like *Chattler 1.13.3*. Handy when you're reporting something. Chattler updates itself, so this should match the newest version on the website within about half an hour of a release.

**Tabs** show a **green dot** if someone in the tab is live, the tab name, a **purple dot** for unread messages (red if you were highlighted), and **×** to close.

**Each chat ("split")** has a header with the avatar (red ring when live), name, **LIVE** badge, viewers, uptime, game and title, plus these buttons:

| Button | What it does |
|---|---|
| 🔨 | Show or hide the moderation buttons in this chat *(mods only)* |
| 🛡 | Chat modes panel *(mods only)* |
| ⚙ | [Settings for this channel](#just-for-one-channel) - its own highlight words and quick buttons. It turns the accent colour while that channel has any |
| 🔍 | Search this chat (Ctrl+F) |
| ⊞ | Add another split next to this one (Ctrl+K) |
| ✕ | Close this split (Ctrl+W) |

Below the header, small grey chips show active **chat modes** (Emote only, Subscribers only, Unique chat, Slow mode, Followers only).

---

## Tutorial: your first 10 minutes

### Step 1 - Open a chat
On first launch Chattler asks for a channel. Type a Twitch name or paste a `twitch.tv/...` link and press **Enter**. Recent messages load straight away, then live chat continues below the **"Earlier messages above"** line.

### Step 2 - Put two chats side by side
Click **⊞** in the chat's header (or press **Ctrl+K**) and enter another channel. Drag the thin line between the chats to resize them; **double-click** it to make them equal again.

### Step 3 - Make a second tab
Press **Ctrl+T** (or click **+**) and enter a channel. Switch tabs by clicking them, with **Ctrl+Tab**, or with **Ctrl+1…9**.

### Step 4 - Organise your tabs
- **Rename** a tab: double-click it, type, press **Enter** (Esc cancels; clear it to go back to the automatic name).
- **Reorder**: drag a tab - a mint line shows where it'll land. Or press **Ctrl+Shift+PageUp / PageDown**.
- **Move a chat to another tab**: drag the chat's header onto the tab.
- **Close**: the tab's **×**, or middle-click it.
- **Prefer tabs down the side?** Settings → Appearance → **Tab position → Left**.

### Step 5 - Chat
Click the message box at the bottom of a chat, type, and press **Enter**. Try:
- Typing `:Kapp` then **Tab** to complete an emote.
- Typing `@` and part of a name, then **Tab**, to mention someone.
- Clicking **☺** for the emote picker.
- Hovering a message and clicking **↩** to reply to it.

### Step 6 - Get to know someone
Click any **username** to open their **user card**: their profile and what they've said this session. Click the **pin** to keep the card open, drag it by its header, and resize it from the bottom-right corner.

### Step 7 - Set up highlights
Settings → **Highlights**: add words you care about (for example `giveaway` or your nickname), then turn on how you want to hear about them - a coloured bar, a ding and, while Chattler isn't the window you are looking at, a taskbar flash and a desktop notification. They all start off.

### Step 8 - Make it yours
Settings → **Appearance**: theme (eight of them, Daylight through Midnight), text size, message spacing, timestamps, badges, background transparency and tab position. Everything applies instantly and is remembered.

---

## Chatting

### Sending messages
- **Enter** sends; the box grows for long messages. A counter appears near Twitch's 500-character limit.
- **/me text** sends an action message in your name colour.
- **Replies**: hover a message → **↩ Reply**. A "Replying to …" bar appears; **Esc** or **✕** cancels.
- **Sent-message history**: **↑ / ↓** in an empty box recalls what you sent.
- **Sending the same message twice**: Twitch normally blocks identical messages within 30 seconds; Chattler quietly makes the second one different so it goes through.

### Completion
- **Tab** completes the word you're typing: emotes (Twitch emotes you've seen, 7TV, BTTV, FFZ) and names of people in the chat. Use **↑ / ↓** to choose and **Tab / Enter** to accept.
- Start a word with **`:`** for emotes only, or **`@`** for people only.

### Reading chat
- **Recent history** (up to 150 messages) loads when you open a chat. Older lines are slightly dimmed.
- **Replies** show a small "Replying to @name: …" line above. Clicking that name opens their user card.
- **First-time chatters** get a green bar and a label.
- **Sub, resub, gift and raid notices** and **announcements** appear as highlighted cards.
- **Deleted messages and timed-out users** are greyed out and struck through (or hidden - see Settings).
- **Who deleted it** is shown after the struck-through text (*deleted by Ottertail*), and the name opens their user card. Twitch's own notice doesn't say who, so this comes from the moderation feed - which means it appears in channels you moderate, and only for single deleted messages. When a timeout or ban sweeps someone's lines away, the "was timed out by …" line below says who.
- **Links** are clickable and open in your browser.
- **Hover actions** on any message: Reply, Mention, Copy.

### Busy chats
Chattler is built for huge, fast chats: messages are batched and only drawn when they're on screen, so scrolling stays smooth even with thousands of people chatting.

### Scrolling and search
- Scrolling up stops chat from jumping; a **"More messages below"** button takes you back down. Chattler only stops following the chat when *you* scroll up, so floods of messages don't knock it off the bottom.
- **Ctrl+F** opens a filter box for the focused chat - type text or a username to show only matching lines. **Esc** closes it.
- `/clear` (for non-mods) clears the chat on your screen only.

---

## Channel points

Channel point redemptions appear in the chat.

**In any channel**, messages sent with channel points get a small label:

| Label | Meaning |
|---|---|
| **Highlighted with channel points** | "Highlight my message" |
| **Sent in sub-only mode with channel points** | "Send a message in sub-only mode" |
| **Gigantified an emote** | "Gigantify an emote" |
| **Sent an animated message** | "Send an animated message" |
| **Redeemed a channel points reward** | A custom reward that came with a message |

**In your own channel** (when you're the broadcaster), Chattler also receives Twitch's full redemption feed, so you see **the reward's name and cost** - for example *"Redeemed Hydrate! · 500 points"* - including rewards that don't come with a chat message, and automatic rewards like **Unlock a Random Sub Emote** or **On-Screen Celebration**. (Twitch only shares reward names with the broadcaster.)

---

## Emotes and badges

- **Twitch emotes** always show.
- **7TV, BetterTTV and FrankerFaceZ** emotes load for each channel plus their global sets. **Zero-width emotes** stack on top of the emote before them, like on the web.
- **Hover any emote** to see it large, with its name and where it's from.
- **Emote picker (☺)**: all emotes for the chat grouped by provider, with search.
- **Turning providers off**: Settings → **Third-party emotes** → switch off 7TV, BetterTTV or FrankerFaceZ. Their emote names then show as plain text. Switching back on is instant.
- **Badges** (moderator, VIP, subscriber and so on) show before names; hover for their title. They can be hidden in Settings.

---

## Highlights and alerts

**Settings → Highlights**

- **Highlight words**: type a word and press **Add** (or Enter). Each word appears as a chip; click **×** to remove it. Matching ignores capitals. Adding or removing one changes the lines already on screen too, in every chat, not only the messages that follow.
- **Your username** is always highlighted when someone mentions you, and replies to you count too.
- **Just for one channel**: the **⚙** on a chat's header adds words that only highlight there. They work alongside the ones here, not instead of them - see [Just for one channel](#just-for-one-channel).

When a highlight arrives - each of these can be switched on or off:

| Option | What it does |
|---|---|
| **Ding sound** | A soft two-note chime (at most once per second). **Test** plays it. |
| **Highlighted in chat** | A coloured bar behind the message. |
| **Flash taskbar** | Chattler's taskbar button flashes until you switch to it (only when you're not already looking at Chattler). |
| **Desktop notification** | A Windows notification (only when Chattler isn't focused). |

---

## User cards

Click any **username** (or an `@mention`) to open their card.

**What's on it**
- Avatar, display name, when their account was created, follower count and bio.
- **Subscribed: Yes** (in green, with the months in brackets) or **Subscribed: No** (in red), read straight off the subscriber badge Twitch attaches to their most recent message in this chat. It needs no permissions and works in every channel, and the months are Twitch’s own figure. If that message was more than an hour ago the card says how old the answer is - “Subscribed: Yes (14 months) · 3h ago” - and for someone never seen in this chat it says **not known** rather than nothing at all.
- In a **quiet or offline channel** nobody is talking, so there are no badges to read. Turn on **Settings → Chat → Load recent messages on join** and Chattler reads the last couple of hours when it joins, which is usually enough to answer for the regulars.
- **Following since** - when they started following this channel, with how long ago that is, right under the joined line. *Mods only*: Twitch tells a channel's moderators and its broadcaster, nobody else, so the line is left out in channels you do not moderate rather than guessing. It says **Not following** when they never have.
- **Monitor user** - see [Monitor user](#monitor-user).
- **Recent messages** - their last 15 lines in this chat, with deleted ones struck through. A pinned card keeps up as they talk, still showing the newest 15.
- **Staff history** tab - *mods only*. Everything Chattler has recorded about them in this channel, kept on this PC and added to every time you run it, plus whatever your mod team's copies of Chattler have shared. See [Staff history](#staff-history).
- **Moderate** panel - *mods only*.
- **Whisper**, **Mention**, **View on Twitch**.
- **Twitch usercard** - opens Twitch's own card for that person in this channel, in your browser. It holds the history Twitch keeps: their messages and the bans and timeouts from before you were watching, which Chattler cannot see. Moderators get the moderation part of it; anyone can see the rest.

**Moving and resizing**
- **Drag the card by its header** to put it anywhere in the window.
- **Resize it** from the bottom-right corner. Chattler remembers the size for the next card you open.
- Cards always stay on screen, even if you shrink the window.

**Popping a card out of the window**
- **Drag a card past the edge of Chattler's window** and let go, or click its **pop-out** button (the square with an arrow, next to the pin). The card becomes its own small window you can put **anywhere on your screen** - beside Chattler, over a game, or on another monitor.
- Move it by dragging its header, and resize it from its edges.
- It's the same live card: new messages, moderation buttons, Staff history and Monitor user all keep working. It's always pinned.
- It stays above Chattler, and above games too when the main window is pinned (📌 in the toolbar).
- Close it with its **×**. Popped-out cards close when Chattler closes.

**Pinning a card** (the pin in the card's top-right corner)
- The card stays open and doesn't close when you click elsewhere. Pin as many as you like.
- It keeps **adding that person's new messages live**, plus their timeouts and bans, and greys out deleted lines.
- Close it with its **×**. Clicking the same name again flashes the pinned card instead of opening a copy.

---

## Moderation

### Who gets the tools
Lead moderators count as moderators everywhere in Chattler, so the mod tools, Staff history and mod chat all work the same for them.

Moderator tools appear **only in channels where you're a moderator or the broadcaster**. In any other channel you see no mod buttons at all.

Messages from **other moderators and the broadcaster** never get mod buttons, and a small shield sits where the buttons would be to say why. This is Twitch's rule, not Chattler's: their API refuses a moderator's delete with *"You may not delete another moderator's messages"*, and the same goes for the broadcaster. Their messages become deletable (for 6 hours, as with anyone) once they're no longer a moderator of the channel.

### Quick buttons on every message
Each line starts with a small, fixed column of buttons, so they never move under your mouse:

| Default button | Action |
|---|---|
| 🗑 | Delete that message |
| **10m** | Time the person out for 10 minutes |
| 🔨 | Ban the person |

Build the row yourself in **Settings → Moderation → Quick buttons on each message**:

- **Delete message** and **Ban** are either on the row or not - click to turn each on or off.
- **The timeouts are yours**: type a length and press Enter. Plain numbers are seconds, and `45`, `10m`, `1h30m`, `2d` all work. Each one becomes a chip; click its **×** to drop it.
- They sort themselves - Delete first, then the timeouts shortest to longest, then Ban - so the row stays in a sensible order however you add them.
- Room for eight buttons, and two weeks is the longest Twitch allows.

A **1s** button is the purge: it clears what someone has said without really timing them out.

A single channel can have a different set: open **⚙** on its header and pick there. See [Just for one channel](#just-for-one-channel).

**Undo**: after a timeout or ban, a notification with **Undo** appears for a few seconds, and the "was timed out" line in chat also gets an **Undo** button.

**Hide the buttons in one chat**: click **🔨** in that chat's header. It only affects that chat and is remembered.

### Who timed them out
Timeout and ban lines say **which moderator did it, and why** - for example *"spambot3000 was timed out for 10m by **Ottertail**. Reason: link spam"*. This comes from Twitch's moderation feed (the same one that powers Staff history), so it works in channels you moderate.

Chat also says when one is **lifted**: *"grumbleweed's timeout was removed by **Ottertail**"*, or *"sneaky was unbanned by **Ottertail**"*. Twitch sends nothing to chat when this happens, so these lines come from the same feed, and the **Undo** button on the original line disappears once there is nothing left to undo.

### Pause while hovering
With **Pause chat while hovering** on, chat stops moving while your mouse is over it, so the line you're aiming at stays put. A small pill shows how many messages are waiting.

**Settings -> Moderation -> Pause for** decides how long it holds:

| Setting | What happens |
| --- | --- |
| **While hovering** | Chat stays still the whole time your pointer is over it, and catches up when you move away. |
| **2 seconds** | Chat holds for two seconds, then catches up and keeps scrolling, even with your pointer still there. |
| **5 seconds** | The same, with five seconds to work with. |

With a time set, move the pointer away and back to pause again. The timer runs from when your pointer arrives, not from when it last moved, so a chat you are resting the mouse on never stays frozen.

### Making a fast chat easier to read
Three settings under **Settings → Appearance**, all off or normal until you turn them on:

- **Message spacing: Compact / Normal / Roomy.** Roomy gives each line more room, which makes it easier to follow one line as it moves.
- **Row stripes.** A faint background on every other line, so one message can be told from the next at a glance.
- **Collapse repeats.** The same line said over and over folds into one row with a count, like **W CUP ×12**. Click the count to open it back into the real messages. Mentions, replies, first messages, redemptions and flagged users are never folded, and a folded run opens by itself if one of the messages in it is deleted or its sender is timed out. It saves reading, not processing power: the speed is the same either way.
- **Smooth scrolling.** New messages glide into place instead of jumping. Above **120 messages a minute** Chattler goes back to jumping by itself, because at that pace gliding means the text never stands still.

Also worth trying: a larger **chat text size**, and [Pause while hovering](#pause-while-hovering) set to 2 or 5 seconds.

### Chat modes (🛡 in the chat header)
Toggle **Emote only**, **Subscribers only** and **Unique chat**; choose **Slow mode** (3s-2m) and **Followers only** (any follower up to 1 month). It always shows the channel's real current setting. **Clear chat for everyone** needs a second click to confirm.

### Slash commands

| Command | Effect |
|---|---|
| `/ban user [reason]` | Ban |
| `/unban user` · `/untimeout user` | Lift a ban or timeout |
| `/timeout user [duration] [reason]` | Timeout - durations like `30s`, `10m`, `1h30m`, `1d`, `2w` (default 10m, max 2 weeks) |
| `/purge user` | 1-second timeout to clear their messages |
| `/warn user reason` | Send a Twitch warning |
| `/clear` | Clear chat for everyone |
| `/slow [3-120]` · `/slowoff` | Slow mode |
| `/followers [duration]` · `/followersoff` | Followers-only (for example `10m`, `1d`) |
| `/emoteonly` · `/emoteonlyoff` | Emote-only |
| `/subscribers` · `/subscribersoff` | Subscribers-only |
| `/uniquechat` · `/uniquechatoff` | Unique chat |

Invalid values show the correct usage instead of guessing.

### The Moderate panel (user card)
**1s**, **1m**, **5m**, **30m**, **1d** and **1w** timeouts, in one row of small buttons the size of the ones on a message; **Ban**, **Unban** and **Warn**; and an optional **reason** box (required for warnings). **1s** is the purge - a one second timeout, which clears what someone has said without really timing them out.

For lengths of your own, set the [quick buttons on each message](#quick-buttons-on-every-message), which take any length you type and can differ [per channel](#just-for-one-channel).

### Staff history
In channels you moderate, user cards have a **Staff history** tab that records **who did what, and when**:

- **Banned**, **Timed out · 10m**, **Unbanned**, **Timeout removed**, **Message deleted** (with the deleted text), **Warned** (with rules cited), **Made VIP / VIP removed**, **Made moderator / Moderator removed**.
- Each entry shows the **moderator**, the **reason**, and the full **date and time** - plus a note if it happened in a partner channel during Shared Chat.
- A summary at the top shows where they stand now (for example **"Timed out until 20:42 - by Nightbot"** or **"Banned"**) and totals (*2 timeouts · 1 deleted message · 1 warning*).
- It updates live while the card is open; a green dot shows it's recording.

Where the history comes from:
- **Your PC:** Chattler listens to Twitch's moderation feed while it's running and saves every action, so history builds up over time. It's kept by Twitch account, so someone changing their name keeps their history, and up to 200 entries are kept per person.
- **Your mod team:** every moderator using Chattler shares the actions they see, so the card shows the whole team's history for that person - including things that happened while you were offline. A line at the top says how many entries came from other moderators. Only moderators of that channel can see it.
- **Unban requests:** every unban request the person has made in that channel, what they wrote, and whether a moderator approved or denied it (with the reply).
- **Your own channel:** Twitch confirms whether they're banned or timed out right now, and a waiting unban request is shown at the top.

Twitch doesn't let apps download a channel's full moderation history, so actions from before anyone on the team used Chattler can't be shown.

### Mod actions
Click **Mod actions** in the toolbar to open a panel under the chat listing **every moderator action** in the channels you moderate, newest first, as they happen: timeouts and bans (with duration and reason), deleted messages (with the text), warnings, unbans, VIP and mod changes, chat mode changes, blocked terms and raids.

**Blocked and permitted terms** are recorded here whichever way they go - added or removed, by you or by anyone else on the team, with the words themselves. Nothing in the chat says a term changed, since it happens away from the chat, so turn on **Settings -> AutoMod (moderators) -> Blocked terms in chat** if you would rather see it there too: *Blocked term added: "freegiftcards.example" by Ottertail.*

- It sits **under the chat**, which keeps its full width. Open Subs or Highlights as well and they share the space side by side. Drag a panel by its name to reorder them, and see [Where the panels go](#where-the-panels-go) to stack them down the right instead.
- **Pop out** with the arrow in its header to move it into a window of its own - put it on another monitor, resize it from its edges, and **pin** it on top of everything. Close that window and it comes back under the chat.
- Click the button in the toolbar again to put the panel away.
- **It shows the chat you are reading**, and its header says which one. Click another chat and the panel moves with you - there is no channel to pick, so nothing from one channel is ever mistaken for another.
- Click a name to open that person's user card.
- It also lists **shoutouts**, **AutoMod approvals and denials** (“Ottertail approved a held message from grumbleweed”) and **suspicious-user changes**.
- It opens with recent history from your PC **and from your mod team** - actions other moderators’ Chattler recorded while yours was closed (last 7 days) - then fills in live.
- If a channel you moderate isn’t being recorded, a warning at the top names it, so you know its actions can’t appear.
- It works for channels you moderate that are open in Chattler (with Staff history permissions). Twitch doesn’t let apps read its own mod log, so anything from before anyone on the team ran Chattler isn’t available.

### Polls and predictions
Turn on **Settings -> Moderation -> Polls and predictions**, then type them in the message box like any other moderation command.

```
/prediction --title "Do they clear it without dying?" --duration 5m --choice "Flawless" --choice "Not a chance"
/lockprediction                      stop the betting
/comprediction --choice "Flawless"   pay that side out
/cancelprediction                    give everyone their points back

/poll --title "Run it back?" --duration 2m --choice "Yes" --choice "No"
/endpoll                             finish it now
```

- **`--duration`** takes `90`, `90s` or `5m`, and can be left out: a minute for a poll, ninety seconds for a prediction. Twitch allows 15 seconds to 30 minutes for a poll, and 30 seconds to 30 minutes for a prediction.
- **`--choice`** repeats - two to five for a poll, two to ten for a prediction. Quotes are only needed when the words have spaces in them.
- The last three act on whatever is running, so they need nothing else. **`/comprediction`** takes the winning side by name; get the name wrong and Chattler lists the real ones.
- Each one says what happened: *"Prediction started in emberlark"*, *"Paid out Flawless"*. Paying out cannot be undone, which is Twitch's rule, so be sure before you press enter.
- Viewers still vote and spend their points **on Twitch** - no app can do that part, for anybody.

### Letting your moderators run polls
Twitch takes a poll or a prediction only from the channel's own account, so your moderators cannot run one for you however you set them up. **Settings -> Moderation -> Let my mods run polls and predictions** fixes that, once.

- It is a **separate Twitch login** that grants exactly two permissions - polls and predictions - and nothing else. Your normal Chattler login is untouched.
- That permission is kept by **Chattler's server**, not on your PC, which is what lets it work when your Chattler is closed.
- Anyone **Twitch** calls a moderator of your channel can then start, end, lock, pay out or refund - including spending your viewers' channel points on a prediction. Think about that before turning it on.
- **Every one is recorded** with the moderator's name and what they asked for, listed under the button.
- **Disconnect whenever you like**, from the same place, or revoke Chattler on [Twitch's Connections page](https://www.twitch.tv/settings/connections). Either stops it immediately.

### Mod chat
Click **Mod chat** for a room shared by the people who moderate that channel - somewhere to say "I'm watching this one" without it going out to chat.

- **Only moderators of that channel can get in**, and Twitch decides who they are: Chattler asks Twitch whether you moderate the channel, and the room opens only if the answer is yes. Nobody hands out an invite, and there is nothing to join.
- **The broadcaster is in it too.** It is their channel, so treat it as a team room rather than a place to talk about the streamer.
- **Badges say who is who**: the broadcaster, a **lead moderator** (Twitch's role for mods who can add and remove other mods), and a moderator. The broadcaster is certain - it is their channel - and so is being a moderator, which Twitch is asked directly. The lead badge is the one Twitch put on that person in this channel, read from their own account; Twitch gives apps no way to ask about somebody else's, so that is where it comes from. Everyone in the room is a confirmed moderator either way.
- **It is always the chat you are reading.** One room per channel, and the panel follows whichever chat you are in - its header says which one, and so does the message box. There is nothing to pick, so a message cannot land in the wrong team’s room. Click another chat and the panel moves with you; the toolbar button carries a count of anything unread anywhere.
- In a chat you do not moderate the panel says so and the box is greyed out.
- It arrives through **Chattler's own server**, not Twitch. Nothing said here appears in chat, in your Twitch whispers, or anywhere on Twitch.
- Messages are kept for **48 hours** so someone coming on shift can catch up, then they are deleted. The room holds the last 500.
- **Streamer mode hides it**, since what the team says to each other is not for a stream.
- It is **off until you turn it on**: Settings -> Moderation -> **Mod chat**.
- A line that could not be sent says so and is sent again by itself; it never disappears quietly.

### Subs
Click **Subs** in the toolbar for a panel under the chat listing **every subscription, resub, gift and Prime upgrade** in your open chats, newest at the bottom. Sub notices keep appearing in chat as usual - this is an extra place to watch them all together.

- Lines read like “MintyMoss subscribed with Prime”, “Quillfeather resubscribed at Tier 1 - 14 months, 5 month streak”, “BytePilot gifted a Tier 1 sub to lanternjay” and “Ottertail gifted 10 Tier 2 subs to the channel”, with anything the subscriber wrote quoted underneath.
- The header counts this session’s subs and gifted subs.
- Like Mod actions: it sits under the chat, pops out into its own window from the arrow in its header, shows the chat you are reading, and a name opens that person’s user card.
- It works in **every chat you have open**, not only channels you moderate, and needs no extra permissions.

### Monitor user
Tick **Monitor user** on someone's card and pick a colour. All their messages in **that channel** get a tint and a coloured bar, so you can spot them instantly in a busy chat - including lines already on screen. Manage everyone you're monitoring in **Settings → Monitored users**.

---

## AutoMod

If you moderate a channel that uses AutoMod, **messages AutoMod holds for review appear right in the chat**, so you don't need Twitch's mod view open.

- Each held message shows **"AutoMod held this · reason"**:
  - an AutoMod filter category, like **Bullying**, **Swearing** or **Aggression**, with its level;
  - **Blocked term: word** or **Blocked link: address** when it matched the channel's blocked terms;
  - **for review** when Twitch doesn't give a reason.
- **The words that caused it are underlined** in red.
- Click **Allow** to let the message into chat, or **Deny** to reject it. The card then says **"Allowed by name"** or **"Denied by name"** - including when another moderator handles it - or **"Expired"** if nobody acted in time.

**Settings → AutoMod (moderators)**
- **Show held messages in chat** - off means AutoMod carries on working on Twitch and Chattler stops drawing the cards. Nothing else shows a message *while* it is held, so you would be relying on Twitch's own AutoMod queue, or on the **AutoMod waiting** plugin, to catch them.
- **Highlight held messages** - held messages stand out until someone allows or denies them.
- **AutoMod chime** - a sound when AutoMod holds a message. It's different from the highlight ding, so you can tell them apart. **Test** plays it.

---

### Stacked held messages

Above **120 messages a minute**, held messages take **one line each** and sit together as a single block, instead of a card each. A burst of them then costs you a few lines rather than half the chat.

Everything stays on the line: who said it, what they said, why AutoMod held it, the level, and its own **Allow** and **Deny**. Nothing is folded away, because a held message needs a decision inside the time Twitch allows, and hiding one behind a "show more" could cost you that.

Whether a card is stacked is decided when it appears and then left alone, so answering one does not make it grow and shove the chat around under your pointer.

Turn it off in **Settings -> AutoMod (moderators) -> Stack held messages when busy**.

## Suspicious users

Twitch quietly flags people who look like trouble: **likely ban evaders**, people **banned in channels that share bans**, and anyone a moderator has **marked by hand**. In channels you moderate, Chattler shows them.

- **Monitored people:** their messages appear in chat as normal, with a **red tint** and a tag saying **Monitored**. Hover the tag to see why Twitch flagged them.
- **Restricted people:** their messages never reach chat at all - nobody else sees them. Chattler shows them to moderators as a **red card** marked "only moderators see this", so you can decide what to do.
- **Setting someone's status:** on those cards, **Monitor**, **Restrict** and **No restrictions** change how Twitch treats them, the same as Twitch's own mod tools.
- **Changes are logged:** when anyone on the team changes a person's status, it appears in the [Mod actions window](#mod-actions), for example "Ottertail marked Watched as restricted".
- **Turning the tint off:** Settings -> Moderation -> **Highlight suspicious users**. The tag stays either way.

This needs Chattler's suspicious-users permissions. If you logged in before this feature existed, log out and use **Log in with Twitch** again.

## Window options

### Background transparency
Settings → Appearance → **Background transparency** (30-100%). Only the **background** fades - text, names, emotes and badges stay solid, so you can put Chattler over a game or stream. Settings, popups and user cards stay solid so they're readable.
- Going below 100% switches the window to see-through mode; Chattler rebuilds the window in place when you let go of the slider (your tabs are kept).
- In see-through mode, resize the window from its edges and corners.

### Streamer mode (🎥 in the toolbar)
Safe to show on stream. While it is on:

- Your **Twitch account name** is blurred in the toolbar and in Settings.
- **Twitch login codes** are blurred - click one to reveal it. Anyone who reads that code off your stream could take over your login.
- **Sounds are off**: no highlight ding and no AutoMod chime.
- **Desktop notifications are off**, so nobody else’s message pops up on screen.

Everything else works as normal, and the setting is remembered. You can also switch it from Settings -> Appearance -> **Streamer mode**.

### Pin (📌 in the toolbar)
Locks the window **in place** (it can't be moved, resized, maximised or snapped) and keeps it **on top of all other windows** - including games in borderless fullscreen. Click again to unpin. *(Exclusive-fullscreen games can still cover it; Windows doesn't allow any app on top of those.)*

### Window size
Drag the **top or bottom edge** to the edge of the screen and the window fills the screen from top to bottom, keeping its width. **Double-click** either edge to do the same. Drag the title bar to the top of the screen to maximise, or to a side to snap to half the screen.

### Tab position
Settings → Appearance → **Tab position: Top / Left**. **Left** puts tabs in a sidebar with full names and a **+ New tab** button; drag tabs up and down to reorder.

### Each chat keeps its own panels
Which panels are open is remembered **per channel**. Open Mod actions and Mod chat while you are reading one channel, click another, and that one shows its own - the toolbar buttons light up for the chat in front of you, not for somewhere else. Pop a panel out into a window of its own and it stays put whichever chat you move to.

### Where the panels go
Settings → Appearance → **Mod actions, Subs and Highlights: Chat on top / Chat on the left**.

- **Chat on top** puts the panels in a row underneath the chat. **Chat on the left** stacks them down the right-hand side.
- **Drag the divider** between the chat and the panels to give either one more room. Each arrangement remembers its own size.
- **Drag a panel by its name** to put them in the order you want - Highlights first, say. The order is remembered, including where a panel you have closed will reappear.

### Themes and text
**Dark**, **Midnight** (pure black, good for OLED screens) and **Light**; chat text size 11-20px; compact messages; timestamps; 24-hour clock; badges on or off.

---

## Themes and plugins

Chattler comes with **eight themes** and **eight plugins**, and every one of them is a plain text file you can open, change or replace. So is anything the community writes.

### Themes

Settings -> Appearance -> **Theme** shows the gallery, lightest first:

| Theme | | Theme | |
| --- | --- | --- | --- |
| **Daylight** | brightest, white panels | **Dusk** | soft blue-grey, easy in a lit room |
| **Paper** | warm, low glare | **Dark** | Chattler's default |
| **Mist** | cool, teal accent | **Carbon** | near-black, mint accent |
| **Slate** | dimmed light theme | **Midnight** | pure black, for OLED screens |

**Open themes folder** takes you to `%APPDATA%\Chatter\themes`. Drop a `.theme` file there, click **Reload**, and it joins the gallery. A theme is a name, whether it is light or dark, and a handful of colours:

```
theme "Seafoam"
base dark

bg      #0d1a19
surface #12211f
text    #dcecea
accent  #4fd6c0
```

Name your file after a built-in one (`dark.theme`) and yours is used instead. Delete it and the original comes back.

### Plugins

A plugin watches chat and tells you when something is worth your attention. Settings -> **Plugins** lists them with a switch each, their own settings, and the last few alerts they raised.

Every plugin starts off. Turn on the ones you want.

| Plugin | Alerts when |
| --- | --- |
| **Repeat offender** | the same person keeps getting timed out or banned |
| **AutoMod waiting** | a held message has sat unanswered too long |
| **Suspicious user watch** | someone Twitch has flagged talks in your chat |
| **Mod storm** | your team suddenly does a lot at once |
| **Chat flood** | a chat speeds up past a threshold |
| **Copypasta watch** | the same line is posted over and over |
| **First-timer links** | somebody's first ever message has a link in it |
| **Raid watch** | a raid lands, with how many came |

Alerts appear in the corner with the plugin's name, amber for *have a look* and red for *now*. A plugin can also play a chime or send a desktop notification, and **streamer mode silences both**.

### What plugins can and cannot do

Plugins are written in **Chattscript**, a small language made for this. A plugin can raise alerts, play chimes, send notifications and count things.

A plugin **cannot** time anyone out, ban, delete messages, send anything as you, read your Twitch login, reach the internet, or touch your files. The language has no way to express any of it. Every run is also capped in time, so a badly written plugin cannot slow your chat down.

Still read a plugin before you switch it on. They are short on purpose. A plugin cannot hurt you, but it can be wrong, noisy, or put someone's message on your screen while you are streaming.

### Writing your own

Full documentation, including every event and function, is at **[docs.chattler.net](https://docs.chattler.net/)**. The short version:

```
plugin "Shouty people"
description "Says something when chat goes all caps"

on message do
  if event.text = upper(event.text) and length(event.text) > 20 then
    alert(event.user + " is SHOUTING in " + event.channel)
  end
end
```

Save it as `shouty.chatt` in `%APPDATA%\Chatter\plugins`, click **Reload** in Settings, and switch it on.

---

## Highlights window

The **🔔 Highlights** button opens a panel under the chat listing every message that **mentioned you, replied to you, or matched one of your highlight words**, from every chat you have open. The word that caught it is marked, so you can see why it was picked up.

- Newest at the bottom, with new arrivals flagged for 15 seconds.
- **The chat you are reading**, named in the header. Click another chat and the panel follows.
- **Text size slider** and **pin**, like the other panels.
- **Pop out** with the arrow in its header for a window of its own, and drag it by its name to move it above or below the other panels.
- Click a name to open that person's user card.

Highlights keep showing in chat as normal; this is a second place to catch the ones that went past while you were reading something else. The window holds the last 500 for the session and does not write them to disk.

Set which words count in **Settings -> Highlights**; your own name is always included.

## Whispers

The **Whispers** button in the toolbar opens a panel beside your chats holding the private messages people send you, and your replies. The button carries a count of anything unread.

- One conversation per person, newest at the bottom.
- **Whisper** on any user card opens that person’s conversation here, ready to type, whether or not you have whispered before.
- **×** on a conversation closes it, clearing it from the panel. Twitch keeps whispers on its side, so it comes back if that person whispers you again. It is tidying up, not blocking anyone.
- **Reply** in the box at the bottom. Enter sends, Shift+Enter starts a new line.
- **Pop out** with the arrow in the panel's header to move it into its own window, and close that window to put it back. It is the same panel either way, so a conversation never loses its place.
- **Settings -> Appearance -> Whispers in chat too** also drops incoming whispers into the chat you are reading. They always appear in the panel regardless.
- A **whisper tone** plays when one arrives, lower than the highlight ding and the AutoMod chime so you can tell them apart. Turn it off in **Settings -> Highlights -> Whisper tone**, next to the highlight ding, where there is a Test button. Streamer mode silences it with everything else.
- While Chattler is not the window you are looking at, a whisper **flashes the taskbar** and raises a **desktop notification**, the same as a highlight does, and on the same two switches in **Settings -> Highlights**. Streamer mode skips the notification, which would put the message on stream.
- Whispers reach you whatever you have open. They are not tied to any channel, so you do not need your own chat in a tab.

Whispers need permissions Chattler did not ask for before, so **log out and log in again** once to turn them on.

### What Twitch allows

Twitch is strict about whispers, and the limits are theirs, not Chattler's:

- **Sending needs a verified phone number** on your Twitch account (Settings -> Security and Privacy). Without one, Twitch refuses every whisper, and Chattler will tell you so.
- **You may whisper at most 40 different people a day**, with smaller per-second and per-minute limits on top.
- **Twitch may quietly drop a whisper** it does not like, while still reporting success. That is why Chattler says *Sent*, never *Delivered*.
- A first message to somebody can be 500 characters; once they have whispered you, 10,000.

## Just for one channel

What matters in one chat rarely matters in another. The **⚙** on a chat's own header opens the settings for **that channel alone**, and the cog turns the accent colour while it has any.

**Highlight words here**
- Words you add are **on top of** the ones in Settings, not instead of them. Your username and your usual words still highlight everywhere.
- They apply straight away to the lines already on screen, not only to new ones.
- Remove one with its **×**. Remove the last one and the channel goes back to the usual words.

**Quick buttons here** *(mods only)*
- Build the row for **this channel** the same way as in Settings: Delete and Ban on or off, and any lengths you type.
- It starts as a copy of your usual row, and the first change you make here is what sets the channel apart.
- Picking none is a real choice: that channel gets no quick buttons, while the others keep theirs.
- **Same as everywhere** appears once the channel has its own set, and puts it back.

Everything is remembered per channel, and a channel with nothing set keeps nothing - closing the tab does not lose it, and reopening the chat brings it back.

---

## Settings reference

Open with **⚙** or **Ctrl+,**. Every section starts closed - click a heading (or its arrow) to open it, and again to close it. Changes apply immediately.

**A new install starts with every switch off**, so nothing is decided for you: go through this list once and turn on what you want. Settings you have already chosen are never changed by an update. The choices that are not on/off - theme, text size, spacing, tab position, quick buttons - still start somewhere sensible, since "off" means nothing for those.

| Section | Setting | Default |
|---|---|---|
| **Account** | Logged-in account, Log out | - |
| **Appearance** | Theme (eight, Daylight through Midnight) | Dark |
| | Chat text size | 13.5px |
| | Message spacing (Compact / Normal / Roomy) | Normal |
| | Row stripes | Off |
| | Whispers in chat too | Off |
| | Collapse repeats | Off |
| | Smooth scrolling | Off |
| | Show timestamps · 24-hour clock | Off · Off |
| | Show badges | Off |
| | Background transparency | 100% |
| | Tab position (Top / Left) | Top |
| | Mod actions, Subs and Highlights (Chat on top / Chat on the left) | Chat on top |
| | Streamer mode | Off |
| **Highlights** | Highlight words | none |
| | Ding sound (with Test) · Whisper tone (with Test) | Off · Off |
| | Highlighted in chat · Flash taskbar · Desktop notification | all Off |
| **AutoMod (moderators)** | Show held messages in chat · Highlight held messages · Stack held messages when busy | all Off |
| | Blocked terms in chat | Off |
| | AutoMod chime (with Test) | Off |
| **Plugins** | Each plugin on or off, with its own settings | all off |
| **Monitored users** | Everyone you're monitoring, with colour and Stop monitoring | - |
| **Chat** | Show deleted messages (greyed and struck through, or hidden) | Off |
| | Load recent messages on join | Off |
| **Third-party emotes** | 7TV · BetterTTV · FrankerFaceZ | all Off |
| **Moderation** | Highlight suspicious users | Off |
| | Pause chat while hovering | Off |
| | Pause for | While hovering |
| | Polls and predictions | Off |
| | Mod chat | Off |
| | Quick buttons on each message (Delete, Ban, and any lengths you add) | Delete, 10m, Ban |
| **Keyboard** | Shortcut list | - |

---

## Keyboard shortcuts and mouse tricks

| Keys | Action |
|---|---|
| **Ctrl+T** | New tab |
| **Ctrl+K** | Add a split to this tab |
| **Ctrl+W** | Close the focused split |
| **Ctrl+F** | Search the focused chat |
| **Ctrl+,** | Settings |
| **Ctrl+Tab / Ctrl+Shift+Tab** | Next / previous tab |
| **Ctrl+1 … Ctrl+9** | Jump to a tab |
| **Ctrl+Shift+PageUp / PageDown** | Move the current tab back / forward |
| **Enter** | Send message |
| **Tab** | Complete emote or name |
| **↑ / ↓** | Recall sent messages (or move through completions) |
| **Esc** | Close popup, completion, search or reply |

| Mouse | Action |
|---|---|
| Click a username | Open their user card |
| Drag a user card's header / corner | Move / resize the card |
| Drag a user card out of the window | Pop it out, so it can go anywhere on screen |
| Drag a tab | Reorder tabs |
| Double-click a tab | Rename it |
| Middle-click a tab | Close it |
| Drag a chat's header | Move the chat (onto another chat, or onto a tab) |
| Drag / double-click the line between chats | Resize / make equal |
| Hover an emote | See it large |
| Hover a message | Reply, Mention, Copy |

---

## Updates

Chattler checks for updates when it starts and every 30 minutes, downloads them in the background and shows a mint **Restart to update** button in the title bar. If you ignore it, the update installs the next time you quit. What changed in each version is listed on **[chattler.net](https://chattler.net/#releases)**.

---

## Privacy

**On your PC**

| What | Where |
|---|---|
| Layout, settings, highlight words, monitored users | `%APPDATA%\Chatter\config.json` |
| Your Twitch login | `%APPDATA%\Chatter\token.bin` - encrypted with Windows' own protection |
| Staff history | `%APPDATA%\Chatter\modlog.json` |

*(The folder is called "Chatter" after one of Chattler's earlier names, so settings carried over.)*

**What's shared**
- Your Twitch login stays encrypted on your PC. Chattler only records your **Twitch username**, the **app version** and **when you last used it**, for usage statistics. Your chats and messages are never shared. Chattler's owner can use this to restrict an account from using Chattler.
- **If you're a moderator:** the moderation actions you see in channels you moderate (bans, timeouts, deleted messages, warnings, VIP and mod changes) are shared with that channel's other moderators for their Staff history. Only confirmed moderators of that channel can see them.
- **Mod chat** (off unless you turn it on) sends what you type there to Chattler's server, which passes it to the other moderators of that channel and keeps it for 48 hours before deleting it. Only people Twitch calls moderators of that channel - the broadcaster among them - can read it. It is not end-to-end encrypted, and it never reaches Twitch.
- **Letting your moderators run polls** (off unless you turn it on) keeps a Twitch permission for your channel on Chattler's server - polls and predictions only, nothing else, and no part of your normal login. It is used when a confirmed moderator of your channel asks for a poll or prediction, and each one is recorded with their name. Disconnecting in Settings deletes it.
- Chattler talks to Twitch (chat, login, moderation), 7TV, BetterTTV, FrankerFaceZ and ivr.fi (emotes, badges, profiles, live status), recent-messages.robotty.de (chat history - can be turned off in Settings), and GitHub (updates). Links you click open in your normal browser.

---

## Troubleshooting and FAQ

**I don't see mod buttons.** You need to be a moderator (or the broadcaster) in *that* channel. Also check the chat's **🔨** toggle isn't switched off, and Settings → Moderation → Quick buttons.

**Staff history only shows my own entries.** Team history comes from other moderators using Chattler 1.9 or later. If nobody else on the team uses it yet, you'll only see what your own Chattler recorded.

**"Following since" isn't showing on cards.**  It needs a newer Twitch permission. Log out (Settings -> Account) and use **Log in with Twitch** again. It only appears in channels you moderate, and never on your own card.

**Suspicious users aren't showing.**  This needs newer Twitch permissions. Log out (Settings -> Account) and use **Log in with Twitch** again. It only works in channels you moderate.

**Staff history, "who timed them out" or AutoMod isn't working.** These need extra Twitch permissions that older logins don't have. Log out (Settings → Account) and use **Log in with Twitch** again, approving the permissions.

**I only see "Redeemed a channel points reward", not the reward name.** Twitch only shares reward names with the broadcaster, so full details appear in your own channel only.

**Chat stopped moving.** Your mouse is probably over it (pause while hovering) - look for the **"Paused while hovering"** pill, or move the mouse away. Scrolled up? Click **More messages below**.

**"Access restricted".** Chattler's owner has restricted that Twitch account. If you think it's a mistake, contact **Teeeroyyy**, then click **Check again**.

**"Can't check access".** Chattler couldn't reach Twitch. Check your internet connection; it retries automatically every 30 seconds.

**The window won't move or resize.** It's pinned - click **📌 Pin** in the toolbar.

**Windows says "Windows protected your PC" when installing.** Expected, because the installer isn't code-signed: **More info → Run anyway**.

**How do I remove Chattler?** Windows Settings → Apps → **Chattler** → Uninstall.

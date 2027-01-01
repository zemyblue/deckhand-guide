# Deckhand Guide

**English** · [한국어](ko/README.md)

Deckhand is a keypad for picking between several Claude Code sessions running in cmux, Herdr or Orca, answering their questions, and giving instructions by voice. There is a keypad that plugs in over USB and, from 0.5.0, a [wireless keypad](#15-wireless-keypad) that connects over Bluetooth.

![Deckhand keypad](images/deckhand.png?v=2)

## Contents

1. [What you need](#1-what-you-need)
2. [Install](#2-install)
3. [First connection](#3-first-connection)
4. [Keys and knob](#4-keys-and-knob)
5. [Screen](#5-screen)
6. [LED colours](#6-led-colours)
7. [Answering Claude's questions](#7-answering-claudes-questions)
8. [F1 to F5](#8-f1-to-f5)
9. [Menu bar](#9-menu-bar)
10. [Without the Mac app (shortcut mode)](#10-without-the-mac-app-shortcut-mode)
11. [Updating](#11-updating)
12. [Turning it off and removing it](#12-turning-it-off-and-removing-it)
13. [Troubleshooting](#13-troubleshooting)
14. [Support](#14-support)
15. [Wireless keypad](#15-wireless-keypad)

## 1. What you need

- A Mac running macOS
- [Homebrew](https://brew.sh)
- One terminal app, cmux, Herdr (the desktop app, from 0.3.0) or Orca (the desktop app, from 0.4.0), with Claude Code running inside it
- A USB-C cable that carries data (a charge-only cable does not work)

## 2. Install

Run in a terminal:

```sh
brew install zemyblue/tap/deckhand
deckhand doctor     # checks the install
deckhand setup      # start at login
```

- `deckhand setup` shows what it will change and asks first. It changes two things: it switches cmux's access mode to `automation` (one line in `~/.config/cmux/cmux.json`) and adds a login item. If you choose Herdr or Orca it leaves the cmux settings alone.
- **Choosing the terminal app** (Herdr from 0.3.0, Orca from 0.4.0): deckhand works with one of them at a time; cmux is the default. If more than one is installed, `deckhand setup` asks which one to use. Later, change it from **터미널 앱 ▸** (Terminal app) in the menu bar or the **터미널 앱** box at the top of Settings. Deckhand restarts and shows that app's sessions a few seconds later.
- To undo it, run `deckhand uninstall`. Removing everything is in [section 12](#12-turning-it-off-and-removing-it).
- To look around without a keypad, run `deckhand simulate --web --demo`. It uses made-up sessions and does not touch cmux. From 0.2.3, open it with the address the terminal prints (the one ending in `?token=…`).

## 3. First connection

Plug the keypad in over USB. To use the wireless keypad without a cable, see [section 15](#15-wireless-keypad).

- **If the Mac app does not answer**, the keypad shows an install guide and a QR code after 10 seconds. On that screen **S1 is English and S2 is Korean**. Install as in section 2; a few seconds after `deckhand setup` finishes, the screen changes to the session list.
- **If the Mac app is running**, the session list appears right away.

<img src="images/screen-install-en.png" alt="Install guide screen" width="332">

- An orange warning triangle (⚠) at the right end of the title bar means the keypad's firmware differs from the Mac app's (up to 0.2.2b1 it read `FW^`). In the menu bar, open the deckhand icon and choose **키패드 → 키패드 펌웨어 올리기** (Keypad → Update keypad firmware). The keypad restarts once and it is done.
- If macOS opens "Keyboard Setup Assistant" the first time, you can close it.

The Mac app's menus and messages are in Korean for now; this guide gives the Korean label with its meaning.

## 4. Keys and knob

![Keypad layout](images/layout-en.svg?v=2)

| Input | Short press | Long press (0.6 s or more) |
|---|---|---|
| Session keys S1 to S5 | Go to the session on the same line of the screen | Interrupt that session (Esc) |
| Approve (✓) | "Yes" to Claude's plan or permission request. On the answer screen: pick the choice under the cursor. With nothing to answer: take the next prompt Claude suggests into the input box | "Always allow" |
| Reject (✕) | Step out: answer screen → the screen before it, waiting view → full list. With nowhere left to step out: Esc to the session. It never changes the knob mode | Ctrl+C. On the answer screen: decline that question or request |
| Voice (microphone) | Turns Claude Code's voice input (`/voice`) on and off. Hold-to-talk or press-to-toggle follows Claude's setting | none |
| Enter (↵) | Enter to the selected session (send the prompt you wrote) | Send now: prompts queued while Claude works go in at once instead of waiting (from 0.4.0; a new line before that) |
| F1 to F5 | The action you set ([section 8](#8-f1-to-f5)) | The long-press action you set |
| Turn the knob | Page mode: next / previous five sessions. Text scroll mode: scroll the selected session's conversation | |
| Press the knob | Page mode ↔ text scroll mode | Page mode: show only the sessions that need an answer. Text scroll mode: jump to the bottom |

The session keys carry no numbers: turning the knob changes which sessions they point at (1 to 5, 6 to 10, and so on). The left key is the first line of the screen.

The wireless keypad also has a 5-way switch, and its knob works differently by default ([section 15](#15-wireless-keypad)).

## 5. Screen

**Session list** (the default)

<img src="images/screen-list.png" alt="Session list screen" width="332">

- Title bar: totals over all sessions (`?2` = two sessions need an answer, `~3` = three are working), the range shown (`1-5`), page tabs, and the knob mode (`PAGE` or `SCROLL`). A page tab is the page's first session number; the page shown is bright and in brackets, like `[6]`. With more than four pages the tabs follow the page shown, and `<` or `>` marks the side that has more (for example `<11 [16] 21 26`).
- Five lines below: session number, name, state, and how long it has been in that state. The selected session is marked with `>`.
- Bottom: a summary of the selected session's last request.
- The coloured bars above it (from 0.4.0): your Claude usage. They appear once you turn them on, see below.

**Claude usage** (from 0.4.0): turn it on once in a terminal.

```sh
deckhand usage --on     # --off turns it off
```

- `5h:42%(3:10)` means 42% of the 5-hour limit is used and it resets in 3 hours 10 minutes. `wk:15%(6d1h)` is the 7-day limit, with 6 days 1 hour left. The background fills up as you use it, and turns yellow, then red, when a lot is used.
- **Claude 사용량…** (Claude usage) in the menu bar opens graphs over time and token counts.
- Turning it on wraps the status line command in Claude Code's settings (`~/.claude/settings.json`). Your own status line still shows as before, and the original file is kept as `settings.json.deckhand-backup`. New numbers arrive while you use Claude Code.
- The keypad firmware must be 0.4.0 too for the bars to show.

**Waiting view**: a long press of the knob in page mode shows only the sessions that need an answer, longest waiting first. A long press again, or a press of the knob, returns to the full list.

**Text scroll mode**: press the knob to show the selected session on its own; turning the knob scrolls its conversation (one line per click in Herdr). Press the knob again to go back to the page mode. The reject key does not leave this mode (it sends Esc to that session).

**Answer screen**: appears by itself when Claude asks you to choose ([section 7](#7-answering-claudes-questions)).

## 6. LED colours

The five LEDs above the session keys show the state of the five sessions on the screen.

| Colour | State | Meaning |
|---|---|---|
| Off | none | No session at that number |
| Dim white | no claude | A terminal without Claude |
| Dim purple | idle | Claude is waiting for input |
| Amber, breathing slowly | thinking | Thinking about a request |
| Orange, breathing slowly | working | Running a tool |
| **Red, blinking** | **WAITING** | **Needs your answer (question, plan approval, permission request)** |
| Green | done | Finished, and you have not looked yet |
| Magenta | error | An error |

- All LEDs breathing amber: the Mac app is not connected.
- While the install guide is on the screen, a soft rainbow drifts slowly.
- After 10 minutes without input the LEDs and the screen go dark. Any key wakes it; that first press does nothing else. From 0.5.0 Enter and Voice act on the first press too, unless the selected session has a question for you; then it only wakes the screen.

## 7. Answering Claude's questions

When Claude asks a question, wants a plan approved, or asks for permission, that session's LED blinks red. Press its session key and the screen becomes the answer screen.

<img src="images/screen-answer.png" alt="Answer screen" width="332">

| Input | What it does |
|---|---|
| Turn the knob | Move the cursor between choices |
| Approve, or press the knob | Pick the choice under the cursor. If it is the only question and takes one choice, it is sent at once |
| Enter (↵) | Go to the next question. After the last one comes a review page: submit or cancel |
| Reject short, or knob long | Leave without answering. The question stays |
| Reject long | Decline that question or request |

- You can answer without going to the session; you may be looking at another window.
- If you answer in the terminal instead, the keypad's answer screen closes by itself within a few seconds.
- The answer screen starts on the choice the terminal cursor is on, with the choices already ticked there (from 0.3.0, Herdr; the keypad firmware must be 0.3.0 too).
- Picking the last choice, "Type something", lets you write the answer by voice or keyboard and send it with Enter.

## 8. F1 to F5

The defaults:

| Key | Action |
|---|---|
| F1 | Back to the session you were on before |
| F2 | Change Claude Code's permission mode (Shift+Tab) |
| F3 | Open a new session. Held: open it in a new workspace (from 0.4.0) |
| F4 | Bring the last prompt back into the input box (↑) |
| F5 | Delete: a press = one character, held = keeps deleting |

To change them, open **환경설정…** (Settings) from the deckhand icon in the menu bar. From 0.4.0 the "길게 누르면" (When held) box sets a separate action for a long press.

![Settings](images/screen-settings.png)

- From 0.2.5 a drawing of the keypad sits at the top. Press the key you want to change and its settings open below. The bright keys (F1 to F5, 확인 Approve, 취소 Reject) can be changed; press a faded key, the screen or the knob to see what it does.
- **커버 색** (Cover colour) above the drawing matches the drawing to your case: pick one of six colours, or any colour with **직접 고르기** (Pick). It is saved at once.
- **cmux를 맨 앞으로** (Bring cmux to the front): brings cmux to the front even when another app is in front, and shows the session you were on with the keypad (from 0.2.4).

- **Send keys**: tick ⌃ Control, ⌥ Option, ⇧ Shift or ⌘ Command, pick a key and press **넣기** (Add) to get a combination such as `cmd+shift+k`, shown below as ⌘⇧K. Add several to send them one after another. F1 to F12, and digits or symbols with a modifier, are not taken by cmux, so they are not saved.
- **Mac key (volume, play, brightness)**: volume up/down, mute, play/pause, next/previous track, screen brighter/dimmer. The keypad presses it like the Mac keyboard's own key (from 0.2.0b2).
- **Mac shortcut (keypad presses it as a keyboard)**: the keypad presses the combination like a real keyboard. Mac-wide shortcuts (for example `ctrl+option+cmd+.` or `cmd+space`), F keys, and digits or symbols with modifiers all work. It goes to the app in front, not to a session (from 0.2.1).
- If saving fails, the top of the page names the key to fix and scrolls to it.

## 9. Menu bar

While the Mac app runs, a deckhand icon sits in the menu bar.

- Status: keypad connection, terminal app (cmux, Herdr or Orca) connection, how many sessions need an answer
- **터미널 앱 ▸** (Terminal app): choose cmux, Herdr or Orca. Press **바꾸기** (Switch) in the confirmation and deckhand restarts (from 0.3.0)
- **Claude 사용량…** (Claude usage): opens the usage graphs (from 0.4.0, [section 5](#5-screen))
- **키패드** (Keypad): firmware version, update keypad firmware, self-test, time until sleep, LED brightness, LED breathing effect
- **Mac 앱** (Mac app): version, check for a new version, update
- **환경설정…** (Settings): F1 to F5 and the voice mode. From 0.2.3 the page opens with an address that works once each time you open it from the menu. If a reload does not open it, open it from the menu again
- **도움말** (Help): opens this guide and the page for reporting a problem or a suggestion (from 0.2.3). **진단 파일 만들기** (Make a diagnostic file) writes the file to attach to a report on the Desktop and shows it in Finder (from 0.2.4, [section 14](#14-support))
- **deckhand 다시 시작** (Restart deckhand)
- **deckhand 끝내기** (Quit deckhand): off for now; it starts again at the next login ([section 12](#12-turning-it-off-and-removing-it))

## 10. Without the Mac app (shortcut mode)

When the Mac app does not answer, the keypad acts as a USB keyboard and types shortcuts into whatever window is in front. The screen shows `SHORTCUT MODE`. It cannot know the session states.

| Key | Sends |
|---|---|
| S1 to S5 | ⌘1 to ⌘5 (cmux workspaces 1 to 5) |
| Turn the knob | ⌃⌘] / ⌃⌘[ (next / previous workspace) |
| Approve, Enter | Enter |
| Reject | Esc |
| F2 | Shift+Tab |
| F4 | ↑ (previous prompt) |
| F5 | Backspace |
| Voice | Space, while held |

Pressing the knob switches between the shortcut list and the install guide.

## 11. Updating

```sh
brew upgrade zemyblue/tap/deckhand
brew services restart zemyblue/tap/deckhand
```

Then, if the keypad's title bar shows an orange warning triangle (⚠), choose **키패드 → 키패드 펌웨어 올리기** in the menu bar, or run `deckhand flash` in a terminal (USB keypad only; for the wireless one see [section 15](#15-wireless-keypad)). There is no need to unplug the cable or open the case.

To see which firmware the keypad has, long-press the knob in page mode (the waiting view): the version is on the screen.

**From 0.2.0b1** the keypad has new firmware (it starts and updates faster). Update the Mac app first, then the keypad: an older app does not understand the new firmware's F5.

- **From 0.2.1** the firmware is sent over USB serial, so it can be updated on a computer that blocks USB drives (a work computer, say). The **first** update from 0.2.0b2 or older to 0.2.1 still needs a computer that allows USB drives, once. If the new firmware does not start, the keypad goes back to the previous one by itself.
- If the keypad does not show up on USB: plug it in while holding **S1 + S5 + ENTER**. When an `RP2350` drive appears on the Mac, run `deckhand flash`.

## 12. Turning it off and removing it

**Turning it off for a while**

Open the deckhand icon in the menu bar and choose **deckhand 끝내기** (Quit deckhand). Confirm with "끝내기" (Quit).

- It starts again the next time you log in.
- To start it again now, run `deckhand start` in a terminal.

While it is off, the keypad works in [shortcut mode](#10-without-the-mac-app-shortcut-mode).

**Removing it completely**

```sh
deckhand uninstall                       # removes the login item and the changes to cmux's and Claude Code's settings
brew uninstall zemyblue/tap/deckhand     # deletes the Mac app
brew untap zemyblue/tap                  # (optional) drops this tap from Homebrew
```

- Keep this order. Once the app is deleted, `deckhand uninstall` can no longer run.
- Some files stay behind; delete them yourself if you do not need them: settings in `~/.config/deckhand/`, usage records in `~/.local/state/deckhand/`, and the log at `$(brew --prefix)/var/log/deckhand.log`.
- Nothing needs removing from the keypad. Without the app it shows the install guide and works in shortcut mode.

## 13. Troubleshooting

| What you see | What to try |
|---|---|
| All LEDs breathe amber and the keys do nothing | The Mac app is not connected. Run `brew services restart zemyblue/tap/deckhand`. If that does not help, unplug and replug both ends of the cable, then try another cable and another USB port |
| The install guide shows although the app is installed | The Mac app is not running. If you quit it from the menu, run `deckhand start`; if it was never set up, run `deckhand setup` |
| The screen says `waiting for cmux` (or Herdr, Orca) | Start the terminal app you chose. To use another one, switch it from **터미널 앱 ▸** in the menu bar |
| An orange triangle (⚠) at the right end of the title bar | The keypad's firmware and the Mac app's differ. Update the firmware from the menu bar. If the triangle stays, the Mac app is the older one: update as in [section 11](#11-updating) (up to 0.2.2b1 these read `FW^` and `APP^`) |
| A session is missing from the list | Run `deckhand doctor` to check the terminal app connection, and check that **터미널 앱 ▸** in the menu bar shows the app you use |
| One key or LED does not work | Menu bar **키패드 → 자가 진단 시작** (Keypad → Start self-test), or hold S1 and S5 together for 2 seconds. It checks every key, the knob, the LEDs and the screen. The same two keys leave it |
| The usage bars do not show | Run `deckhand usage --on` and send Claude Code any prompt. Check that the keypad firmware is 0.4.0 |
| The voice key does nothing | First check that `/voice` works in Claude Code |
| Something not listed here | Make a file with **도움말 → 진단 파일 만들기** (Help → Make a diagnostic file) in the menu bar, or `deckhand report`, and attach it to [Support](#14-support) |

## 14. Support

Please report problems and suggestions in this repository's [Issues](https://github.com/zemyblue/deckhand-guide/issues). Include the output of `deckhand --version` and what the keypad's screen shows.

**도움말 → 진단 파일 만들기** (Help → Make a diagnostic file) in the menu bar, or `deckhand report`, writes a file to attach to your report, on the Desktop, named `deckhand-report-…`.

- It holds the versions, the `deckhand doctor` checks and the last 400 lines of the service log. From 0.2.4 it also counts Claude sessions by permission mode, the requests waiting in the cmux Feed, and how fast cmux answers (counts and times only).
- Session names, typed text, the home folder and the account name are hidden.
- Nothing is sent anywhere. Open the file, read it, and attach it yourself.

## 15. Wireless keypad

From 0.5.0 deckhand also works with a wireless keypad that connects over Bluetooth. The session keys, F1 to F5, Approve, Reject, Voice and Enter are the same as on the USB keypad; this section covers only what differs. Both the Mac app and the keypad firmware must be 0.5.0.

### Power and charging

- Slide the power switch at the back to the **left**, seen from the side with the keys, to turn it on.
- A USB-C cable charges it. While the cable is in, the keypad is on whatever the switch says.
- The battery at the top right of the screen shows how much is left (%). A yellow bolt beside it means charging; it turns red at 15% or less. The number is estimated from the voltage.
- On battery, the screen and the LEDs run at half brightness.

### Connecting to a Mac over Bluetooth

With a USB cable there is nothing to set up. To use it without the cable, connect it once.

1. Install the Mac app as in [section 2](#2-install).
2. Turn the keypad on. If it has never been connected, a blue light moves from side to side along the lower LEDs while it waits for a Mac. If it has been connected to another Mac, **hold the centre of the 5-way switch** to open the device menu and choose **+ 새 기기 연결** (Connect a new device). It waits for 3 minutes.
3. On the Mac, open **System Settings → Bluetooth**, press **Connect** next to `deckhand`, and press **Connect** again if a window asks. In 0.5.0 the keypad's screen adds a number (`deckhand 1`), but the Mac lists it as `deckhand`.
4. Within a minute macOS asks whether to allow Bluetooth. Press **Allow**. The Mac app runs on Homebrew's Python, so the window may show a name other than deckhand.
5. When the session list appears on the keypad, you are done. From then on it connects by itself when you turn it on.

Until you allow Bluetooth the Mac app cannot talk to the keypad. The menu bar says so while it waits.

### 5-way switch and knob

| Input | Session list | Answer screen |
|---|---|---|
| ▲ ▼ | Select the session above / below | Move between choices |
| ◀ ▶ | Previous / next five sessions | Previous / next question |
| Centre | Enter | Pick the choice |
| Hold the centre | Device menu | Device menu |
| Hold ▶ | Switch to the next computer | Switch to the next computer |
| Turn the knob | Scroll the selected session's text | |
| Press the knob | Jump to the bottom of the text | |
| Hold the knob | Waiting view | |

- You can change this in **환경설정…** (Settings). Set **조이스틱** (Joystick) to "화살표 키" (Arrow keys) to send arrows to the selected session. Set **노브** (Knob) to "세션 범위와 스크롤을 눌러서 바꾸기" (Press to switch between session range and scrolling) to make it work as on the USB keypad.
- **다음 기기로 바꾸기** (Switch to the next device) sets which key changes computers.

### Several computers

The keypad remembers up to 10 computers and is connected to one at a time. Hold the centre of the 5-way switch to open the device menu (its text is in Korean for now).

| Input | What it does |
|---|---|
| ▲ ▼ | Move to a computer or to **+ 새 기기 연결** (Connect a new device) |
| Centre | Connect to that computer. On **+ 새 기기 연결**: start waiting |
| ▶ | Forget that computer (it asks once more) |
| ◀ | Close, or cancel |

To connect a forgotten computer again, also remove `deckhand` in **System Settings → Bluetooth** on that Mac, then connect from the start.

### Lower LEDs

The five upper LEDs show the sessions' states as in [section 6](#6-led-colours). The strip of lower LEDs shows what the keypad as a whole is doing.

| Light | Meaning |
|---|---|
| Both ends blinking red | Battery low: charge it |
| Blue moving from side to side | Waiting for a new computer |
| Blue spreading from the middle | Connected |
| Blue filling from the left | Receiving firmware |
| Green for a moment | How full the battery is, when the cable goes in or out (red at 15% or less) |
| Pink | Recording your voice |
| Green filling up, then fading | A session finished |
| Red blinking softly | A session needs your answer |
| Orange spots moving over a dim session colour | The selected session's colour, and how many sessions are working (up to 3 spots) |
| Yellow at the right end | 90% or more of your Claude usage is gone |

On battery only short signals show, to save power: the red for a waiting session blinks three times and goes out, and the selected session's colour is not shown.

### Updating the firmware

Choose **키패드 → 키패드 펌웨어 올리기** (Keypad → Update keypad firmware) in the menu bar. It takes about 2 minutes over Bluetooth and about 1 minute over a USB cable, and the keypad restarts once at the end.

- On battery with less than 20% left it does not start. Plug in the cable and try again.
- `deckhand flash` in a terminal does not work for the wireless keypad.
- If the new firmware cannot connect to the Mac app, the keypad goes back to the previous one by itself.

### Together with a USB keypad

You can leave a USB keypad plugged in and use the wireless one over Bluetooth at the same time. Both show the same session list. While both are connected, though, a firmware update goes to the **keypad on USB**. To update the wireless one, unplug the USB keypad for a moment.

### If it does not work

| What you see | What to try |
|---|---|
| `deckhand` is not in the Mac's Bluetooth list | Check that a blue light moves from side to side along the lower LEDs. If not, choose **+ 새 기기 연결** in the device menu again |
| It is listed but does not connect | Remove `deckhand` on the Mac, forget that computer in the keypad's device menu, and connect again. If that does not help, restart the Mac |
| Connected on the Mac, but no session list | Read the message in the menu bar. If Bluetooth was not allowed, turn on python in **System Settings → Privacy & Security → Bluetooth**. After connecting for the first time, wait about a minute |
| It does not turn on | Plug in the cable to charge it. With the cable in, it should turn on whatever the switch says |

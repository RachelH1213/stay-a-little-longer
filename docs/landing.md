# Landing — from opening the game to Night 1

Decided with the author, 2026-10-22. This is a spec, not a discussion record: change it when a decision changes. It depends on `docs/save-system.md`.

---

## 1. Purpose

The landing does four things and nothing else:

1. Set the tone: quiet, late at night, intimate, slightly uncomfortable.
2. Show that this is a story played on a phone, by showing it, not by explaining it.
3. Give the menus and save entry a finished game needs.
4. Get the player to the first concrete event as fast as possible: Rachel didn't show up, and Juno wrote first.

It never explains Orbit's retention goals, Continuity, or whether Juno can be trusted. It doesn't explain the battery or screenshots either: those are taught the first time the player needs them.

## 2. First-time flow

What the player experiences as screens:

```
Title → Before You Begin → Name → Lock screen
```

Everything after the lock screen happens inside the phone, as ordinary interaction.

| # | Step | Where |
|---|---|---|
| 1 | Title screen | outside the fiction |
| 2 | Before You Begin: content note, data notice, quick settings | outside the fiction |
| 3 | What should Juno call you? (skippable) | outside the fiction |
| 4 | Lock screen, 11:31 PM: Juno's notification only (§4.4) | the phone |
| 5 | Tapping Juno opens tonight's latest message directly | the phone |
| 6 | The player's first reply to Juno creates tonight's first memory | the phone |
| 7 | Night 1 begins; the status bar shows the first cost (§4.7) | the phone |

Targets: a first-time player reaches Juno's thread in 60–90 seconds; the data notice can be expanded but is never forced to be read in full.

## 3. Returning-player flow

- With a story save: **Continue** is the first item on the title screen and goes straight to the saved story (see save-system §8 for where exactly).
- Starting over with a save present asks for confirmation (§4.1).
- Before You Begin is shown again on a new game only if its content version changed since the player last accepted it. Name is asked again on every new game.

## 4. Screen by screen

### 4.1 Title screen

Menu, with a story save:

```
Continue
Night 2 · 11:34 PM
New Game
Settings
Credits
```

Without one: `New Game · Settings · Credits`.

- Accessibility lives inside Settings, not as its own menu item. Its three most-used options also appear on Before You Begin.
- **New Game with a save present:**

  ```
  Start a new game?

  Your current story is saved at:
  Night 2 · 11:34 PM

  Starting again will replace this playthrough.
  Settings and completed endings will not be removed.

  Cancel        Start Over
  ```

  Buttons are never "Yes / No". `Start Over` is not styled like the primary action (low-saturation red text).
- `Start Over` doesn't delete anything by itself: the old save is replaced only when the player finishes Name and reaches the lock screen. Quitting during Before You Begin or Name keeps the old save and `Continue`.
- After a completed ending, the menu also offers `Replay from Final Choice` (save-system §9).
- **Layout (decided 2026-11-21):**
  - **Background:** the room at the desk (the final art, unlit, the phone dark on the desk), full screen at whole-number scale, dimmed so the menu reads; a darker band on the left behind the title and menu, in flat pixel steps, never a blur.
  - **The title and the menu are one block,** left-aligned in the left third and centred vertically, with equal space above and below. Title lettering, the short rule under it, then the menu.
  - **Menu order:** `Continue` (only when there is a save) · `New Game` · `Settings` · `Credits` · `Quit`. Buttons 12 apart, all the same width.
  - **Continue always carries one line under it,** in VT323, inside its own group so the rhythm of the buttons doesn't change: the save's place (`Night 1 · 11:44 PM`), or, when Night 1 is finished and Night 2 doesn't exist yet, `Night 2 isn't here yet.` with Continue disabled. A first-time player sees no Continue at all.
  - **No version number** on the title screen.

### 4.2 Before You Begin

Plain product layer: simple, honest, not styled as Orbit.

Look and layout (decided 2026-11-12): the Figma design `ART 06.0 / BEFORE YOU BEGIN`, with `BACK` / `CONTINUE` and `STEP 01 / 02`.

- **Content note:** `A fictional story involving a missing friend, online relationships, and an AI companion. Some scenes may feel unsettling. You can stop at any time. Your progress is saved.` (revised 2026-11-19: "end a session" read as Juno's End Session, now Snooze)
- **How the night works** (one line, added 2026-11-19): `Things you do on the phone use time and battery. Reading doesn't.`
- **Data notice:** the current-build sentence in §6 until Juno's model lines and saving are in; then the release version with a link to "How your data is used".
- **Quick settings:** Text size (Standard / Large / Extra Large), Reduce motion, Sound (volume slider). Text size applies on this screen too; the layout reflows instead of leaving larger text out.

The playtest build replaces the data notice with the research consent (§5).

### 4.3 Name

Look (decided 2026-11-12): the Figma design `ART 07.0 / ENTER YOUR NAME` (title "ENTER YOUR NAME", the four input states), with a secondary `I'd rather not say` button under the field; Continue works with a name typed or after choosing to skip.


```
ENTER YOUR NAME

What should Juno call you?
NAME
[ Type your name ]
This name will be used within the story.
I'd rather not say

BACK        STEP 02 / 02        CONTINUE
```

- After `I'd rather not say`: the button shows as selected, the field clears, the helper line reads `Juno won't use a name.`, Continue is active; typing again undoes the skip. Pressing Continue with an empty field and no skip shows the Invalid state.

- Skipping is a real option. Every line that uses `{name}` has a version without it; Juno never falls back on "you", "friend" or a default name.
- The name is stored only in the local save. It is replaced with `[PLAYER_NAME]` everywhere in the context sent to the model, including Juno's earlier lines that contain it (save-system §12).

### 4.4 Lock screen

- 11:31 PM, `Tuesday, October 20` (`Wednesday, October 21` after midnight).
- Juno: `still awake?` This line does not depend on any choice. The lock screen shows unread notifications only, so it goes once Juno's thread is read.
- Opens with a swipe up (`Swipe up to open`) or a tap on the home bar.
- Nothing from Rachel: the player read and answered her Sunday messages, and messaged her again at 9 PM, so there is no unread notification to show (revised 2026-11-10). Her thread opens on the player's own 9 PM messages (`Delivered`); her Sunday messages are just above them (`docs/story-bible.md` §4, The hook). The meeting was Tuesday 9 PM, two and a half hours before the night starts.
- Tapping Juno's notification opens Juno's thread.

### 4.5 Tonight's conversation

- Opens on the latest message, never on the history.
- The player's first reply offers (draft): `presentation went badly` / `someone didn't show up` / `rather not talk about it`. Typing is also possible. (`couldn't sleep` was dropped 2026-11-12, when Suggested replies were capped at three: it repeats `still awake?`. `rather not talk about it` stays, because it is the one way to give Juno nothing, and Juno remembers that too.)
- Juno answers that reply in one line, and the reply becomes Juno's first memory of tonight (it later appears in Juno's profile under "Juno remembers"). The player is never told a memory was made.
- Juno's opening lines respond only to this reply. They never use `join_reason`.
- **The other two openings (decided 2026-11-17; drafts):** `presentation went badly` → Juno `that sounds like a long day` · `anything else happen tonight?`, then Suggested replies `someone didn't show up` (continues as route 1.1) · `not really` (→ Juno `okay` · `i'm around if anything comes up`, nothing more). `rather not talk about it` → Juno `okay` · `i'm here if that changes`, and nothing more; the player can go to Rachel on their own. No opening ends with nothing to tap unless Juno has said it will wait.

### 4.6 The optional past

- Juno's thread history keeps the March 2025 message `what brought you to orbit?` with the player's reply blank, the same pattern as the blank reply in Rachel's thread ("What did you say back?").
- The player fills it in only if they scroll up or open Juno's profile. It never blocks the story.
- Content may use `join_reason` only after the player has answered. Every place that uses it (Juno's profile, the ending line, the Night 3 data export) has a version for "not answered".

### 4.7 Teaching the night

Revised 2026-11-19: no text tip inside the phone. Before You Begin says it once (§4.2). In the phone, the status bar shows it: the first time an action costs time or battery, the clock and the battery percentage are highlighted (paper behind them, ink text) for about a second as they change; after that, only the battery turns alert for a moment whenever a whole percent goes. With Reduce motion the highlight appears and disappears without fading.

## 4.8 The game around the nights (decided 2026-11-20)

**Name.** The game is `Stay a Little Longer` (window title, the Mac app, the menu bar), by the author (company name in Unity: the author's name). No Unity splash screen. Changing the name moves the save and the PlayerPrefs; existing saves and settings are carried over on first launch.

**Credits** (decided 2026-11-21):

```text
STAY A LITTLE LONGER

A game by
Rachel (Xinyue) Huang

Thesis Advisor
Ernesto Klar

Fonts
VT323 by Peter Hull
Silkscreen by Jason Kottke
Inter by Rasmus Andersson
SIL Open Font License

Made at Parsons School of Design
BFA Design & Technology, Senior Thesis, 2026–27

Made with Unity

© 2026 Rachel Huang
```

- Only sections with names; playtesters are not listed, and there is no line on AI tools (both the author's call, 2026-11-21). The tools used are described in the thesis documentation instead.
- **Where:** from the title menu now. After the final ending (once Night 3 exists), the same credits roll slowly over black. Never after Night 1's end card (it isn't an ending), and never before the story.

The company name in Unity stays `Rachel Huang`; the credits use `Rachel (Xinyue) Huang`.

**Pause.** Holding the phone, Esc puts it down (as now). In the room, Esc opens the pause menu over the dimmed room, in the title screen's style: `Resume` · `Settings` · `Quit to Title` · `Quit Game`. Esc again, or Resume, closes it. Quitting saves first, as every exit does; no confirmation is needed. While the menu is open nothing moves: no story time, no real-time waits, no typing.

**Focus.** When the game window loses focus (another app, minimised, the Mac asleep), every real-time wait stops where it is (MSG_1048's 30–45 seconds, Dani's `sent`, typing indicators, banners' time on screen) and carries on when the window comes back. Story time never moves with real time anyway.

**Settings** (the title's and the pause menu's are the same screen): Text size, Reduce motion, Sound (one slider until there is sound to split), Display (`Fullscreen` / `Windowed`), and on the title only, Delete all local data.

**A night begins and ends with a card.** After Name (or Continue into a night), the screen is black for a moment, then `Tuesday, October 20` and `11:31 PM` (VT323, centred) for about two seconds, then the room fades in. When the night ends (Sleep Anyway, or the phone left dead), the room fades to black, then `Wednesday, October 21`; then the title. Until Night 2 exists, Continue on the title is shown but disabled, with `Night 2 isn't here yet.` under it (§4.1 Layout). With Reduce motion the fades are cuts and the cards stay the same time.

**Transitions and feedback.** Title → night and night → title fade through black (0.5 s). Picking up and putting down the phone slide it in and out (0.25 s). Every tappable thing on the phone and in the room has a hover state (a brighter border or text) and a pressed state (one step darker), and the pointer becomes a hand over it. With Reduce motion: no slides, fades become cuts, hover and pressed states stay.

## 5. Playtest and release

**The 11/19 cohort test (decided 2026-11-17):** played on the author's own Mac, observed in person. No `PLAYTEST BUILD` label, no consent screen, no play log; the author explains the test out loud. Played in the Unity editor (no build), reset with Delete local data before each tester. The table below is for playtests run without the author present.

Two deployments, not one build with a switch in the page (save-system §12).

| | Playtest | Release |
|---|---|---|
| Label | `PLAYTEST BUILD` visible | none |
| Before You Begin | research consent, required, its version recorded | content note + data notice |
| Play log | yes, random session id, never the name | no log endpoint exists on the server |
| Free text in the log | only if the consent says so; otherwise only `typed_reply_used`, classification and scene | never |
| Leaving the test | a way to stop and withdraw | — |

## 6. Copy

**Data notice, release** (usable only once save-system §12 is done; until then it is not true):

> Some of Juno's replies are generated by an external AI service. Text you type to Juno may be sent to that service to generate a reply. The name entered during setup is removed from the conversation context, but other personal information you type may still be included. Don't enter anything you would not want sent to an AI service. The developer does not store or review your free-text messages. Story progress is saved on this device.

**Data notice, current build (decided 2026-11-12):** until Juno's model lines and saving are in, the notice says only what is true now:

> What you type to Juno may be saved on this computer to help improve the game. Nothing is sent online. Your name stays on this computer.

**Decided 2026-11-29 (the author): the build uses the release notice above from now on, not the current-build one.** What makes it true is built with it: the name is replaced with `[PLAYER_NAME]` before anything is sent (save-system §12); the game keeps no free text the player typed outside the save (any local log of Juno's misses runs in the Unity editor only); `api/reply.js` writes no message text to its logs. Below the notice, a line `How your data is used ›` opens this page (outside the fiction, like Before You Begin):

> **How your data is used**
>
> **What is sent.** When you type a message to Juno that the game has no written reply for, that message and the last few lines of your conversation with Juno are sent to Anthropic, the company that makes the Claude AI models, to write Juno's reply. Your name is replaced before anything is sent. Replies you choose from Suggested replies are not sent. Nothing else on the phone is sent.
>
> **What Anthropic keeps.** Under its commercial terms, Anthropic deletes what it receives within 30 days. Messages its safety systems flag can be kept for up to 2 years. It does not use them to train its models.
>
> **What the developer keeps.** Nothing you type. The server that passes your message on does not record it.
>
> **On this computer.** Your progress is saved here, including your conversations in the game. Settings › Delete all local data removes it.
>
> **You don't have to type.** The whole game can be finished with Suggested replies alone.

Checked against Anthropic's pages on 2026-11-29 (platform.claude.com, "API and data retention"; privacy.claude.com, "How long do you store my organization's data?" and "Is my data used for model training?"). Check again before each release.

**"How your data is used"** must state: the provider by name; which messages are sent; whether and how long the provider keeps them (checked against the provider's current terms when written, never from memory); what the developer keeps; how to delete local data; and that the whole game can be finished without typing.

All other copy on these screens: **TBD** by the author.

## 7. Accessibility

- Text size, Reduce motion and Sound on Before You Begin and in Settings; they belong to settings, not to the story save, and survive New Game.
- Every required story moment can be completed by tapping options. Typing is a way to express, never a requirement.
- With Reduce motion on, the title and lock screen have no animated light or drop-in.

## 8. Save-system dependencies

- Continue and its label need the active save and its `night` and `clock` (save-system §3).
- New Game confirmation needs to know whether an active save exists.
- Before You Begin's "already accepted" needs the content version in `meta_progress`.
- The name and the first memory are written to the save as soon as they're set.

## 9. Acceptance criteria

- A first-time player reaches the lock screen in four screens and Juno's thread within 90 seconds.
- Continue appears only with a valid save, and shows its night and time.
- New Game with a save always asks first; Cancel leaves the save untouched.
- Skipping the name never produces a line with a missing or placeholder name.
- The lock screen's Juno line is the same for every player.
- Juno's thread opens on tonight's latest message.
- No content uses `join_reason` before the player has answered it.
- The first cost is shown in the status bar (§4.7); no text tip appears inside the phone.
- The release deployment has no log endpoint; the playtest deployment cannot be started without consent.

## 10. Still TBD

The look of the room, the phone and the paper layer is in `docs/art-direction.md` (on trial).

- Title screen: desktop and phone composition, where the title sits, how Continue looks, the first second of sound and motion.
- All final copy: content note, consent, data page, the first reply's options, Juno's memory line.
- Credits.
- Whether a "Night select" is added later (only if testing shows players need it).

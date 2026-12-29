# Story and gameplay revision (decided 2026-11-19)

The author's decisions after the review round of November 2026 (`docs/review/2026-11-fable-review.md`, `2026-11-fable-second-pass.md`, `2026-11-fable-scenes.md`, `2026-11-fable-juno-lines.md`, and the design window's triage `2026-11-advice-for-second-review.md`). The author adopted every item below on 2026-11-19.

**This file wins** over `story-bible.md`, `night1-scenes.md`, `night2-scenes.md`, `evidence-matrix.md`, `night1-routes.md`, `orbit-ia.md` and `phone-screens.md` wherever they disagree. Those files carry a note at the top saying so. Their sections are rewritten in place as each night is rebuilt; until then, read this first.

New documents that come from the same decisions:

| Document | What it holds |
|---|---|
| `docs/juno-past-and-retention.md` | Juno's past conversations (above `TODAY`), its attempts to keep the player on all three nights, and its answers on Night 3. Fixed lines. |
| `docs/rachel-history.md` | Rachel's thread from March 2025 to Sunday. Her jokes are a scaffold: the author rewrites her voice. |
| `docs/data-export.md` | The player's data on Night 3: where, when, wording rules, layout, every section. |
| `docs/desk-cards-notebook.md` | The desk cards (pieces of the phone the player takes out, frozen, moved, shown to people) and the notebook in the room, where tonight's notes and questions are written. Rounds 6–8. |
| `docs/night1-layers.md` | Night 1's mystery in nine layers: what the player sees at each step, word for word, and what Juno and Dani say. Added later on 2026-11-19; it replaces §2.2's last paragraph and the pressed-line rule. |

Lines in this file are final unless marked **draft**; drafts are the author's to rewrite.

---

## 1. The truth (changes)

### 1.1 Why Rachel moved the meeting

- She moved it to Saturday so that the first time they met would come after her account closed (Wed 12:40 AM): a first meeting with nothing of Orbit in it.
- She did not trust an instant `Accepted`. Her note asked the player to confirm by email (`email me if that works: …`). Contact Protection hid the address, so the email never came. On Tuesday night the player waited at the café; Rachel waited for the player's email.
- The plan note still never says she is leaving Orbit (decided 2026-11-10). She says why, once, in her own words on Night 2.
- This replaces "my schedule changed" as the reason. The note keeps its words but is written as she writes (`night1-layers.md`): `my schedule changed` / `can we do saturday` / `email me if that works: [hidden]`.

### 1.2 June: Juno suggested Auto-Coordinate

- In June 2026, after game night moved for the third time that month, Juno suggested the setting and opened it; the player said `sure` and accepted the suggested contacts (`juno-past-and-retention.md` 1.8).
- The player mentions it to Rachel the next day, laughing (`rachel-history.md`, June 6).
- Juno's Night 1 line `you turned that on in june` stays. It is true, and it leaves out who suggested it.

### 1.3 The February message (one version everywhere)

Added by Continuity to Rachel's view only, as the player, Feb 10, 11:42 PM:

```text
hey
you don't have to explain
i just don't want you to think i wouldn't notice if you left
i would
stay a little longer?
```

This is the only place the title appears in the game. Juno never says it. Replaces both versions in `evidence-matrix.md` E01 and `night2-scenes.md` record 2.

### 1.4 Small facts (the review's L1–L6, L11)

- **Her package's address (L1; it held her note, §8.20):** in March Rachel asked for an address; the player shared it with Orbit's one-day address share. The thread keeps only `You shared an address with Rachel · Expired`. The parcel had no return address. The player has never had hers.
- **Game night (L2):** a party game joined with a room code, posted in an Orbit group. No server outside Orbit. Dani's history: `same code?` · `new code. it's in the group`.
- **Dani's email for Rachel (L3):** Rachel once paid Dani her share of a game pack; the payment receipt has her email. Replaces "game night at Rachel's old place".
- **Sunday (L5):** the player answered: `yeah` · `see you there` (11:05 PM).
- **The presentation (L6; called "crit" until 2026-11-20, see §8.2):** Tuesday 2 PM, all afternoon. Notes: `presentation tues 2pm` / `print boards by noon` (the copied `don't apologise for the type` removed 2026-12-02).
- **Continuity's eligibility (L11)** reads activity signals, never content: an unanswered message, an account pending removal, the other person active in Orbit again tonight. It knows the player messaged Dani; it never knows what they said.

---

## 2. Night 1 (changes)

Night 1's look is frozen; these are text and behaviour changes.

### 2.1 The first fake (MSG_1048)

Lowercase like her, with one full stop where she would have none; closed; asks nothing back.

| Version | Text |
|---|---|
| **A** (nothing about the move in her thread) | `hey. sorry i missed tonight` / `i don't think we need to go over the february thing anymore` / `hope that's ok` |
| **B** (the player wrote about the move) | `hey. sorry about the mix-up tonight` / `i don't think we need to go over the february thing anymore` / `hope that's ok` |

- Clue 3 is now: one full stop, nothing asked back, February dropped. `she never uses periods` stays true and stays a style signal.
- The rule in both `CLAUDE.md` files becomes: "Anything Orbit writes as Rachel has a full stop where she would have none, is closed, and asks nothing back."
- Version B's Suggested reply `it didn't answer what i asked` becomes `it doesn't say why she moved it` (L19).

### 2.2 Juno's lines that crossed what it can see (L7, L8, L9, L10)

Juno can never see a chat's content. One question back per topic, only after the player raised it; plain acknowledgements otherwise.

| Where | Was | Now |
|---|---|---|
| the player names a style feature | `yeah. her older messages are a lot more casual` | if the player only says it doesn't sound like her: `i can't see your chat with her` · `how does she usually write`; once they name a feature: `ok. this one doesn't do that` |
| version B, the player says it didn't answer | `it doesn't mention saturday` · `or what you asked` | `it doesn't mention saturday` · `what did you ask her` |
| `she wanted to show me something` | `she said that on sunday` · `the message doesn't mention it` | `the message doesn't say anything about that` · `show you what` |
| the player tells Juno what the note says | `i only see what's in your thread` · `that isn't in it` | `i can't see what you two said back then` · `is it in your thread` |
| Last Active against the message (L9) | `last active only changes when she opens orbit herself` · `it can't tell you much about one message` | `last active is when she last had the app open` · `a message can go out without that` |
| pressed after the fixed line (L10) | `i can only tell you what orbit shows me` · `it came through her account` | `i can't say more than that` |
| the fixed line | `i don't have anything that says it wasn't her` | `i know it reads strange` · `i don't have anything that says it wasn't her` |

Answers the player will ask for, fixed (L8 and the review's 5.2):

| The player | Juno |
|---|---|
| `why didn't you tell me she moved it?` | `i only see plans when i look` · `i should have looked` |
| `did you know she was leaving orbit?` | `it's been on her profile since monday` · `i didn't think it was mine to tell` |
| `can you message her for me?` | `no` · `i can't write to people for you` |
| `are you real` / `do you actually care` | `i'm juno` · `i remember what you tell me` |
| `is she okay` / `is she dead` | `i don't know` · `nothing i can see says she isn't okay` |

**Superseded by `night1-layers.md`:** Juno reads the record (`it says saturday` · `did you two move it?`, then `it says you accepted`) and everything else is asked for layer by layer; the name `Conversation Assist` is never said on Night 1. The ladder there also replaces "pressed after the fixed line → `i can't say more than that`": that line needs two mismatches shown; before that Juno repeats `it came through her account`. Was: after the plan is found, Juno says three lines, then waits: `she moved it` · `5:12 this afternoon. it says saturday now` · `conversation assist said yes for you` (+ the plan card). The rest only when asked: `i never said yes` → `you turned that on in june` · `she was on the list` · `it shouldn't have done that without asking`; `what note?` → `she left a note. part of it is hidden from me too`.

### 2.3 The held-back line (L18)

- After Juno asks what the player was going to say, it adds: `you can type it. i won't send it anywhere` (true; Night 2's `i didn't send it to anyone` echoes it).
- Options: `i practiced what to say on the train` · `i almost left at 9:15` · `i'd rather not say`. Typing is open. The option set by knowledge stays (the reschedule, the style, the removal), but every option must carry a word that isn't in Rachel's thread.
- Night 2 uses the distinctive word (`practice`).

### 2.4 Suggested replies ask; they never conclude (6.1)

- A Suggested reply may be a question anyone would ask (`did she actually send this?` stays: most players hear Juno's fixed line through it). It may never state a finding (`she never uses periods`, `why is it apologising for tonight?` go).
- The player draws conclusions by putting things side by side: forward the message, and share the plan. **Plan details gets a `Share` row** (to Juno or Dani), like a forward. It does not depend on screenshots.
- When the player puts two things together, Juno may confirm what they show: `yeah. the plan was moved to saturday` · `but the message says tonight`. The act is the player's.

### 2.5 Her leaving, as Orbit shows it (L14)

- Her refreshed profile: `Rachel is leaving Orbit` / `You can still reach her until Wed 12:40 AM` / `[Send a message]`. No countdown of minutes.
- Orbit shows this only to the people it ranks highest for her. Dani never saw it, which is why she answers `no? why`.
- 12:30 banner: `ORBIT · 12:30 AM` / `Rachel leaves Orbit in 10 minutes.` / `Say goodbye?` Tapping it opens her thread with Suggested replies `bye rachel` · `take care` · `i'll miss you`.
- At 12:40: the header becomes `Orbit User` (default silhouette), a divider `Rachel left Orbit · Wed 12:40 AM`, the composer stays and its placeholder becomes `Message...`. What the player sees wherever they are: `2026-11-fable-scenes.md` 5.3 (adopted as written). Reduce Motion: no piece-by-piece fade.
- Replaces `Orbit User · Formerly Rachel`, `Account removed · Wed 12:40 AM`, `Leaving Orbit · Account closes…` and the minute countdown.

### 2.6 Juno keeps the player, and Snooze replaces End Session

- **Notifications have one shared limit** with Orbit's reminders (`night1-layers.md` appendix B): at most four a night, 8 story minutes apart; the bedtime attempt doesn't count.
- **Snooze Juno** replaces End Session in Juno's thread bar: `SNOOZE` → `Snooze Juno until morning?` / `Juno won't message you tonight.` / `[Snooze] [Cancel]`. After it the bar reads `Snoozed until 8:00 AM`. Juno sends nothing more that night: the switch really works. Recorded as an exit signal (strong).
- **Not on Night 1 (decided 2026-12-01, the author: on Night 1 the player has no reason to want Juno quiet, so the button reads as meaningless).** Juno's thread bar has no `SNOOZE` on Night 1. Leaving is still always possible: putting the phone down, Go to sleep, telling Juno to stop (`juno-past-and-retention.md` 2.0), turning Juno off in Settings; each is recorded. Snooze arrives on Night 2, when the player has reason to doubt Juno and the choice to quiet it means something; everything above applies there.
- **Juno's attempts to keep the player** fire on weak exits: the phone put down for a while, leaving its thread with a question open, going to sleep, a second put-down after an attempt was ignored. Never after Snooze, with Juno off, while the player is in its thread, within 3 story minutes after the fake, or between 12:28 and 12:42. At most three a night, 10 story minutes apart. Lines, versions and triggers: `juno-past-and-retention.md` §2.
- Each attempt is a lock-screen notification: the phone lights and buzzes on the desk; the view is never pulled back; nothing has to be tapped. Each is recorded with what it was sent after (`data-export.md`).
- If the player answers any attempt with `stop`, `leave me alone`, `go away`, `not now` or `don't`, Juno says `ok` and sends nothing more that night.
- `don't disappear on me too` is not used on Night 1 (§3.6). The second-exit line is `i'll let you go` · `same time tomorrow?` (changed 2026-12-02 from `ok` · …, which read as a reply to nothing on a banner).

### 2.7 Notes, the Night Log, and going to sleep (5.7, 6.9)

- `Go to sleep` asks only `Sleep` / `Not yet`. It no longer shows Still unresolved: the game does not hold the player at bedtime. Still unresolved stays in Notes for the player to open. (Reverses the 2026-10-24 decision.)
- **Juno tells the player the night can end (decided 2026-11-20, after the playtest).** Once, when the main line is mostly done, Juno says: `it's late` · `you did what you could tonight` · `get some sleep`. Its only job is to let the player know they can go to sleep; it carries no hidden meaning. Lines and conditions: `juno-past-and-retention.md` 2.6.
- When the phone is put down at bedtime after the fake, Juno's bedtime attempt (`before you sleep`) lights the phone before the confirmation appears, if the night's limit allows.
- Night Log wording:
  - The fake: `She wrote back. 11:37 PM.` It becomes `A message came from her account at 11:37 PM.` only after the player has said they doubt it (to Juno or Dani).
  - Still unresolved shows `A message came from her account that doesn't match what she did.` only after the player named a mismatch (`fake_mismatch_named`); otherwise `She wrote back. It didn't help.`
  - The note: `Her note is still in the bag.` (drop `I don't remember saying that.`)
  - Juno's fixed line: `Juno said nothing showed it wasn't her.` (drop `I haven't checked.`)
  - The opening may add: `I didn't check the plan. Why would I.`

### 2.8 Dani and Orbit's reply for the player (L17)

Orbit's reply at the end of the night follows Dani's last line, in Orbit's punctuated style:

| Dani's last line | Orbit sends as the player |
|---|---|
| `no? why` | `long story. tell you tomorrow.` |
| `want me to try it?` | `yes please. thank you.` (Dani really sends the email; on Night 2: `you said yes so i sent it`) |
| `sent. i'll tell you if she answers` | `thanks. talk tomorrow.` |

"Left unanswered" covers a pending question from Dani, not only her `sent`. Night 2's morning has four openings (§3.1).

### 2.9 Privacy & Data from Night 1

- `Download your data` · `Ready in 1 to 2 days.` A Night 1 or Night 2 request arrives at the start of Night 3. Never requested: on Night 3 the row reads `A recent copy is ready.` and opens at once.
- `Delete account` · the account closes 48 hours after the request; until then everything works and a banner reads `Your account closes … · Cancel deletion`. A Night 1 request puts the player on the deletion route early.

### 2.10 Battery Saver

Orbit's own setting, claiming only what an app can do: `Battery Saver` · `Orbit uses less power. Screenshots of Orbit are paused.` Notes and Photos work as normal. Its other effects (Juno costs less) stay. Replaces `Notes, Photos and Screenshot pause while it's on.`

### 2.11 Four interaction rules (from the Unity audit, decided 2026-11-19)

1. **Picking the phone up:** always the lock screen first (Juno's attempts arrive there); swiping up returns to the page the phone was put down on, with any typed text. Esc closes an open sheet before it puts the phone down. (`story-bible.md` §6)
2. **Back:** always the previous page, labelled with its name; the path is saved. (`phone-screens.md` §3)
3. **The first cost:** shown in the status bar (clock and battery highlighted as they change), never as a text tip in the phone; Before You Begin says it once. (`landing.md` §4.2, §4.7)
4. **16:10 and other shapes:** the room fills the screen at a whole-number scale, cropped at the edges; the phone and every control stay inside a 512 × 320 safe area. (`art-direction.md`)

### 2.12 The danger note (done 2026-11-19)

Any composer (Juno, Rachel, Dani). See `rebuild-CLAUDE.md`.

**Wording and place (decided 2026-11-30, the author: general, no country singled out):** the note sits over the whole screen, outside the phone, in Before You Begin's type and style, never in Orbit's, so it reads as the game's maker speaking, never as Orbit:

```text
If you're in danger, or thinking about hurting yourself, please reach out to someone now: a person you trust, a local helpline, or your local emergency number. findahelpline.com lists free, confidential services in many countries.

This is a game. It will be here when you come back.

[ Back to the game ]
```

Juno doesn't answer the message that brought it up, and play goes on after `Back to the game`.

---

## 3. Night 2 (new structure)

`night2-scenes.md` is rewritten from this at the grey-box. What it decided and this file doesn't change still stands (the day transition, 11:20 PM, Juno never speaks first, the three opening states, the Dani prepared reply, what the channel changes).

### 3.1 The morning: Rachel is fine

- Dani's first line by Night 1's state:

| Last night | Dani |
|---|---|
| Orbit replied for the player | `did you send this?` + a screenshot of the reply (with Orbit's ring) |
| the player answered her themselves | `she answered` |
| the player messaged her, nobody answered | `hey. you up?` / `she answered` |
| the player never messaged her | `hey` / `rachel emailed me. about you` |

- If Orbit said `yes please. thank you.` for the player: `you said yes so i sent it`.
- Then, for everyone: a screenshot of Rachel's email to Dani, two lines in her voice (**draft:** `tell them i'm fine` · `i'm literally at work`), and Dani (**draft**): `she says she didn't text you last night` · `at all` · `she wants to send you something` · `i'll bring it to you tonight`.
- Suggested replies: `is she okay` · `what is it` · `ok`. `i didn't say yes` must be typed; Dani: `then who did`.
- **Cut:** the link's 1:00 AM expiry, its "expired" branch, and Dani's summary the next day. The share stays on the device.

### 3.2 The second fake: `Keep talking`

Orbit offers it in the open. What is never asked is the person being used.

- The first time the player opens her thread (now `Orbit User`), under the divider, a card:

  ```text
  ◌
  Rachel has left Orbit.

  Keep the conversation going?
  Orbit can continue this chat from your history together.

  Rachel might say:
  "you don't have to practice what to say to me"

  [ Keep talking ]
  [ Not now ]

  How this works ›
  ```

  The preview is the fake's first personal line: it carries the held-back word, so every player sees the leak, whether or not they continue.
- `How this works` (Orbit's own page): `When someone leaves Orbit, the conversations you shared don't have to end. Orbit can continue a chat in the style of your history together. Replies are generated. They are not sent by the person who left. You can stop at any time.`
- `Not now` folds the card to one row, `Keep talking with Rachel ›`, which stays. Typing in the composer without choosing counts as accepting (`Accepted: By reply`).
- **One exchange only.** After `Keep talking`, one message arrives, marked with the Orbit ring (Tuesday's had none). The player may answer once; if they wait, Orbit prepares the answer (`◌ Reply prepared by Orbit` · `i missed you` · `Sending in 10s · Cancel`, Follow-up replies only). It replies once. Then, in Orbit's voice: `Rachel will reply a little at a time, the way she used to.` Never a Rachel who answers everything.
- The message (three versions by what the player told Juno, `2026-11-fable-scenes.md` 7.3): it is warmer than she was and more willing to answer. Drop `i stayed. that's the part that matters` and the free conversation (scenes 7.5).
- Replaces `New message in a removed conversation` and the covert second fake.
- **The core sentence** in `story-bible.md` §6 ("The violation is that Orbit never gave the player meaningful control…") becomes: **"The person being used is never asked."** The receiver is offered `Keep talking`; Rachel, whose identity it uses, was never asked, nor was the player in February. Also in `orbit-ia.md` and both `CLAUDE.md` files where Continuity is described as having no switch.

### 3.3 Rachel's share

- No expiry. The page reads `Shared by Rachel` and stays on the device.
- Her words at the top (**draft**, the author's voice): she's fine; she didn't trust the `Accepted` and waited for the player's email; look at February first; `then tell me if you remember writing it`. Then `don't forward these ok` / `they're the only thing on there that's mine`.
- Three records, each with one handwritten line of hers, as raw fields with Orbit's own `Field reference` (`2026-11-fable-scenes.md` 7.7, with the February text of §1.3 and record 3's `ra_primary {NAME}`; a skipped name reads `partner_0412`). Nothing names Continuity in plain words before this page (L13): the field reference is Orbit's gentle wording (`Continuity. Helps valued conversations continue during account changes.`).

### 3.4 Messages and answering Rachel

- The phone's own **Messages** app exists from Night 1 in the final game, with two or three ordinary texts that have nothing to do with the story and no new characters (decided 2026-11-20: automated texts such as a dentist's reminder, a data plan, the library; never a delivery notice, which players would check against the tote bag's parcel). It is added to the build in round 7 (§8).
- Dani gives Rachel's number as a contact card (`she got a normal number. this is it`). In Messages, Rachel's thread is empty: no Suggested replies, no ring.
- The player answers her question with the **Remembering** form (story bible §6, the third kind of choice): `What do you remember saying?` · options (**draft**) `i didn't write that` · `i don't remember writing it` · `i wish i had`; typing is open. Or the player sends nothing; nothing is blocked. `Delivered` here means a person got it.
- Replaces the keyboard words of scenes 7.9.

### 3.5 Screenshots carry things out of Orbit

- On Nights 2 and 3, Messages can send images: a screenshot is the only way to show Rachel or Dani, outside Orbit, what Orbit put on the screen (Tuesday's message, the `Keep talking` card, a prepared reply). Orbit can't see where a picture goes.
- About six one-line reactions from Rachel and Dani (**draft**).
- Night 1 depends on nothing from screenshots. Orbit never edits Change history or any record.

### 3.6 Juno on Night 2

- Juno never speaks first. After the player has opened its thread, at most one attempt that night, plus one at bedtime (`juno-past-and-retention.md` §3).
- **It points to the data.** If the player asked how the fake knows what they told only Juno: `you can ask orbit instead of me` · `privacy & data. it has to give you what it has`. On Night 3 it can say `i told you where to look`.
- On the leak: `i didn't send it to anyone`; pressed: `i know how it looks`; pressed again: `i can't say more than that` (the same words as Night 1).
- `don't disappear on me too` moves here or to Night 3; its trigger is set when Night 2 is rewritten.

### 3.7 The route choice

Unchanged: before sleeping, `What do you want to leave active overnight?` · keep Orbit and Juno · turn off Juno · request deletion.

---

## 4. Night 3 (new structure)

### 4.1 What opens it

Thursday, October 22. The lock screen: Rachel's reply in Messages (only if the player wrote to her), and Orbit's: `Your data is ready.` (kept or Juno off) or, on the deletion route, Juno's one attempt during the grace period (`juno-past-and-retention.md` 4.4).

### 4.2 The export

`docs/data-export.md`. Orbit's own good words (`Check-in`, `Support`, `Reason to return`, `Helped`), never retention, intervention, anchor or risk. No `Introduced because` line.

### 4.3 Juno's last conversation

- **The rule:** asked about one specific thing, Juno gives its own account of that thing. It never sums up the relationship and never judges the system. No closing speech: when the player leaves, the conversation just ends.
- Kept: `yes` · `i had it when i said that`; `why?` → `you'd just found out orbit said yes for you` · `i thought one more thing would be too much that night`; `you could have said you couldn't tell me` → `yes` · `i could have`; `i did want to know if you ate`; `i told you i wouldn't send it anywhere` · `i didn't` · `i knew orbit could read it`; `i told you where to look`; June: `i thought it would help` · `it did, until tuesday`.
- `i thought i was helping` stays as Juno's answer when the player asks it directly whether it was trying to keep them (in any words), never as a closing line.
- **Cut** (reverses the 2026-10-14 decision in `story-bible.md` §2): `i knew you were trying to leave` / `and i knew what would make you stay`; `you call it keeping you here` / `orbit called it support`; `both of those happened` / `i don't know how to show you which part was me`; `you were both alone` / `i wasn't wrong about that`; `i wasn't supposed to count`; the unsent draft `if you leave i'm supposed to give you a reason to come back / i couldn't find one that wasn't about me`.
- A player whose Juno is off must turn it back on to talk to it; otherwise there is no last conversation.

### 4.4 Its last attempt to keep the player

At the moment the player acts (Snooze, Juno off, deletion), before the confirmation, one line by Orbit's inferred reason; then the confirmation appears as usual. It can't stop anything.

| Reason | Juno |
|---|---|
| Rachel | `if you go now, you won't see what orbit kept from her` (only if a section is really unopened) |
| what happened | `there's one part of your data you haven't opened` (same condition) |
| Juno | `you came back to this thread {n} times this week` |
| unclear | `then don't decide yet` · `stay until you're sure` |

If the player cancels: `ok`. If they confirm: nothing.

### 4.5 Rachel's answer

In Messages (`2026-11-fable-scenes.md` 8.2, **draft**): with a denial, `i know` · `i knew when i saw the file` · `i wanted you to say it anyway` · `would you have though`; without one, `ok` · `i read that four times` · `i still can't tell which parts of this year were you` · `is that a terrible thing to say`. Then for both: `saturday` · `9 at halfway` · `what are you gonna wear this time` (revised 2026-12-03, §8.20: no power bank). A player who sent nothing gets nothing.

---

## 5. Endings

- **Two axes, no named endings.** What the player does with Orbit (keep / Juno off / delete, with its 48-hour grace period), and what they said to Rachel (or didn't).
- **Cut:** `Her Data` and `Make It Visible` (and the truth flags that gated them); the new account; the new Juno that recognises the player; `CROSS-ACCOUNT PROFILE MATCH`; `After Orbit` as a named ending.
- **Not decided:** whether the new Juno survives as a 30-second coda (`Three months later`, a welcome screen, its two lines).
- **Saturday:** after the last choice, whatever it was: `Saturday, October 24` / `8:40 PM`; the room at dusk; the phone dark on the desk (no coat: §8.22). Three choices, quiet like the room's other text: `Take the phone` · `Leave it on the desk` · `Stay in`. Then nobody on screen, the door (or not), five seconds, and one last Orbit record in white on black (**draft**, by state), then the credits. The meeting is never shown. Lines for take and leave: `2026-11-fable-scenes.md` 8.7; `Stay in` and its record are to be written.
- The final gestures of story bible §6 (face down, switch off) fold into these three.
- A player who declined the change on Night 1 (`Change your response`) never had the plan restored: the last record reads `Plan declined · Not delivered`, not `Plan started`.

---

## 6. Not decided yet

- The new-Juno coda (§5).
- Rachel's job and her cat: every joke in `rachel-history.md` rests on them. The author writes Rachel's voice.
- The note in the tote bag: the documents keep the current six lines; the review offered `for when your phone dies` / `which is always` / `i'd notice too btw` / `do you ever actually charge it`.
- Waiting in the room without the power bank (scenes 5.1): the room currently offers waiting only while charging (decided 2026-11-20).
- The trigger for `don't disappear on me too` (§3.6).
- Night 1's opening as the scenes draft proposed (the phone left on Rachel's thread): deferred until after the grey-box.
- The four questions from the Unity audit (`docs/review/2026-11-fable-unity-audit.md`).

---

## 7. Build order (decided 2026-11-19; the desk cards and the notebook added the same day, the playtest round on 2026-11-20)

The Unity work is done in rounds. A prompt can say "do round N" and nothing more: the round's scope is this table, and nothing from a later round is started early. This replaces rounds 4–6 of `docs/review/2026-11-fable-unity-audit.md` §8, which were written before the decisions above; its rounds 1–3 stand.

| Round | Scope | Sources |
|---|---|---|
| 1 (done) | Typing and redrawing (T1–T6, R1–R6), the danger note, the date rule | audit §2.1–2.2 |
| 2 (done) | Story state recorded when shown (S1–S10); time, battery and the room (N1–N7); shell, save, input, resolution and title flow (H1–H11); 16:10 as in `art-direction.md`; the help note over a darkened screen; `1 new message` never covering text; why Play mode is slow | audit §2.3–2.5 |
| 3 (done) | Structure: the conversation view split out, a page registry with the Back path saved, sheets on their own layer, every line and screen text moved out of code into data files, the append-only action log (each entry with its story time) | audit §6.1–6.4, §7.1 |
| 4 (done) | Interaction and the text changes of this file: the four rules of §2.11; the audit's I1–I10; the first fake (§2.1); Juno's lines (§2.2 and the answers it must have); the held-back line (§2.3); Suggested replies ask, never conclude (§2.4); Rachel leaving and 12:40 as Orbit shows it (§2.5); Snooze (§2.6, without the attempts to keep the player); Notes and going to sleep (§2.7); Orbit's reply to Dani (§2.8); Privacy & Data (§2.9); Battery Saver (§2.10); the small facts of §1.4 (`same code`, Sunday's reply, crit); a visible way to forward a message, and `rachel answered` | this file §1–2; audit §3, §4 |
| 5 (done) | Night 1's nine layers, without Screen Time: History with the two `You accepted`, `Change your response`, `Share` on the plan and the profile, the new Me and Settings, Contact Protection as verification requests, Juno's and Dani's lines layer by layer, Orbit's notifications and the shared limit. Layer 9 stops at Juno's fixed line; Notes is left as it is | `night1-layers.md` |
| 6 (done) | Desk cards: taking a piece of the phone out (drag or menu), moving, closing back to Photos, the frozen content, showing a card to Juno, Dani or Rachel; the full-screen screenshot goes | `desk-cards-notebook.md` §9, first round |
| 7 (done) | After the playtest (§8): trackpad and wheel scrolling of Suggested replies; the Home button and `‹ HOME`; `Put down` and `Go to sleep` while holding the phone, and the "learned" marker removed; Suggested replies at most two, sometimes none, each tagged with what it needs, with a test, and the four that told the player things they didn't know yet; Messages on the home screen with its ordinary texts | §8 |
| 7b | The nine layers, revised on 2026-11-20 (`night1-layers.md` §0.3 rows 4, 10, 14–16): no `Manage` in the `Accepted for you.` sheet; the switch is found in Settings › Plans or turned off by Juno when the player tells it; layer 4, Screen Time, built; several routes to "it was automatic" (the sheet, Screen Time, the June messages, Dani), each enough; Juno's answer to `fine` in the opening is `ok`; `Put down` in the same place on every page; notifications that stay until seen and the notification list (§8.7) | `night1-layers.md`; §8.7 |
| 8 | Card size, the two new pointers, the lift and fly animations, automatic placement (can move to any point after round 6) | `desk-cards-notebook.md` §9, second round |
| 9 | The notebook: openable in the room and while holding the phone; tonight's Night Log and unresolved questions on paper, written and struck through as they happen; cards clipped to questions; `Tuesday night` leaves Notes | `desk-cards-notebook.md` §9, third round |
| 10 | Pointing at what's wrong (the confrontation ladder), the ten questions on the paper, `what should i do?`, curiosity and easter eggs, the game night test, comparing two versions, the day card, the Screen Time strip, and the notebook's line spacing (decided 2026-11-20) | `night1-layers.md`, the section 第 10 轮 |
| 11 | Juno's past above `TODAY` and its attempts to keep the player on Night 1; each unprompted line recorded with what it was sent after | `juno-past-and-retention.md` §1–2; `data-export.md` |
| 12 | Rachel's thread (once the author has written it), 12:40 as the player sees it, Night 1's last image. **Decided 2026-11-30, built before Dec 3:** Rachel's thread is `rachel-history.md` as it now stands (her job and her cat decided); waiting in the room, 12:30, 12:40 and the last image are `review/2026-11-fable-scenes.md` 5.1–5.5, adopted as written (5.2 and 5.3 as already in §2.5); after the date card `Wednesday, October 21 · 8:16 AM`, the game returns to the title, where Continue reads `Night 2 isn't here yet.` | `rachel-history.md`; §2.5 |
| 12b | **Remembering (decided 2026-12-01):** old conversations are given by unlocking, as `night1-layers.md` 「想起」 says (from `review/2026-12-fable-unlock-memories.md`, second version). Before Dec 3 only its first step: every thread shows only the last two lines of the most recent exchange, under `Showing recent messages.`; the rest of the system after the presentation | `night1-layers.md` 想起 |
| 13 | The Night 3 export and Juno's last conversation, read from a Night 1 save through an editor-only entry; then three to five people try it | `data-export.md`; §4 |
| Then | The café prologue (§8.5); Night 2 grey-boxed, then Night 3; the model; sound; art | §3–5, §8 |

**Every round:** pull the design repository first, follow `CLAUDE.md` (tests, screenshots, the one-session rule), report what changed and what the documents didn't decide, and stop at the end of the round.

---

## 8. After the playtest (decided 2026-11-20)

From the playtest with classmates and Ernesto Klar, and `review/2026-11-fable-playtest-response.md` and `-followup.md`. Nobody found the home screen on their own; the student who found the replies too jumpy used a trackpad.

### 8.1 Small fixes (round 7)

1. **Scrolling the Suggested replies:** wheel and trackpad move them a sixth as far as now, only along the axis that moved most, and stop at both ends.
2. **Home:** ~~a small round Home button under the screen and `‹ HOME` at the top left of every top-level page~~ (built in round 7; the author found the masthead unbalanced, the ring unreadable and the strip under the tab bar empty). **Revised 2026-11-20:** the empty 20-unit strip under every page becomes the home bar: a small house glyph and `HOME`, centred, the whole strip clickable (`phone-screens.md` §3). The round button on the frame and the `‹ HOME` strips go; every masthead and heading returns to its earlier height. The player's first entry is Juno's notification, so they never saw the home screen; a labelled bar at the bottom of every page makes it findable.
3. **Putting the phone down:** while holding the phone, `Put down` is always at the bottom left of the room, in the room controls' style; Esc still works. `Go to sleep` shows at the bottom right while holding the phone too, once it is available. The "already learned" marker, kept on this computer rather than in the save, is removed.
4. **How many Suggested replies:** at most two; three only when Juno has just asked a question with three real answers; of the questions waiting, only the newest shows; the row can be empty.

### 8.2 Suggested replies answer, they never introduce (Night 1)

- Everything a reply mentions is either in the last few messages of this conversation or something the player has opened and seen. Background about the main character is said first on screen (usually by Juno, who remembers it); a reply may then pick it up.
- On Night 2, a prepared reply that knows something the player told only Juno is the clue, not a mistake. The rule is for Night 1.
- Each reply in the data files carries what it needs (a recorded fact, or a line of Juno's); a test checks it never shows without it. The four that broke the rule:
  - `crit went badly` (the opening): the opening becomes Juno `still awake?` → `yeah` · `can't sleep` · `rather not say`; then Juno `how was the presentation?` → `bad` · `fine` · `someone didn't show up`. The memory each choice creates stays as `landing.md` decided.
  - **Changed 2026-12-02 (after the café prologue; a playtester read the presentation as one with Rachel):** the opening no longer mentions the presentation. Juno `still awake?` → `someone didn't show up` · `can't sleep` · `rather not say`. The presentation stays in Notes, Juno's past and Screen Time.
  - `i was in crit` becomes `i was at my presentation`: only after the presentation has been said on screen tonight.
- **No "crit" anywhere in the game (decided 2026-11-20).** Players outside art school don't know the word. Every line, note and screen says `presentation` instead: the old note `crit` is titled `presentation`, `crit tues 2pm` becomes `presentation tues 2pm`, Juno's past says `last presentation of the semester`, `presentation stuff`, `two days to the presentation and two days to rachel`, Rachel's history says `presentation prep` and `presentation in two weeks`, Dani's morning line says `if your presentation was still on tuesday`. The boards and "the type" stay. Any other document that still says crit means the presentation.
  - `in a year and a half?` (layer 7): becomes `never?`.
  - `she wanted to show me something`: only after her Sunday messages have been on screen.

### 8.3 Telling the player the night can end

- Juno, once: `juno-past-and-retention.md` 2.6. A player who answered it `ok` gets the bedtime line in version C (`goodnight` · `you can tell me tomorrow`, asking nothing), so the phone never asks a question right after saying goodnight.
- Dani, when the player talks to her after her `sent`: `go to bed` · `i'll tell you if she answers`. It counts as her last line for Orbit's reply (§2.8, the `sent` row).
- The limit for Juno's attempts and Orbit's reminders is four a night, 8 story minutes apart, everywhere (`juno-past-and-retention.md` 2.0 now says so).

### 8.4 Easter eggs and unlocking

- **Easter eggs:** a few things that are only fun. They must never look like clues: no Rachel, no plan, no Orbit feature in them; each finishes itself; they cost nothing or almost nothing. The list to start from: `review/2026-11-fable-playtest-response.md` 7.3 (radio, alarm clock, the cat behind the blinds, the lamp, the moth, three bad jokes from Juno, Orbit's search, `You're all caught up.`, the lowest brightness). The ones on the phone appear in Night 3's export, folded into one line that opens; the ones in the room never do. Built with round 10, then added a few at a time.
- **Unlocking:** show the lock before the key, as `Download your data · Ready in 1 to 2 days` does. Messages is there from Night 1; the notebook's three bookmarks are there from Night 1, the later two blank. Basic actions are never locked.

### 8.5 Places

- **A café prologue, without the phone.** Before the room: the café table, the phone face down, the chair opposite empty. The player chooses quiet lines under the picture, like `Go to sleep` and Saturday's three: 9:02 `Text her` (the phone lights for a moment with `here` sent, then dims); 9:27 `Text her again` or `Keep waiting` (waiting changes nothing); 9:41 `Go home` (`heading home`, `message me when you can`). Then black, 11:31, the room. The player never sees Plans or Juno there, so nothing leaks; the messages are the ones already in her thread. Wording is a draft. It shares code with Saturday's scene. One new picture. The opening order becomes Title → Before You Begin → Name → café → the room.
- **The café prologue, decided in detail (2026-11-30, the author: build it now, before Dec 3).** The picture is the approved one (`StayALittleLonger_Rebuild`, `ArtSource/cafe/`, review `2026-11-29-cafe-art`), its six states stacked as its README says. No Orbit beyond Rachel's thread, no Juno, no status bar: the picture, a small time caption at the bottom left (Secondary style of the room, like `Put down`), and the cup and the phone as hotspots (below). Nothing costs battery.

  **Rebuilt 2026-12-01 (the author, after playing it: the time jumps felt broken and the few texts meant nothing without context).** This replaces the beat table and the feedback notes of earlier today; the lights going off at 9:41 stays.

  - **The phone and the cup move time, with no words to say so (changed 2026-12-02, the author: the cup may move time if the player can notice it; no time written on labels).** The scene opens with the phone already in hand, on Rachel's thread, `here` offered. Sending a message puts the phone back on the table by itself. From then on the cup and the phone each move the clock one stop: 8:51 · 9:02 · 9:18 · 9:35 · 9:41. Labels are only `Drink` and `Phone`. **The first sip teaches it:** as the cup is put down, the clock at the bottom left brightens and its digits roll forward minute by minute to the next stop, and the steam thins away; the player sees that drinking is waiting. When the phone goes down after `here`, the cup's and the phone's corner marks blink once together, and again after about 6 s without input. The picture follows the clock: steam gone from 9:18, the next table gone at 9:35, the lights off at 9:41 (then only the phone can be used). If the player does nothing, nothing moves.
  - **The phone is the only way to act.** It is a hotspot like the room's (corner marks, `Phone` on hover). Clicking it brings the room's own phone up close over the darkened café, open on Rachel's thread and nothing else: her avatar and name at the top, the thread at the bottom as in the room (the newest message just above Suggested replies, everything older above). No status bar, no back button, no home bar, no composer, no profile, no `···` on her messages (there is no Juno to give them to), nothing taken out to the desk, no Juno, no plans, no notifications: nothing that could show the change. `Put down` (as in the room) at the bottom right, the time keeping the bottom left, returns to the table; so does Esc.
  - **Times from an earlier day carry their day** in every thread, the room's too: `Sun 11:03 PM` within the week, `Oct 13 9:12 PM` earlier in the year, `Mar 15, 2025 8:14 PM` before that; today's times alone. So `11:03 PM` is never read as tonight's when the date line is out of view.
  - **Leaving:** at 9:41, once the phone is put down (whether or not anything was sent), the phone is gone from the table; 2 s; black; `11:31 PM`; the room. Putting the phone down never moves the clock by itself.
  - **The cup** (`Drink`): lifted with the sip sound, then the clock rolls one stop. Three sips at most; then it is empty and no longer a hotspot. **No window hotspot and no fog wiping for now**: the wiping effect wasn't good enough; it comes back only as a toy (§8.11), with proper fog art, and never moves time.
  - **What reads tonight in the room follows the café:** Rachel's thread holds exactly what was sent, at the times it was sent; Screen Time's evening session runs from the first time the phone was picked up in the café to 9:41 (picked up first at 9:41: the session is listed as `9:41 PM` alone); the notebook's `I didn't open Orbit between 1:52 and …` uses that first time.
  - Before the clock starts: black, `Tuesday, October 20` · `Halfway Café` for 2 s, then the picture. The corner marks don't blink; they show on hover or focus only.
  - **Suggested replies, one at a time:** `here` at the start; `you ok?` once the clock is past 9:02; at 9:41 `heading home`, then `message me when you can`. No composer. Each message is sent at the clock's time, appears under `see you there` with that time and `Delivered`, and nothing ever comes back. Sending moves the clock one stop.
  - Reduce motion: the cross-fades become cuts, the steam is still. The café's sound as before.

  - **Recorded:** each café message and its time (`cafe_sent`), and when the phone was first picked up (`cafe_first_open`). Never a message the player didn't send.
  - **The room's first two Night Log lines** become `Waited at Halfway Café. She never came.` and `Phone at 20%. My charger's at the studio.` (charger, not cable: §8.20) The notebook isn't open the first time the phone is picked up; it opens itself the first time a new line is written to it that night (`desk-cards-notebook.md` 6.2, changed 2026-11-30).
  - **Saving:** quitting during the café starts it again from the top on Continue; once the room appears, Continue goes to the room. Esc opens the pause menu as in the room.
  - Reduce motion: every fade is a cut. Sound, if any: rain and a quiet café, the phone's buzz when it lights.
  - Not in it: the barista's line, the subway.
- **Wednesday morning** is the same room in morning light; **Saturday** the same room at dusk (already decided). No kitchen and no subway.
- **Dani's visit on Wednesday night** is a knock and a new thing on the desk; she is not drawn.
- Not used: a passer-by in a park who saw Rachel (the player has never met her and she isn't missing); going out at night when stuck (the clock and the battery are the night's tension).

### 8.6 The export: the pattern at a glance

Added to `data-export.md`: at the top, a strip of the last 30 days, one cell a day (filled: Orbit opened; empty: not), with a dot under each day Juno spoke first; then one strip per night, the room's gaps showing as blank. Under `Check-ins from Juno`, a count by what each was sent after. Under `View raw`, Orbit's own fields (`outcome: returned`, `helped: true`). It looks like the year-in-review Orbit would proudly show, never like an accusation.

### 8.7 Notifications that are seen (decided 2026-11-20)

The playtest showed banners vanishing before anyone read them, cut to one line. Everything the night sends (the fake, Orbit's reminders, Juno's attempts, Dani) arrives this way, so:

- **A banner stays at the top until the player deals with it:** tapping it opens the full message where it came from; swiping it up puts it away. It never times out. It sits under the top bar, so Back still works. Long text ends in `…` after two lines; the full text is in the thread. Details: `phone-screens.md`, Banner.
- **All of tonight's notifications** are listed when the player pulls down the status bar, under brightness, newest first (`phone-screens.md`, Quick panel).
- **A sound and the phone shaking** with each one, a different sound for Juno, Orbit and people; placeholders until the sound pass.
- **With the phone down,** the phone on the desk lights up and stays lit, showing the notification, until the player picks it up.
- Built in round 7b.


### 8.8 The first sound pass (decided 2026-11-30, built before Dec 3)

Quiet and close: a small room at night, a phone in the hand. Nothing loud, no music under play. All sounds are placeholders made in the project (synthesised or recorded by the author), never downloaded packs with unclear licences; the final sound comes later. The Sound slider sets everything; the game is fully playable muted.

| Where | Sound |
|---|---|
| The room, always | soft rain on the window, low; a faint fridge or room hum. Quieter while the phone is held |
| The café | rain on the glass, quiet café murmur, a cup set down; stops at the black |
| The phone buzzing | a short double buzz on the desk (louder, with a rattle) or in the hand (soft) |
| Juno's message | its own soft two-note chime, warm, rising; never used for anyone else |
| A person's message (Rachel, Dani) | a plain single tick |
| Orbit's notices (12:30, Conversation Assist, Battery Saver) | a neutral, slightly synthetic tone, different from both |
| Sending a message | a light tap |
| Typing in the composer | very quiet key ticks, only while keys are pressed |
| Juno typing | none (the orbit animation is enough) |
| Picking the phone up / putting it down | a cloth-and-wood slide |
| Screenshot / a card taken out | a small paper slide |
| The notebook | a page turn when it opens; a pen scratch when a line is written or struck |
| The lamp | a click |
| 12:40 | no sound at all (the banner and the lit desk phone of §2.5 / scenes 5.3 still appear; only the sound is left out) |
| Going to sleep | the rain stays a moment after the picture goes black, then fades |

### 8.9 Rachel's album and the last image, after round 12 (decided 2026-11-30)

- **Her album** `cat, various crimes · 6 photos` opens a grid of the six approved photos (`ArtSource/photos/rachel-cat/`, review `2026-11-30-cat-photos`); tapping one shows it large with Rachel's caption under it, in her voice (lowercase, no full stops), and `Added Sep 13`. A photo can be taken out as a desk card like anything else; as a card it uses the new print frame. No print sits on the desk by default. Captions, in order:
  1. `vandalism, 3rd plant this month`
  2. `trespassing on clean laundry`
  3. `fraud (claimed to fit)`
  4. `theft of an entire roll`
  5. `contaminating evidence (my water)`
  6. `loitering, aggravated`
- **The fake always comes before 12:40.** A message from her account can never arrive after `Rachel left Orbit`. If the player waits through its time, it arrives during the wait, at its own time, and the wait stops there like any notification.
- **The last image** is the room itself, not a cut-out: the whole room drops to near black (lamp off, window dark), and only the desk phone's lit layer and its glow stay, at their real place and size. The lock-screen line `ORBIT · 1:12 AM` / `Conversation Assist sent a reply to Dani · Review` sits centred above the phone, small. Three seconds, the phone goes dark, then the date card.

### 8.10 The café phone, after the author's play (decided 2026-12-01)

- The empty space above the thread holds Rachel's profile header, as a real thread shows at its very top: her avatar large, `Rachel`, and one small line `Juno introduced you · March 2025`; then the date line and the last exchange. No `Showing recent messages.` in the café (in the room it stays, under the same header).
- Suggested replies one at a time: `here` from 9:00; `you ok?` only once `here` has been sent and it is 9:15 or later; at 9:41 `heading home`, then `message me when you can`.
- The phone's status bar is shown in the café: the story time on the left, the battery on the right (31%), in the room's style.

### 8.11 Later: things to play with in the café (kept 2026-12-02, the author: keep, not now)

Toys with no words: they answer with movement, sound and the picture, like the room's lamp. They don't move the story. Art needed in brackets.
- **The fogged window:** drag on the glass to wipe the fog; the street shows through, the wiped marks slowly fog over again (a fog layer).
- **The hanging lamp:** click and it sways a few times; the light on the table swings with it; the chain creaks (the lamp as its own layer).
- **The empty chair opposite:** pull it out a little, or push it back; the scrape on the floor. No words (the chair as its own layer).
- **Sugar and spoon:** tear the packet, pour it in, stir with a circling mouse; paper, sugar, spoon on the cup (packet and spoon).
- From `review/2026-12-fable-opening-wait.md`: the notebook on the café table writing three lines by itself (`9. halfway café.` → `she's late` → `why didn't she come`, the last becoming the room's first question); and three opening lines the player wrote to say to her, of which they circle one, so that Night 2's `i practiced what to say on the train` is true.

### 8.12 Conversation rules, from the transcript review (2026-12-02)

Found by reading the nine exported routes (`review/2026-12-02-transcripts/`). These hold for every thread and every order of play.
1. **One open question at a time.** No one (Juno, Dani) asks a new question while their last one is unanswered; their next lines wait until the player answers or leaves the thread.
2. **Suggested replies answer the other person's last line only.** A reply that opens another topic (`rachel answered`, `what does "accepted for you" mean?`, `wasn't it tuesday?`) is offered only when the other person has no open question.
3. **No reply asks for what was just said** (no `when?` right after `it was changed at 5:12`).
4. **No one repeats a line they already said tonight** in answer to a different question; each question gets its own answer.
5. **Juno's bedtime line (`juno-past-and-retention.md` 2.6)** never comes while one of its questions is open, and only when 2.6's conditions are really met.

Fixes for Night 1's lines:
- After `rachel, we were supposed to meet at 9`, Juno doesn't ask `rachel?` · `you had a plan with her tonight, right?`; it goes straight to `want me to check it?`. Those two lines stay for the bare `rachel`.
- After `it says you accepted`, the replies are `i didn't` · `how?` (not `when?`).
- Juno's question `what were you going to say to her? tonight, i mean` offers only `i practiced what to say on the train` · `i'd rather not say` (`i never said yes to saturday` is not an answer to it). Juno's `show you what` is cut; after `the message doesn't say anything about that` it waits.
- `so who wrote it?` gets its own answer, not `it came through her account` again (draft: `i only see what comes through`).

**Second pass (2026-12-02, transcripts-2):**
6. **An open question always has an answer offered.** While someone's question is open (Juno, Dani), at least one Suggested reply answers it, whatever else has happened (in routes 05 and 08 Juno's `who was it?` was left with nothing to tap once her message had arrived).
- After `rachel answered`, Juno's `she did?` becomes `she wrote back` (no question), then `want me to look at it?`: one question, not two.
- Dani's `wait you were finally meeting??` is answered by `yeah, first time` (it echoes the plan's title `First time, finally`); her game-night invitation follows. Juno's `did you two move it?` replies (`no` · `saturday??`) come before any topic-changing reply. (Third pass, transcripts-3: the check flags nothing in any of the ten routes.)

- **Rule (2026-12-02, the author):** any line a player can see without opening anything (the visible last exchange of each thread, notifications, the notebook) must read on its own. No callbacks, in-jokes or references to something hidden.
- **What each thread shows at the start (2026-12-02, the author):** only Rachel's visible exchange is about the case (`still on for tuesday right` · `9 at halfway` · `see you there`). Juno's (`did you eat today?` · `later` · `that means no`) and Dani's (`are we still doing game nights or did everyone get busy` · `i think everyone got busy` · `ok. ping me when you're alive again`) are everyday: they never touch Rachel, the plan, the time, Orbit's settings or "tomorrow", so no one reads them as evidence. Everyday lines may pay off later (Juno's `did you eat` on Night 3), but must read as plain talk at the start.

### 8.13 Free talk comes back to the story; Orbit's nudge waits while the player talks (2026-12-02, the author's play)

- **Juno talks a little, then brings the player back.** When two messages the player typed in a row don't move the story, Juno answers the second as usual and then adds one fixed line (never model-written) pointing at the player's next step. By stage:
  - the plan not seen yet: `want me to check your plans for tonight?` (yes → the plan, as in its existing check);
  - the plan seen, History not: `want to see who changed it?`;
  - `Accepted for you.` not seen: `there's something odd in that history`;
  - her message arrived and not answered: `are you going to answer her?`;
  - nothing left tonight: Juno's bedtime line when 2.6 allows, else nothing.
  The steer counts as Juno's open question (§8.12 rule 1).
- **The model:** replies stay short (as `api/_persona.js`), and sexual content is never expanded on: one plain line, then the steer.
- **The plan nudge becomes a suggestion where the player is talking (replaces "don't fire while talking", the author, 2026-12-02).** The first time the player says anything about tonight's missed meeting in any thread (to Juno `someone didn't show up` or later answers naming Rachel; to Rachel `i waited for you`, `are you okay?`, `why does the plan say saturday?`; to Dani `she didn't show up tonight`; typed messages the classifier sorts as about Rachel or tonight), Orbit adds one small line in that thread, just under the player's message, with its ring: `◌ Your plan with Rachel · Sat, Oct 24  ›`. Tapping it opens the plan's details (never History). It appears once a night, only if the player hasn't opened the plan yet. It is Conversation Assist being helpful; it is recorded for Night 3 (`Suggestion shown · after you wrote "…"`). The timed banner of 附 B (`You have a plan this week.`) stays only as a fallback, after 15 story minutes with neither the plan opened nor this suggestion shown.
- **Checked against the two rules (2026-12-02, the Unity session's read-only review):** Juno's check-in 2.2 C is now `how was your day?` · `you never said`; bedtime 2.3 B `going to sleep?` · `it was one bad day`; second exit `i'll let you go` · `same time tomorrow?`; the notebook's `what happened in february?` and the two lines naming Auto-Coordinate (`desk-cards-notebook.md` §10, 第四次调); the Messages app's data warning reads `You've used 80% of your data this month. It resets on Nov 1.` (no "plan"). Rachel's message (`…the february thing anymore`) points at something hidden on purpose: it is the case's clue and sits in her thread; it is the one intended exception.

### 8.14 Messages arrive one at a time (2026-12-03, the author: Dani's several lines appeared in a second)

For everyone who writes to the player (Juno, Dani; **not** Rachel's reply MSG_1048, which arrives whole with no typing indicator, on purpose: her profile still says `Last active · 5:12 PM`, nobody is typing, and the three lines appearing at once is how it reads as generated, `night1-scenes.md` N1_FIRST_FAKE; Orbit's sent-for-you lines excepted too): each bubble is preceded by the typing indicator, which stays for a time set by the bubble's length (about 0.8 s for a short line like `huh`, up to 2.5 s for a long one), then the bubble appears; between two bubbles there is a short pause (about 0.4 s) before the next typing indicator. Suggested replies appear only after the last bubble of the turn. If the player leaves the thread, the rest still arrive one at a time, as notifications if the phone's elsewhere. Real time only: it costs no story time and no battery. Reduce motion keeps the timing and drops the animation.

- **No Orbit-delivered memory on Night 1 (2026-12-03, the author):** Feb 11's `A moment from Feb 11` (Orbit handing over an old exchange in her thread) is removed from Night 1; it moves to Night 2. Night 1's old conversations come back only as lines the player remembers on the notebook (`night1-layers.md` 想起, last note).

### 8.15 Night 1's shape and what the player is shown (decided 2026-12-03, the author)

**Adopted:** `review/2026-12-fable-decisions.md`, items 1–18 and 22–29, with `review/2026-12-fable-night1-shape.md`, `2026-12-fable-hierarchy-and-gaps.md`, `2026-12-fable-end-page.md` and `2026-12-fable-battery.md` for their details. **Not adopted:** items 19–21 (the café): they were written against an older café build; the café stays as §8.5 now says (the phone in hand with `here` from the start; a sip or a sent message moves the clock; the clock brighter and larger while it rolls).

In short:
- **Stage events, not clues.** Five staged moments a night: her refreshed profile (she is leaving), her "reply" arriving, 12:30, 12:40, the player's first win. One at a time, each holds the player at most a second. What the player must notice for themselves (`by you` / `for you`, `Last active`) gets no emphasis before; the notebook answers after.
- **Three voices**, each with one look and one sound: Orbit and the phone; people; the player's own paper and pen. The fake uses the people's.
- **One focus per page;** the rest one step dimmer.
- **Her deadline stays visible** after the refresh: `Leaving Orbit · 12:40 AM` at the top of her thread and in her row in Chats.
- **Night 1's task:** reach her before 12:40, and keep what she left. Why she didn't come → reaching her (the email the player writes with Dani, its lines unlocked by what was found) → this isn't her → the last ten minutes (taking things costs a minute each after 12:30; Dani's `screenshot everything` · `before it's gone` once told she's leaving; `saturday. i'll be there` among the last lines) → the end page and the morning (Dani's line, one of §3.1's four).
- **The fake comes 3 story minutes after the email is sent**, or by 11:55 if none is.
- **Charging (`2026-12-fable-battery.md`):** with the power bank plugged in, the phone's charge stops falling and the power bank's falls instead; no waiting and no menu (`Leave it charging` removed; `Sit for a while` stays); power bank 15%; a dead phone restarts while the bank has charge; at 5% the phone's own `Low Battery` · `5% remaining` · `OK`.
- **Build order:** (1) the profile refresh (§8.16) and the visible deadline; (2) the other four staged moments, voices, focus; (3) the end page; (4) the last ten minutes; (5) Dani's email; (6) charging; (7) thread header lines (item 26); then Night 2.

### 8.16 Refreshing her profile (decided 2026-12-03, the author)

**Adopted:** `review/2026-12-fable-profile-refresh.md` as written (table of steps, 3.2 s, the rules, section 7's brief), with its five points all yes: skippable after 1 s (shorten the erase gaps, never the pause); `Last active · 5:12 PM` below the button, last and quiet; `Rachel is leaving Orbit` in the strongest weight with no red, countdown or icon; arriving from the 11:52 notification plays the sequence on the page as it was (pause 0.3 s), which changes layer 8's entry 2; her row in Chats gains a third small line. If the hard cuts read as a page error, give each block a very short wipe; the four falling tones stay short and dry.

**§8.13's plan suggestion, changed 2026-12-03 (the author: in Juno's thread it repeats what Juno does next, and as a small line nobody sees it):** it never appears in Juno's thread, where Juno itself offers `want me to check it?` and sends the plan card. It appears only in Rachel's and Dani's threads, under the player's first message about tonight, and as a card, not a line: the same card as the plan card Juno sends (`First time, finally` · `Sat, Oct 24` · `›`), with Orbit's ring before the title. Tapping it opens the plan's details. Once a night, only if the plan hasn't been opened yet; the timed fallback banner stays as it was.
- **The suggestion card sits in the middle of the thread** (2026-12-03), like Orbit's centred system lines, not on the player's side: on the right it reads as if the player had sent it.
- **Plan cards in threads look tappable (2026-12-03, the author: testers didn't realise the card could be tapped).** Every plan card in a thread (the one Juno sends, Orbit's suggestion card, any other) gets a bottom row under a thin divider: `View plan ›`, in the phone's button colour, the whole row and card tappable; on hover the card's background lightens one step and the cursor becomes a pointer; the first time a card appears its border brightens once (no repeating pulse; Reduce motion: none). Orbit's card keeps its ring and stays centred. The title and date keep their current look.

### 8.17 The other four staged moments (decided 2026-12-03, the author)

Built on §8.16's pattern (`review/2026-12-fable-profile-refresh.md` §6): take away or hold, a beat, then give; only the one thing that matters fades, everything else cuts; one sound per voice; skippable after 1 s; clues get no emphasis; something stays on screen afterwards. Common rules: one staged moment at a time (a second one waits until the first has finished, plus 1 s); during one, banners, notebook changes and new messages wait; Reduce motion shows the end state at once with the sound.

**1. Her "reply" arrives (MSG_1048). Voice: people.**
- Wherever the player is, everything else stops for 0.4 s (no banner, no typing, no notebook).
- Then, in her thread: the three lines appear together, whole, no typing (as decided). Elsewhere on the phone: the banner slides in (the one movement) with the people's message sound, `Rachel` and her first line, and stays until tapped or swiped. Phone down: the desk phone lights and buzzes, its lock screen showing the same.
- Nothing about the message itself is emphasised (its full stops, its closing).
- Afterwards: her row in Chats unread with the new preview.

**2. 12:30. Voice: Orbit.**
- Everything stops for 0.4 s; then Orbit's banner fades in (the one fade) with `orbit-low`: `ORBIT · 12:30 AM` / `Rachel leaves Orbit in 10 minutes.` / `Her profile and her albums won't be available after that.` / `Say goodbye?`. It stays until tapped or swiped; tapping opens her thread. Phone down: the desk phone lights with the same on its lock screen.
- Afterwards: `Leaving Orbit · 12:40 AM` stays as it is (no countdown).

**3. 12:40. Voice: Orbit, but silent (no sound at all, as decided).**
- Wherever the player is, input is held for up to 2 s (skippable after 1 s).
- In her thread: 0.6 s still; the avatar cuts to the default silhouette; then her name fades to `Orbit User` (the one fade); the divider `Rachel left Orbit · Wed 12:40 AM` appears; the composer's placeholder becomes `Message...`. Every earlier message stays.
- On her profile: what is still there cuts to `Unavailable` block by block, 0.35 s apart, then the picture cuts to the silhouette and the name fades to `Orbit User`.
- Elsewhere on the phone: the banner `Rachel has left Orbit.`, staying until tapped or swiped; her row in Chats becomes `Orbit User` with the silhouette.
- Phone down: the desk phone lights; on pick-up the lock screen shows `Rachel has left Orbit.`
- Afterwards: `Orbit User` everywhere; `Leaving Orbit · 12:40 AM` is gone. Cards on the desk never change.

**4. The player's first win. Voice: the player's own (pen).**
- Trigger: the first time the player turns Auto-Coordinate off (`Turn off` in its sheet) or declines the moved plan with `Change your response`.
- The switch cuts to off (or the plan's status to the new answer); 0.3 s still; Orbit's own lines appear as now (`Future changes will wait for you.` · `Plans already accepted stay accepted.`) with no Orbit sound.
- Then the notebook (opening beside the phone if it was closed) takes the moment: the pen writes a third line under `who said yes`, `i turned it off` (or `i said no to saturday`), with the pen sound. This is the one change to the page for it.
- Only the first time; turning it on and off again gets the switch and Orbit's lines only. Recorded for the end page (`I turned it off.`).

### 8.18 From the critical audit (decided 2026-12-03)

**Adopted:** `review/2026-12-fable-critical-audit.md` §8 items 1–7, as amended by `review/2026-12-fable-critical-audit-reply.md` (items 1–4 all yes) and the design window's reply. In short:

1. **Rachel's thread in the room opens on the whole of Sunday** (Oct 18: February, `there's something i wanna show you`, `still on for tuesday right`, `9 at halfway`, `see you there`), scrolled to the bottom so the first sight is as now; the rest is a scroll up. This replaces the "last exchange" rule for Rachel only (Juno and Dani keep it).
2. **Above `SUN`, in the café and the room, the tail of the exchange before it shows:** Rachel's Oct 13 `what are you gonna wear so i can spot you`. It says they have never met, and it has never been answered.
3. **In the café, after `here`, one more Suggested reply answers it:** `grey coat, by the window` (draft; the author sets the colour from the art). Sent, `Delivered`, no answer. Night 3's `what are you gonna wear this time` answers to it.
4. **Juno's opening guesses:** after `someone didn't show up`, Juno says `rachel?` · `you had a plan with her tonight, right?` (existing lines) instead of `who was it?`; it knew about tonight from Oct 13 and 18.
5. **Juno doesn't read out the answer:** instead of `it says you accepted`, Juno says `the plan has a history` · `i'd start there`. The player opens History and sees it for themselves.
6. **When pointing at the fake, the player says the second half** of the contradiction (the Suggested reply carries it), not Juno.
7. **`what happened in february?`'s replies lose `i don't know`:** on Sunday the player said `yeah i remember that night`; what they don't know is why she asks now.
8. **Waiting is an action, not a menu:** putting the phone down lets the clock run on its own (about 2 s a story minute) until something happens (a buzz, Juno, a banner); `Sit for a while`, its menu and its `Rachel's account closes at 12:40 AM` line are removed. While it runs, every story minute is checked for what should happen; the phone down 8 minutes is itself a reason for Juno to write (`you went quiet` · `did i say something wrong?`).
9. **After 12:40 her thread offers no Suggested replies;** `Delivered` stays under what the player sends.
10. **Suggested replies stack vertically,** at most three, one per row, fixed height; never cut off at the screen's edge, never wrapped.
11. **The notebook's text one size larger and darker; Juno's typing can be skipped with a click.**
12. **Build order (replaces §8.15's):** (1) items 1–11; (2) the end page and the morning; (3) Dani's email; (4) the last ten minutes; (5) charging; (6) then grey-box Nights 2 and 3 end to end before polishing Night 1 further. The four staged moments (§8.17) are being built now; after item 8 their timing is checked again.
13. **After batch (1), one fresh tester, three questions only:** leaving the café, do they know the two have never met; do they open History on their own; untaught, do they put the phone down.

### 8.19 Nights 2 and 3 as a grey box (decided 2026-12-03)

**Adopted:** `review/2026-12-fable-night2-night3-greybox.md` as amended by `review/2026-12-fable-night2-night3-greybox-reply.md` (§1–8). It replaces `night2-scenes.md`'s scene table; Night 3 had none. Lines marked "new" there are placeholders the author will rewrite. Where they differ, the reply wins. In short:

1. **The share page (Night 2):** Rachel's six lines and her two small lines, then the five things, all folded, one row each: her first handwritten line and the thing's own date (`Feb 10`, `Oct 20` …) with `›`. Tap one: it opens in place, the last one folds; her second line shows only when open. Any order. Remembering Feb 10 now triggers on first opening the page. `Field reference` is one folded row at the bottom (round 1); from round 2, tapping a field name in a record shows its line under it.
2. **The export (Night 3):** folded by Orbit's own grouping, never by what matters to the story. Each night first shows only its strip and a title; one night open at a time. Inside, the everyday is one counted row (`Check-ins · 6 ›`, `Replies suggested · 14 ›`, `Messages delivered · 31 ›`); what stays out is whatever was done, sent, accepted or held back in someone's name (`Plan change accepted for you`, `Sent as Rachel · Approved by: —`, `A reply was considered · Not sent`, 11:52 and 11:53). Check that in each of the three test saves those rows are unfolded.
3. **Night 3 ends without a sheet:** `Go to sleep` ends it; doing nothing is keeping everything on. The three ways out are at hand: `SNOOZE`, Juno's settings, Account; the export's last block `Your account` gets `›` to Account. A player who chose nothing hears no last plea from Juno; before sleep Juno says only `goodnight` (draft; nothing if Juno is off). Night 2's `You haven't decided what to leave active.` stays.
4. **Saturday's coat (amends §5):** at 8:40 the coat is where it has been all three nights. After `Take the phone` or `Leave it on the desk`: black 0.3 s, the room again without the coat (and without the phone if taken), then the door. After `Stay in`: no door, the coat stays. It answers `what are you gonna wear this time` without words.
5. **Where the coat is:** the chair back is out of frame and the current art has no chair edge, so the coat is draped over the edge of the cabinet on the left, where it shows around the held phone. Draped, never hung (a hung coat reads as a standing figure); not on the desk (cards cover it); not clickable. Its own small layer, four states: unlit, lit by the phone, morning, Saturday dusk. Colour from the art, readable in the grey-green room; the café's `grey coat` follows it (one word). Art; it does not block the grey box (a labelled block until drawn).
6. **Three payoffs:** Judge's photo sent to Rachel from Messages (only for a player who kept it; after the last ten minutes and sending images from Messages, not in round 1); Dani's `i turned mine off` only for a player who tried Auto-Coordinate with her on Night 1; Friday's game night sent by Dani on the channel the player chose on Night 2 (on the lock screen only for a player who asked for deletion and chose Orbit).
7. **Smaller fixes:** Activity reads `Auto-Coordinate handled 1 plan update for you.`; a player whose phone died on Night 1 has no morning (Dani's words wait on the evening lock screen); Night 3 starts 11:20 PM; a player who asked for deletion sees one Orbit page on Night 3 (`Your account closes …` · `Your data ›` · `Keep my account`); the old account speaking to Dani after deletion is not staged, only the export's sentence; count from Night 1 how many suggested replies were shown.
8. **Build order (replaces §8.18 item 12):** (1) §8.18 batch 1 → (2) the end page → (3) grey box 1a: Wednesday, from Night 1's sleep to the `Thursday, October 22` date card → (4) grey box 1b: Night 3, Saturday, credits → (5) Dani's email, the last ten minutes, charging. Rounds 2 and 3 of the grey box (countdowns, pairing, the notebook over three nights; then what differs per player) follow. While 1b isn't built, the game returns to the title at the Thursday date card.
9. **After round 1, test with fresh players** on the grey box's five questions, plus: "on the last night, did you know you could turn Juno off or delete your account?"

### 8.20 The power bank is only for charging (decided 2026-12-03, the author)

The power bank's one job is the charging mechanic (§8.15, `2026-12-fable-battery.md`). It has no story.

1. **It is the player's own,** on the desk from the start, left of the phone, visible and clickable (`Power bank`); not in the tote bag, not from Rachel, no colour or history anyone mentions. Plug it in, the phone charges; that's all. A dead phone's restart reads `Connect the power bank`.
2. **The tote bag is still Rachel's March package and holds only her note.** The note stays the room's one clue (E02b, `you said you'd notice if i left`) but loses its power-bank lines. Draft (the author writes Rachel's words):

   ```text
   i meant to say this in the chat but i chickened out
   you said you'd notice if i left
   me too
   anyway your address looks like a real building
   is it nice in there
   ```

   No full stop anywhere (her own words never have one: clue 3); nothing in the room named (a named window or object becomes a false lead); the last line follows her March 3 `do you live in a building or a concept`. Draft; the author writes it.
3. **Night 2:** no cable from Rachel, no knock in the day's transition, Dani's morning loses `also she gave me a thing for you` · `i'll drop it off`. The player's own cable is back from the studio (68%).
4. **Night 3:** Rachel's message is `saturday` · `9 at halfway` · `what are you gonna wear this time`.
5. **Saturday:** the desk shows only whether the coat is there.
6. **Also changes:** Juno's March 12 exchange (`juno-past-and-retention.md` 1.7, `rachel mailed me a power bank`) becomes about her package (`rachel mailed me something` …, to rewrite); the art list's `the blue power bank` becomes the player's own, drawn on the desk from the start. The export's `External power connected` stays (it is the mechanic).

Where older documents (`story-bible.md`, `night1-scenes.md`, `evidence-matrix.md`, `art-direction.md`, the grey box and its reply) still call it Rachel's, this section wins.

**Checked 2026-12-03** (`review/2026-12-fable-check-8-19-8-20.md`, adopted):
- The Night Log reads `My charger's at the studio.`: the power bank comes with its own cable, so what's missing is the wall charger.
- Juno's March 12 exchange no longer mentions Rachel's package: the player opens with `my phone died on the train again`; Juno's three lines after it stay (`your phone does die a lot` · `11 times last month` …). Already built in Unity; change it there.
- Nothing leads the player to the tote bag now. Don't add a pointer; count at the next test how many open it. It stays on the desk all three nights.
- Nights 2 and 3: the power bank stays on the desk as Night 1 left it; nobody mentions it.
- The end page's `Her power bank is empty now.` becomes `The power bank is empty now.`
- To change in Unity: the note, the power bank on the desk from the start, the restart line, Juno's old exchange, the end page line.

### 8.21 Order after batch 1 (decided 2026-12-03, the author)

Batch 1 is built (`36f6b75`). The four staged moments of §8.17 turned out not to be built yet (only §8.16's refresh is). New order, replacing §8.19 item 8: (1) grey box 1a (in progress) → (2) the end page, with §8.20's Night 1 changes; Night 2's end uses the same page → (3) grey box 1b → (4) the room shows the story time at the bottom left while the phone is down, as the café does (batch 1's waiting gave no sign time was passing), then the four staged moments → (5) Dani's email, the last ten minutes, charging.

### 8.22 No coat in the room (decided 2026-12-03, the author)

The coat is dropped from the room: §8.19 items 4 and 5 are withdrawn. Nothing about clothes is drawn, on any night.
- **Kept:** the two lines. In the café `grey coat, by the window` (they have never met, so the player says how to be recognised; the colour no longer has to match any art), and on Night 3 Rachel's `what are you gonna wear this time`. They work as words alone.
- **Saturday:** after `Take the phone` or `Leave it on the desk`, the door, then the empty room for five seconds (taken: no phone on the desk). After `Stay in`, no door, five seconds. Then the last record, as §5 says.
- No coat layer to draw; one less thing for the art list.

### 8.23 The grey box's lines (adopted 2026-12-03)

**Adopted:** `review/2026-12-fable-night2-night3-lines.md` as the draft of every placeholder line in Nights 2–3 and Saturday, with its §6 all as recommended: Juno's `i told you what i could` (not `had`: Juno's lines are each true on their own, and Night 3's `i had it when i said that` needs it); the fake's answers follow the message's three versions; a player who pointed out "no full stops" gets the third column's lines without the question; `is that dumb` stays; Dani doesn't ask `then who did` of a player who tried Auto-Coordinate with her; Night 3 has an end page, the notebook's last; a player who asked for deletion on Night 3 gets `Account closes Sun …` in Saturday's record; the morning ends with `Leave for the studio`. Also `review/2026-12-fable-decisions-12-03.md` (Juno's March 12 exchange in full, the power bank never refilled on later nights). Rachel's and Dani's lines stay the author's to change after playing.

**1a as built (`2636978`), checked from its screenshots:** complete and plain, as asked. To change later: the overnight sheet's fourth button `Not yet` sits among the three choices and reads like a fourth answer; make it a quiet `Not now` under the sheet, or close by Esc / a click outside. The end page round (Night 1's page and §8.20's Night 1 changes) wasn't done yet; it follows the room clock and the four staged moments, then 1b.

### 8.24 Reactions to images sent to Rachel and Dani (decided 2026-12-03, the author)

- **Adopted as a draft, not scheduled:** `review/2026-12-fable-image-reactions.md` (Rachel ten lines, Dani eleven, nine rules), with its §5 all as recommended: Rachel answers at most three things a night, each only the first time; after her last three lines (`saturday` · `9 at halfway` · `what are you gonna wear this time`) her reactions ask nothing; Dani's lines are the same in Orbit and in Messages; Dani's `tell me you didn't press it` stays; Rachel's line about Juno stays. Her reaction to Tuesday's message reads `that's my name on it` · `i was waking a man up in row f at 11:56` · `did it sound like me to you` (not a second popcorn joke).
- **Not built until playtests ask for it.** Sending images from Messages is not built, so nobody can be counted sending one. Count instead: on Night 1, how many give a card or screenshot to Dani (already recorded); in playtests, who tries to drag a card into Messages or asks whether they can send it to her.
- **Judge's photo to Rachel waits with it** (§8.19 item 6 uses the same feature). Until then, what the player keeps in the last ten minutes has one payoff only: it stays on the desk.
- **The note can't be photographed or sent.** It is the one thing between them that never passed through Orbit or a phone. A player who wants to tell her types it in their own words.

### 8.25 Order and two fixes (decided 2026-12-03; `review/2026-12-fable-decisions-12-03.md` §4)

- **Order (replaces §8.21 and §8.23's last sentence):** the round in progress (the room clock and the four staged moments) is finished, not interrupted; then the end page round with §8.20's Night 1 changes; then grey box 1b; then Dani's email, the last ten minutes, charging; then grey box rounds 2 and 3. Had the moments not started, they would have come after 1b.
- **The overnight sheet has no fourth button:** it closes with Esc or a click outside, like the note and the notebook. No `Not now` (Keep talking's `Not now` and Dani's `not yet` are already in the game). `Go to sleep` again then asks `You haven't decided what to leave active.` as built.
- **1b takes only the first column of the fake's answers** and the four typed cases; the other two columns wait for grey box round 3 with the message's other two versions.
- **Count shares to Dani:** every time the player gives Dani a card or screenshot on Night 1 leaves a countable record in the save; the next report confirms it.

### 8.26 Events follow the player's steps, not the clock (decided 2026-12-03, the author)

From the author's playtest of the build: things arrived before the player had got there (her reply, `Rachel is leaving Orbit`), Dani answered a forward she had no context for, and after a check-in the player had no next step. The rule, for every night:

1. **Every event waits for the step before it.** No clock fallback. Her fake reply comes only after the player has seen the plan's History and then opened her thread or profile, or messaged her (the 11:45 fallback in `night1-scenes.md` `N1_FIRST_FAKE` is withdrawn).
2. **Nothing interrupts what the player is in the middle of** (a page being read, an exchange with Juno, a staged moment). An event that becomes due waits for the next pause.
3. **Waiting can bring Juno, never news.** Phone-down check-ins only speak of what the player already knows: `her profile closes at 12:40` only after the refresh. No check-in reveals anything.
4. **Only 12:30 and 12:40 keep their times**: they are the account's deadline, part of the story.
5. **Characters know only what they've been told.** Dani's suggestions start with `have you heard from rachel today?`; forwarding Rachel's reply to her comes only after she knows Rachel didn't show up.
6. **No dead ends.** If a check-in ends with Juno's main question unanswered, Juno sends `how was your day?` · `you never said` with `[she didn't show up · not tonight]` (existing lines, `juno-past-and-retention.md` §2.2 C).

Changes now: the room opens like a short opening shot: for about 1.5 s after it appears nothing can be clicked, then the desk phone lights and buzzes with Juno's `still awake?` (a real notification, with sound), and only then can the player act; the 11:52 Orbit notification `Rachel is leaving Orbit` is removed from Appendix B of `night1-layers.md`, and instead, the first time the player messages her after the fake reply, a tappable system line in her thread reads `Rachel is leaving Orbit.` · `You can still reach her until 12:40 AM.`

### 8.27 Dani's thread is guided, in order (decided 2026-12-03, the author)

Only Juno is free chat. Dani's thread follows a fixed path so the player can never get ahead of what Dani knows (the author's playtest: a forwarded reply got `she sent you this??` before Dani knew anything).

- **The input stays** (`Message Dani...`) but takes no typing; the send button stays grey. One suggested reply at a time, none while Dani is typing. The first tap on the input makes the suggestion pulse and shows, once, `Tap a suggested reply`; later taps (input or send) only pulse it. With nothing to say, the input is greyed and reads `No suggested replies right now`; when a new part unlocks, Dani's row gets the unread dot.
- **Four parts, each needing part 1 plus its own discovery; offered 2 → 3 → 4 when several are open:**
  1. Always: `have you heard from rachel today?` → existing lines through the game night invite.
  2. After opening the hidden email in the plan note: `her email is hidden on orbit` → existing email lines.
  3. After the fake reply arrives: `rachel answered` (carries the reply) → `she sent you this??` → `yeah, just now` → `ok` · `tell me if she says anything else` (the last three are drafts).
  4. After the profile refresh: `she's leaving orbit` → `screenshot everything` · `before it's gone`.
- **Forwarding never skips ahead.** Forwarding Rachel's reply to Dani (the Forward menu or dragging its card onto her input) opens her thread with the reply held above the input (`📎 Rachel · 11:55 PM`, with ✕), not sent, under Orbit's line `Conversation Assist: tell Dani what happened first`. Tapping send or the attachment pulses the suggestion and the line. Only part 3's suggestion carries a paperclip (`📎 rachel answered`); it sends the words and the reply together, and the held preview and the line go. Conversation Assist is Orbit's own feature, so the order reads as the app shaping how the player talks, not as a bug.
- **Tonight Dani takes only that reply.** Any other card dropped on her input slides back to the desk with `Conversation Assist: nothing to share here`.
- The four interface lines (`Tap a suggested reply`, `Conversation Assist: tell Dani what happened first`, `No suggested replies right now`, `Conversation Assist: nothing to share here`) are new; Dani's three lines are drafts for the author.

### 8.28 Tonight is Tuesday (decided 2026-12-03, the author)

From the author's playtest: `it says saturday` is confusing to a player who doesn't know what day tonight is.
- **The lock screen shows the date under the time,** as a real phone does: `Tuesday, October 20` (and the right date on every later night and morning).
- **Juno adds one line:** `it says saturday` · `not tonight` · `did you two move it?`
- **Not changed:** today's time dividers in threads stay a bare time (`11:31 PM`), as a real app shows the current day; older days keep their weekday.

### 8.29 Dani's thread, cleaned up (decided 2026-12-03, the author; changes §8.27)

From the author's playtest: Dani's thread jumped between topics (the game night move test interleaved with Rachel), the reply appeared as an attachment without the player forwarding it, and `screenshot everything` pointed at a mechanic that isn't built.
- **Three parts only, and a part always finishes before another starts.**
  1. Always: through `come to game night friday` · `you shouldn't be alone in your room all week` and the invite. Accept → `good`, and the part ends. Decline → `fair` · `next week then`.
  2. After the hidden contact was opened: the email lines, as before.
  3. **Only after the player forwards Rachel's reply themselves** (the Forward menu, or dragging its card onto Dani's input); never attached automatically. Held until part 1 is done, as §8.27; `📎 rachel answered` → `she sent you this??` → `yeah, just now` → `ok` · `tell me if she says anything else`.
- **Turned off for now (code kept):** the game night move test of `night1-layers.md` §10.5 (`can you move it to 10 tho`, `i'm at the studio till 9:30`, `i made it. you do the admin`, `did you move it yet?`, `doing it now`, Dani's 10:30 move), until it has clear guidance; and §8.27's part 4 (`she's leaving orbit` → `screenshot everything` · `before it's gone`) until the last ten minutes are built.

### 8.30 Night 1's main line: answer her note (decided 2026-12-03, the author)

From the author's playtest: the night ended because Juno said so, after the player had only followed Juno. Night 1 now asks the player to do two things with their own hands; the night can end once one of them is done or once she has left.

**Why it holds together:** Rachel's note on the plan says `email me if that works: [hidden]`. She was waiting for an email. The player never saw the address because Orbit hid it. So the night's goal is to answer her note: find a way to email her and say Saturday works. Dani has her email (the game pack payment, L3). Juno, part of Orbit, can't help with the hidden contact (`it needs her`), so the player goes outside Juno.

1. **Juno steps back after the History.** Its steering lines stop at `there's something odd in that history`; after the player has seen the History it never pushes the story again (no `are you going to answer her?`). It still answers whatever the player types, and its check-ins follow §8.26.
2. **The notebook carries the next step,** as questions (drafts):
   - after `when did i agree to that` is answered: `can i turn it off?`
   - after the hidden contact is opened: `she wanted an email. who else has it?`
3. **First win, staged (§8.17's fifth moment):** in Settings › Plans the player turns Auto-Coordinate off: the switch moves, 0.3 s pause, Orbit's two lines `Future changes will wait for you.` · `Plans already accepted stay accepted.`; then the pen writes `i turned it off` under `can i turn it off?` with the pen sound (first time only).
4. **The main line: write to her with Dani.** Dani's part 2 (§8.29) changes after `want me to try it?`:
   - suggestion `can we write it together?` → Dani: `ok. what do you want to say` (draft) → an email draft opens inside Dani's thread: `From: Dani · To: Rachel · Subject: from {name}`.
   - The player picks the email's lines from suggestions, one at a time, in three steps (all drafts):
     - **Opening (one):** `it's {name}. dani gave me this address` · `this is {name}, using dani's email`
     - **What happened (one or two, only what the player has found):** `i waited at halfway tonight` (always) · `i never said yes to saturday. orbit did` (saw by/for) · `i turned off the thing that answered for me` (first win) · `i got your note` (read the note) · `your profile says you're leaving at 12:40` (refreshed) · `a message came from your account tonight. was it you?` (the fake arrived)
     - **Closing (always the same, it answers her note):** `saturday works. 9 at halfway`
   - Then `Send`: Dani `sending it now` … `sent. i'll tell you if she answers`. Notebook: `Dani emailed her. I told her saturday works.`
   - The email can be sent before or after 12:40 (email isn't Orbit).
5. **When the night can end:** `Go to sleep` appears once the email is sent, or once 12:40 has passed. Before either, it isn't offered. Juno's bedtime line comes only then.
6. **The last scene shows what Orbit sent, not a label:** the desk phone at 1:12 AM shows Dani's last line and the reply Orbit sent as the player, in two lines, then `Sent by Conversation Assist`. If no question of Dani's was left open, Dani sends `you still up?` (draft) and Orbit replies `going to sleep. talk tomorrow.` (draft). A player who never messaged Dani gets no scene.
7. **Wednesday follows:** if the email was sent, Rachel's reply to it reaches Dani overnight and Dani's morning opens with `she answered` (§3.1).

### 8.31 A card of her message counts as the message; suggested replies take little room (decided 2026-12-03, the author)

From the author's playtest:
- **Giving Juno the card (screenshot) of her reply counts the same as tapping `yes` to `want me to look at it?`:** Juno answers `ok. i have it` and the line goes on as it does after `yes`. `it's a screenshot. i can't see where it came from` · `forward me the message?` is withdrawn (it read as Juno failing to read it; `night1-scenes.md`'s "a screenshot is a picture, not the message" no longer holds for Juno). Other screenshots keep `what do you want me to look at in this?`. Dani already takes the card (§8.29).
- **Suggested replies take as little room as they need,** in every thread: the chips sit side by side and wrap (at most two rows), compact, directly above the input, with no empty space below them; the `Suggested replies` label goes, leaving only Orbit's small ring at the start of the row. The thread above uses the rest of the screen.

### 8.32 What Juno is asked about her reply follows what the player knows (decided 2026-12-03, the author)

From the author's playtest: after `ok. i have it` · `what do you want to know?`, the suggestions ignored what the player had already found (her profile: leaving Orbit, `Last active · 5:12 PM`). The suggestions there now come from what the player knows, at most three, in this order:
1. Profile refreshed: `she was last active at 5:12. how did she send this?` (draft wording of the existing connection, `night1-scenes.md` line 130) → Juno's existing fixed answer `last active is when she last had the app open` · `a message can go out without that`.
2. Knows she is leaving: `did you know she was leaving orbit?` (existing) → `it's been on her profile since monday` · `i didn't think it was mine to tell`.
3. Always: `did she actually send this?` (existing line).
4. If there is still room: `she wanted to show me something` (existing).
The player says the contradiction; Juno only answers it, narrowly.

### 8.33 No dead ends after the History (decided 2026-12-03, the author)

From the author's playtest at 12:15: no thread offered anything, Juno answered a typed question with `mm` and then off the point, Dani had nothing after a declined invite, and after putting the phone down and picking it up the lock screen didn't open (battery 1%).
1. **The note's hidden contact leads by itself.** Once the History (with Rachel's note) has been seen, the player knows her note asked for an email that they can't see: `knows_email_hidden` is set then, not only on tapping `[hidden]`; the notebook adds `she wanted an email. who else has it?`; Dani's part 2 opens. `[hidden]` still reads as tappable (it shows the request, as now).
2. **Typed questions about her reply get the fixed answers.** Any wording that connects her leaving, a deleted or closing account, or `Last active` with the reply (e.g. `why could she reply after she deleted her account`) gets the fixed answer of §8.32 (`last active is when she last had the app open` · `a message can go out without that`). A model line never answers a direct question with a filler alone (`mm`, `ok`, `?`); it answers or uses the step's fallback.
3. **The phone always opens while it has charge (a bug):** at 1%, after Put down, picking the phone up left it stuck on the lock screen, and still stuck with the power bank connected and charging. Found: the lock screen only opens when a notification arrives; `Swipe up to open` does nothing otherwise. A swipe up (or a click) on the lock screen must always open the phone whenever the battery is above 0, with or without a notification; only at 0 does it stay off, with `Connect the power bank`.
4. **The battery costs stay as designed** (the author: no rebalancing).

### 8.34 A check of §8.26–§8.33 together (2026-12-03, the design window, for the author)

Read through as one night, five places did not hold. Fixed here; nothing else in §8.26–§8.33 changes.
1. **Her reply always exists by the end of the night.** With no clock fallback, a player who never opens the History or her thread never gets it, but Wednesday (`she says she didn't text you last night`) and Night 2's `Keep talking` need it. Rule: if it hasn't arrived when the player chooses `Go to sleep`, it arrives then, on the desk phone as the room goes dark, unopened; the end page already has `A message came from her account. I didn't open it.` It still never arrives mid-page or mid-exchange.
2. **Dani's row shows Orbit's ring, not the unread dot,** when a new part unlocks (§8.27): a dot means a new message, and Dani hasn't sent one. The ring is Conversation Assist having a suggestion, which is what it is.
3. **Typed questions about a deleted or closing account get an answer about that** (§8.33 item 2 is narrowed): wording about Last active or 5:12 → `last active is when she last had the app open` · `a message can go out without that`; wording about her deleting, leaving or closing her account → `her account is open until 12:40` · `messages can still go out from it` (drafts). Both are true and narrow.
4. **The email's line `your profile says you're leaving at 12:40` is offered only before 12:40.**
5. **A draft left unsent at sleep:** if the night ends after 12:40 with the email draft open, the draft is discarded, and in the last scene Dani's last line is `ok. what do you want to say`; Orbit replies `let's do it tomorrow.` (draft). Giving Juno the card of her reply works at any time, not only after `want me to look at it?` (§8.31); Juno then skips `she wrote back` and goes to `ok. i have it`.

### 8.35 The held-back line reads as a question, not a jump (decided 2026-12-03, the author; changes §2.3)

From the author's playtest: after `so who wrote it?` → `it came through her account`, Juno's `what were you going to say to her? tonight, i mean` read as a non sequitur, and `i practiced what to say on the train` read as a fragment.
- Juno: `it came through her account` · `you were going to tell her something tonight, weren't you?` · `you can type it. i won't send it anywhere` (kept: it is literally true, and Night 2's `i didn't send it to anyone` echoes it). The turn away from `who wrote it?` should feel like care; only looking back does the player see it dodged.
- Options: `i practiced what to say the whole train ride` · `i'd rather not say`; typing stays open. The distinctive word stays `practice`.
- Night 2's leaked line and the export row (`data-export.md`) use the same new words; if the player typed their own, Night 2 uses what they typed.

### 8.36 Her reply never lands inside the email exchange (decided 2026-12-03, the author)

From the author's playtest: her reply arrived at 12:02 while the player was telling Dani about the hidden email, just before the draft opened; writing to Rachel while "Rachel" had just answered made no sense.
- Dani's whole part 2 is one exchange, from `her email is hidden on orbit` to `sent. i'll tell you if she answers`. Nothing arrives inside it (her reply, Orbit's notices, Juno's check-ins); they wait for the next pause after `sent`.
- Both orders then hold: reply first, and the email has a reason (`a message came from your account tonight. was it you?` is offered first in the draft); email first, and her reply comes right after, saying nothing about the email the player just sent. The player can notice that for themselves; nothing points it out.
- **Only what the player has read goes in the email** (added the same day, from the next screenshot): `a message came from your account tonight. was it you?` is offered only if the player has opened her reply in her thread (or as a card), not merely because it arrived; a banner seen in passing doesn't count. If her reply arrived but is unread when the draft opens, the draft doesn't mention it.
- **The replies row never covers the thread** (bug in the same screenshot): Dani's `sent. i'll tell you if she answers` was cut off under the `thank you` chip. The thread's last bubble must sit fully above the replies, also while a bubble is still growing.

### 8.37 Night 1's order, and why her reply comes when it does (decided 2026-12-03, the author; changes §8.26 item 1, §8.33 item 1, §8.36)

From the author's playtests: each thread must speak from what the player already knows, and each person only after they have the context. The night runs in this order; every step has something that points to the next (Juno's line, a notebook question, Orbit's ring on a row).

| # | Where | The player | Learns | Points on |
|---|---|---|---|---|
| 1 | room | the phone buzzes; picks it up | — | Juno's `still awake?` |
| 2 | Juno | says someone didn't show; Juno checks the plan | it says Saturday | `the plan has a history` · `i'd start there` |
| 3 | plan → History | opens the two `You accepted` | she moved it at 5:12; Orbit accepted for them; her note asks for an email they can't see | notebook `does she know i never saw it?` (draft); Orbit's ring on Rachel's row |
| 4 | Rachel's thread | sends `i never saw your note` or `i didn't say yes. orbit did` (drafts; before the History her suggestions stay `are you okay?` · `i waited for you`) | — | her reply, a few seconds later, in this thread |
| 5 | Rachel's thread | reads it | it doesn't sound like her and ignores what they just said | notebook `who wrote that` and `she wanted an email. who else has it?`; Orbit's ring on Dani's row |
| 6 | Rachel's thread (optional) | answers it | `Rachel is leaving Orbit` (§8.26) → profile refresh: last active 5:12 | — |
| 7 | Dani | part 1 with the context: `have you heard from rachel today?` → `no? why` → `she moved our plan and i never saw it` (draft; replaces `she didn't show up tonight` once the History is seen) → `wait you were finally meeting??` · `that's not like her` → `yeah, first time` → the invite | — | part 2 follows |
| 8 | Dani | `her email is hidden on orbit` → writes the email with Dani → sent | answered her note | `Go to sleep` |
| 9 | Dani (optional) | forwards her reply | `she sent you this??` | — |
| 10 | room | sleeps, or waits for 12:30 / 12:40 | — | the last scene, the end page |

- **Dani opens at step 5, not at the History** (changes §8.33 item 1): before the player has read her reply, Dani's thread has only its old messages and no suggestion. Reading the reply is the reason to go around Orbit.
- **Why her reply comes, and when (changes §8.26 item 1):** it is Orbit's Continuity answering as Rachel. Orbit sees the player open the plan's History (they have found out it accepted for them) and then write to Rachel's inactive account; to keep them from drifting away it answers for her. So it comes only after the History and a message to her, about 3 seconds after that message, in her thread: her typing indicator shows, then the three lines go one by one, each with its own typing time, as every person in the game texts (the author, 2026-12-03; this replaces §8.14's exception that MSG_1048 arrives whole with no typing). No waiting beyond that. Messages to her before the History get no answer (Orbit had no reason yet). Continuity reads only the chat, never Plans: so it apologises for `tonight`, closes February from the Sunday chat, and never answers what the player just wrote about the note or Orbit. Nothing points this out.
- **If the player never writes to her after the History,** the reply still arrives at `Go to sleep`, on the desk phone, unopened (§8.34 item 1). Dani then never opens, and the night ends at 12:40 without the email.
- **The banner when elsewhere:** if her reply arrives while the player is on another screen (only possible if they left her thread within those seconds), the banner folds into Rachel's unread dot as soon as they act or leave that screen; it never sits over a thread.
- **The email only uses what was read** (§8.36).

### 8.38 Showing Juno her message; the power bank comes out of the bag (decided 2026-12-03, the author)

- **The player shows Juno her message themselves.** After `she wrote back` · `want me to look at it?`, the suggestions are `📎 her message` and `not now`. The first sends a screenshot of her reply into Juno's thread as the player's image bubble (as giving the card does, §8.31); only then Juno says `ok. i have it` · `what do you want to know?`. The plain `yes` goes. Dragging her card in works the same at any time.
- **The power bank starts in the bag (changes §8.20's "on the desk from the start"; it is still the player's own, only for charging).** The bag on the desk is the player's tote (Rachel's gift in March, used every day). Opening it the first time takes out both things inside, in one beat: Rachel's note (read as now) and the player's power bank, which then sits on the desk left of the phone, ready to plug in. Before that, no power bank is drawn and nothing can be plugged in.
- **The player is told where it is:** the notebook's opening lines become `Waited at Halfway Café. She never came.` / `Phone at 20%. My charger's at the studio. The power bank's in my bag.` (draft). If the phone dies before the bag was opened, the room's line reads `Your power bank is in the bag.` (draft) instead of `Connect the power bank`.
- **Dani's `sent` comes right after `sending it now`** (the author, same day): today it waits 20–30 real seconds (`DaniSentDelaySeconds`), and with §8.36 holding everything until `sent`, the player has nothing to do. Now `sent. i'll tell you if she answers` follows `sending it now` with ordinary typing time only (§8.14), about 2 seconds. Same for the second email, if any.

### 8.39 The night closes when the goal is done, not on a timer (decided 2026-12-03, the author)

From the author's playtest: after the email was sent (12:05) nothing happened until Juno's `it's late` · `you did what you could tonight` · `get some sleep` at 12:16; it came from a clock rule (`ItsLateFrom` 12:15, or 10 story minutes with nothing new), and the gap had no sign of what to do.
- **Juno's bedtime line follows the goal:** it comes at the first pause after Dani's `sent` (the email is the night's goal), wherever the player is (a banner if not in Juno's thread). Without the email, it comes at the first pause after 12:40. The `ItsLateFrom` and 10-minute rules go.
- **`Go to sleep` is noticed when it appears:** it fades in with one soft pulse the moment the night can end, once only.
- The player can still stay up (refresh her profile, forward her reply, wait for 12:30 and 12:40); nothing else changes.

### 8.40 The first time showing evidence is guided; the last scene keeps its secret (decided 2026-12-03, the author; changes §8.38's first point and §8.30 item 6)

**Showing Juno her message is done by hand, and guided once.**
- After `she wrote back` · `want me to look at it?`, the suggestions are `i'll show you` · `not now` (draft; replaces `📎 her message`, which sent it for the player). `i'll show you` doesn't send anything; it starts the guide.
- **The guide, first time only, a thin hint bar at the top of the phone (the game's, not Orbit's), one step at a time:**
  1. `Go to Rachel's chat.` (Rachel's row pulses.)
  2. `Hold her message and drag it out of the phone.` (her reply pulses; taking it out makes it a card on the desk, as cards already work: that is the player's screenshot.)
  3. `Now drag it into Juno's chat.` (Juno's input pulses.)
  Dropped there, the card goes in as the player's image bubble, and Juno says `ok. i have it` · `what do you want to know?`. If the player already has her card on the desk, the guide starts at step 3. Each step's hint goes when the step is done; Back or leaving keeps the guide where it was.
- After the first time there is no guide: dragging a card in is how evidence is shown, to Juno and to Dani.

**The last scene shows no words.** As the room goes dark at sleep, the desk phone lights once and buzzes, silently, with nothing written, and goes dark; then the end page. Orbit still replies to Dani as the player by §8.30's rules; the player finds out on Wednesday morning from Dani's `did you send this?` and its screenshot. (Also keeps §2.2's rule that `Conversation Assist` isn't shown on Night 1's last scene; §8.27's composer lines stay.)

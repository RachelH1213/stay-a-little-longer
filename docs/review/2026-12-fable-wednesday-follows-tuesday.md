# 下一步：让周三接上现在的第一晚（第二版）

2026-12-22，12-24 补两处。第一版写完后，作者让我和总控一起讨论、再查一遍漏洞。这一版是讨论之后的结论。总控 12-24 确认：没有分歧剩下，可以合起来给作者。它最后补的两处（`in one second` 别用两次；第二晚的 `Go to sleep` 要写明跟着哪个目标）已经改进 3.1 和 3.4。

- **总控查出六处**（第 2 节标「总控」）。
- **我自己对着 Unity 代码又查出八处**（标「Fable」），其中三处是我第一版写错了。
- 这一版没有在 Unity 里跑过：这边没有 Unity，都是读 `develop`（`6db1931`）的代码和台词文件得出的。

---

## 1. 现在做到哪

**游戏已经能从标题玩到片尾**，三条路线都通。第一晚做得最细；周三到片尾是灰盒（朴素画面，每一拍都有）。

**没做的：** 三次倒计时；对一对；三晚的笔记本；最后十分钟；充电的新规则；每个玩家不一样的地方；看图的反应（已定暂不做）。

**断口：** 第一晚在 12 月 3 日改成了「和 Dani 一起给她写邮件」（`revision-2026-11.md` §8.26–§8.40），周三和后两晚是照改之前的第一晚做的。走主线的玩家，周三早上收到的回信是 `tell them i'm fine` · `i'm literally at work`，邮件里写的她一个字没接；Dani 接着说 `she says she moved it to saturday and you said yes??`，而那封邮件是她亲手发的。

那封邮件是玩家第一晚亲手做的唯一一件事。它得换来一个回答。

---

## 2. 第一版哪里不对

| # | 谁 | 问题 | 怎么改 |
|---|---|---|---|
| 1 | Fable | **我读错了构建。** 我写「写了邮件的玩家永远看不到 Orbit 半夜替自己回 Dani 的那一条」。不对：周三锁屏上每种情况都有 `ORBIT · 1:12 AM · Conversation Assist sent a reply to Dani · Review`。缺的只是 Dani 的反应。 | 不用「每种情况都把它放第一句」。见 3.1 |
| 2 | 总控 | Dani 的 `did you send this?` 在主线里像是没理由：Orbit 回的是一句很平常的 `going to sleep. talk tomorrow.`。 | 核对了 §3.1：截图是「with Orbit's ring」，Dani 那边看得见圆环，所以她问得出来。保留，但放到 Rachel 回信这一段说完之后（一次一个话题，§8.29） |
| 3 | 总控 | `what did i say`（问周二）和第二晚的 `What do you remember saying?`（问二月）撞车，玩家会分不清。 | 撤回。所有人最后一行都是 `are you ok` |
| 4 | 总控 + Fable | **第二晚她那一页开头的话也接不上。** `nobody says yes to me that fast so i waited for your email`：主线玩家的邮件昨晚就到了。`while you were getting haunted`：没人告诉过她那条消息的话，她说不出这句。 | 开头几行跟早上的回信一起分版本。见 3.3 |
| 5 | 总控 | 主线玩家的三个回复里有 `is she okay`，可她刚亲自写了信。 | 换成回答她那句 `are you ok`。见 3.1 |
| 6 | Fable | **我写的「Dani 的输入框后两晚也不能打字」会造成死路。** 第一晚的规矩其实是：Conversation Assist 和 Suggested replies 都开着才引导，关了就能打字。照我原来写的，关掉的玩家既没有回复可点、又不能打字，答不了 `here or text?`，第二晚卡死。 | 后两晚用第一晚同一条规矩。见 3.4 |
| 7 | Fable | **「后两晚不按钟」我写得太空，有一处会卡死。** Dani 的 `here or text?` 现在要等玩家处理完 Orbit 那张 `Keep talking` 卡片再过 3 分钟，或者到 12:08。早上说的是「今晚」，玩家晚上先开 Dani 的对话会什么都没有；只拿掉 12:08 又不给别的，就睡不了。 | 每一样写明跟着哪一步。见 3.4 |
| 8 | Fable | 情况 B 我多写了一行。现在的第一晚里，Dani 提出发邮件之前，玩家一定说过 `she moved our plan and i never saw it`，所以「Dani 没听过」的情况不存在；而 `you said yes??` 在这里读作惊讶，不算矛盾。 | B 只去掉没人问过的那句否认 |
| 9 | Fable | 情况 C 我写的 `orbit says they're fine with saturday`，读起来像她知道是 Orbit 答的。她不知道。 | 改成 `they said yes to saturday`。「一秒钟」留给晚上她那一页说（总控：别用两次） |
| 10 | Fable | **Dani 的 `i turned mine off` 现在谁也看不到。** 它是 §8.19 定的三个回收之一。构建里要做过「game night 改时间」那个实验才有，而 §8.29 把实验关了。 | 改挂到邮件上。见 3.2 |
| 11 | 总控 + Fable | **周二那一对不做之后，二月那一对成了第一次、也是唯一一次「对一对」。** 原来周二那一对是容易的那一对，让玩家先学会这个动作。最重的那一下不能同时是教学。 | 换一对容易的放在前面。见 3.5 |
| 12 | 总控 | 没人问过那条消息的玩家，需要一个自己能走的入口，不然第二晚看到 `Keep talking` 会接不上。 | 玩家随时可以自己问。见 3.2 |
| 13 | Fable | 早上还是「读一段、点一下」，没有玩家自己做的事。 | 她问了 `are you ok`，玩家答，她晚上接。见 3.1 |
| 14 | Fable | 第二晚的 Juno 没接模型，回复之外打什么字都回 `mm`。§8.33 定了不能这样。 | 不放这一轮，记着，等第二晚搬进真手机时一起做 |

---

## 3. 改成这样

规矩只有一条，§8.26 第 5 条：**每个人只知道别人告诉过她的事。**

「有人告诉过 Rachel 那条消息」= 玩家在邮件里问了，或者第一晚把那条消息转给过 Dani，或者周三自己问了（3.2）。下面叫「她知道那条消息」。

### 3.1 周三早上

**A. 和 Dani 一起写的邮件发出去了（主线）**

Dani：`she answered`，然后是 Rachel 回信的截图。信是写给玩家的。玩家写的每一句，她回两行（草稿，她的声音最后由作者写）：

| 玩家写了 | 她回 |
|---|---|
| `i waited at halfway tonight` | `you went` · `oh no` |
| `i never said yes to saturday. orbit did` | `so that yes wasn't you` · `good i mean bad but good` |
| `i turned off the thing that answered for me` | `there's a thing you can turn off` · `of course there is` |
| `i got your note` | `it took my note seven hours to reach you` · `i wrote it at 5` |
| `your profile says you're leaving at 12:40` | `yes i'm leaving it` · `i was going to tell you saturday like a person` |
| `a message came from your account tonight. was it you?` | `i didn't message you last night` · `i haven't opened that app since 5` |

所有人都有的三行：

```text
i'm sending you something tonight
look at it before you say saturday works
are you ok
```

然后 Dani：`she's sending it through me` · `i'm the mailbox now`。

**回复**（最多同时三个）：`tell her i'm ok` · `tell her i'm not sure` · `what is she sending`。

| 玩家 | Dani |
|---|---|
| `tell her i'm ok` | `ok` · `telling her` |
| `tell her i'm not sure` | `ok` · `telling her that exactly` |
| `what is she sending` | `idk. she said "tell them february"`（现在的） |

这一段说完（玩家回了一句、Dani 答了），如果 Orbit 半夜替玩家回过她：Dani `also` · `did you send this?` 加截图，后面照现在的（`no` · `orbit did` → `ok good` · `it didn't sound like you`）。

- **`look at it before you say saturday works`**：玩家昨晚说了周六可以，她没接，要玩家先看二月。这样第三晚她那句 `saturday` · `9 at halfway` 才是回答。现在的构建里，她只是把玩家说过的话重复一遍。
- **`are you ok` 有人答了**：她「总是反问一句」是定了的声音。这是三晚里第一次，玩家答得了她。

**B. Dani 自己发的邮件**（玩家没接 `want me to try it?`，Orbit 半夜替玩家说了 `yes please. thank you.`）

照现在的。只改一处：`she says she didn't text you last night` · `at all` 只在她知道那条消息时才有。

**C. 没有邮件**

不管玩家昨晚跟 Dani 说到哪，Dani 都是 `rachel emailed me. about you`（现在「玩家回过 Dani」的分支是 `she answered`，可没人问过她）。Rachel 写给 Dani 的：

```text
they said yes to saturday
then nothing
are they ok
```

她为什么不信那个「同意」（`it said accepted in one second`），留到晚上她那一页才说。

Dani：`she wants to send you something tonight`。

### 3.2 没人问过的事没人答，但玩家随时可以问

她不知道那条消息的玩家，周三早上没有人说「不是她发的」。笔记本上 `who wrote that` 留着不划。

**玩家可以自己问。** 读过那条消息的玩家，Dani 那里多一个回复，用掉之前一直在（早上和晚上都在）：

| | |
|---|---|
| 玩家 | `did she text me last night` |
| Dani | `what` · `i'll ask` |
| 晚上，Dani 先说这件事 | `she says no` · `she says she hasn't opened it since 5` |
| 然后才是 | `rachel said i can send you something` · `here or text?` |

听到否认之后才有的三样：笔记本 `not her. she never texted me`；Juno 那里的回复 `she says she didn't text me last night`；她那一页上「haunted」那一句。

从头到尾不问的玩家，到第二晚 `Keep talking` 的说明（`Replies are generated. They are not sent by the person who left.`）自己知道。

**Dani 的 `i turned mine off`：** 邮件里写了 `i never said yes to saturday. orbit did` 或 `i turned off the thing that answered for me` 的玩家，Dani 是看着写的。早上她在自己那两行后面多三行（现在的台词）：`was that the auto thing` · `i turned mine off` · `it had said yes to three things i've never heard of`。

### 3.3 第二晚她那一页的开头

现在是六行，所有人一样。改成按情况拼：

| 行 | 谁有 | 台词 |
|---|---|---|
| 1 | 早上答了 `tell her i'm ok` | `dani says you're ok` · `dani would say that` |
| | 早上答了 `tell her i'm not sure` | `dani says you're not sure` · `same` |
| | B、C | `ok so i'm fine`（现在的） |
| 2 | 她知道那条消息 | `i was counting popcorn tubs while you were getting haunted`（现在的） |
| 3 | B、C | `it said accepted in one second` · `nobody says yes to me that fast so i waited for your email`（现在的） |
| | A，早上没有 `so that yes wasn't you` 的 | `it said accepted in one second` · `i believed it` |
| | A，早上有的 | 没有这一行（早上说过了） |
| 4 | 所有人 | `look at february first` · `then tell me if you remember writing it`（现在的） |

### 3.4 后两晚跟着玩家的步子走

| 现在 | 改成 |
|---|---|
| Orbit 的 `Rachel has left Orbit.` · `Keep the conversation going?`：解锁 7 分钟后还没开她的对话才通知 | 第二晚 11:20 一开始就在锁屏上。它是这一晚的开头，像第一晚的 `still awake?` |
| Dani 的 `here or text?`：卡片处理完 3 分钟后，最晚 12:08 | 卡片处理完之后的第一个停顿，**或者**玩家这一晚打开 Dani 的对话之后，哪个先到算哪个。先真的后假的、先假的后真的，都成立 |
| Dani 给 Rachel 的号码：打开她那一页 2 分钟后 | 玩家打开过二月那一样、又离开那一页之后的第一个停顿（她说的是 `look at february first`） |
| `Go to sleep`：她的东西一到就有，哪怕还没点开（或者玩家说了 `not yet`） | 跟着这一晚的目标走，见下 |
| 手机放下 8 分钟后 Juno 来一句 | 不变。§8.26：等待可以等来 Juno |

第三晚没有查到按钟来的东西。

**第二晚的目标，和 `Go to sleep` 什么时候出现**（总控要求写明的）。目标是她自己说的那两行：`look at february first` · `then tell me if you remember writing it`。看二月，然后告诉她。

| 玩家做到哪 | `Go to sleep` |
|---|---|
| 给 Rachel 发出了那条短信（目标做完） | 发出之后的第一个停顿出现，轻轻亮一下，只一次（§8.39 的做法） |
| 看过二月，Dani 给了她的号码，玩家没有发 | 号码到了就有，不亮。今晚不回答是玩家的选择，第三晚已经有这种情况的写法（她不回，结尾页是 `N3EndNotWritten`） |
| 对 Dani 说了 `not yet`，没收她的东西 | 照现在的，有 |
| 她的东西到了，还没看二月 | 没有。现在的构建里这时就能睡，改掉 |

**Dani 的输入框，三晚同一条规矩：** Conversation Assist 和 Suggested replies 都开着时，一次只给回复、不能打字（§8.27）；关了就能打字。Messages 里不归 Orbit 管，一直能打字（现在的构建里 Messages 里的 Dani 也看 Orbit 的开关，是错的）。

**打字不能卡住**（总控补的）：Dani 没接模型。玩家打的字对不上任何一个回复时，Dani 把当前的问题再问一遍（`here or text?`），早上则不需要回答也能出门。

### 3.5 对一对：换一对容易的在前面

周二那一对不做了（它要揭开的「邮箱被藏了」，第一晚已经是主线）。但二月那一对前面需要一对容易的。总控提的，我同意：

**她真的写的，对周二那条假的。** 周三早上玩家手里第一次有了她真的写的东西（那封回信的截图，三种情况都有）。把它拖到桌上，放到周二那条消息旁边。一个没有句号、反问一句；一个有句号、把话说完。对上的那一下，笔记本上 `who wrote that` 划掉，玩家自己写下 `not her`。

- 这就是原型里的第三条线索（那条回信不是她的声音），现在用手做一次。
- 它不需要一行对一行的记号，所以容易。
- 做过这一对的玩家，到二月那一对已经会了。没做过的，二月那一对第一次给一步一步的提示，像 §8.40 给 Juno 看证据那样。

**它做不进这一轮。** 周三现在是灰盒的朴素画面，没有桌面和卡片。要等第二晚搬进真的手机那一轮（2c）。

---

## 4. 顺序

| | 做什么 |
|---|---|
| ~~先~~ | ~~作者自己从标题玩到片尾一遍~~（总控和我的建议）。**作者 12-24 定：不先玩，直接做 2a。** 2a 做完的那个构建再从头玩，下面六处那时留意 |
| 2a | 第 3 节的 3.1 到 3.4，加上三晚的笔记本。都在现在的灰盒画面里 |
| 2b | 三次倒计时和 `Timed replies` |
| 2c | 第二晚搬进真的手机；两对（3.5）；第二晚的 Juno 接上模型 |
| 然后 | 最后十分钟、充电；每个玩家不一样的地方 |

**玩的时候请留意这几处**（我从代码里看着可疑、但没法确认的）：

1. 周三早上到「出门」之间，有没有觉得自己做了什么。
2. 第二晚一开始，你第一个想点开的是谁。如果是 Dani，她那里现在是空的。
3. 她那一页：五样折着的东西，是想一样一样点开，还是像在读报告。
4. 第二晚给 Juno 打字，它回 `mm` 的时候。
5. 第三晚的导出，看到第几条开始不想看了。
6. 周六那一下，够不够。

---

## 5. 给开发会话的 prompt（2a；作者 12-24 定：不先玩，直接发）

```text
Round 2a: Wednesday follows the Tuesday that was actually played.
Design: the design repository, branch claude/quirky-wright-npkzcf (pull it
first), docs/review/2026-12-fable-wednesday-follows-tuesday.md, section 3.
The numbers in brackets below (3.1 … 3.4) are its subsections; lines doc
means docs/review/2026-12-fable-night2-night3-lines.md.

Night 1 changed on Dec 3 (revision §8.26–§8.40); Wednesday and the later
nights were built against the Night 1 before that. Fix the seam, in the
grey box's plain screens. No new art, no countdowns, no pairing.

"She knows about the message" below means: the email asked about it, or
the player forwarded her reply to Dani on Night 1, or the player asked on
Wednesday (item 3).

1. The morning by last night (3.1).
   A, the email written with Dani went: "she answered", then Rachel's
   reply to the player: two lines for each "what happened" line the player
   chose (the table), then three fixed lines; then Dani's two lines.
   Replies: "tell her i'm ok" / "tell her i'm not sure" / "what is she
   sending". After the first reply is answered, if Orbit replied to Dani
   overnight: "also" · "did you send this?" and its screenshot, then as
   built.
   B, Dani's own email: as built, except "she says she didn't text you
   last night" · "at all" only if she knows about the message.
   C, no email at all (every branch where none was sent): "rachel emailed
   me. about you", Rachel's three lines to Dani ("they said yes to
   saturday" · "then nothing" · "are they ok"), then "she wants to send
   you something tonight".
2. Nobody denies what nobody asked (3.2). Without the denial: no notebook
   line "not her. she never texted me", and Juno's reply chip "she says
   she didn't text me last night" isn't offered.
3. The player can ask (3.2). If they read her Night 1 reply and she doesn't
   know about the message: Dani has one more reply, "did she text me last
   night", morning or night, until used → "what" · "i'll ask". At night
   Dani's answer ("she says no" · "she says she hasn't opened it since 5")
   comes before "here or text?".
4. Dani's "i turned mine off" block hangs on the email, not on the game
   night move test (which is off): it plays when the email had "i never
   said yes to saturday. orbit did" or "i turned off the thing that
   answered for me".
5. The top of Rachel's shared page is put together by case (3.3 table).
6. Nights 2 and 3 follow the player's steps (3.4 table): Orbit's Keep
   talking notification is on the 11:20 PM lock screen; "here or text?"
   comes at the first pause after the card is handled or after Dani's
   thread is opened that night, whichever is first; Rachel's number comes
   at the first pause after February was opened and the page left. The
   3-minute, 7-minute, 2-minute and 12:08 rules go. Go to sleep follows
   the night's goal (look at February, then tell her): it appears with
   one pulse at the first pause after the player's text to Rachel is
   delivered; without that text it appears, no pulse, once Dani has given
   her number; after "not yet" it is there as built. It is no longer
   offered just because the link arrived.
7. Dani's input, all nights: guided (no typing) only while Conversation
   Assist and Suggested replies are on; typing otherwise. Messages is not
   Orbit: always typing there, never gated by Orbit's switches. A typed
   message that matches no reply makes Dani ask her open question again;
   nothing can block the night.
8. The notebook on Wednesday and Thursday shows its questions and answers
   (lines doc 2.6 and 3.5, and the one question that is never struck).
   "who wrote that" carries over from Night 1 and stays open until the
   denial is heard. Drop "her email?".

Lines in section 3 are drafts; build them as written. Done when the three
sample saves, plus one save that wrote the email with each of its six
lines, plus one with Suggested replies off, each reach the credits, and in
none of them does anyone say something they were never told, or something
the player's own email already answered.
```

---

## 6. 要你定的

| # | 问题 | 两边的建议 |
|---|---|---|
| 1 | 先玩一遍，再做 2a，然后才是最后十分钟和充电 | 是。**作者 12-24：直接做 2a，不先玩** |
| 2 | Rachel 周三的回信不答应周六，要玩家先看 | 是 |
| 3 | 没人问过那条消息的玩家，早上不被告知「不是她」；但可以自己问 | 是 |
| 4 | 周二那一对不做；前面换成「她真的写的对那条假的」，放 2c | 是 |
| 5 | 早上玩家可以让 Dani 带话回答她的 `are you ok`，她晚上接一句 | 是。台词是草稿，她的声音你来写 |

## 7. 没法确认的

- **我不能直接在 Unity 里做，也没跑过构建。** 你电脑上的 `StayALittleLonger_Rebuild` 在 Remote Control 的列表里，但现在不对云端会话开放。第 2 节里关于构建的话都来自读代码。
- **这三个星期有没有人玩过后两晚，我和总控都不知道。**
- **`it took my note seven hours to reach you`** 是按邮件 12:05 到算的。玩家如果很晚才发（比如 12:50），差得不多，没另写。

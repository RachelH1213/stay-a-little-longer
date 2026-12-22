# 下一步：让周三接上现在的第一晚

2026-12-22。作者说「继续做游戏本身」。我先核对了构建做到哪（Unity `develop` `6db1931`，最后一次提交是 12 月 3 日），再定下一步做什么。这一份很短：现在的状态、一处必须先修的断口、接下来的顺序、给开发会话的 prompt。

---

## 1. 现在做到哪（从代码里核对的）

**游戏已经能从标题一路玩到片尾。** 第一晚 → 周三早上 → 第二晚 → 第三晚 → 周六 → 片尾，三条路线都通。

| | 状态 |
|---|---|
| 第一晚 | 做得最细。主线已经改成「回她的纸条」：History → 给她发消息 → 她的「回信」→ 找 Dani → 和 Dani 一起写邮件 → 睡。邮件、结尾页、四个时刻、房间里的钟、第一次赢，都做了。 |
| 周三到片尾 | 灰盒：最朴素的画面，每一拍都有。我写的那批台词已经换进去了。 |
| **没做的** | 第二晚的三次倒计时；对一对；三晚的笔记本；最后十分钟；充电的新规则（现在还是 11%、还有 `Leave it charging` 的菜单）；每个玩家不一样的地方（那条消息的另外两个版本等）；看图的反应（已定暂不做）。 |

---

## 2. 一处要先修的断口

第一晚在 12 月 3 日那天改了很多（`revision-2026-11.md` §8.26 到 §8.40）。周三和后面两晚是照**改之前**的第一晚设计的。连起来玩，周三一早就对不上。

**现在的构建里，走主线的玩家会遇到这个：**

1. 第一晚，玩家和 Dani 一起写了邮件。里面可能有 `i never said yes to saturday. orbit did`，结尾一定是 `saturday works. 9 at halfway`。Dani 是看着写的，是她发的。
2. 周三早上，Rachel 的回信是 `tell them i'm fine` · `i'm literally at work`。邮件里写的，她一个字没接。
3. 然后 Dani 说：`she says she moved it to saturday and you said yes??`。可是昨晚那封邮件就是在说「不是我同意的」，她亲手发的。
4. 然后 Dani 说：`she says she didn't text you last night` · `at all`。但没有人问过 Rachel 这件事，除非玩家在邮件里问了，或者把那条消息转给过 Dani。
5. Orbit 半夜替玩家回了 Dani（最后一幕手机亮的那一下）。按 §8.40，玩家该在周三早上从 `did you send this?` 知道。但构建里写了邮件的玩家走的是另一个分支，**永远看不到这一句**。那一下亮就白亮了。

**为什么这一处最要紧：** 那封邮件是玩家在第一晚亲手做的唯一一件事，是那一晚的目标。它换来什么回答，就是第一晚有没有意义。现在它换来的是一封跟它无关的回信。

### 2.1 周三早上，改成这样

规矩只有一条，就是 §8.26 第 5 条：**每个人只知道别人告诉过她的事。**

**先说半夜那一条。** Orbit 替玩家回过 Dani 的，不管后面是哪种情况，Dani 的第一句都是 `did you send this?` 加那张截图。然后才是下面的。

**A. 玩家和 Dani 一起写的邮件发出去了**（主线）

Dani：`she answered`，然后是 Rachel 回信的截图。**这封信是写给玩家的**（玩家的邮件开头就说了自己是谁），所以她说的是 `you`。

她的信 = 对玩家写的那一两句各回两行，再加固定的三行。草稿，她的声音最后由作者写：

| 玩家写了 | 她回 |
|---|---|
| `i waited at halfway tonight` | `you went` · `oh no` |
| `i never said yes to saturday. orbit did` | `so that yes wasn't you` · `good i mean bad but good` |
| `i turned off the thing that answered for me` | `there's a thing you can turn off` · `of course there is` |
| `i got your note` | `it took my note seven hours to reach you` · `i wrote it at 5` |
| `your profile says you're leaving at 12:40` | `yes i'm leaving it` · `i was going to tell you saturday like a person` |
| `a message came from your account tonight. was it you?` | `i didn't message you last night` · `i haven't opened that app since 5` |

固定的三行（接玩家那句 `saturday works. 9 at halfway`）：

```text
i'm sending you something tonight
look at it before you say saturday works
are you ok
```

玩家问了那条消息的，最后一行换成：`what did i say`

然后 Dani：`she's sending it through me` · `i'm the mailbox now`。三个回复照旧（`is she okay` · `what is it` · `ok`）。

- **`look at it before you say saturday works`**：玩家昨晚说了周六可以。她没有接，她要玩家先看二月。这样第三晚她那句 `saturday` · `9 at halfway` 才是她的回答：玩家答了二月，她才说好。现在的构建里她第三晚只是把玩家说过的话重复一遍。
- **`what did i say`**：她问「我」说了什么。这一晚没有地方回答她。
- 原来 Dani 转述的 `she says she didn't text you last night` · `at all` 不要了：她自己说了。

**B. Dani 自己发的邮件**（Orbit 半夜替玩家说了 `yes please. thank you.`，或者玩家只说了好、没一起写）

Rachel 的回信照现在的（`tell them i'm fine` · `i'm literally at work`），这时它是对的：Dani 问的就是她好不好。Dani 接着说的话，看她昨晚知道什么：

| Dani 昨晚 | Dani |
|---|---|
| 听玩家说过 `she moved our plan and i never saw it` | `she says you said yes to saturday` · `i told her you never saw it` |
| 没听过 | `she says she moved it to saturday and you said yes??`（现在的） |
| 玩家把那条消息转给过她 | 再加 `i asked her about that message` · `she says she didn't text you last night` · `at all` |
| 都有 | `she wants to send you something tonight` |

**C. 没有邮件**

Rachel 自己写给 Dani 的（她等了一晚上玩家的邮件）：

```text
orbit says they're fine with saturday
they never emailed
are they ok
```

Dani：`rachel emailed me. about you`（现在的）→ 截图 → `she wants to send you something tonight`。

**三种情况都一样的：** 没有人告诉过 Rachel 或 Dani 那条消息的话，周三早上**没有人说它不是她发的**。这位玩家要到第二晚看到 `Keep talking`（`Replies are generated`），或者第三晚的导出，才知道。这比早上直接告诉每个人要好：没问过的人，没有人替他问。笔记本上那行 `not her. she never texted me` 和 Juno 那里的 `she says she didn't text me last night`，也都只在有人说过之后才有。

### 2.2 跟着要动的四处小的

| # | 现在 | 改成 | 为什么 |
|---|---|---|---|
| 1 | 第二、三晚有几样东西按钟来：`here or text?`（3 分钟后，最晚 12:08）、Orbit 那条通知（7 分钟）、Dani 给号码（打开她那一页之后若干分钟）、Rachel 最后三句（5 分钟后） | 都改成「上一步做完之后的第一个停顿」 | §8.26 写的是「每一晚」，现在只有第一晚照做了 |
| 2 | 周三可以给 Dani 打字（`i didn't say yes` → `then who did`） | Orbit 里 Dani 的输入框和第一晚一样不能打字。`then who did` 留着，但改成对一个回复的回答：只有知道是 Orbit 替自己同意的、而 Dani 还不知道的玩家，才多一个回复 `i never saw it` | §8.27 定了只有 Juno 能自由打字；第一晚和第二晚不能两套规矩 |
| 3 | 笔记本周三、周四的问题和答案只存着，没显示 | 显示出来（`2026-12-fable-night2-night3-lines.md` 2.6、3.5，加上最后那个划不掉的问题）。`her email?` 这个问题去掉：第一晚已经改成 `she wanted an email. who else has it?`，而且第一晚就答了 | 第一晚的问题换过了 |
| 4 | 周二那一对（她的截图对玩家的 History） | **不做了。** 她那张周二的截图留在她那一页上 | 见下 |

**周二那一对为什么不做：** 它原来要揭开的是「她写了邮箱，Orbit 藏了」。现在第一晚的 History 里玩家就看到了 `[hidden]`，整个第一晚的主线就是绕开它。到第二晚再对一遍，没有新东西。对一对只留二月那一对：十一行一行对一行，然后五行，玩家这边是空的。一个动作，只为最重的那一下用一次。

---

## 3. 接下来的顺序

| 轮 | 做什么 | 大小 |
|---|---|---|
| **2a（下一步）** | 第 2 节全部：周三早上按邮件回；半夜那一条每种情况都露出来；第二、三晚的事跟着玩家的步子走；Dani 不能打字；三晚的笔记本 | 小。都在现在的灰盒画面里 |
| 2b | 三次倒计时，和 `Timed replies` | 中 |
| 2c | 二月那一对。它要用第一晚那套卡片和桌面，所以第二晚她的对话和她那一页要搬到真的手机里 | 大 |
| 然后 | 最后十分钟、充电；每个玩家不一样的地方 | |

**2a 做完，请你自己从标题玩到片尾一遍。** 三晚连起来到底怎么样，现在没有人知道，包括我。后面先做什么，应该看那一遍玩下来哪里最空。

---

## 4. 给开发会话的 prompt（2a）

```text
Round 2a: Wednesday follows the Tuesday that was actually played
(docs/review/2026-12-fable-wednesday-follows-tuesday.md, sections 2.1 and 2.2).

Night 1 changed on Dec 3 (revision §8.26–§8.40); Wednesday and the later
nights were built against the Night 1 before that. Fix the seam, in the
grey box's plain screens. No new art, no countdowns, no pairing.

1. The morning answers the email. Three cases by last night (section 2.1):
   A the email written with Dani went: Rachel's reply is to the player, two
   lines for each "what happened" line the player chose (the table), then
   her three fixed lines; its last line is "what did i say" if the email
   asked about her message. Then Dani's two lines. B Dani's own email: as
   built, with Dani's next line by what she was told last night. C no
   email: Rachel's three lines to Dani.
2. Orbit's overnight reply to Dani always surfaces: whenever it happened,
   Dani's first lines are "did you send this?" and its screenshot, in every
   case, before the rest. Today the email branch skips it.
3. Nobody denies what nobody asked. "she didn't text you last night" (from
   Rachel in case A, from Dani in case B) is said only if the email asked,
   or the player forwarded her reply to Dani on Night 1. Without it: no
   notebook line "not her. she never texted me", and Juno's reply chip
   "she says she didn't text me last night" isn't offered.
4. Revision §8.26 on Nights 2 and 3: no clock fallbacks, nothing arrives
   mid-page or mid-exchange. Dani's "here or text?", Orbit's Keep talking
   notification, Dani's contact card for Rachel, and Rachel's last three
   lines each come at the first pause after the step before them.
5. Dani's input in Orbit takes no typing on any night (§8.27). "then who
   did" answers a suggested reply "i never saw it", offered only when the
   player knows Orbit accepted for them and Dani was never told.
6. The notebook on Wednesday and Thursday shows its questions and answers
   (lines doc 2.6 and 3.5, and the one question that is never struck).
   Drop "her email?" from the later nights.

Lines in section 2.1 are drafts; build them as written. Done when the
three sample saves, plus one that wrote the email with each of its six
lines, each reach the credits, and in none of them does anyone on
Wednesday say something the player's own email already contradicted.
```

---

## 5. 要你定的

| # | 问题 | 我的建议 |
|---|---|---|
| 1 | 下一步做 2a，不是最后十分钟和充电 | 是。第一晚已经是三晚里最细的；断口在它后面 |
| 2 | 周二那一对不做，只留二月那一对 | 是 |
| 3 | 没人问过那条消息的玩家，周三早上不被告知「不是她」 | 是 |
| 4 | Rachel 周三的回信里不答应周六，要玩家先看 | 是。这样第三晚她那句 `saturday` 才是回答 |

## 6. 我没法做的

- **我不能直接在 Unity 里做。** 你电脑上的 `StayALittleLonger_Rebuild` 文件夹在 Remote Control 的列表里，但现在不对云端会话开放；云端这边也没有 Unity。所以还是照原来的办法：我写要做什么，你电脑上的开发会话做。
- **这三个星期有没有人玩过后两晚，我不知道。** 仓库里 12 月 3 日之后没有新的提交。如果你或者别人玩过，告诉我哪里最不对，顺序可以跟着改。

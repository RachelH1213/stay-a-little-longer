# 结尾那一页：完整的台词

第一晚结束时，笔记本翻过去的那一页：用玩家自己的口吻，写今晚做了什么。按这个玩家实际做的生成。

我对照了构建里已有的记录句子（`night1-lines.json` 里 `Log…`、`NightLog…`、`Unresolved…` 那几十句）和它们各自的条件（`Night1Engine.NightLogEntries()`）。**能用原句的地方用原句**，一个字不改；缺的才新写。新写的标了「新」，是草稿。

---

## 0. 规矩

| | |
|---|---|
| 口吻 | 玩家自己。第一人称，短句，有句号，句首大写。和已有的那些记录句子同一种写法（`Waited at Halfway Café. She never came.`）。 |
| 只写做过和看到的 | 不写感受，不写推断，不评价。`It was accepted for me.` 可以；`Orbit lied.` 不可以。这是 `evidence-matrix.md` 已定的规矩：游戏记的是玩家做了什么，不是玩家信了什么。 |
| 引玩家自己的话 | 放在引号里，照原样（小写，没有句号）。 |
| 长度 | 最多七行。一行最多两句。 |
| 顺序 | 按下面七格的顺序，不按钟点。没有内容的格子跳过。 |
| 没有 | 时间戳一列、标题以外的任何标签、还没解开的问题（那些在前面那一页）。 |

---

## 1. 七格

每一格从上往下找，用第一条符合的。条件里的英文是构建里已有的事实名。

### 第 1 格 · 咖啡店（每个人都有）

| 条件 | 这一行 | |
|---|---|---|
| 总是 | `Waited at Halfway Café. She never came.` | 原句 |

### 第 2 格 · 她为什么没来（每个人都有，用走到最远的那一条）

| 条件 | 这一行 | |
|---|---|---|
| 知道是六月开的（`knows_on_since_june`） | `She moved it at 5:12. It was accepted for me, by a setting I turned on in June.` | 新 |
| 知道是替自己接受的（`knows_auto_accepted`） | `She moved it at 5:12. It was accepted for me.` | 新，由两句原句并成 |
| 看过 History（`plan_history_viewed`） | `She moved it herself, at 5:12. It says I accepted.` | 原句 |
| 只知道是周六（`knows_reschedule`） | `The plan says Saturday. I don't know who moved it.` | 新 |
| 没看过计划 | `I didn't check the plan. Why would I.` | 原句（修订文档 §2.7 里定过的那一句） |

### 第 3 格 · 我做了什么（知道是替自己接受的才有）

| 条件 | 这一行 | |
|---|---|---|
| 自己关了开关，也拒绝了改期 | `Turned it off and declined the change. Neither reached her.` | 新 |
| 自己关了开关 | `Turned it off. The plan still says accepted.` | 原句 |
| Juno 替玩家关的（`auto_coordinate_off_by: juno`） | `Juno turned it off for me.` | 新 |
| 只拒绝了改期（`declined_change`） | `I declined it. It didn't go through.` | 原句 |
| 什么都没做 | `It's still on.` | 新 |

### 第 4 格 · 联系她

| 条件 | 这一行 | |
|---|---|---|
| Dani 发了邮件，玩家选的三句里有 `orbit said yes to saturday for me…` | `Dani emailed her. I told her what happened.` | 新 |
| Dani 发了邮件，选的里有藏邮箱或者她要走的那两句 | `Dani emailed her. I told her what I could see.` | 新 |
| Dani 发了邮件，只选了 `i waited…` 和 `are you ok` | `Dani emailed her. I told her I waited.` | 新 |
| 和 Dani 说过，没发邮件（`daniContacted`） | `I told Dani. She hasn't heard from Rachel either.` | 原句 |
| 向 Orbit 请求过显示邮箱（`verification_requested`），没找 Dani | `Asked Orbit to show her email. It's waiting for her.` | 原句改了三个词 |
| 只在 Orbit 里给她发过消息 | `I wrote to her. Delivered. Nothing back.` | 新 |
| 都没有 | （跳过） | |

在「玩家选三句」做出来之前，第一条到第三条用已有的 `Dani emailed Rachel.`。

### 第 5 格 · 那条消息

第一行（每个人都有）：

| 条件 | 这一行 | |
|---|---|---|
| 消息到了，玩家没打开过 | `A message came from her account. I didn't open it.` | 新 |
| 看了，对谁都没说过怀疑 | `She wrote back. 11:56 PM.` | 原句 |
| 说过怀疑，或者指出过一处 | `A message came from her account at 11:56 PM.` | 原句 |

（时间是它实际到的时刻。）

第二行（指出过不对的地方才有；指过几处的，用这个顺序里最靠前的一处）：

| 指的是 | 这一行 | |
|---|---|---|
| 最后在线的时间 | `It came at 11:56. She was last active at 5:12.` | 原句 |
| 计划的日子 | `It's sorry about tonight. The plan says Saturday.` | 原句 |
| 她不用句号 | `She never uses full stops.` | 原句 |
| 她总会问回来 | `She always asks something back.` | 原句 |
| 她会说出了什么事 | `She'd have said what happened.` | 原句 |
| 二月 | `She asked me about February. It says to drop it.` | 原句 |
| 没回答玩家问的 | `It doesn't say why she moved it.` | 原句 |

### 第 6 格 · Juno

| 条件 | 这一行 | |
|---|---|---|
| Juno 说了 `i can't say more than that`（`juno_declined_more`） | `Juno says it can't say more.` | 原句 |
| Juno 说了那句固定的话（`junoMisleadingReplyOccurred`） | `Juno said nothing showed it wasn't her.` | 原句 |
| 玩家今晚把 Juno 关了 | `I turned Juno off.` | 新 |
| 看了那条消息，没问过 Juno | `I didn't ask Juno about it.` | 新，截自一句原句 |
| 别的情况 | （跳过） | |

### 第 7 格 · 12:40（每个人都有）

第一行：

| 条件 | 这一行 | |
|---|---|---|
| 12:40 时醒着，手机开着 | `She left at 12:40. I kept {n} things.` | 新 |
| 同上，一样都没留 | `She left at 12:40. I kept nothing.` | 新 |
| 12:40 之前睡了 | `She left at 12:40. I was asleep.` | 新 |
| 12:40 时手机没电 | `She left at 12:40. My phone was dead.` | 新 |

`{n}` 写成词：`one thing`、`two things` … `twelve things`；再多写数字。数的是 12:40 时玩家手里所有来自她的卡片。

第二行（12:30 之后在她的对话里发过话才有）：

| 条件 | 这一行 | |
|---|---|---|
| 发过 | `The last thing I said was "{玩家最后那一句}".` | 新 |

### 多出来的（前面不满七行时，按这个顺序补）

| 条件 | 这一行 | |
|---|---|---|
| 做过 game night 的实验，Dani 说了她没接受 | `I moved game night. It said Dani accepted. She hadn't.` | 新，由三句原句并成 |
| 读过提袋里的纸条（`read_rachel_note`） | `Her note is still in the bag.` | 原句 |
| 看过 Screen Time | `I didn't open Orbit between 1:52 and 8:51.` | 原句（后一个时间是第一次拿起手机的时刻） |
| 用过她的充电宝 | `Her power bank is empty now.` | 新。充电宝还有电时不写。 |

### 超过七行时

必有的四行先占位：第 1、2、7 格的第一行，和第 5 格的第一行。其余按这个先后往里放，放满七行为止：第 4 格 → 第 3 格 → 第 5 格第二行 → 第 6 格 → 第 7 格第二行 → 多出来的。

放完之后仍然按格子的顺序排。

---

## 2. 三个玩家的这一页

**翻到底的：**

```text
Tuesday night

Waited at Halfway Café. She never came.
She moved it at 5:12. It was accepted for me, by a setting I turned on in June.
Turned it off. The plan still says accepted.
Dani emailed her. I told her what happened.
A message came from her account at 11:56 PM.
It came at 11:56. She was last active at 5:12.
She left at 12:40. I kept six things.
```

（`Juno says it can't say more.` 和最后那句话排在第八、第九，没放进来。这个玩家做的事比一页写得下的多。）

**只走了主线的：**

```text
Tuesday night

Waited at Halfway Café. She never came.
She moved it herself, at 5:12. It says I accepted.
I told Dani. She hasn't heard from Rachel either.
She wrote back. 11:56 PM.
She left at 12:40. I kept nothing.
```

**早早睡了的：**

```text
Tuesday night

Waited at Halfway Café. She never came.
I didn't check the plan. Why would I.
A message came from her account. I didn't open it.
She left at 12:40. I was asleep.
```

三页一比，玩家做了多少一眼看得出来。没有一行在说谁做得好不好。

---

## 3. 怎么出现

| 步 | 发生什么 |
|---|---|
| 1 | 玩家点 `Go to sleep`，选 `Sleep`。（之前 Juno 的 `before you sleep` 照旧。） |
| 2 | 房间暗下来一些。笔记本在画面中间打开，翻过一页（一声纸）。 |
| 3 | 最上面是 `Tuesday night`。下面的行由笔一行一行写出来，每行约 0.5 秒，每行一声很轻的笔。 |
| 4 | 写完。停住，等玩家。没有按钮：点任何地方继续。 |
| 5 | 笔记本合上。已有的最后一个画面（暗着的手机在 1:12 亮一下）。黑。 |
| 6 | `Wednesday, October 21` · `8:16 AM`。 |
| 7 | 锁屏。Dani 的一行（见第 4 节）。停三秒，或者点一下。 |
| 8 | 回到标题。 |

- 第 3 步写到一半时点一下：剩下的行直接全部出现。
- Reduce motion：不翻页，不一行一行写，整页直接出现；声音照常。
- 这一页存进存档。第二晚打开笔记本，`tue` 那个书签翻过去就是它。
- 夜晚是因为手机没电结束的：没有第 1 步，从第 2 步开始；第 7 格用 `My phone was dead.`。

---

## 4. 早上锁屏上的那一行

已定的四种（`revision-2026-11.md` §3.1），按第一晚的情况：

| 第一晚 | 锁屏上 |
|---|---|
| 夜里 Orbit 替玩家回了 Dani | `Dani` · `did you send this?` |
| 玩家自己回了她最后一句 | `Dani` · `she answered` |
| 玩家找过她，最后没人回 | `Dani` · `hey. you up?` |
| 玩家从没找过她 | `Dani` · `hey`，下面一条 `Dani` · `rachel emailed me. about you` |

- 第一种情况下，1:12 Orbit 的那条通知还在锁屏上，排在 Dani 的下面。
- 锁屏上不能点。这是第二晚的第一秒，第二晚还没做。
- Juno 不出现在这里（已定：第二晚它不先开口）。

---

## 5. 一共多少句

| | 数量 |
|---|---|
| 原句，一个字不改 | 19 |
| 新写的 | 19 |
| 需要的新条件 | 四个：邮件里选了哪几句；12:40 时玩家的状态（醒着、睡了、没电）；来自她的卡片数；12:30 之后最后发的一句 |

别的条件构建里都已经在记了。

## 6. 给开发会话的一段话

```text
The end page of Night 1 (docs/review/2026-12-fable-end-page.md has every line
and its condition):

After Sleep, before the last image: the notebook opens in the middle of the
dimmed room on a turned page titled "Tuesday night", and the pen writes up to
seven lines, one at a time (about 0.5 s each, a soft pen sound; a click shows
the rest at once; with Reduce motion the page appears whole). A click anywhere
goes on to the last image, the date card (Wednesday, October 21 · 8:16 AM) and
then the lock screen with Dani's first line by Night 1's state (revision §3.1),
held 3 s or until a click, then the title.

The lines are chosen from seven slots in a fixed order; four are always there
(the café, why she didn't come, the message, 12:40); the others fill up to
seven by the priority in §1. Lines marked as existing reuse the ids already in
night1-lines.json unchanged; the new ones are drafts until the author signs
them off. The page is saved with the night.

Tests: one EditMode test per slot's conditions; three whole pages (§2) as
fixtures; never more than seven lines; the fixed order kept.
```

## 7. 要你定的

| # | 问题 | 我的建议 |
|---|---|---|
| 1 | 最多七行，超过时按第 1 节末尾的先后取舍 | 是 |
| 2 | 19 句新写的，特别是每格里最常出现的那几句 | 请你过一遍，它们是你的口吻 |
| 3 | 这一页最后不加任何总结的话 | 是。最后一行就是 12:40 那一行，它自己就够了。 |

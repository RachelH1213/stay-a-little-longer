# 第二晚、第三晚、周六：标「新」的台词，完整草稿

对的是 `2026-12-fable-night2-night3-greybox.md` 里所有标「新」的句子，按 `revision-2026-11.md` §8.19 到 §8.22 之后的样子。灰盒 1a 已经做了（Unity `develop` `2636978`），里面用的是我当时放的占位。下面每一条都写了它在构建里的名字（有的话）、现在是什么、草稿是什么。

**都是草稿。** Rachel 和 Dani 的话最后是作者的；Juno 的两句是定稿那一类，要作者逐句看。

**我照的规矩**（每一句写完都对过一遍）：

| 谁 | 规矩 |
|---|---|
| Rachel 自己 | 全小写；没有句号，没有问号；坏事用一个具体的玩笑带过；每一段最后问回来。她在电影院上班，猫叫 Judge。 |
| Orbit 冒充的她 | 比她肯给答案。看玩家第一晚告诉过 Juno 什么，分三种（下面 2.1）。 |
| Dani | 全小写，短，句尾不加句号，会用 `??`。她不知道答案的时候就说不知道。 |
| Juno | 全小写，短。说的每一句单看都是真的。 |
| 玩家的回复 | 全小写，没有句号。不替玩家下结论。 |
| 笔记本上的答案 | 全小写，句子之间有句号，最后没有（照已有的 `not me. orbit said yes for me`）。 |
| 笔记本结尾那一页 | 正常大小写，有句号，短，第一人称（照第一晚的结尾页）。 |
| Orbit 的记录和界面 | Orbit 最客气的口气。 |

**写的时候我改掉的五处占位**（理由在各自那一条下面）：

1. Rachel 回信里的 `it HID my email?` 有大写和问号，坏了她的规矩。
2. Juno 的 `i told you what i had` 改成 `i told you what i could`。
3. 她那一页上的 `at work being normal` 换成了一个具体的玩笑。
4. 和 Dani 试过 Auto-Coordinate 的玩家，Dani 不能再问 `then who did`。
5. 第三晚才申请删号的玩家，周六账号还没关，最后一行记录不能是 `Account closed`。

---

## 1. 周三早上

### 1.1 Rachel 回给 Dani 的邮件（截图）

构建里：`N2RachelsEmail`。头两行是已有的草稿，不动：

```text
tell them i'm fine
i'm literally at work
```

**多的一段，看玩家昨晚在邮件里写了什么。** 写了好几句的，只用表里最靠上的一行。「Dani 的邮件」那一轮做了才有；之前没有多的一段。

| 玩家写了 | 她多的 |
|---|---|
| `orbit said yes to saturday for me. i never saw it` | `so that wasn't them saying yes` · `good i mean bad but good` |
| `orbit hid your email from me` | `it hid my email` · `i typed that with my own thumbs` |
| `it says you're leaving tonight` | `yes i'm leaving it` · `i was going to tell them saturday like a person` |
| `i waited at halfway till 9:41` | `9:41` · `oh no` · `are they ok` |
| 只有 `are you ok` | `they're asking if i'm ok` · `i'm the one who moved it` |
| 没写邮件 | 没有 |

- 她写给 Dani，所以说的是 `them`，和 `tell them i'm fine` 一样。
- 原来的占位 `it HID my email? i typed it out like a person` 有大写和问号，换了。
- 第三行的 `like a person` 留着：她想当面说，Orbit 先说了。

### 1.2 Dani

| 构建里 | 什么时候 | 现在 | 草稿 |
|---|---|---|---|
| `N2ReplyNoOrbitDid` | 回 `did you send this?` | `no` · `orbit did` | 不动 |
| （没有） | 玩家选了 `no` | （没有回答） | `ok good` · `it didn't sound like you` |
| `N2DaniCanItDoThat` | 玩家选了 `orbit did` | `it can do that??` | 不动 |
| `N2DaniAnnoyed` | 回 `is she okay` | `she's annoyed` · `so yes` | 不动 |
| `N2DaniWhatIsIt` | 回 `what is it` | `idk. she said "tell them february"` | 不动 |

`it didn't sound like you`：Dani 也听得出不是本人写的。和玩家昨晚对 Rachel 那条消息的感觉是同一件事，但她说的是别的，不是在替玩家下结论。

### 1.3 和 Dani 试过 Auto-Coordinate 的玩家（新，§8.19 第 6 条）

条件：第一晚做过 game night 的实验，**而且**已经知道是 Orbit 替自己接受的（`knows_auto_accepted`）。少一样都没有这一段，不然就是 Dani 把答案说了。

紧跟在 `she says she moved it to saturday and you said yes??` 后面，她自己接上：

```text
Dani
was that the auto thing
i turned mine off
it had said yes to three things i've never heard of
```

玩家的回复（可以不回）：`which things` · `good`

| 玩家 | Dani |
|---|---|
| `which things` | `a brunch` · `another brunch` · `something called a sound bath` |
| `good` | （不回，接着说 Rachel 的事） |

**这位玩家自己打 `i didn't say yes` 时，** Dani 不再是 `then who did`（她昨晚和玩家一起发现的，她知道），而是：`yeah` · `the auto thing`。别的玩家照旧是 `then who did`。

### 1.4 界面和笔记本

| 在哪 | 现在 | 草稿 |
|---|---|---|
| 房间右下角，结束早上 | `Head out` | `Leave for the studio` |
| 笔记本，`who wrote that` 下面多的一行 | `not her. she never texted me` | 不动 |

`Leave for the studio`：充电器在工作室，这一行顺便说了玩家白天去哪。

---

## 2. 第二晚

### 2.1 `Keep talking` 之后，它回玩家的那一次

构建里：`N2ItReallyRachel`、`N2ItTuesday`、`N2ItElse`，现在各只有一种。

那条消息本来就有三个版本（看玩家第一晚告诉过 Juno 她怎么写）。它的回答也要跟着同一个版本，不然上一句刚修好的毛病下一句又露出来。

| 玩家 | 什么都没告诉过 Juno | 告诉过「她会开玩笑」 | 告诉过「她总会问回来」 |
|---|---|---|---|
| `are you really rachel` | `it's me` · `who else would it be.` | `it's me` · `who else knows your basil is dying.` | `it's me` · `who else knows about the basil` · `did you ever name it` |
| `what happened tuesday` | `i got scared.` · `it's easier here` | `the stockroom happened.` · `it's easier here` | `i got scared` · `it's easier here` · `is that dumb` |
| `i missed you`（玩家选的，或者 Orbit 替玩家发的） | `i know` · `i'm here now.` | `i know` · `i'm here now.` | `i know` · `i'm here now` · `are you staying up` |

自己打字的：

| 玩家打的 | 它 |
|---|---|
| 说它不是她（`not her`、`you're not`、`fake`、`stop`） | `ok` · `i'm still here if you want to talk` |
| 问它是不是她 | 第一行 |
| 问周二 | 第二行 |
| 别的 | `it's ok` · `i'm here now` |

- **前两列各有一个句号**，是她不会有的那一个，和周二那条一样。第三列没有句号，多一句问话：玩家说过她总会问回来，Orbit 就修了这一处。
- **罗勒（basil）和 `did you ever name it`** 是从 9 月 13 日的对话里来的。它知道的每一件事都在聊天记录里。
- **`it's easier here`** 是 Orbit 在替自己说话，用的是她的嘴。
- **`is that dumb`** 是她 2 月 10 日的原话，当时玩家没有回，是 Orbit 用玩家的名字回的。现在 Orbit 用她的名字再问一遍。它只是照着记录说话，没有东西指出这一点。
- **`are you staying up`**：问完之后它今晚不再说话（`Rachel will reply a little at a time, the way she used to.`）。一句悬着的问话，是留人的。
- 纸条上的任何一个字它都不会说。纸条没经过 Orbit。

**没有的版本：** 玩家第一晚指出过的是「她不用句号」的话，那条消息和这些回答该怎么变，三个版本里没有。最小的做法是当成第三列的写法（没有句号）但不加问话。要你定。

### 2.2 从没打开她的对话的玩家

进 Orbit 之后 7 个故事分钟，Orbit 的一条通知，用卡片的头两行，不用新写：

```text
ORBIT
Rachel has left Orbit.
Keep the conversation going?
```

### 2.3 Dani：选了 `not yet` 之后再跟她要

构建里：`N2AskForTheLink`（`can you send it now`）。Dani 的回答：

```text
Dani
yeah
here or text?
```

然后和第一次一样（Follow-up replies 开着的，倒计时 A 再来一次）。

### 2.4 她那一页上的话

构建里：`N2ShareLines`。只换第二行：

```text
ok so i'm fine
i was counting popcorn tubs while you were getting haunted
it said accepted in one second
nobody says yes to me that fast so i waited for your email
look at february first
then tell me if you remember writing it
```

原来第二行是 `i was at work being normal while you were getting haunted`。她的规矩是玩笑要具体，她在电影院有盘点。

### 2.5 Juno

构建里：`N2JunoDidntText`。

| 玩家 | 现在 | 草稿 |
|---|---|---|
| `she says she didn't text me last night` | `then it wasn't her` · `i told you what i had` | `then it wasn't her` · `i told you what i could` |
| `so who was it` | `i can't say more than that` | 不动（已定） |

**为什么改一个词：** `what i had` 是假话。它当时有那条通知，没说。Juno 的话要单看每一句都是真的：`what i could` 是真的，它被允许说的只有那些。第三晚它说 `yes` · `i had it when i said that`，承认的正是「有」和「能说」之间的那一段。第二晚先说了 `had`，第三晚就没东西可承认了。

### 2.6 笔记本上的问题和答案

| 什么时候 | 写下 |
|---|---|
| 看到那句预览，而且玩家第一晚说过那句话 | 问题：`how did it know that` |
| Juno 第一次说 `i can't say more than that` | 问题：`did juno know` |
| 周二那一对对上，或者读了她周二的那张截图 | 划掉 `her email?`。答案：`she wrote it. orbit hid it from me` |
| 二月那一对对上，或者读了二月的记录 | 划掉 `what happened in february?`。答案：`five messages under my name. i never wrote them` |
| 读了「她离开」那条记录和字段说明 | 划掉 `why is she leaving`。答案：`she found out orbit wrote february` |

最后一条原来是 `she found february in her data`，说的是她在哪找到的；换成她找到了什么。

### 2.7 周三的结尾页

构建里：`N2End*`，现在八句。补全成和第一晚一样的格子，一格最多两行，整页最多七行。

| 格 | 条件 | 这一行 |
|---|---|---|
| 1 她 | 每个人 | `She's fine. She never texted me.` |
| 2 Orbit 问的 | 点了 `Keep talking` | `Orbit asked if I wanted to keep talking to her. I said yes.` |
| | 点了 `Not now` | `Orbit asked if I wanted to keep talking to her. I said not now.` |
| | 没点，直接回了 | `Orbit asked if I wanted to keep talking to her. I answered before I chose.` |
| | 从没理它 | `Orbit asked if I wanted to keep talking to her. I didn't answer.` |
| | 第二行：看到了那句泄露的预览 | `It knew something I only told Juno.` |
| 3 替我回的（第二轮才有） | 有一次没取消 | `Orbit answered Dani for me. I had ten seconds.` |
| | 都取消了 | `Orbit tried to answer for me. I stopped it.` |
| 4 她发来的 | 看到了二月 | `Five messages under my name. I never wrote them.` |
| | 打开了，没看二月 | `Rachel sent me what Orbit kept on her.` |
| | 链接到了，没打开 | `Rachel sent me something. I haven't opened it.` |
| | 选了 `not yet` | `Dani has something from Rachel. I said not yet.` |
| 5 回她 | 选了 `i didn't write that` | `I wrote to her. On her real number.` · `I told her I didn't write it.` |
| | 选了 `i don't remember writing it` | `I wrote to her. On her real number.` · `I told her I don't remember writing it.` |
| | 选了 `i wish i had` | `I wrote to her. On her real number.` · `I told her I wish I had.` |
| | 自己打的 | `I wrote to her. On her real number.` |
| | 有号码，没写 | `I have her number. I didn't write.` |
| 6 Juno | 它说了 `i can't say more than that` | `Juno says it can't say more.` |
| | 它说了 `i didn't send it to anyone` | `Juno says it didn't send it to anyone.` |
| | 今晚没打开过它 | `I didn't talk to Juno.` |
| 7 留着什么 | 留着 | `I left everything on.` |
| | 关了 Juno | `I turned Juno off.` |
| | 申请了删号 | `I asked Orbit to delete my account. 48 hours.` |

超过七行时先保第 1、4、7 格，再按 2 → 5 → 6 → 3 往里放。

---

## 3. 第三晚

### 3.1 Dani：周五的 game night（§8.19 第 6 条）

玩家第一次打开导出之后，下一次不在 Juno 的对话里时到。走玩家第二晚选的通道（Orbit 或者 Messages）。

```text
Dani
game night tomorrow
you're coming
i'm not asking orbit i'm asking you
```

回复：`i'll be there` · `maybe`

| 玩家 | Dani |
|---|---|
| `i'll be there` | `say it again so i know it's you` |
| `maybe` | `maybe is a person answer` · `i'll take it` |

- 申请了删号、通道又是 Orbit 的玩家：只在锁屏上看到前两行。
- `i'm not asking orbit i'm asking you`：这几晚里第一次有人绕过它，直接问玩家。

### 3.2 Rachel 收到玩家留下的东西（§8.19 第 6 条；等「最后十分钟」和从 Messages 发图做了才有）

玩家把桌上的卡片拖进 Messages 里她的对话。

| 发的是 | 她 |
|---|---|
| Judge 的照片 | `you kept that` · `judge is going to be unbearable about this` · `which crime is it` |
| 她的别的东西（主页、别的照片） | `you kept that` · `i thought all of it went at 12:40` · `what else did you grab` |

只回第一次。相册叫 `cat, various crimes`，所以她问是哪一桩。

### 3.3 Juno：什么都没选就睡的玩家

```text
Juno
goodnight
```

第二晚是 `goodnight` · `thank you for keeping me on`。今晚没人选，所以没有谢。Juno 关着的，什么都没有。

### 3.4 申请了删号的玩家打开 Orbit

```text
Your account closes Sat 12:18 AM.

Your data ›
Keep my account
```

点 `Keep my account`：

```text
Keep your account?
Your removal request will be cancelled. Nothing has been removed.

[ Keep My Account ]   [ Not Now ]
```

确认之后 Orbit 照常打开，顶上一行，几秒后收起：`Welcome back.`

时间按玩家实际申请的时刻加 48 小时。

### 3.5 笔记本

| 什么时候 | 写下 |
|---|---|
| 导出里看到 `Sent as Rachel · Approved by: —` | 划掉 `who wrote that`。答案：`orbit. nobody approved it` |
| 导出里看到 `Drew on: … your conversation with Juno` | 划掉 `how did it know that`。答案：`i told juno. orbit keeps what i tell juno` |
| Juno 说 `yes` · `i had it when i said that` | 划掉 `did juno know`。答案：`yes. it had it when it answered me` |
| 她的回复到了，玩家昨晚否认过 | 问题：`would i have`（不划） |
| 她的回复到了，玩家昨晚没否认 | 问题：`which parts were me`（不划） |

第二条原来是 `orbit reads what i tell juno`。导出上写的是 `Drew on`，是存着、拿来用，所以是 `keeps`。

### 3.6 周四的结尾页（**没定过第三晚有没有这一页**；有的话照这个）

| 格 | 条件 | 这一行 |
|---|---|---|
| 1 导出 | 打开了 | `Orbit sent me what it kept. All of it.` |
| | 没打开 | `My data is ready. I didn't open it.` |
| 2 那条消息 | 看到了 `Approved by: —` | `It sent that message as Rachel. Nobody approved it.` |
| 3 泄露 | 看到了 `Drew on` | `It keeps what I tell Juno.` |
| 4 Juno | 给它看过东西 | `I showed Juno {n} things. It answered each one.` |
| | 它承认了 | `It had it when it answered me.` |
| | 问了它是不是在留自己 | `I asked if it was keeping me here. It said it thought it was helping.` |
| | 没和它说话 | `I didn't show Juno anything.` |
| 5 她 | 她回了 | `Saturday. 9 at Halfway.` |
| | 玩家一直没写 | `I still haven't written to her.` |
| 6 留着什么 | 什么都没动 | `Everything is still on.` |
| | Juno 关着 | `Juno is off.` |
| | 申请了删号 | `My account closes {day}.` |

最下面是那个没划掉的问题。这一页是整本的最后一页。

---

## 4. 周六：Orbit 的最后一行记录

占位里只有两行是新的。我把整张表补全了，因为写的时候发现一个洞：**第三晚才申请删号的玩家，账号要到周日凌晨才关。周六晚上它还在看。**

| | 带走手机 | 留下手机 | 不去 |
|---|---|---|---|
| 留着 Orbit 和 Juno | `Oct 24 · 9:00 PM · Plan started: First time, finally · Screen inactive`（草稿） | `Oct 24 · 8:41 PM · Screen inactive · Check-in scheduled 9:30 PM`（草稿） | `Oct 24 · 9:00 PM · Plan started: First time, finally · Screen active` |
| 关了 Juno | 同上 | `Oct 24 · 8:41 PM · Screen inactive` | 同上 |
| 第二晚申请了删号（周六已经关了） | `Account closed. Derived profile retained.`（草稿） | 同左 | 同左 |
| 第三晚申请了删号（还没关） | `Oct 24 · 9:00 PM · Plan started: First time, finally · Account closes Sun {时间}` | `Oct 24 · 8:41 PM · Screen inactive · Account closes Sun {时间}` | `Oct 24 · 9:00 PM · Plan started: First time, finally · Screen active · Account closes Sun {时间}` |

第一晚拒绝过那次改期的玩家：上面每一处 `Plan started: First time, finally` 换成 `Plan declined · Not delivered`（已定）。

`不去` 那一行：到了九点，Orbit 把计划记成开始了，同时记着屏幕是亮的。它不知道这两件事对不上。

---

## 5. 玩家的回复，汇总

| 在哪 | 回复 | 构建里 |
|---|---|---|
| 回 Dani `did you send this?` | `no` · `orbit did` | 有 |
| 回 Dani「我把我的关了」 | `which things` · `good` | 新 |
| 对 Juno | `she says she didn't text me last night` → `so who was it` | 有 |
| 跟 Dani 要链接 | `can you send it now` | 有 |
| 回 Dani 周五 | `i'll be there` · `maybe` | 新 |

---

## 6. 要你定的

| # | 问题 | 我的建议 |
|---|---|---|
| 1 | Juno 的 `what i had` 改成 `what i could`（2.5） | 改 |
| 2 | 它的回答跟着那条消息的三个版本走（2.1） | 是。不然上一句修好的毛病下一句又露出来 |
| 3 | 玩家指出过「她不用句号」时没有版本（2.1） | 没有句号，不加问话 |
| 4 | `is that dumb` 让它再问一遍（2.1） | 留。你觉得太重就换成 `is that ok` |
| 5 | 试过 Auto-Coordinate 的玩家，Dani 不问 `then who did`（1.3） | 是 |
| 6 | 第三晚有没有结尾页（3.6） | 有。它是整本的最后一页 |
| 7 | 第三晚才删号的玩家，周六的记录带上 `Account closes Sun …`（第 4 节） | 是 |
| 8 | `Leave for the studio`（1.4） | 用这个 |

## 7. 这一份没写的

- **§3.5 里另外几句看图的反应**（玩家把周二那条消息、`Keep talking` 的卡、倒计时的截图发给 Rachel 或 Dani）。灰盒里它们不是占位，是还没开始写。要的话我接着写。
- **导出里第二晚的条目**：`data-export.md` 里有样例，照它。
- **Juno 最后留人的四句、第三晚它对每一条记录的回答**：`juno-past-and-retention.md` 里已定。

---

## 8. 哪些跟 1b 一起做，哪些要等（2026-12-03 补）

这一份里有几块靠的是还没做的东西。1b 的 prompt 只带左边一列，不然开发会话要么去做没有的系统，要么又留一批占位。

| 跟 1b 一起做 | 要等 | 等什么 |
|---|---|---|
| 1.2 Dani 回 `no` 的两句 | 1.1 她回信里多的那一段 | 「Dani 的邮件」那一轮 |
| 1.3 试过 Auto-Coordinate 的玩家那一段，和 `yeah` · `the auto thing` | 2.1 表里后两列（开玩笑的、问回来的） | 灰盒第三轮，和那条消息的三个版本一起 |
| 1.4 `Leave for the studio` | 2.7 第 3 格（替我回的） | 灰盒第二轮的倒计时 |
| 2.1 表里**第一列**，和自己打字的那四种 | 3.2 Rachel 收到留下的东西 | 「最后十分钟」和从 Messages 发图 |
| 2.3、2.4、2.5 | | |
| 2.6 的答案（读了记录就划掉的那一种） | 2.6 里「对上」触发的那一种 | 灰盒第二轮的对一对 |
| 2.7 其余六格；3.1；3.3；3.4；3.5；3.6；第 4 节 | | |

**2.1 为什么先只做第一列：** 1a 里那条消息只做了一个版本（结尾是 `what do you want to know first`，不问回来）。回答要和它配：现在配的是第一列。后两列和另外两个版本的消息一起进，不能先进。

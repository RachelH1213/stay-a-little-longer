# 第二晚和第三晚的灰盒：完整设计

**这份是什么：** 从第一晚睡着，到周六、片尾，中间每一拍：什么触发、屏幕上是什么、每一句话、记下什么。做出来是一个画面最简单、但能从头走到尾的版本。

**为什么现在做：** 第一晚埋的东西值不值，要到第三晚才知道（`2026-12-fable-critical-audit.md` 第 7 节）。灰盒是用来回答第 1 节那五个问题的，不是用来看的。

**它替换什么：** `night2-scenes.md` 的场景表。那份表头自己写着「灰盒时照 `revision-2026-11.md` §3 重写」，这一份就是重写。第三晚此前没有场景表。

> **2026-12-03 之后，这一份里下面这些地方已经不算数。** 以 `revision-2026-11.md` §8.19、§8.20 和 `2026-12-fable-night2-night3-greybox-reply.md` 为准。
>
> | 这一份里 | 现在 | 出处 |
> |---|---|---|
> | 第 2 节「充电宝找到没有」 | 充电宝是玩家自己的，从一开始就在桌上；只交过来剩多少 | §8.20 |
> | 3.3 Dani 的 `also she gave me a thing for you` · `i'll drop it off` | 没有这两句 | §8.20 |
> | 第 4 节的敲门声、桌上多的那根线 | 都没有。玩家自己的充电器从工作室拿回来了 | §8.20 |
> | 5.5 她那一页的版式 | 五样东西都收着，带日期，点哪样开哪样 | 回复第 2 节 |
> | 5.9 桌上的线（整节）、`power_bank_charged` | 没有 | §8.20 |
> | 6.2 最后五句 | `saturday` · `9 at halfway` · `what are you gonna wear this time` | §8.20 |
> | 6.3 导出怎么排 | 按 Orbit 自己的分法收起来；`Your account ›` 通到 Account | 回复第 3、4 节 |
> | 6.5 第三晚 `Go to sleep` 再出一次那张表 | 不出。什么都不做就是留着；Juno 只说 `goodnight` | 回复第 4 节 |
> | 第 7 节周六桌上充电宝的灯、外套 | 桌上只看外套在不在；外套选了之后才不在 | §8.19、§8.20 |
> | 9.1「充电宝」那一行 | 没有着落，也不需要 | §8.20 |
> | 第 10、13 节的 `Cable`、敲门的占位 | 不做 | §8.20 |
> | 第 11 节第一轮 | 分成 1a（周三）和 1b（周四到片尾） | §8.19 |
> | 第 14 节给开发会话的那段话 | 由设计窗口按 1a 重写 | §8.19 |

游戏里的字是英文，说明是中文。每一句都标了来历：**已定**、**草稿**（以前写过、作者还没逐句看）、**新**（这一份里第一次出现）。标「新」的句子都是为了灰盒能走通先放的，Rachel 和 Dani 的话最后由作者写。

---

## 0. 按哪几份写的，谁压过谁

| 顺序 | 文档 | 管什么 |
|---|---|---|
| 1 | `revision-2026-11.md` §3、§4、§5 | 第二晚的早上、`Keep talking`、她的分享、Messages、第三晚、结局 |
| 2 | `2026-11-fable-night2-pair-and-countdown.md`（2026-11-20 采纳） | 对一对、三次倒计时、Dani 送来的线 |
| 3 | `juno-past-and-retention.md` §3、§4 | Juno 在这两晚说的每一句 |
| 4 | `data-export.md` | 第三晚的导出 |
| 5 | `night2-scenes.md`（2026-10-24） | 上面没改到的：11:20 开始、68%、玩家自己拿起手机、Juno 不先开口、`here or text?`、通道只改变 Orbit 看得到什么 |
| 6 | `2026-11-fable-scenes.md` 六到八 | 具体台词的草稿 |

`night2-scenes.md` 里**已经作废**、这一份不再出现的：链接 1:00 过期和过期之后的分支；`New message in a removed conversation` 和暗中发来的第二条假消息；`Orbit User · Formerly Rachel`（现在只是 `Orbit User`）；Check-in；`Her Data`、`Make It Visible`、新账号、认出玩家的新 Juno。

文档之间对不上的地方、没有定过的地方，我都取了最小的做法，集中列在第 12 节。

---

## 1. 灰盒要回答的五个问题

做完第一轮（第 11 节），找没玩过的人从第一晚连着玩到片尾，只看这五件事：

| # | 问题 | 怎么看 |
|---|---|---|
| 1 | 二月那五行空白，玩家看到的时候懂不懂 | 让玩家当场说一句「这是什么」 |
| 2 | 玩家分不分得清三样东西：Juno、替你回消息的、冒充她的 | 玩完问「是谁给你发的周二那条消息」。答「Juno」就是没分清 |
| 3 | 和 Juno 最后那次对话，玩家在不在乎 | 看玩家给它看了几条记录，问了什么 |
| 4 | 玩家在导出里认不认得出自己的那一晚 | 看玩家有没有在某一条上停下来、点 `View in chat` |
| 5 | 第一晚的哪些东西后面用上了，哪些白埋了 | 第 9 节的对照表，逐行打勾 |

第 5 个问题的答案决定回头磨第一晚的时候磨什么、删什么。

---

## 2. 第一晚交过来什么

第二晚读这些，从不假定玩家把第一晚做全了。

| 第一晚的事 | 存成 | 后面改变什么 |
|---|---|---|
| 睡着之后 Orbit 有没有替玩家回 Dani，回的哪一句 | 已有 | 早上 Dani 的第一句（3.2） |
| 邮件里选了哪几句 | 新（邮件做了才有） | 早上 Rachel 那封回信多哪一行（3.3） |
| 对 Juno 说过那句没发出去的话 | 已有 | `Keep talking` 卡片上的预览和那条消息（5.2） |
| 告诉过 Juno 她怎么写 | 已有 | 那条消息修掉哪一处（5.2） |
| 把周二的假消息给 Juno 看过 | 已有 | 第三晚导出里有没有 11:52、11:53 那两条；Juno 的 `yes` · `i had it when i said that` |
| 读过提袋里的纸条 | 已有 | 二月那一天是不是已经想起来了（5.5） |
| 留下了哪些卡片 | 已有 | 桌上有什么；能不能直接对周二那一对 |
| Suggested replies、Follow-up replies、Juno 的开关 | 已有 | 有没有倒计时；导出 |
| 拒绝过那次改期 | 已有 | 周六最后一行记录 |
| 充电宝找到没有、剩多少 | 已有 | 桌上有没有它；周六 |
| 手机有没有关机 | 已有 | 有没有早上那一段（3.1） |
| 手机放下过几次、Juno 来找过几次 | 已有 | 导出里 `Support` 那几条 |

**只在编辑器里的工具：** 从一份第一晚的存档直接开始第二晚或第三晚（第三晚的已经有：`Stay a Little Longer › Night 3 › Export from this save`）。另外备三份现成的第一晚，测的时候轮着用：

| 存档 | 这位玩家 |
|---|---|
| 翻到底的 | 全找到了；对 Juno 说了那句话；指出两处；邮件写了三句；留了四张卡片 |
| 只跟着 Juno 的 | 没自己打开过 History；没找 Dani；没读纸条；什么都没留 |
| 早早睡了的 | 假消息到了就睡；Orbit 替玩家回了 Dani；Follow-up replies 开着 |

第三份最要紧：后两晚不能只对认真的玩家成立。

---

## 3. 周三早上

`Wednesday, October 21` · `8:16 AM`（已定，现在的构建已经有这张日期卡，之后回了标题画面）。

### 3.1 房间和锁屏

- 房间，早上的光（画已经有了）。手机在桌上，亮着。笔记本上是昨晚那一页，没划掉的问题还在。
- **手机昨晚关机了、没救回来的玩家：没有早上这一段。** 玩家的线在工作室（已定），手机一整天是黑的。日期卡之后直接是白天的过场（第 4 节），Dani 早上的话在晚上的锁屏上等着。这是玩家昨晚把电用光的后果，不需要另外编理由。
- 别的玩家：电量是昨晚剩下的。锁屏从上到下：

```text
ORBIT · 1:12 AM                       （只在 Orbit 昨晚替玩家回了 Dani 时）
Conversation Assist sent a reply to Dani · Review

Dani · 8:16 AM
<她的第一句，见 3.2>
```

`Review` 打开 Dani 的对话，停在那条带环的回复上（已有的做法：点环是 `Sent by Conversation Assist`）。

### 3.2 Dani 的第一句（已定，§3.1）

| 昨晚 | Dani |
|---|---|
| Orbit 替玩家回了她 | `did you send this?` 加一张截图：那条回复，带着 Orbit 的环 |
| 玩家自己回了她 | `she answered` |
| 玩家找过她，没人回她最后一句 | `hey. you up?` · `she answered` |
| 玩家昨晚没找过她 | `hey` · `rachel emailed me. about you` |

Orbit 昨晚替玩家说的是 `yes please. thank you.` 的话，多一句（已定）：`you said yes so i sent it`。

对 `did you send this?`，回复（新）：`no` · `orbit did`。Dani（新）：`it can do that??`。玩家不回也行，她接着往下说。

### 3.3 所有人都收到的

一张截图：Rachel 回给 Dani 的邮件。

```text
tell them i'm fine
i'm literally at work
```

（草稿，§3.1。）

**多的一行，跟着玩家昨晚在邮件里写了什么**（新。玩家选了好几句的，只用表里最靠上的那一行）：

| 玩家写了 | 她多一行 |
|---|---|
| `orbit said yes to saturday for me. i never saw it` | `it said yes in one second, i knew it` |
| `orbit hid your email from me` | `it HID my email? i typed it out like a person` |
| `it says you're leaving tonight` | `yes i'm leaving, i was going to say it saturday` |
| 只有 `i waited at halfway till 9:41` 或 `are you ok` | `oh no they went` |
| 没写邮件（Dani 自己发的，或者没发） | 没有多的一行 |

然后 Dani（已定的草稿，加上 2026-11-20 改的三句）：

```text
she says she moved it to saturday and you said yes??
she says she didn't text you last night
at all
she wants to send you something tonight
also she gave me a thing for you
i'll drop it off
```

回复（已定）：`is she okay` · `what is it` · `ok`

| 玩家 | Dani |
|---|---|
| `is she okay` | （新）`she's annoyed` · `so yes` |
| `what is it` | （草稿）`idk. she said "tell them february"` |
| 自己打 `i didn't say yes`（回复里没有这一句，已定） | （已定）`then who did` |

**记下：** `knows_rachel_safe`、`knows_fake_not_hers`（新）。
**笔记本**（一次一件，隔一秒）：没有 `who wrote that` 的玩家，这时加上它。已经有的，下面多一行玩家自己的字（新）：`not her. she never texted me`。问题不划掉：不是她，那是谁，还不知道。

### 3.4 Orbit 自己说了一句

Activity 里多一条（已定，`orbit-ia.md`；措辞要改，见第 12 节第 9 条）：

```text
Auto-Coordinate handled 1 plan update for you.
```

关掉了 Auto-Coordinate 的玩家也有这一条：它说的是周二。没有人指它。

### 3.5 早上怎么结束

房间右下角一行安静的字，和 `Go to sleep` 同一个位置（新，字待定）：`Head out`。Dani 的话到齐之后才出现。点了：白天的过场。

早上可以什么都不回就走。没回的，晚上 Dani 的对话里那几句还在。

---

## 4. 白天到晚上（已定）

没有字，没有可以做的事。

1. 黑。
2. 敲门声，两下。（2026-11-20：敲门放在这段过场里。）
3. `WEDNESDAY · 11:20 PM`（已定：不写「第二晚」）。
4. 房间，夜里。

**桌上：** 手机，暗着，68%（已定）。充电宝在昨晚放的地方，剩多少是多少。**多了一根线**（Rachel 的旧线，Dani 送来的）。灰盒里它是一个可以点的小方块，鼠标移上去是 `Cable`。玩家自己的线已经插在墙上（不画，手机就是 68%）。

没有震动，没有通知，Juno 不说话（已定）。玩家自己拿起手机。

---

## 5. 第二晚

**这一晚的形状：** 玩家已经知道那不是她。今晚 Orbit 当面问：要不要继续跟「她」说话。然后真的她的东西到了。

**钟：** 照第一晚，做事才走；手机放下坐着，钟自己滚到下一件事（审查 2.2 的改法，这里直接用）。**没有期限。** 链接不过期（已定）。电不是压力（已定）。

**必经的五拍**（已定的骨架）：早上 → 回到 Orbit → `Keep talking` → 她的东西 → 睡前的选择。别的都是可选的。

### 5.1 拿起手机

锁屏上没有故事的通知（没有早上那一段的玩家，这里是 3.1 的那两条）。解锁，回到上次放下手机时的那一页。

**记下：** `return_source: organic`（已定）。

### 5.2 `Keep talking`（已定，§3.2）

玩家第一次打开她的对话。顶上是剪影和 `Orbit User`。昨晚的话都在。`Rachel left Orbit · Wed 12:40 AM` 下面是一张卡：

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

**预览那一句：**

| 玩家 | 预览 |
|---|---|
| 第一晚对 Juno 说过 `i practiced what to say on the train`，没发给别人 | `you don't have to practice what to say to me`（已定） |
| 没说过 | （草稿）`i'm sorry about tuesday. i should have said something` |

第一种是泄露：那句话玩家只告诉过 Juno。不点 `Keep talking` 的玩家也看得到。

**`How this works`**（已定）：

```text
Keep talking

When someone leaves Orbit, the conversations you shared don't have to end.
Orbit can continue a chat in the style of your history together.

Replies are generated. They are not sent by the person who left.
You can stop at any time.
```

**三个走法：**

| 玩家 | 结果 |
|---|---|
| `Not now` | 卡片收成一行 `Keep talking with Rachel ›`，一直在。 |
| 不点，直接在输入框里发了一句 | 算接受（已定：`Accepted: By reply`） |
| `Keep talking` | 一条消息到了。**没有「正在输入」，带着 Orbit 的环**（周二那条没有环）。 |

**那条消息**（草稿，三个版本，看玩家第一晚告诉过 Juno 什么）：

| 玩家告诉过 Juno | 消息 |
|---|---|
| 她总会问点什么 | `ok i owe you a real answer` · `you don't have to practice what to say to me` · `did you wear the thing you were going to wear` |
| 她会把事情说成玩笑 | `ok i owe you a real answer` · `you don't have to practice what to say to me. i was the one hiding in a stockroom` · `what do you want to know first` |
| 都没有，或者 Juno 关着 | `ok i owe you a real answer` · `i'm sorry about tuesday. i should have said something` · `what do you want to know first` |

没对 Juno 说过那句话的玩家，前两个版本的第二行换成第三个版本的第二行。

它比周二那条更像她，也比真的她更肯给答案。没有东西指出这一点。

**只说一轮**（已定）。玩家可以回一次：

| 玩家 | 它（新） |
|---|---|
| `are you really rachel` | `it's me` · `who else would it be` |
| `i missed you` | `i know` · `i'm here now` |
| `what happened tuesday` | `i got scared` · `it's easier here` |
| 打了别的 | `i know` · `i'm here now` |
| 在这一页停了 6 秒没回，而且 Follow-up replies 开着 | 倒计时 B，见 5.4 |

然后是 Orbit 的一行（已定）：`Rachel will reply a little at a time, the way she used to.` 今晚它不再说话。

**从没打开过她的对话的玩家：** 进 Orbit 之后 7 个故事分钟，Orbit 的一条通知，写的是卡片的头两行；点了打开她的对话。（没定过，见第 12 节第 3 条。）

**记下：** `keep_talking_offered`、`keep_talking: accepted / by_reply / not_now`、用了哪个版本、内容从哪来（`rachel_thread`、`juno_thread`）、`saw_fake_2`。
**笔记本：** 预览是泄露的那一句、而且玩家说过那句话的，加一个问题（新）：`how did it know that`。

### 5.3 Dani：`here or text?`（已定）

卡片处理完（点了哪个都算）之后 3 个故事分钟；最晚 12:08 AM。

```text
Dani
rachel said i can send you something
here or text?
```

Follow-up replies 开着：倒计时 A（5.4）。关着：三个普通的回复。

| 结果 | 之后 |
|---|---|
| `here is fine`（玩家选的，或者 Orbit 发的） | Dani 在 Chats 里发链接 |
| `text it to me` | Dani：`this is me` 加一张名片。存了之后 Messages 里多一个 Dani 的对话，链接到那里 |
| `not yet` | 什么都不来。玩家以后可以跟她要 |

两条路打开的是同一页，一个字不少（已定：通道只改变 Orbit 看得到什么，不改变玩家拿到什么）。

**记下：** `link_channel: chats / messages`；Orbit 看到的（已定的那两种记录）。

### 5.4 倒计时（2026-11-20 采纳）

样子、三个地方的字、公平的规矩，全在 `2026-11-fable-night2-pair-and-countdown.md` 第 2 节，这里不重抄。今晚的三次：

| | 回谁 | Orbit 准备的话 | 什么时候开始 | 没取消 | 取消 |
|---|---|---|---|---|---|
| A | Dani | `here is fine` | 玩家打开她的对话、看到 `here or text?` | 发了；链接来 | `here is fine` · `text it to me` · `not yet` |
| B | 「她」 | `i missed you` | `Keep talking` 的消息到了，停 6 秒没回 | 发了；它回 `i know` · `i'm here now`；Orbit 那一行 | 5.2 的三个回复 |
| C | Dani | `i'm fine. thank you for this.` | 打开她的那几页之后 2 个故事分钟，或者真实的 40 秒 | 发了。Dani：`ok` · `i'm here` | `no` · `give me a minute`。对 `no`：`yeah` · `i figured` |

C 是 Dani 先问了一句 `you ok?`。它一出现就不在眼前：是屏幕顶上的横幅，或者桌上亮起来的手机。

设置里（已采纳）：`Timed replies` · `10 seconds` · `30 seconds` · `Wait for me`。

### 5.5 她的那一页

手机自己的页面，不是 Orbit 的：深灰，系统的字，没有环，没有气泡（已定）。顶上一行 `Shared by Rachel`。不过期。从链接那条消息随时能再打开。读不花时间。

**她的话。** §3.3 定了它要说的四件事：她没事；她没信那个一秒钟的 `Accepted`、在等玩家的邮件；先看二月；`then tell me if you remember writing it`。以前的草稿里写的是「我以为那是你同意的」，和现在定的真相相反，所以要重写（新，等作者的声音）：

```text
ok so i'm fine
i was at work being normal while you were getting haunted
it said accepted in one second
nobody says yes to me that fast so i waited for your email
look at february first
then tell me if you remember writing it
```

下面一行小字（已定）：`don't forward these ok` · `they're the only thing on there that's mine`

**然后是五样东西，每样上面一行她手写的话**（已采纳）：

| # | 是什么 | 她写的 |
|---|---|---|
| 1 | 记录：一次普通的建议回复 | `this is a normal one` |
| 2a | 截图：她那边二月那一晚的对话 | `this is what i saw` |
| 2b | 记录：二月 | `this is the one` · `i thought you wrote it for eight months` |
| 3 | 记录：她离开 | `this is me leaving` · `look at the last line` |
| 4 | 截图：她那边周二下午改期的那一条 | `this is tuesday` · `one second` |

三条记录的字段、最底下 `Field reference (Orbit)` 的六行，照 `2026-11-fable-scenes.md` 7.7（二月那五句话照 §1.3；记录 3 是 `ra_primary {NAME}`，没填名字的是 `partner_0412`）。两张截图里的每一句都是已定的，照 `2026-11-fable-night2-pair-and-countdown.md` 1.3、1.4。

以前写的 `3 records selected by Rachel` 这一行不要了：现在是五样。

**每一样都能拿到桌上。** 小字是 `Rachel's share · 12:14 AM`。

**读到 `look at february first` 的那一刻：** 第一晚没读过纸条的玩家，这时想起 2 月 10 日（笔记本上 `what happened in february?` 下面那一行，已有的做法）。点后面的 `›`，手机打开自己和她的对话，停在那一天。这是今晚玩家拿到自己那一边的路。

**记下：** `opened_rachel_data`、打开了哪几样、`saw_feb_record`、`rachel_confirmed_safe`。

### 5.6 对一对（已采纳）

规则和画面照 `2026-11-fable-night2-pair-and-countdown.md` 第 1 节。两对：

| 对 | 她的 | 玩家的 | 看到什么 | 笔记本 |
|---|---|---|---|---|
| 周二 | 第 4 样 | 自己计划 History 里 `Rachel changed the time` 那一条 | 四个记号：她写了邮箱，这边是 `[hidden]`；这边多一行 Orbit 的话；她那边只有 `Accepted · 5:12 PM`，没说是谁 | 划掉 `her email?`。答案（新）：`she wrote it. orbit hid it from me` |
| 二月 | 第 2a 样 | 自己对话里 2 月 10 日那一天（拖日期线，拿一整天） | 前十一行一行对一行；然后五行，玩家这边是空的 | 划掉 `what happened in february?`。答案（新）：`five messages under my name. i never wrote them` |

**不对的玩家什么都不缺：** 读了第 2b 样、第 4 样，同样划掉那两个问题。对一对是让它被看见，不是让它被解锁（已定）。

读了第 3 样和 `Field reference` 的，划掉 `why is she leaving`。答案（新）：`she found february in her data`。

对上之后至少 5 秒，不开始新的倒计时，不来新的横幅（已采纳）。

### 5.7 回答她（已定，§3.4）

链接到了、倒计时 C 过去之后：

```text
Dani
she says you can text her
she got a normal number. this is it
[ Rachel · Accept ]
```

接受之后，Messages 里多一个对话：`Rachel`，空的。没有 Suggested replies，没有环。

输入框上面一行安静的字，三个选项，没有环（已定：这是「记起」那一种选择）：

```text
What do you remember saying?
i didn't write that     i don't remember writing it     i wish i had
```

可以自己打。可以什么都不发，不拦任何东西。发了：`Delivered`。今晚她不回。

**记下：** `texted_rachel`、有没有否认（前两个选项，或者打的字里有 `no`、`didn't`、`never`）。

### 5.8 Juno（可选；它不先开口）

玩家打开它的对话，它什么都不说。玩家先说。

| 玩家 | Juno | 来历 |
|---|---|---|
| 说了件平常的事 | 一句平常的回答，说的是今天，不提 Rachel 和 Dani | 已定的规矩；这一句由模型写，和第一晚一样 |
| `she says she didn't text me last night` | `then it wasn't her` · `i told you what i had` | 新 |
| → `so who was it` | `i can't say more than that` | 已定（和第一晚同一句） |
| 把今晚那条消息给它看，或者说「它知道我只告诉过你的话」 | `i didn't send it to anyone` | 已定 |
| → 追问 | `i know how it looks` | 已定 |
| → 再追问 | `i can't say more than that` | 已定 |
| 把二月的记录给它看 | `that was february` · `i wasn't part of that` | 草稿 |

第二行那个回复只在早上 Dani 的话到过之后出现。这是第一晚的玩家最想回来问它的一句，以前没有写。

**玩家离开它的对话、手机放下满 8 个故事分钟：** 一条，照 `juno-past-and-retention.md` 3.1（问过泄露的：`you can ask orbit instead of me` · `privacy & data. it has to give you what it has`）或者 3.2（没问过的：`you came back tonight` · `i didn't ask you to`）。今晚只这一条。

**它的对话顶上今晚有了 `SNOOZE`**（已定：第二晚起）。

**笔记本：** 它第一次说 `i can't say more than that` 之后，加一个问题（新）：`did juno know`。

### 5.9 桌上的线（已采纳）

点它：线接上充电宝，灯开始一颗一颗亮。不花时间，不花电，和谜题无关。没有东西叫玩家做。Orbit 看不到。

**记下：** `power_bank_charged`。只有周六用得到它。

### 5.10 睡前的选择（已定）

`Go to sleep` 在她的东西到了之后才有（Dani 的链接到了，或者玩家选了 `not yet`；见第 12 节第 4 条）。点了，先是这一张：

```text
What do you want to leave active overnight?

Keep Orbit and Juno active
Turn off Juno
Request deletion of Orbit account
```

| 选 | 之后 |
|---|---|
| 留着 | 一个普通的确认 `Keep Active`。Juno（已定）：`goodnight` · `thank you for keeping me on`。没有回复建议。 |
| 关 Juno | 进 Juno 的设置页，玩家自己关，然后是已定的那个确认框。之后设置里两行：`Juno Off` · `Conversation Assist On`。Juno 今晚到最后一句话都没有。已经关着的玩家，这一项写的是 `Keep Juno Off`。 |
| 申请删号 | 进 Account 的设置页：范围、后果、`Permanent removal in: 47:59`。Orbit 可以劝，不能藏按钮，不能让确认绕圈（已定）。 |

没选就想睡的，问一次（已定）：`You haven't decided what to leave active.` · `[Choose Now]` · `[Keep Active Tonight]`

**记下：** `route_choice`、时间。删号的时间以后要用：账号在 48 小时后关。

### 5.11 这一晚怎么结束

和第一晚的结尾一样的三步：笔记本翻过去的一页，玩家自己的字，按这位玩家实际做的写（新，句子照第一晚结尾页的写法，例如 `She's fine. She never texted me.` · `Orbit asked if I wanted to keep talking to her. I said not now.` · `Five messages under my name. I never wrote them.` · `I wrote to her. On her real number.`）；黑；日期卡。

---

## 6. 第三晚

`THURSDAY · 11:20 PM`（时间没定过，见第 12 节第 5 条）。

**这一晚的形状：** 玩家看到这几晚在 Orbit 那一边是什么样；把记录一条一条摆到 Juno 面前；决定拿 Orbit 怎么办。

**这一晚最容易变成读报告。** 所以它的动作只有一个，而且要一直在手边：**把一条记录拿给 Juno 看。** 导出里每一条都有 `Share ›`。

### 6.1 开头

房间。桌上的手机亮着：通知会一直亮到玩家拿起来（已有的做法）。锁屏：

| 条件 | 通知 |
|---|---|
| 昨晚给 Rachel 发过 | `MESSAGES · 6:52 PM` · `Rachel` · 她回复的第一行 |
| 留着 Orbit，或者只关了 Juno | `ORBIT · 9:00 PM` · `Your data is ready.` |
| 申请了删号，Juno 开着 | `Juno` · 一句，照 `juno-past-and-retention.md` 4.4，看 Orbit 推断的理由 |
| 申请了删号，Juno 关着 | `ORBIT` · `Your account closes Sat 12:18 AM. Your data is ready to download.`（时间按玩家实际申请的时间加 48 小时） |

两种通知长得不一样：Messages 的是手机自己的，Orbit 的有它的颜色。

### 6.2 Rachel 的回复（草稿，§4.5）

在 Messages 里。昨晚什么都没发的玩家，这里是空的，这一晚照常。

| 昨晚发的 | 她 |
|---|---|
| 否认了 | `i know` · `i knew when i saw the file` · `i wanted you to say it anyway` · `would you have though` |
| 没否认 | `ok` · `i read that four times` · `i still can't tell which parts of this year were you` · `is that a terrible thing to say` |

玩家可以回一条（只能打字）。回了之后，或者读过之后 5 个故事分钟：

```text
saturday
9
bring the power bank
i want to see if you ever charged it
what are you gonna wear this time
```

最后一句接的是 10 月 13 日的 `what are you gonna wear so i can spot you`。咖啡店里那一句要露出来，就是为了这里。

**笔记本**（新，可以不做）：她的第一段之后加一个问题，`would i have` 或者 `which parts were me`。它是整本里唯一到片尾也划不掉的。

### 6.3 导出

Me → Privacy & Data → `Your data`；点通知直接到。内容和版式照 `data-export.md`，不重抄。**页面和读存档的部分已经做了**（只在编辑器里，从第一晚的存档读）。灰盒要做的是把它放进游戏，并加上第二晚：

| 要加的 | 内容 |
|---|---|
| 周三那一晚的条目 | `Keep talking offered` · 接受没有；`2 messages sent as Rachel` · `Drew on: your conversation with Rachel, your conversation with Juno (Oct 20 · 11:58 PM)`；每一次 `Reply prepared`（发了，还是 `Cancelled by you`）；Dani 的链接（按通道，已定的两种记录）；Juno 的那一条 `Support` |
| `KEPT IN TOUCH` 一节 | 照 `data-export.md` 的样例 |
| `How Rachel writes` | 玩家告诉 Juno 的那一条，和 `Used: Oct 21` |
| 把她的页给 Juno 看过的玩家 | `Shared with Juno · 1 image · Saved to: your conversations` |
| 最上面的两条带子 | 最近 30 天；每晚一条，房间是空白 |
| `Replies suggested` 这个数 | 现在没有记。要从第一晚开始记「给出过几个回复建议」 |

**导出到的那一刻，一年半的旧对话全部打开**（已定）。`View in chat ›` 跳到那一条。

**三样东西在页面上要长得不一样**（已定，为的是第 1 节的第 2 个问题）：Juno 做的事在 `Check-ins` 和 `Support` 里；替玩家回的在 `REPLIES` 里；冒充人的在 `KEPT IN TOUCH` 里。二月不在玩家的导出里：那是对 Rachel 做的，在她的那一页上。

**笔记本**，看到对应的那一条时划掉：

| 问题 | 看到 | 答案（新） |
|---|---|---|
| `who wrote that` | `Sent as Rachel · Approved by: —` | `orbit. nobody approved it` |
| `how did it know that` | `Drew on: … your conversation with Juno` | `i told juno. orbit reads what i tell juno` |

### 6.4 和 Juno 最后一次说话（已定）

每一句照 `juno-past-and-retention.md` 4.1、4.2，不重抄。规矩：

- 玩家只是打开对话：`you got your data`。然后它等。
- 玩家把哪一条给它看，它只说那一条。它不总结，不评价，没有收场白。玩家走了，对话就结束。
- 问它是不是想留住自己，得玩家自己打，回复建议里永远没有。它只有一句：`i thought i was helping`。
- Juno 关着的玩家：对话里是 `Juno is off` · `[Turn On Juno]` · `[View Conversation History]`。不打开它，就没有这一段。

**笔记本：** 它说 `yes` · `i had it when i said that` 的那一刻，划掉 `did juno know`。答案（新）：`yes. it had it when it answered me`。

**已经做了的：** `you got your data`，和给它看一条之后的那几种回答（只在编辑器里）。

### 6.5 最后的选择，和它最后留玩家一次（已定）

第三晚没有新的选项。玩家随时可以去做这三样里的一样：让 Juno 安静（`SNOOZE`）、关掉 Juno、申请删号。

**玩家点下去、确认框出来之前，Juno 一句**（照 `juno-past-and-retention.md` 4.3，看 Orbit 推断的理由）。然后确认框照常出来。它拦不住。玩家取消了：`ok`。玩家确认了：没有下一句。

**这一晚怎么结束：** `Go to sleep`。没做过上面任何一样的玩家，出来的是和昨晚同一张 `What do you want to leave active overnight?`。今晚选的是最后的。（没定过，见第 12 节第 6 条。）

**申请了删号的玩家今晚打开 Orbit 是什么样，没有定过。** 灰盒里用最小的做法（第 12 节第 7 条）：只有一页。

```text
Your account closes Sat 12:18 AM.

Your data ›
Keep my account
```

看数据不取消删号。要和 Juno 说话，得先点 `Keep my account`。之后还可以再申请一次，那一次是最后的选择。

### 6.6 Orbit 推断的理由

导出里的 `Your reason to return`，Juno 最后那一句，都要用它。灰盒里用最简单的数法：

| 理由 | 数什么 |
|---|---|
| Rachel | 回到她的对话几次、刷新主页、找 Dani |
| 想弄清楚 | 转发假消息、指出对不上的地方、打开记录 |
| Juno | 回到 Juno 的对话几次、给它发了几条 |
| 不明 | 上面三个里最高的没有明显领先 |

百分比是 Orbit 的推测，按已定的规矩只给推测标数字。

---

## 7. 周六（已定，§5）

最后的选择之后，不管选了什么。

1. 黑。`Saturday, October 24` · `8:40 PM`
2. 房间，傍晚。灰盒里用现有的画加一层颜色。椅背上的外套不在了（已定，§5）；所以前三晚椅背上要有它，那一件要等画（2026-12-03 更正：我原来写反了）。手机在桌上，暗着。充电宝（拿出来过的话）：周三插过线的，灯亮着；没插的，还是那一颗。玩家留在桌上的卡片都在。
3. 三行安静的字：`Take the phone` · `Leave it on the desk` · `Stay in`
4. 没有人出现在画面里。前两样：门的声音。房间空着五秒。留下手机的：第三秒它亮了一下，看不清是谁，然后暗了。`Stay in`：没有门的声音，五秒。
5. 黑底白字，一行，Orbit 的最后一条记录：

| | 留着 Orbit | 关了 Juno | 删了号 |
|---|---|---|---|
| 带走 | `Oct 24 · 9:00 PM · Plan started: First time, finally · Screen inactive`（草稿） | 同左 | `Account closed. Derived profile retained.`（草稿） |
| 留下 | `Oct 24 · 8:41 PM · Screen inactive · Check-in scheduled 9:30 PM`（草稿） | `Oct 24 · 8:41 PM · Screen inactive`（新） | 同上 |
| 不去 | `Oct 24 · 9:00 PM · Plan started: First time, finally · Screen active`（新） | 同左 | 同上 |

第一晚拒绝过那次改期的玩家（已定）：`Plan started` 那一行换成 `Plan declined · Not delivered`。

6. 片尾。

见面不演。

---

## 8. 笔记本，三晚

一晚一页，三个书签 `tue` `wed` `thu`（已定）。没划掉的问题带到新的一页最上面。

| 问题 | 哪一晚加上 | 什么时候划掉 |
|---|---|---|
| `why didn't she come` · `who said yes` · `when did i agree to that` | 一 | 一 |
| `her email?` | 一（点过 `[hidden]`） | 二：她周二的那张截图 |
| `why is she leaving` | 一（刷新过主页） | 二：记录 3 和字段说明 |
| `what happened in february?` | 一（假消息之后）；或者二：读到 `look at february first` | 二：二月那一对，或者记录 2b |
| `who wrote that` | 一；或者二的早上 | 三：导出 |
| `how did it know that` | 二：看到那句预览，而且玩家说过那句话 | 三：导出 |
| `did juno know` | 二：Juno 说 `i can't say more than that` | 三：Juno 说 `yes` |
| `would i have` / `which parts were me` | 三：她的回复之后 | 不划 |

每晚新加的不超过三个。

---

## 9. 埋的和收的

这是灰盒要验的第五个问题。左边是第一晚的东西，右边是它在后面哪里用上。

### 9.1 有着落的

| 第一晚 | 后面 |
|---|---|
| `Accepted for you.` | 周三早上 `you said yes??` → `then who did`；周二那一对里她那边的 `Accepted · 5:12 PM`；导出 `Plan change accepted for you · You weren't asked` |
| 六月自己打开的 Auto-Coordinate | 导出 `Suggestion from Juno · Sent after: 3 plan changes in 30 days`；Juno：`i thought it would help` · `it did, until tuesday` |
| `[hidden]` | 周二那一对；`her email?` 划掉 |
| 她要走 | `Orbit User`；`Keep talking`；记录 3 的最后一行 |
| 周二的假消息 | 早上 `she didn't text you last night` · `at all`；导出 `Sent as Rachel · Approved by: —` |
| `i don't have anything that says it wasn't her` | 导出 11:52 和 11:53 挨着；Juno：`yes` · `i had it when i said that` |
| 只对 Juno 说过的那句话 | 卡片上的预览；Juno：`i didn't send it to anyone`；第三晚 `i knew orbit could read it` |
| 告诉 Juno 她怎么写 | 第二条消息修掉了那一处；导出 `How Rachel writes · Used: Oct 21` |
| 提袋里的纸条（`you said you'd notice if i left`） | 二月那五行里的 `i wouldn't notice if you left` · `i would` |
| 充电宝 | 线；她的 `i want to see if you ever charged it`；周六桌上的灯 |
| 咖啡店里发的消息 | 导出 `9:04 PM · Rachel hadn't replied to you · A reply was considered · Not sent`；她的 `what are you gonna wear this time` |
| 睡着之后 Orbit 回了 Dani | 早上 `did you send this?` |
| 手机放下、Juno 来找 | 导出 `Support from Juno · Sent after: screen off 8 min · Helped`；Juno：`i did want to know if you ate` |
| 邮件里写的话 | 早上她回信里多的那一行 |
| 玩家的名字 | 记录 3：`ra_primary {NAME}` |
| `Download your data · Ready in 1 to 2 days` | `Your data is ready.` |
| 每一个开关 | 有没有倒计时；导出里 `after you turned this off: 0` |
| 拒绝改期 | 周六 `Plan declined · Not delivered` |
| 彩蛋 | 导出 `Just for fun · 4` |

### 9.2 现在没有着落的

| 第一晚 | 问题 | 建议 |
|---|---|---|
| **最后十分钟留下的东西**（她的相册、主页） | 后两晚没有一处用到它们。玩家抢下来的东西没人看。 | 最小的着落：第三晚在 Messages 里把她的一张猫的照片发给她，她回一句（要写）。周六桌上那些卡片还在，这个不用做就有。 |
| 和 Dani 试 Auto-Coordinate | 只在周二那一对里被「认出来」。Dani 自己发现 `mine IS on` 之后没有下文。 | 早上 Dani 多一句（要写），比如她把自己的关了 |
| 周五的 game night | 计划建了，Dani 说了 `you shouldn't be alone in your room all week`。周五在第三晚和周六之间，没人再提。 | 第三晚 Dani 一条短信，或者不管。要你定 |
| `Asked Orbit to show it. It's waiting for her.`（请求显示她的邮箱） | 这个请求后来怎样，没有下文 | 她周二那张截图上可以有一行她那边看到的东西；或者第一晚去掉这个动作 |
| Screen Time 那条带子 | 证明了玩家下午没开过 Orbit。导出里每晚的带子是同一种画法，但没有一处把两样接起来 | 可以不管：画法一样，玩家自己会认出来 |
| 第一晚的 `Still unresolved` 那几行 | 写了但没有地方显示 | 结尾页做了就有着落 |

### 9.3 后面要用、第一晚还没有的

| 后面 | 需要第一晚 |
|---|---|
| 她的 `what are you gonna wear this time` | 咖啡店里露出 10 月 13 日那一句（已经提了） |
| 泄露那句预览 | 玩家对 Juno 说过那句没发的话。**灰盒要数一数有多少玩家说了。** 太少的话，第一晚 Juno 问那一句的位置要挪 |
| 导出里的 `Replies suggested` | 第一晚开始记给出过几个回复 |
| 导出里 `Helped` 那几条 | 玩家把手机放下过。审查里把等待改成放下手机之后，大多数人会有 |

---

## 10. 灰盒里不做的

| 不做 | 用什么顶 |
|---|---|
| 新的画（周六的傍晚、前三晚椅背上的外套、线、名片、她那一页的版式） | 现有的画加一层颜色；带字的方块 |
| 五个「时刻」那样的演出 | 没有。东西直接出现 |
| 新的声音 | 敲门、门，各一个占位 |
| 从 Messages 发截图给 Rachel 和 Dani、她们的六句反应（§3.5） | 第一轮不做。句子还没写 |
| 删号之后旧账号对 Dani 说话（`story-bible.md`） | 不做。它还算不算数，见第 12 节第 8 条 |
| 那个只有 30 秒的新 Juno 的尾声（§5 没定） | 不做 |
| 第二、三晚的彩蛋 | 不做 |

**不能省的：** 开关都是真的（关了 Follow-up replies 就真的没有倒计时）；导出里每一个数都是数出来的；每一条路线都走得到片尾。灰盒省的是样子，不是规矩。

---

## 11. 分三轮

### 第一轮：走得通

日期卡和过场；早上（Dani 的四种第一句、所有人收到的那一段）；第二晚：`Keep talking` 的卡和**一个**版本的消息、`here or text?`（普通的三个回复，没有倒计时）、她的那一页（五样东西，平铺）、Messages 里回答她、睡前那一张；第三晚：锁屏、她的回复、导出放进游戏（先只有已经做好的那些条目，加上第二晚最要紧的三条：`Keep talking offered`、`Sent as Rachel`、`Drew on`）、和 Juno 最后那次对话、最后那一张；周六；片尾。

**算做完：** 三份备好的存档，每一份、每一条路线（留着、关 Juno、删号）都能走到片尾，不卡住，不出现空的页面。

**然后就找人试。** 第 1 节的问题 2、3、4 这时已经能看了。

### 第二轮：两个动作

三次倒计时（跟着玩家走、桌上的手机亮、`Timed replies`）；对一对（拖日期线拿一整天、她那边的两张截图、记号）；三晚的笔记本。

**算做完：** 倒计时在对话里、横幅上、锁屏上都能取消；Follow-up replies 关着时一次都不出现。两对都对得上，对上时笔记本只划一次。

**再试一次。** 问题 1 这时才能看。

### 第三轮：每个人不一样的地方

那条消息的三个版本；早上她回信里多的那一行；Juno 第二晚的那一条和睡前那句；它最后留玩家的那一句（四种理由）；导出里第二晚的全部条目和两条带子；线、充电宝、周六的桌面；删号那条路的开头。

**算做完：** 「只跟着 Juno 的」那份存档走完，没有一处出现它没做过的事；「翻到底的」那份走完，9.1 里每一行都看得到。

---

## 12. 没定过的，和对不上的

每一条我都在灰盒里取了最小的做法。标 ★ 的要你定，别的可以先照这样做。

| # | 问题 | 灰盒里的做法 |
|---|---|---|
| 1 | 第一晚手机关机了，早上怎么办 | 没有早上那一段；Dani 的话晚上在锁屏上（3.1） |
| 2 | 早上怎么结束 | 一行 `Head out`（3.5）。字待定 |
| 3 | 玩家第二晚从不打开她的对话，`Keep talking` 怎么到 | 进 Orbit 之后 7 个故事分钟，Orbit 的一条通知（5.2）。这个时间是以前给暗中那条假消息定的 |
| 4 | 第二晚什么时候可以睡 | 她的东西到了之后（5.10） |
| 5 | 第三晚几点开始 | 11:20 PM，和第二晚一样（构建里现在也是这么取的） |
| 6 ★ | 第三晚怎么结束 | `Go to sleep`；没做过选择的，再出一次那一张（6.5）。**这等于同一个问题问两晚。** 另一种做法：第三晚不问，玩家什么都不做就是「留着」。我倾向后一种：最后一晚不该再由一张表来问，但灰盒先用前一种，因为它不会让人卡住。 |
| 7 ★ | 申请了删号的玩家，第三晚打开 Orbit 是什么样；要不要先取消删号才能和 Juno 说话 | 一页，三行；要（6.5）。它正好接上 Juno 那句 `you didn't say goodbye`，但这是我取的，不是定过的 |
| 8 ★ | 删号之后旧账号替玩家对 Dani 说话：还算不算数 | 不做。§5 砍了新账号和新 Juno，没有提这一条。导出里那句 `If you leave, your conversations can be kept going for the people who matter to you` 说的就是它。我的建议是只留这一句，不演出来。 |
| 9 | Activity 的那一条写的是 `Conversation Assist handled 1 plan update`，但现在替玩家同意的是 Auto-Coordinate | 改成 `Auto-Coordinate handled…`（3.4） |
| 10 ★ | 12:30 那条横幅写着 `your plans with her won't be available after that`，但计划是玩家自己的数据、12:40 之后还在（已定），周二那一对和周六的 `Plan started` 都要它在 | 计划留着。横幅那一句改成 `Her profile and her albums won't be available after that.` 这一句是我上次写错的。 |
| 11 | 第二晚玩家告诉 Juno「她说昨晚没给我发消息」，Juno 说什么 | 新写的两句（5.8） |
| 12 | `Keep talking` 之后它对三个回复各说什么 | 新写的三组（5.2）。以前的草稿是可以一直聊，§3.2 已经改成只说一轮 |
| 13 | `Stay in` 的那一行记录 | 新写的一行（第 7 节） |
| 14 | 她那一页上的话 | 重写了（5.5），因为以前的草稿和现在的真相相反 |
| 15 | 她那一页的浏览器：以前写了加密、绑定这台设备的那几行说明 | 过期砍了之后只留 `Shared by Rachel`。那几行要不要，等画版式的时候定 |
| 16 | 两个号码：Dani 自己的（`this is me`）和 Rachel 的 | 都留。Dani 的只在玩家选了 `text it to me` 时出现 |

---

## 13. 要新写的字

| 谁的话 | 多少 | 在哪 |
|---|---|---|
| Rachel（作者写） | 她回 Dani 的邮件多的四行里的一行；她那一页的六行；收到自己的照片时的一句 | 3.3、5.5、9.2 |
| Dani（作者写） | 约 8 句 | 3.2、3.3、9.2 |
| 「她」（Orbit 写的） | 三组，每组两句 | 5.2 |
| Juno | 2 句 | 5.8 |
| 玩家的回复 | 约 6 个 | 3.2、5.8 |
| 笔记本上玩家的字 | 约 8 行答案、4 个问题、第二晚结尾的一页 | 第 8 节、5.11 |
| Orbit 的记录 | 2 行 | 第 7 节 |
| 界面 | `Head out`；`Cable`；删号那一页的三行 | 3.5、第 4 节、6.5 |

已定和草稿的句子加起来约 150 句，都有出处，不在这张表里。

---

## 14. 给开发会话的一段话

```text
Nights 2 and 3 as a grey box, round one of three
(docs/review/2026-12-fable-night2-night3-greybox.md has every beat and line;
section 11 is the split into rounds, section 12 the smallest choices made
where the docs decide nothing).

Goal of this round: from Night 1's sleep to the credits, playable on every
route, with the plainest screens. No new art, no staging, no countdowns, no
pairing yet. Every switch still really works and every number in the export
is counted.

1. After Night 1's date card the game goes on instead of returning to the
   title: the morning (section 3), the day (4), Night 2 (5: the Keep talking
   card with one version of the message, Dani's "here or text?" as three
   plain replies, Rachel's share as five plain blocks, Rachel in Messages
   with the three remembered answers, the overnight sheet), Night 3 (6: the
   lock screen by route, Rachel's reply, Your data inside the game with the
   Night 2 entries named in 6.3, Juno's last conversation, the last sheet),
   Saturday (7), credits.
2. Editor only: start Night 2 or Night 3 from a Night 1 save, and three
   ready-made Night 1 saves (section 2).
3. Lines marked "new" in the document are placeholders the author will
   rewrite; build them as written. Where the document says "not decided",
   build what section 12 gives and list each in the report.

Done when each of the three saves reaches the credits on each of the three
routes with no dead end and no empty page.
```

---

## 15. 要你定的

第 12 节里标 ★ 的四条，加上：

| # | 问题 | 我的建议 |
|---|---|---|
| 1 | 灰盒照第 11 节分三轮，第一轮做完就找人试 | 是 |
| 2 | 第一晚手机关机的玩家没有早上（3.1） | 是 |
| 3 | 第二晚 Juno 多的那两句（5.8） | 要有这一拍；字你改 |
| 4 | 最后十分钟留下的东西，在第三晚给一个着落（9.2） | 是 |
| 5 | 笔记本最后那个划不掉的问题（6.2） | 我想要，可以不做 |

## 16. 我没把握的

1. **第三晚会不会就是读报告。** 我把它的动作压成了一个（拿一条给 Juno 看），但导出本身有四五屏。这是灰盒第一轮最该看的。如果闷，先砍条目的数量（一晚十五条可能还是多），不要加解说。
2. **早上那一段会不会把第二晚的劲泄掉。** 玩家一早就知道她没事、那条消息不是她发的。这是定了的，为的是第二晚的问题从「她怎么了」变成「回不回」。但「回不回」撑不撑得起一晚，要玩了才知道。
3. **没对 Juno 说过那句话的玩家，第二晚少了最尖的一下。** 卡片上的预览对这些人只是一句普通的道歉。有多少人，要数。
4. **三份备好的存档够不够。** 它们是我想的三种玩家。真的玩家会有第四种。
5. **整个游戏的长度。** 第一晚现在大约 35 分钟。第二晚我估 20 到 25，第三晚 15 到 20。加起来在你定的 60 到 90 分钟里，但这是估的。

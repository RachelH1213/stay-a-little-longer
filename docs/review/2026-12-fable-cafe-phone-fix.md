# 咖啡店的手机「更怪了」：怪在哪，怎么改

作者 12 月 1 日的截图：咖啡店里拿起手机，上半屏是空的，中间悬着一句 `Showing recent messages.`，下面是周日的三句和两个回复。

对比图：`docs/review/img/2026-12-01-cafe-phone-options.png`（左：现在；中：A；右：B。标签用的等宽字是替代的，游戏里是 VT323）。

游戏里的字是英文，说明是中文。新的字是草稿。

---

## 1. 怪在哪

这是我的错。上一份里我画的示意就是「上面留空，下面两句」，做出来正是这个样子。

| # | 怪的地方 | 为什么 |
|---|---|---|
| 1 | **上半屏是空的** | 聊天界面空着一大块，看起来像没加载出来，或者像一个刚加的陌生人。而这是一个说了一年半话的人。 |
| 2 | **一句系统的话悬在屏幕中间** | `Showing recent messages.` 前后都没有东西。它本来是用来解释的，现在成了屏幕上最显眼的一行，等于在提醒玩家：这里藏了东西。 |
| 3 | **「周日」出现了三次** | 分隔线 `SUNDAY`，加上两个时间里的 `Sun`。三句话配了三层说明，说明比内容还多。 |
| 4 | **`here` 和 `you ok?` 同时出现** | 还没说「我到了」，就可以问「你还好吗」。 |
| 5 | **今晚在哪** | 屏幕上最新的东西是周日的。玩家要发的话没有一个位置。 |

根本的原因是：我想让屏幕上的字少，办法是把东西拿掉。但聊天界面拿掉东西之后剩下的是空，空比字更怪。**要少的是要读的字，不是屏幕上的东西。**

---

## 2. 改法 A（建议，12 月 3 日之前能做）

**对话的最上面是她：头像、名字、一行字。然后是最后那一次，然后是今晚。**

```text
┌──────────────────────────────────┐
│            Rachel                │
│                                  │
│           [ 头像 80 ]            │
│            Rachel                │
│ On Orbit together since March 2025│
│                                  │
│ ──────────── SUN ─────────────── │
│ still on for tuesday right       │
│                             yeah │
│                    see you there │
│              11:05 PM · Delivered│
│ ─────────── TODAY ────────────── │
│                                  │
│                                  │
│ ◌ Suggested replies              │
│ [ here ]                         │
└──────────────────────────────────┘
```

- **这是真的软件的做法。** 一段对话不长的时候，最上面是对方的头像和名字，下面才是消息。屏幕是满的，但要读的字没有多。
- **那一行 `On Orbit together since March 2025`** 替掉了悬着的那句。它不是在解释为什么东西少，它说的是一件玩家需要知道的事：这是一个认识了一年半的人。
- **`TODAY` 下面空着一段。** 这一段空是有意思的：今晚还什么都没说。玩家点了 `here`，它落在这里。
- **分隔线写了 `SUN`，时间就不再带 `Sun`。** 「不是今天的时间要带上日子」那条规矩（12 月 1 日定的）是为了分隔线滚出屏幕时不被读错；分隔线就在眼前时不需要。
- **回复一次一个。** `here` 发了之后才有 `you ok?`。
- 头像那一块在咖啡店里不能点（没有主页可去）。在房间里，点它就是现在的 `INFO`。

**`Showing recent messages.` 放哪：** 咖啡店里不放。房间里放在那一行 `On Orbit together since March 2025` 的下面，同样的小字，可以点（到 Privacy & Data）。它跟在头像那一块后面，是那一块的一部分，不再悬着。

**每个对话都这样。** Juno 的对话最上面是 Juno 的头像、`Juno`、一行（草稿）`Your Orbit companion since March 2025`。这一行顺便说清了它不是一个朋友。

要做的东西很小：头像那一块已经有画法（主页上的那个，80 的头像）。

---

## 3. 改法 B（可以以后再看）

**之前的话还在屏幕上，但只有气泡的形状，没有字，越往上越淡。**

见对比图的右边。

- 好处：屏幕是满的，看得出这两个人说过很多话，而且一个字都不用读。它和解锁正好接上：想起一天，那一天的空气泡就填上字。第三晚全部填上的那一下会很好看。
- 坏处：没有字的气泡在别的软件里是「正在加载」的意思。玩家可能会等它加载，或者以为卡住了。

我的建议是先做 A。B 等解锁那一套在四月做的时候再试，试的时候专门看有没有人以为是没加载出来。

---

## 4. 给开发会话的一段话

```text
The café's phone and every thread's top, before Dec 3:

1. A thread begins with the other person: their picture at 80, their name
   (Heading), one Secondary line under it (Rachel: "On Orbit together since
   March 2025"; Juno: "Your Orbit companion since March 2025"; Dani: the
   author's). In the room, "Showing recent messages." sits under that line,
   same style, and still opens Privacy & Data; in the café it is not shown.
   The block is at the top of the thread, not pushed to the bottom; with few
   messages there is no empty half screen.
2. The last exchange keeps its day line (SUN); with the day line in view, its
   times drop the day ("11:05 PM · Delivered").
3. A TODAY line follows even when nothing has been sent tonight, with room
   for one bubble under it.
4. In the café, Suggested replies offer one at a time: "here" first; "you ok?"
   only after "here" was sent.
```

第 1 条里那两行小字是草稿，等作者定。

# 笔记本上「想起来」的那一块：怪在哪，怎么改

作者 12 月 1 日的截图：笔记本页面的右下角，一张打开的小纸片（`SUN`，三句话，一个箭头），下面是几个日期标签（`SUN`、`JUN 6`、`OCT 13`）和几段空着的胶带。作者的话：完全看不懂。

对比图：`docs/review/img/2026-12-01-notebook-remembered-options.png`（左：现在的样子，示意；中、右：改法）。

游戏里的字是英文，说明是中文。新的字是草稿。

---

## 1. 怪在哪

这也是我设计里的问题。「页面最下面单独一排」「空着的胶带」是我提的；日期标签和折叠是做的时候顺着它长出来的。

| # | 怪的地方 | 为什么 |
|---|---|---|
| 1 | **标签只有日期** | `JUN 6`、`OCT 13` 对玩家没有任何意思。玩家不知道那是谁和谁说的、说了什么、为什么出现。 |
| 2 | **它和上面的问题没有关系** | 玩家在上面划掉了一个问题，页面最下面多了一个日期。两件事隔着半页纸，看不出是一件事。 |
| 3 | **空着的胶带** | 我的本意是「还有几段没想起来」。画出来像没画完，或者像出了错。而且它们夹在标签中间，顺序也读不出来。 |
| 4 | **一张开着，别的折成标签** | 玩家要弄懂三种东西：开着的纸片、折着的标签、空的胶带。这是一套要学的界面，而它本来只是一句想起来的话。 |
| 5 | **纸片里是聊天的排法，没有名字** | 左边一句右边两句，谁说的要靠猜。 |
| 6 | **箭头** | 看不出它是「去手机里看那一天」。 |
| 7 | **`SUN` 也算一段** | 周日那几句就在手机上，不是想起来的。 |

根本的原因：我把「想起来的东西」做成了一个单独的收藏栏。玩家看到的是一栏不认识的标签，而不是「我刚才想起了一句话」。

---

## 2. 改法

**没有单独的一排。想起来的那一句，是笔写在页面上的一行字，就写在它解开的那个问题下面。**

```text
Tuesday night

w̶h̶y̶ ̶d̶i̶d̶n̶'̶t̶ ̶s̶h̶e̶ ̶c̶o̶m̶e̶
   She moved it herself, at 5:12. It says I accepted.        11:40
   In June I told Rachel: "i said yes to everything"            ›

who said yes
```

| | 规则 |
|---|---|
| 在哪 | 紧跟在那一刻笔写下或划掉的那一行下面，缩进和答案行一样 |
| 写法 | 一句完整的话：**什么时候 · 谁对谁 · 引号里是原话**。引号里一个字不改（小写、没有句号，照原样）；引号外是主角自己的话，和页面上别的行同一种写法。 |
| 长度 | 一行，最多两行。只引最要紧的一两句。 |
| 点它 | 整行可以点，鼠标移上去时开头的日子下面有一道线。点了，手机打开那个对话，停在那一天，整段展开。行尾一个小小的 `›`。 |
| 刚写上的那一行 | 底色稍亮一下，然后和别的行一样 |
| 没有的东西 | 日期标签；折叠；空胶带；纸片；箭头图标；`SUN` |

六段的写法（草稿，引号里是已定的原话）：

| # | 写在哪一行下面 | 那一行 |
|---|---|---|
| 1 | `why didn't she come` 的答案 | `In June I told Rachel: "i said yes to everything"` |
| 2 | `who said yes` 的答案 | `Jun 5, Juno: "want me to open it?" Me: "sure"` |
| 3 | `when did i agree to that` 的答案 | `Oct 13, her: "no backing out" Me: "not backing out"` |
| 4 | `Her note is still in the bag.` | `Feb 10. All I said was: "take some time if you need to. no pressure"` |
| 5 | `why is she leaving` | `Feb 11, her: "think i'm gonna stick around"` |
| 6 | Juno 确认指对的那一行 | `Sep 13, her: "she knocked a plant off the shelf while looking at me. i respect it"` |

**玩家读到的是一句人话，不是一个要破译的标签。** 而且它和刚划掉的那个问题挨着：划掉、答案、想起来的一句，三行连在一起。

### 「还有多少」怎么办

空胶带去掉之后，这个信号由页面上本来就有的东西给：**还没划掉的问题。** 它们就是奥伯拉丁那本书里空着的页。不需要另一套记号。

### 之前说的三样反馈

不变，而且更清楚了：笔划掉问题（一声笔），写下答案，再写下想起来的那一句（一声纸改成第二声笔）。三行一行接一行写出来，都在同一个地方。

### 它还能不能拿到桌上、给人看

那一行字本身不是卡片。要拿，点它打开那一天，从手机里把那一天拿出来（已有的做法）。这样少一种东西要学。

---

## 3. 给开发会话的一段话

```text
The notebook's remembered pieces, before Dec 3:

Remove the strip at the foot of the page: the open slip, the dated tabs, the
empty tapes and the arrow. Sunday is not a remembered piece.

A remembered piece is one handwritten line, written by the pen directly under
the line that brought it (the answer under a struck question, or the line just
written), at the answer's indent. Its words are a sentence: when, who to whom,
then the original words in quotation marks, unchanged (the author gives each
line; drafts in docs/review/2026-12-fable-notebook-remembered-fix.md). One
line, two at most.

The whole line is clickable (hand cursor; the date underlined on hover; a small
› at the end) and opens the phone on that thread at that day, as the arrow did.
The newest one has a lighter ground for a moment.

The order of feedback at a struck question: the strike, the answer, then this
line, written one after another.
```

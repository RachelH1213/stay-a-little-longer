# 刷新她主页的那一下：完整设计

第一级的五个时刻里的第一个，也是另外四个的样板。作者要的是：有动画，有声音，像网页版那样，保证玩家看到，并且知道这是要紧的事。

我对照了 `night1-layers.md` 第 8 层（刷新前后屏幕上的每一个字，已定）和构建里现在的做法（Unity `develop` 的 `02af34a`，`RenderProfile()`、`RefreshProfile()`、`GameSounds.cs`）。

游戏里的字是英文，说明是中文。**屏幕上的字全部是已定的，这一份只加了一句新的**（`Leaving Orbit · 12:40 AM`，已在定稿清单里）。

---

## 0. 现在是什么样，差在哪

| | 现在 | 差在哪 |
|---|---|---|
| 玩家下拉之后 | 整页立刻换成刷新后的内容；新的几块隔半秒一块地显出来 | 旧的东西是一下子没的。玩家看到的是「新内容加载出来了」，不是「她的东西被抹掉了」。 |
| `Rachel is leaving Orbit` | 普通的正文字，和别的行一样大、一样亮，排在几块中间陆续出现 | 这一页上最要紧的一行，是和 `Unavailable` 一起、用同样的方式出来的 |
| 声音 | 没有 | |
| 之后 | 离开这一页，这件事就只在玩家脑子里了 | 期限不留在界面上 |

---

## 1. 整段，一步一步

从玩家下拉（或者点那两行小字）开始，到可以继续操作，一共 3.2 秒。

| 步 | 从第几秒 | 屏幕上 | 声音 |
|---|---|---|---|
| 0 | 0 | 页面回到顶。这一页上的东西暂时点不了。`Last synced Sunday, 10:48 PM` 和 `Pull down to refresh` 两行消失。 | — |
| 1 | 0.3 | `ABOUT` 下面她写的两行，变成 `Unavailable` | 一声轻的 |
| 2 | 0.65 | `ALBUMS` 下面那一行相册，变成 `Unavailable` | 同上，音低一点 |
| 3 | 1.0 | `FRIENDS IN COMMON` 下面的 `Dani`，变成 `Unavailable` | 同上，再低一点 |
| 4 | 1.35 | `Introduced by Juno · March 2025` 那一行消失 | 同上，最低 |
| 5 | 1.7 | 停。什么都不动。 | 安静 |
| 6 | 2.3 | 名字下面出现 **`Rachel is leaving Orbit`** | Orbit 的声音，低而长的那一种 |
| 7 | 2.7 | 它下面：`You can still reach her until Wed 12:40 AM` | — |
| 8 | 3.2 | `[ Send a message ]` 和 `Last active · 5:12 PM` 一起出现。可以点了。状态栏的钟和电量亮一下（已有的做法：这一步花了 1 分钟、0.5%）。 | — |
| 9 | 4.2 | 笔记本上多一个问题：`why is she leaving` | 一声很轻的笔（已定：晚一秒） |

### 每一步的细节

**「变成 `Unavailable`」是怎么变的。** 那一块原来的字先没了，空 0.1 秒，然后 `Unavailable` 出现在同一个位置。不淡入淡出，是切换。像素画面里，硬切比渐变更像「被拿走了」。小标题（`ABOUT`、`ALBUMS`、`FRIENDS IN COMMON`）不动。

**从上往下抹，四声一声比一声低。** 玩家的眼睛跟着往下走，耳朵听到的是往下掉。

**`SHARED PLANS` 那一块从头到尾不动。** 别的都没了，只有你们俩的那个计划还在。它是玩家自己的数据（已定）。没有任何东西指出这一点。

**她的头像和名字不动。** 它们要到 12:40 才变。

**第 5 步的 0.6 秒。** 抹完了，页面上一半是 `Unavailable`，没有声音，没有东西在动。这个停顿是整段里最重要的一拍：玩家这时在想「怎么回事」，然后答案才出现。

**第 6 步那一行。**

| | |
|---|---|
| 位置 | 名字下面，原来那两行小字的位置 |
| 字 | Strong（七种字里最重的正文字），这一页上最亮的颜色 |
| 出现 | 0.3 秒，从没有到有。这是整段里唯一一处渐变。 |
| 不要的 | 红色、倒计时、Orbit 的圆环、任何图标。已定的是（`revision-2026-11.md` §2.5）Orbit 把这件事说得很平常。它越平常，越不对劲。 |

**`Last active · 5:12 PM` 是最后、最安静地出来的。** 它是一条线索（5:12 正是计划被改的那一分钟），所以不给它任何强调，和按钮一起出现。这是「舞台给事件，不给线索」。玩家自己的 Activity status 关着时，这一行不显示（已有的规矩）。

### 最后停住的画面

```text
‹ RACHEL                          SHARE

            [头像]
            Rachel

      Rachel is leaving Orbit            ← 这一页的焦点
 You can still reach her until Wed 12:40 AM
        [ Send a message ]
        Last active · 5:12 PM

ABOUT
Unavailable

ALBUMS
Unavailable

FRIENDS IN COMMON
Unavailable

SHARED PLANS
First time, finally                    ›
```

（`Last active` 现在的构建里在那一块的上面；我把它挪到了下面，让焦点那一行紧跟着名字。）

---

## 2. 规矩

| | |
|---|---|
| 只放一次 | 之后再打开这一页，直接是最后的画面 |
| 可以跳过 | 从第 1 秒起，点任何地方直接到第 8 步的画面。第一级最多占住玩家一秒（已定）。跳过时第 6 步的那一声照常响。 |
| 这段时间里别的东西 | 笔记本不变；桌上的卡片不变；不来新的横幅。假消息如果正好到了时间，等这一段结束再过一秒才来。 |
| 这段时间里不能拿 | 这一页上的东西在第 8 步之前不能拖出来。**之前拿出来的那张主页卡片不变**，上面还是 `Last synced Sunday` 和她写的那两行（已定：卡片是定格的）。 |
| 存档 | 玩家一下拉，就记下「刷新过了」。中途退出再回来，是最后的画面。 |
| Reduce motion | 没有一块一块，没有停顿：下拉之后直接是最后的画面，响第 6 步的那一声。 |
| 字号大的时候 | Large 和 Extra Large 下这一页可能比一屏长。第 0 步把页面滚回顶，保证第 6、7 步的两行在屏幕上。下面看不到的块照样按时抹掉。 |

---

## 3. 从通知进来的玩家

已定：11:50 之后还没刷新过主页的玩家，会收到一条 Orbit 的通知，`Rachel is leaving Orbit.` · `You can still reach her until 12:40 AM.`。点了到她的主页。

现在点了之后到的是已经刷新完的页面。那样这个玩家就没看到她的东西被抹掉。

改成：**点通知到的是刷新前的页面，然后这一段自己开始放**，从第 0 步起。

- 这个玩家已经从通知上读到了那两句，所以第 5 步的停顿缩到 0.3 秒。别的不变。
- 那条通知本身照别的 Orbit 通知出现（已定：留在顶上，不自己消失）。它是这个时刻的另一个入口，不另外加戏。

---

## 4. 之后：期限一直看得见

刷新过之后，直到 12:40：

**她的对话顶上**（头像、名字下面那一行小字）：

```text
            [头像]
            Rachel
     Leaving Orbit · 12:40 AM
```

原来是 `Juno introduced you · March 2025`。

**Chats 列表里她那一行**，在最后一条消息的预览下面多一行小字：

```text
[头像]  Rachel                         9:41 PM
        message me when you can
        Leaving Orbit · 12:40 AM
```

- 多出来的这一行让她那一行比别人的高。整个列表里只有她的不一样，这正是要的。
- 两处都是 Secondary 的小字，不加粗，不变色。它是 Orbit 平平常常写在那里的一句话。
- 12:40 之后：对话顶上是剪影和 `Orbit User`，那一行没有了；Chats 里那一行按已定的变。

**她的主页上**不需要另加，那两行本来就在。

---

## 5. 声音

要新做两个，都先用代码合成的占位：

| 名字 | 是什么 | 用在 |
|---|---|---|
| `erase` | 很短、很轻的一下。能调音高，四次一次比一次低。 | 第 1 到 4 步 |
| `orbit-low` | Orbit 那个声音的低八度，拖长到一秒左右，慢慢收掉 | 第 6 步 |

- 这两个声音以后还会用：12:40 她的东西真的没了的时候，用的是同一个 `erase`；那时没有 `orbit-low`（已定：12:40 没有声音，但一块块抹掉的那几下可以有）。这一点等做 12:40 的时候再定。
- 房间里的雨声在这一段里不变。

---

## 6. 它和另外四个时刻的关系

这一段定下来的做法，另外四个照着用：

| 做法 | 在这里是 | 另外四个里是 |
|---|---|---|
| 先拿走，停一拍，再给 | 抹掉，0.6 秒，那一行 | 12:40 同样；假消息到的时候是别的都停住、一拍、横幅 |
| 一处渐变，别的都是硬切 | 只有那一行是渐变 | 每个时刻只有最要紧的那一样东西渐变 |
| 一个专门的声音 | `orbit-low` | Orbit 的三个时刻共用它；假消息用「人」的声音；玩家第一次赢用笔 |
| 一秒之后可以跳过 | 是 | 都是 |
| 线索不强调 | `Last active · 5:12 PM` 最后、安静地出来 | 都是 |
| 这一刻之后界面上留一样东西 | `Leaving Orbit · 12:40 AM` | 12:30 之后是横幅留着；12:40 之后是 `Orbit User` |

---

## 7. 给开发会话的一段话

```text
The moment her profile is refreshed (docs/review/2026-12-fable-profile-refresh.md
has the table of steps and times):

1. On the refresh (pull, or a tap on the two small lines): scroll the page to
   the top and lock it. Then, top to bottom, 0.35 s apart: ABOUT's two lines,
   the album row and FRIENDS IN COMMON's name each cut to blank for 0.1 s and
   then to "Unavailable"; then the "Introduced by Juno" line goes. Each of the
   four with the new sound `erase`, each a step lower in pitch. SHARED PLANS,
   her picture and her name never change.
2. 0.6 s with nothing moving and no sound.
3. "Rachel is leaving Orbit" fades in over 0.3 s under her name, in Strong and
   the page's brightest text colour (no ring, no alert colour, no countdown),
   with the new sound `orbit-low`. 0.4 s later the line under it. 0.5 s later
   the Send a message button and "Last active · 5:12 PM" (below the button),
   with no emphasis; the page unlocks and the cost shows in the status bar as
   now. The notebook's new question comes 1 s after that.
4. Once only. From 1 s in, a click anywhere jumps to the final screen (the
   sound of step 3 still plays). Nothing on the page can be taken out until it
   unlocks. No banner arrives during it; MSG_1048 waits until 1 s after.
   Reduce motion: the final screen at once, with `orbit-low`.
5. Orbit's 11:52 notification opens the profile as it was before and plays the
   same sequence, with step 2 at 0.3 s.
6. After the refresh and until 12:40: the line under her name at the top of
   her thread reads "Leaving Orbit · 12:40 AM" (instead of "Juno introduced
   you · March 2025"), and her row in Chats has the same words as a third,
   Secondary line under the preview.

Screenshots for review, Standard, 1280 x 720: the page before; mid-erase (two
blocks gone); the pause; the final screen; her thread's top; Chats.
```

---

## 8. 这改了哪些已定的东西

| 已定的 | 这一份 | 出处 |
|---|---|---|
| 刷新后「一样一样变掉，每样间隔半秒」 | 先把旧的一块块抹掉，停一拍，再出现那两行；时间见第 1 节 | `night1-layers.md` 第 8 层 |
| `Last active · 5:12 PM` 在那两行的上面 | 在按钮的下面，最后出来 | 同上 |
| `Rachel is leaving Orbit` 是普通的字 | 字还是那几个字，不加颜色不加图标；只是用了最重的正文字，是这一页最亮的一行 | `revision-2026-11.md` §2.5 |
| 点通知到的是刷新后的页面 | 到的是刷新前的，然后自己放这一段 | 第 8 层入口 2 |
| Chats 里每一行是两行字 | 她那一行在刷新后多一行 | `phone-screens.md` |

屏幕上的字没有改，只多了 `Leaving Orbit · 12:40 AM`（两处）。

## 9. 要你定的

| # | 问题 | 我的建议 |
|---|---|---|
| 1 | 整段 3.2 秒，一秒之后可以跳过 | 是。做出来你觉得长了，先缩第 1 到 4 步的间隔，不要缩那一拍停顿。 |
| 2 | `Last active · 5:12 PM` 挪到按钮下面，最后出来 | 是 |
| 3 | 那一行不用红色、不带倒计时 | 是 |
| 4 | 从通知进来的玩家也看一遍抹掉的过程 | 是 |
| 5 | Chats 里她那一行多一行小字 | 是 |

## 10. 我没把握的

1. **硬切够不够「像被拿走了」。** 我选硬切是因为它和像素画面是一种东西，网页版用的也是一块块直接换掉。但这要看到才知道。如果看起来像页面出了错，就给每一块加一个很短的、从左到右擦掉的动作。
2. **那四声往下掉的音会不会太戏剧化。** Orbit 说这件事的口气是平常的，声音如果太像「出事了」，两者就打架。占位的时候做得越干、越短越好，像界面的声音，不像配乐。
3. **`Rachel is leaving Orbit` 用最重的字，和已定的「说得很平常」之间差多少。** 我认为不冲突：字重是让玩家看到它，措辞才是它的口气。但这是在动一条你定过的东西，所以单独列出来。

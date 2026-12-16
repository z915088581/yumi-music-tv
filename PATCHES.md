# 补丁说明 v1.0.47 → v1.0.76

这批改动基于 **v1.0.46 官方包 apktool 反编译**（无源码），全部为 smali 层定点修改，逐版可叠加。
每个版本的 APK 已发布在 fork 的 Releases（tag `v1.0.47` ~ `v1.0.76`），文件名统一为 `YUMI-MUSIC-TV-<version>.apk`。

> 所有修改均未改动包名、签名逻辑与更新检查地址；签名使用自建 keystore，与原包不同，**用户从 1.0.8 升级到这批包需先卸载**。

---

## 1.0.49 快进直接跳片尾（已真机验证）

**文件**：`smali/yumi/music/tv/Mp3Player.smali`

**现象**：单击右键快进 20 秒，界面直接跳到片尾并切歌。日志显示 `seek 目标超尾，钳制 5689901 → 4350125`，而整首文件只有 4.4MB。

**根因**：毫秒 → 字节的码率换算常数写错。

```smali
# 修改前（两处）
mul-int/lit16 v6, v6, 0x1f40    # × 8000，配合后续 /8 等于 bitrate × 1000
# 修改后
mul-int/lit16 v6, v6, 0x3e8     # × 1000，配合 /8 得到 bitrate × 1000 / 8（字节/秒）
```

需要改两处：第 214 行附近的默认码率分支、第 5294 行附近的帧头解析分支。

**结果**：128kbps 从 128000 B/s 修正为 16000 B/s，44 秒算出 670020 字节，落在文件内；日志变为 `seek 重启播放链 target=41860 byte=670020`，进度 00:18 → 00:42 正常。

---

## 1.0.50 长按暂停会自动换源（已真机验证）

**文件**：`smali/yumi/music/tv/PlayerScene.smali`（`preKey` 方法）

**现象**：播放页长按暂停/播放键，歌曲自动重载并换源，本来能听的换完就废了。

**根因**：确定键（键码 0x42 / 0x17）的 `repeatCount >= 6` 被当成"长按换源"，而暂停按钮同样走确定键。

```smali
# 修改前
const/4 v1, 0x6
# 修改后（等于禁用该分支）
const/16 v1, 0x7fff
```

同时把长按快进阈值 `const/4 v6, 0x4` 改为 `const/16 v6, 0xc`，步长 `0x4e20`（20s）改为 `0x2710`（10s），toast 文案同步改成 10 秒。

---

## 1.0.51 / 1.0.52 TV 键盘弹出即被收回

**文件**：`smali/yumi/music/tv/SearchScene$10.smali`、`SearchScene.smali`

**现象**：小米键盘 TV 版弹出后立刻收起，提示"本机没有可用的系统键盘，请用屏幕键盘打拼音"。

**根因**：`showSystemInput` 在 200ms 后用 `postDelayed` 挂了一个检测 Runnable，用 60px 阈值判断键盘是否真的展开，没展开就判定失败并收起。TV 版输入法冷启动慢于 200ms，必然误判。

**修法**：
- 1.0.51：检测阈值 `const/16 v2, 0x3c`（60px）改为 `0x7fff`；实测仍会被收回
- 1.0.52：直接在 `SearchScene$10.run()` 开头插入 `return-void` 整段置空；同时把唤起延时的 `const-wide/16 v3, 0xc8`（200ms）改为 `0x320`（800ms）

---

## 1.0.53 搜索后焦点错位

**文件**：`smali/yumi/music/tv/SearchScene.smali`（`submitIme` 方法）

**现象**：搜索完成、按确定提交后，遥控器焦点跳到结果列表第一首，必须先播放才能用上下左右。

**根因**：`if (songs.size() > 0) focus.setActive(results, 0)`。

**修法**：把该处的 `->results:Lyumi/music/tv/Focus$Zone;` 改为 `->input:Lyumi/music/tv/Focus$Zone;`，焦点回到搜索框。

焦点网络（`build()` 中建立）：`input.down → kb`、`kb.right → hot`、`hot.down → results`、`results.up → hot`、`results.left → kb`、`input.right → mode`、`mode.right → hot`、`mode.down → kb`。

---

## 1.0.54 酷我源整体绕过

**文件**：`smali/yumi/music/tv/Gray.smali`（`resolve` 方法）

**背景**：实测酷我对第三方接口返回兜底假音频。

```bash
curl 'https://antiserver.kuwo.cn/anti.s?type=convert_url&format=mp3&rid=MUSIC_311127589&response=url'
curl 'https://antiserver.kuwo.cn/anti.s?type=convert_url&format=mp3&rid=MUSIC_125802&response=url'
# 三个完全不同的 rid，返回同一个文件：
# .../nf/resource/n1/69/32/588957081.mp3
```

同时在歌单接口里 `total: 211` 但 `validtotal: 0`。

**修法**：在 `resolve()` 的 `if-nez v5, :cond_2` 之后插入 source 判断，`source == "kuwo"` 时直接跳过 `SourceHub.playDirect` 与缓存，直奔 candidates 跨源搜索。

```smali
iget-object v11, p0, Lyumi/music/tv/model/Song;->source:Ljava/lang/String;
const-string v12, "kuwo"
invoke-virtual {v11, v12}, Ljava/lang/String;->equals(Ljava/lang/Object;)Z
move-result v11
if-nez v11, :cond_2
```

---

## 1.0.47 导入歌单解析（配合 1.0.54 使用）

**文件**：`smali/yumi/music/tv/ImportParser.smali`

歌单接口 URL 追加 `&pcmp4=1&vipver=MUSIC_9.1.1.2`，否则部分歌单返回空列表。
`kuwo(long)` 方法解析字段：`id`（纯数字 rid）、`name`、`artist`、`album`、`duration`（**字符串秒**，用 `optDouble` 解析）、`albumpic`。

---

## 1.0.55 ~ 1.0.57 原唱判定的尝试与回滚

**问题**：搜索结果歌名、歌手都对，播放出来是翻唱。

**1.0.55 尝试**：`Gray.score()` 里时长差超过 10 秒直接判 0 分淘汰，候选阈值提到 52 分，`aliveBonus()` 把千千/五音/酷我的加成归零。

**1.0.56 结果（失败）**：候选被过度淘汰，列表变空后播放链反复重建，表现为一秒卡一下、声音变调。**该版本已标记为不可用。**

**1.0.57 处理**：用 v1.0.46 原始包解出的 `Gray.smali` **整文件覆盖还原**，评分逻辑回到原厂状态（歌名等同 60 分、包含 36 分；歌手 +26 / -18；时长差超 120 秒 -24），仅保留 `ok()` 的假链排除。

```smali
# Gray.ok()：只有 http 开头且不含下列片段的才算有效直链
const-string v1, "m.kuwo.cn"
const-string v1, "/newh5"
const-string v1, "/download"
const-string v1, "kuwo.cn/client"
```

> **结论：原唱问题不要用评分解决。** 1.0.71 已用"检索结果阶段排除"的方式修好，见下一节。

---

## 1.0.71 搜索结果过滤 DJ / 翻唱 / 伴奏（已模拟器验证）

**文件**：`smali/yumi/music/tv/Gray.smali`、`smali/yumi/music/tv/SearchScene.smali`

**现象**：搜 `zhoujielun` 返回 40 首，歌名本身带 `(DJ 阿若版)`、`(完整版|DJ彭鹏版)`、`(纯音乐)`、`(女声版)`，选哪首都播到改版。

**做法**：在 `Gray` 里加一条改版关键词正则和一个判定方法，然后在结果列表的 getter 里做一次排除。

```smali
# Gray.smali：类字段
.field public static final ALT:Ljava/util/regex/Pattern;

# clinit 里
const-string v0, "[\uff08(\[\u3010][^\uff09)\]\u3011]*(DJ|dj|Dj|\u4f34\u594f|\u7ffb\u5531|\u7eaf\u97f3\u4e50|\u94c3\u58f0|\u7247\u6bb5|\u6162\u6447|\u6296\u97f3|\u52a0\u5feb|\u964d\u8c03|\u5347\u8c03|\u5973\u58f0\u7248|\u7537\u58f0\u7248)"
invoke-static {v0}, Ljava/util/regex/Pattern;->compile(Ljava/lang/String;)Ljava/util/regex/Pattern;
move-result-object v0
sput-object v0, Lyumi/music/tv/Gray;->ALT:Ljava/util/regex/Pattern;

# 判定：null 安全，命中即视为改版
.method public static isAlt(Ljava/lang/String;)Z
    .locals 3
    const/4 v0, 0x0
    if-nez p0, :ok
    sget-object v1, Lyumi/music/tv/Gray;->ALT:Ljava/util/regex/Pattern;
    invoke-virtual {v1, p0}, Ljava/util/regex/Pattern;->matcher(Ljava/lang/CharSequence;)Ljava/util/regex/Matcher;
    move-result-object v1
    invoke-virtual {v1}, Ljava/util/regex/Matcher;->find()Z
    move-result v0
    :ok
    return v0
.end method
```

`SearchScene.access$900`（列表 getter）改成"正序扫描 → 只把非改版加进新表 → clear + addAll 回写"：

```smali
.method static synthetic access$900(Lyumi/music/tv/SearchScene;)Ljava/util/List;
    .locals 6
    iget-object v0, p0, Lyumi/music/tv/SearchScene;->songs:Ljava/util/List;
    new-instance v1, Ljava/util/ArrayList;
    invoke-direct {v1}, Ljava/util/ArrayList;-><init>()V
    const/4 v2, 0x0
    :alt_loop
    invoke-interface {v0}, Ljava/util/List;->size()I
    move-result v3
    if-ge v2, v3, :alt_done
    invoke-interface {v0, v2}, Ljava/util/List;->get(I)Ljava/lang/Object;
    move-result-object v4
    check-cast v4, Lyumi/music/tv/model/Song;
    iget-object v5, v4, Lyumi/music/tv/model/Song;->name:Ljava/lang/String;
    invoke-static {v5}, Lyumi/music/tv/Gray;->isAlt(Ljava/lang/String;)Z
    move-result v5
    if-nez v5, :alt_next          # 是改版 → 丢弃
    invoke-interface {v1, v4}, Ljava/util/List;->add(Ljava/lang/Object;)Z
    :alt_next
    add-int/lit8 v2, v2, 0x1
    goto :alt_loop
    :alt_done
    invoke-interface {v0}, Ljava/util/List;->clear()V
    invoke-interface {v0, v1}, Ljava/util/List;->addAll(Ljava/util/Collection;)Z
    return-object v0
.end method
```

**踩过的坑（同类改动可直接避开）**
- 过滤不能写在 `SearchScene.ok()`、`applyScope()`、`SearchScene$5$1.run()` 里 —— 那三处插入的循环在运行时整体不执行（`size()` 正确、`if-gez` 也正确，但循环体一条都不跑）。写在 `access$900` 这个 getter 里才生效。
- 用"倒序 `if-gez` + 就地 `remove`"不生效，改成"正序 `if-ge` + 建新表 + `clear`/`addAll`"就生效。
- 判定条件别写反：`if-eqz isAlt, :next` 会保留 DJ 版、删掉原唱（1.0.69 现象），正确是 `if-nez`。

**结果**：`zhoujielun` 40 首 → 35 首，`(DJ 阿若版)`/`(纯音乐)`/`(女声版)` 全部消失，列表恢复正常原唱；`结果 35 首`。

---

## 1.0.72 ~ 1.0.74 播放端：不再用翻唱顶替原唱（已模拟器验证）

**文件**：`smali/yumi/music/tv/Gray.smali`

1.0.71 只过滤了搜索结果，播放时仍有问题：点《发如雪》，原源（QQ）拿不到直链，换源逻辑按"同名 + 同歌手"的评分阈值把 **酷狗的《发如雪 (DJ赵允哲、DJ Wave版)》** 选中了 —— 原 `SPAM` 正则要求 `dj版` 连写，`(DJ赵允哲、DJ Wave版)` 匹配不上，于是评分 62 分直接过 52 门槛。

三处修改：

```smali
# candidates()：候选里再跑一遍 isAlt，命中直接跳过（放在 soda 判断之前）
:cond_3
iget-object v2, v1, Lyumi/music/tv/model/Song;->name:Ljava/lang/String;
invoke-static {v2}, Lyumi/music/tv/Gray;->isAlt(Ljava/lang/String;)Z
move-result v2
if-eqz v2, :cond_3a
goto :goto_2                     # 是改版 → 丢弃这个候选
:cond_3a
...（原 soda 判断）

# candidates()：5sing（翻唱站）整体排除
const-string v2, "fivesing"
iget-object v3, v1, Lyumi/music/tv/model/Song;->source:Ljava/lang/String;
invoke-virtual {v2, v3}, Ljava/lang/String;->equals(Ljava/lang/Object;)Z
move-result v2
if-eqz v2, :cond_4
goto :goto_2

# score()：歌手不一致从 -18 加重到 -60，保证跌破 52 门槛
:cond_4
add-int/lit8 v0, v0, -0x3c
```

同时把 `ALT` 正则补全：`[Dd][Jj]`（覆盖 DJ/dj 任意大小写组合）、女生版、R&B版、Demo、Live、现场、翻自、Mix、致敬、钢琴/吉他、8D/3D、升key/降key、完整版等。

**结果**：搜 `zhoujielun` 结果 40 → 29 首；点《发如雪》不再跳 DJ 版，换源候选（2 个）都取不到直链时，提示改成 **「缺少原唱音源（已跳过改版/翻唱）」**，宁可放不出声也不放翻唱。

> 说明：周杰伦这类版权在 QQ/酷狗的曲目，非会员拿不到原唱直链（酷我上只有翻唱/纯音乐）。这是版权限制，不是过滤逻辑的 bug —— 想要这些歌能播，只能接自己的会员账号或别的授权源。

---

## 1.0.75 / 1.0.76 播放端彻底不许「同名不同版」（已真机验证）

**文件**：`smali/yumi/music/tv/Gray.smali`

**1.0.74 仍存在的漏洞**：点《蜗牛》时日志是

```
候选=3
换源→蜗牛 (毕业歌) | QQ | http://aqqmusic.tc.qq.com/...
```

搜索列表本身是干净的（26 首全原唱），但**播放失败后的跨源换源**又挑到了 `蜗牛 (毕业歌)`。原因有两个：

1. `ALT` 正则的版本词被限制在**括号内**匹配，`周杰伦 - 蜗牛 - 原版伴奏`、`蜗牛 周杰伦演唱会版` 这类**不带括号**的改版完全命中不了；
2. 词表里没有「童声」「翻奏」「演唱会」「毕业歌」等词，`蜗牛 (童声版)`、`蜗牛 (翻奏: 周杰伦)` 被判成原唱；
3. 最根本的一条：只要**同名**，哪怕后面挂了一串二创后缀，`score()` 也会给高分。

**修复一（1.0.75）**：`candidates()` 在 `isAlt` 之后新增**严格同名**闸门 `Gray.sameTitle(name, 原名, 歌手)`：

```smali
:cond_3a
iget-object v2, v1, Lyumi/music/tv/model/Song;->name:Ljava/lang/String;
iget-object v3, p0, Lyumi/music/tv/model/Song;->name:Ljava/lang/String;
iget-object v4, p0, Lyumi/music/tv/model/Song;->artist:Ljava/lang/String;
invoke-static {v2, v3, v4}, Lyumi/music/tv/Gray;->sameTitle(...)Z
move-result v2
if-nez v2, :cond_3c
goto :goto_2
```

`sameTitle` 归一化（去空白 / 全角空格 / 转小写）后只认四种形式：`原曲名`、`歌手+原曲名`、`歌手-原曲名`、`原曲名-歌手`。带任何多余后缀的候选一律丢弃 —— 包括 `蜗牛 (灰and萌萌无语中)`、`周杰伦“蜗牛” Emo Type beat` 这类正则永远追不上的二创，也顺带堵掉了候选池里混进来的**完全不同**的歌（例如《我爱你》《回到过去》）。

**修复二（1.0.76）**：`ALT` 正则改成「括号内宽松 + 括号外强词」两段式

```
(?:[（(\[【][^）)\]】]{0,40}(?:<词表A>))|(?:<词表B>)
```

- 词表 A（括号内）：补 `童声|童音|演唱会|毕业歌|翻奏|演唱版|演奏版|其他|mp3|m4a|flac|wav|ape|无损|消音|旋律|高音质|重置`
- 词表 B（**不需要括号**）：`原版伴奏|伴奏|纯音乐|翻唱|翻奏|演唱会版|演唱会|童声版|毕业歌|清唱|串烧|女声版|男声版|铃声|抖音版|加速版|减速版|降调版|升调版|8D版|3D环绕|KTV版|DJ版|慢摇版|改编版|重制版|无伴奏|和声版|钢琴版|吉他版|乐器版|古筝版|二胡版|唢呐版|萨克斯版|小提琴版|纯享版|翻自|致敬版|消音版|无损`

> 注意：词表 B 刻意**不收**「片段」「现场」「完整版」这类可能是正常歌名的词，避免误杀《回忆的片段》之类。

**结果（1.0.76 实测，搜 `zhoujielun`）**：

| 版本 | 结果条数 | 播放行为 |
|---|---|---|
| 1.0.74 | 29 | 《蜗牛》换源到 `蜗牛 (毕业歌)`，播错版本 |
| 1.0.75 | 26 | 《蜗牛》候选=0，直接播酷我原源 3:36 |
| 1.0.76 | 25 | 多清掉 `夜曲 (mp3.2)`（22 秒垃圾条目）；《发如雪》QQ 源直出 4:59，不再换源 |

代价：极少数只此一家有「带后缀」音源的歌，会提示 `缺少原唱音源（已跳过改版/翻唱）` 而不是播错版本。这是有意的取舍 —— 宁可没声音，也不放翻唱。

---

## 1.0.79 / 1.0.80 换源重试上限（防死循环，已模拟器验证）

1.0.77 的「二级兜底」实测放行了二创音源，且换源失败时会 5 次/秒疯狂重试（`候选=1 → 换源→… → 解码启动` 无限循环）。已整体回退，改为在 `Gray.resolve` 里给换源次数封顶：

- `resolve` 刚取到 `NEXT` 计数器（`intValue` 存 v5）后插入：`if-lt v5, 4, :retry_ok`，否则 `throw new Exception("多次换源失败，已跳过该曲")`，由上层捕获后标记该曲失败、跳到下一首。
- 1.0.79 首版把插入点错放到 `candidates` 里（两处都有 `:goto_0` + `currentTimeMillis`），造成 `VerifyError: register index out of range (12 >= 12)` 启动即闪退；1.0.80 用 `resolve` 方法体内的 `currentTimeMillis` 精确锚定后修复。

实测（`zhoujielun`，雷电 Android 9）：25 首全原唱，《蜗牛》酷我源 3:36 完整播放、`候选=0` 不换源；连点《青花瓷》《我落泪情绪零碎》《搁浅》均 `解码启动` 直出，无「缺少原唱」、无重试循环。

---

## 已知未解决

1. ~~**原唱判定**~~ —— 1.0.71 已在检索结果阶段解决（见上）。
2. **部分歌曲变速 0.5 / 0.3 倍并伴随卡顿** —— `Mp3Player` 解析 MP3 帧头时未读 MPEG version 位：采样率表按 `{44100, 48000, 32000, 22050}` 直接按下标取值，`index == 3` 时强制 22050，MPEG2 / MPEG2.5 与 AAC 流会被配错 `MediaCodec` 采样率，需要按 version 位重新换算。
3. **QQ / 酷狗独家付费曲目缺完整音源** —— 非会员渠道拿不到完整直链（vkeys 只给 32kbps 试听、内置 Meting 实例只支持网易云、咪咕取播放地址需逆向 sign）。属版权墙，无法靠过滤逻辑补。
4. 1.0.58 ~ 1.0.80 在雷电模拟器（MiTV4A / Android 9）上验证；1.0.51 ~ 1.0.57 除 1.0.49 / 1.0.50 外未完整验证。

---

## 如何取舍

如果要合并，建议顺序：**1.0.49（快进）→ 1.0.50（长按换源）→ 1.0.53（焦点）→ 1.0.52（键盘）→ 1.0.54 + 1.0.47（酷我）**，这五组彼此独立、可单独 cherry-pick。
1.0.55 ~ 1.0.56 请跳过，1.0.57 就是"1.0.46 + 前五组修复"的干净状态。
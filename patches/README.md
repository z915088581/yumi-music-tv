# smali 补丁包

这七个文件是 v1.0.46 → v1.0.74 期间所有改动的 **unified diff**，直接对应 `apktool d` 出来的 smali 源码。
不是重新写的类，只动了几行常量和方法体，方便你审。

## 怎么用

```bash
# 1. 反编译官方 v1.0.46 包（补丁就是基于这个包生成的）
apktool d -f -o dec YUMI-MUSIC-TV-1.0.46.apk

# 2. 进到 dec 目录，逐个打补丁
cd dec
for p in ../patches/*.patch; do patch -p1 --no-backup-if-mismatch < "$p"; done

# 3. 重新打包
apktool b dec -o unsigned.apk

# 4. 签名（用你自己的 keystore）
zipalign -f -p 4 unsigned.apk aligned.apk
apksigner sign --ks your.jks --out YUMI-MUSIC-TV.apk aligned.apk
```

`--no-backup-if-mismatch` 是为了不生成 `.orig` / `.rej` 文件，打完了 `dec` 目录就干净了。

如果某个补丁报 `Hunk #N FAILED`，通常是 apktool 版本不同导致 `.line` 伪指令行号偏移，用 `--fuzz=3` 或者手动按 `@@` 上下文定位改一下即可，改的都是单个常量，很好找。

## 每个补丁对应什么

| 文件 | 对应问题 | 改动 |
|---|---|---|
| `Mp3Player.patch` | **快进直接跳片尾**（已真机验证） | 两处 `mul-int/lit16 ... 0x1f40` → `0x3e8`。毫秒转字节的码率换算从 ×8000 改成 ×1000，配合后面的 `/8` 才是正确字节/秒 |
| `PlayerScene.patch` | **长按暂停自动换源**（已真机验证） | `preKey()` 里确定键长按换源阈值 `0x6` → `0x7fff`（等于禁用）；顺带长按快进阈值 `0x4` → `0xc`、步长 20s → 10s、toast 文案同步 |
| `SearchScene$10.patch` | **TV 键盘弹出即被收回** | `run()` 开头插入 `return-void` 整段置空（原逻辑是 60px 阈值判断键盘有没有展开，TV 输入法冷启动慢必然误判） |
| `SearchScene.patch` | 键盘被收回 + **搜索后焦点错位** + **搜索过滤改版** | 唤起输入法延时 `0xc8` → `0x320`；`submitIme()` 焦点从 `results` 改回 `input`；新增 `access$120`（取 input zone）；`access$900` 改为"正序扫描 `Gray.isAlt`，只保留原唱" |
| `Gray.patch` | **酷我假链接** + **改版判定** + **换源不再选翻唱** | 重写 `ok()`；新增 `ALT` 正则与 `isAlt(String)`；`candidates()` 里过滤改版与 5sing 源；`score()` 歌手不一致 -18 → -60 |
| `ImportParser.patch` | **导入歌单解析不到歌曲** | 歌单接口 URL 追加 `&pcmp4=1&vipver=MUSIC_9.1.1.2` |
| `Player$1$3.patch` | 自动换源重试次数 | `0x2` → `0x4` |

## 关于酷我源

```bash
# 三个完全不同的 rid，返回同一个文件
curl 'https://antiserver.kuwo.cn/anti.s?type=convert_url&format=mp3&rid=MUSIC_311127589&response=url'
curl 'https://antiserver.kuwo.cn/anti.s?type=convert_url&format=mp3&rid=MUSIC_125802&response=url'
# → .../nf/resource/n1/69/32/588957081.mp3（2023 年的兜底文件）

# 歌单接口总数正常，有效数却是 0
curl 'https://nplserver.kuwo.cn/pl.svc?op=getlistinfo&pid=3744035053&pn=0&rn=100&encode=utf8&keyset=pl2012&identity=kuwo&pcmp4=1&vipver=MUSIC_9.1.1.2'
# → "total":211, "validtotal":0
```

所以这批包里酷我只用来搜索拿元数据，取流一律走别的源。
`Gray.patch` 只改了 `ok()`，**没有**改 `score()` / `candidates()` / `aliveBonus()` 的任何评分逻辑 —— 那些在 1.0.55 试过，失败了，已全部回滚到原厂状态。

## 未包含的改动

`Gray.resolve()` 里"source==kuwo 直接跳过直链"那段（1.0.54）没有放进补丁：
既然 `ok()` 已经把酷我的假链接判成失败，`resolve()` 会自然走到候选搜索，行为一致，少改一个方法少一份风险。

如果你希望显式跳过（省掉一次无效请求），在 `resolve()` 的 `if-nez v5, :cond_2` 之后插入：

```smali
iget-object v11, p0, Lyumi/music/tv/model/Song;->source:Ljava/lang/String;
const-string v12, "kuwo"
invoke-virtual {v11, v12}, Ljava/lang/String;->equals(Ljava/lang/Object;)Z
move-result v11
if-nez v11, :cond_2
```

## 已知没修好的

1. ~~**原唱判定**~~ — 1.0.71 已解决：不再动评分，改在检索结果 getter 里按歌名关键词排除 DJ / 伴奏 / 翻唱 / 纯音乐 / 铃声 / 片段 / 慢摇 / 抖音 / 加快 / 降调 / 升调 / 男女声版。
2. **部分歌曲变慢 0.5/0.3 倍并伴随卡顿** — `Mp3Player` 解析 MP3 帧头时没有读 MPEG version 位：采样率表 `{44100, 48000, 32000, 22050}` 是按下标直取的，`index == 3` 时强制 22050，MPEG2 / MPEG2.5 与 AAC 流会被配错 `MediaCodec` 采样率。这个还没动。
3. `Mp3Player` / `PlayerScene` 已真机验证；`SearchScene` / `Gray` / `SearchScene$10` 在雷电模拟器（Android 9 TV）验证通过。
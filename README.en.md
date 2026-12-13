<div align="center">
  <img src="icon.png" width="192" height="192" alt="Aemeath pet icon: Aemeath from the 鸭牌 preset with the DeepSeek badge">

# Aemeath Companion · DeepSeek Harness full-program plugin

**Aemeath from *Wuthering Waves* keeps you company in DeepSeek Harness: her expression follows your task, and she answers in her own voice.**

[中文](README.md) · [Issues](https://github.com/Doya16/dsh-aemeath/issues)

![Three expression presets: 鸭牌, 雾雪 and Stephen, 16 interactions each](desktop/docs/images/events-presets.jpg)

</div>

The plugin runs the same program as the [Aemeath DeepSeek desktop pet](https://github.com/Doya16/aemeath-deepseek-pet) full package: three expression presets (鸭牌, 雾雪, Stephen), 90 subtitled Aemeath voice lines, the balance box and per-turn cost float, and import of Aemeath sticker packs downloaded from 呜哇小站. The plugin downloads, starts and connects the program; no separate connection plugin is needed.

**Requirements:** Windows 10 (1809 or later) / 11 x64 with a local DeepSeek Harness. The first start downloads the full program (about 186 MiB); no Python needed.

## Demo

![All three presets at once: pat, double-click, milk tea, done confetti](https://raw.githubusercontent.com/Doya16/dsh-aemeath/main/docs/images/demo-presets.gif)

[Full demo video · 6:16 · 1920×1080](https://github.com/Doya16/dsh-aemeath/releases/download/v1.0.0/Aemeath-Promo-v1.0.0.mp4) (Chinese)

| Time | Shows |
| --- | --- |
| 0:00 | Opening |
| 0:08 | 01 Tasks: expressions follow the task (running, needs you / error / paused, several sessions) |
| 1:06 | 02 Interaction: hover, pat, double-click, right-click menu, drag |
| 1:40 | 03 Voice: 90 subtitled lines; bubbles and mute |
| 2:04 | 04 Presets: 鸭牌 / 雾雪 / Stephen, importing 呜哇小站 sticker zips |
| 3:01 | 05 Balance |
| 3:18 | 06 Companion: edge dock, full-screen hide, daily recap, lock and click-through |
| 4:13 | 07 Settings: rest reminder, one settings window, credits |
| 4:52 | 08 Install: GitHub full package, DSH plugin market (page live once listed), one-click update |
| 5:32 | 09 Codex edition: both editions side by side |
| 5:49 | Credits: artists, commissioners and crowdfunders, all 43 packs on 呜哇小站 with links and group numbers |

## Getting started

1. Install and sign in to [DeepSeek Harness](https://www.deepseek.com/harness/).
2. Install and enable `dsh-aemeath` in Harness's plugin manager.
3. Click **爱弥斯桌宠 → 下载并安装完整版** at the bottom right. Download source: automatic, GitHub, or a mirror for mainland China.
4. Click **启动桌宠**. Right-click the pet → **设置…**, or **打开完整设置** in the plugin entry.

After the pet has started once, the entry hides itself; manage it later under **Harness settings → 爱弥斯桌宠**. Aemeath's entry sits higher than other pet plugins' entries, so they don't overlap. Don't run the plugin and the full package at the same time.

## Presets and more sticker packs

| Preset | Artist |
| --- | --- |
| **Stephen** (default) | Stephen樽 |
| **鸭牌** | 春也Huruya |
| **雾雪** | 雾雪 |

Switch under **Settings → 桌面与声音 → 表情预设**. More packs: **Settings → 交互工作室 → GIF 素材 → 前往下载** opens [呜哇小站](https://emoji.wuwa.games/archives?character=爱弥斯); click **打包下载全部** on a pack's page, then **导入下载好的压缩包…** or drop the zips onto the window. Imports are grouped by artist → pack and kept when the plugin is updated or removed. The plugin never bundles or downloads the site's stickers itself; ask the site owner and the artists before redistributing them.

## Optional features (off by default)

**Settings → 拓展功能** lists the optional features, all off by default. They are not part of the program: each is a separate package, downloaded (and checked against the publisher's signature) only when you install it, and updated or removed on its own. Pick one to read its introduction, demo and developer document (in Chinese), install it, and adjust it on its 设置 tab. When a feature needs another one (the chat model needs the typing bar or voice commands), installing or switching it on asks before turning that one on too.

| Feature | What it does | Document |
| --- | --- | --- |
| 语音指令 (voice commands) | Offline speech recognition on this computer: say 「爱弥斯，摸摸头」 and she reacts. Needs DeepSeek Harness installed and a 230 MB model download | [voice-commands.md](desktop/extensions/voice/docs/voice-commands.md) |
| 外部程序接口 (external program interface) | A local WebSocket / HTTP API on 127.0.0.1: your own program (an LLM chat, GPT-SoVITS, a Claude Code hook…) can make her play audio, show subtitles and act, and receives what you say to her. Each program needs your approval on the pet the first time | [external-interface.md](desktop/extensions/interface/docs/external-interface.md) |
| 打字输入框 (typing bar) | A text box under her that moves with her; what you type goes to the voice command table, the chat model or the external program interface | [chat-input.md](desktop/extensions/typing/docs/chat-input.md) |
| 对话模型 (chat model) | With your own API key (DeepSeek, Gemini or any OpenAI-compatible endpoint) she answers what you type. The conversation is kept on this computer, separate from DeepSeek Harness sessions; usage is billed to your own account | [chat-model.md](desktop/extensions/chat_model/docs/chat-model.md) |

## New beside her

- **峰谷时刻 (peak hours)**: a small dot beside her with a countdown to the next price switch, red while DeepSeek bills peak prices and green off-peak (half price); it can show 峰 / 谷 instead, or sit at the left of the balance box (a click there switches the box between balance and countdown). Hover it for an explanation; set it up in Settings → 桌面与声音 → 峰谷时刻 (on/off in the right-click menu).
- **贴边探头**: the tucked pose at a screen edge has its own picture and line in the interaction studio; by default the mouse-hover ones.

## Credits

Stickers: artists' work collected on [呜哇小站](https://emoji.wuwa.games/) — **鸭牌** by 春也Huruya, **雾雪** by 雾雪, **Stephen** by Stephen樽. Voice lines are Aemeath's character voice from *Wuthering Waves*. Characters, sticker images and original voices belong to their respective owners (*Wuthering Waves* © Kuro Games). This is an unofficial fan project, not affiliated with Kuro Games or 呜哇小站; stickers are for personal, non-commercial use only.

### Every Aemeath pack on 呜哇小站

The group numbers, commission notes and author links written under each pack (also listed in the pet's 关于与致谢):

<!-- STICKER-CREDITS -->

呜哇小站收录的爱弥斯表情包共 43 组，画师：Stephen樽、嗷懒叽、雾雪、飞过海机、春也Huruya、Gwenevyr、腐朽的书、早茶步、猫屋敷梨梨&春也Haruya、圆圆、时时今晚吃什么；另有鸣潮官方表情包转载。

表情包说明里的群：爱弥一生一世（1036168246）；星炬学院 爱弥斯联合（1103460714）；飞行雪绒の小窝（1057194050）；小爱弥斯捏捏表情包约稿交流群（画师 圆圆）（1063144481）；千咲应援团（1124633691）。

作者与来源链接：全角色琵琶曲 v3.0 https://www.bilibili.com/video/BV1tVnb6UEiL；飞过海机 https://space.bilibili.com/30905275 https://www.bilibili.com/video/BV1qAi1ByEQe；Gwenevyr https://vgen.co/Gwenevyr；春也Huruya https://www.bilibili.com/video/BV1StgN6RE4x；雾雪 https://www.bilibili.com/video/BV1PGDqBqEMD https://www.bilibili.com/video/BV1UV9zBsEcS；鸣潮官方 https://jingxuan.douyin.com/m/video/7655191335334399259 https://www.bilibili.com/h5/mall/digital-card/home?act_id=113956 https://www.bilibili.com/h5/mall/digital-card/home?act_id=113353 https://x.com/WW_JP_Official/status/2059847130424959437 https://store.line.me/stickershop/product/34587241/ja https://x.com/WW_JP_Official/status/2029164964712476733。

站内表情包页面的许可：CC BY-NC-SA 4.0（站内文章声明：转载请注明出处）。

| 合集 | 画师 | 表情包说明（群号、约稿） | 链接 |
| --- | --- | --- | --- |
| [爱弥斯捏捏表情包](https://emoji.wuwa.games/archives/aimisi-same-pack-merged-20261005) | Stephen樽 | 感谢B站UP Stephen樽 的精心绘制 |  |
| [爱弥斯 · 春贺 动态表情包（懒牌）](https://emoji.wuwa.games/archives/aimisi-magical-girl-a-20261122) | 嗷懒叽 | 欢迎喜欢小爱的潮友们加入 爱弥一生一世（1036168246）~ |  |
| [全角色琵琶曲 v3.0](https://emoji.wuwa.games/archives/all-characters-pipa-v3-20261023) | 未注明画师 | 共28张动态表情。 | [www.bilibili.com](https://www.bilibili.com/video/BV1tVnb6UEiL) |
| [爱弥斯 · 古风 动态表情包·(雾雪N16）](https://emoji.wuwa.games/archives/aimisi-gufeng-dlc15-20261021) | 雾雪 | 感谢来自潮友 夜宵是牛油果 的约稿~同时也欢迎喜欢小爱的大家加入爱弥斯联合(1103460714） |  |
| [爱弥斯 · 小爱同学](https://emoji.wuwa.games/archives/feiguohaiji-bv1qai1byeqe-20261009) | 飞过海机 | 共15张静态表情。原作者：飞过海机；含 AI 生成内容。 | [space.bilibili.com](https://space.bilibili.com/30905275) [www.bilibili.com](https://www.bilibili.com/video/BV1qAi1ByEQe) |
| [爱弥斯演唱会捏捏表情包（小寸）](https://emoji.wuwa.games/archives/aimisi-concert-small-merged-20261005) | Stephen樽 | 感谢来自群聊 爱弥一生一世（1036168246）的约稿 |  |
| [爱弥斯·演唱会捏捏动态表情包（大寸）](https://emoji.wuwa.games/archives/aimisi-concert-merged-20261005) | Stephen樽 | 感谢来自群聊 爱弥一生一世（1036168246）的约稿 |  |
| [爱弥斯X男漂 · 校服动态表情包（雾雪）](https://emoji.wuwa.games/archives/aimisi-rover-school-poi) | 雾雪 | 感谢来自 猫薄荷 的约稿，欢迎喜欢小爱的大家加群爱弥一生一世（1036168246） |  |
| [爱弥斯动态表情包（鸭牌）](https://emoji.wuwa.games/archives/aimisi-gb0224-a-20260927) | 春也Huruya | 感谢来自群飞行雪绒の小窝（1057194050）的约稿 |  |
| [爱弥斯 Cheek Puff 捏脸表情包](https://emoji.wuwa.games/archives/aimisi-cheek-puff-slow) | Gwenevyr | 感谢来自 YCH Cheek Puff TrielaTea 的约稿，也感谢画师：Gwenevyr（https://vgen.co/Gwenevyr）的制作 | [vgen.co](https://vgen.co/Gwenevyr) |
| [爱弥斯 静态表情包（书牌）](https://emoji.wuwa.games/archives/backlog-20260927-g040) | 腐朽的书 | 感谢来自 腐朽的书 的倾情制作~ |  |
| [吃月饼角色合集（书牌）](https://emoji.wuwa.games/archives/backlog-20260927-g011-v1) | 腐朽的书 | 感谢来着 腐朽的书 的倾情制作 |  |
| [爱弥斯静态表情包 .Ver 早茶步](https://emoji.wuwa.games/archives/aimisi-zaochabu) | 早茶步 | 感谢来着潮友的约稿 |  |
| [爱弥斯国服二周年服饰动态表情包（雾雪）](https://emoji.wuwa.games/archives/aimisi-06-wuxue-cn-2nd) | 雾雪 | 感谢来自群聊 爱弥一生一世（1036168246）的约稿 |  |
| [爱弥斯致新世界演唱会动态表情包（雾雪）](https://emoji.wuwa.games/archives/aimisi-07-concert) | 雾雪 | 感谢来自群聊 爱弥一生一世（1036168246）的约稿 |  |
| [爱弥斯韩服二周年服饰动态表情包（雾雪）](https://emoji.wuwa.games/archives/aimisi-04) | 雾雪 | 感谢来自群聊 爱弥一生一世（1036168246）的约稿 |  |
| [儿童节小小爱动态表情包（鸭牌）](https://emoji.wuwa.games/archives/aimisi-05) | 春也Huruya | 感谢来自群聊 爱弥一生一世（1036168246）的约稿 |  |
| [爱弥斯动态表情包（板牌）](https://emoji.wuwa.games/archives/aimisi-01) | 猫屋敷梨梨&春也Haruya | 感谢来自群聊 爱弥一生一世（1036168246）的约稿 |  |
| [猫耳爱弥斯动态表情包（板牌）](https://emoji.wuwa.games/archives/aimisi-01-cat-ears) | 猫屋敷梨梨&春也Haruya | 感谢来自群聊 爱弥一生一世（1036168246）的约稿 |  |
| [爱弥斯鸣潮二周年动态表情包（懒A）](https://emoji.wuwa.games/archives/aimisi-super-q) | 嗷懒叽 | 超级Q动态表情爱弥斯，共 20 张动态表情。 |  |
| [小小爱动态表情包（鸭牌）](https://emoji.wuwa.games/archives/aimisi-xiaoai-03-yapai) | 春也Huruya | 感谢来自萝莉控们的众筹约稿 | [www.bilibili.com](https://www.bilibili.com/video/BV1StgN6RE4x) |
| [小小爱动态表情包（雾雪）](https://emoji.wuwa.games/archives/aimisi-xiaoai-01-wuxue) | 雾雪 | 感谢来自萝莉控们的众筹约稿 | [www.bilibili.com](https://www.bilibili.com/video/BV1PGDqBqEMD) [www.bilibili.com](https://www.bilibili.com/video/BV1UV9zBsEcS) |
| [致新世界演唱会特辑](https://emoji.wuwa.games/archives/new-world-concert-special) | 雾雪 | 感谢来自角色厨们的约稿 |  |
| [小爱弥斯捏捏表情包](https://emoji.wuwa.games/archives/aimisi-xiao) | 圆圆 | 1063144481约稿的交流群，后续有鸣潮的表情包也会直接分享在这个群里 |  |
| [爱弥斯动态表情包（雾雪）](https://emoji.wuwa.games/archives/aimisi-haohaoxiao) | 雾雪 | 感谢来自 好好咲w 的动态表情包 同时也欢迎爱厨加群（1036168246）游玩 |  |
| [爱弥斯动态表情包（时时）](https://emoji.wuwa.games/archives/aimisi-03) | 时时今晚吃什么 | 感谢来自群聊 爱弥一生一世（1036168246）的约稿 |  |
| [千咲的岁共朋友（雾雪）](https://emoji.wuwa.games/archives/chisa-suigong-friends) | 雾雪 | 感谢来自群聊 好好咲w的约稿，同时也欢迎喜欢小千的大家加入 千咲应援团（1124633691） |  |
| [聚爆烤肉三人队（雾雪）](https://emoji.wuwa.games/archives/chisa-aimisi-daniya) | 雾雪 | 感谢来自 好好咲 的约稿 |  |
| [爱弥斯日服生日会动态表情包（雾雪）](https://emoji.wuwa.games/archives/aimisi-xinjilemu-outfit-5) | 雾雪 | 感谢来自 辛吉勒姆 的约稿，也欢迎喜欢小爱的各位加入群聊 星炬学院 爱弥斯联合（1103460714） |  |
| [爱弥斯校服动态表情包（雾雪）](https://emoji.wuwa.games/archives/aimisi-xinjilemu-outfit-4) | 雾雪 | 感谢来自群聊 星炬学院 爱弥斯联合（1103460714）的约稿 |  |
| [爱弥斯家居服动态表情包（雾雪）](https://emoji.wuwa.games/archives/aimisi-xinjilemu-outfit-3) | 雾雪 | 感谢来自群聊 星炬学院 爱弥斯联合（1103460714）的约稿 |  |
| [爱弥斯围巾冬装动态表情包（雾雪）](https://emoji.wuwa.games/archives/aimisi-xinjilemu-outfit-2) | 雾雪 | 感谢来自群聊 星炬学院 爱弥斯联合（1103460714）的约稿 |  |
| [爱弥斯慵懒情侣衫动态表情包（雾雪）](https://emoji.wuwa.games/archives/aimisi-xinjilemu-outfit-1) | 雾雪 | 感谢来自群聊 星炬学院 爱弥斯联合（1103460714）的约稿 |  |
| [爱弥斯X漂泊者双人表情包（雾雪）](https://emoji.wuwa.games/archives/aimisi-rover-xinjilemu) | 雾雪 | 感谢来自群聊 星炬学院 爱弥斯联合（1103460714）的约稿 |  |
| [猫耳小爱 X 阿漂双人表情包（雾雪）](https://emoji.wuwa.games/archives/aimisi-02) | 雾雪 | 感谢来自群聊 爱弥一生一世（1036168246）的约稿 |  |
| [【官转】mini共鸣日常表情包](https://emoji.wuwa.games/archives/official-mini-daily-cn) | 鸣潮官方 | 转载自鸣潮官方，本站仅做收集整理。共16张静态表情，国内发布版。 | [jingxuan.douyin.com](https://jingxuan.douyin.com/m/video/7655191335334399259) |
| [【官转】B站致予新世界表情包（静态）](https://emoji.wuwa.games/archives/official-bili-new-world-static) | 鸣潮官方 | 转载自鸣潮官方，本站仅做收集整理。共25张静态表情。 | [www.bilibili.com](https://www.bilibili.com/h5/mall/digital-card/home?act_id=113956) |
| [【官转】B站致予新世界表情包（动态）](https://emoji.wuwa.games/archives/official-bili-new-world-animated) | 鸣潮官方 | 转载自鸣潮官方，本站仅做收集整理。共25张动态表情。 | [www.bilibili.com](https://www.bilibili.com/h5/mall/digital-card/home?act_id=113956) |
| [【官转】B站二周年潮声庆典表情包（静态）](https://emoji.wuwa.games/archives/official-bili-2nd-anniversary-static) | 鸣潮官方 | 转载自鸣潮官方，本站仅做收集整理。共25张静态表情。 | [www.bilibili.com](https://www.bilibili.com/h5/mall/digital-card/home?act_id=113353) |
| [【官转】B站二周年潮声庆典表情包（动态）](https://emoji.wuwa.games/archives/official-bili-2nd-anniversary-animated) | 鸣潮官方 | 转载自鸣潮官方，本站仅做收集整理。共25张动态表情。 | [www.bilibili.com](https://www.bilibili.com/h5/mall/digital-card/home?act_id=113353) |
| [【官转】共鸣者印象录·第十三章表情包](https://emoji.wuwa.games/archives/official-resonators-ch13) | 鸣潮官方 | 转载自鸣潮官方，本站仅做收集整理。共16张动态表情。 | [x.com](https://x.com/WW_JP_Official/status/2059847130424959437) |
| [【官转】共鸣日常·LINE配字表情包](https://emoji.wuwa.games/archives/official-mini-daily) | 鸣潮官方 | 转载自鸣潮官方，本站仅做收集整理。共16张静态表情，LINE日文配字版。 | [store.line.me](https://store.line.me/stickershop/product/34587241/ja) |
| [【官转】Irasutoya联名表情包](https://emoji.wuwa.games/archives/official-irasutoya) | 鸣潮官方 | 转载自鸣潮官方，本站仅做收集整理。共16张静态表情。 | [x.com](https://x.com/WW_JP_Official/status/2029164964712476733) |

<!-- /STICKER-CREDITS -->

Code: [MIT](LICENSE). See [CREDITS.txt](CREDITS.txt), [desktop/THIRD_PARTY.txt](desktop/THIRD_PARTY.txt), [data and runtime notes](docs/SECURITY.md) and the [validation record](docs/VALIDATION.md).

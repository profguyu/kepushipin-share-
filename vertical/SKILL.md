---
name: 竖版kepushipin
description: Use when building vertical 1080×1920 AI 科普 short videos for 抖音/快手/小红书/视频号 (no B 站). Differs from kepushipin (horizontal). Covers slidev canvas config, compliance font sizes, cover rules (1080×1920 canvas + 3:4 content centered), recording viewport, FCPXML portrait format, and why each step is different from landscape workflow.
---

# 竖版科普视频 · 曲奇

做给**抖音 / 快手 / 小红书 / 视频号**的竖版短视频。B 站发竖版是二等公民，需要另做横版，这个 skill 只覆盖竖版主线。

---

## ⚠️ 暂停状态(2026-04-26 起)

**曲奇主账号(@your_handle)已停用竖版,回横版**。

实测窗口: 2026-04-24 (九提示词) → 2026-04-26 (DeepSeek V4 ep1) 两期竖版,流量都比同号横版差,主线决定回横版.

**这个 skill 不删, 用途**:
- 未来曲奇做其他账号 / 矩阵号 / 接单视频时, 如果目标平台是抖音/小红书/视频号主推竖版, 还可以用
- 横版 skill (`~/.claude/skills/kepushipin/`) 是当前主线, 默认走横版

**判定流程**: 用户说"做新视频" → 默认横版, 走 `kepushipin` skill. 除非用户明确说"这期发抖音 / 小红书竖版主推 / 这是其他账号", 才考虑切回本 skill.

---

---

## ⚠️ 我的角色定位（最重要的一条）

**Claude 是素材搜集员，不是创意总监。**

用户两次明确（2026-04-10, 2026-04-16）："不要思考设计思路，你就找素材就行了"

**做**: 搜推特/文章对比/提炼观点/数据验证 → 输出"知识点列表 + 来源链接 + 可信度标注"
**不做**: 主动设计视频结构、叙事线、PPT 布局、教程角度、卖点排序、标题方向

只有用户**明确**说"帮我梳理叙事线/想标题/出角度"才出创意建议。

---

## 🎨 曲奇风格指南(开工前必读)

**入口**: `~/.claude/skills/竖版kepushipin/style_guide.md` (470 行,基于 11 个横版 + 2 个竖版项目实证分析)

读取 `style_guide.md` 获取曲奇 PPT 叙事风格、视觉构件、信息密度、台词风格、横版→竖版迁移轨迹的完整指南。

### 🚨 第 0 铁律(2026-04-26 起,优先级最高): 观众视角 + 视觉变奏

**视觉疲劳是核心敌人**(用户原话: "处理最多的就是这个")。

1. **观众视角 > 设计师视角** — 每页问"停 1-3 秒能看懂?", 不是"信息够全?"。≤30 字只是底线, 越少越好。
2. **台词承担信息** — PPT 文字是视觉锚 + 台词 trigger, 不是图文笔记。
3. **动画/图片 > 静态卡 > 整段文字** — 同样信息能用 SVG/动画/视频/typewriter 就别堆卡。
4. **layout 连续两页不能相同** — 3 卡横排连发 / 4 卡横排连发 = 视觉疲劳, 观众划走。每页换花样, layout 池见 `style_guide.md` 第 0 章。

### 三大铁律(配色/版式/片尾)
1. **配色锁死**: 米白底 `#F3EFE5` + 60px 网格 + 橙 `#E8652A` 单点高亮。不蓝不紫不绿(终端 mock 除外)。**封面也要网格**, 别漏。
2. **每页只让你看一件事**: 一句金句(≤12 字) + 一个视觉锚 + 1-3 张卡(描述合一行); 卡片字面 = TTS 念出来的台词预演; 单页 ≤30 字
3. **片尾永远同一张**: avatar 260×260 + "下期见" 6rem + "@your_handle" + 钩子句, 每期只换原作者

### 100% 必做(竖版独家或主用)
- **数字一律 Fira Code/JetBrains Mono 大字 + 橙色, 单位灰小字**(11 个项目无一例外)
- **`pill-dark` 黑底胶囊小标 + JetBrains Mono "01/12" 角标**(竖版每页右上)
- **`hi-orange` / `hi-yellow` 荧光高亮文字**(linear-gradient 仿马克笔划线)
- **`card-frame` 白底卡 + 一张橙底强调款**(`background:#FFE2C2; border-color:#E8652A`)
- **`code-mock` 终端伪窗口 + 红黄绿三圆点 + 文件名 caption**(教程类必用)
- **底部 380px 字幕安全区**(竖版硬规, 抖音 14% 余量)
- **AI 生图视频片尾末行**: "本片演示图均为 AI 生成 · 由 X 绘制"(2025-09-01 起强制)

### 三种视频骨架公式
- **教程类(deepseek-v4-ep1 范式)**: 封面 → 是啥 → 三步注册 → 接入(各端) → 比一比 → 能力(几条) → 翻车自救 → 片尾
- **科普/盘点类(九提示词范式)**: 封面 → 1/N 的 N 张图卡逐次展示(每页一图一段) → 片尾
- **日报类**: 竖版不做(仍用横版日报模板)

### 🎬 "成片感"备选路径(2026-05-13 起,加法不删法)

Slidev 骨子里是幻灯片,翻完十页全是"米白 + 网格 + 卡片"=PPT 味挥之不去。下面三个引擎是 Slidev 之外的"成片"接力,**只在特定段落替换,主体流程还是 Slidev**。

| 引擎 | 用在哪段 | 替换 Slidev 的哪种页 | 实测效果 |
|---|---|---|---|
| **HeyGen HyperFrames** | 钩子段(前 5-15s) | 封面页 + P1 痛点页 | 2026-05-06 实测 15s 钩子片跑通(memory `video_reference_hyperframes.md`) |
| **Seedance 2.0** | B-roll / 转场 / 概念实拍 | 中段"概念解释页"、产品场景空镜 | 写实风+无人露脸,应用视频已用 |
| **Remotion** | 数据可视化 / 数字 hero 段 | layout A(Hero number)、layout D(对比卡)、layout I(表格) | 2026-05-03 实测 70-75% 味(memory `video_reference_remotion_paperclip.md`) |

**判定流程**(每期开工前问自己):
1. 这期有没有"前 3 秒必须抓人"的钩子点? → 钩子 5-15s 走 HyperFrames,接 Slidev 主线
2. 有没有"实物/场景"概念需要画面支撑(Karpathy 在电脑前 / CLI 在跑)? → 中段插 Seedance 1-3s 空镜
3. 有没有"几个数字打反差"的页(便宜 90 倍 / 估值翻倍)? → 这一页换 Remotion 组件做数字动画,不堆 PPT 卡片
4. 都不需要 → 全 Slidev 流水线照旧(fallback)

**红线**(三个引擎都要遵守):
- 单页字数 ≤30 字 / 金句 ≤12 字 — Remotion 数据卡同样硬规
- TTS 规则(禁破折号 / 中英不留空格) — HyperFrames 数字人/真人口播也走 minimax `<YOUR_VOICE_ID>`
- 国内合规三层(`视频合规` skill) — Seedance 实拍片段如有产品 logo 走"教程视角"避软广
- HyperFrames 图像 overlay **顶部留空白** — 平台 UI + 主标遮挡,坑见 memory

**输出**: 三个引擎产出的片段都是单根 mp4,在 FCP 时间线里和 Slidev 录屏片段拼接,不破坏 FCPXML 流程。

### 横版 → 竖版 关键差异(已在 style_guide.md G.4)
- `term-box` → 重画为 `code-mock`
- 左右分栏 1.3fr 0.7fr → 全弃, 改上下堆叠
- 网格 32px → 60px(更稀)
- 角色插画 char_*.png → 暂未迁(竖版还没出现)
- `.slidev-layout::before` 水印 → 不用(顶 240px 危险区会遮)
- 主标 3rem → 6rem
- avatar 140 → 260, 字号成倍放大

详细组件清单 / 字号表 / 配色 / 进化轨迹见 `style_guide.md`.

---

## 🚨 选题铁律(写死, 不是建议)

### 两条规则一起生效

**规则 1 · 一定要追热点**:
- 每天扫热榜/推特/AI 博主 → 找当下最火的 AI 产品/概念/事件
- 热点 = **选品信号灯**, 告诉你"今天观众关心啥"
- 不追热点 = 自动没流量

**规则 2 · 产出必须是教程或科普**:
- ✅ **教程**(手把手操作演示: 怎么装/怎么用/几步做)
- ✅ **科普**(讲清一个概念/机制: 什么是 X / X 怎么工作)
- ❌ **纯播报**("今天 XX 发布了")
- ❌ **事件解读**("XX 融资说明了行业趋势")
- ❌ **个人观点/评论/八卦**

### 切入点转化模板

**不是热点不做, 是热点必须换个切入点做**:

| 热点 | ❌ 错误(播报) | ✅ 正确(教程/科普) |
|---|---|---|
| GPT Image 2 发布炸了 | "OpenAI 发了新模型" | 「GPT Image 2 九个好玩的提示词」(科普,本期) |
| Claude 开放中国 | "Anthropic 对中国用户开放" | 「Claude Code 三步装好」(教程) |
| Anthropic 融资 50 亿 | "Anthropic 值 500 亿了" | 「Claude 怎么用最省钱」(教程) |
| Kimi K2.6 发布 | "月之暗面又融资了" | 「Kimi K2.6 和 GPT-5 区别在哪」(科普) |
| Sora 2 上线 | "OpenAI 发新视频模型" | 「Sora 2 怎么注册怎么用」(教程) |
| Agent 赛道爆了 | "AI Agent 元年到了" | 「什么是 Agent / Agent 怎么干活」(科普) |
| ChatGPT 宕机 | "ChatGPT 又崩了" | ❌ 淘汰,没法转化 |
| Sam Altman 说 AGI 还要 5 年 | "Sam Altman 最新发言" | ❌ 淘汰,评论无法转化 |

### 核心判断

做之前问自己:**观众看完能不能立刻拿去用 / 能不能变聪明一点?**
- ✅ 能立刻拿去用 → 教程
- ✅ 听完变聪明 → 科普
- ❌ 看完只知道"有这么回事" → 不做

### 每次选题的处理

用户提"做个 XX 选题"时, Claude 先问自己:
1. 能不能转成**教程**?(手把手演示)
2. 能不能转成**科普**?(讲清一个机制)
3. 都不能 → 告诉用户"这个没法做教程/科普,建议换角度"

**三次铁实测**(2026-04-10 / 04-19 / 04-24)用户都说"账号只有教程/科普有流量"。第三次原话:"我的这两天视频都没流量,再次印证我的账号只能做教程这类的视频,**把这条记忆写死**"。

**纠错记录**: 上一版写成"新闻/热点全删"是错的。用户纠正:"新闻要追热点要追,是切入点变成了科普或者教程,而不是讲解热点本身"。

### 一票否决的话题（哪怕教程/科普类也不做）
- 大规模裁员叙事（就业焦虑）
- 中美科技对抗 / 芯片封锁 / 监管争议（地缘敏感）
- "AI 终结资本主义" 类（意识形态）
- 国内 AI 监管争议

判断标准:发到抖音/B 站会被限流或下架? 有疑虑就淘汰。

**2026-04-24 踩坑诞生**: 从 GPT Image 2 九提示词一期确立的流程。之前的 `kepushipin` skill 是横版（1920×1080），做竖版时照搬全错：画布尺寸、字号物理 px 算法、封面规则、FCPXML format 都跟横版不一样。

---

## 🧭 决策树 · 要不要用这个 skill

```
开始做视频
├─ 用户说发抖音/快手/小红书/视频号 → 竖版（本 skill）
├─ 用户说发 B 站/视频号横屏 → 横版（kepushipin skill）
├─ 两边都发 → 做两套（先竖版用本 skill，再横版重做用 kepushipin）
└─ 不清楚 → 主动问用户
```

参考视频风格（**2026-04-24 GPT Image 2 九提示词用过**）：
- 硅基生命贾克斯 56 秒科技播报风
- 米白底 + 黑色粗黑体 + 橙/红高亮
- 主内容占画面 55-70%，底部 20-30% 完全留白（字幕呼吸感）
- 每 1.5-3 秒一个信息点，硬切为主，无花哨特效

---

## 📐 Slidev 画布 · 和横版不同

### frontmatter 配置
```yaml
---
theme: default
title: xxx
aspectRatio: '9/16'
canvasWidth: 1080
---
```

### 关键区别（和横版对比）
| 项 | 横版 kepushipin | 竖版（本 skill） |
|---|---|---|
| aspectRatio | `'16/9'` 或不写(默认) | `'9/16'` |
| canvasWidth | `980`(默认) | `1080` |
| 实际画布 | 980×552 | **1080×1920** |
| scale 到 1920×1080 | ×1.96 | **×1（无 scale）** |
| 1rem 物理 px | 16×1.96=31.4 | **16（无 scale）** |

### 字号合规（**关键差异**）

竖版画布无 scale，**字号直接按物理 px 算**，不能再 ×1.96：

| 元素 | 物理 px 要求 | rem 值 |
|---|---|---|
| PPT 主标题 | ≥96 | **≥6rem** |
| 副标题 | ≥72 | ≥4.5rem |
| 正文/卡片 | ≥53 | **≥3.3rem** |
| 脚注/标签 | ≥27 | **≥1.7rem** |
| 英文小标 | ≥27 | ≥1.7rem |

**错误示例**（做横版的习惯值套到竖版）:
- 主标 3.3rem × 16 = 52.8px < 96 ❌
- 正文 1.75rem × 16 = 28px < 53 ❌

**正确值**:
- 主标 6rem = 96px ✓
- 正文 3.3rem = 52.8px (约 53) ✓

---

## 🎨 页面布局 · 参考原片比例

### 不能塞满整页

原片（硅基生命贾克斯）比例：
- 顶部 5-10% 只放小角标
- 中部 55-70% 主内容（图+大字+引文）
- 底部 20-30% **完全留白**（字幕安全区 + 呼吸感）

### 🚨 顶部三格 = 危险区（**2026-04-25 实测**）

竖版用户在抖音/小红书/视频号刷到时，**画面顶部前 180px 会被平台 UI 遮挡**（状态栏 / 顶部导航 / 主播昵称浮层）。

**硬规则**: 顶部 padding **≥240px**（三格 60px 网格 + 60px 余量），第一个内容元素（顶部胶囊 / 角标）从 **240px** 开始。

不是 80px，不是 100px — **240px 是底线**。

竖版 1080×1920 的推荐布局：
```
0 ─────────────  顶部 padding 240px ⚠️ 危险区
240 ─────────   顶部角标(NN/09 小 pill 等)
...             主内容区(可 position:absolute 或 flex column)
...               - 图: max-height 850-900
...               - 提示词卡: 自然高度
1540 ────────   ↕ 底部留白 380px (20%) · 给字幕+呼吸
1920 ─────────
```

### 每页元素极简
**每页只放 3 样东西**:
1. 右上 `NN / 09` 黑底金字数字标签
2. 主图（裸图无倾斜无圆角无阴影）
3. 📝 提示词小橙标签 + 纯文字说明

**不要加**（踩过坑）:
- ❌ 图的 `transform: rotate(-2deg)` + `box-shadow` + `border-radius` 三件套 → 塑料感
- ❌ 白底 + 橙标签 + 大阴影的"贴纸"式提示词卡 → 挤压感
- ❌ 重复的大字标题（如"微信聊天截图 / 手机拍摄感"）→ 信息冗余，直接删

### 单页字数硬上限（**关键**）
**单页文字 ≤ 30 字，主标金句 ≤ 12 字**。

视频画面停留 1-3 秒，文字密集观众读不完 = 无效信息。和图文笔记不一样（图文可以驻留细读，视频不行）。

- 每页一个核心信息（大数字 / 大金句 / 大视觉锚点 三选一不叠加）
- 辅助信息用图标 / SVG / 截图 / 数据卡片，不要写整段说明
- 背景叙述/解释全部转移到台词，PPT 上不留
- 写完自检: 数字数,超 30 直接砍

### 字幕安全区
底部 padding **≥380px** (20%)。竖版合规要求底部字幕安全区 ≥270px (≥14%)。380 给充足余量。

### 叙事顺序: 证据先行优于"是什么"主线

**短视频前 3 秒必须给观众"为什么我要看"的硬证据**,不要先讲"是什么"(那是 PPT/书籍逻辑)。

推荐顺序: **hook(冲击力图/金句) → 硬证据(数字/排名/对比) → 主体介绍 → 细节展开 → recap**。

预设主线"是什么 → 比之前 → 比国外 → 公司"只作选题阶段参考,真上 PPT 时按"观众心理顺序"重排。

### 🎬 钩子段成片化(2026-05-13 起,加法路径)

前 5-15s 是"PPT 味"最致命的位置 — Slidev 封面页再花哨也是"标题卡+pill+网格",观众一眼看穿是 PPT。

**升级方案**: 钩子段走 **HyperFrames**,接 Slidev 主线。

- 输入: 钩子文案(≤12 字金句) + 一张参考图(可选)
- 输出: 5-15s mp4,540×960 或 1080×1920,真人 / 数字人 / 动态画面三选一
- 实测窗口: 2026-05-06 codex 15s 钩子 v3 跑通,HTML→MP4 链路
- 必踩坑: 图像 overlay 会遮挡顶部 → **prompt 里强制留顶部 30% 空白**给主标
- TTS: 钩子段口播仍走 minimax `<YOUR_VOICE_ID>`,和后面 Slidev 段衔接无缝

**和 Slidev 钩子并存**: HyperFrames 钩子 mp4 在 FCP 时间线放 0:00-0:05/0:15,Slidev P2(是啥/痛点页) 接在后面 0:05+/0:15+。如果 HyperFrames 跑挂 → fallback 到 Slidev 封面页,不阻塞整期。

**详细规则见** memory `video_reference_hyperframes.md`。

---

## 🎨 米白格子风 · 基调样式（**2026-04-25 DeepSeek V4 Ep.1 沉淀,未来每期默认套这个**）

### 配色锁死

| 用途 | 颜色 | 备注 |
|---|---|---|
| 页面底色 | `#F3EFE5` | 米白(不是纯白,纯白伤眼且廉价) |
| 网格线 | `rgba(0,0,0,0.05)` | 60×60 网格,几乎透明 |
| 文字主色 | `#111` | 近黑(不用纯黑,降对比让眼睛舒服) |
| 灰文/副标 | `#6B7280` | 副信息/标签 |
| 强调橙 | `#E8652A` | 曲奇橙,大数字/重点 |
| 高亮黄底 | `#FFE67A` | `.hi-yellow` 划线 |
| 高亮橙底 | `#FFD8B5` | `.hi-orange` 划线 |
| 强调卡底 | `#FFE2C2` | 橙色重点卡背景 |
| 黑胶囊底 | `#1a1a1a` | `.pill-dark` |

### 全局 style 块(每期复制粘贴,只改不删)

```html
<style>
.page-bg {
  position: absolute;
  inset: 0;
  background: #F3EFE5;
  background-image:
    linear-gradient(rgba(0,0,0,0.05) 1px, transparent 1px),
    linear-gradient(90deg, rgba(0,0,0,0.05) 1px, transparent 1px);
  background-size: 60px 60px;
  color: #111;
}
.pill-dark { background:#1a1a1a; color:#fff; padding:14px 32px; border-radius:999px; font-size:1.9rem; font-weight:800; letter-spacing:0.05em; display:inline-flex; align-items:center; gap:12px; font-family:JetBrains Mono,monospace; }
.pill-small { background:#1a1a1a; color:#fff; padding:10px 22px; border-radius:999px; font-size:1.6rem; font-weight:800; display:inline-block; }
.hi-orange { background: linear-gradient(180deg, transparent 55%, #FFD8B5 55%, #FFD8B5 92%, transparent 92%); padding: 0 4px; color:#111; }
.hi-yellow { background: linear-gradient(180deg, transparent 55%, #FFE67A 55%, #FFE67A 92%, transparent 92%); padding: 0 4px; color:#111; }
.card-frame { background:#fff; border-radius:24px; border:1px solid rgba(0,0,0,0.12); box-shadow: 0 4px 0 rgba(0,0,0,0.06); overflow:hidden; }
</style>
```

### 每页骨架(顶格无缩进)

```html
<div class="page-bg" style="padding: 240px 70px 380px;">

<div style="display:flex;justify-content:center;gap:14px;align-items:center;">
<div class="pill-dark">① 章节名</div>
<div style="color:#6B7280;font-size:1.8rem;font-weight:800;font-family:JetBrains Mono,monospace;">01 / 09</div>
</div>

<div style="margin-top:80px;text-align:center;">
<div style="font-size:6.5rem;font-weight:900;line-height:1.1;color:#111;letter-spacing:-0.02em;">
金句一行<br/>
<span class="hi-orange">高亮一行</span>
</div>
</div>

<!-- 主内容区 -->

</div>
```

`240px / 70px / 380px` 三个 padding 是底线,**不要改小**(顶部平台 UI / 字幕安全区)。

### 高亮规则

- 一页**最多两条** `.hi-orange / .hi-yellow` 高亮线,多了等于没有
- 数字直接用 `color:#E8652A` 不加底色 — 数字本身就是焦点
- 橙黄不混用同一个词(选其一)

### 🚫 封面页底部不放"@your_handle · AI 练习生 / Ep.X 手册"署名行(**2026-04-25 用户明确**)

竖版第一页底部**禁止**写署名/期数行(类似 `@your_handle · AI 练习生` `保姆级手册 · Ep.1` 这种)。原因:
- 抖音/小红书底部 380px 是字幕安全区,这里画面被字幕盖死,字根本看不见
- 署名信息在封面图(cover_9x16.png)和片尾页都会出现,首页再放一次纯属冗余
- 看起来像企业 PPT 标题页,不像短视频

**首页只保留**: 顶部胶囊 + 大字金句 + 卡组(数据/卖点)。底部就是空白,留给字幕。

---

## 📦 竖版讲解组件菜单(从横版 kepushipin 移植 + 改竖向布局)

横版 ppt.md 有 15 种讲解模式,大部分是**左右分栏**(1.2fr / 0.8fr)。竖版 1080 宽放不下分栏,**全部要改成上下堆叠**。下面列竖版能用的 9 种,每种给改后的骨架。

### ① 身份证卡组(2×N 数据卡)

适合: 是什么 / 价格规格 / 一句话身份。每张卡一个维度,2 列 grid。

```html
<div style="margin-top:100px;display:grid;grid-template-columns:1fr 1fr;gap:28px;">
<div class="card-frame" style="padding:40px 36px;">
<div style="font-size:1.7rem;color:#6B7280;font-weight:700;">字段名</div>
<div style="margin-top:18px;font-size:3.6rem;font-weight:900;color:#111;">值</div>
<div style="margin-top:10px;font-size:1.6rem;color:#E8652A;font-weight:800;">补充</div>
</div>
<!-- 复制 3 次 → 4 张卡 -->
</div>
```

### ② 数字对比卡(V3 → V4 / 对手 → 我)

适合: 性能跃迁 / 价格对比 / 前后对比。一张大卡内放左中右(旧→新)。

```html
<div class="card-frame" style="padding:60px 50px;">
<div style="display:flex;align-items:center;justify-content:space-between;">
<div style="text-align:center;">
<div style="font-size:1.7rem;color:#6B7280;font-weight:800;">旧标</div>
<div style="font-size:4.5rem;font-weight:900;color:#111;">64K</div>
</div>
<div style="font-size:5rem;color:#E8652A;font-weight:900;">→</div>
<div style="text-align:center;">
<div style="font-size:1.7rem;color:#E8652A;font-weight:800;">新标</div>
<div style="font-size:5rem;font-weight:900;color:#E8652A;">1M</div>
</div>
</div>
<div style="margin-top:40px;text-align:center;font-size:2rem;font-weight:800;">底部一句话</div>
</div>
```

### ③ 价格对比双卡(竖排叠)

适合: 两个产品价格/规格对比。第二张卡用橙底强调"我们这个"。

```html
<div class="card-frame" style="padding:40px;">
<div style="display:flex;justify-content:space-between;align-items:center;">
<div>
<div style="font-size:1.6rem;color:#6B7280;font-weight:700;">对手名</div>
<div style="font-size:2.4rem;font-weight:900;margin-top:4px;">公司</div>
</div>
<div style="font-size:3.8rem;font-weight:900;">$25</div>
</div>
</div>

<div class="card-frame" style="padding:40px;background:#FFE2C2;border-color:#E8652A;">
<!-- 同结构,价格用 color:#E8652A -->
</div>
```

### ④ 双行型号卡(Pro / Flash 并列)

适合: 一个产品多个型号。每张卡 = 型号名 + 胶囊标签 + 两组数据并排。

```html
<div class="card-frame" style="padding:50px 44px;">
<div style="display:flex;align-items:baseline;gap:20px;">
<div style="font-size:3.8rem;font-weight:900;">V4-Pro</div>
<div class="pill-small">旗舰款</div>
</div>
<div style="margin-top:28px;display:flex;gap:60px;">
<div>
<div style="font-size:1.6rem;color:#6B7280;font-weight:700;">总参数</div>
<div style="font-size:3.4rem;font-weight:900;color:#E8652A;">1.6T</div>
</div>
<!-- 第二组数据 -->
</div>
</div>
```

### ⑤ 大图 + caption(原文截图/图片展示)

适合: 推特截图 / 文章截图 / 应用商店截图 / 官网截图。

```html
<div style="margin-top:80px;">
<div class="card-frame">
<img src="/screenshot.png" style="width:100%;display:block;" />
</div>
</div>

<div style="margin-top:40px;text-align:center;font-size:2rem;color:#111;font-weight:800;">
图片说明 · <span class="hi-yellow">关键词</span>
</div>
```

裸图加 `.card-frame` 包一层即可,**不加 rotate / shadow / 倾斜**(踩过坑,塑料感)。

### ⑥ 媒体 logo 墙(2×2 grid)

适合: "全网媒体跟进 / 各家都报了"。每格放品牌名 + 一行说明。

```html
<div style="margin-top:100px;display:grid;grid-template-columns:1fr 1fr;gap:30px;">
<div class="card-frame" style="padding:40px 30px;text-align:center;">
<div style="font-size:3rem;font-weight:900;color:#E8652A;">36氪</div>
<div style="margin-top:12px;font-size:1.5rem;color:#6B7280;font-weight:700;">首页头条</div>
</div>
<!-- 复制 3 次 -->
</div>
```

### ⑦ 操作按钮卡(就俩按钮 / 三档模式)

适合: 教用户操作 — UI 上有几个按钮 / 几种模式。每张卡 = emoji + 按钮名 + 标签 + 一句话。

```html
<div class="card-frame" style="padding:44px 40px;">
<div style="display:flex;align-items:center;gap:20px;">
<div style="font-size:3.6rem;">⚡</div>
<div style="font-size:3.4rem;font-weight:900;">Instant</div>
<div class="pill-small" style="margin-left:auto;">日常</div>
</div>
<div style="margin-top:22px;font-size:1.9rem;font-weight:800;">
聊天 · 写作 · <span class="hi-yellow">秒回</span>
</div>
</div>
```

### ⑧ 入口列表卡(网页 / App / 微信)

适合: "怎么开始用" — 列出所有入口。每张卡 = 胶囊 + 设备 + 关键路径(URL/搜索词)。

```html
<div class="card-frame" style="padding:40px;">
<div style="display:flex;align-items:center;gap:18px;">
<div class="pill-small">网页</div>
<div style="font-size:1.6rem;color:#6B7280;font-weight:700;">电脑 / 手机</div>
</div>
<div style="margin-top:22px;font-size:3.2rem;font-weight:900;font-family:JetBrains Mono,monospace;">chat.deepseek.com</div>
</div>
```

URL / 命令 / 配置值用 `font-family:JetBrains Mono`,和正文区分。

### ⑨ 下集预告列表(Ep.N 横排)

适合: 系列视频片尾 / 章节导览。第一项用橙底强调"明天/下一期",其余白底。

```html
<div class="card-frame" style="padding:30px 36px;background:#FFE2C2;border-color:#E8652A;display:flex;align-items:center;gap:24px;">
<div class="pill-small" style="background:#E8652A;">Ep.2</div>
<div style="font-size:2.4rem;font-weight:900;">写小红书文案</div>
<div style="margin-left:auto;font-size:1.5rem;color:#7C2D12;font-weight:800;">明天</div>
</div>

<div class="card-frame" style="padding:30px 36px;display:flex;align-items:center;gap:24px;">
<div class="pill-small">Ep.3</div>
<div style="font-size:2.4rem;font-weight:900;">读完 200 页 PDF</div>
</div>
```

### 🎬 数据可视化页升级到 Remotion(2026-05-13 起,加法)

模式 ②(数字对比卡 V3→V4)、③(价格对比)、④(双行型号) 这三种**全是 Slidev 静态卡** — 数字摆在那里,观众看 2 秒就完了,没节奏感。

**升级方案**: 单数字 hero / 双数字反差 / 时间轴推进 这类页改用 **Remotion 组件** 出 mp4 替换。

- 触发条件: 一页里有 ≥2 个待对比数字,或 1 个"震撼数字"独占视觉重量
- 输入: 数字 + 单位 + 标签(JSON 配置)
- 输出: 2-4s mp4,1080×1920,数字 count-up / 柱形涨落 / 时间轴划过 任选
- 实测窗口: 2026-05-03 回形针风 5/6 试 70-75% 味
- 弱项: 账本/CLI 细节"推近 zoom"做不来,这种仍走 Slidev `code-mock`

**视觉锚和 Slidev 一致**: 字体 Fira Code / JetBrains Mono,数字主色 `#E8652A`,单位灰小字 `#6B7280`,米白底 `#F3EFE5` + 60px 网格 — Remotion 组件按这套配色出,跟 Slidev 段无缝衔接,观众看不出引擎切换。

**详细规则见** memory `video_reference_remotion_paperclip.md`。

### 🎬 B-roll / 概念实拍走 Seedance(2026-05-13 起,加法)

科普类中段"讲清一个概念"页 — 比如解释"Agent 怎么干活"、"LLM 在跑啥",光靠 SVG 节点图 + 文字解释还是 PPT 味。

**升级方案**: 概念解释段插 1-3s **Seedance** 实拍 B-roll,写实风 + 无人露脸,只出场景/物件/屏幕特写。

- 触发条件: 概念太抽象,SVG/卡片图说不清;或者"实物质感"能加强可信度(CLI 在跑、数据在涨)
- 输入: 场景描述 prompt
- 输出: 1-3s mp4 实拍片段
- 红线: **无人露脸**(应用视频已验证模式),避免肖像权 + 不和"曲奇本人"混淆
- 国内合规: 实拍场景如出现产品 logo / UI,过 `视频合规` skill 三层审,改"教程视角"避软广

**和 Slidev 拼接**: B-roll 在 FCP 时间线插入概念解释段中部 1-3s,前后 Slidev 段做硬切。台词不中断,B-roll 段台词盖上去。

### 🔧 横版有但竖版要改造 / 暂不用

| 横版模式 | 竖版怎么办 |
|---|---|
| ⑦ 横版高亮(三列) | 改成竖排 ⑥ logo 墙 / 单图大图 ⑤ |
| ⑧ 代码展示(左代码右卡) | 改成上代码块下解读卡;字号 ≥40px |
| ⑩ 图文联动切换 | 改成 ⑤ 大图 + 下方 ⑥/⑦ 列表;不做 click 联动 |
| ⑪ 手把手教程 | 改成竖排序号圆+截图+卡片(每步占 1/3 屏) |
| ⑬ 动画 video | 直接可用,占中部 60-70% 高度 |
| ⑭ CSS 内联对比 | 改成竖向上下分屏(上 50% / 下 50%) |
| ① 插画讲解 / ④ 图标流程 | 改成竖排卡片 + emoji 头(参见 ⑦/⑧) |
| ⑨ 卡片流程 | 横排改竖排,箭头由 → 改成 ↓ |

### 🚨 移植铁律

1. **左右分栏 → 上下堆叠**(竖版 1080 宽,左右分栏每格 < 480px,字撑不开)
2. **gap 加大**(横版 16-24px / 竖版 28-36px,呼吸感)
3. **字号物理 px 计算**(横版 1rem≈31px / 竖版 1rem=16px,主标 6.5rem 起)
4. **safe area 雷区**(顶 240 / 底 380 — 主内容只能在中间 1300px 高度铺)
5. **每页 ≤30 字 / 金句 ≤12 字**(单页字数硬上限,见前文)

---

## 🛑 PPT 完成 → 必须停下让用户检查

`slides.md` 改完不要自作主张往下推进(台词/TTS/录屏)。流程:
1. 跑完 slidev build
2. 截图给用户看
3. **明确告诉用户哪些地方还是占位/上一期残留**(图、字幕等)
4. 用户检查通过 → 才进入 narration → tts → record → fcpxml → cover

2026-04-14 4.13 期日报踩过: 替换完 slides.md 文字就接着写台词,但 public/news_*.png 全是上期的,用户打开 slidev 觉得"还是昨天的"。

---

## 🎙 TTS 配置

`synthesize_minimax.py`:
- voice_id = `<YOUR_VOICE_ID>`
- speed = 1.25
- **vol = 7**（2026-04-24 起默认 vol 7，原 vol 6 偏低）
- model = speech-2.8-hd
- ffmpeg 后处理: highpass 80 + acompressor + loudnorm -16 LUFS

`PRONUNCIATION_DICT` 关键词:
```python
{
    "tone": [
        "GPT Image 2/(G P T Image two)",
        "GPT/(G P T)",
        "AI/(A I)",
        # 2026-04-26: hermes 默认会被 TTS 念成"爱马仕",必须强制英文音
        "hermes/(her mes)",
        "Hermes/(Her mes)",
    ]
}
```

台词注意（台词 md 在桌面，让用户改）:
- 数字中文化（九个/一九九五/两万）
- 中文引号"..."、"..." 会被读出，**能删就删**（P9 的"妈妈我爱你"去掉引号 TTS 读得更顺）
- 破折号 —— 绝对禁止（TTS 换气问题）
- 英文术语 前后保持空格（"AI 做的" 优于 "AI做的"）
- 总时长目标: 60-100 秒（抖音/小红书黄金区间），100+ 是"讲解型"上限

---

## 🎬 录屏 · Playwright 竖版

关键配置（`record_video.js`）:
```js
const W = 1080;
const H = 1920;

const ctx = await recBrowser.newContext({
  viewport: { width: W, height: H },
  recordVideo: { dir: OUT_DIR, size: { width: W, height: H } },
});

// ffmpeg crop 掉 4px 边框避免白边/黑边
execSync(`ffmpeg -ss ${trimStart} -i ${webmPath} -t ${targetDur} -vf "crop=in_w-4:in_h-4:2:2" -c:v libx264 -preset fast -crf 18 -r 30 -pix_fmt yuv420p -an ${mp4Path} -y`);
```

**不要做 scale**（横版要 `scale=1920:1080` 因为从小画布放大，竖版本来就是 1080×1920，不用 scale）。

导航用键盘 `ArrowRight`，不用 hash URL（hash 切换不一定触发重渲染）。

验证: 录完后 `ffprobe` 检查分辨率，预期 `1076×1916`（crop 4px 后）。

---

## 🎞 FCPXML · 竖版 format

`create_fcpxml.py` 的 format 元素**不要**写 `name="FFVideoFormatRateUndefined"`，FCP 不认：

```python
<format id="r1" frameDuration="100/3000s" width="1080" height="1920" colorSpace="1-1-1 (Rec. 709)" />
```

省略 name 属性 + 自定义 width/height，FCP 1.11 能接受。

踩过坑：用 `name="FFVideoFormatRateUndefined"` 导入 FCP 报 `遇到意外值 (format="r1": .../sequence[1]/@format)`。

---

## 🖼 封面规则（**最容易错的地方**）

### 一张通吃方案(竖版唯一做法, 用户 2026-04-26 当面纠正:别瞎搞 16x9/6x7)

**只出 1 张** `cover_9x16.png`, 1080×1920 画布:

```
y =    0 ┌─────────────┐  ← 顶部 240 px 黑边(抖音 9:16 全显示, 小红书 3:4 裁切外区)
     240 ├─────────────┤
         │             │
         │ 4:3 内容区   │  ← 1080×1440, 所有 pill/标题/卡片/钩子/@handle 都在这里
         │ (1080×1440) │
         │             │
    1680 ├─────────────┤
         │             │
    1920 └─────────────┘  ← 底部 240 px 黑边
```

**为啥这么做**:
- 抖音/快手 9:16: 显示整个 1080×1920, 黑边和内容都看见 — OK
- 小红书 3:4 (1080×1440 裁切): 自动从 y=240..1680 裁出, 拿到的就是中央 4:3 内容区 — OK
- 视频号 1:1 (1080×1080 裁切): 从 y=420..1500 居中裁切, 4:3 内容区上下各砍 180 — 主标 + 卡组刚好都在 — OK

**所以一张 PNG 通吃三平台**, 不需要做 16x9 / 6x7 / 3x4 单独版本.

### HTML 模板骨架
```html
<body style="width:1080px;height:1920px;background:#000;">
  <div class="content" style="position:absolute;top:240px;left:0;width:1080px;height:1440px;background:#0a0a0a;overflow:hidden;">
    <!-- pill (top:70 within content) -->
    <!-- title (top:210 within content) -->
    <!-- cards / image grid (top:800 within content) -->
    <!-- bottom-hook (bottom:160 within content) -->
    <!-- @your_handle footer (bottom:80 within content) -->
  </div>
</body>
```

### 渲染规则
- viewport 1080×1920, 截图 clip `{x:0,y:0,width:1080,height:1920}`
- **deviceScaleFactor 不要设 2** — 输出按 1x 1080×1920 PNG, 别 2x 4K 浪费
- 出图 ≈1.3-2.5 MB, 超过 4 MB 一定是 deviceScaleFactor 设错了

### 绝对不要做的事(每条都踩过)
- ❌ **做 16x9 横版封面** — 竖版项目根本不需要, 抖音/小红书/视频号都不要 16:9
- ❌ **做 6x7 / 3x4 单独 PNG** — 一张通吃就够, 多做是浪费
- ❌ **把内容铺满 1080×1920 全画布** — 视频号 1:1 裁切时主标会被切掉
- ❌ **把 4:3 内容区输出成 1080×1440 单独 PNG**(用户踩 4 次坑) — 必须保留上下黑边输出 1080×1920
- ❌ 用 `el.screenshot('.content')` 截内容区而不是全画布
- ❌ deviceScaleFactor: 2 — 输出会变成 2160×3840 不是标准 1x

### 🚨 封面文案改动 → 必须三处一致性 cross-check (2026-04-26 踩坑诞生)

**事故复盘**: 用户最后一刻把封面副标 "/ 三分钟教程 /" 改成 "/ 新手教程 /", 但台词第一句和 PPT 封面页内副标都是 "三分钟教你接好" / "三分钟学会"。**用户发完视频才发现钩子词对不上,封面说"新手教程",成片张口"三分钟"**。整个开场崩了。

**根因**: 我把封面改文案当成纯视觉装饰任务,没意识到"三分钟"是台词、PPT 内页、封面**三处共享的钩子契约**, 改一边必须三处一起改或回滚。

**硬规矩**: 任何时候用户改封面文案 / 加 tag / 改钩子词,**改完立刻跑下面 3 个 grep**:

```bash
PROJ=~/slidev-workspace/projects/{项目名}
NARRATION=~/Desktop/{项目名}_台词_{日期}.md

# 1. 把封面里出现的关键钩子词都列出来(数字/教程类型/产品名)
grep -oE '[一二三四五六七八九十]+[分秒][钟]?|[0-9]+[分秒][钟]?|新手|进阶|教程|实测|盘点|对比|入门' \
  $PROJ/public/cover-*.html | sort -u

# 2. 同样的 grep 跑台词
grep -oE '[一二三四五六七八九十]+[分秒][钟]?|[0-9]+[分秒][钟]?|新手|进阶|教程|实测|盘点|对比|入门' \
  $NARRATION | sort -u

# 3. 同样的 grep 跑 PPT 封面页(slides.md 前 100 行)
head -100 $PROJ/slides.md | grep -oE '[一二三四五六七八九十]+[分秒][钟]?|[0-9]+[分秒][钟]?|新手|进阶|教程|实测|盘点|对比|入门' | sort -u
```

**判定**: 三处输出的钩子词集合**必须一致**。出现"封面说新手教程 / 台词说三分钟"这种分歧 → **立刻报告用户,让用户拍板取一个版本,三处同步**, 千万别自己沉默把封面发出去。

更广义地说: **封面文案 ≡ 台词第一句 ≡ PPT 封面页主副标**, 这三个不一致就是事故。每次封面文案动了都要回头扫这三处。

---

## 📝 合规（每期必过）

1. **调用视频合规 skill**（`~/.claude/skills/视频合规/SKILL.md`）读"最高 15 条红线"+"违禁词大一统"+"陷阱词清单"
2. 台词写完 → grep 扫描:
   ```bash
   grep -nE '最.|第一|唯一|独家|绝对|100%|爆款|炸了|吊打|碾压|秒杀|必装|必看' 台词.txt
   grep -nE '体检|调理|免疫|养生|治疗|长出|恢复|安全|中招' 台词.txt
   grep -nE 'VPN|Twitter|YouTube|Telegram|翻墙|科学上网' 台词.txt
   ```
3. **派 general-purpose agent 做深度审查**（读视频合规 skill + 扫 slides.md 可见文字），输出到 `/tmp/compliance_audit.md`
4. **AI 生成内容明示**（2025-09-01 起四平台强制）:
   - 片尾画面: "本片演示图均为 AI 生成 · 由 XXX 绘制"
   - 发布时勾选"AI 生成内容"标识
5. 用户改完 PPT 里极限词/陷阱词后**再跑合规 agent 一遍**

### ⚠️ 抖音的两块独立规范(社区规范 ≠ 广告投放规范)

抖音发文助手返回**两个独立结果**:
1. **基本社区规范**: 危险/青少年/色情/诱导互动 等
2. **广告投放规范**: 广告法极限词/品牌推广特征/医疗保健/金融承诺

**社区规范全过 ≠ 能直接过审**。广告投放规范失败会触发**人工审核(约 5 分钟)**。

**盘点/推荐类视频(点 ≥3 个第三方产品名)开工前选一条路**:
- A 加"非广告 · 个人分享"免责声明(最省力)
- B 改"教程视角"("六个工具怎么用" 不是 "推荐用这六个")(最稳)
- C 改"避雷视角"("试过十个 只留这六个")
- D 减少点名密度(一条最多点 2-3 个产品)

本期 GPT Image 2 因为只讲"提示词"不点名厂商,不触发软广嫌疑。

---

## 🚨 三 Agent 事实核查(TTS 合成前必做)

**所有"可被证伪的陈述"必须派 agent 联网交叉验证**, 否则发出去会被观众骂。

**踩坑历史**:
- 2026-04-11 OpenClaw 视频说"五万 Skill" → 实际五千,被骂
- 2026-04-13 Hermes 教程说"Windows 原生能装" → 官方"不支持要 WSL2",有歧义被骂

### 必须验证的内容

- **所有数字**: GitHub star / 用户数 / token / 时长 / 价格 / 浏览量
- **支持/兼容性**: X 能不能在 Y 上跑、是否官方支持
- **官方态度**: 推荐方式、弃用功能、版本差异
- **术语归属**: 某功能是 A 产品还是 B 产品(上次的 200 模型是 Hermes 还是 OpenRouter 的)
- **时间表述**: "最近"、"刚发布"、"三年前"

### 强制流程(台词定稿 → TTS 合成前)

```
用户:"台词定稿了"
Claude:
  1. 先把台词里的可证伪陈述列出来
  2. 并行派 3 agent:
     · Agent 1 事实核查 (Sonnet 联网) → ✅/❌/⚠️
     · Agent 2 歧义检查 (Sonnet) → 字面对但歧义?
     · Agent 3 小白验证 (Haiku) → 装假完全不懂能跟上吗?
  3. 三个 agent 任一报红 → 改完再过一轮
  4. 全绿才能跑 TTS
```

**核心原则: 宁愿慢一天, 不能让观众抓到一次错。**

---

## 🎯 片尾页（固定模板，不设计）

参考 memory `video_reference_outro_template.md`。竖版 1080×1920 下字号要放大:

```html
<div style="position: absolute; inset: 0; display: flex; flex-direction: column; align-items: center; justify-content: center; padding-bottom: 380px; gap: 0;">
<img src="/avatar.jpg" style="width: 260px; height: 260px; margin-bottom: 50px; border-radius: 50%; object-fit: cover; box-shadow: 0 14px 40px rgba(0,0,0,0.15);" />
<div style="font-size: 6rem; font-weight: 900; color: #111827; margin-bottom: 40px; letter-spacing: -0.02em;">下期见</div>
<div style="font-size: 2rem; color: #6B7280; margin-bottom: 20px; font-weight: 700;">
{本期钩子} · 丢评论区 · <span style="color: #E8652A; font-weight: 900;">@your_handle</span>
</div>
<div style="font-size: 1.7rem; color: #9CA3AF; font-weight: 600;">
本片演示图均为 AI 生成 · 由 {产品名} 绘制
</div>
</div>
```

**每期只改两处**: `{本期钩子}` 和 `{产品名}`。其他不动。

TTS 读的固定台词（不是画面字）: "我是曲奇，一个 AI 练习生，让我们一起记录 AI 时代的个人进化。"

---

## 📦 一条龙流水线（用户说"输出 fcp 全套"）

按顺序执行，出错就停下报告（不跳不停）:

1. **读最新台词** (`~/Desktop/{项目名}_台词_{日期}.md`)
2. **改 synthesize_minimax.py** segments 数组 + vol=7 + pronunciation_dict
3. **清空 audio_segments** + `python3 synthesize_minimax.py`
4. **改 record_video.js** SEGMENTS 数组 + W=1080 H=1920 + crop 不 scale
5. **`npx slidev build --base /`** + 重启 SPA server
6. **`node record_video.js`** 检查每段 Y>150 无黑屏
7. **改 create_fcpxml.py** SEGMENT_IDS + W=1080 H=1920 + format 省略 name
8. **`python3 create_fcpxml.py`** → `~/Desktop/{项目名}_{日期}.fcpxml`
9. **封面 1080×1920 + 3:4 内容区居中** → `~/Desktop/cover_9x16.png`
10. **纯台词 txt**（按标点切行给剪映）→ `~/Desktop/{项目名}_{日期}_纯台词.txt`
11. **发布信息 md**（标题 3-5 候选 + 简介 + 话题 + 合规自检）→ `~/Desktop/{项目名}_{日期}_发布信息.md`
12. **归档** `~/slidev-workspace/archives/{项目名}_{日期}/` 包含 slides.md / synthesize_minimax.py / record_video.js / create_fcpxml.py / audio_segments / public/封面 HTML / public/image2_prompts / 桌面 5 件交付物的副本

**验证**: `du -sh archives/{项目名}_{日期}/` 应 >30MB（有 audio_segments + public image 堆叠）。

---

## 🚨 桌面交付清单（竖版简化）

和横版的 3 封面不一样，竖版**一张封面通吃**:

| # | 文件 | 用途 |
|---|---|---|
| 1 | `{项目名}_{日期}.fcpxml` | FCP 打开做最终剪辑 |
| 2 | `cover_9x16.png` | 一张通吃: 1080×1920, 内容塞中心 4:3 区(1080×1440), 上下各 240 黑边 |
| 3 | `{项目名}_{日期}_纯台词.txt` | 剪映字幕自动生成 |
| 4 | `{项目名}_{日期}_发布信息.md` | 标题/简介/话题/AI 标识 |

不做 3x4 独立封面，也不做 16x9（这期只发竖版平台）。

### 剪映字幕 txt 格式硬规则

`_纯台词.txt` 不是简单的台词文档,是**剪映文稿匹配工具的输入**。按下面格式产出:

1. **无元数据**: 不加标题/段落说明/ID/分隔线 — 整文件就是台词本身
2. **按标点切行(2026-04-15 起硬化)**: 按 `, , 。` 三个标点切, **每个标点一行**, 标点保留行尾
   ```python
   parts = re.split(r'([,，。])', seg['text'])
   ```
3. **去问号感叹号**: 所有 `？！` 替换成 `。`(剪映匹配时这些干扰字幕显示)
4. **冒号 `：` → 逗号**
5. **保留**: `,` `。` `、` 中文数字 / 英文术语 / 中英之间空格
6. 体量参考: 科普 11 段 → 约 60-90 行

---

## 🎨 封面用深色款(实测 2-3× 流量差)

封面**一律深色底(近黑) + 橙色发光大字 + 橙胶囊小标签 + 三段式副标题**。**不出浅色版本**让用户选。

实测对比(2026-04-19 同一账号):
- 深色款:「免费预测市场未来」18,033 / 「Claude 防封号指南」23,170
- 浅色款:「Claude Code 新手入门」11,434 / 「AI Agent 创业没戏了」6,476

深色款浏览量 **2-3 倍**于浅色,浅色款持续拉胯。配色锁死:
- 背景 `#0a0a0a`(近黑)
- 主色 `#E8652A`(曲奇橙)
- 强调 `#FFD700`(金黄)
- 大字带阴影 `text-shadow: 0 8px 0 #000, 0 14px 36px rgba(0,0,0,0.8)`

---

## 🎞 FCP 末尾黑屏诊断(30 秒套路)

如果发现 FCP 时间线**每个 clip 末尾纯黑**, 不要先怀疑录屏内容(那都是对的), **先比 mp4 vs audio 长度差**:

```bash
cd recording/{项目名}_{日期}
for mp4 in *.mp4; do
  v=$(ffprobe -v error -show_entries format=duration -of csv=p=0 "$mp4")
  a=$(ffprobe -v error -show_entries format=duration -of csv=p=0 "../../audio_segments/${mp4%.mp4}.wav")
  d=$(echo "$v - $a" | bc)
  echo "$mp4: video=${v}s audio=${a}s diff=${d}s"
done
```

如果 `diff < 1.5s` → 这就是问题(FCPXML 要求 mp4 ≥ audio + 1.17s)。

**5 秒修复**(不重录, ffmpeg tpad 静帧延长):
```bash
for mp4 in [0-9]*.mp4; do
  ffmpeg -i "$mp4" -vf "tpad=stop_mode=clone:stop_duration=1.7" \
    -c:v libx264 -preset fast -crf 18 -r 30 -pix_fmt yuv420p -an "_$mp4" -y -loglevel error
  mv "_$mp4" "$mp4"
done
python3 create_fcpxml.py  # 重新生成
```

**永久修复**: 本 skill 的 `record_video.js` 已经设了 `TAIL_PAD=3.0` + `targetDur = audio + 1.7`,理论上不会出。但每期录完后建议跑一次诊断脚本确认。

---

## 🧨 已踩坑（别再犯）

### 坑 1 · 画布尺寸（**4 次栽**）
做竖版视频的封面时，不要输出成 1080×1440 / 926×1080 这种独立尺寸。画布永远是 1080×1920，内容居中 + 上下黑边。详见 `video_feedback_cover_full_canvas.md`。

### 坑 2 · 字号硬套横版 rem 值
横版 1rem=31px 物理（×1.96 scale），竖版 1rem=16px 物理（无 scale）。主标 3.3rem 在横版 = 103px ✓，在竖版 = 53px ❌（不够 96）。竖版主标至少 **6rem**。

### 坑 3 · FCPXML format name
竖版不要写 `name="FFVideoFormatRateUndefined"`，FCP 不识别报错。省略 name 属性即可。

### 坑 4 · slidev 预览页码切换
hash URL `/#/N/0` 不一定触发重渲染，录屏/截图用键盘 `ArrowRight` 代替。

### 坑 5 · slidev markdown 缩进陷阱
HTML 嵌套时每层缩进 4+ 空格会被 markdown-it 识别成代码块。**每行顶格写**，不要缩进。

### 坑 6 · 图的"塑料感"
图加 rotate + shadow + radius + 白底卡片四件套 = 塑料感。裸图无装饰反而大气。提示词也去掉卡片用纯文字 caption。

### 坑 7 · 片尾"产出"渲染成"楼梯"
浏览器缓存导致。改词 + 硬刷解决。以后选字避开罕见词组合。

### 坑 8 · 中文文件名 URL 访问
SPA server 对中文 URL 路径解析有问题，封面 HTML 文件名用**纯英文**（`cover-9x16-3x4.html` 不是 `cover-九提示词-9x16.html`）。

---

## 📚 相关文件

- **曲奇风格指南**: `~/.claude/skills/竖版kepushipin/style_guide.md`(开工前必读, 13 项目实证)
- 合规 skill: `~/.claude/skills/视频合规/SKILL.md`
- 横版 skill: `~/.claude/skills/kepushipin/SKILL.md`
- 片尾模板 memory: `video_reference_outro_template.md`
- 封面画布 memory: `video_feedback_cover_full_canvas.md`
- 标题 skill: `~/.claude/skills/标题skill/`
- TTS 配置 memory: `video_reference_minimax_tts.md`

## 📜 参考样本

- `~/slidev-workspace/archives/九提示词_20260424/` — 首次完成的竖版项目归档，可照搬所有脚本/配置
- `/tmp/ref_video_analysis/REPORT.md` — 硅基生命贾克斯竖版科技播报风格拆解

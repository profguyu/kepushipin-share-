# 曲奇 PPT 风格指南

研究范围: 横版 11 个项目 + 竖版 2 个项目, 时间窗 2026-04-11 ~ 2026-04-26.
所有引用都标注了源文件相对路径 + 关键行号. 报告目的: 下次开工照着这份指南就能"自动对齐曲奇喜好",不用每次重新摸索.

---

## 🚨 第 0 章 · 观众视角 + 视觉变奏(2026-04-26 用户深度反馈,优先级 > 其他所有规则)

**用户原话**: "我希望你能从观众的角度去看这些内容,**视觉疲劳应该就是我处理最多的东西了**。内容多少没关系的,很多东西不用字来表达,也可以用台词去表明的,最主要的是视觉上能看懂你在说什么,**最好是动画图片这类**"

### 四条铁律(高于本指南的"三大铁律")

1. **观众视角 > 设计师视角**: 做每一页前问"观众停 1-3 秒能看懂吗",不是"信息够不够全"。≤30 字 / ≤12 字金句 只是底线,越少越好。
2. **台词承担信息**: PPT 文字是视觉锚 + 台词 trigger,不是图文笔记。详细解释靠语音,画面只需"台词念到哪里画面在那里支撑"。
3. **动画/图片 > 静态卡 > 整段文字**: 同样信息能用 SVG 节点图/真截图/视频/产品 mock 表达就别堆字。**注意**: "动画"指**内容本身有动态**(graph view / 视频 / SVG flow), **不是**元素入场动画(fadeUp / typewriter / staggered fade-in)。元素级 entrance 用户明确**不要**(2026-04-26 澄清),换页效果只用 slidev 原生 `transition: slide-left`。
4. **layout 连续两页不能相同**: 视频是序列,3 卡横排连发 / 4 卡横排连发 = 视觉疲劳。每页换花样,观众脑子才不打哈欠。

### Layout 多样性池(每页选时和上一页不同)

| 代号 | layout | 视觉重量 | 何时用 |
|---|---|---|---|
| A | Hero number 大字单焦点 | 轻 | 关键数字独占一页 |
| B | 3 卡横排 | 中 | 三个并列要点 |
| C | 4 卡横排 | 重(尽量避免) | 多维度对比 |
| D | 2 卡左右对比 | 中 | 反差/前后对比 |
| E | Timeline 时间轴 | 中 | 演化/事件序列 |
| F | Flow 节点流图(SVG) | 中 | 流程/生命周期 |
| G | Terminal mock + typewriter 动画 | 中 | CLI 演示 |
| H | Chat mock + 渐入气泡 | 中 | 对话场景 |
| I | 表格对比 | 重 | 多维度数据 |
| J | Bullet 编号小球 | 重(cheatsheet) | 收尾速查 |
| K | 角色插画 + 副文 | 轻 | 教程开篇 |
| L | 文件 tree 视觉 | 中 | 目录结构 |
| M | 等式三段式 A+B=C | 中 | 公式/范式 |
| N | 大图/截图独占 | 轻 | 视觉震撼 |
| O | 视频/GIF 嵌入 | 轻 | 动态展示 |

**视觉重量分布**: 一个视频里"轻"和"中"页至少各占 30%,"重"页(C/I/J) 不连续超过 2 页。

### PPT 完成前必跑自检(在下面 H 章自检之前先过这步)

- [ ] 把 N 页的 layout 列代号(B/C/G/...) → 有连续两页相同? 改其中一页
- [ ] "重"页(C/I/J)总数 ≤ 3 页?
- [ ] 卡组占比 < 50%? 其他用 动画/图/SVG/数字 hero?
- [ ] 文字超 30 字的页 → 砍, 转台词
- [ ] 每页停 3 秒能不能看出"讲啥"? 不能 → 重做
- [ ] 封面/内容页/片尾的网格背景一致? 网格不能漏(包括封面)
- [ ] terminal mock 有 typewriter 动画? chat mock 有渐入? 静态终端 = 浪费

### 反例 → 修复方向

| 反例(视觉疲劳) | 修复 |
|---|---|
| 3 卡横排连发 3 页(2026-04-26 Karpathy ep1 P2/P3/P4 踩) | 中间换 Timeline(E) / Flow(F) / Hero number(A) |
| 4 卡 + 对比条信息过载(同期 P8/P9) | 拆 2 页 或 SVG 堆叠图 |
| 静态终端只显示文字(同期 P6) | 加 typewriter line-by-line 动画 |
| 概念解释靠文字段落 | 改 SVG 概念图 + 一行金句 |
| 封面忘网格(同期 P1 踩) | 跟内容页用同样的 32px 网格(横)或 60px(竖) |

---

## TLDR (200 字内)

**骨架公式**: 封面金句钩子 → 痛点/反差/危害(2-4 张)→ 主体能力/步骤(每页一动作或一卡组)→ "翻车自救/红线"提醒页 → cheatsheet 速查 → 标准片尾.

**三大铁律**:
1. **米白底 #F7F7F5 + 32-60px 网格 + 橙 #E8652A 单点高亮**, 配色锁死, 不发挥.
2. **每页只让你看一件事** — 一句金句 + 一个视觉锚 + 1-3 张"逐次高亮"卡, 卡片描述合一行,主标 ≥3rem 横版/ ≥6rem 竖版.
3. **片尾永远是同一张**: avatar + "下期见" + "@your_handle" + "内容整理自 X · 侵删" — 每期只换原作者名字,不重新设计.

**100% 会做的动作**: ① 封面+片尾用固定模板 ② 用 `card-spotlight + card-focus/card-dim` 控制逐次高亮 ③ 每个内容页顶部一个 `xx · CHAPTER` 橙色 letter-spacing 大写小标 ④ 数字用 Fira Code 大字+橙色 ⑤ 终端伪 mock 用三色圆点+暗背景 ⑥ 字幕安全区底部 padding ≥120px(横)/≥380px(竖).

---

## A. 叙事结构 (narrative structure)

### A.1 开篇 hook 风格(五种模式)

曲奇的封面**从不是纯标题卡**, 永远是"标题 + 钩子元素". 五种模式按出现频次排序:

**① 标题双行配色对比(最常用)**
- `archives/Hermes教程_final_20260413/slides.md:44-46` — 黑字 "Hermes Agent" + 橙字 "保姆级安装教程"
- `archives/OpenClaw六命令_20260417/slides.md:42-44` — 黑 "龙虾烧 token 太猛" + 橙 "六招省下来"
- `archives/Hermes_Win教程_20260416/slides.md:43-45` — 同上模板
- 模板特征: 上行黑底色字交代主体, 下行橙色字交代"承诺/钩子"

**② 角色插画 + 焦虑表情(教程/上手类)**
- `archives/Hermes_Win教程_20260416/slides.md:50` — `char_win_confused.png` 困惑小人
- `archives/OpenClaw六命令_20260417/slides.md:47` — `char_lobster_ctx_full.png` 龙虾烧钱
- `archives/Hermes教程_final_20260413/slides.md:49-51` — clicks 切换"折腾不动了 → 杀疯了" 反转

**③ 真图打脸(科普/反差类)**
- `archives/AI假图_20260423/slides.md:60-82` — 顶部红色 "⚠️ 注意 · 2026.04.22" pill, 两张红框假图并列, 黑底浏览数字 "1.2M 浏览 · 4.8K 赞"
- `archives/Web3日报0418_20260419/slides.md:18-35` — 7 个泡泡图浮现+主标卡片悬浮 (日报独有)

**④ 历史性时刻 + 卡片+大字(产品发布)**
- `archives/Kimi_K2.6_20260421/slides.md:39-57` — 左推卡 + 右"国产 AI 历史性的时刻" 大字
- `archives/Opus4.7实测_20260418/slides.md:51-63` — 左大字"能力增强 / 满嘴黑话"+ 右沉默 IP 角色

**⑤ 9 图拼贴(科普盘点/数量感)**
- `archives/九提示词_20260424/slides.md:36-61` — 顶部黑底金字 pill "🔥 GPT Image 2 · 深度实测" + 大字标题 + 9 张方图 grid 3x3
- `projects/deepseek-v4-ep1/slides.md:56-85` — pill + 三段式"发布日期/网页/国内"小卡组

**通用规律**:
- **所有封面都有一个橙色或黑色 pill 小标** — 注明分类("AI 科普 · 新手入门" / "AI 工具对比" / "⚠️ 注意 · 日期")
- **从来不出现"曲奇的频道"自我介绍** — 直接进主题
- **不留白** — 顶/底部两边的视觉锚点必不可少

### A.2 主体推进顺序

按视频类型分三种叙事线:

**1) 教程类(Hermes教程, Hermes_Win教程, OpenClaw六命令, deepseek-v4-ep1)**
固定顺序:
```
封面 → 准备/前置(可选) → 安装步骤(平台分流) → 配置/选项 → 能力展示(几条) → 翻车自救/报错查表 → cheatsheet
```
- `archives/Hermes教程_final_20260413/slides.md` Page 1→2(准备)→3(Win 装)→4(Mac 装)→5(脚本细节)→6(模型方案)→...→cheatsheet
- `archives/OpenClaw六命令_20260417/slides.md` Page 1→2(四个坏习惯)→3-8(六个命令逐个)→cheatsheet
- `projects/deepseek-v4-ep1/slides.md` Page 1→2(是啥)→3-5(三步注册)→6-7(接入)→8-11(四个能力)→12(翻车自救)→片尾

**2) 科普/盘点类(AI假图, OpenClaw六Skill, Kimi_K2.6, Opus4.7实测)**
```
封面 → 痛点/打脸 → 主角登场 → 能力 1 / 2 / 3 ... → 红线/限制/雷区 → 三招方法/cheatsheet → 片尾
```
- `archives/AI假图_20260423/slides.md` Page 1(假图打脸)→2(继续打脸)→3(主角)→4-7(四个能力)→9(三红线)→10(三招)
- `archives/Opus4.7实测_20260418/slides.md` 同样架构 五升级+三雷区+决策表

**3) 日报类(Web3日报)**
```
封面(泡泡导航)→ 1/N · 2/N · 3/N ... 七快报 → 一张趋势图(可选) → 片尾
```
全是同一个左图右文卡的模板循环,无 click 高亮,纯翻页推进:
- `archives/Web3日报0418_20260419/slides.md:39-200` — 七连"快报 N/7"页, 同一个 `1.2fr 0.8fr` grid

### A.3 结尾 CTA(片尾页) — **100% 固定模板**

横版片尾(每期一字不改,只换"原作者"):
```
avatar.jpg (140x140) → "下期见" 3rem 黑字 → "有问题丢评论区 · @your_handle" 1rem → "内容整理自 X · 侵删" 0.8rem
```
出处:
- `archives/AI假图_20260423/slides.md:493-503`
- `archives/Hermes进阶版_20260422/slides.md:658-668`
- `archives/OpenClaw六Skill_20260412/slides.md:174-178`

竖版片尾(同模板, 字号成倍放大):
- `projects/deepseek-v4-ep1/slides.md:619-628` — avatar 260x260, "下期见" 6rem, kicker 2rem
- `archives/九提示词_20260424/slides.md:248-258` — 末行换成"本片演示图均为 AI 生成 · 由 GPT Image 2 绘制"(AI 内容标识合规)

**钩子句变化**(片尾倒数第二行的"丢评论区"前缀, 每期定制):
- AI假图: "有问题丢评论区"
- 九提示词: "想抄哪条提示词 · 丢评论区"
- deepseek-v4-ep1: "你给 V4 提了什么问题 · 丢评论区"
- Hermes 进阶版: "有问题丢评论区"
- OpenClaw六Skill: "有问题丢评论区 · OpenClaw 六个 skill 实测"

模式: **"动词 + 内容主语 · 丢评论区 · @your_handle"**, 把当期话题做成开放问题反向勾对话.

### A.4 节奏控制

横版每期页数(数据):
| 项目 | 总页 | 平均每页停留 | 类型 |
|---|---|---|---|
| AI假图 | 11 | ~6-8s | 科普 |
| Hermes教程_final | 12 | ~8-12s | 教程 |
| Hermes对比 | 8 | ~10-12s | 测评 |
| Hermes进阶版 | 17 | ~8s | 进阶教程 |
| Kimi_K2.6 | 13 | ~10-15s | 产品深度 |
| OpenClaw六命令 | 10 | ~10s | 教程 |
| OpenClaw六Skill | 10 | ~12s | 盘点 |
| Opus4.7实测 | 14 | ~12s | 实测 |
| Web3日报 | 9-11 | ~10s | 日报 |

竖版页数:
- 九提示词: 11 (10 内容 + 1 片尾)
- deepseek-v4-ep1: 14 (12 内容编号 + 1 封面 + 1 片尾)

**信息密度策略**:
- 横版 PPT 单页字数 ≤60 字, 竖版 ≤30 字, 主标 ≤12 字 (来自 `视频合规` skill 硬规范)
- 每页一个核心信息, 不堆叠
- "卡片描述尽量合成一行(用顿号连接)"出现在多处(`OpenClaw六命令` 卡片 `档切` / `效果` / `症状` 都是一行)

### A.5 教程类 vs 科普类 vs 日报类 叙事差异

| 维度 | 教程类 | 科普/盘点类 | 日报类 |
|---|---|---|---|
| 主角出场 | P3 之前 | P3-4 | 不出场,泡泡图代替 |
| 安装步骤 | 必有,放前 1/3 | 不写 | 不写 |
| 翻车页 | 必有 P12+ | 转化成"红线/雷区" | 不写 |
| cheatsheet | 必有最后 | 偶尔 | 不写 |
| clicks 数 | 中(每个步骤 2-3 click) | 高(每张能力卡 2-3 click) | 0(纯翻页) |
| 卡片网格 | 1.3fr 0.7fr | 1.25fr 0.75fr | 1.2fr 0.8fr |
| pill 用法 | 步骤序号"步骤·01" | 能力序号"能力 01·xx" | "快报"+ "1/7" |

---

## B. 页面构件偏好 (recurring components)

下面是曲奇反复使用的"组件目录". 出现频次按 ★(罕见) ~ ★★★★★(每期都有) 标注.

### B.1 [pill-dark / pill-small] 黑底胶囊小标 — ★★★★★(竖版每期)

竖版主用,横版偶用. 用作"章节序号 + 章节名".
- 实例: `projects/deepseek-v4-ep1/slides.md:23` — `.pill-dark { background:#1a1a1a; color:#fff; padding:14px 32px; border-radius:999px; font-size:1.9rem; ...font-family:JetBrains Mono,monospace; }`
- 用法: `<div class="pill-dark">① 是啥</div>` (`projects/deepseek-v4-ep1/slides.md:95`)
- 横版变体: 用橙色 letter-spacing 文字代替, 见 `archives/Hermes进阶版_20260422/slides.md:114` "01 · HOOKS"

### B.2 [hi-orange / hi-yellow] 荧光高亮文字背景 — ★★★★★(竖版每期, 横版常用)

竖版核心高亮工具, 半透明 linear-gradient 仿马克笔划线.
- 定义: `projects/deepseek-v4-ep1/slides.md:25-26`
  ```css
  .hi-orange { background: linear-gradient(180deg, transparent 55%, #FFD8B5 55%, #FFD8B5 92%, transparent 92%); }
  .hi-yellow { background: linear-gradient(180deg, transparent 55%, #FFE67A 55%, ...); }
  ```
- 实例: `projects/deepseek-v4-ep1/slides.md:65` `<span class="hi-orange">龙虾 Hermes 接入教程</span>`
- 实例: `archives/九提示词_20260424/slides.md:43-44` `分享 <span style="background: linear-gradient(180deg, transparent 60%, #FFE9D9 60%);">GPT Image 2</span>`
- 横版做法: 直接 `<span style="color: #E8652A;">` 改字色,不背景 — 见 `archives/AI假图_20260423/slides.md:93` "<span style="color: #E8652A;">AI 生成</span>"

### B.3 [card-frame] 白底卡 — ★★★★★(竖版每期)

竖版主要卡容器, 白底圆角无重阴影.
- 定义: `projects/deepseek-v4-ep1/slides.md:27` `.card-frame { background:#fff; border-radius:24px; border:1px solid rgba(0,0,0,0.12); box-shadow: 0 4px 0 rgba(0,0,0,0.06); }`
- 强调款 `.card-frame ... background:#FFE2C2; border-color:#E8652A` — 用作"重点卡"(同色但浅橙)
- 实例: `projects/deepseek-v4-ep1/slides.md:127` 第四张特性卡用强调款

### B.4 [card-spotlight + card-focus + card-dim] 多卡逐次高亮系统 — ★★★★★(横版每期)

曲奇横版**所有内容页**几乎都用这个系统驱动 click 推进.
- CSS 在 `theme.css` (推断), 实际用法: `archives/AI假图_20260423/slides.md:216` `<div :class="$clicks >= 1 ? 'card card-spotlight card-focus' : 'card card-spotlight card-dim'">...`
- 三态: 默认正常 / focus(放大+橙边框) / dim(透明 0.35 + 缩小)
- 触发: `$clicks === N` 单卡聚焦, `$clicks >= 2` 累积聚焦, `$clicks > 0 && $clicks !== N` dim
- 出现频次: 11 个横版项目里 9 个用,日报系列不用

### B.5 [code-mock / term-box] 代码块伪终端 — ★★★★★(教程类必用)

仿 macOS 红黄绿三色圆点终端窗口.
- 横版定义在 `theme.css` 里, 实例 `archives/OpenClaw六命令_20260417/slides.md:99-100`:
  ```html
  <div class="term-box">
  <div class="term-dots"><div class="term-dot term-dot-r"></div><div class="term-dot term-dot-y"></div><div class="term-dot term-dot-g"></div><span ...>openclaw — /context</span></div>
  ```
- 配色锁死: dot-r=红 / dot-y=黄 / dot-g=绿; 终端字 #E0E0E0 / 提示符 黄 / 命令橙 / 输出白 / 错误红
- 竖版重做: `projects/deepseek-v4-ep1/slides.md:31` `.code-mock { background:#1a1a1a; padding:34px 38px; font-size:1.8rem; box-shadow:0 8px 0 rgba(0,0,0,0.08); }`
- 用色规范: user=橙 #FFB266 / ai=绿 #7FE7C4 / thinking=灰 / attach=蓝 — 见 `projects/deepseek-v4-ep1/slides.md:39-43`
- 出现位置: 教程页(命令展示)、能力演示页(对话场景)

### B.6 [chat-mock] 对话气泡仿真 — ★★(进阶教程偶用)

- 实例: `archives/Hermes对比_20260412/slides.md:117-122` `cmp-msg-user / cmp-msg-ai` 上下交替气泡
- 不太常用,因为 chat 本身可控性差,曲奇更喜欢用 code-mock

### B.7 [prompt-box] 提示词卡 — ★★(竖版独家, 九提示词起)

橙色背景 + JetBrains Mono 字 + 长形矩形.
- 定义: `projects/deepseek-v4-ep1/slides.md:30` `.prompt-box { background:#FFE2C2; padding:18px 22px; border-radius:14px; font-size:1.7rem; color:#7C2D12; ...font-family:JetBrains Mono,monospace; }`
- 实战用法: `archives/九提示词_20260424/slides.md:77-80` 是把 prompt-box 改成"📝 提示词"橙色矩形 pill + 下方大字提示词
- 用途: 提示词科普类视频,展示一段可抄的咒语

### B.8 [数字 + 单位双色对比] — ★★★★★(数据/价格/规格类必用)

数字本身大字+橙色, 单位/补充小字+灰色.
- 实例: `archives/Hermes对比_20260412/slides.md:41-44` `<div style="font-size: 1.8rem; font-weight: 900; color: var(--brand-orange);">59.5K</div><div style="font-size: 1.1rem; color: var(--quqi-gray-light);">GitHub Stars</div>`
- 实例: `archives/Kimi_K2.6_20260421/slides.md:163-166` `<div style="font-size: 2.2rem; font-weight: 900; color: #C44D18; font-family: 'Fira Code',monospace;">+8280%</div>`
- 实例: `projects/deepseek-v4-ep1/slides.md:332-334` 价格 `¥ 2` 大橙字 + `100 万字输出` 小灰字
- 字体: **数字几乎一律 Fira Code 或 JetBrains Mono**, 不用普通 sans

### B.9 [价格对比红色"几十倍"反差] — ★★★(产品对比类)

两张并排卡, 一张白底/一张橙底, 价格大字, 用"便宜 N 倍"金句撑标题.
- 实例: `projects/deepseek-v4-ep1/slides.md:317-348` "便宜 90 倍" 金句 + 两张价格卡 ¥2 vs ¥180

### B.10 [快报模板] 左图右文 1.2fr 0.8fr — ★★★(日报独家)

`archives/Web3日报0418_20260419/slides.md:40-58` 是"快报"卡的母模板:
- 顶部 `<span class="highlight">快报</span>` + ` 1 / 7` 编号
- grid 1.2fr 0.8fr, 左 320px 高的截图卡, 右两段标题(其中第二行 highlight)+kicker+作者卡片

### B.11 [终端命令 + 三档选项] — ★★★(命令教程独家)

`archives/OpenClaw六命令_20260417/slides.md:106-111` 是这个模式的母模板:
```
[ctx] 79% full
openclaw> /context ?
list    · 只列分类
detail  · 每块占多少 ← 选这个
json    · 给脚本用
```
- 配色: term-out=白 / term-opt=灰 / term-sel=橙(highlight 选中态) / term-hl=橙底
- 用途: 教 CLI 工具的几个子命令选择

### B.12 [bullet 编号圆 1-10] — ★★(cheatsheet 页独家)

`archives/Hermes进阶版_20260422/slides.md:642-651` 母模板: 26x26 橙圆 + 数字 + 加粗术语 + 一句话.
- 用 grid 1fr 1fr, 10 条上下两栏排列
- 出现位置: 进阶教程的最后一页"回放用"

---

## C. 视觉风格 (visual style)

### C.1 主色板 + 语义角色

| 颜色 | hex | 角色 | 哪里用 |
|---|---|---|---|
| 米白底 | `#F7F7F5` (横) / `#F3EFE5` (竖) | 页面背景 | 所有内容页 |
| 黑深底 | `#161616` | 旧版深色背景 | Web3日报 / Hermes对比 / OpenClaw六Skill (4-13 之前) |
| 网格线 | `rgba(0,0,0,0.05-0.06)` 1px | 网格背景纹理 | 所有米白底页 |
| 主橙 | `#E8652A` | 高亮/重点/品牌 | 主标 highlight、橙 pill、卡片边框、数字 |
| 橙暗 | `#C44D18` | 二级强调 | 数字大字、深色环境的强调 |
| 橙浅 | `#FFF1EB`, `#FFE2C2`, `#FFD8B5`, `#FFE9D9` | 高亮卡背景 / 划线 | 强调卡、hi-orange |
| 黄高亮 | `#FFE67A` | 划线 hi-yellow / 二级高亮 | 仅竖版用 |
| 黑近 | `#1a1a1a` / `#111` / `#111827` | 文字 / 黑 pill 底 | 所有正文 |
| 灰深 | `#4B5563` | 副标 | kicker / 副标 |
| 灰浅 | `#6B7280` / `#9CA3AF` | 描述 | 卡片描述 / 元数据 |
| 边框 | `#E5E7EB` | 卡片边 | 所有 card |
| 红警示 | `#DC2626` | 红线/假图标识 | AI假图、Web3日报负面新闻 |

**配色铁律**: 橙是唯一一个高亮色(黄做二级). 不出现蓝/紫/绿(除了终端 mock 里).

### C.2 字号偏好

横版(1rem ≈ 31px 屏幕):
| 元素 | rem | 物理 px | 例子 |
|---|---|---|---|
| 主标(封面) | 3.4-4.2rem | ~106-130 | `archives/OpenClaw六命令_20260417/slides.md:42-43` |
| 主标(内容页) | 2.3-3rem | ~72-94 | `archives/Hermes进阶版_20260422/slides.md:115` |
| 副标 / kicker | 1.3-1.7rem | ~40-53 | `archives/Hermes进阶版_20260422/slides.md:43` |
| pill / 章节小标 | 1rem-1.35rem | ~31-42 | `archives/Hermes进阶版_20260422/slides.md:114` (橙色 letter-spacing) |
| 卡片标题 | 1.4-2rem | ~44-62 | `archives/Hermes进阶版_20260422/slides.md:71` |
| 卡片描述 | 0.95-1.15rem | ~30-36 | `archives/Hermes进阶版_20260422/slides.md:72` |
| 大数字 | 1.5-2.4rem (Fira Code) | ~47-75 | `archives/Hermes对比_20260412/slides.md:41` |
| 终端代码 | 1rem-1.2rem | ~31-37 | term-box 内 |

竖版(1rem = 16px 物理):
| 元素 | rem | 物理 px |
|---|---|---|
| 主标(封面) | 5.5-6.5rem | ~88-104 |
| 主标(内容页) | 6-6.5rem | ~96-104 |
| 副标 | 1.9-2.6rem | ~30-42 |
| 卡片大数字 | 3-3.6rem | ~48-58 |
| 卡片标题 | 2-3rem | ~32-48 |
| 卡片描述 | 1.5-1.7rem | ~24-27 |
| 编号 pill | 1.6-1.9rem | ~26-30 |

### C.3 网格背景 — ★★★★★(米白底每期都有)

`linear-gradient(rgba(0,0,0,0.05-0.06) 1px, transparent 1px)` 双向 32px(横版) / 60px(竖版) / 48px(九提示词).
- 横版: `archives/AI假图_20260423/slides.md:30-33`
- 竖版: `projects/deepseek-v4-ep1/slides.md:18-20` 60x60
- 九提示词: `archives/九提示词_20260424/slides.md:24-30` 48x48

**每期都有**, 是品牌级标识.

### C.4 阴影 / 圆角 / 边框

- 圆角: 卡 12-18px, pill 999px, 终端窗 12-20px, 图圆角 8-14px
- 阴影双风格:
  - 横版老款 `box-shadow: 0 2-12px 8-32px rgba(0,0,0,0.06-0.32)` (柔和大面积)
  - 竖版新款 `box-shadow: 0 4-8px 0 rgba(0,0,0,0.06-0.25)` (硬投影"贴纸"风,2026-04-24 起)
- 边框:卡片 `1.5px solid #E5E7EB`,强调卡 `2px solid #E8652A`,假图卡 `2-3px solid #DC2626`

### C.5 表情符号

- **每个内容卡通常有一个 emoji 头**(2-2.4rem 大), 用来代替复杂图标
- 高频 emoji: 🦞 (龙虾=OpenClaw 品牌符号) / 🧠 / ⚡ / 🔍 / 📝 / 💸 / 🪟 / ⏳ / 🔁 / 📦 / ✨ / 🔥 / ⚠️ / 📢 / 🎤 / 🔌 / 🛡️ / 🎬 / 🎨 / 📚
- emoji 总是带具体语义(💸=费钱 / 🔁=复读 / ⏳=卡死), 不装饰用
- 实例: `archives/Hermes进阶版_20260422/slides.md:70-99` 三张痛点卡的 🔁/⏳/💸

### C.6 中英文混排

- 中英文之间**保持空格**: "Hermes 进阶版教程" / "AI 练习生" / "Claude Code 入门"
- 英文术语三种处理:
  - 直接用英文 (品牌/产品/命令名): `Claude` `Hermes` `DeepSeek` `K2.6` `/context`
  - 加中文功能名: "博查搜索 · 国内版的 Tavily"
  - 谐音/俚语: "OpenClaw → 龙虾 → 海鲜市场" (`Hermes教程_final` 把 OpenClaw 戏称龙虾)
- 数字单位: 阿拉伯数字 + 中文单位是默认 ("100 万字" / "200+ 模型" / "59.5K stars" / "¥2" / "5.7 万")

---

## D. 信息密度

### D.1 单页字数

实测:
- 横版主标 12-25 字 (最长 `archives/Kimi_K2.6_20260421/slides.md:53-56` "国产 AI 历史性的时刻" 9 字)
- 横版副标 / kicker 6-15 字
- 横版卡片标题 4-12 字 ("agent 开始复读" / "长任务卡死" / "token 烧得快" / "看光源" / "放大看小字")
- 横版卡片描述 一行 12-30 字, 必须用顿号 `·` 或空格连接
- 竖版主标 ≤12 字 (硬规),金句 6-12 字 ("便宜 90 倍" / "报错 别慌" / "能写文案")
- 竖版每页总字数 ≤30 字

### D.2 数字露出策略

数字 = 视觉锚, 永远 Fira Code/JetBrains Mono + 大字 + 橙色:
- `archives/Kimi_K2.6_20260421/slides.md:177-178` 估值翻倍卡: `120亿 → 170亿`(灰→橙渐变, 标 "估值 · 两月翻倍" )
- `archives/Hermes对比_20260412/slides.md:41-44` "59.5K Stars" / "MIT 完全开源" / "200+ 支持模型" / "47 内置工具"
- `archives/AI假图_20260423/slides.md:115-127` 浏览/回复/点赞 三栏 1.5rem Fira Code 红色数字

数字 + 单位 总是双色:
- 大字数字: 橙/红 + 黑加粗 900
- 单位/标签: 灰 + 700 weight + 0.7-1rem

### D.3 画面留白比例

- 横版页面 padding: `40-50px (顶) 56-80px (左右) 80-130px (底)` — 底部多, 给字幕安全区
- 竖版固定 `240px (顶) 70px (左右) 380px (底)` — 顶部 240 是抖音平台 UI 安全区,底 380 是字幕安全区
- 卡片之间 gap: 横版 16-28px / 竖版 22-36px(更大,呼吸感)
- **从不出现纯居中大字 + 大面积空白** — 永远配卡组、终端、图、数字

---

## E. 互动设计 (clicks)

### E.1 何时用 click 高亮

按规律统计:
- **教程页**: 每个步骤一个 click, 通常 2-5 click
- **能力对比页**: 每张能力卡一个 click, 通常 2-4 click
- **多卡并列页**: 每张卡一个 click, 一卡 focus 其他 dim
- **flow 图**: 每个节点一个 click 对应"opacity 0.35 → 1"
  - `archives/Hermes进阶版_20260422/slides.md:111-198` Hooks 生命周期 flow, 4 节点 4 click
- **终端动画**: 每个 click 出现一段命令/输出
  - `archives/OpenClaw六命令_20260417/slides.md:102-118` /context 命令 3 click 三段
- **代码逐行高亮**: 每个 click 揭示一行(camera focus 模式)
  - `archives/Hermes进阶版_20260422/slides.md:213-227` term-section term-play

### E.2 平均每视频 click 数

| 项目 | 总 click 数 | 单页最高 |
|---|---|---|
| AI假图 | 11 (横,有 6 页有 click) | 3 |
| Hermes_Win教程 | 23+ | 4 |
| Hermes教程_final | 25+ | 5 |
| Hermes进阶版 | 30+ | 4 |
| OpenClaw六命令 | 18+ | 3 |
| Kimi_K2.6 | 16+ | 4 |
| 九提示词 | 0 (竖版第一期纯翻页) | - |
| deepseek-v4-ep1 | 3 (竖版仅最后一页) | 3 |

**规律**: 横版 click 多, 竖版 click 极少(几乎纯翻页). 因为竖版每页只有 1-3 秒停留, click 多反而打乱节奏.

### E.3 click 和静态卡的取舍

观察:
- click 用于 "**信息要逐步消化**" 的场景(对比、步骤、多个并列要点)
- 静态用于 "**画面就是结论**" 的场景(图片、数字总览、cheatsheet)
- 卡片描述要"一行写完", 一张卡里不出现 click 高亮(整卡一起亮/暗,不分句)

---

## F. 台词风格 (narration style) — *推断,基于 PPT 文字风格 + skill 规则*

### F.1 句子长度

- 短句为主, 每句不超过 30 字 (来自 narration.md:46)
- 卡片描述本身就是台词预演, 例子:
  - "对话越聊越迟钝、回答原地打转、核心是上下文压缩时机和粒度没调对" (Hermes 进阶 BUG #01,30 字)
  - "几十分钟无输出、连超时提示都没有、默认 gateway 没配兜底直接挂那儿" (BUG #02,32 字)
- 极少超 35 字

### F.2 口语化标志

PPT 文字里能看到的:
- "不知谁占的" / "腾出位置 · 接着聊" / "账本贴身 · 实时看"(`OpenClaw六命令`)
- "折腾不动了" / "杀疯了" / "海鲜市场 · ¥49"(`Hermes教程_final`)
- "改一行就行" / "完事" / "白花钱" / "又贵又乱"
- "丢评论区" (片尾固定)

频用语气词:
- "完事" / "稳" / "干完" / "省一笔" / "搞定" — 收束词
- "为啥" / "万一" / "别慌" — 钩子词
- "嗯/哎/呢/吧" — 几乎不用, 因为 TTS 容易换气出问题

### F.3 专业术语处理

三种:
1. **直接英文**(品牌/CLI命令): `Claude` `Hermes` `OpenClaw` `K2.6` `/context` `pre_llm_call`
2. **中文化外号**: `OpenClaw → 龙虾`, `gpt-image-2 → 它`, `Cursor → Cursor`
3. **拼读绕开 TTS**: `CLAUDE.md → Claude md` (台词层面, 不在 PPT)

不出现"音译"(如 hermes → 爱马仕),靠 pronunciation_dict 强制 (`narration.md:495-505` 说必须强制英文音).

### F.4 数字处理

- **PPT 上**: 阿拉伯数字 (`100 万字` / `90 倍` / `82%` / `158k tokens` / `¥2`) — 模拟界面/配置/命令一律阿拉伯
- **台词读时**: 中文化("便宜九十倍" / "一百万字") — 来自 narration.md:96
- 例外: 年份"2024 年", 大数级单位"亿/万"中英混

### F.5 钩子句开头

PPT 主标里能见到的钩子模式:
- "默认能跑、不等于跑得稳"(Hermes 进阶 P2)
- "token 为啥烧得快 · 四个坏习惯"(OpenClaw P2)
- "装了一大堆 Skill / 最后我只留下这六个"(OpenClaw六Skill 封面)
- "这次 · 它把字写对了"(AI假图 P4)
- "用之前 · 看清三条线"(AI假图 P9)
- "它能仿你的图 · 也能害你"(AI假图 P9 副标)

模式: **强动词 + 反差/转折 / "··" 间隔强调**

### F.6 收束句结尾

PPT 卡片底部的"效果"句反映台词收束风格:
- "腾出位置 · 接着聊"
- "账本贴身 · 实时看"
- "会话瘦身 · 接着聊"
- "卡了就三板斧 · verbose / share / 超时"
- "用得越久越顺手"
- "省一笔" / "稳了" / "完事"

---

## G. 进化轨迹 (evolution)

### G.1 时间线 + 关键变化

| 日期 | 项目 | 标志性变化 |
|---|---|---|
| 04-11 | OpenClaw六Skill (深色 #161616) | 第一版深色背景, 用 `glow + drop-shadow` 重氛围 |
| 04-12 | Hermes对比 (深色 #161616) | CSS 内联对比动画 ⑭ 首创(`.cmp-half cmp-play` + animation-delay) |
| 04-12 | OpenClaw六Skill (深色,新增 video) | 引入 ⑬ 动画 video 嵌入, `<video autoplay loop muted>` 替代 3 张 PNG 切换 |
| 04-13 | Hermes教程_final (浅色 #F7F7F5 首版) | 切换到米白 + 网格主题, 弃深色, 因为深色"画质识别低" |
| 04-16 | Hermes_Win教程 | 浅色稳定, 加 `char_*` 角色插画(困惑小人) |
| 04-17 | OpenClaw六命令 | 浅色 + term-box 标准化, mac-style 三色圆点终端,内容页几乎全 1.3fr 0.7fr 终端+卡片对照 |
| 04-18 | Opus4.7实测 | 加 `.slidev-layout::before` 全局右上角"曲奇 \| AI练习生"水印 (新增, ppt.md:90-115) |
| 04-21 | Kimi_K2.6 | 引入 `v-if="$clicks === N"` 切换式整张换面(代替 spotlight focus) |
| 04-22 | Hermes进阶版 | flow 图模式(SVG 节点+虚线箭头) 首创, term 高亮+ 右侧三卡的对照法成熟 |
| 04-23 | AI假图 | 红色警示色 `#DC2626` 系统化(伪造 badge / 红线卡), 真图打脸开场模式 |
| 04-24 | 九提示词 (竖版首) | 切换 9:16 1080×1920, 每页一图一段提示词的极简模板 |
| 04-25 | deepseek-v4-ep1 (竖版二) | 沉淀"米白格子风" CSS, pill-dark + hi-orange + card-frame + code-mock 整合, 标准化竖版骨架 |

### G.2 被淘汰的做法

- **深色 #161616 + 主标橙发光阴影**: 04-13 后只在日报里保留, 内容视频全切浅色 (因画质算法识别低)
- **3 张 PNG 切换**: 04-12 起被 ⑬ 视频嵌入取代, mp4 自跑时间轴
- **大段静态文本卡**: 04-13 教程视频起强制"卡片描述 ≤一行"

### G.3 后期才稳定下来的做法

- **米白 #F7F7F5/#F3EFE5 + 网格背景**(04-13 起,标准)
- **`.slidev-layout::before` 水印 "曲奇 \| AI练习生"** (04-18 Opus4.7 起,横版每期)
- **片尾"内容整理自 X · 侵删"末行** (04-19 起稳定, 有时换 "本片演示图均为 AI 生成 · 由 X 绘制" 合规版)
- **黑底金字 pill 数字编号 NN/09**(竖版 04-24 九提示词起,每页右上角)
- **`box-shadow: 0 4px 0 rgba(0,0,0,X)` 硬投影贴纸风**(竖版 04-25 起)

### G.4 横版 → 竖版 迁移

| 模式 | 横版 | 竖版迁移 |
|---|---|---|
| `card-spotlight + focus/dim` | 用 | 用 (`projects/deepseek-v4-ep1/slides.md:580` 翻车自救) |
| `term-box` | 用 | 改名 `code-mock`, 重画 |
| 左右分栏 1.3fr 0.7fr | 主用 | 全弃 → 改上下堆叠 |
| 角色插画 `char_*.png` | 用(横版每个教程都有) | 暂未迁(竖版没角色) |
| 网格背景 | 32px | 60px(更稀)或 48px |
| `.slidev-layout::before` 水印 | 用 | 不用(竖版顶部 240px 危险区,水印会被遮) |
| 片尾 avatar 140 | 140x140 | 260x260 |
| 主标字号 | 3rem 起 | 6rem 起 |

---

## H. 该项目的"独特动作"清单

下面 12 条是曲奇风格独有、容易被忽略的细节:

1. **`.slidev-layout::before` 全局右上角水印 "曲奇 \| AI练习生"** — 横版从 Opus4.7 起每期固定,封面+片尾页隐藏 (`archives/Opus4.7实测_20260418/slides.md:35-46`).

2. **每内容页右上角 NN/09 黑底金字 pill** — 竖版独家,JetBrains Mono 字体,letter-spacing 0.2em (`archives/九提示词_20260424/slides.md:70`).

3. **片尾必带 "@your_handle" 橙黄色 footer** — 横版用 `var(--brand-orange)`, 竖版用 `#E8652A` + font-weight: 900 (`projects/deepseek-v4-ep1/slides.md:626`).

4. **片尾末行交代来源 "内容整理自 X · 侵删"** — 横版每期都有,X 是原作者(`archives/AI假图_20260423/slides.md:502` "爱范儿 · OpenAI 官方 · 腾讯新闻", `archives/Hermes进阶版_20260422/slides.md:667` "官方文档 · 本地实测", `archives/Web3日报*` 不出).

5. **价格对比卡用红色"九十倍"做反差** — 在第二张卡用 `background:#FFE2C2; border-color:#E8652A;` 强调"我们这个" (`projects/deepseek-v4-ep1/slides.md:337`).

6. **数字一律 Fira Code 或 JetBrains Mono** — 即使其他文字用 PingFang/中文系统字, 数字必换等宽字 (普查11个项目 100% 一致).

7. **主标"双行配色"模板** — 上行黑、下行橙 (Hermes/OpenClaw 系列封面). 不是"标题+副标",是两行同样大字反差.

8. **`card-frame` 白底 + 橙底强调款** — 一组卡里通常 N-1 张白底 + 1 张橙底"重点", 橙底用 `background:#FFE2C2; border-color:#E8652A;` (`projects/deepseek-v4-ep1/slides.md:127`).

9. **终端 mock 三色圆点 + 文件名 caption 永远在 header** — 红黄绿 + 灰色 0.6-1.5rem 文件名 (普查 4 期教程 100% 一致).

10. **角色插画 `char_*.png` 用 `mix-blend-mode: multiply`** — 让角色融入米白底,不显白底矩形 (`archives/Hermes_Win教程_20260416/slides.md:50`, `archives/Hermes进阶版_20260422/slides.md:46`).

11. **泡泡图导航(日报独家)** — 9 个浮动彩色泡泡 + 中央磨砂主标卡, 用 `position: absolute; top/left:%` + `backdrop-filter:blur(16px)` 仿气泡 (`archives/Web3日报0418_20260419/slides.md:18-35`).

12. **AI 内容标识合规末行** — 凡是用 AI 生成图(GPT Image 2 / DALL·E)的视频,片尾必加"本片演示图均为 AI 生成 · 由 X 绘制"(`archives/九提示词_20260424/slides.md:257`,2025-09-01 起四平台合规要求).

---

## 自检清单(下一期对齐用)

做完 PPT 前过这张清单:

- [ ] 封面有橙/黑 pill 小标交代分类 + 主标双行配色对比
- [ ] 内容页都有顶部 letter-spacing 0.2-0.25em 的橙色"NN · CHAPTER"小标(横版)或黑 pill(竖版)
- [ ] 每页都用网格背景(横 32px / 竖 60px)
- [ ] 高亮系统统一用 `.card-spotlight + .card-focus + .card-dim`(横)或 `.hi-orange + .hi-yellow`(竖)
- [ ] 数字字体一律 Fira Code / JetBrains Mono
- [ ] 卡片描述合一行,不分行
- [ ] 教程页都用 `term-box` / `.code-mock` 红黄绿圆点 + 文件名 header
- [ ] 字幕安全区 padding-bottom 横 ≥120 / 竖 ≥380
- [ ] 片尾用固定模板,只换原作者名 + 钩子句开头
- [ ] 横版有 `.slidev-layout::before` 水印,封面+片尾页隐藏
- [ ] 数据/数字露出有"大字+橙色 + 单位灰小字"
- [ ] 单页字数 横 ≤60 / 竖 ≤30, 主标 ≤12 字
- [ ] AI 生图视频片尾末行加合规标识

---

报告完.

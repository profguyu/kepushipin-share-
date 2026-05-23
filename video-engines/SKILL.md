---
name: video-engines
description: AI 科普短视频四引擎选型决策树 — Slidev (默认主线) / Remotion (数据可视化) / HeyGen HyperFrames (钩子真人) / Seedance 2.0 (B-roll 实拍)。回答"整期用什么"+ "单段换什么" + 实测门槛 + 红线 + FCP 混轨拼接。
---

# 视频引擎选型 · 四引擎决策树

> 配套 `kepushipin` (横版) / `竖版kepushipin` (竖版) 使用 · 解决"PPT 演示文稿味挥之不去"的成片化分流问题

---

## 一句话定位

**Slidev 是主线, 其他三个引擎是"画面更新源"**, 只换单段渲染层, 不换台词 / TTS / 字幕 / 合规。

| 引擎 | 用在哪 | 实测窗口 |
|---|---|---|
| **Slidev** | 整期默认 (信息卡 / 代码 mock / 教程步骤) | 11 横版 + 2 竖版稳定出片 |
| **HeyGen HyperFrames** | 钩子前 5-15s · 真人 / 数字人 / 动态画面 | 2026-05-06 codex 15s 钩子 v3 跑通 |
| **Remotion** | 数据可视化 / 数字 hero / 柱形涨落 / 时间轴 | 2026-05-03 回形针风 5/6 集 70-75% 味 |
| **Seedance 2.0** | B-roll / 痛点场景 / 概念实拍 / 转场 | 应用视频 (3C 带货) 主引擎已批量验证 |

---

## 🚨 第 0 铁律 (优先级最高): 加法, 不删法

Slidev 主线**不能砍**, 11 横版 + 2 竖版项目已证明能稳定出片。Remotion / HyperFrames / Seedance 是**已验证的画面更新源**, 只在"用户主动喊"的特定段落替换, 不替换整条流水线。

**为什么这条最高优先级**:

1. 一次性把整期切到非 Slidev 引擎 = 重做台词 / TTS / 字幕管线 / 合规审 → 流水线塌方, ROI 负
2. Slidev 是 fallback — 备选引擎挂掉 (HyperFrames prompt 不收敛 / Remotion 渲染超时 / Seedance 出人脸), 立刻回退到对应 Slidev 段, 不让交付物缺位
3. 用户随时可以喊"撤回, 用 Slidev 版本", FCPXML 改一行 `ref` 就能切回

---

## 🎯 触发词 → 决策树入口

用户说下面这些, 才走非 Slidev 引擎; 否则一律默认 Slidev 全流水线 (横版走 `kepushipin`, 竖版走 `竖版kepushipin`)。

| 用户原话 | 走哪条线 |
|---|---|
| "做新视频" / "出 fcp 全套" / 不说引擎 | **默认 Slidev 整期** |
| "试成片感" / "换引擎" / "跳出 PPT 味" | 进决策树, 分段挑引擎 |
| "钩子走真人" / "前 15 秒上数字人" / "开场不要 PPT 翻页" | **HyperFrames** (钩子段) |
| "数据页用 Remotion" / "数字滚起来" / "做个 Bar Race" | **Remotion** (数据段) |
| "加 B-roll" / "插实拍" / "概念太抽象需要画面" | **Seedance** (转场 / 痛点段) |
| "混轨" / "成片混轨版" | 走 horizontal/SKILL.md「输出 fcp 全套 · 成片混轨版」 |

---

## 🧭 决策树

### 第一层 · 整期 or 单段?

```
用户说要做视频
├─ 没特别说 "换引擎" / "试成片感"     → 整期 Slidev (kepushipin / 竖版kepushipin)
├─ 说了 "换引擎" / "试成片感"          → 进第二层, 分段挑引擎
└─ 说 "整期都用 Remotion / HyperFrames" → 拒绝, 解释为什么不行 (见下)
```

**为什么不允许"整期换"**:
- HyperFrames 单段 15s 上限, 整期 3-5 分钟做不下来
- Remotion 写一页组件 30-60min, 14 段 ≈ 7-14 小时, 工时炸
- Seedance prompt 不收敛 + 无人露脸限制, 长段不可控
- 没有任何一个非 Slidev 引擎实测过"整期出片", **不要做第一个吃螃蟹的项目**

### 第二层 · 单段段位 → 引擎映射

按视频骨架公式 (科普 / 教程 / 日报) 中的段位, 决定每段画面源:

| 骨架段位 | Slidev 默认能做的 | 升级备选 (用户喊才走) |
|---|---|---|
| **封面前 5-15s 钩子** | cover layout 翻页 + 大字金句 | **HyperFrames** 真人 / 数字人 15s 开场 |
| **痛点 / 打脸 / 场景化代入** | 真截图 + 卡片 | **Seedance** 实拍质感 B-roll (1-3s) |
| **是什么 / 介绍主角** | 信息卡 (① 身份证卡组 / ④ 双行型号卡) | Slidev 默认就够, 不换 |
| **能力 1/2/3 / 多卡逐次** | card-spotlight + 高亮系统 | Slidev 默认就够, 不换 |
| **数据可视化 / 数字滚动 / 柱形涨落** | mock HTML + 卡片高亮 | **Remotion** 组件 (Circular Progress / Bar Race / spring 数字) |
| **代码 mock / CLI 演示 / 终端展示** | code-mock 三色圆点 | Slidev 默认就够, Remotion 做不来推近 zoom |
| **截图 / 媒体 logo 墙** | 卡片网格 | Slidev 默认就够, 不换 |
| **转场过渡** | transition: slide-left | **Seedance** 5s B-roll (只在"喘息一秒"时插) |
| **片尾** | 固定模板 (avatar + 下期见) | Slidev 默认, 永远不换 |

### 第三层 · 段位决议 self-check (开工前必问)

派单段引擎前, 问自己 4 个问题:

1. **钩子点**: 这期有没有"前 3 秒必须抓人"的钩子? → 5-15s 走 HyperFrames, 接 Slidev 主线
2. **实物 / 场景**: 有没有"概念太抽象"的页? (Karpathy 在电脑前 / CLI 在跑 / 数据在涨) → 中段插 Seedance 1-3s 空镜
3. **数字反差**: 有没有"两个数字打反差"或"1 个震撼数字独占视觉重量"的页? (便宜 90 倍 / 估值翻倍 / 1M 上下文) → 这一页换 Remotion 组件, 不堆 PPT 卡片
4. **都不需要**: 全 Slidev 流水线照旧 (这是最常见情况)

---

## 📋 四引擎详细对比

### Slidev (默认主线)

```yaml
适用段位: 信息卡 / 代码 mock / 教程步骤 / 多卡逐次高亮 / click 动画 / 截图墙 / 片尾
实测窗口: 11 横版 + 2 竖版项目稳定出片
单段成本: 写 PPT 5-30 min + Playwright 录屏 2 min
渲染输出: slides.md → npx slidev build → Playwright 录屏 → mp4
配色铁律: 米白底 #F7F7F5 (横) / #F3EFE5 (竖) + 32/60px 网格 + 橙 #E8652A 单点高亮
TTS: minimax <YOUR_VOICE_ID>
弱项: '演示文稿味' 翻页骨架, 钩子前 5-15s 视觉冲击不够, 数据滚动节奏弱
fallback: 自身就是 fallback
```

**何时一定用 Slidev (不许换)**:
- 教程类视频步骤页 (1-2-3-4 手把手)
- 代码 / CLI 展示 (`code-mock` 三色圆点)
- 多卡逐次高亮 (`card-spotlight + card-focus + card-dim`)
- 截图 / 媒体 logo 墙 (推特截图 / 应用商店截图 / 36氪头条)
- 片尾 (`avatar + 下期见 + @your_handle`, 永远同一张)

### HeyGen HyperFrames (钩子段)

```yaml
适用段位: 封面前 5-15s 钩子 · 真人 / 数字人 / 动态画面开场
实测窗口: 2026-05-06 codex 15s 钩子 v3 跑通
单段成本: ~5 min/段 (HTML → MP4 链路)
渲染输出: 写 HTML (codex 生成) → HyperFrames API → mp4 (1920×1080 或 1080×1920)
TTS: 仍走 minimax <YOUR_VOICE_ID>, 不用 HeyGen 自带 TTS
必踩坑: prompt 强制留顶部 30% 空白 (图像 overlay 遮挡主标)
弱项: ≤15s 上限, 整期做不下来; 数据可视化做不来; 中长段不收敛
fallback: 跑挂时回退 Slidev cover layout 翻页
```

**何时考虑 HyperFrames**:
- 选题是"事件 / 热点钩子" — 前 3 秒必须抓人, Slidev 翻页骨架观众一眼看穿是 PPT
- 想要"真人 / 数字人开场" — 增加可信度 / 拟人感
- 钩子文案 ≤12 字金句 + 一张参考图 (可选)

**何时不要用 HyperFrames**:
- 教程类视频 — 钩子段就是封面页, Slidev 大字金句 + 网格已经够
- 钩子文案 > 12 字 / 段长 > 15s — 超出实测窗口
- 数据 / 代码 / 截图段 — 选错引擎

### Remotion (数据可视化段)

```yaml
适用段位: 数据可视化 / 数字 hero / 柱形涨落 / 时间轴推进 / Circular Progress
实测窗口: 2026-05-03 回形针风 5/6 集 70-75% 味
单段成本: 写 React 组件 30-60 min + npx remotion render 5 min
渲染输出: React 组件 (useCurrentFrame + spring + interpolate) → npx remotion render → mp4
TTS: 仍走 minimax <YOUR_VOICE_ID>
配色: 保持和 Slidev 一致 — 米白底 + 60px 网格 + 橙 #E8652A 数字 + 灰 #6B7280 单位
弱项: 账本 / CLI 细节"推近 zoom"做不来, 这种仍走 Slidev code-mock
fallback: 跑挂时回退 Slidev 数字对比卡 (横版 ppt.md 第 ② / ③ / ④ 模式)
```

**何时考虑 Remotion**:
- 一页里有 ≥2 个待对比数字 (V3 64K → V4 1M / 旧价 25 → 新价 0.27)
- 或 1 个"震撼数字"独占视觉重量 (1M / $5B / 90 倍)
- 想要数字 count-up / Bar Race / 柱形涨落 / 时间轴划过节奏感

**何时不要用 Remotion**:
- 文字信息卡 / 教程步骤 — Slidev 更快, 别炫技
- 代码 / CLI 推近 — 实测做不来, 还是 Slidev code-mock
- 单纯静态对比 — Slidev 双行型号卡 ④ 就够

### Seedance 2.0 (B-roll 段)

```yaml
适用段位: B-roll / 痛点场景 / 概念实拍 / 转场过渡 / 产品场景空镜
实测窗口: 应用视频 (3C 带货) 主引擎已批量验证
单段成本: 取决于 prompt 收敛度, 1-3 轮 + 渲染时间
渲染输出: 场景 prompt → Seedance API → mp4 (1-5s 实拍质感)
TTS: 仍走 minimax <YOUR_VOICE_ID>, B-roll 时台词盖上去
红线: 无人露脸 (避免肖像权 + 不和"曲奇本人"混淆); 产品 logo / UI 过合规
fallback: prompt 不收敛时回退 Slidev 截图 + 卡片
```

**何时考虑 Seedance**:
- 概念太抽象, SVG 节点图 + 文字解释还是 PPT 味 (例: 解释 "Agent 怎么干活" / "LLM 在跑啥")
- "实物质感"能加强可信度 (CLI 在跑 / 数据在涨 / 桌面场景)
- 转场需要"喘息一秒" (5s B-roll 平稳镜头)

**何时不要用 Seedance**:
- 需要人脸正脸 — 红线, 直接淘汰
- 字幕承载内容的段 — 实拍画面会和字幕打架
- 长段 (>5s) — 实测不可控

---

## ⚠️ 全引擎共享红线 (违反就回退 Slidev)

- **非 Slidev 段超过总时长的 40%** → 风险太高, 退回全 Slidev
- **触碰合规三层任一红线** (陷阱词出现在 HyperFrames 真人口播 / Seedance 出现人脸正脸 / Remotion 用了违禁配色) → 立刻回退
- **单页字数 ≤30 字 / 金句 ≤12 字** 硬上限照旧 — HyperFrames 字幕条 / Remotion 数据卡同样硬规
- **TTS voice_id 锁死** `<YOUR_VOICE_ID>`, 即便是 HyperFrames 真人画面, 音轨也走 `<YOUR_VOICE_ID>`, 不用 HeyGen 自带 TTS
- **每段必须有 Slidev 兜底版** — 万一备选引擎翻车, 直接退回 Slidev 段, 不让交付物缺位

---

## 🔗 FCP 混轨拼接 (跳转点)

四引擎产出的 mp4 都是单根, 在 FCPXML 时间线里和 Slidev 录屏片段拼接。详细规则见:

- 横版: `horizontal/fcpxml.md` 「混轨拼接」章节
- 横版主流程: `horizontal/SKILL.md` 「🎬 输出 fcp 全套 · 成片混轨版」 (Step 4.5 并行三管道)
- 竖版: `vertical/SKILL.md` 「🎬 钩子段成片化 / 数据可视化页升级到 Remotion / B-roll 走 Seedance」

**核心规则**:
- Slidev 主线 Step 1-5 不动
- 非 Slidev 段在 Step 4.5 单独并行渲染
- Step 5 FCPXML 把它们"覆盖"到对应 segmentId 位置, 音频 (TTS) 和 offset/duration 全保留
- 文本 / TTS / 字幕全部走默认管道, **非 Slidev 段不重新做台词**, 只换画面

---

## 🧪 选型 self-check (开工前跑一遍)

每期决定引擎组合前, 跑这 5 条自检:

1. [ ] 整期 Slidev 主线 (Step 1-5) 是否完整跑通? 不通 → 不许动备选引擎
2. [ ] 每段非 Slidev 引擎都有 Slidev 兜底版吗? (台词 / TTS / 字幕 / FCPXML 段位都对齐)
3. [ ] 非 Slidev 段总时长 ÷ 总时长 ≤ 40%?
4. [ ] 每段引擎选择都在实测窗口内? (HyperFrames ≤15s / Remotion 数字 hero / Seedance 1-3s 无人露脸)
5. [ ] 合规三层 (违禁词 / 陷阱词 / 平台红线) 在非 Slidev 段也过了一遍?

任一条 ❌ → 退回全 Slidev 流水线, 别硬上。

---

## 📚 相关文件

- 横版主入口: `horizontal/SKILL.md` (8 module 全流水线)
- 竖版主入口: `vertical/SKILL.md` (画布 / 字号 / 封面差异)
- 混轨拼接细节: `horizontal/fcpxml.md` (待补「混轨拼接」章节, 当前在 SKILL.md 内)

## 路线图

- [x] 决策树主体 (整期 vs 单段 / 触发词 / 段位映射)
- [x] 四引擎详细对比 (适用 / 不适用 / 实测窗口 / fallback)
- [x] 共享红线 + self-check
- [ ] 单引擎深度手册 (remotion.md / hyperframes.md / seedance.md / slidev.md) — 当前在主入口里点到为止, 后续按需拆
- [ ] 混轨 FCPXML 模板片段 (Step 4.5 三管道并行的 shell / Python 模板)

## 协议

CC BY-NC 4.0 · 同 kepushipin-share 根 README · 非商业使用请注明来源

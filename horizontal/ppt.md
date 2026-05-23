# Slidev PPT 制作技能

你正在为曲奇的AI科普短视频制作 Slidev PPT。严格按以下规范执行。

## 🚨 开工前硬性前置要求(每次都要做,不可跳过)

**每次开始做 PPT 之前,强制调用 `视频合规` skill,重点阅读以下章节**:

1. **"🚨 最高红线 — 15 条不能破"**(国内视频发布的绝对红线)
2. **"🎨 PPT 画质硬规范(开始 PPT 前必读!)"**(字号/对比度/信息密度硬数值)
3. **"五、陷阱词清单"**(看似无害但会被模糊匹配的词)

**"每次开工前"的严格定义**(2026-04-11 二次返工后加):

- ✅ 新做一期 PPT → 必读
- ✅ **返工、修改、改字号、改布局已有 PPT** → 必读
- ✅ **续接会话(compact 后)恢复任务时,只要要动 slides.md 或 public/ 下的 HTML** → 必读
- ❌ 不能因为 task list 里某个"字号达标"任务已标 completed 就相信它。past-me 可能也没读规范
- ❌ 不能把"改改小问题"当作"不是新开工"而跳过

**如果你在做 PPT 相关任何编辑之前没读合规 skill,立即停下来先读**。读完再改。

**为什么是硬要求**: 2026-04-11 OpenClaw 六 Skill 视频被抖音发文小助手标红"广告投放风险", 根因就是 PPT 里 lobster_security/lobster_feishu/lobster_summarize 这些 mock HTML 的字号 <28px、信息过载, 加上台词里有"养龙虾/长出手和眼睛/安全可靠"等医疗陷阱词。以后**每次开工前必须先读一遍合规 skill**, 不读不做。

**2026-04-11 二次返工复盘**: 返工这期视频时,我没重新读合规 skill, 因为看到 task list 有"字号达标 [completed]"就相信了,结果 7 个 lobster HTML 和 slides.md 整体都不达标,要推倒重做两遍。教训:**task list 的 completed 标记不是规范达标的证据,只有 grep + 实测截图才是**。

**读完之后做的事情**:
- 把 15 条最高红线默念一遍
- 记住字号底线: 正文 ≥53px, 代码/日志 ≥40px, 主标题 ≥96px (1080p 画布)
- 记住信息密度: 单屏字数 ≤60, 代码 ≤6 行, 要点 ≤5 条
- 记住 PPT 全屏内容 ≤50%, 必须混入其他画面类型
- 记住对比度: 正文 ≥4.5:1, 代码 ≥7:1
- **记住 Slidev rem 换算**: Slidev 默认主题的 `.slidev-slide-content` 有 `transform: matrix(1.956, ...)` 会把 slide 内部 1:1 放大约 1.956 倍。所以 slides.md 里写 `1rem = 16px` 实际在屏幕上渲染为 ~31.3px。换算规则:
  - 正文 ≥53px 屏幕 → slides.md 里 ≥ **1.7rem**(推荐 2rem)
  - 主标题 ≥96px → ≥ **3.1rem**(推荐 3.2rem)
  - 代码/标签 ≥40px → ≥ **1.28rem**(推荐 1.35rem)
  - 字幕 ≥43px → ≥ **1.37rem**(推荐 1.5rem)
  - 在开工前用 playwright `getComputedStyle` + transform 矩阵实测一次,不要凭感觉

**本 ppt.md 的所有后续规范, 都要和视频合规 skill 的数值保持一致**。冲突时以视频合规 skill 为准。

---

## 项目路径
- 项目目录：`~/slidev-workspace/`
- 主文件：`slides.md` + `style.css`
- 素材目录：`public/`

## 📚 历史备份参考（每次开工前先扫一眼）

**为什么存**：曲奇说过"备份比记忆更有用,直接知道上一次做的风格、我改了什么"。每次开工前看一下最近一版的 slides.md,比读一堆 rem 换算/字号规则的文字记忆更高效——**你能直接看到可运行的代码**。

**强制规则**：
- ✅ **所有历史备份都要保留到本地,一份都不能删**
- ✅ 每次给一期视频收尾时(task "归档源文件"),新做一份 `backup_<系列名>_<YYYYMMDD_HHMM>/`(完整目录) 或 `slides_<系列名>_<YYYYMMDD_HHMM>.md`(单文件)
- ✅ 备份文件名必须带时间戳,不要用 `_backup.md` 这种没时间的后缀
- ❌ **不在本 skill 里维护备份索引表**。索引一定会过期,直接在需要时动态查目录即可

**使用方式**(开工前必做):

```bash
# 1. 列出所有历史备份(按时间倒序)
ls -lt ~/slidev-workspace/ | grep -E "^d.*backup_|slides_.*_[0-9]{8}"
```

- 2. 根据新一期的**系列类型**(AI 盘点 / 新手教程 / 深度解读...)找最接近的一份
- 3. 用 `Read` 打开那份的 `slides.md`,观察:
  - 主色变量(style.css 里的 `--quqi-*`)
  - 字号值(rem 具体数字)
  - 卡片尺寸、grid 布局、padding 值
  - 垂直居中写法、滚动安全区
- 4. 在新 slides.md 里**复用同样的"曲奇家底"结构**,只换文案和配图
- 5. 这样 PPT 自动保持风格一致,不用每次重新算 rem

## 页面结构
- 每页用 `---` 分隔
- 有 clicks 的页面必须用 `---\nclicks: N\n---\n\n内容` 格式（注意闭合的 `---`）
- 删除页面后必须保留 `---` 后的空白行

## 根容器规范
- **必须**用 `position: absolute; inset: 0`
- **禁止** `height: 100%`（Slidev 的 aspect-ratio 缩放导致高度为0）
- **禁止** `h-full` class（同样原因）

## 字幕安全区
- 所有页面 `padding-bottom: 120px`（底部15%留给中英字幕）
- 内容不超过画面上方85%

## 全局右上角水印（固定规范，每期都要检查）

`style.css` 里有全局右上角品牌水印，**每期做 PPT 时必须检查两件事**：

```css
.slidev-layout::before {
  content: '曲奇｜AI练习生';   /* 固定内容，不要改 */
  position: absolute;
  top: 20px;
  right: 40px;
  font-size: 0.65rem;
  color: var(--quqi-gray);
  z-index: 50;
  pointer-events: none;
}
/* 封面页（第1页）和片尾页（最后一页）隐藏水印 */
.slidev-page-1 .slidev-layout::before,
.slidev-page-N .slidev-layout::before {  /* N = 当期片尾页码 */
  display: none;
}
```

**每期必做检查清单**：
1. ✅ 水印内容是否为「曲奇｜AI练习生」（老版本可能遗留"Web3分钟日报｜曲奇"等上期内容，必须改回）
2. ✅ `.slidev-page-N` 的 N 是否等于当期片尾页页码（每期页数不同，删改页后要同步更新）
3. ✅ 封面页和片尾页刷新确认水印已隐藏，其他页水印正常显示

## 封面页（固定模板，逐字复制，只改变量）
```html
<div class="cover-split">

  <div class="cover-split-left">
    <div id="cover-poke" class="poke-frame-wrapper">
      <div class="poke-frame">
        <img src="/tweet_card_crop.png" alt="cover" style="width: 320px; height: auto;" />
      </div>
    </div>
  </div>

  <div class="cover-split-right">
    <div class="cover-tag" style="margin-bottom: 10px;">
      AI科普 · [分类]
    </div>
    <h1 class="cover-title" style="font-size: 2.4rem; margin-bottom: 10px; line-height: 1.15;">
      [标题第一行]<br>
      [标题第二行，<span style="color: var(--brand-orange);">高亮词</span>]
    </h1>
    <div style="font-size: 1rem; color: var(--quqi-gray-light); margin-bottom: 40px;">
      [副标题一句话]
    </div>
    <div class="cover-meta">
      <span style="color: var(--quqi-gray);">@[原作者]</span>
      <span>·</span>
      <span class="author">曲奇整理</span>
    </div>
  </div>

</div>
```
每期只改 `[分类]`、`[标题]`、`[副标题]`、`[原作者]`。
- 左侧图片**必须是推文卡片截图**（封面图+文章标题+互动数据），用 Playwright 截推文后裁掉作者头像/名字，保存为 `tweet_card_crop.png`
- 宝可梦卡牌3D倾斜效果**不可修改**
- 卡牌光晕已隐藏：`#cover-poke::before { display: none !important; }`
- 封面页不加 padding-bottom（和其他页不同）

## 讲解菜单（内容页十二种模式）

用户说"讲解菜单"时，展示以下列表供选择。每个视频**至少混合使用两种以上**模式，避免单调。

### ① 插画讲解
- 适合：概念介绍、抽象概念可视化
- 左边 Gemini 生成的 notion 风格简笔画，右边三张卡片解说
- 图文并排布局：`1.2fr 0.8fr`，`gap: 28px`，`align-items: center`
- 卡片：padding `10px 14px`，gap `8px`，橙色标签 `0.65rem`，标题 `0.78rem`，描述 `0.68rem`
- 整页 padding：`40px 64px 120px`
- **禁止 `align-items: stretch`**，永远用 `center`
- 参考：Cowork 是什么、Claude问你四组问题

### ② 文本总结讲解
- 适合：条目式内容（多模块、多步骤、多层级）
- 左边白底文档表格（`.doc-row` + `.row-focus/.row-dim`），右边大标题解说（`.explain-card` + `.explain-show/.explain-hide`）
- 左右 1:1 比例，gap 40px，clicks = 行数
- explain-card 每个写在一行内
- 参考：提示词八模块、Cowork 四大功能

### ③ 文章截图讲解
- 适合：原文关键段落展示（定义、公式、重要声明）
- 左边原文截图（Playwright 截图，去平台 UI），右边三张卡片解说
- 图文并排布局，参数同 ①
- 截图保存到 `public/`，截之前确认无平台导航/按钮
- 参考：连接器、定时任务

### ④ 图标讲解
- 适合：流程展示、概念关系、架构图
- 圆形图标 + 箭头连接 + 标签文字，黑底居中
- 支持 clicks 逐步出现（`.icon-show/.icon-hide`，transition: opacity 0.5s）
- 图标用 emoji 或 SVG，圆形边框 `border-radius: 50%`
- 参考：插件系统 Plugin → Skills + Connectors + Commands → Agent

### ⑤ 单卡切换讲解
- 适合：内容多的逐条展示（每张卡片信息量大）
- `.slide-card` + `.slide-card-show/.slide-card-hide` 控制
- 配合 `.progress-dot` + `.progress-active` 显示进度条
- clicks = 卡片数 - 1（初始显示第一张），每张卡片写在一行内

### ⑥ 卡片高亮讲解
- 适合：多条目并排展示，逐条讲解
- card-spotlight：`.card-focus`（橙边框+放大）、`.card-dim`（透明度0.35+缩小）
- `$clicks` 绑定逐次高亮

### ⑦ 横版高亮讲解
- 适合：多来源素材展示（推文截图、代码截图等），每个素材配一段解说
- 三列布局：`grid-template-columns: 1fr 1fr 1fr`，`gap: 16px`
- 每列结构：上方截图（border-radius 8px）+ 下方卡片（padding 8px 12px）
- 整列用 `.card-spotlight` + `.card-focus/.card-dim` 逐次高亮，图和卡片一起亮
- 卡片字号：来源 `0.58rem`，标题 `0.72rem`，描述 `0.62rem`
- **每张截图必须和下方卡片内容一一对应**，不能用无关截图
- 参考：Claude Code 彩蛋页（wesbos spinner + hex duck 代码 + feature flags 代码）

### ⑧ 代码展示讲解
- 适合：源码分析、配置文件解读、正则表达式展示
- 左边代码块（等宽字体 `Fira Code`、深色背景 `rgba(0,0,0,0.4)`、红/橙色边框），右边卡片逐次高亮解读
- 布局：`1.3fr 0.7fr`，`gap: 24px`
- 代码块：`border-radius: 12px`，`padding: 20px 24px`，`line-height: 2`，`font-size: 0.68rem`
- 代码行可用 `:class` 绑定 `card-focus` 实现逐行高亮
- 右侧卡片对应代码的不同区块，逐次解读
- 参考：Claude Code 脏话检测正则展示

### ⑨ 卡片流程讲解
- 适合：多步骤流程、因果链条、操作链路
- 横排卡片（带SVG图标+标题+描述）+ 箭头连接，逐步出现
- 和④图标讲解的区别：④用圆形小图标+标签，⑨用完整卡片，每步信息量更大
- 卡片宽度 `240px`，padding `18px`，SVG `52px`
- 箭头用 `&#10132;` + `.icon-show/.icon-hide` 控制出现
- clicks = 卡片数，第一张卡片绑定 `$clicks === 1`
- 参考：Claude Code 触发逻辑（骂人→正则匹配→记录日志）

### ⑩ 图文联动切换（Master-Detail）
- 适合：**多选一类内容**——安装方式/版本对比/平台切换/章节导览
- 每次 click 同时切换**左侧图**和**右侧文字卡**，图文绑定联动
- 左侧：多张图叠放在同一位置，用 `.slide-card` + `.slide-card-show/.slide-card-hide` 控制显示/隐藏
- 右侧：对应数量的卡片，用 `card-spotlight` + `card-focus/card-dim` 控制高亮
- **核心规则：图和卡片索引必须一一对应**（图1↔卡1，图2↔卡2，图3↔卡3）
- 布局：`grid-template-columns: 1.2fr 0.8fr`（图大卡小）或 `1fr 1fr`
- 左侧图容器用 `position: relative`，内部图用 `position: absolute; top: 0; left: 0`（首图可不加 absolute 作为占位）
- **进入页面时**：默认显示第一张图 + 所有卡片正常态（无高亮）
- **click 1**：第一张图保持显示 + 第一张卡高亮
- **click N（N≥2）**：第N张图显示 + 第N张卡高亮 + 其他卡 dim
- clicks 数 = 图/卡数
- 参考：Claude Code 入门「怎么安装」页（Desktop/Terminal/IDE 三种方式切换）

**图的 :class 绑定示例：**
```html
<!-- 默认态(clicks=0)和 click 1 都显示第一张图 -->
<img :class="$clicks === 0 || $clicks === 1 ? 'slide-card slide-card-show' : 'slide-card slide-card-hide'" src="/img1.png" style="... position: relative;" />
<img :class="$clicks === 2 ? 'slide-card slide-card-show' : 'slide-card slide-card-hide'" src="/img2.png" style="... position: absolute; top: 0; left: 0;" />
<img :class="$clicks === 3 ? 'slide-card slide-card-show' : 'slide-card slide-card-hide'" src="/img3.png" style="... position: absolute; top: 0; left: 0;" />
```

**卡片的 :class 绑定（和其他卡片高亮模式一致）：**
```html
<div :class="$clicks === 1 ? 'card card-spotlight card-focus' : ($clicks >= 2 ? 'card card-spotlight card-dim' : 'card card-spotlight')">...</div>
<div :class="$clicks === 2 ? 'card card-spotlight card-focus' : ($clicks >= 1 && $clicks !== 2 ? 'card card-spotlight card-dim' : 'card card-spotlight')">...</div>
```

### ⑪ 手把手图解教程（Annotated Walkthrough）
- 适合：**教小白做具体操作** —— 安装、登录、第一次使用、工具上手、APP 新手引导
- **核心价值**：把"抽象流程"变成"可照抄的视觉步骤"。观众不用理解概念，只要照着图做就行
- 布局：横向 2-4 步流程，每步包含：
  1. **序号圆**（橙色圆底白数字，28px）
  2. **步骤标题**（一行极简，如"下载"、"打开登录"、"第一句话"）
  3. **真实截图**（主体，占最多空间，圆角 10px + 阴影）
  4. **操作说明卡**（截图下方，一两句话，`card` 样式）
- 截图上必须加**引导标注元素**（annotation overlays）—— 这是这个模式的灵魂：
  - 橙色箭头指向关键按钮（弯箭头、直箭头、旋转箭头）
  - 橙色 badge "点这里" / "看这里" / "复制→粘贴→回车"
  - 高亮框/pulse 动画圈出关键区域
  - 箭头和 badge 要用品牌橙色 `#FF8C42`，保持整体统一
- 截图来源：
  - **官方产品页真实截图**（用 Playwright/browse 工具爬，要去掉弹窗干扰）
  - **HTML + CSS 模拟界面**（更可控，能自由加标注）
- 底部通常留一行"关键信息补充"（费用、前置条件、预期结果）
- 参考：Claude Code 入门 P10「你的第一次」（三步：下载→打开登录→第一句话）

**关键规则**：
- **每步只传递一个信息**，不要塞多个操作点
- **箭头/标注必须非常显眼**（橙色 + 高对比 + 可加 pulse 动画），观众视线要能立刻找到
- **序号要大要粗**（橙色圆底），让观众一眼知道这是第几步
- 步骤数**建议 2-4 步**，超过 5 步就考虑拆页或合并
- 截图下方的说明卡用极简语言，一两句话，不要讲原理

**制作流程**：
1. 每个步骤准备一张 HTML 模板（mock UI）或爬官方截图
2. Playwright 截图到 `public/stepN_xxx.png`
3. Slidev 页面用横向 grid 排列 N 步
4. 每列结构：序号圆 + 标题 + img + 说明卡

**📚 已记录的截图爬取技巧**（每期都会用到）：
- 隐藏产品页的通知弹窗：`js "document.querySelectorAll('[class*=\"news\"], [class*=\"toast\"], [class*=\"notification\"], [class*=\"popup\"]').forEach(n => n.style.display = 'none');"`
- 用 `viewport` 设为 1280x720 后再截图，保证一致性
- `screenshot --viewport` 只截可见区域，不要整页截屏

### ⑫ Remotion 动效片段
- 适合：数据变化动画、粒子特效、复杂转场、图表动画等 Slidev CSS 做不到的高级视觉效果
- **本质**：用 React + Remotion 写动效组件 → 渲染成 mp4 片段 → 在 FCP 中替换对应 Slidev 录屏段
- **不在 Slidev 中预览**，独立项目渲染
- 可用组件和效果索引见 `memory/reference_remotion_ecosystem.md`（13大类、100+资源）

**🎬 2026-05-13 升级: Remotion 从"讲解模式"升格为"平级成片引擎"**

之前 Remotion 是 Slidev 内一种讲解模式(第 ⑫ 种)。实测后用户发现这条路最有效"去 PPT 演示文稿味", 2026-05-13 起 Remotion 和 HeyGen HyperFrames / Seedance 2.0 **并列为平级成片引擎**, 都走 SKILL.md 「成片混轨」备选路径:

| 引擎 | 平级位置 | 何时换它 | 实测基线 |
|---|---|---|---|
| **Remotion** | 数据可视化页 / 账本 / 数字滚动 / Bar Race | 这页要"数字飞过来"的视觉冲击, Slidev 静态卡做不到 | 2026-05-03 回形针风 5/6 集 70-75% 味 |
| **HeyGen HyperFrames** | 钩子前 5-15s 真人/数字人开场 | 想要"开场就是人脸/动态画面"的成片感 | 2026-05-06 codex 15s 钩子 v3 跑通, prompt 留顶部空白 |
| **Seedance 2.0** | 转场 B-roll / 痛点场景化代入 | 想插 5s 实拍质感喘息片段, 让节奏柔化 | 应用视频 3C 带货线批量验证 |

三者都**只换画面源**, 文本/TTS/字幕/合规全部走 Slidev 主管道。详细的混轨触发词 + 混轨流水线在 SKILL.md 「输出 fcp 全套 · 成片混轨版」章节。

#### 工作流程
1. 确定哪一页/哪段需要 Remotion 动效（通常是数据页或转折强调页）
2. 在 `~/remotion-workspace/` 下编写 Remotion 组件（项目已创建，直接用）
3. 编写 React 组件，使用 `useCurrentFrame()` + `spring()` / `interpolate()` 驱动动画
4. `npx remotion render` 输出 1920x1080 mp4 片段
5. 该页 Slidev 仍正常录屏（作为兜底），FCP 中用 Remotion 片段覆盖替换

#### 常用场景 → 推荐组件
| 场景 | 推荐方案 | 来源 |
|------|---------|------|
| 百分比变化（70%→20%） | Circular Progress 环形进度条 | RVE |
| 柱状图对比/趋势 | Chart Animation 或 Bar+Line Chart | RVE / Prompt Showcase |
| 排名竞赛动画 | Bar Race Chart | 社区项目 |
| 数字滚动 | spring() + interpolate 自写 | Remotion 核心 |
| 时间线展开 | Rocket Timeline 风格 | Prompt Showcase |
| 粒子爆炸/转折强调 | Particle Explosion | RVE |
| 故障风/科技感 | Glitch Effect（burst模式） | 社区库 |
| 代码diff动画 | Code Hike 模板 | Remotion 官方 |
| 新闻标题高亮 | News Headline Highlight（OCR+rough.js划线） | Prompt Showcase |
| K线/曲线图 | @remotion/paths evolvePath() | 官方包 |
| 文字变形 | Text Morphing / Text Warping | 官方 Example |
| 背景氛围 | Matrix Rain / Liquid Wave / Noise | RVE / 官方包 |
| 转场遮罩 | Light Leaks（WebGL光晕） | 官方包 |

#### Remotion 片段命名规范
- 文件名：`remotion_{页码}_{描述}.mp4`，如 `remotion_07_chart.mp4`
- 分辨率：1920x1080，30fps，与 Slidev 录屏一致
- 时长：匹配对应段的 TTS 音频时长（可略长，FCP 裁剪）

#### 注意事项
- Remotion 个人免费，公司（>3人）需 License
- 首次使用需安装：`npx create-video@latest`
- 预览用 `npx remotion studio`（本地 Web UI）
- 不要在每期都用——只在静态卡片无法表达的场景使用，避免过度复杂化流程

### ⑬ 动画讲解 · Playwright recordVideo
- 适合：演示一个工具的"使用流程"(搜索/生图/聊天/终端命令/出笔记...)——**替代过去的 3 张静态 PNG clicks 切换**
- **本质**：写一个自跑时间轴的 mock HTML → Playwright headed 浏览器打开 + `recordVideo` → 录成 webm → ffmpeg 转 mp4 → 在 slides.md 里用 `<video autoplay loop muted playsinline preload="metadata">` 嵌入
- **为什么发明这个**：纯 PPT 静态卡片被 VideoGuardian 算法判"低信息密度+非原创+同质化",画面全是矢量 SVG,和搬运号特征一致。动画 mp4 是**真实光栅渲染流**,有帧间运动、动画缓动、CSS transform 变化,算法识别为"动态原创内容",PPT 占比天然下降,拯救画质低重复搬运标签。
- **2026-04-12 OpenClaw 六 Skill 首次实战**:P3-P8 六个 skill 页全部从 3 张 PNG 切换改成 video 嵌入,P1/P2/P9/P10 保持静态 PPT,纯 PPT 占比从 100% 降到约 40%

#### 工作流程

```
1. 基于现有的 public/lobster_*.html(静态 mock)复制一份为 public/{name}_animated.html
2. 改造 HTML:
   - 初始状态所有元素 opacity: 0 / transform: translateX(-30px) 等
   - 加 CSS class .show 定义显示状态
   - 底部 <script> 写自跑时间轴:async function run() + sleep() 链式触发 .show
   - 总时长 6-7 秒(留 0.5s buffer)
3. node scripts/record_animated.js <name> 7000
4. 自动输出 public/videos/<name>.mp4
5. slides.md 对应页把 <img :class="$clicks===0/1/2">×3 改成单个 <video>
```

#### mock HTML 时间轴模板(抄这个)

```html
<style>
/* 元素初始都隐藏 */
.src-card { opacity: 0; transform: translateX(-30px); transition: opacity 0.5s, transform 0.5s; }
.src-card.show { opacity: 1; transform: translateX(0); }
/* 逐字打字用 span + JS 逐字写入,光标单独用 CSS 闪烁 */
.cursor { animation: blink 0.9s infinite; }
@keyframes blink { 0%, 50% { opacity: 1; } 51%, 100% { opacity: 0; } }
</style>

<script>
const sleep = ms => new Promise(r => setTimeout(r, ms));
(async () => {
  await sleep(500);                             // 初始留白 0.5s
  for (const ch of '帮我搜 AI 新动态') {        // 逐字打字(每字 ~200ms)
    typed.textContent += ch;
    await sleep(200);
  }
  await sleep(400);                             // 停顿
  box.classList.add('flash');                   // 按钮按下高亮
  await sleep(250);
  box.classList.remove('flash');
  await sleep(150);
  document.getElementById('r1').classList.add('show'); await sleep(500);
  document.getElementById('r2').classList.add('show'); await sleep(2000);
})();
</script>
```

#### 录像脚本(通用)

`scripts/record_animated.js`:
```javascript
const { chromium } = require('playwright');
const { execSync } = require('child_process');

const name = process.argv[2];
const duration = parseInt(process.argv[3] || '7000', 10);
const HTML_PATH = `public/${name}_animated.html`;
const VIDEO_DIR = `tmp_video/${name}`;
const OUT_MP4 = `public/videos/${name}.mp4`;

(async () => {
  const browser = await chromium.launch({ headless: true });
  const context = await browser.newContext({
    viewport: { width: 1280, height: 720 },
    deviceScaleFactor: 2,
    recordVideo: { dir: VIDEO_DIR, size: { width: 1280, height: 720 } }
  });
  const page = await context.newPage();
  await page.goto('file://' + require('path').resolve(HTML_PATH));
  await page.waitForTimeout(duration);
  await page.close();
  await context.close();  // webm 写盘
  await browser.close();

  const webm = require('fs').readdirSync(VIDEO_DIR).find(f => f.endsWith('.webm'));
  execSync(`ffmpeg -y -i ${VIDEO_DIR}/${webm} -c:v libx264 -pix_fmt yuv420p -preset slow -crf 20 -movflags +faststart ${OUT_MP4}`);
})();
```

#### 嵌入 slides.md 模板

**关键点**:保留右侧 `clicks: 2` 驱动卡片高亮,只把左侧 3 张 PNG 换成 1 个 video。**视频循环自播放,不受 clicks 影响**;`clicks` 仅控制右侧两张要点卡片的高亮切换。

```markdown
---
clicks: 2
---

<!-- PAGE X · SkillName -->
<div style="position: absolute; inset: 0; display: grid; grid-template-columns: 1.25fr 0.75fr; gap: 36px; padding: 40px 56px 130px; align-items: center;">
<div style="position: relative; width: 100%; aspect-ratio: 16/9;">
<video src="/videos/{name}.mp4" autoplay loop muted playsinline preload="metadata" style="width: 100%; height: 100%; object-fit: contain; border-radius: 18px; position: absolute; top: 0; left: 0;"></video>
</div>
<div style="display: flex; flex-direction: column; gap: 14px;">
<!-- 右侧 SKILL 标签、标题、副标、两张 card 保持原 clicks 高亮逻辑 -->
</div>
</div>
```

video 标签五个关键属性缺一不可:
- `autoplay` — 进入 slide 就播放
- `loop` — 循环播放(视频 6-7 秒,台词可能 8-15 秒,必须循环)
- `muted` — 静音(autoplay 的前提,Chrome 不允许带声自动播放)
- `playsinline` — iOS Safari 下不全屏弹出
- `preload="metadata"` — 只预加载时长/尺寸,不预加载正片,降低 slidev 整体 RAM

#### 动画页台词节奏要求(narration 相关)

**动画页的 init 段台词必须极短(10-13 字),TTS 约 3 秒**。

原因:视频动画是自跑时间轴(约 6-7 秒完成一轮),如果 init 段背景介绍太长(6-10 秒),观众在视频动画完成后还要继续听台词,视频已经在循环第二轮,产生"背景还在介绍但画面已经重放"的违和感。

**对策**:
- init 段:只点名 skill 名 + 一句价值(例:"第一个,博查搜索,国内版的 Tavily")
- 原本的背景介绍下沉到 c1 段开头(例:"OpenClaw 默认的海外联网工具在国内延迟高中文差,博查直接替代。用法很简单...")
- c1/c2 段长度和动画循环节奏对齐

#### 服务器基建(预览时需要)

本地预览 slidev 嵌入多个 video 时,Python 默认 http.server 会卡,因为:
1. 单线程 — 并发视频请求排队
2. 不支持 HTTP Range — 视频必须整文件下载才能播

**解决**:`/tmp/spa_server.py` 已升级为多线程 + Range 支持版本(`ThreadingMixIn` + `handle_range()` 方法),用:

```bash
python3 /tmp/spa_server.py dist 8765
```

#### 文件结构

```
public/
  {name}_animated.html   # mock UI + 自跑时间轴(每个 skill 一个)
  videos/
    {name}.mp4           # 录像输出,1280×720 @25fps h264,约 200-330KB
scripts/
  record_animated.js     # 通用录像脚本
tmp_video/               # webm 中间产物,可删
```

每期视频约 200-330KB。六个 skill 加起来约 1.5MB,不构成负担。

### ⑭ CSS 内联对比动画 · $clicks 驱动(2026-04-12 Hermes 对比视频首创)

- 适合：**对比/测评类视频**——左侧上下分屏展示两个工具的操作差异，右侧卡片逐次高亮
- **本质**：不用 `<video>` 标签，直接在 slides.md 里写内联 HTML + CSS animation，用 `$clicks` 切换状态
- **为什么发明**：⑬ 的 video loop 方案有"循环尴尬"问题——台词还没讲完动画就重放了。CSS 方案动画由点击触发，天然和台词同步

#### 三个状态

| $clicks | 上半(产品A) | 下半(产品B) | 右侧卡片 |
|---|---|---|---|
| 0 (init) | 完成态静态展示 | 完成态静态展示 | 两卡正常 |
| 1 (高亮A) | **从头播放动画** | **空(opacity:0)** | A卡高亮 |
| 2 (高亮B) | 冻结在完成态 | **从头播放动画** | B卡高亮 |

#### CSS 核心机制

```css
/* 默认：所有元素可见 */
.cmp-el { opacity: 1; transform: translateY(0); }

/* 播放：元素从隐藏逐个出现，animation-delay 由内联 style 控制 */
.cmp-play .cmp-el {
  opacity: 0; transform: translateY(8px);
  animation-name: cmpIn;
  animation-duration: 0.45s;
  animation-timing-function: cubic-bezier(0.22, 1, 0.36, 1);
  animation-fill-mode: forwards;
  /* 不设 animation-delay，让内联 style="animation-delay: Xs" 生效 */
}

/* 空：隐藏一切 */
.cmp-empty { opacity: 0 !important; }
```

**关键**：用 `animation-name/duration/fill-mode` 长格式，不用 `animation` 短格式，否则会覆盖内联的 `animation-delay`。

#### slides.md 模板

```html
<div :class="$clicks === 1 ? 'cmp-half cmp-play' : 'cmp-half'" style="margin-bottom: 8px;">
<div class="cmp-el cmp-file-header" style="animation-delay: 0s;">📄 CLAUDE.md</div>
<div class="cmp-el cmp-code-line" style="animation-delay: 0.8s;"># 项目偏好</div>
<div class="cmp-el cmp-code-line" style="animation-delay: 1.6s;">- 用 TypeScript</div>
<div class="cmp-el cmp-save-badge" style="animation-delay: 3.5s;">⌘S 已保存 ✓</div>
</div>
```

每个 `animation-delay` 按 TTS 时长均匀分配（如 c1=5.1s，4 个元素则 0/1.3/2.6/3.9s）。

#### 录屏注意

CSS 动画页录屏时，必须**先到前一个 click 状态，标记 keepStart，再按 ArrowRight 触发动画**——确保动画从第一帧被捕获：

```javascript
// 预按到前一状态
const preClicks = seg.clickIndex - 1;
for (let c = 0; c < preClicks; c++) {
  await page.keyboard.press('ArrowRight');
  await page.waitForTimeout(150);
}
// keepStart → 立即触发目标动画
const keepStartMs = Date.now();
await page.keyboard.press('ArrowRight');
await page.waitForTimeout(dur * 1000 + 300);
```

与 ⑬ 的区别：⑬ 是先按完所有 ArrowRight 再 keepStart（因为 video 会被 reset 到 0）；⑭ 是 keepStart 后才按最后一次 ArrowRight（CSS animation 触发即不可逆）。

#### 白边裁切（抖音必做）

Slidev 渲染边缘有 1-2px 抗锯齿白边，上传抖音后可见。ffmpeg 加 crop filter：

```
-vf "crop=in_w-4:in_h-4:2:2,scale=1920:1080:flags=lanczos"
```

四边各裁 2px 再缩回 1920x1080，写入 record_video.js 的 ffmpeg 命令。

### ⑮ SVG 原创插图封面

- 适合：AI 生图额度用完、或想要原创 IP 形象时
- **做法**：直接在 cover HTML 里写 `<svg>` 画卡通角色，Playwright 截图
- **2026-04-12 Hermes 对比视频实战**：SVG 画了一个卡通龙虾（大钳子+虾尾分节+大眼萌+抱笔记本+冒汗），配合散布大字做封面
- **要点**：
  - 先画好 16:9 版，SVG 代码复制到 9:16 和 6:7 版复用
  - 角色特征要鲜明（龙虾=大钳子+虾尾+触角，缺一个就像蟑螂）
  - `filter: drop-shadow()` 给角色加发光氛围感

### 对比/测评类视频的特殊规则（2026-04-12 加入）

1. **内容必须平衡**：每个对比维度，双方都写正面表述（A 的优势 vs B 的优势），不能每条都是 A 赢
2. **产品名要准确**：做视频前先确认中文社区对产品的通称（如"小龙虾/龙虾"= OpenClaw，不是 Claude Code）
3. **发布前派 agent 审查**：至少 3 个 agent 分别查内容准确性、小白可理解性、社区术语正确性
4. **合规额外注意**：对比视频容易触发"广告投放规范"（多品牌名），封面/片尾加"非广告，个人分享"

#### 兼容性

- Slidev `<video>` 标签完全支持,不需要任何插件
- autoplay 必须配合 muted,Chrome/Safari 策略
- 录屏(#58 `record_video.js`)时注意:Playwright 打开 slide 后先让视频从 0 开始播放再开始计时,否则录到的是视频循环中间的某一帧起始

## 讲解页通用规则
- 标题区：step-number `2rem` + title `1.6rem`，margin-bottom `16px`
- 整页 padding：`40px 64px 120px`（字幕安全区）
- 卡片描述尽量合成一行（用顿号连接），避免超出安全区
- **逐次高亮每次只高亮一行**，不要一次高亮多行。内容多就减少行数，每行信息量做大
- **进入页面时不高亮任何卡片**（$clicks===0 时全部正常显示），按第一次右键才开始高亮第一个。即 clicks 数 = 卡片数（不是卡片数-1），第一张卡片绑定 $clicks===1 而不是 $clicks===0
- 不同页面不要重复展示相同信息

## 🚨 叙事结构规则（重要！不同视频类型用不同模板）

**根本问题**：不要默认套"介绍类"模板做"教程类"视频。

### 两种叙事模板

**① 介绍类视频**（推销产品、报道事件、科普概念）：
```
封面 → 问题/痛点 → 这是什么 → 它有什么特性 → 真实案例 → 总结 → CTA
```
安装/上手放在**最后**作为行动号召。适合"让观众了解一下"类视频。

**② 教程类视频**（教人上手工具、保姆级教程、新手入门）：
```
封面 → 这是啥（3-5秒） → 怎么装/怎么开始 → 装好了能做啥 → 使用心法 → 总结
```
**安装/上手必须放在能力展示之前**。适合"让观众真的用起来"类视频。

### 判断标准

- 视频标题含"教程"、"入门"、"上手"、"怎么用"、"新手"、"保姆级" → **教程类**
- 视频标题含"介绍"、"拆解"、"测评"、"盘点"、"分析" → **介绍类**

### 教程类视频的核心原则

**观众从 P3 开始就在问"那我怎么开始？"，必须立刻解决这个紧迫感。**

- ❌ 错：介绍 → 6个能力 → 心法 → 安装 → 总结（观众在"很强但我不知道怎么用"的尴尬里等了 5 页）
- ✅ 对：介绍 → 安装（五分钟搞定）→ 6个能力 → 心法 → 总结（每一步观众都有"我可以做到"的感觉）

### 整合多个 reviewer 反馈时的规则

**不要逐条采纳，要先找共性**。

多个审阅者（agent/user）提出的反馈如果都指向同一个方向，共性背后往往是**叙事结构问题**，而不是"三个独立的小修改"。先问自己："这三条反馈加起来，是在告诉我哪里的根本结构错了？"

**案例**：ClaudeCode 入门教程第一版，3 个 agent 分别说：
- "安装页在心法后面，顺序反了"
- "前面九页都没让我看到输入框就开始讲 /clear"
- "看完不知道值不值得花时间学"

三条反馈的共性 = **"安装应该前置"**，这是叙事结构错误。当时我把它们当成三个独立小问题处理，治标没治本。

## 垂直居中规则（重要！防止内容向上堆积）

**问题**：默认情况下 `position: absolute; inset: 0; padding: 40px 64px 120px;` 的容器，内容会从顶部开始堆积，底部留白一大片，视觉上非常空。

**必修解决方案**：所有讲解页外层容器必须加 **flex column**，用 `flex: 1` 让内容区吃掉剩余空间并垂直居中。

```html
<!-- ❌ 错误：内容堆在顶部，底部空白 -->
<div style="position: absolute; inset: 0; padding: 40px 64px 120px;">
  <div>[title]</div>
  <div style="display: grid; ...">[cards]</div>  <!-- 自然堆在上方 -->
</div>

<!-- ✅ 正确：标题顶部，内容吃掉剩余空间居中 -->
<div style="position: absolute; inset: 0; padding: 40px 64px 120px; display: flex; flex-direction: column;">
  <div>[title]</div>
  <div style="flex: 1; display: flex; align-items: center;">
    <div style="width: 100%; display: grid; ...">[cards]</div>
  </div>
</div>
```

**关键点**：
1. 外层 `display: flex; flex-direction: column;`
2. 内容区用 `flex: 1` 吃掉剩余空间
3. 内容区再用 `display: flex; align-items: center;` 垂直居中
4. 最内层包 `width: 100%` 让 grid/flex 铺满
5. 卡片内边距适当加大（如 `padding: 28px 20px` 而非 `20px`），让卡片本身更"撑"起来

**每期自检**：检查每张讲解页截图，确保**底部没有大面积空白**。如果有，就是没加 flex 居中。

## Slidev Markdown 语法规则（重要）
- **用 `:class` 不用 `:style` 对象**（`:style` 的花括号会触发 markdown 解析乱码）
- **禁止 `v-show` / `v-for`**（在 markdown 中不稳定）
- 带 `:class` 的 div **必须写在一行内**，不能换行
- HTML 块之间**不要留空行**（空行会断开 HTML 上下文）

## 片尾页（固定模板，逐字复制，只改变量）
```html
<div style="position: absolute; inset: 0; display: flex; flex-direction: column; align-items: center; justify-content: center; padding-bottom: 120px; gap: 0;">
  <img src="/avatar.jpg" class="avatar" style="width: 140px; height: 140px; margin-bottom: 24px;" />
  <div class="anim-hero" style="font-size: 3rem; font-weight: 900; color: var(--quqi-white); margin-bottom: 20px; letter-spacing: -0.02em;">
    下期见
  </div>
  <div class="anim-fade-up delay-2" style="font-size: 1rem; color: var(--quqi-gray-light); margin-bottom: 8px;">
    有问题丢评论区 · <span style="color: var(--brand-orange);">@your_handle</span>
  </div>
  <div class="anim-fade-up delay-3" style="font-size: 0.8rem; color: var(--quqi-gray);">
    内容整理自 @[原作者] 原帖 · 侵删
  </div>
</div>
```
每期只改 `@[原作者]`。**其他任何文字、样式、class 都不要动。**

## 截图素材规范
- **自己用 Playwright 截图**，不让用户手动做
- **所有截图必须去掉 X 平台 UI 元素**：
  - 封面截图：裁掉作者头像/名字/订阅栏，只保留封面图+标题+互动数据
  - 文章内容截图：**必须去掉"← 文章"导航栏**，只保留纯文字内容
  - 截之前先确认区域内无任何平台导航/按钮
- 资料展示：优先截原文内容做展示，不自己做总结图
- 截图保存到 `public/` 目录

## PPT 完成前自检清单（必须全部通过才能给用户看）

写完 slides.md 后，逐条检查以下内容。**前 9 项是基础自检, 后 10 项是合规硬红线自检(2026-04-11 新增)**:

### 基础自检

| # | 检查项 | 怎么查 |
|---|--------|--------|
| 1 | **字幕安全区** | 所有页面 padding-bottom ≥ 120px，内容不超过画面上方85% |
| 2 | **空白页** | 检查 `---` 分隔符，不能有连续三个 `---`（会产生空页） |
| 3 | **片尾页存在** | 最后一页必须是片尾（下期见+avatar），且有 `---` 分隔 |
| 4 | **截图无平台UI** | 所有截图不含"← 文章"栏、作者头像、订阅按钮等X平台元素 |
| 5 | **clicks 对应** | 有 `:class` 绑定的页面必须有对应的 `clicks: N` frontmatter |
| 6 | **PAGE 注释正确** | 注释里的页码和实际 Slidev 页码一致 |
| 7 | **乱码检查** | 带 `:class` 的 div 必须写在一行内，不能有空行断开 HTML |
| 8 | **大字报检查** | 不能有纯大字居中、内容稀少的页面，必须有实质内容 |
| 9 | **原图/插图** | 至少两处资料展示（截图或插图），不能全是文字卡片 |
| 9.5 | **模拟界面数字用阿拉伯** | PPT 模拟终端/配置/命令行时，数字必须用阿拉伯数字（如 `max_turns: 90`），不能写中文"九十"。观众照着画面操作，中文数字会误导。台词里读中文是 TTS 的事，画面必须和真实操作一致 |
| 9.6 | **教程类依赖闭环（2026-04-16 加入）** | 教程视频里出现的每条命令/工具（git clone / docker run / hermes / pip / npm 等），都要在前面的页面里先"安装"或"确认已有"。如果视频里只出现"跑脚本"却没讲脚本依赖什么，观众照做会中途卡住。做法：列出所有执行命令 → 反推依赖链 → 确认每个依赖都在前面有"装过/验证过"的对应步骤。这期 Hermes Win 教程漏掉了 git 就是典型反例 |

### 🚨 合规硬红线自检(2026-04-11 新增,与视频合规 skill 一致)

| # | 检查项 | 硬指标 | 怎么查 |
|---|--------|--------|--------|
| 10 | **正文字号** | ≥53px | grep slides.md 里所有 `font-size`, 低于 53px 的全改 |
| 11 | **主标题字号** | ≥96px | 封面/讲解页主标题都要 ≥96px |
| 12 | **代码/终端字号** | ≥40px(1080p),推荐 48px | mock HTML 里的代码块/终端日志字号检查 |
| 13 | **聊天气泡** | 高 ≥64px,字号 ≥32px | lobster_feishu 类聊天 mock |
| 14 | **图标尺寸** | ≥32px,推荐 48px+ | mock 里的小图标全部放大 |
| 15 | **单屏字数** | ≤60 字 | 每页人工数一遍,超过拆页 |
| 16 | **代码行数** | ≤6 行/屏 | 超过拆页或 clicks 逐条 |
| 17 | **并列要点数** | ≤5 条/页 | 超过改版式 |
| 18 | **对比度** | 正文 ≥4.5:1, 代码 ≥7:1 | 用 contrast-ratio.com 检查危险配色 |
| 19 | **PPT 占比** | 纯 PPT 全屏 ≤50% | 检查讲解模式多样性, 至少混用 3 种讲解模式 |
| 20 | **720p 实机验证** | 手机播放清晰 | 导出小样 720p mov, 手机实机播放一遍 |

**尤其针对 mock HTML (lobster_*.html / 代码截图 / 终端 / 聊天窗口)**:

- 代码块: 背景 `#1a1a1a` 或更深, 文字 `#00FF00`(亮绿)或 `#FFD700`(亮黄), 对比度 ≥7:1
- 终端日志: 一屏 ≤4-6 行, 字号 ≥40px, 用颜色区分命令行(黄)/输出(白)/错误(亮红)
- 聊天气泡: 左右气泡用鲜明色(蓝 #4A90E2 或绿 #7CB342)+白字, 不要灰色
- 图标+标签: 图标 ≥48px, 标签 ≥32px

**任何一项不过**, 必须改到过为止, 不能发布。

如果有问题，自己修好再发给用户。不要让用户发现这些基础问题。

## 音频段数计算
- 无 clicks 的页面 = 1段音频
- 有 `clicks: N` 的页面 = 1段（初始画面）+ N段（每次点击高亮）
- 总段数决定后续 TTS 合成和录屏的数量

---

## 🎨 白底主题经验（2026-04-13 Hermes 教程视频踩坑总结）

### Slidev CSS 顽固缓存

改 `style.css` 之后新变量不生效，即使删 `.vite` 和 `.slidev` 也没用。Slidev 会缓存已加载过的 CSS 文件名。

**解法**：把 `style.css` 改名（如 `theme.css`），引用路径也改，强制 Slidev 重新编译。

### Slidev 默认主题背景会覆盖自定义

Slidev 的 `.slidev-slide-container` 自带背景色（默认深色），会遮住 `.slidev-layout` 的自定义背景。只改 `.slidev-layout` 不够。

**解法**：CSS 里用 `!important` 同时覆盖多个层级：
```css
html, body, #app, .slidev-slides, .slidev-slide-container, .slidev-layout {
  background-color: #F7F7F5 !important;
  background-image: <grid-pattern> !important;
}
```

### 封面页（cover layout）需要单独处理

Slidev 第一页用的是 `cover` layout，它的背景规则独立，`.slidev-layout` 的背景设置不生效。

**解法**：直接在封面外层 div 上内联 `background-color` + `background-image`（grid）。

---

## 🔍 发布前必做：多 agent 审查（2026-04-13 教训）

上期因为"五万 Skill vs 五千 Skill"前后不一致被骂。这期提前派 agent 审查，发现了：
- GitHub stars 实际 7 万（说成 6 万低估了）
- gpt-oss:20b 上下文 128K（说成 131K）
- "两百多个模型"归属错（是 OpenRouter 的，不是 Hermes 自有）

**必做的两种 agent 审查**：

1. **技术准确性 agent**：联网查官方文档 + GitHub API，验证数字、协议、命令、模型名
2. **逻辑一致性 agent**：检查 PPT 和台词前后数字是否一致，产品名大小写拼写是否统一

**加上 3 个小白视角的 agent**（大学生零基础 / 产品经理 / 前端程序员），审查内容完整性和可理解性。

在 TTS 合成前做，改动成本最低。

---

## 🔄 改一张卡要重录整页

多卡片高亮系统（`.card-spotlight`）下，3 张卡片在不同 click 状态共享同一套 DOM，只是高亮的卡不同。

**改任一卡的文字 → 所有 click 状态的录屏都得重录**（因为每个录屏都显示那张被改了文字的卡）。

不能只录被改的那一段。

---

## 🎨 Hook 设计规律（参考 V1/V2/V3 分析）

**封面不能是"标题卡"**：纯居中 emoji + 文字像企业 PPT 首页，留存极低。

**参考视频的规律**：
- 上方大字（标题/金句，168px+）
- 下方场景（插画 + 角色 + 徽章）
- 底部字幕（台词同步显示）

**Hook 流程**（代入感强）：
- 痛点引入（"还在折腾 X 吗"）
- 反转宣布（"现在有新的 Y 了"）
- 场景化代入（"朋友甚至花钱找人装"）
- 承诺引导（"其实你自己就能搞定"）

---

## 🧨 Slidev 技术坑(2026-04-29 PocketOS 删库视频踩)

### 坑 1: `min-height: 0` + flex column 内 grid stretch = 高度坍缩
- **现象**: `cmp-half` 卡片 `offsetHeight = 0`, 内容看不见但 DOM 存在 + 子元素 opacity:1 / display: block
- **原因**: 父容器是 `display: flex; flex-direction: column;` + 子 grid 设了 `min-height: 0`, 让 stretch 的高度计算坍塌为 0
- **修法**: flex column 容器内的 grid 子元素**不要加 `min-height: 0`**, 直接让 `flex: 1; align-items: stretch` 接管高度
- **诊断脚本**: capture 前 `page.evaluate(() => document.querySelectorAll('.cmp-half').forEach(h => console.log(h.className, h.offsetHeight)))` — 出现 h=0 立刻去掉 min-height: 0

### 坑 2: emoji 渲染成方框
- **现象**: 👤 🏢 💼 等"人物/建筑"类 emoji 在某些 Slidev build 后字体不支持 → 渲染为 ⬜
- **修法**: chat 气泡 prefix 改用文字 + 配色("客户"灰色 / "前台"橙色), 不用 emoji
- **兼容好的 emoji**: 📢 🔒 🔑 ✋ 🧠 📝 🔍 ⚠️ 💥 🥚 📱 🚨 这种基础情绪/物体 emoji 一般 OK
- **不兼容**: 👤 🏢 💼 🧑‍💻 这种 ZWJ 组合 / 人物职业类

### 坑 3: Playwright capture rights 计算公式
- **公式**: `rights = 1(进入这页) + N(clicks 数)`, 但 P1 是首页不需要 ArrowRight
- **正确**: P1 rights=0; P2 clicks=0 → rights=1; P3 clicks=3 → rights=4
- **错误**: P3 写 rights=3 → 只触发 2 个 click, 底部 spotlight 不出
- **写脚本时必须注释清楚**:
  ```js
  { num: 3, rights: 4 },  // 1 进入 + 3 clicks
  { num: 4, rights: 4 },  // 1 + 3
  { num: 5, rights: 1 },  // 1 + 0(无 clicks)
  ```

### 坑 4: build --out 路径嵌套陷阱
- **现象**: `slidev build projects/X/slides.md --out projects/X/dist` 实际生成 `projects/X/projects/X/dist/`
- **原因**: slidev cwd 已经在 projects/X, 再加相对路径 `projects/X/dist` 就嵌套了
- **修法**: 用绝对路径输出 `--out /tmp/slidev_dist_X` 或 `--out $(pwd)/dist`

### 坑 5: SPA path 路由 404 / hash 路由不稳
- **现象**: `python -m http.server` 不支持 SPA fallback 到 index.html, `/1 /2 /3` 全 404; Slidev hash 路由 `/#/N` 也不一定触发完整 click
- **修法**: capture 从 `/`(根) 启动, 用键盘 ArrowRight 翻页, **不要**用 path 跳页或 hash 跳页

### 坑 6: cmp-play 元素级 CSS animation 在 vue class 切换时不稳
- **现象**: cmp-half 切到 cmp-play 后, 应该播放 `animation: cmpIn`, 但截图显示部分元素 opacity:0 — 动画没正确触发
- **原因**: vue class 切换瞬间, cmp-el 默认 opacity:0 → animation-fill-mode: forwards 时序混乱(transition 0.4s 切到 0 + animation-delay 后再播 = 闪烁/丢帧)
- **修法**: **不做元素级 entrance 动画**(memory `video_feedback_visual_variation_audience_pov` 也明示用户不要 fadeUp/typewriter), 直接 `cmp-el opacity: 1` 默认显示, 只保留卡级 spot-dim/spot-focus 切换

### 坑 7: build 后内容溢出 1080 但 dev 模式看不出
- **现象**: dev server `slidev xxx.md --port 3030` 浏览器自动适应 viewport 缩放,看不出溢出; build + capture 1920×1080 才发现底部内容被裁
- **修法**: 写完 PPT 必跑 `node capture.js` 截 9 张图严格 1920×1080 自检, 不能只看 dev server 翻页效果
- **每页内容总高度 ≤ 1080 - 顶 40 - 底 110 = 930px**, 卡片 + 标题 + 金句 加起来不能超

### 坑 8: 派 agent 写文件被权限拒绝
- **现象**: 派 general-purpose agent 让它 Write `/tmp/X.js` 可能被权限拒(系统不允许 agent 写文件)
- **修法**: 不派 agent 写脚本, Claude 自己用 Bash + cat heredoc 写, 例:
  ```bash
  cat > /tmp/cap.js <<'EOF'
  const { chromium } = require('playwright');
  ...
  EOF
  node /tmp/cap.js
  ```


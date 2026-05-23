# 封面图制作技能

视频完成后制作三版封面图。严格按以下规范执行。

## 🚨 截图导出必读 · 用 capture_covers.js,不要手写 Playwright

**截图前**: `cp public/cover-*.html dist/` 然后:

```bash
node scripts/capture_covers.js              # 默认 SPA on 8765, 输出 ~/Desktop
node scripts/capture_covers.js --port 3000  # 自定义端口
```

脚本会:
- hardcode clip `{x:0, y:0, width:1920, height:1080}` (绕过踩坑)
- 验证三张输出都是 1920×1080,不通过自动 exit 1

**踩坑历史(已踩 3 次)**: 6x7 / 9x16 的 content-area 是 926/810px 宽。如果手写 Playwright 用 `el.screenshot('.canvas')` 会输出 926×1080 / 810×1080,违反"三张全 1920×1080(中央 content-area + 两侧黑边)"规则,平台显示出问题。`capture_covers.js` 把这个错误机制化挡住,以后**不要手写 Playwright snippet 截封面**。

详见 memory: `video_feedback_cover_full_canvas`

---

## 三版封面
- **16:9 横版**：`public/cover-16x9.html`，左卡牌右大字
- **9:16 竖版**：`public/cover-9x16.html`，上卡牌下大字，两侧黑边
- **6:7 竖版**：`public/cover-6x7.html`，样式同 9:16，但 content-area 改为 6:7 比例

## 固定风格（不要改）
- 黑底 #0a0a0a
- 底部火焰渐变：`rgba(255,80,0,0.15)` → 透明
- 大字橙金色 #FFB84D，高亮 #FF8C42，粗体，文字发光
- 宝可梦卡牌框（poke-card），**无光晕**
- 图片用封面页的推文截图（article_header.png）
- pill 标签：视频主题关键词
- 底部 @your_handle 签名（9:16版）

## 16:9 关键布局参数
```css
body {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 0px;
  padding: 0 120px 0 160px; /* 图文靠近 */
}
.right { padding-left: 0px; }
.poke-card img { width: 480px; }
.title { font-size: 82px; }
```

## 9:16 关键布局参数
```css
.content-area { width: 810px; height: 1080px; } /* 居中在1920x1080画布 */
.poke-wrapper { top: 5%; }
.poke-card img { width: 460px; }
.text-area { margin-top: 320px; }
.title { font-size: 80px; }
```

## 6:7 关键布局参数（样式同 9:16，比例不同）
```css
.content-area { width: 926px; height: 1080px; } /* 6:7 比例居中在1920x1080画布 */
.poke-wrapper { top: 3%; }
.poke-card img { width: 480px; }
.text-area { margin-top: 300px; }
.title { font-size: 78px; }
```

## 每期需要改的
1. 标题文字（.title 内容）
2. tag 文字（如 "AI科普 · Claude Code"）
3. pill 标签（如 "最佳实践精华"）
4. 图片（article_header.png 已在截图步骤更新）
5. meta 信息（@原作者）

## 🚨 封面文案改动 → 必须三处一致性 cross-check (2026-04-26 踩坑诞生)

**事故复盘**: 用户最后一刻把封面副标 "/ 三分钟教程 /" 改成 "/ 新手教程 /", 但台词第一句和 PPT 封面页内副标都是 "三分钟教你接好" / "三分钟学会"。**用户发完视频才发现钩子词对不上,封面说"新手教程",成片张口"三分钟"**。整个开场崩了。

**根因**: 封面改文案当成纯视觉装饰任务, 没意识到"三分钟"是台词、PPT 内页、封面**三处共享的钩子契约**, 改一边必须三处一起改或回滚。

**硬规矩**: 任何时候用户改封面文案 / 加 tag / 改钩子词, 改完立刻跑下面 grep 三处:

```bash
PROJ=~/slidev-workspace/projects/{项目名}
NARRATION=~/Desktop/{项目名}_台词_{日期}.md

# 把封面里出现的关键钩子词都列出来(数字/教程类型/产品名)
PATTERN='[一二三四五六七八九十]+[分秒][钟]?|[0-9]+[分秒][钟]?|新手|进阶|教程|实测|盘点|对比|入门|手把手|保姆级'

grep -oE "$PATTERN" $PROJ/public/cover-*.html | sort -u
grep -oE "$PATTERN" $NARRATION | sort -u
head -100 $PROJ/slides.md | grep -oE "$PATTERN" | sort -u
```

**判定**: 三处输出的钩子词集合**必须一致**。出现"封面说 X / 台词说 Y"这种分歧 → **立刻报告用户,让用户拍板取一个版本,三处同步**, 千万别自己沉默把封面发出去。

**封面文案 ≡ 台词第一句 ≡ PPT 封面页主副标** —— 三处不一致就是事故。每次封面文案动了都要回头扫这三处。

## 截图方式

### 🚨 硬规则（2026-04-17 OpenClaw 六命令踩坑两次补入）

**三张封面输出 PNG 全都是 1920×1080 画布,不管是 9:16 还是 6:7 都一样。** 不要想着"裁到 content-area 边界省空间" —— 9:16 / 6:7 的视觉比例是**通过中间 content-area 居中 + 两侧黑边**来呈现的,不是通过裁切实现。

**clip 固定写死**:
```javascript
const CLIP = { x: 0, y: 0, width: 1920, height: 1080 };  // 三张都用这个,别算
await page.screenshot({ path: outPath, clip: CLIP });
```

| 输出文件 | 尺寸 | content-area | 黑边 |
|---|---|---|---|
| cover_16x9.png | 1920×1080 | 满屏 | 无 |
| cover_9x16.png | **1920×1080** | 810×1080 居中 | 左右各 555px |
| cover_6x7.png | **1920×1080** | 926×1080 居中 | 左右各 497px |

**踩坑过程**:第一次以为要裁成 810×1080,第二次仍误裁 → 用户两次纠正"三张全 1920×1080,9:16 / 6:7 是画布里的内容区比例不是输出尺寸"。归档里 `Hermes_Win教程_20260416/cover_*.png` 是标准参考,三张全 1920×1080。

### 基础用法
用 Playwright 访问 HTML(file:// 或 dev server 都行):
```javascript
await page.setViewportSize({ width: 1920, height: 1080 });
await page.screenshot({
  path: '输出路径.png',
  clip: { x: 0, y: 0, width: 1920, height: 1080 }  // 永远是这个
});
```

## GEO封面（科普视频默认封面方案）

适合：科普讲解类视频。用相关截图/素材做背景拼贴，大字标题穿越而出。

### 设计要素
- **背景**：2x2 或 2x3 相关素材截图拼贴（推文截图、新闻截图等），`filter: blur(3px) brightness(0.25-0.3)`，`transform: scale(1.05)`
- **暗色叠加**：`radial-gradient(ellipse 80% 70% at 50% 50%, rgba(10,10,10,0.4-0.5), rgba(10,10,10,0.85-0.88))`
- **大字标题**：单层多 text-shadow 立体感，不用双层（避免对齐问题）
  ```css
  font-size: 180px (16:9) / 130px (6:7) / 120px (9:16);
  font-weight: 900;
  color: #fff;
  -webkit-text-stroke: 2px rgba(255,140,66,0.6);
  text-shadow:
    0 4px 0 #CC6B2E,
    0 8px 0 #A85520,
    0 12px 0 #8B4513,
    0 16px 20px rgba(0,0,0,0.4),
    0 0 60px rgba(255,140,66,0.4),
    0 0 120px rgba(255,80,0,0.2);
  ```
- **高亮词**：`.hl { color: #FF8C42; }`
- **pill 标签**：顶部圆角胶囊，`background: rgba(255,140,66,0.2); border: 1.5px solid rgba(255,140,66,0.5)`
- **副标题**：标题下方，`font-size: 28-36px; color: #ddd`
- **角标**（可选）：右上角红色标签，如"315晚会曝光"
- **底部信息**：来源+作者

### 三版布局
- **16:9**：全屏背景，标题居中，body 1920x1080
- **9:16**：`content-area` 810x1080 居中在 1920x1080 画布，两侧黑边，标题可换行
- **6:7**：`content-area` 926x1080 居中，其余同 9:16

### 每期需要改的
1. 背景素材图（换成当期相关截图）
2. 标题文字
3. pill 标签文字
4. 副标题
5. 角标（可选）
6. 底部来源信息

参考：GEO视频封面（背景315央视截图+大字"GEO是什么"）

## 输出
三张 PNG 放到**桌面**供用户确认：`cover_16x9.png`、`cover_9x16.png`、`cover_6x7.png`。

---

## 🎨 封面设计经验（2026-04-13 Hermes 教程总结）

### 1. emoji 选择要符合产品调性

不能随便用 emoji，要确认它和产品的关联是否被其他项目占用：

| Emoji | 含义 | 适用 |
|---|---|---|
| 🦞 龙虾 | OpenClaw / Claude Code 的代称 | **只能用于 OpenClaw 系列**，用在别家会误导观众 |
| 🪽 翅膀 | Hermes（希腊信使之神）的标志 | Hermes Agent / 信使类 / 通讯类工具 |
| 🚀 火箭 | 上线/启动/加速 | 新产品发布、性能类内容 |
| ⚡ 闪电 | 速度/即时 | 快速教程、瞬间完成类 |
| 🧠 大脑 | AI/智能 | AI 模型、推理类 |
| 🔌 插头 | 集成/连接 | 多模型/API 接口类 |
| 🛠 工具 | 工具类 | 工具链、CLI、SDK |

**踩坑案例**：第一版 Hermes 封面用 🦞 龙虾，但龙虾是 OpenClaw 的吉祥物。改成 🪽 翅膀后才对应希腊神话里 Hermes 的信使身份。

### 2. ⚠️ 4:3 安全区（重要！必读）

16:9 封面（1920×1080）发到很多平台，**截图预览常裁成 4:3 显示**。

**4:3 安全区计算**：
- 高度：1080
- 宽度：1080 × 4/3 = **1440**
- 居中：左右各 240px 是"可能被裁掉"的安全边距

**实现方式**：
```html
<div class="safe-area" style="position: absolute; left: 240px; top: 0; width: 1440px; height: 1080px; display: flex; align-items: center; justify-content: center;">
  <!-- 所有核心内容（标题、图标）放这里 -->
</div>
```

**测试方式**：
```javascript
// 同时输出全 16:9 和裁 4:3 两张图，对比检查
await page.screenshot({ path: 'cover_16x9.png', clip: { x: 0, y: 0, width: 1920, height: 1080 } });
await page.screenshot({ path: 'cover_16x9_4x3.png', clip: { x: 240, y: 0, width: 1440, height: 1080 } });
```

### 3. 横版 vs 竖版字号差异

| 比例 | 容器宽 | 标题字号 | 注意事项 |
|---|---|---|---|
| 16:9 | 1920（4:3 安全区 1440） | 140-180px | 大胆放大字 |
| 9:16 | 810px（居中黑边） | 88-100px | "Hermes Agent" 这种长英文必须 `white-space: nowrap` 防换行 |
| 6:7 | 926px（居中黑边） | 110-120px | 比 9:16 略宽，字号可大一点 |

**长英文换行问题**：竖版字号过大时 "Hermes Agent" 会被拆成两行（"Hermes" + "Agent"），非常丑。
- 用 `white-space: nowrap` 强制不换行
- 字号必须保证完整一行能容纳

### 4. 简洁 > 花里胡哨

**用户原话**："不要花里胡哨"

最佳结构：
- **1 个**主标题
- **1 个**图标（emoji 或 SVG）
- **1 个**高亮关键词（橙色 + 立体阴影）

不要的：
- ❌ 多个 pill 标签堆叠
- ❌ 长副标题
- ❌ 装饰性几何图形
- ❌ 多个 emoji

参考视频（V1/V2/V3）的封面也都是大字 + 一个角色，没多余元素。

### 5. 配色必须和 PPT 主题统一

| PPT 主题 | 封面背景 | 文字色 | 高亮色 |
|---|---|---|---|
| 白底网格（曲奇 2026-04） | `#F7F7F5` + grid | `#111827` 深色 | `#E8652A` 橙色 |
| 深色（曲奇 2026-04 之前） | `#161616` + 圆点 | `#FFFFFF` 白 | `#FF8C42` 橙色 |

**禁止**：PPT 是浅色但封面是深色（违和感很强）。

### 6. 关键词 3D 立体效果

橙色高亮关键词（如 "保姆级"、"龙虾"）用两层阴影做立体感：

```css
.orange {
  color: #E8652A;                                                /* 主色 */
  text-shadow: 0 4px 0 #C44D18,                                  /* 第一层深橙 */
               0 8px 0 #A03D10;                                  /* 第二层更深 */
}
```

效果：字看起来像浮雕，比纯单色更有冲击力。视觉重量加倍，眼睛会先被它吸引。

### 7. 输出文件命名

固定格式（被其他脚本依赖，不能改）：
- `cover_16x9.png` → 视频号、B 站
- `cover_9x16.png` → 抖音
- `cover_6x7.png` → 小红书

放桌面，不要嵌套子文件夹。


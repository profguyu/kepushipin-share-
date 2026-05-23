# 录屏技能

TTS 音频验证通过后，用 Playwright 逐步录屏。严格按以下规范执行。

## 前置条件
- Slidev 已在 localhost:3030 运行（让用户自己启动）
- audio_segments/ 目录下有全部音频文件且已验证通过

## 页码映射（重要！每次必须验证）
slides.md 的 `<!-- PAGE N -->` 注释可能和 Slidev 实际页码不一致（删页后注释没更新）。
**录屏前必须用 Playwright 验证实际页码：**
```javascript
// 遍历每个 URL 确认内容
for (let p = 1; p <= 总页数; p++) {
  await page.goto('http://localhost:3030/' + p);
  const text = await page.evaluate(() => document.body.innerText.substring(0, 60));
  console.log('Page ' + p + ': ' + text);
}
```
用实际验证结果填写 SEGMENTS 配置的 page 字段，**不要直接用 slides.md 注释里的页码**。

## 核心原则
- **27段视频 = 27段音频，1:1 对应**
- 每次"右键/下一步"= 一段独立录屏
- 每段独立 browser context + recordVideo，避免漂移

### 🎬 混轨模式补充(2026-05-13 加, 仅当 SKILL.md 「成片混轨」备选路径触发)

走混轨时, **Slidev 录屏不能省**, 每段照旧出 `{sid}.mp4` 当兜底。非 Slidev 引擎(HyperFrames / Remotion / Seedance)的渲染**和 Slidev 录屏并行**, 放到同一个 `recording/{标题}_{日期}/` 目录里, 用前缀区分:

| 前缀 | 来源 | 用途 |
|---|---|---|
| `{sid}.mp4` | Slidev + Playwright(本文件主流程) | 默认兜底, 永远要有 |
| `hyperframes_{sid}.mp4` | HeyGen 在线渲染(15s 钩子, 见 memory `video_reference_hyperframes.md`) | 钩子段优先用 |
| `remotion_{sid}.mp4` | `~/remotion-workspace/` React 渲染(见 ppt.md ⑫, 实测 5/6 集 70-75% 味) | 数据可视化段优先用 |
| `seedance_{sid}.mp4` | 应用视频 skill Seedance 调用(实拍质感, 写实风, 无人露脸) | B-roll 段优先用 |

**录屏优先级**(同一项目同时跑混轨时):
1. Step 4 Slidev 录屏照常跑全套 segmentId(本文件主流程)
2. Step 4.5 并行启 HyperFrames / Remotion / Seedance(SKILL.md 「成片混轨版」Step 4.5)
3. Step 5 fcpxml 自动按优先级取最优画面源(详见 fcpxml.md 「混轨拼接」)

**录屏阶段不需要为混轨做特殊处理** — 兜底 Slidev 永远录全, 这是这层架构的安全网。

## 录屏脚本
脚本放在 `~/slidev-workspace/record_video.js`

### SEGMENTS 配置格式
```javascript
{
  audioId: '01_cover',       // 对应音频文件名前缀
  page: 1,                   // Slidev 页码
  clickIndex: 0,             // 该页第几次点击（0=初始状态）
  isFirstOfPage: true,       // 是否该页第一段（需要进场动画）
}
```

### 录制逻辑
- **所有段都直接导航到目标页 URL**（`/page`），不从上一页翻
  - 原因：上一页如果有 clicks，ArrowRight 会触发 click 而不是翻页
- **isFirstOfPage=true**：直接导航到目标页，等 1s 动画
- **isFirstOfPage=false**（click段）：导航到该页，按 ArrowRight N 次到目标 click 状态，等 0.5s 高亮过渡
- **禁止**用"上一页 + ArrowRight"的方式翻页（有 clicks 的页面会拦截 ArrowRight）
- 停留时长 = 音频时长 + 0.5s buffer
- webm → mp4（libx264, crf 18, 30fps）

### 时间戳反推裁剪法（根治开头白屏/加载过渡，强制使用）

Playwright 的 `recordVideo` 从 context 创建就开始录，前面 about:blank → goto → 渲染 → click 动画这一段都会被录进 webm。绝对不要用"裁掉固定 N 帧"的经验值——页面加载时间不稳定，迟早翻车。

**正确做法**：在所有前置动作（goto + waitForTimeout + clicks）完成后打一个时间戳 `keepStartMs`，等正式停留时长结束再打一个 `keepEndMs`，context 关闭后用 `ffprobe` 读 webm 全长，反推 `trimStart = fullDur - (keepEndMs - keepStartMs)`，然后 `ffmpeg -ss ${trimStart} -t ${keepDur}` 精确切出稳定段。

```javascript
// 前置动作完成后
const keepStartMs = Date.now();
await page.waitForTimeout(dur * 1000 + 500);
const keepEndMs = Date.now();
const keepDur = (keepEndMs - keepStartMs) / 1000;

const video = page.video();
await ctx.close();
const webmPath = await video.path();

const fullDur = parseFloat(execSync(`ffprobe -v error -show_entries format=duration -of csv=p=0 "${webmPath}"`).toString().trim());
const trimStart = Math.max(0, fullDur - keepDur);

execSync(`ffmpeg -ss ${trimStart.toFixed(3)} -i "${webmPath}" -t ${keepDur.toFixed(3)} -c:v libx264 -preset fast -crf 18 -r 30 -pix_fmt yuv420p "${mp4Path}" -y -loglevel error`);
console.log(`  ✅ ${seg.audioId}.mp4 (trimmed ${trimStart.toFixed(2)}s)`);
```

**为什么好**：
1. **自适应**：每段按自己这一次的真实耗时反推，对页面加载快慢、click 数量完全不敏感
2. **单一真源**：mp4 本身就是干净定长，`create_fcpxml.py` 里 `VIDEO_TRIM_START = 0`、`clip_frames = audio_frames` 就够了，FCPXML 不再做第二层裁剪
3. **消灭特例分支**：过去"首段 +15f / click 段 +15-7f"的 buffer 小聪明全可以删掉，所有段都是同一套逻辑
4. **可观测**：日志里打印每段 `trimmed X.XXs`，出问题一眼看见

### 录制参数
```javascript
viewport: { width: 1920, height: 1080 }
recordVideo: { size: { width: 1920, height: 1080 } }
ffmpeg: -vf "crop=in_w-4:in_h-4:2:2,scale=1920:1080:flags=lanczos" -c:v libx264 -preset fast -crf 18 -r 30 -pix_fmt yuv420p
// crop 四边各2px去白边(抖音上传后可见),再缩回1920x1080
```

## 录完自动验证
脚本末尾必须包含验证逻辑：
- 27个 mp4 文件是否齐全
- 每段视频时长 ≥ 对应音频时长
- 分辨率 = 1920×1080
- 文件大小 > 1KB

## 录完整理文件
验证通过后：
1. 创建文件夹：`recording/{视频标题}_{YYYYMMDD}/`
2. 将 27 个 mp4 移入该文件夹
3. 文件夹命名示例：`ClaudeCode最佳实践_20260325`

## 用户预览
需要用户查看效果时：
1. 挑 3 段代表性视频（封面、click段、片尾）**复制到桌面**
2. 等用户确认
3. 确认后**删除桌面副本**（原文件在 recording 文件夹里不动）

## ✅ 白边问题（已解决 2026-04-12）

Slidev 渲染边缘有 1-2px 抗锯齿白边，本地看不到但抖音上传后可见。

**解决方案**：ffmpeg 加 crop filter，四边各裁 2px 再缩回原尺寸：
```
-vf "crop=in_w-4:in_h-4:2:2,scale=1920:1080:flags=lanczos"
```
已写入 record_video.js 的 ffmpeg 命令，所有段统一裁切。

## 动画页录屏 · trigger-anchor 法(2026-04-17 OpenClaw 六命令验证版,推荐默认用)

用 `$clicks` + CSS transition / animation / term-play 驱动的动画页(例:term-play 的 term-el 渐入、card-spotlight 高亮、emoji 滑入),都用这一套。

### 设计思路

**目标**:既要捕获动画运动过程(不能只录静态结果),又要让旁白从动画结束后开始,不被动画抢焦点。

**做法**:以"按下最后一次 ArrowRight 的时刻"为 trigger 锚点:
- trigger 前保留 `PRE_BUFFER` (0.5s) 静态过渡 → 画面不突兀
- trigger 后录 `ANIM_TIME` (2.0s) → 覆盖最长动画(term-play 实测 ~1.55s)
- 再录 `narration + POST_BUFFER` → 给旁白留位置(旁白不在录屏里,FCP 里对齐时从 `ANIM_TIME + PRE_BUFFER = 2.5s` 处挂)

**和旧"先按完再 keepStart"的区别**:旧法把动画砍在 keepStart 之前,录到的是动画结束后的静态帧。新法反过来 —— keepStart 在 trigger 之前,把动画完整录进 clip。

### 常量(OpenClaw 实测定稿)

```javascript
const ANIM_TIME   = 2.0;   // 覆盖最长动画(term-play ~1.55s,加余量)
const PRE_BUFFER  = 0.5;   // trigger 前保留的静态过渡
const POST_BUFFER = 0.5;   // 旁白结束后的尾巴
const ADVANCE_GAP = 1.8;   // 预前进相邻 ArrowRight 的间隔(等上一次动画落地)
const SETTLE_MS   = 2500;  // 首次 goto 后的首屏稳定时间
```

### 录制逻辑

```javascript
const hasAnim = seg.targetClick > 0;
const keepDur = hasAnim
  ? PRE_BUFFER + ANIM_TIME + narration + POST_BUFFER
  : narration + POST_BUFFER;

await page.goto(`${BASE_URL}/${seg.page}`, { waitUntil: 'networkidle' });
await page.waitForTimeout(SETTLE_MS);

let triggerMs = null;

if (hasAnim) {
  // 预前进到倒数第二个状态,每次等 ADVANCE_GAP 让上一个动画跑完
  for (let c = 0; c < seg.targetClick - 1; c++) {
    await page.keyboard.press('ArrowRight');
    await page.waitForTimeout(ADVANCE_GAP * 1000);
  }
  triggerMs = Date.now();
  await page.keyboard.press('ArrowRight');  // trigger
  await page.waitForTimeout((ANIM_TIME + narration + POST_BUFFER) * 1000);
} else {
  triggerMs = Date.now();
  await page.waitForTimeout((narration + POST_BUFFER) * 1000);
}

const waitAfterTriggerSec = (Date.now() - triggerMs) / 1000;

const video = page.video();
await ctx.close();
const webmPath = await video.path();

const fullDur = parseFloat(execSync(`ffprobe -v error -show_entries format=duration -of csv=p=0 "${webmPath}"`).toString().trim());

// trigger 在 webm 里的位置 = fullDur - waitAfterTrigger
// 保留窗口从 trigger 前 PRE_BUFFER 开始(无动画段 preKeep=0)
const preKeep = hasAnim ? PRE_BUFFER : 0;
const triggerPosInWebm = Math.max(0, fullDur - waitAfterTriggerSec);
const trimStart = Math.max(0, triggerPosInWebm - preKeep);

execSync(`ffmpeg -ss ${trimStart.toFixed(3)} -i "${webmPath}" -t ${keepDur.toFixed(3)} -c:v libx264 -preset fast -crf 18 -r 30 -pix_fmt yuv420p -an "${mp4Path}" -y -loglevel error`);
```

### 暖身(必做,避免 HMR stall)

录屏前扫一遍全部 TOTAL_PAGES,让 Vite / Slidev 把每页 chunk 编译好:

```javascript
console.log('🔥 Warming up pages...');
const warmBrowser = await chromium.launch({ headless: true });
const warmCtx = await warmBrowser.newContext({ viewport: { width: 1920, height: 1080 } });
const warmPage = await warmCtx.newPage();
for (let p = 1; p <= TOTAL_PAGES; p++) {
  await warmPage.goto(`${BASE_URL}/${p}`, { waitUntil: 'networkidle', timeout: 30000 });
  await warmPage.waitForTimeout(1200);
}
await warmBrowser.close();
```

没暖身 → 录屏过程中 dev server 偶尔卡在编译,导致首帧黑屏/卡顿。

### 失败重试

每段最多 3 次尝试,失败后重启 browser:

```javascript
for (let attempt = 1; attempt <= 3; attempt++) {
  try {
    // ... 录屏逻辑
    break;
  } catch (err) {
    console.log(`  ⚠️ Attempt ${attempt} failed: ${err.message.split('\n')[0]}`);
    await new Promise(r => setTimeout(r, 3000));
    try { await recBrowser.close(); } catch(e) {}
    recBrowser = await chromium.launch({ headless: true });
  }
}
```

### 和 FCPXML 的协议

**trigger-anchor 录屏 + FCPXML 动画段音频偏移**是一套 —— 视频里录了 `PRE_BUFFER + ANIM_TIME + narration + POST_BUFFER`,FCPXML 里音频 offset = `PRE_BUFFER + ANIM_TIME = 2.5s` 才对齐。详见 fcpxml.md 的"动画段音频偏移"章节。

### URL 形式重要提醒

**Slidev SPA 不认 `/page/click` URL**(dev server 返回 200 但 client router 渲染 404)。必须用 `/page` + 键盘 ArrowRight,不能想当然用 `/3/2` 直达第 3 页第 2 click 状态。

---

## 历史:CSS 动画页(2026-04-12,已被 trigger-anchor 法替代)

*(保留作为迁移参考,新项目直接用上面的 trigger-anchor 法)*

---

历史记录：
1. 下次科普视频录屏时，人工检查前 3 段 mp4 的第一帧是否干净
2. 如果也有白边 → 检查 `trimStart` 计算是否精确、`keepStartMs` 打点时机是否在最后一个 waitForTimeout 之后
3. 如果干净 → 把反推裁剪法同步到 web3-daily/record.md，替换掉 FCPXML 层裁剪方案

**目标：两个频道统一用反推裁剪法，FCPXML 的 VIDEO_TRIM_START 全部归零。**

## 执行方式
直接用 Bash 工具帮用户跑：
```bash
cd ~/slidev-workspace && node record_video.js
```

---

## 🚨 Playwright 录屏致命问题（2026-04-13 Hermes 教程踩坑）

### 问题 1：recordVideo 模式下 CSS `<style>` 块不生效

**症状**：页面用 Playwright 截图是白底，但用 `recordVideo` 录出来的 mp4 是深色背景（黑底+白字）。

**原因**：Playwright 的 `recordVideo` 上下文不完整应用 `<style>` 块里的 `!important` 规则（特别是 `:root` CSS 变量覆盖）。独立截图时正常，录屏时失效。

**解法**：录屏时在页面加载后**手动注入 CSS**：
```javascript
const p = await ctx.newPage();
await p.goto(BASE_URL + '/' + pageNum, { waitUntil: 'networkidle' });
await p.addStyleTag({ content: FORCE_CSS });  // 关键
await p.waitForTimeout(6000);
```

`FORCE_CSS` 里写完整的主题覆盖（背景、颜色、CSS 变量），不能只靠外部引入的 CSS。

### 问题 2：短段（<3 秒）录出来黑屏

**症状**：init 段（clickIndex=0）很短，录出来全是空白或黑屏。

**原因**：Slidev dev server 编译某些页面比较慢，录屏窗口只有 2-3 秒，页面还没渲染完录屏就结束了。

**解法**：两道保险——
1. 先开**预热页面**（不录屏），让 Slidev 把该页的组件编译好：
   ```javascript
   const warmCtx = await browser.newContext({ viewport: {...} });
   const warmPage = await warmCtx.newPage();
   await warmPage.goto(BASE_URL + '/' + pageNum, { waitUntil: 'networkidle' });
   await warmPage.waitForTimeout(5000);
   await warmCtx.close();
   ```
2. 再开**正式录屏页面**，加载完再等 6 秒再 keepStart

预热 + 6 秒等待双保险，短段黑屏问题彻底解决。

### 问题 4：mp4 比 FCPXML clip 短 → FCP 末尾黑屏（2026-04-22 Hermes 进阶踩坑,血泪修复）

**症状**:FCP 时间线打开 fcpxml,每个 clip 末尾都有一段(0.5-1.2s)纯黑画面,音频正常。截图看就是 clip 拖到尾部画面突然变全黑。

**根因**(用 web3-daily 风格的 fcpxml 时):

```
create_fcpxml.py 给每个 clip 算:
   clip_frames = audio_frames + 15 (无click) / +8 (click)
   start       = TRIM_TC = 20 帧 (跳过录屏前几帧的过渡)
→ FCP 实际从 mp4 的 第20帧 播到 第 20+clip_frames 帧
→ mp4 必须 ≥ audio_frames + 35 帧 (= audio_dur + 1.17s) 才不黑
```

但旧版 record_video.js 只录了 `audio_dur + 0.5s` buffer,trim 出来 mp4 就只有 audio_dur 秒
→ FCP 播到 mp4 末尾后,剩余 1.17s 没源画面 → **纯黑**。

**录屏 mp4 内容本身完全正确**,YAVG 扫一遍都是 150-225 高亮,但 FCP 时间线就是黑。这是协议错位,不是录屏内容问题,也不是 FCP bug。

**诊断办法**(三选一):

```bash
# 1. 比对 mp4 vs audio 长度,差 < 1.5s 就有黑屏风险
for mp4 in recording/*/*.mp4; do
  s=$(basename "$mp4" .mp4)
  V=$(ffprobe -v error -show_entries format=duration -of csv=p=0 "$mp4")
  A=$(ffprobe -v error -show_entries format=duration -of csv=p=0 "audio_segments/${s}.wav")
  echo "$s: video=${V}s audio=${A}s diff=$(echo "$V - $A" | bc)s"
done

# 2. 看 fcpxml clip 时长 vs mp4 时长 (Python)
python3 -c "
import subprocess, re
# 比 clip 标的 duration 和 mp4 实际 duration
for mp4 in mp4_list:
    mp4_dur = float(subprocess.check_output(['ffprobe',...]).decode())
    clip_frames_in_xml = ...  # 从 fcpxml 读
    if mp4_dur * 30 < clip_frames_in_xml + 20:
        print(f'{mp4} 会黑屏: mp4 {mp4_dur*30}f < 需要 {clip_frames_in_xml+20}f')
"

# 3. FCP 直接打开 fcpxml,挑一个 clip 拖到末尾,看画面是否全黑
```

**修复方案 A — 存量 mp4 不动,tpad 末尾静帧延长**(最快, 5 秒搞定):

```bash
cd recording/{项目名}_{日期}
mkdir -p _orig
for mp4 in [0-9]*.mp4; do
  cp "$mp4" "_orig/$mp4"
  # tpad stop_mode=clone 复制最后一帧, 延长 1.7s (够覆盖 +35 帧 + 余量)
  ffmpeg -i "_orig/$mp4" -vf "tpad=stop_mode=clone:stop_duration=1.7" \
    -c:v libx264 -preset fast -crf 18 -r 30 -pix_fmt yuv420p -an "$mp4" \
    -y -loglevel error
done
# 重新生成 fcpxml,它自动读到新的 mp4 长度
python3 create_fcpxml.py
```

为什么是 1.7s:覆盖 `(audio + 15) + 20 - audio = 35 帧 = 1.17s` 加 0.5s 余量。
为什么 freeze frame 不奇怪:audio 已经播完, 用户看不出尾巴是静帧还是动态帧。

**修复方案 B — 改 record_video.js 根治**(下期录屏直接对齐):

```javascript
// 关键三个常量
const TAIL_PAD   = 3.0;   // 录屏录够 audio_dur + 3s, 给充足缓冲
const targetDur  = dur + 1.7;  // mp4 输出 audio_dur + 1.7s, 覆盖 FCPXML +35f 需求

// 流程
const keepStartMs = Date.now();
await page.waitForTimeout((dur + TAIL_PAD) * 1000);  // 录够长

// trim: 起点离 ctx.close() 0.5s 远(避开 close 尾帧伪影), 取 targetDur 秒
const trimStart = Math.max(0, fullDur - targetDur - 0.5);
execSync(`ffmpeg -ss ${trimStart} -i "${webmPath}" -t ${targetDur} ... -an "${mp4Path}"`);

// 验证首尾帧亮度 (YAVG 0=纯黑 255=纯白; 正常 slide 内容 >150)
const yFirst = parseFloat(execSync(`ffmpeg -i "${mp4Path}" -vframes 1 -vf "signalstats,metadata=print:key=lavfi.signalstats.YAVG" -f null - 2>&1 | grep -oE 'YAVG=[0-9.]+' | head -1 | cut -d= -f2`).toString().trim() || '0');
const yLast = parseFloat(execSync(`ffmpeg -sseof -0.05 -i "${mp4Path}" -vframes 1 -vf "signalstats,metadata=print:key=lavfi.signalstats.YAVG" -f null - 2>&1 | grep -oE 'YAVG=[0-9.]+' | head -1 | cut -d= -f2`).toString().trim() || '0');
if (yFirst < 30 || yLast < 30) console.log('⚠️ BLACK frame detected');
```

**修复方案 C — 改用 trigger-anchor 录屏 + VIDEO_TRIM_START=0**(科普版"理想方案", 见本文件上面 trigger-anchor 章节):

mp4 已在录屏阶段裁干净, FCPXML 不再做第二层裁剪, `clip_frames = video_dur_frames`(直接等于实际 mp4 长度), 永远不会越界。

**长期目标**:所有项目迁到方案 C。还在用 web3-daily 风格(VIDEO_TRIM_START=20 + clip_frames=audio+extra)的项目,必须用方案 B 保证 mp4 ≥ audio + 1.7s。

**长度协议(死规则)**:
- 用 web3-daily 风格:`mp4_dur ≥ audio_dur + (extra + 20) / 30 = audio_dur + 1.17s`
- 用科普版理想风格:`clip_frames = video_dur_frames`,无下界要求
- **任何风格**:每段录完用 ffprobe 比对一次,差 < 1.5s 就提前预警

### 问题 3：Slidev 默认主题的背景色残留

详见 `ppt.md` 中"Slidev 默认主题背景会覆盖自定义"章节。录屏时在 addStyleTag 里强制 `html, body, .slidev-slide-container, .slidev-layout` 全部 `background-color: #F7F7F5 !important`。


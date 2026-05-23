# FCPXML 生成技能（科普频道版）

录屏验证通过后，生成 FCPXML 把视频和音频拼成 FCP 时间线。

## 脚本位置
`~/slidev-workspace/create_fcpxml.py`

## 输入
- 视频目录：`recording/{标题}_{日期}/` 下的 N 个 mp4
- 音频目录：`audio_segments/` 下的 N 个 wav
- 两者通过文件名前缀（如 `01_cover`）1:1 配对

### 输入扩展: 混轨拼接(2026-05-13 加, 仅当 SKILL.md 「成片混轨」备选路径触发时使用)

默认情况下输入只有 Slidev 录屏。当用户主动喊"成片混轨 / 钩子走真人 / 数据页用 Remotion / 加 B-roll"时, `recording/{标题}_{日期}/` 下会**额外**出现以下命名前缀的 mp4(这些不是 Slidev 录屏, 是非 Slidev 引擎渲染产物):

- `hyperframes_{segmentId}.mp4` — HeyGen HyperFrames 钩子片(实测 2026-05-06 codex 15s 跑通, prompt 留顶部空白, 见 memory `video_reference_hyperframes.md`)
- `remotion_{segmentId}.mp4` — Remotion 组件(实测 2026-05-03 5/6 集 70-75% 味, 见 memory `video_reference_remotion_paperclip.md`)
- `seedance_{segmentId}.mp4` — Seedance 2.0 实拍质感 B-roll(写实风, 无人露脸, 沿用应用视频 skill 调用方式)

**优先级规则**(同一 segmentId 下多个候选 mp4 时):
```python
# create_fcpxml.py 解析 video 路径时的优先级
def resolve_video(sid, video_dir):
    candidates = [
        f"{video_dir}/hyperframes_{sid}.mp4",  # 最高: 钩子片用户已确认
        f"{video_dir}/remotion_{sid}.mp4",      # 数据页用户已确认
        f"{video_dir}/seedance_{sid}.mp4",      # B-roll 用户已确认
        f"{video_dir}/{sid}.mp4",               # 兜底: Slidev 录屏 (默认)
    ]
    for path in candidates:
        if os.path.exists(path):
            return path
    raise FileNotFoundError(f"No video for {sid}")
```

**Slidev 兜底硬要求**: 即便用户走混轨, **Step 4 的 Slidev 录屏不能跳过**。所有 segmentId 必须有 `{sid}.mp4` 在 `recording/` 里, 这样非 Slidev 段渲染翻车 / 用户喊"撤回"时, create_fcpxml.py 改一行优先级就能秒切回 Slidev。

## 输出
- FCPXML 文件输出到**桌面**：`~/Desktop/{标题}.fcpxml`
- 用户在 FCP 中：文件 → 导入 → XML

## 关键参数
- FPS: 30
- 格式: FFVideoFormat1080p30
- frameDuration: 100/3000s

## 视频裁剪规则（单一真源：mp4 已在录屏阶段裁干净）
从 2026-04-05 起，`record_video.js` 使用"时间戳反推裁剪法"，mp4 本身就是从稳定帧开始的定长视频（见 `record.md`）。FCPXML 这边**不再做第二层裁剪**：
- `VIDEO_TRIM_START = 0`（mp4 已裁，不需要再跳帧）
- `clip_frames`:
  - **静态段**(无动画)= `audio_frames`(和音频等长)
  - **动画段**(trigger-anchor 录屏)= `video_dur_frames`(保留完整动画)
- 视频 clip 的 `start="0s"`（已裁剪的 mp4 从头播放）
- 音频 connected clip 的 `offset`:
  - **静态段** = `0s`
  - **动画段** = `ANIM_LEAD_SEC`(通常 2.5s)

**禁止**复活旧的"start=9/30s + ±N 帧"魔法常数方案，那是在经验值上打补丁。

> 日报版（web3-daily/fcpxml.md）仍使用 VIDEO_TRIM_START=20 + 帧偏移方案，因为日报录屏脚本没有用时间戳反推裁剪。两个频道的裁剪策略独立维护。

## 🚨 mp4 长度协议(2026-04-22 Hermes 进阶踩坑后写入,血泪规则)

如果你用的是 web3-daily 风格 fcpxml(`VIDEO_TRIM_START=20 + clip_frames=audio_frames + extra`,科普视频曾混用过这种风格),**必须保证 mp4 ≥ audio + (extra+20)/30 秒**,否则 FCP 末尾黑屏。

```python
# 在 create_fcpxml.py 末尾加断言, 防止下次再翻车
PROBLEM = []
for i, sid in enumerate(SEGMENT_IDS):
    video_frames = get_video_dur_frames(sid)
    audio_frames = get_audio_frames(sid)
    extra = 8 if sid in CLICK_SEGMENTS else 15
    needed = audio_frames + extra + VIDEO_TRIM_START
    if video_frames < needed:
        deficit_s = (needed - video_frames) / FPS
        PROBLEM.append(f"  ❌ {sid}: video {video_frames}f < needed {needed}f (黑屏 {deficit_s:.2f}s)")

if PROBLEM:
    print("\n🚨 mp4 长度不足, FCP 会末尾黑屏:")
    print("\n".join(PROBLEM))
    print("\n修法:")
    print("  cd recording/{项目}_{日期} && for mp4 in [0-9]*.mp4; do \\")
    print("    ffmpeg -i \"$mp4\" -vf \"tpad=stop_mode=clone:stop_duration=1.7\" \\")
    print("      -c:v libx264 -preset fast -crf 18 -r 30 -pix_fmt yuv420p -an \"_$mp4\" \\")
    print("      -y -loglevel error && mv \"_$mp4\" \"$mp4\"; done")
    print("  python3 create_fcpxml.py  # 重新生成")
    raise SystemExit(1)
```

**为什么会发生**:科普版理想方案(VIDEO_TRIM_START=0 + clip_frames=video_dur_frames)是最稳的,但有些项目混用了 web3-daily 风格(因为模板复制粘贴),用上 +15/+8 buffer 但录屏没对应延长 mp4。

**理想方案是科普版**(VIDEO_TRIM_START=0, clip_frames=video_dur_frames),不会有这个问题。

**临时混用**:断言 + tpad 修法见上面代码块和 `record.md` 「问题 4: mp4 短于 FCPXML clip」章节。

## 动画段音频偏移(2026-04-17 OpenClaw 六命令验证,和 record.md 的 trigger-anchor 法配套)

录屏用了 trigger-anchor 法(见 record.md),动画段 mp4 的结构是:

```
[0 ─── 0.5s]   PRE_BUFFER     静态过渡帧
[0.5 ── 2.5s]  ANIM_TIME      动画运动过程(term-play / transition)
[2.5 ── 2.5+N] narration      旁白该出现的位置(录屏时没有声音)
[2.5+N ──末尾] POST_BUFFER    尾巴
```

**FCP 时间线对齐要求**:动画结束后(2.5s)再开始放旁白,否则旁白会盖在动画上。

**脚本实现**:

```python
ANIM_LEAD_SEC = 2.5  # PRE_BUFFER + ANIM_TIME,和 record_video.js 里对应

def is_animated(sid):
    # 按命名约定:_init / _cover / _outro 是静态段,其他都是动画段
    return not any(tag in sid for tag in ["_init", "_cover", "_outro"])

for sid in SEGMENT_IDS:
    video_dur_frames = get_video_dur_frames(sid)
    audio_frames = get_audio_frames(sid)
    # 外层 clip 用视频全长,保留完整动画
    clip_frames = video_dur_frames
    # 动画段音频偏移 2.5s,静态段 0s
    audio_offset_frames = int(ANIM_LEAD_SEC * FPS) if is_animated(sid) else 0

    clips.append(f'''
        <asset-clip ref="{vid_id}" name="{sid}" offset="{frames_tc(offset)}"
                    duration="{frames_tc(clip_frames)}" start="0s" tcFormat="NDF">
            <asset-clip ref="{aud_id}" name="{sid}_audio" lane="-1"
                        offset="{frames_tc(audio_offset_frames)}"
                        duration="{frames_tc(audio_frames)}" start="0s"
                        tcFormat="NDF" audioRole="dialogue" srcEnable="audio" />
        </asset-clip>''')
```

**命名约定是隐式契约**:台词 segments 里 `_init` / `_cover` / `_outro` 表示静态段。如果改名了,`is_animated()` 的过滤逻辑也要改。

**验证方法**:FCP 打开时间线,随便挑一个动画段 clip,看音频波形起点应该在 clip 内部第 2.5s 处(而不是 0s)。

## FCPXML 结构规范（踩坑总结，两个频道通用，必须严格遵守）

这些规则是从 FCP 导入报错中逐条验证出来的，**每条都不能省**：

### 1. XML 头部
```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE fcpxml>
<fcpxml version="1.11">
```
- **必须有 `<!DOCTYPE fcpxml>`**，写在 XML 声明和 `<fcpxml>` 之间

### 2. asset 元素
```xml
<asset id="v1" name="01_cover_video" hasVideo="1" hasAudio="0" format="r1" duration="36000/3000s" start="0s">
    <media-rep kind="original-media" src="file:///path/to/file.mp4" />
</asset>
```
- **`src` 不能写在 `<asset>` 属性上**，必须放在 `<media-rep>` 子元素里（FCP DTD 强制要求）
- **必须有 `start="0s"`**
- **必须有 `duration`**（用 ffprobe 获取实际时长换算成帧）
- 音频 asset 额外需要 **`audioRate="44100"`**（声明采样率）
- URL 用 `urllib.parse.quote(path, safe="/:@")` 做 percent-encode

### 3. sequence 元素
```xml
<sequence format="r1" duration="..." tcStart="0s" tcFormat="NDF" audioLayout="stereo" audioRate="44.1k">
```
- **`audioLayout` 只能是 `stereo` 或 `surround`**，不能用 `mono`（FCP 不认，报"遇到意外值"）
- `tcStart` 用 `"0s"`（不用 `"0/1s"`）

### 4. spine 里的视频 clip + 音频 connected clip
```xml
<asset-clip ref="v1" name="01_cover" offset="0/3000s" duration="15700/3000s" start="0s" tcFormat="NDF">
    <asset-clip ref="a1" name="01_cover_audio" lane="-1" offset="0s" duration="15700/3000s" start="0s" tcFormat="NDF" audioRole="dialogue" srcEnable="audio" />
</asset-clip>
```
- 视频 clip 的 `offset` = 在 sequence 时间线上的绝对位置
- 视频 clip 的 `start` = 视频文件开始播放的时码（科普版=`0s`，日报版=`2000/3000s`）
- **音频 connected clip 的 `offset` = 父 clip 的 `start` 值**（相对父 clip 本地时间线，不是 sequence 绝对位置）
- 音频 `start="0s"`（从音频文件开头播放）
- `srcEnable="audio"` 写在 asset-clip 属性上（不是子元素）

### 禁止事项清单
| 写法 | 后果 | 正确做法 |
|------|------|---------|
| `<asset src="...">` | DTD 校验失败 | 用 `<media-rep>` 子元素 |
| `audioLayout="mono"` | "遇到意外值" | 用 `stereo` |
| 音频 offset 用 sequence 绝对位置 | 音频错位 | 用父 clip 的 start 值 |
| 省略 `<!DOCTYPE fcpxml>` | 导入失败 | 必须加 |
| 省略 asset 的 start/duration | 媒体无法定位 | 必须加 |
| `<adjust-srcEnable>` 子元素 | 不稳定 | 用 `srcEnable` 属性 |

## 脚本编写要点
- 用手动字符串拼接（不用 `xml.etree`），保证格式完全可控
- 音频帧数通过 `wave` 模块获取：`int(wf.getnframes() / wf.getframerate() * FPS)`
- 视频时长通过 `ffprobe` 获取
- 帧数→时码转换：`f"{frames * 100}/{FPS * 100}s"`

## 每次新视频需要改的
1. `VIDEO_DIR` 路径（新的录屏文件夹）
2. `OUT_FILE` 文件名
3. `SEGMENT_IDS` 列表
4. event name 和 project name

## 执行方式
```bash
cd ~/slidev-workspace && python3 create_fcpxml.py
```

---

## 🎬 混轨段长度协议(2026-05-13 加, 仅当走「成片混轨」备选路径时使用)

非 Slidev 段(HyperFrames / Remotion / Seedance)接入混轨时, **每段输出 mp4 必须满足以下长度约束**, 否则 FCP 时间线对齐挂掉:

### HyperFrames 钩子片
- **目标时长**: 15s 固定(实测基线, 2026-05-06 codex 15s v3 跑通)
- **clip_frames**: 直接用 `video_dur_frames`(科普版理想方案, VIDEO_TRIM_START=0)
- **音频 offset**: 0s(钩子片画面就是开场, TTS 第一段从头同步开始)
- **特例**: 钩子片可能比对应 TTS 段更长(15s vs TTS 5-8s) — 这是允许的, 让真人画面停顿一两秒留视觉缓冲, 但不能反过来 mp4 < audio_dur

### Remotion 组件段
- **目标时长**: ≥ `audio_dur + 1s`(给 spring 动画 settle 留尾巴)
- **clip_frames**: `video_dur_frames`(同 trigger-anchor 法, FCPXML 不做第二层裁剪)
- **音频 offset**: 0s(数据可视化和台词同步, 不需要 PRE_BUFFER + ANIM_TIME)
- **fps**: 必须 30, 不能用 60(Slidev 段是 30, 混轨 fps 不一致 FCP 会强转, 画面卡顿)

### Seedance B-roll
- **目标时长**: 5s 平稳镜头(应用视频线已验证, 写实风+无人露脸)
- **clip_frames**: `video_dur_frames`
- **音频 offset**: 看用途 — 转场过渡用 0s(TTS 短句压在 B-roll 上), 痛点场景代入用 0s(画面+台词同步)
- **画面约束**: 必须无人露脸, 不能有可识别商标/品牌, 不能有正脸特写(合规三层之一)

### 长度自检脚本(混轨模式必跑)

```python
# 在 create_fcpxml.py 末尾, 已有 PROBLEM 断言之后加
MIXED_PROBLEM = []
for sid in SEGMENT_IDS:
    video_path = resolve_video(sid, VIDEO_DIR)  # 见上面输入扩展章节
    is_mixed = any(tag in os.path.basename(video_path) for tag in ["hyperframes_", "remotion_", "seedance_"])
    if not is_mixed:
        continue
    video_frames = get_video_dur_frames(sid, override_path=video_path)
    audio_frames = get_audio_frames(sid)
    # 混轨段最低要求: video ≥ audio
    if video_frames < audio_frames:
        MIXED_PROBLEM.append(f"  ❌ {sid}: {os.path.basename(video_path)} {video_frames}f < audio {audio_frames}f")

if MIXED_PROBLEM:
    print("\n🚨 混轨段 mp4 短于 audio, FCP 时间线音频会超出画面:")
    print("\n".join(MIXED_PROBLEM))
    print("\n修法: 让非 Slidev 引擎重渲对应段, 或回退到 Slidev 兜底版({sid}.mp4)")
    raise SystemExit(1)
```

### 为什么需要这个协议

- HyperFrames 出片时长不稳定(prompt 变化 / codex 节奏抖动), 必须显式校验
- Remotion 渲染时长是 React 组件代码决定的, 写错 `durationInFrames` 会输出 1s mp4 → FCP 黑屏
- Seedance prompt 不收敛时可能输出 3s / 8s / 12s 各种长度, 不验证就上线会错位
- **混轨段一旦校验失败, 优先级规则会自动回退到 Slidev 兜底**(改 resolve_video 的返回顺序), 流水线不卡死

# kepushipin · AI 科普短视频制作 skill

> Claude Code skill 分享库 · 来自创作者 **曲奇 ([@0xquqi](https://x.com/0xquqi))** 的真实生产流程

把 AI 资讯/教程做成短视频的完整工作流: 选题 → PPT → 台词 → TTS → 录屏 → FCPXML → 封面 → 发布信息。

## 目录结构

```
kepushipin-share/
├─ horizontal/                # 横版 (1920×1080) — 主流
│  ├─ SKILL.md                # 入口/决策树/工程化产线
│  ├─ ppt.md                  # Slidev 1920×1080 制作规范
│  ├─ style_guide.md          # 视觉/叙事风格手册
│  ├─ narration.md            # 台词三阶段编写法
│  ├─ tts.md                  # MiniMax TTS 配置 (API 端点 + 参数)
│  ├─ record.md               # Playwright 录屏 + ffmpeg 后处理
│  ├─ fcpxml.md               # 多段拼接 → Final Cut Pro
│  └─ cover.md                # 三尺寸封面 (横版/3:4/竖版)
│
├─ vertical/                  # 竖版 (1080×1920) — 抖音/小红书等
│  ├─ SKILL.md
│  └─ style_guide.md
│
└─ video-engines/             # 视频形态库 · 四引擎选型决策树
   └─ SKILL.md                # Slidev / Remotion / HyperFrames / Seedance
```

## 安装

```bash
git clone https://github.com/0xquqi/kepushipin-share.git
# Claude Code 全局 skill (Mac/Linux)
mkdir -p ~/.claude/skills
cp -r kepushipin-share/horizontal    ~/.claude/skills/kepushipin
cp -r kepushipin-share/vertical      ~/.claude/skills/vertical-kepushipin
cp -r kepushipin-share/video-engines ~/.claude/skills/video-engines
```

下次启动 Claude Code 会自动加载。

## 使用前必看 — 个人化替换清单

skill 里有几处是**原作者品牌/私钥**,使用前请改成你自己的:

| 出现的占位 / 品牌词 | 替换为 |
|---|---|
| `<YOUR_VOICE_ID>` | 你在 MiniMax 平台克隆/分配的 voice_id |
| `MINIMAX_API_KEY` 环境变量 | 你的 MiniMax 国际版 API key (不要硬编码) |
| `~/slidev-workspace` | 你的 Slidev 工作目录 |
| `~/remotion-workspace` | 你的 Remotion 工作目录 (可选) |
| `@your_handle` | 你的 X / 小红书 handle |
| **"曲奇" / "AI 练习生"** | 这是原作者品牌词,自己换名字 |
| 片尾固定台词 "我是曲奇..." | 改成你的自我介绍 |
| PPT 全局水印 "曲奇｜AI练习生" | 改成你的品牌签名 |

## 这个库 NOT 包含

为保护原作者隐私和分享纯粹的"方法论":

- ❌ MiniMax API key (走环境变量)
- ❌ 克隆的 voice_id (用你自己的)
- ❌ Slidev 项目模板/组件 (Avatar 头像、品牌色 CSS、归档样例等)
- ❌ 任何成品视频/PPT/音频
- ❌ 原作者本地路径 / 设备信息

## 它适合谁

- 中文 AI 科普 / 教程类短视频博主
- 想跑"PPT 风"科技播报视频的人
- 在用 Claude Code 做内容生产的人

不一定适合: 真人出镜博主、剧情号、电影解说号。

## 路线

- [x] 横版 skill (8 module)
- [x] 竖版 skill (2 module)
- [x] 视频形态库 skill (Slidev / Remotion / HyperFrames / Seedance 四引擎选型决策树)
- [ ] 视频合规 skill (国内三平台审核红线)

## 协议

CC BY-NC 4.0 · 非商业使用请注明来源,商用请联系 [@0xquqi](https://x.com/0xquqi)

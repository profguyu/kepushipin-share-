# TTS 语音合成技能

使用 MiniMax 国际版 API 合成配音。严格按以下规范执行。

## API 配置
- **平台**：MiniMax 国际版 (platform.minimax.io)
- **API 端点**：`https://api.minimax.io/v1/t2a_v2`
- **模型**：`speech-2.8-hd`
- **Voice ID**：`<YOUR_VOICE_ID>`（已克隆的声音，2026-04-05 起启用）
- **API Key**：通过环境变量 `MINIMAX_API_KEY` 加载，不硬编码到脚本

## 合成参数（用户确认版，不要改）
```json
{
    "model": "speech-2.8-hd",
    "text": "台词内容",
    "voice_setting": {
        "voice_id": "<YOUR_VOICE_ID>",
        "speed": 1.2,
        "vol": 7
    },
    "audio_setting": {
        "format": "wav",
        "sample_rate": 44100,
        "channel": 1
    }
}
```

**注意：**
- **可选增强**：台词中插入 `(breath)` 加呼吸感、`<#0.5#>` 加精确停顿
- voice_id 如果换了参考音频需要重新克隆
- 口水音排查：如果配音出现咂嘴/口水音，先确认 voice_id 是否换过。新克隆音色的口水音完全取决于参考录音，不是后处理能救的

## API 返回处理
响应是 JSON，音频数据在 `data.audio` 字段，hex 编码：
```python
data = resp.json()
audio_bytes = bytes.fromhex(data["data"]["audio"])
```

## 后处理（压缩 + loudnorm，用户确认版）
MiniMax 原始输出约 -9 LUFS（太响），需要压缩+响度对齐：
```python
subprocess.run([
    "ffmpeg", "-i", raw_path,
    "-af", "highpass=f=80,acompressor=threshold=-20dB:ratio=3:attack=5:release=80:makeup=4,loudnorm=I=-16:LRA=7:TP=-1.5",
    "-ar", "44100", "-ac", "1",
    final_path, "-y", "-loglevel", "error"
])
```
- 目标：LUFS -16，True Peak -1.5~-4 dBTP，mean约 -15dB
- **禁止**加 afftdn 降噪（会导致声音发闷）
- **禁止**单独用 loudnorm 不加压缩器（会过度衰减，声音太小）

## 数字写法规范
- 所有数字用中文写：200 → 两百，39万 → 三十九万
- 技术术语中的单个数字可保留：exit code 0
- 写完台词后全文检查数字

## 脚本模板
合成脚本放在 `~/slidev-workspace/synthesize_minimax.py`

每段格式：
```python
{"id": "01_cover", "text": "台词内容"}
```

## 音频段数计算规则
Slidev 中每次"右键/下一步"= 一段音频：
- 无 clicks 的页面 = 1段
- 有 `clicks: N` 的页面 = 1段（初始画面）+ N段

## 合成后自动验证
脚本末尾必须包含验证：
- 文件是否齐全
- 时长 > 1s
- 采样率 44100Hz
- 音量检查

## 声音克隆（换参考音频时用）
```bash
# 1. 上传参考音频
curl -X POST "https://api.minimax.io/v1/files/upload" \
  -H "Authorization: Bearer $API_KEY" \
  -F "file=@reference.wav" -F "purpose=voice_clone"

# 2. 克隆（拿到 file_id 后）
curl -X POST "https://api.minimax.io/v1/voice_clone" \
  -H "Authorization: Bearer $API_KEY" \
  -F "file_id=xxx" -F "voice_id=<YOUR_VOICE_ID>"
```

## 执行方式
直接用 Bash 工具帮用户跑：
```bash
cd ~/slidev-workspace && python3 synthesize_minimax.py
```

---

## 🔊 发音优化经验（2026-04-13 Hermes 教程）

### 英文术语 + 数字组合是拖时长杀手

**反例**：
> "输入 hermes model，提供商选 Custom OpenAI compatible。Base URL 填 localhost 冒号一一四三四。"

20 秒里 10 秒在读数字和英文，体验差。

**优化策略**：把具体数字 / 英文甩给画面，台词只说概念。

改成：
> "输入 hermes model，选自定义 OpenAI 兼容，URL 照屏幕填就行。"

7 秒搞定，观众看画面就知道数字细节。

### MiniMax 拼音字典用中文音比英文音准

**原始配置**：
```json
"pronunciation_dict": {
    "tone": ["Ollama/(oh lama)"]
}
```

→ 被拖长，读成 "哦~~~拉马"

**改中文音**：
```json
"pronunciation_dict": {
    "tone": ["Ollama/(欧拉马)"]
}
```

→ 自然，和人读一样快。

对非标准英文单词（产品名、专业术语）都用中文谐音 `/()` 括号标记更稳定。


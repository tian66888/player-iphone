# MiniMax TTS / 音色模型 API 记录

> 来源：MiniMax 开放平台官方文档（`platform.minimaxi.com`）  
> 拉取日期：2026-07-19  
> 原始 Markdown 备份：`docs/minimax-tts/raw/`  
> 系统音色完整列表：`docs/minimax-tts/系统音色列表.md`

---

## 1. 鉴权与域名

| 项 | 值 |
|---|---|
| 鉴权 | `Authorization: Bearer <API_KEY>` |
| 国内主域名 | `https://api.minimaxi.com` |
| HTTP 备用 | `https://api-bj.minimaxi.com` |
| WebSocket | `wss://api.minimaxi.com/ws/v1/t2a_v2` |
| API Key 位置 | [账户管理 > 接口密钥](https://platform.minimaxi.com/user-center/basic-information/interface-key) |

---

## 2. 语音模型（model）

| model ID | 定位 | 说明 |
|---|---|---|
| `speech-2.8-hd` | **当前推荐 · 音质** | 情绪渲染 + 原生语气词，录音棚级 |
| `speech-2.8-turbo` | **当前推荐 · 速度** | 极致生成速度，更自然逼真 |
| `speech-2.6-hd` | 历史 | 极致音质与韵律 |
| `speech-2.6-turbo` | 历史 | 超低时延，适合语音聊天/数字人 |
| `speech-02-hd` | 历史 | 韵律、稳定性、复刻相似度突出 |
| `speech-02-turbo` | 历史 | 小语种能力加强 |
| `speech-01-hd` / `speech-01-turbo` | 更早 | 接口仍列出，新接入不建议 |

选型：实时 Agent / 对话 → `speech-2.8-turbo`；配音 / 有声书 → `speech-2.8-hd`。

---

## 3. 接口一览

| 能力 | Method | Path |
|---|---|---|
| 同步 TTS（HTTP） | POST | `/v1/t2a_v2` |
| 同步 TTS（WebSocket） | WSS | `/ws/v1/t2a_v2` |
| 异步长文本 TTS | POST | `/v1/t2a_async_v2` |
| 查询异步任务 | GET/POST | 见异步查询接口 |
| 上传复刻音频 | POST | `/v1/files/upload`（`purpose=voice_clone`） |
| 上传示例音频 | POST | `/v1/files/upload`（`purpose=prompt_audio`） |
| 音色快速复刻 | POST | `/v1/voice_clone` |
| 音色设计（文生音色） | POST | `/v1/voice_design` |
| 查询可用音色 | POST | `/v1/get_voice` |
| 删除音色 | POST | `/v1/delete_voice` |

---

## 4. 同步语音合成 HTTP — `POST /v1/t2a_v2`

单次文本上限 **10,000 字符**；>3000 字符建议开流式。

### 4.1 最小请求示例

```bash
curl -X POST 'https://api.minimaxi.com/v1/t2a_v2' \
  -H "Authorization: Bearer $MINIMAX_API_KEY" \
  -H 'Content-Type: application/json' \
  -d '{
    "model": "speech-2.8-hd",
    "text": "今天是不是很开心呀(laughs)，当然了！",
    "stream": false,
    "voice_setting": {
      "voice_id": "male-qn-qingse",
      "speed": 1,
      "vol": 1,
      "pitch": 0,
      "emotion": "happy"
    },
    "audio_setting": {
      "sample_rate": 32000,
      "bitrate": 128000,
      "format": "mp3",
      "channel": 1
    }
  }'
```

### 4.2 核心请求字段

| 字段 | 必填 | 说明 |
|---|---|---|
| `model` | ✅ | 见上表 |
| `text` | ✅ | 待合成文本；支持停顿 `<#x#>`（秒，0.01–99.99）；行内发音替换 `(拼音/IPA)` |
| `stream` | | 是否流式，默认 `false` |
| `voice_setting` | 常用 | 见下表 |
| `audio_setting` | | 采样率/比特率/格式/声道 |
| `pronunciation_dict.tone` | | 自定义发音：`原文/替换` |
| `timbre_weights` | | 混合音色权重（使用时 `voice_id` 置空） |
| `language_boost` | | 语种增强，或 `auto`；粤语用 `Chinese,Yue` |
| `voice_modify` | | 音高/强度/音色/音效二次调制 |
| `subtitle_enable` | | 是否出字幕，默认 false |
| `subtitle_type` | | `sentence` / `word` / `word_streaming` |
| `output_format` | | 非流式：`hex`（默认）或 `url`（24h 有效） |
| `aigc_watermark` | | 非流式末尾加水印节奏标识 |

### 4.3 `voice_setting`

| 字段 | 说明 |
|---|---|
| `voice_id` | 系统音色 / 复刻音色 / 文生音色 ID |
| `speed` | `[0.5, 2]`，默认 1 |
| `vol` | `(0, 10]`，默认 1 |
| `pitch` | `[-12, 12]`，默认 0 |
| `emotion` | `happy/sad/angry/fearful/disgusted/surprised/calm`；`fluent/whisper` 仅 2.6；2.8 不支持 `whisper`；一般可不传（自动匹配） |
| `text_normalization` | 中英数字规范化，略增延迟 |
| `latex_read` | 朗读 `$$...$$` 公式（仅中文） |

### 4.4 `audio_setting`

| 字段 | 可选值 | 默认 |
|---|---|---|
| `sample_rate` | 8000 / 16000 / 22050 / 24000 / 32000 / 44100 | 32000 |
| `bitrate` | 32000 / 64000 / 128000 / 256000（仅 mp3） | 128000 |
| `format` | `mp3` / `pcm` / `flac` / `wav` / `pcmu_raw` / `pcmu_wav` / `opus` | mp3 |
| `channel` | 1 / 2 | 1 |
| `force_cbr` | 流式 mp3 恒定比特率 | false |

### 4.5 语气词标签（仅 speech-2.8）

可在 `text` 中插入：

`(laughs)` `(chuckle)` `(coughs)` `(clear-throat)` `(groans)` `(breath)` `(pant)` `(inhale)` `(exhale)` `(gasps)` `(sniffs)` `(sighs)` `(snorts)` `(burps)` `(lip-smacking)` `(humming)` `(hissing)` `(emm)` `(sneezes)`  
（复刻试听场景额外还有 `(whistles)` `(crying)` `(applause)` 等）

### 4.6 响应要点

- `data.audio`：hex 编码音频（或 `output_format=url` 时为链接）
- `data.status`：`1` 合成中，`2` 结束
- `extra_info.usage_characters`：计费字符数
- `base_resp.status_code`：`0` 成功；常见 `1002` 限流、`1004` 鉴权失败、`1039` TPM、`1042` 非法字符>10%、`2013` 参数错误

---

## 5. 同步语音合成 WebSocket — `wss://api.minimaxi.com/ws/v1/t2a_v2`

事件流：

1. 建连 → 服务端 `connected_success`
2. 客户端发 `task_start`（带 `model`、`voice_setting`、`audio_setting` 等）
3. 服务端 `task_started`
4. 客户端发 `task_continue`（带 `text`），可多次
5. 服务端推 hex 音频分片，`is_final` 表示本段结束
6. 客户端发 `task_finish` 关闭

适合实时对话、边生成边播放。

---

## 6. 异步长文本 TTS — `POST /v1/t2a_async_v2`

- 适合长文本；可用 `text` 或 `text_file_id`
- 参数大体同同步：`model`、`voice_setting`、`audio_setting`、`pronunciation_dict`、`language_boost`、`voice_modify` 等
- 创建后拿 `task_id`，再调查询接口轮询状态，完成后下载音频/字幕/附加 JSON

异步字段注意：采样率字段名为 `audio_sample_rate`（与同步的 `sample_rate` 不同）。

---

## 7. 音色快速复刻

### 7.1 流程

1. `POST /v1/files/upload`，`purpose=voice_clone` → `file_id`  
   - 格式：mp3 / m4a / wav  
   - 时长：10s–5min，≤20MB  
2. （可选）`purpose=prompt_audio` 上传示例音频 → `prompt_file_id`  
   - 时长 < 8s，≤20MB  
3. `POST /v1/voice_clone` 创建音色  
4. 用返回的 `voice_id` 调 T2A  

**注意：**

- 需先完成个人/企业认证  
- 复刻音色 **7 天内未正式用于合成会被删除**  
- 未激活前，`get_voice` 可能查不到；正式合成一次后可查  

### 7.2 `POST /v1/voice_clone` 关键字段

| 字段 | 必填 | 说明 |
|---|---|---|
| `file_id` | ✅ | 复刻音频 file_id |
| `voice_id` | ✅ | 自定义 ID：长度 8–256；首字母英文；允许数字字母 `-_`；末位不能是 `-_`；不可重复 |
| `clone_prompt` | | `{ prompt_audio, prompt_text }` 增强相似度 |
| `text` + `model` | 试听 | 有 `text` 时必传 `model`；试听按字符计费 |
| `language_boost` | | 同 TTS |
| `text_validation` / `accuracy` | | ASR 相似度校验，默认阈值 0.7；失败码 `1043` |
| `need_noise_reduction` | | 降噪，默认 false |
| `need_volume_normalization` | | 音量归一，默认 false |

### 7.3 上传示例

```bash
# 上传复刻音频
curl 'https://api.minimaxi.com/v1/files/upload' \
  -H "Authorization: Bearer $MINIMAX_API_KEY" \
  -F 'purpose=voice_clone' \
  -F 'file=@"/path/to/clone_input.mp3"'

# 复刻
curl 'https://api.minimaxi.com/v1/voice_clone' \
  -H "Authorization: Bearer $MINIMAX_API_KEY" \
  -H 'Content-Type: application/json' \
  -d '{
    "file_id": 123456789,
    "voice_id": "MiniMax001",
    "text": "一段试听文本(breath)。",
    "model": "speech-2.8-hd"
  }'
```

---

## 8. 音色设计（文生音色）— `POST /v1/voice_design`

用文字描述生成音色。

| 字段 | 必填 | 说明 |
|---|---|---|
| `prompt` | ✅ | 音色描述 |
| `preview_text` | ✅ | 试听文本，≤500 字；试听约 2 元/万字符 |
| `voice_id` | | 自定义；不传则自动生成 `ttv-voice-...` |
| `aigc_watermark` | | 试听末尾水印 |

返回：`voice_id` + `trial_audio`（hex）。

> 设计产生的音色多为临时态：文档说明需在约 **168 小时（7 天）内用于正式合成** 才会保留（与克隆类似，以官方最新说明为准）。

---

## 9. 音色管理

### 9.1 查询 — `POST /v1/get_voice`

```json
{ "voice_type": "all" }
```

`voice_type`：`system` | `voice_cloning` | `voice_generation` | `all`

### 9.2 删除 — `POST /v1/delete_voice`

```json
{
  "voice_type": "voice_cloning",
  "voice_id": "your_voice_id"
}
```

仅可删 `voice_cloning` / `voice_generation`，删后不可复用。

---

## 10. 常用系统音色（节选）

完整表见 `系统音色列表.md`。常用中文：

| voice_id | 名称 |
|---|---|
| `male-qn-qingse` | 青涩青年 |
| `male-qn-jingying` | 精英青年 |
| `male-qn-badao` | 霸道青年 |
| `female-shaonv` | 少女 |
| `female-yujie` | 御姐 |
| `female-chengshu` | 成熟女性 |
| `female-tianmei` | 甜美女性 |
| `Chinese (Mandarin)_News_Anchor` | 新闻女声 |
| `Chinese (Mandarin)_Reliable_Executive` | 沉稳高管 |
| `Chinese (Mandarin)_Lyrical_Voice` | 抒情男声 |
| `Cantonese_GentleLady` | 粤语温柔女声（建议 `language_boost=Chinese,Yue`） |

也可用 API 动态拉取最新列表，避免硬编码过时。

---

## 11. 速率限制（默认档，语音）

| 接口 | 免费用户 RPM | 充值用户 RPM |
|---|---|---|
| T2A v2（含 2.8/2.6/02） | 10 | 20 |
| Voice Cloning | 60 | 60 |
| Voice Design | 20 | 20 |

购买语音资源包可提升 RPM（套餐档约 60 / 200 / 500）。

---

## 12. 资源包概览（语音）

| 系列 | 套餐一 | 套餐二 | 套餐三 |
|---|---|---|---|
| HD | ¥630 / 200 万字符 / 1 月 / RPM60 / 赠 10 克隆 | ¥5950 / 2000 万 / 3 月 / RPM200 / 赠 30 | ¥56000 / 2 亿 / 1 年 / RPM500 / 赠 300 |
| Turbo | ¥360 / 200 万 / 1 月 / RPM60 | ¥3400 / 2000 万 / 3 月 / RPM200 | ¥32000 / 2 亿 / 1 年 / RPM500 |

具体以 [语音资源包页](https://platform.minimaxi.com/docs/guides/pricing-speech) 为准。

---

## 13. 官方文档链接

| 文档 | URL |
|---|---|
| 模型概览 | https://platform.minimaxi.com/docs/guides/models-intro |
| 同步 TTS 指南 | https://platform.minimaxi.com/docs/guides/speech-t2a-websocket |
| 异步 TTS 指南 | https://platform.minimaxi.com/docs/guides/speech-t2a-async |
| 音色复刻指南 | https://platform.minimaxi.com/docs/guides/speech-voice-clone |
| HTTP API | https://platform.minimaxi.com/docs/api-reference/speech-t2a-http |
| WebSocket API | https://platform.minimaxi.com/docs/api-reference/speech-t2a-websocket |
| 系统音色列表 | https://platform.minimaxi.com/docs/faq/system-voice-id |
| 错误码 | https://platform.minimaxi.com/docs/api-reference/errorcode |
| Speech 2.8 发布 | https://www.minimaxi.com/news/minimax-speech-28 |

---

## 14. 本地文件索引

```
docs/minimax-tts/
├── MiniMax-TTS-API记录.md          ← 本文件（整理版）
├── 系统音色列表.md                   ← 完整系统音色表
└── raw/                            ← 官方原文备份
    ├── api-reference_speech-t2a-http.md
    ├── api-reference_speech-t2a-websocket.md
    ├── api-reference_speech-t2a-async-create.md
    ├── api-reference_speech-t2a-async-query.md
    ├── api-reference_voice-cloning-*.md
    ├── api-reference_voice-design-design.md
    ├── api-reference_voice-management-*.md
    ├── guides_speech-*.md
    ├── faq_system-voice-id.md
    └── ...
```

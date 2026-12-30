# Kling 4.0 video family

Use this reference for `kling-4.0` and `kling-4.0-flash`. Always submit the exact database identifier.

## Script

```bash
python3 {baseDir}/scripts/create_model_generation.py "USER_PROMPT" \
  --model kling-4.0 [options]
```

## 参数拼装

Omitted `--aspect-ratio` becomes `16:9` for both models. Omitted `--resolution` becomes `1080p` for `kling-4.0` and `720p` for `kling-4.0-flash`. Explicit flags win.

| Intent | Flag | Rule |
|---|---|---|
| Output seconds | `--duration N` | Integer `3`–`30` for `kling-4.0`; integer `3`–`20` for `kling-4.0-flash` (no `-1` adaptive duration; server defaults to `10` seconds) |
| Aspect ratio | `--aspect-ratio VALUE` | `16:9`, `9:16`, `1:1`, or `21:9` |
| Resolution | `--resolution VALUE` | Exact lowercase: `720p`, `1080p`, or `4k` for `kling-4.0`; `720p` only for `kling-4.0-flash` |
| Primary/reference images | `--image-upload-id ID` and repeated `--reference-image-id ID` | Combined maximum 10 uploads |
| Reference videos | repeat `--reference-video-id ID` | At most 1 upload (`3`–`30` seconds) |

```bash
python3 {baseDir}/scripts/create_model_generation.py "主体在雨夜街道奔跑，镜头平稳跟拍" \
  --model kling-4.0 --duration 10 --resolution 1080p --aspect-ratio 16:9 \
  --reference-image-id upl_subject
```

## 不可用能力

Reference audio (`--audio-upload-id` / `--reference-audio-id`) is not supported. Gateway `options` and `--watermark` are currently not exposed for either model. HDR dynamic range, explicit first/last-frame roles, and provider callback URLs are unavailable through the Gateway. `kling-4.0-flash` does not support `1080p`, `4k`, or durations over 20 seconds.

# `kling-4.5-preview`

Always submit the exact database identifier `kling-4.5-preview`.

## Script

```bash
python3 {baseDir}/scripts/create_model_generation.py "USER_PROMPT" \
  --model kling-4.5-preview --duration N [options]
```

## 参数拼装

`--duration` is required for this model. Omitted `--aspect-ratio` becomes `adaptive`. Omitted `--resolution` becomes `1080p`. Explicit flags win.

| Intent | Flag | Rule |
|---|---|---|
| Output seconds | `--duration N` | Required integer `3`–`45` (no `-1` adaptive duration) |
| Aspect ratio | `--aspect-ratio VALUE` | `adaptive`, `16:9`, `9:16`, `4:3`, `3:4`, `1:1`, or `21:9` |
| Resolution | `--resolution VALUE` | Exact lowercase: `480p` or `1080p` (`720p` is unsupported) |
| Primary/reference images | `--image-upload-id ID` and repeated `--reference-image-id ID` | Multi-reference mode, up to 9 uploads (actual limit may be tighter depending on target deployment config) |

```bash
python3 {baseDir}/scripts/create_model_generation.py "电影感航拍海岸线日落" \
  --model kling-4.5-preview --duration 5 --resolution 1080p --aspect-ratio adaptive
```

## 不可用能力

Reference videos and reference audio are not supported. Gateway `options` and `--watermark` are currently not exposed for this model. Explicit first/last-frame roles, 480p draft-to-video (`draft_id`), `precision` prompt mode, and HDR dynamic range are unavailable through the Gateway.

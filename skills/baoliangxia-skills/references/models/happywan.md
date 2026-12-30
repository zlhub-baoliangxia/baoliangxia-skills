# HappyWan video family

Use this reference for `happywan` and `happywan-prime`. Prime uses the same parameters with a different exact database identifier.

## Script

```bash
python3 {baseDir}/scripts/create_model_generation.py "USER_PROMPT" \
  --model happywan [options]
```

## 参数拼装

Omitted `--aspect-ratio` becomes `adaptive`. Omitted `--resolution` becomes uppercase `720P` for both `happywan` and `happywan-prime`. Explicit flags win.

| Intent | Flag | Rule |
|---|---|---|
| Output seconds | `--duration N` | Fixed integer `2`–`45` (no `-1` adaptive duration; server defaults to `5` seconds) |
| Aspect ratio | `--aspect-ratio VALUE` | `adaptive`, `16:9`, `9:16`, `4:3`, `3:4`, `1:1`, or `21:9` |
| Resolution | `--resolution VALUE` | Exact uppercase: `480P`, `720P`, or `1080P` |
| Primary/reference images | `--image-upload-id ID` and repeated `--reference-image-id ID` | Combined maximum 50 uploads |
| Reference videos | repeat `--reference-video-id ID` | At most 10 uploads (`2`–`45` seconds each; total ≤45 seconds) |
| Reference audio | repeat `--reference-audio-id ID` | Up to 10 uploads (`2`–`45` seconds each; total ≤45 seconds; audio-only reference allowed); legacy `--audio-upload-id` remains supported for one |

```bash
python3 {baseDir}/scripts/create_model_generation.py "参考人物动作和节奏生成广告片段" \
  --model happywan --duration 10 --resolution 720P --aspect-ratio adaptive \
  --reference-image-id upl_subject --reference-video-id upl_motion
```

## 不可用能力

The Gateway currently does not expose `options` or `--watermark` for `happywan` / `happywan-prime`, so generated-audio toggles, `edit`/`extend` task types, and watermark controls cannot be passed through `--option`. Explicit first/last-frame roles, adaptive duration (`-1`), and provider callback URLs are also unavailable through the Gateway.

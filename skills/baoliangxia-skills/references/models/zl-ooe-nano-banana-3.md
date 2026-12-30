# `zl-ooe-nano-banana-3`

baoliangxia requests must use the exact database identifier `zl-ooe-nano-banana-3` (Nano 3).

## Script

```bash
python3 {baseDir}/scripts/create_model_generation.py "USER_PROMPT" \
  --model zl-ooe-nano-banana-3 [options]
```

## 参数拼装

Omitted `--aspect-ratio` becomes `1:1`. Omitted `--resolution` becomes `1K`. Explicit flags win.

| Intent | Flag | Rule |
|---|---|---|
| Aspect ratio | `--aspect-ratio VALUE` | `1:1`, `3:2`, `2:3`, `3:4`, `4:3`, `4:5`, `5:4`, `9:16`, `16:9`, `21:9`, `1:4`, `4:1`, `1:8`, `8:1` |
| Resolution | `--resolution VALUE` | Exact uppercase: `1K`, `2K`, `4K`, or `8K` |
| Reference/edit images | repeat `--input-upload-id ID` | At most 14 uploads |

```bash
python3 {baseDir}/scripts/create_model_generation.py "把背景改成海边日落，电影感逆光" \
  --model zl-ooe-nano-banana-3 --aspect-ratio 16:9 --resolution 2K \
  --input-upload-id upl_reference
```

## 不可用能力

This model produces a single image per request; do not pass `--n`. For multiple outputs, use `scripts/create_batch_generations.py --count N` to submit concurrent single-image tasks.

The Gateway currently does not expose `--output-format`, `--option` / `--watermark`, thinking level (`thinkingLevel`), background mode (`AUTO`/`OPAQUE`/`TRANSPARENT`), custom pixel size, or image upscale (`upscale`) tasks for this model. Do not pass those fields or raw provider `contents` payloads.

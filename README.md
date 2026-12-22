# hf-crawler-data

Public Hugging Face metadata snapshots collected by
[`hf-crawler`](https://github.com/dasfinux/hf-crawler). This repository contains
release assets only; large JSONL files are not committed to git.

## Releases

Daily releases use the tag `data-YYYY-MM-DD` (UTC). They contain records
collected by that crawl run, including new repository versions when a commit
SHA changes. Re-running the same day replaces that day's assets.

| Asset | Contents |
| --- | --- |
| `models.jsonl` | Model metadata and version snapshots |
| `datasets.jsonl` | Dataset metadata and version snapshots |
| `model_edges.jsonl` | Model base/finetune/adapter/quantization relations |

The `initial-2026-09-07` release preserves the initial accumulated local
snapshot. Daily releases are incremental; append multiple JSONL files to build
a longer history and deduplicate by source repository ID and commit SHA.

## Download

No authentication is required for public assets:

```bash
gh release download latest --repo dasfinux/hf-crawler-data \
  --pattern '*.jsonl' --clobber --dir output
```

Or download a specific date:

```bash
gh release download data-2026-12-21 --repo dasfinux/hf-crawler-data \
  --pattern '*.jsonl' --clobber --dir output
```

## Scope and Rights

These files contain public metadata returned by Hugging Face and linked model
relations. They do not contain model weights or dataset contents. Source
metadata and linked repositories remain subject to their original owners'
terms and licenses.

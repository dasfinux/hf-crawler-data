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

No authentication or GitHub CLI is required. This works with any `curl`
version and overwrites existing local files:

```bash
mkdir -p output
base="https://github.com/dasfinux/hf-crawler-data/releases/latest/download"
for name in models.jsonl datasets.jsonl model_edges.jsonl; do
  curl -fL --retry 3 "$base/$name" -o "output/$name"
done
```

Or download a specific date:

```bash
tag="data-2026-12-21"
mkdir -p output
base="https://github.com/dasfinux/hf-crawler-data/releases/download/$tag"
for name in models.jsonl datasets.jsonl model_edges.jsonl; do
  curl -fL --retry 3 "$base/$name" -o "output/$name"
done
```

If your `gh` supports `--clobber`, you can alternatively use
`gh release download latest --repo dasfinux/hf-crawler-data --pattern '*.jsonl' --dir output`.
Older `gh` versions should omit `--clobber` and use a new/empty output directory.

## Scope and Rights

These files contain public metadata returned by Hugging Face and linked model
relations. They do not contain model weights or dataset contents. Source
metadata and linked repositories remain subject to their original owners'
terms and licenses.

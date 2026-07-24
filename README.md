# oks-connector

Independent **Level-1** multimodal extractor for
[Open Knowledge Studio](https://github.com/itxaiohanglover/open-knowledge-studio).
It converts video / audio / image / Office / PDF sources into an OKS **Raw
Bundle** (`content.md` + `evidence.jsonl` provenance sidecar).

This package is deliberately **separate from the OKS core** (`oks` / `cli/`):

- Per CONSTITUTION **P4/P5**, the OKS core stays API-free and never wraps tools
  at runtime. Extractors are L1 capabilities the Agent spawns via Bash, guided
  by the routing table in `settings/handlers.json`.
- Per the reframed **A1**, this is **not** a repo maintenance script (those stay
  in `scripts/` inside the knowledge repo). It is an independently versioned,
  independently installed L1 tool — which is why it lives in its own package.

It **never summarizes, corrects, grades, or promotes** source content. Its only
contract is faithful extraction plus provenance (P3: `raw/` is mechanical).

## Install

The core CLI is stdlib-only. Heavy extractors are opt-in extras, each best
installed in its **own isolated Python 3.12 interpreter** (they pin conflicting
heavyweight deps such as MinerU / PaddleOCR / faster-whisper):

```bash
# one interpreter per modality
pip install "oks-connector[document]"   # docx / pptx via markitdown
pip install "oks-connector[pdf]"        # PDF via MinerU
pip install "oks-connector[watch]"      # video / audio via faster-whisper + rapidocr
pip install "oks-connector[formula]"    # formula OCR via paddleocr
```

To test this fork directly from GitHub before a package release:

```bash
pipx install "git+https://github.com/1263-ux/oks-connector.git@codex/raw-poc-validation"
```

## Use

```bash
oks-connector --version
oks-connector ingest <source>                      # auto-route; writes ./raw/<stable-name>/
oks-connector ingest <video-url> --mode forensic --progress  # subtitle-anchored frames + OCR
oks-connector route  <source>                       # print the extraction plan
oks-connector image  <img>  --output <bundle_dir>   # OCR + bbox evidence
oks-connector markitdown <docx> --output <bundle_dir>
oks-connector mineru <mineru_result> --source <pdf> --output <bundle_dir>
oks-connector watch  <video> --output <bundle_dir>  # transcript + frames + OCR
oks-connector validate <bundle_dir>                 # check a bundle against v0.1
```

`ingest` is the one-command Level-1 entry point. Its default `--mode quick`
(`fast` remains a compatible alias) keeps the first-run experience lightweight:
platform videos use available captions without frame OCR or an automatic
local-Whisper fallback. If captions are unavailable, the result stays
failed/partial instead of silently starting a long model run.

Use `--mode forensic` (`full` remains a compatible alias) for complete
multimodal evidence. It first derives deterministic topic anchors from
subtitle starts, long pauses, and bounded 45-second spacing, then spends the
frame/OCR budget only at those timestamps. This avoids a default whole-video
scene scan. If platform captions are unavailable, it explicitly falls back to
the existing whole-video evidence route and records a warning.

`--progress` writes JSONL stage events to stderr while stdout remains the final
machine-readable result. `--timeout-seconds` bounds the child extractor (120
seconds for `quick`, 900 seconds for `forensic` by default); a deadline returns
`partial` with `EXTRACTION_TIMEOUT`, never a false completed bundle.

The command dispatches to the isolated `.venv-watch`, `.venv-document`, or
`.venv-pdf` environment when this repository layout is present. Installed or
cloud deployments can set `OKS_WATCH_PYTHON`, `OKS_DOCUMENT_PYTHON`, and
`OKS_MINERU_PYTHON`. Generic or authenticated webpages still require the
separate browser/manual-snapshot acquisition layer.

Output contract: `raw-multimodal/v0.1` — see `docs/raw-multimodal-standard.md`
in the OKS repo.

## Unified routing

The `route` command preserves the routing matrix migrated from the original
OKS multimodal prototype. It reports the mature extractor an Agent should call;
it does not run a hidden all-in-one pipeline.

| Input | Selected extractor | Evidence route |
|---|---|---|
| Local/platform video | Watch Skill / yt-dlp | captions → ASR → frames → RapidOCR |
| Audio | Watch Skill / faster-whisper | transcript or timestamped ASR |
| Image | RapidOCR | text + confidence + bbox + original image |
| Digital/scanned/formula PDF | MinerU | Markdown + page/bbox + image assets |
| PPTX/DOCX/XLSX/HTML/TXT/CSV | MarkItDown | Markdown + slide/document evidence + embedded media |

Supported platform URL detection includes Bilibili, Douyin, and YouTube.
Routing support is a capability declaration, not a claim that every real input
will extract successfully. Generated bundles keep `partial` or `failed` status
and warnings whenever an extractor returns incomplete or unreliable evidence.

## Wiring into the knowledge repo

Point `settings/handlers.json` `command_argv` at the installed entry point
instead of the in-repo script path. For example:

```json
"command_argv": ["{watch_python}", "-m", "raw_bundle_adapter", "watch", "{input}", "--output", "{output}"]
```

or, if the modality's interpreter is on PATH:

```json
"command_argv": ["oks-connector", "watch", "{input}", "--output", "{output}"]
```

`{watch_python}` / `{mineru_python}` / `{document_python}` are resolved from
`settings/raw-tools.json` so each modality can use its isolated environment.

## Develop / test

```bash
python -m pytest scripts/tests -q
```

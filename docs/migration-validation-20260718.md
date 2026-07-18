# Multimodal migration and real-input validation — 2026-07-18

## Scope

This migration preserves the proven multimodal work from the original
`claude-code-knowledge-studios` prototype while keeping the current boundary:

- the Agent reads the route registry and selects a modality;
- `oks-connector` executes the explicitly selected mature extractor;
- Raw output preserves source assets, locators, machine evidence, warnings,
  and failures;
- Raw never summarizes, corrects, grades, or promotes content to Wiki.

The former `raw_ingest.py` one-command runtime remains archived as provenance.
Its useful route matrix and extractor options are present in the Connector and
OKS handler registry; its cross-environment orchestration is not reintroduced
into the OKS core.

## Migrated capability map

| Original capability | Current location | Migration result |
|---|---|---|
| Extension/platform route detection | `scripts/raw_bundle_adapter.py::route_plan` | Preserved and covered by a full route-matrix test |
| Watch video/audio adapter | `oks-connector watch` | Preserved with timestamps, frames, OCR, and visible ASR failure |
| RapidOCR image adapter | `oks-connector image` | Preserved with confidence, bbox, and original asset |
| MinerU PDF thin adapter | `oks-connector mineru` | Preserved with page/bbox evidence and copied image assets |
| MarkItDown Office adapter | `oks-connector markitdown` | Preserved with PPT slide evidence and embedded-media mapping |
| Formula second-candidate experiment | `formula_candidates.py` | Preserved as an explicit candidate; never auto-overwrites MinerU |
| Feedback/quality reports | `multimodal_feedback.py` and Bundle validation | Preserved without knowledge-layer scoring |
| Agent capability registry | OKS `settings/handlers.json` | Aligned with the complete route matrix |

The migration also repaired two reproducibility gaps exposed by clean installs:

1. the document extra now installs both MarkItDown `docx` and `pptx` extras;
2. the PDF extra now installs MinerU's `pipeline` extra plus `six`, which
   MinerU 3.4.4 imports but does not declare for this Windows pipeline path.

## Real-world validation matrix

All Bundle paths below were validated with `oks-connector validate`.

| Input | Result | Evidence | Honest limitation |
|---|---:|---:|---|
| Real DOCX project plan | `valid=true`, `partial` | 1 document-level item | no stable page/paragraph locator; unreviewed extraction |
| Real 15-slide PPTX | `valid=true`, `partial` | 15 slide items | unreviewed text; embedded media retained |
| 7-page digital math PDF | `valid=true`, `partial` | 299 items | formula/symbol errors visible; original PDF is authoritative |
| 13-page scanned formula PDF | `valid=true`, `partial` | 322 items | OCR/formula errors visible; original pages are authoritative |
| Normal-speed Java teaching audio | `valid=true`, `partial` | 60 timestamped speech items | ASR contains traditional-character and homophone errors |
| 3x-speed technical audio | `valid=true`, `failed` | 0 | no transcript; explicitly forbids generating speech content |
| Real formula image | `valid=true`, `partial` | 154 OCR items | text/order/bbox unreviewed; original image retained |
| Real technical video, successful run | `valid=true`, `partial` | 376 items | 37 ASR segments plus visual evidence; unreviewed |
| Same difficult video, Feishu run | `valid=true`, `partial` | 339 items | no ASR in that run; visual evidence and failure warning retained |

Validation artifacts are under:

```text
D:\测试\oks-connector-final-validation
D:\测试\oks-connector-rerun\speech-video
D:\测试\oks-connector-feishu-e2e\recvpIkADidXed
```

## Recall verification

An isolated OKS root at
`D:\测试\oks-connector-final-validation\recall-kb` successfully recalled:

- timestamped audio evidence for `3元運轉幅`;
- DOCX/PPTX evidence for `项目核心定位 影海拾光`;
- digital PDF page evidence for math-function queries;
- scanned PDF page/bbox evidence for `Rsinwt`;
- formula-image OCR evidence for angular momentum;
- video OCR evidence for `Workflow Agent`.

This proves the accepted boundary: real-world multimodal inputs can become
traceable Raw Markdown and be recalled, while incomplete or incorrect machine
extraction remains visibly marked rather than silently corrected.

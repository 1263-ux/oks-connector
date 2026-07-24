# One-command Raw ingest experiment

Date: 2026-07-24

## Goal

Reduce the first useful extraction to one command while preserving the project
boundary:

```text
oks (Studio orchestration)
  -> oks-connector ingest <source>
  -> deterministic capability route
  -> mechanical Raw Bundle
  -> Candidate / review / Wiki remain Studio responsibilities
```

The Connector must reuse the existing Watch, RapidOCR, MarkItDown, and MinerU
integrations. It must not summarize, approve, or promote knowledge.

## Implemented Level-1 command

```bash
oks-connector ingest <source>                         # --mode quick
oks-connector ingest <source> --mode forensic --progress
```

Default `quick` behavior (`fast` remains a compatibility alias):

- YouTube, Bilibili, and Douyin: request platform captions first;
- do not scan video frames or run OCR;
- do not silently start local Whisper when a platform video has no captions;
- audio still permits local ASR because it has no caption/visual alternative;
- emit `partial` or failure honestly when evidence is incomplete.

`forensic` enables the complete evidence route. When platform captions exist,
it first derives deterministic topic anchors from subtitle starts, speech
pauses, and bounded 45-second spacing, then captures only those evidence frames
and runs OCR there. This avoids the former default full-video scene scan. If
captions are unavailable it falls back to the existing full-video route and
records that fallback in the Raw warnings.

`--progress` writes JSONL stage events to stderr. `--timeout-seconds` defaults
to 120 seconds (`quick`) and 900 seconds (`forensic`); a deadline yields a
machine-readable `partial` timeout result rather than a false success.

## Real result

Source:
`https://www.youtube.com/watch?v=yC9cd3gKaIc` (35 minutes 24 seconds).

| Route | Elapsed | Transcript evidence | Frames | OCR | Status |
|---|---:|---:|---:|---:|---|
| Previous full screen route | about 64 minutes | 809 | 10 | 128 | partial |
| `oks-connector ingest URL` fast route | 2.18 seconds with warm Watch cache | 809 | 0 | 0 | partial |

The fast bundle validated successfully. Its only quality warning was that the
platform captions had not been manually checked. The observed timing includes
a warm local Watch cache and is not a cold-network benchmark.

A local text file also passed the one-command route through MarkItDown and
produced a valid Raw Bundle.

## Current boundary

- Connector output is the Level-1 `raw-multimodal/v0.1` extraction bundle.
- Studio still creates Capture Envelope, Processing Run, and Raw Bundle v0.2,
  then handles Candidate, review, Wiki promotion, recall, and Wiki Use.
- Generic, dynamic, authenticated, or anti-bot webpages still require the
  browser/manual-snapshot acquisition layer.
- The local Watch environment currently reports Python 3.10 deprecation even
  though the Connector package targets Python 3.12+.

## Next thin integration

Add `oks ingest <source>` to the Studio CLI as a facade. It should call the
Connector command rather than reproduce routing logic, then finalize the
result with Capture Envelope and Processing Run. Acceptance criteria:

1. a new knowledge instance can run `oks ingest <YouTube URL>`;
2. quick mode is the default and forensic mode is explicit;
3. the returned path contains a valid Raw Bundle v0.2;
4. missing captions, permissions, anti-bot challenges, and missing optional
   environments remain machine-readable states;
5. no Candidate or Wiki promotion occurs without the Studio review policy.

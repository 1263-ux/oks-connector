# Phase 2: Migration, Backup, and Cleanup Plan

Date: 2026-07-23

Status: migration, Base path update, private remote backup, clean-clone restore
verification, and authorized cleanup complete.

## 1. Goal

Move the durable knowledge artifacts produced during the Feishu POC into the personal knowledge repository, verify that they can be restored, and only then retire duplicated or obsolete test state.

The order is intentionally strict:

```text
inventory
  -> non-destructive local copy
  -> bundle and hash verification
  -> local indexes and restore documentation
  -> Base path migration
  -> private remote backup
  -> clean-clone restore test
  -> explicit deletion approval
  -> cleanup
```

The following are separate concerns and are not part of this cleanup:

- `.venv-document`, `.venv-pdf`, and `.venv-watch`;
- downloaded model caches;
- large benchmark corpora unless reviewed separately;
- GitHub PR, Merge, Pages, Release, or any public publication.

## 2. Current durable locations

### Personal knowledge repository

- Repository: `D:\knowledge\oks-personal-knowledge`
- Remote: private `1263-ux/oks-personal-knowledge`
- Local branch: `main`
- Local state at inventory time:
  - local HEAD is one commit ahead of remote `main`;
  - the latest Feishu Raw Bundle, promoted Wiki page, and `.oks` access state are still untracked;
  - therefore the remote backup is not current.

### Current accepted end-to-end sample

- Feishu table: `tblTndlsbl4wDXm3`
- Record: `rec27QsVOlfloe`
- Run: `run-20260723T221132-c20adc61`
- Raw Bundle:
  `D:\knowledge\oks-personal-knowledge\raw\feishu-intake\feishu-rec27QsVOlfloe-d10a7ec3c8-platform-video`
- Wiki:
  `D:\knowledge\oks-personal-knowledge\wiki\computing\strategies\20260723-obsidian-80-percent-learning-loop.md`
- Result:
  - Raw Bundle v0.2 valid;
  - processing status `partial`;
  - 529 evidence entries;
  - human review `accept`;
  - Wiki promotion completed;
  - recall ranked the page first;
  - `wiki use` count is 1.

## 3. Base inventory

Both tables were fully enumerated with `has_more=false`.

### Current table

Table `tblTndlsbl4wDXm3` contains two records:

| Record | State | Decision |
| --- | --- | --- |
| `rec27QsVOlfloe` | completed and promoted | preserve |
| `rec27Qto1r7Cai` | duplicate intake with no backend processing state | cleanup candidate |

### Earlier POC table

Table `tblOtwfofnnSwL3f` contains 13 records:

- eight records reference existing Raw Bundles under the Studio `.oks/intake` directory;
- three records preserve meaningful acquisition failures and should remain as test evidence;
- two blank records are cleanup candidates:
  - `recvq6v0FozBSR`: blank content, terminal `UNSUPPORTED_SOURCE`;
  - `recvq6SaCZsq5M`: blank content, stale `review_pending`.

No Base record has been changed or deleted in this phase.

## 4. Raw Bundles that must be migrated before cleanup

The following eight Base-referenced bundles exist and pass the Raw Bundle v0.2 validator with zero validation errors:

| Base record | Source directory basename | Bytes | Status | Evidence |
| --- | --- | ---: | --- | ---: |
| `recvpNFOad8qXK` | `feishu-recvpNFOad8qXK-48bfdf187d` | 433,613 | partial | 68 |
| `recvpNMAs6XwNT` | `feishu-recvpNMAs6XwNT-b021cfa113-feishu-attachment-sample` | 10,373 | partial | 1 |
| `recvpNOfG4MZVq` | `feishu-recvpNOfG4MZVq-2a0e591a29-feishu-pdf-e2e-fixture` | 48,772 | partial | 5 |
| `recvpNRGOYKd4J` | `feishu-recvpNRGOYKd4J-9d50a81e22-source` | 1,444,006 | partial | 942 |
| `recvpNULVgKTA4` | `feishu-recvpNULVgKTA4-2cc112f6c3-browser` | 68,568 | partial | 2 |
| `recvq1fpIyaVS9` | `feishu-recvq1fpIyaVS9-be0fbb2ef4` | 669,955 | complete | 22 |
| `recvq6nZfwztXx` | `feishu-recvq6nZfwztXx-792a52e5fb` | 101,405 | partial | 48 |
| `recvq6Yr6qZGiX` | `feishu-recvq6Yr6qZGiX-7536284fcb` | 1,451,415 | partial | 421 |

Two of the eight bundles already have byte-preserving copies in the personal
repository under `raw/bundles/`. To avoid storing a second duplicate, the six
missing bundles will use the same legacy-backup layout:

```text
D:\knowledge\oks-personal-knowledge\raw\bundles\<same bundle basename>
```

The accepted 2026-07-23 sample remains in the Worker's current output layout:

```text
D:\knowledge\oks-personal-knowledge\raw\feishu-intake\<bundle basename>
```

Keeping every basename unchanged preserves the relationship between the Base
record ID, capture evidence, and bundle manifest while avoiding unnecessary
copies.

## 5. Required migration verification

For each copied bundle:

1. copy without transforming source bytes;
2. compare relative file lists;
3. compare file sizes and SHA-256 hashes;
4. run the Raw Bundle v0.2 validator at the destination;
5. confirm that `bundle.json`, `processing-runs.jsonl`, `evidence.jsonl`, source assets, and quality report remain readable;
6. record the old and new locations in a migration receipt.

Only after all eight pass should the corresponding Base `Raw Bundle` fields be changed to the personal knowledge paths.

### Verification result

The non-destructive local migration completed on 2026-07-23:

- six missing bundles were copied; two existing portable backups were reused;
- all eight evidence-core tree digests match their Studio sources;
- all nine personal Raw Bundle v0.2 directories, including the current video
  sample, pass `validate-v2`;
- referenced Fetch, acquisition, and platform-source receipts were embedded
  when available;
- machine-specific absolute paths were replaced by repository-relative paths;
- no source bundle was deleted or modified.

Migration receipt:

```text
D:\knowledge\oks-personal-knowledge\state\migration-receipts\20260723-phase-2-raw-migration.json
```

After local validation, all eight earlier POC records had their `Raw Bundle`
fields updated to the verified personal repository paths. Every record was
read back individually and matched its expected path.

## 6. Personal repository metadata that needs repair

The repository metadata previously predated the latest real loop. The local
working tree now contains the following repairs:

- `state/backup-manifest.json` covers 9 Raw Bundle v0.2 directories and 3
  promoted Wiki pages;
- `state/capture-index.jsonl` covers the latest capture and all migrated legacy
  captures;
- `state/promotion-index.jsonl` includes the latest accepted promotion;
- `RESTORE.md` covers both `raw/bundles/*` and `raw/feishu-intake/*`.

The update rules are:

- capture index: include all durable captures, including failed or rejected review history when a Raw Bundle exists;
- promotion index: include only accepted/promoted Wiki entries;
- backup manifest: regenerate from actual repository contents;
- restore guide: document both current layout and any deliberately preserved legacy layout;
- credentials, transient Feishu message payloads, machine-only locks, venvs, models, and caches remain excluded.

## 7. Remote backup and restore gate

Remote backup cannot be called complete until:

1. local migration and metadata repair pass;
2. the user explicitly authorizes a specific commit and push;
3. the private remote contains that commit;
4. a clean clone or isolated restore directory can reconstruct:
   - Raw Bundles;
   - Wiki pages;
   - capture and promotion indexes;
   - trace links from Wiki back to Raw evidence;
5. a restored Raw Bundle passes validation.

No commit or push is authorized by this document.

### Restore verification result

Private `origin/main` was restored into a separate clean directory from commit
`881de1be19aebf49ce54ec4e82414f0e1c1769c2`.

The first clean-clone attempt exposed that Git does not preserve empty required
`derived/` directories. Eight portable Bundle backups were updated with a
tracked `.gitkeep` placeholder; no source, asset, mechanical extraction, or
evidence content was changed.

The second clean-clone verification passed:

- clean working tree;
- 9/9 Raw Bundle v0.2 validators;
- 10 capture-index targets;
- 3 promotion-index targets;
- 8/8 migrated evidence-core receipts;
- `20260723-obsidian-80-percent-learning-loop` ranked first for the test query;
- restored `wiki use` count equals 1;
- zero machine-specific absolute paths.

## 8. Cleanup candidates after the gates pass

### Base records

- current-table duplicate: `rec27Qto1r7Cai`;
- blank terminal failure: `recvq6v0FozBSR`;
- blank stale review record: `recvq6SaCZsq5M`.

Meaningful failure records such as authentication challenges, DNS failures, and platform extractor failures should be retained because they document the acquisition-layer boundary.

### Local transient state

- Studio `.oks/live-worker`: 4 files, 2,972 bytes;
- Studio `.oks/locks`: 2 files, 2 bytes.

### Old Base-referenced Raw directories

The eight source directories listed in section 4 become deletion candidates only after:

- destination hash equality;
- destination validator success;
- Base path migration;
- private remote backup;
- clean restore verification.

### Deferred review

The following are not included in the first cleanup:

- Studio `.oks/benchmarks`: 928 files, about 166.1 MiB;
- other experiments, feedback, run history, snapshots, and unreferenced intake bundles;
- virtual environments and model caches.

These need a separate retain/archive/delete decision because size alone does not prove that they are disposable.

### Cleanup result

After private remote backup and clean-clone verification, the explicitly
authorized cleanup completed:

- deleted the eight migrated Studio `.oks/intake` source directories;
- deleted Studio `.oks/live-worker` and `.oks/locks`;
- deleted both isolated restore-test clones;
- deleted Base duplicate `rec27Qto1r7Cai`;
- deleted blank Base records `recvq6v0FozBSR` and `recvq6SaCZsq5M`;
- read back all three record IDs as `record_not_found` with null field rows.

The registered Studio worktree, all other intake data, benchmarks, virtual
environments, and model caches were not changed.

## 9. Authorization boundaries

All phase-two gates, including the authorized cleanup, are complete.

That next unit does **not** include:

- deleting Base records;
- deleting old Raw directories;
- committing or pushing;
- creating, updating, or closing a PR;
- publishing Pages or a Release;
- deleting worktrees, venvs, model caches, or benchmark data.

Each later external or destructive action requires a separate explicit authorization with exact targets.

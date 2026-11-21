# Changelog

Versioning rules are in the README ("Versioning policy").

## 1.0.0-rc.1 (private review candidate, not released, not tagged)

Frozen data as imported on 2026-11-21 from the original study directory:

- 1,515 selected cases, 3 excluded by the ligand graph check (G1), 1,512 main evaluation cases.
- 1,396 prepared known-pocket inputs (9,772 files in 70 shards), 116 not prepared with recorded reasons.
- 1,512 evaluation references in `data/evaluation-references.tar`.
- Provenance for the search (22,318 entries) through the final selection.

Added around the data in this candidate:

- `tools/fbench.py`: `verify`, `summary`, `ids`, `show`, `extract-inputs`, `extract-references`, `pocket-stats`, `rebuild`.
- `tests/test_fbench.py`.
- `.gitattributes` with `-text` for `/data/**`, `/provenance/**` and `/SHA256SUMS`, so hashes survive `core.autocrlf=true`.
- `SHA256SUMS` now uses LF line ends so `sha256sum -c` works on Linux. The hashes did not change. `tools/import_freeze.py` writes it the same way.
- English README with the selection method, numbers, time scope, known-pocket information, denominators and policies.

Known issues: none recorded. Known limits are listed in the README.

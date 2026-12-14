# F_Bench

A time-split, known-pocket protein-ligand docking benchmark built only from RCSB PDB entries released between 2023-06-01 and 2026-09-30.

- **Status:** private review candidate `1.0.0-rc.1`. No release, tag or DOI exists yet. The data are frozen; see [Versioning](#versioning-policy).
- **Content:** 1,515 selected protein-ligand complexes, one ligand per entry, with frozen selection records, prepared docking inputs for 1,396 of them, and evaluation references (crystal ligands) for 1,512.
- **Tool:** `tools/fbench.py`, standard library only (Python 3.8 or newer; tested on 3.12 and 3.13). RDKit is needed only to repeat the final selection step.

## Contents

1. [Numbers at a glance](#numbers-at-a-glance)
2. [Time scope and what it does not claim](#time-scope-and-what-it-does-not-claim)
3. [How the 1,515 cases were selected](#how-the-1515-cases-were-selected)
4. [What the known-pocket inputs contain](#what-the-known-pocket-inputs-contain)
5. [Preparation outcomes and denominators](#preparation-outcomes-and-denominators)
6. [KITE Apex evaluation on 300 and 1,396 cases](#kite-apex-evaluation-on-300-and-1396-cases)
7. [Evaluation language](#evaluation-language)
8. [Repository layout and file formats](#repository-layout-and-file-formats)
9. [Quick start](#quick-start)
10. [Repeating the selection](#repeating-the-selection)
11. [Versioning policy](#versioning-policy)
12. [Contributing](#contributing)
13. [Sources, licences and citation](#sources-licences-and-citation)

## Numbers at a glance

| Quantity | Value |
|---|---:|
| RCSB entries returned by the search query | 22,318 |
| Entries with at least one ligand instance passing the ligand and validation filters | 7,760 |
| Entries with a ligand passing the geometry filters (5,371 geometry candidates) | 5,371 |
| Protein pocket-chain clusters among the candidates (30 % identity) | 977 |
| **Selected complexes** | **1,515** |
| Excluded by the ligand graph check (G1: 8YX5, 9AWX, 9BKQ) | 3 |
| **Main evaluation set** (selected minus G1) | **1,512** |
| Known-pocket inputs prepared (7 files each, 9,772 files) | 1,396 |
| Not prepared, with a recorded reason | 116 |
| Evaluation references (crystal ligands) | 1,512 |
| Strata: new target / known target, new ligand / similar | 641 / 592 / 282 |
| Release years 2023 / 2024 / 2025 / 2026 | 264 / 440 / 453 / 358 |
| Resolution (Å), min / median / max | 0.83 / 1.80 / 2.50 |
| Ligand heavy atoms, min / median / max | 10 / 28 / 56 |
| Ligand formula weight, min / max | 200.1 / 792.6 |
| Cases with an ion within 4 Å of the ligand (ions are allowed) | 316 |
| Cases with an RCSB binding-affinity record for the ligand | 41 |

`python tools/fbench.py summary` prints these counts from the data files, and `verify` checks that they are consistent with each other and with the provenance records.

## Time scope and what it does not claim

- **Date rule.** An entry is eligible when its RCSB `rcsb_accession_info.initial_release_date` lies in `2023-06-01 .. 2026-09-30`, both ends included. The RCSB queries ran on 2026-10-10. The first date observed among the 1,515 selected entries is 2023-06-07 and the last is 2026-09-30.
- **Why 2023-06-01.** The Boltz-2 paper (Passaro et al., [PDF](https://jeremywohlwend.com/assets/boltz2.pdf), Section 2 and Appendix A.1.1; bioRxiv 10.1101/2025.06.14.659707) gives 2023-06-01 as the cutoff of its structural PDB training data. The window starts on that day, so no selected entry was released before the cutoff the paper states.
- **Release date is not deposition date.** An entry deposited before 2023-06-01 but released after it is eligible. The set was not filtered by deposition date.
- **Not claimed.**
  - The last day of Boltz-2 training data, or the training data of any other method. The cutoff above concerns the structural training data only.
  - Independence of Boltz-2 affinity or other non-structural training sources from this set.
  - Sequence, fold, ligand or pocket independence from structures released before the cutoff. A later release can be a new structure of an old target. 874 of the 1,515 entries have at least 30 % pocket-chain identity to the PDBbind v2020 and PoseBusters v1 reference sets, and nothing in this repository compares the entries with any method's own training set.
  - That later-released entries contain no earlier experimental data.
- **Strata are defined against two public sets,** PDBbind v2020 and PoseBusters v1, not against the training set of any particular method (see [Strata](#strata)).
- If you run a cofolding method on this set, state what you give it. The original study fed Boltz-2 only the protein chains that have a heavy atom within 10 Å of the crystal ligand. That choice tells the model which chains form the pocket and favours it. Its design record notes this bias.

## How the 1,515 cases were selected

The selection is deterministic and was frozen on 2026-10-10 before any docking result existed. The numbers below come from the files in `provenance/`.

### 1. Search (22,318 entries)

RCSB Search API, all conditions combined with AND (`provenance/search_query.json`):

- experimental method exactly `X-RAY DIFFRACTION`;
- initial release date from 2023-06-01 to 2026-09-30, both included;
- combined resolution at most 2.5 Å;
- at least one non-polymer entity and at least one protein polymer entity;
- `refine.ls_R_factor_R_free` at most 0.30.

Metadata for all 22,318 entries came from the RCSB Data API in batches of 100.

### 2. Ligand and validation filters (7,760 entries, 15,831 ligand instances)

Every non-polymer instance (214,327 in total) is tested in this order and rejected at the first rule it fails. Counts are instances.

| Rule | Rejected |
|---|---:|
| Ion (single heavy atom of an element outside C, H, N, O, P, S, Se, Te) | 79,626 |
| Artefact code (255-code PLINDER list) | 27,586 |
| Artefact by canonical SMILES | 15 |
| Dummy code (UNX, ASX, GLX, UNL, UNK, UPL, DN, N) | 674 |
| Excluded molecule (unparseable SMILES, fewer than 2 carbons or 5 heavy atoms, absolute formal charge above 6, linear hydrocarbon linker longer than 12) | 64,696 |
| Formula weight outside 200 to 800 | 10,679 |
| Element outside C, H, N, O, S, P, F, Cl, Br, I | 2,489 |
| Stereo SMILES unusable | 31 |
| No RCSB ligand validation record | 33 |
| Alternate location in the validation rows | 2,054 |
| Ligand completeness not 1.0 | 1,015 |
| RSCC below 0.90 | 7,776 |
| Covalently bound to the polymer | 1,822 |
| **Passed** | **15,831** |

The "proper ligand" rules (ion, artefact, dummy, excluded molecule) port the PLINDER definitions at commit `a59a88668bdede857fc51ef5d3606eb0b0f25504`. The artefact list `artifacts_badlist.csv` has SHA-256 `37827e3adc8ac2fd5378ba5282a2898f660a7fc314e117448edfa45306e19b12`. RSCC, RSR and completeness come from the RCSB field `rcsb_nonpolymer_instance_validation_score`, which derives from the wwPDB validation report. A heavy-atom limit of 85 is also applied. 7,760 entries kept at least one instance; 14,558 kept none.

### 3. Geometry (5,371 entries)

The asymmetric unit and the first biological assembly of the 7,760 entries were downloaded as mmCIF (15,520 files, all available) and tested with gemmi 0.7.5:

- the ligand instance must be present in assembly 1 (3,464 candidate instances failed this);
- no alternate-location coordinates, complete heavy atoms, no covalent link to the polymer;
- **no other non-polymer molecule within 4.0 Å of any ligand heavy atom** (water excluded; ions are allowed and counted; 6,108 ligand copies failed on a non-ion neighbour);
- at least one protein heavy atom within 4.0 Å (4 ligand copies failed).

One ligand is kept per entry: the instance with the most protein heavy atoms within 4.0 Å. Ties go to higher RSCC, lower RSR, then instance and assembly-copy identifiers. The pocket chain is the protein chain with the most contacts. 2,389 entries had no passing instance. The remaining 5,371 entries are the geometry candidates, listed in `provenance/cluster-candidates.tsv`.

### 4. Diversity (1,515 selected)

- Pocket-chain sequences of the 5,371 candidates were clustered with MMseqs2 (commit `8cc5ce367b5638c4306c2d7cfc652dd099a4643f`) at 30 % sequence identity and 50 % coverage of both sequences (`-c 0.5 --cov-mode 0`). This gave 977 clusters.
- Inside each cluster, entries are visited in order of resolution (best first), then PDB id. An entry is kept when fewer than 3 are kept already and its ligand has ECFP4 Tanimoto below 0.70 (Morgan radius 2, 2,048 bits, stereo SMILES, RDKit) to every ligand kept so far in that cluster.
- 2,852 candidates were rejected by the cluster cap of 3 and 1,004 by ligand similarity.
- Result: 630 clusters contribute one case, 156 contribute two and 191 contribute three. The 1,515 cases carry 1,019 distinct ligand codes.

### Strata

The reference sets are PDBbind v2020 (19,037 complexes) and PoseBusters v1 (428 complexes). No selected entry shares a PDB id with them. The pocket-chain sequence of every selected entry was searched against all reference chains (MMseqs2 `easy-search`, `--min-seq-id 0 -c 0.5 --cov-mode 0`). Ligand similarity is the maximum ECFP4 Tanimoto against all 19,460 readable reference ligands.

| Stratum | Rule | Cases |
|---|---|---:|
| `new_target` | best sequence identity below 0.30 (536 of these had no qualifying alignment and are recorded as 0) | 641 |
| `known_target_new_ligand` | identity at least 0.30 and Tanimoto below 0.70 | 592 |
| `similar` | identity at least 0.30 and Tanimoto at least 0.70 | 282 |

Five PDBbind ligands could not be read, so they have no fingerprint (1lvk, 2pll, 3vjs, 3vjt, 4hrd). Their ids and sequences were kept. Eight selected entries match one of those five sequences at 0.30 identity or more. This is recorded as an annotation and did not change any stratum. The gate set before the selection (at least 1,000 complexes and at least 200 in `new_target`) passed.

**Third-party reference data are not part of this repository.** PDBbind and PoseBusters files were read during the original selection but are not copied here. Only derived numbers appear: `max_identity` and `max_Tanimoto` per case in `data/manifest.jsonl`, and counts and hashes in `provenance/reference_receipt.json`.

### Quality summary

All 1,515 entries are X-ray structures with resolution at most 2.5 Å and R-free at most 0.30 (maximum 0.2998). The ligand has RSCC at least 0.90, complete heavy atoms, no alternate location and no covalent link to the polymer, and no non-ion neighbour within 4 Å. `verify` re-checks these thresholds against `data/cases.tsv`.

### Frozen code identity

`provenance/protocol.json` records the SHA-256 of the selection script (`f8f0140295c11b51a98e9658b7c286ac6e44d3acaa91ffc711a704b9a04b2011`) and of its helper module (`f7d3d766b1e3bfa525339aecaa9446e56423cb4dbd9276ca00477c8fb5be64b6`), plus the library versions used (RDKit 2025.09.4, gemmi 0.7.5, NumPy 2.3.5, Python 3.13.15). The script itself is not copied into this repository; it lives in the private KITE research repository. `tools/import_freeze.py` shows how `data/` and `provenance/` were assembled from the original study directory.

## What the known-pocket inputs contain

The benchmark task is **docking into a known pocket**, not blind docking and not cofolding. The inputs carry information that comes from the crystal structure of the very complex being tested. Read this before comparing against methods that do not receive it.

**Information that comes from the crystal structure**

1. **Pocket location and box.** `box.json` is built around the crystal ligand. Over all 1,396 prepared cases the box centre lies 0.05 to 2.79 Å (median 0.81 Å) from the centroid of the crystal ligand's heavy atoms, the box edges are 10.7 to 37.5 Å (median 18.2 Å), and the whole crystal ligand lies inside the box in all 1,396 cases. Run `python tools/fbench.py pocket-stats` to reproduce these figures.
2. **Holo receptor.** `receptor.pdb` is the protein of the same crystal structure, with the selected ligand removed. Its side chains and loops are in the ligand-bound conformation. Other non-polymer components of the first biological assembly stay when the preparation rules keep them, for example required cofactors and metals. Methods that start from apo, predicted or cross-docked structures do not get this advantage.
3. **Ligand identity.** Bond orders come from the RCSB chemical component template (`SMILES_stereo`). The stereo configuration is taken from the crystal ligand's 3D structure, because the template alone disagreed with the crystal in 272 cases (269 plus the 3 G1 cases). The crystal therefore fixes the chirality of every ligand. This is identity, not pose.

**Information that does not come from the crystal pose**

- `query.sdf` and the other start files hold a ligand conformer produced by the frozen preparation step independently of the crystal coordinates (design record, `DESIGN_F_BENCHMARK` section 3). It sits far from the pocket: its centroid is 3.9 to 596.6 Å from the crystal ligand centroid (median 36.4 Å). Nothing in the inputs places the ligand in the pose being scored. The repository holds no code to regenerate the conformers.
- The crystal ligand coordinates are only in `data/evaluation-references.tar`, which `fbench.py` extracts to a separate directory.

**Input files per prepared case**

| File | Content |
|---|---|
| `receptor.pdb`, `receptor.pdbqt` | Prepared receptor (PDB and PDBQT) |
| `query.sdf`, `query.pdbqt` | Start conformer of the ligand (SDF and PDBQT) |
| `ga.sdf`, `gnina.sdf` | The same prepared conformer written for the KITE-GA and GNINA ports (identical coordinates in the 20 cases of shard 000 that were compared) |
| `box.json` | `center_A` and `size_A` (Å), receptor frame |

## Preparation outcomes and denominators

| Step | Cases | Remaining |
|---|---:|---:|
| Selected | 1,515 | 1,515 |
| G1: crystal ligand heavy-atom graph differs from the template (8YX5, 9AWX, 9BKQ) | 3 | 1,512 (main evaluation) |
| Preparation or engine front end failed | 116 | 1,396 (known-pocket inputs) |

116 cases have a recorded reason in `known_pocket_status`:

| Status | Cases | Meaning |
|---|---:|---|
| `E_QUERY_MACROCYCLE_SCOPE` | 37 | Ligand ring larger than 8 members, outside the engine scope |
| `E_ENGINE_REJECTED` | 25 | Input rejected by the frozen engine's checks |
| `E_PDB_FORMAT` | 23 | A non-polymer component does not fit the PDB format and could not be removed under the preparation rules |
| `E_PREP_RECEPTOR_TYPING` | 21 | Receptor atom typing failed |
| `E_STEREO` | 5 | A stereo centre could not be assigned from the crystal |
| `E_PREP_RECEPTOR_SELECTION` | 3 | Receptor selection failed |
| `E_PREP_PDBFIXER` | 1 | PDBFixer step failed |
| `E_PREP_QUERY` | 1 | Ligand query preparation failed |

Use the denominators like this:

- **1,512** is the main evaluation denominator. A preparation failure, crash, timeout or mapping failure counts as a failure there. The 116 unprepared cases stay in it.
- **1,396** is the denominator for methods that need the prepared inputs. State which one you report.
- The 3 G1 cases have no reference and are never scored.
- `g2_stereo_difference = 1` marks 272 cases (including the 3 G1 cases) whose template stereo differs from the crystal ligand. This is informational. They were not excluded.

## KITE Apex evaluation on 300 and 1,396 cases

The study lead clarified on 30 November and 10 December 2026 that F_Bench was used solely to evaluate standard KITE Apex and compare docking methods. The archived comparison covered all 15 nonempty combinations of KITE3, QVina2, GNINA and KITE-GA.

The first comparison included 300 prepared complexes, with 50 from each ligand torsion band (0–2, 3–5, 6–8, 9–11, 12–15 and 16 or more). Within each band the selection used a keyed SHA-256 of the complex ID before any score file was opened. The historical field `kite_mode_dev300` in `data/cases.tsv` identifies these cases. The full comparison included all 1,396 prepared complexes, including the original 300. The 116 additional reference cases lacked the prepared inputs needed for this four-engine comparison.

Earlier reports called this a mode-selection exercise. The 300-case report records that its recommendations were not applied to the product executable. The clarification above concerns standard KITE Apex.

## Evaluation language

The evaluation used by the original study, which a reproduction should follow:

- Heavy-atom RMSD between the predicted and the crystal ligand, in the receptor frame, with no fitting of the ligand.
- Graph and stereo aware, with symmetry: the minimum over the automorphisms of the molecular graph (RDKit). All hydrogens are removed before mapping, including hydrogens that define a double-bond stereo label. Stereo labels on four-connected phosphorus (pseudo-chirality) are removed from both molecules first. A pose that cannot be mapped is a failure, not zero.
- Success means RMSD of 2 Å or less. This is a binary indicator per pose. When several seeds are run, the per-case value is the average of the binary per-seed success indicators, not the success of an averaged RMSD.
- Physical validity: PoseBusters 0.6.5, `dock` configuration (22 checks). "Top1 + PB" needs both RMSD of 2 Å or less and all checks passed for the first pose.
- Report every paired difference with its case-paired bootstrap 95 % interval (percentile interval, 10,000 resamples, seed 20261004 in the original analysis script), including when zero lies inside the interval. Claim that one method is better only when the interval excludes zero.
- A method that uses a protein alignment to the crystal (cofolding) must say so; the ligand itself is never fitted.

The evaluator code of the original study is not part of this repository.

## Repository layout and file formats

```
README.md  CHANGELOG.md  VERSION  SHA256SUMS  .gitattributes
tools/fbench.py            command line tool (standard library only)
tools/import_freeze.py     how data/ and provenance/ were assembled (needs the original study directory)
tests/test_fbench.py       unit and integration tests
data/cases.tsv             one row per selected case (1,515 rows)
data/selected_ids.txt      the 1,515 PDB ids, sorted
data/manifest.jsonl        full filter record per case, with mmCIF URL and SHA-256 at download time
data/input-index.json      per prepared case: shard name and SHA-256 of each of its 7 files
data/known-pocket/         70 shards (shard-000.tar.gz ...), 20 cases each, docking inputs only
data/evaluation-references.tar   1,512 crystal ligand SDF files (ID.sdf), references only
provenance/                stage summaries, search query, protocol, candidate list, entry history
```

`data/cases.tsv` columns: `pdb_id`, `first_release`, `ligand` (CCD code), `instance`, `assembly_copy`, `pocket_chain`, `resolution_A`, `r_free`, `rscc`, `cluster` (MMseqs2 cluster representative), `stratum`, `evaluation` (1 for the 1,512 main cases), `known_pocket_status` (`ready`, `G1_GRAPH_MISMATCH` or an `E_*` code), `g2_stereo_difference`, `kite_mode_dev300`, `reference_sha256` (empty for G1).

Other files:

- `provenance/cluster-candidates.tsv`: the 5,371 geometry candidates with cluster id, resolution and stereo SMILES.
- `provenance/entry-history.tsv`: for each of the 22,318 searched ids, the last stage it reached (`search_hit`, `metadata_filter_pass`, `geometry_pass`, `selected`).
- `provenance/*.json`: counts, rejection reasons and output hashes per stage; `protocol.json` holds thresholds, versions and sort keys; `reference_receipt.json` holds reference-set counts and hashes.
- Shards use member names `fixtures/<lower-case id>/<file>`. `fbench.py` writes them as `<ID>/<file>`.
- Raw mmCIF files are not redistributed. `manifest.jsonl` has their RCSB URLs and the SHA-256 values of the files downloaded on 2026-10-10. RCSB can revise entries, so a new download can differ.

**Line endings.** Some frozen text files (`data/input-index.json`, `provenance/protocol.json`) contain CRLF line ends because they were written on Windows. `.gitattributes` marks `/data/**`, `/provenance/**` and `/SHA256SUMS` as `-text`, so Git stores and checks them out byte for byte whatever `core.autocrlf` says. Do not convert these files.

## Quick start

All commands run from the repository root. Examples use case `10GW` (ligand 6PG, stratum `known_target_new_ligand`).

Check that every file is intact, the archives agree with the index, and the counts are consistent:

```bash
python tools/fbench.py verify
```

Expected last line: `F_Bench 1.0.0-rc.1: OK`. Use `verify --quick` to skip hashing the archive members. The standard tool works as well, because `SHA256SUMS` uses LF line ends:

```bash
sha256sum -c SHA256SUMS
```

Headline counts and one case:

```bash
python tools/fbench.py summary
python tools/fbench.py show 10GW
```

List ids (filters: `--stratum`, `--dev300`, `--non-dev300`, `--status ready|not-ready|evaluation`):

```bash
python tools/fbench.py ids --status ready --stratum new_target
```

Extract docking inputs and evaluation references into **two different new directories**:

```bash
python tools/fbench.py extract-inputs     --ids 10GW --out work/inputs
python tools/fbench.py extract-references --ids 10GW --out work/references
```

`--ids` takes several ids, `--ids-file FILE` reads one id per line, and `--all` takes every eligible case (1,396 for inputs, 1,512 for references; add `--stratum` to narrow it). Every extracted file is hashed against the index before it is written, and each directory gets a `SHA256SUMS` and a marker file. The tool refuses to write into a non-empty directory, inside `data/`, `provenance/`, `tools/`, `tests/` or `.git`, or into a directory nested in an earlier extraction. Members that are not regular files, or whose names do not match the expected pattern, are rejected, and nothing is extracted by tar path.

Then dock `work/inputs/10GW/query.sdf` into `work/inputs/10GW/receptor.pdb` with the box in `box.json`. For example, with AutoDock Vina-style tools:

```bash
python -c "import json;b=json.load(open('work/inputs/10GW/box.json'));print(*b['center_A'],*b['size_A'])"
```

prints `cx cy cz sx sy sz` for your engine. Score your poses against `work/references/10GW.sdf` only after docking has finished.

Run the tests:

```bash
python -m unittest discover -s tests -v
```

Without RDKit one test is skipped (the selection rebuild).

## Repeating the selection

```bash
python tools/fbench.py rebuild                 # needs RDKit
python tools/fbench.py rebuild --out work/rebuild
```

`rebuild` reads the 5,371 candidates and their frozen cluster ids from `provenance/cluster-candidates.tsv`, applies the greedy rule of step 4 with RDKit (ECFP4, 2,048 bits, Tanimoto 0.70, cap 3, resolution then PDB id), and compares the result with `data/selected_ids.txt` and with the rejection counts in `provenance/cluster.json`. With RDKit 2025.09.4, the version of the frozen run, it selects exactly the same 1,515 ids (cap rejected 2,852, similarity rejected 1,004) and exits with code 0. A different RDKit version can differ if a Tanimoto value lies close to 0.70; the command prints both lists of differences and exits with code 1.

What this repeats, and what it does not:

| Stage | Repeatable from this repository |
|---|---|
| Search, metadata, ligand filters, downloads, geometry | No. They need the live RCSB service and the raw mmCIF files; the recorded counts, query and hashes are in `provenance/` |
| Sequence clustering (977 clusters) | No. The pocket sequences of the 5,371 candidates are not stored; the cluster ids are |
| Greedy selection to 1,515 | **Yes** (`rebuild`) |
| Strata | No. They need PDBbind and PoseBusters, which are not redistributed; per-case `max_identity` and `max_Tanimoto` are in `manifest.jsonl` and `verify` checks the stratum rule against them |
| Receptor and ligand preparation | No. The prepared outputs are provided, the preparation code is not |

## Versioning policy

Releases are named `MAJOR.MINOR.PATCH` and tagged `vMAJOR.MINOR.PATCH` by the maintainers. This candidate is `1.0.0-rc.1` (see `VERSION`); the suffix is dropped at the first release. Each release has a `CHANGELOG.md` entry, an updated `SHA256SUMS`, and a passing `python tools/fbench.py verify`. Cite a result as `F_Bench <version>` together with the output of `sha256sum SHA256SUMS`.

Fingerprint of this candidate: `sha256sum SHA256SUMS` = `437366256ba3863b01310c7315303759c1975ba211c51356d25b4a2699069070`.

| Change | Level | Rule |
|---|---|---|
| Docs, tools, tests, typo fixes; nothing under `data/` or `provenance/` changes | PATCH | Bytes of every checksummed file stay the same |
| **Addition**: new cases, new input sets or new files | MINOR | All existing rows, ids, flags and file hashes stay byte-identical. New cases go into new files with their own provenance and query window, so results on the earlier set stay comparable. An extended window must state its new dates and repeat the time-scope statement |
| **Change**: different thresholds or pipeline, replaced or re-prepared inputs or references, different denominators | MAJOR | Old files stay available under the old tag. A re-preparation that is offered next to the old inputs as an additional set is MINOR; replacing the old inputs is MAJOR |
| **Removal**: a case is withdrawn (for example the entry is obsoleted, a reference is wrong, or a licence issue appears) | MAJOR | The case is never deleted silently. A `data/withdrawals.tsv` lists id, version, reason and replacement, and the CHANGELOG states the new denominators |

Between releases, a known error is announced in the CHANGELOG as a known issue without changing frozen data. The numbers in this README (1,515 selected, 3 G1, 1,512 main evaluation, 1,396 inputs, 116 not prepared) hold for every `1.x` release. The 2023-06-01 start, the 2026-09-30 end of the first window and the first observed date 2023-06-07 are part of `1.x`. Release tags, GitHub releases and Zenodo records are created by the maintainers only; none exists for this candidate.

## Contributing

- **Errata.** Open an issue with the PDB id, the file or column, and the evidence (a short script or a check of the RCSB record). Do not edit frozen files in a pull request. Corrections follow the policy above.
- **Tools, tests, docs.** Pull requests are welcome. Keep the tool standard-library only, run `python -m unittest discover -s tests` and `python tools/fbench.py verify`, and do not change the bytes of `data/` or `provenance/`.
- **Additions.** A proposal for new cases must include the query, the filters and the provenance records in the same form as `provenance/`, explain how the new window relates to the time scope above, and pass `verify` with an updated `SHA256SUMS` in a MINOR release.
- **Results.** When you publish numbers on F_Bench, state the version and fingerprint, the denominator (1,512 or 1,396), how failures are counted, and whether your method received the box and the holo receptor, as described above.

## Sources, licences and citation

- **Structures and metadata:** RCSB PDB (Search API, Data API, mmCIF files and the chemical component dictionary). Read the [wwPDB terms of use](https://www.wwpdb.org/about/usage-policies) for the source data. They apply to the PDB archive only. Original author-curated selection tables and documentation in this repository are prepared under `CC BY 4.0` (`LICENSE-DATA.md`), while PDB archive structures remain under wwPDB `CC0 1.0`.
- **Ligand rules:** PLINDER, commit `a59a88668bdede857fc51ef5d3606eb0b0f25504`, file `ligand_utils.py` (SHA-256 `7539938265b587089275a2e17340bc7d6c826676295d1786c4ca2062289ff337`) and the artefact list named above. Their rules were ported; no PLINDER file is copied here.
- **Tools used in selection:** MMseqs2, RDKit, gemmi, NumPy. Evaluation uses PoseBusters 0.6.5.
- **Reference sets used only for strata:** PDBbind v2020 and PoseBusters v1. They are third-party data under their own terms and are not included.
- **Time scope:** Passaro et al., Boltz-2, as cited above. Related time-split benchmarks that were noted at design time: Runs N' Poses (bioRxiv 2025.02.03.636309) and Bento (bioRxiv 2025.12.30.696741). Overlap of identities with them was planned but is not reported here.
- **Licences for this repository (prepared for public release):** First-party Python code (`tools/`, `tests/`) is licensed under the [Apache License, Version 2.0](LICENSE) (`Apache-2.0`), permitting academic and commercial use. Author-curated selection tables and documentation are prepared under [CC BY 4.0](LICENSE-DATA.md); wwPDB structures carry `CC0 1.0` (`THIRD_PARTY_NOTICES.md`). (`zduzgun/F_Bench` is currently private pending institutional release confirmation.)
- **Citation:** See [`CITATION.cff`](CITATION.cff).


---

## License, Commercial Use, Citation & Trademark

### License

F_Bench is licensed under the [Apache License, Version 2.0](LICENSE) (`SPDX-License-Identifier: Apache-2.0`). The license permits academic and commercial use, modification, and redistribution subject to its terms.

Third-party software, model weights, datasets, and other materials retain their respective upstream licenses. See [`NOTICE`](NOTICE) and [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md) for component-level details.

> **Repository Status:** Private release candidate `1.0.0-rc.1` (`PENDING_RIGHTS_CONFIRMATION`). Zero checksummed bytes under `data/`, `provenance/`, or `SHA256SUMS` were modified.

### Citation

If you use F_Bench in scientific research, please cite the software release ([`CITATION.cff`](CITATION.cff)) and associated publication as good scientific practice.

### Commercial use

Commercial use of the Apache-2.0-licensed software does not require a separate commercial agreement.

Optional enterprise support, custom integrations, and managed deployment services may be offered separately under independent agreements.

### Trademark

The Apache-2.0 software license does not grant rights to use `KITE`, `KITE Studio`, `KITE Apex`, `KITE Affinity`, or `AssayHub` names, logos, or branding beyond reasonable nominative attribution permitted by applicable law and Section 6 of the license. See [`TRADEMARK_POLICY.md`](TRADEMARK_POLICY.md).

## Acknowledgments

We thank the [wwPDB](https://www.wwpdb.org) team and structural biology depositors for maintaining the open Protein Data Bank archive, and the [PLINDER](https://github.com/plinder-org/plinder), [PoseBusters](https://github.com/maabuu/posebusters), [Boltz-2](https://github.com/jwohlwend/boltz), [MMseqs2](https://github.com/soedinglab/MMseqs2), [RDKit](https://github.com/rdkit/rdkit), and [Gemmi](https://github.com/project-gemmi/gemmi) teams for making their ligand curation rules, validation tools, and open-source structural bioinformatics libraries available to the community. We also thank the Barcelona Supercomputing Center (BSC-CNS, MareNostrum 5) and TÜBİTAK ULAKBİM (TRUBA) for high-performance computing resources.

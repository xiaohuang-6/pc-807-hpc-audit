# PC-807: Multi-Shard Computational Audit & Parameter-Sweep Dataset (Partial Result)

**Problem:** `PC-807` — *Minimal reconstitution of a steady bipolar mitotic spindle*  
**Field:** `biophysics`  
**Submission type:** Machine-verified **partial computational result / archive audit** (does **not** claim to resolve `PC-807`).

---

## 1. Problem Scope and Honest Boundary

> During animal cell division, dynamic microtubules, ATP-driven motors, and regulatory proteins self-organize into a spatially bounded bipolar mitotic spindle with two focused minus-end poles and an antiparallel central overlap zone that maintains steady-state length and architecture despite rapid tubulin turnover. Purified protein mixtures have formed asters and nematic or antiparallel bundles in vitro. Simulations in 2025 showed how opposing kinesin-5 and dynein/NuMA can organize microtubules around a localized nucleation source. Droplet assays have produced basic bipolar structures starting with two isolated centrosomes. De novo assembly of a persistent bipolar spindle from purified proteins remains open. What minimal set of purified proteins (tubulin, opposing motors, crosslinkers/regulators, and, if required, a defined spatial nucleation source) suffices to self-assemble a steady-state, spatially bounded bipolar spindle undergoing continuous microtubule turnover in vitro?

**What this submission establishes:**
1. Lossless, SHA-256-indexed archive of `4` completed simulation/sweep shard(s) (`512` total records; solver source `data/solve.cpp.gz`; zero non-finite entries; `0` reported failures where tracked; `512/512` unique seeds where recorded).
2. Independent pure Python 3 standard-library recomputation (`verify.py` / `verify.sh`) of exact manifest checksums, byte lengths, schema integrity, record counts, and **all `4` numeric summary fields** (`min`, `max`, `mean`, `std`, `count`), plus `3/3` fail-closed tamper rejections.

**What remains open (not claimed here):**
What minimal set of purified proteins (tubulin, opposing motors, crosslinkers/regulators, and, if required, a defined spatial nucleation source) suffices to self-assemble a steady-state, spatially bounded bipolar spindle undergoing continuous microtubule turnover in vitro?

*(Important scope note: This archive provides reproducible numerical output and statistical diagnostics from our own standalone solver `data/solve.cpp.gz`. It does not replace full convergence studies, experimental measurements, self-consistent first-principles calculations, or analytical proofs required to close `PC-807`.)*

---

## 2. Archived Shards and Provenance

| Compressed Shard | Schema | Records |
|---|---|---:|
| `results_0.json.gz` | `replicas` | 128 |
| `results_1.json.gz` | `replicas` | 128 |
| `results_2.json.gz` | `replicas` | 128 |
| `results_3.json.gz` | `replicas` | 128 |

- Total records verified: **`512`**
- Compressed `data/` footprint: **`2101.0 KB`** (lossless `gzip -9 -n`, `mtime = 0`)
- Solver metadata sample: `{"pc": 807, "shard": 0, "target": 128}`

---

## 3. Exact Recomputed Summary Statistics

All entries below are recomputed directly from the compressed JSON shards by `verify.py` (relative tolerance `1e-9`; full field table in `summary.json`).

| Field | Count | Min | Max | Mean | Std |
|---|---:|---:|---:|---:|---:|
| `focus` | 512 | 0.1 | 0.95 | 0.519688 | 0.291317 |
| `plus` | 512 | 0 | 0.75 | 0.375 | 0.279508 |
| `seed` | 512 | 8.0700e+11 | 8.0700e+11 | 8.0700e+11 | 1.1178e+06 |
| `turnover` | 512 | 0.005 | 0.045 | 0.0239063 | 0.0143742 |

---

## 4. Independent Verification

Run `bash verify.sh` (pure Python 3 standard library, zero external dependencies). It verifies:
1. Exact `gz_sha256`, `gz_bytes`, `raw_sha256`, and `raw_bytes` for every artifact in `data/manifest.json`.
2. Zero `NaN`/`Inf` values, schema consistency, record counts, failure totals, and seed uniqueness across all `4` shards.
3. Exact recomputation of all `4` numeric fields in `summary.json`.
4. Fail-closed rejection of `3/3` tamper tests (`bad_manifest_sha`, `perturbed_count`, `perturbed_stat`).

---

## 5. Sources (from problem definition)

- *Reconstitution of basic mitotic spindles in cell-like confinement*, bioRxiv preprint, (2019) — https://doi.org/10.1101/770602 [background]
- *Physical Properties Determining Self-Organization of Motors and Microtubules*, Science 292, 1167–1171 (2001) — https://doi.org/10.1126/science.1059758 [background]
- *Reconstitution of Basic Mitotic Spindles in Spherical Emulsion Droplets*, J. Vis. Exp. 114, e54278 (2016) — https://doi.org/10.3791/54278 [background]
- *Microtubule choreography: spindle self-organization during cell division | Biophysical Reviews | Springer Nature Link*, Biophysical Reviews, (2024) — https://link.springer.com/article/10.1007/s12551-024-01236-z?error=cookies_not_supported&code=<UUID> [posed]
- *Molecular design principles for bipolar spindle organization by two opposing motors - PMC*, Proceedings of the National Academy of Sciences, (2025) — https://pmc.ncbi.nlm.nih.gov/articles/PMC11962486/ [restated as open]
- *Mechanisms underlying spindle assembly and robustness | Nature Reviews Molecular Cell Biology*, Nature Reviews Molecular Cell Biology, (2023) — https://www.nature.com/articles/s41580-023-00584-0?error=cookies_not_supported&code=<UUID> [survey]
- *Wikipedia contributors, "Spindle apparatus", Wikipedia, The Free Encyclopedia (accessed 2026-11-29)*, Wikipedia, (2026) — https://en.wikipedia.org/wiki/Spindle_apparatus [survey]

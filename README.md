# notebook-research

Jean-François Brisson's Google Colab notebook research, extracted from Google Drive
and published as-is for reproducibility. Spark AI NLP, Fredericton, New Brunswick, Canada.

## What is here

- `EXTRACTION.md` — the digest: every notebook inventoried, the measured results
  pulled out, the reusable code named, and the honest limits stated.
- `notebooks/` — the 17 original `.ipynb` files from the Drive folder
  "Colab Notebooks" (Aug 2025 – Jul 2026), filenames preserved.
- `docs/deterministic-swarm-routing.md` — the Google Doc "Deterministic Swarm
  Routing Implementation", exported as text. **Authorship: David Niedzwiecki /
  SovereignNexus, not Jean-François Brisson.** Its verification claims are
  asserted in prose, not demonstrated by run output (see `EXTRACTION.md`).

## Honest status

Only **1 of the 17 notebooks has a real measured run**: `Untitled7.ipynb`
(Ω-Genesis v1.0, 10M iterations) — CCI 0.8862, spooky correlation 0.9005,
empathy 0.5503, self-knowing 0.0, zero bubble events. The rest are code that
was never run, failed before running, or empty. 11 notebooks hold content;
6 are empty or stubs.

Two numbers in the Ω notebooks must **not** be cited as results:

- The 0.947 "time-reduction fidelity" is a hard cap written in the code
  (`min(0.947, …)`), not a measurement.
- The Doc's verification claims (Sentinel blocking, routing, 1,000-request
  drift test) are prose, not run output.

OES-32 v14 (`oes32_v14_improved.py`, 1B iterations) is referenced by
`Untitled4.ipynb` but is not in this folder.

## Contents by topic

- **Ω-Genesis** (Untitled6–9): coherence / CCI experiments, Klein resonance
  41.176 Hz, 10M- and 100M-iteration configs.
- **OES-32** (OES32 7, Untitled5, Untitled10–11): detection simulator —
  v0.9 / v0.9.2 hierarchical sims, v13.2 JAX sim (64×64 field).
- **Swarm routing** (the Doc): QIS router with Shannon Entropy Sentinel,
  6-channel 5W1H phase map, SHA-256 LRU cache.
- **Roadmap** (Untitled2): 2026–2076 timeline (Edmundston hub → interstellar).
- **Utilities** (Untitled0–1, Untitled3–4): book-export "copycode" helper,
  Moltbook registration script (never run, no key captured), shell runner.

## Licence

GNU Affero General Public License v3.0 only (AGPL-3.0-only). See `LICENSE`.

Copyright (c) 2026 Jean-François Brisson, Spark AI NLP, for the notebooks and
the extraction. The swarm-routing document remains the work of its author
(see its header).

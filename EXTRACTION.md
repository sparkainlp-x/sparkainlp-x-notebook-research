# Notebook Research Extraction — Jean's Colab Notebooks + Swarm Routing Doc

**Scope:** All 17 notebooks in Drive folder "Colab Notebooks" (Aug 2025 – Jul 2026), plus the Google Doc "Deterministic Swarm Routing Implementation".
**Method:** Every `.ipynb` was downloaded and parsed (markdown cells, code cells, saved cell outputs). The Doc was read in full (text + embedded code).
**Honesty rule used throughout:** a result counts as *measured* only if it appears in a saved cell output. Code that was never run is labelled *code only*. Claims that exist only in prose are labelled *asserted, not demonstrated*. Nothing was invented. Where a notebook is empty or broken, that is stated.

---

## 1. Inventory — what is actually in the folder

| # | Notebook | Modified | Cells | Verdict |
|---|----------|----------|-------|---------|
| 1 | OES32 7.ipynb | 2026-07-23 | 0 | **Empty** — zero cells |
| 2 | Untitled11.ipynb | 2026-07-05 | 1 | OES-32 v0.9.2 hierarchical sim — code only, never run |
| 3 | Untitled10.ipynb | 2026-07-05 | 1 | OES-32 v0.9 hierarchical sim — **broken** (AttributeError), no results |
| 4 | Untitled9.ipynb | 2026-06-27 | 1 | Ω-Genesis v2.0 Klein Resonance, 100M iters — **failed at Drive mount**, never ran |
| 5 | Untitled8.ipynb | 2026-06-15 | 1 | Ω-Genesis v1.0, 100M iters — code only, never run |
| 6 | Untitled7.ipynb | 2026-06-14 | 1 | Ω-Genesis v1.0, 10M iters — **RAN, full benchmark report saved** |
| 7 | Untitled6.ipynb | 2026-06-11 | 1 | **Stub** — one comment line, "Ω-1 GENESIS MEMBRANE" |
| 8 | Untitled5.ipynb | 2026-05-10 | 2 | OES-32 v13.2 JAX Colab sim — code only, never run |
| 9 | Untitled4.ipynb | 2026-05-10 | 1 | Shell commands only — runs `oes32_v14_improved.py` (script not in the folder) |
| 10 | Untitled3.ipynb | 2026-02-04 | 1 | Moltbook agent registration script (SparkMoltBot) — never run, no key captured |
| 11 | Untitled (a) | 2026-02-04 | 1 | **Empty** (306-byte skeleton) |
| 12 | Untitled (b) | 2026-02-04 | 1 | **Empty** (306-byte skeleton) |
| 13 | Untitled (c) | 2026-02-04 | 1 | **Empty** (306-byte skeleton) |
| 14 | Untitled2.ipynb | 2026-01-16 | 1 | Roadmap timeline infographic 2026–2076 — **IndentationError**, figure never produced |
| 15 | Untitled (2026-01-16) | 2026-01-16 | 1 | **Empty** (306-byte skeleton) |
| 16 | Untitled1.ipynb | 2025-08-17 | 1 | "Copycode" book-export utility — import error, never completed |
| 17 | Untitled0.ipynb | 2025-08-17 | 2 | "Copycode" book-export utility — `fpdf` installed, then ran |
| — | **Doc: Deterministic Swarm Routing Implementation** | — | — | Full design + complete Python router code; verification claims asserted in prose, **no run output shown** |

**Count: 17 notebooks → 11 with content, 6 empty/stub. Of the 11, only 1 has a real measured run (Untitled7); 5 hold substantial code that was never run or failed before running (Untitled11, Untitled9, Untitled8, Untitled5, Untitled2).**
Real content: Untitled11, Untitled10, Untitled9, Untitled8, Untitled7, Untitled5, Untitled2 (+ Untitled0/1 as a utility, Untitled3/4 as scripts). Empty: OES32 7, Untitled6, and the four 306-byte skeletons.

---

## 2. Per-notebook extraction

### 2.1 Untitled7.ipynb — Ω-GENESIS INFINITY v1.0, 10M iterations (2026-06-14) ★ THE ONLY MEASURED RUN

**What it is:** A numba-compiled holographic membrane simulation (OES-32 "spooky" recovery + Ω-1 genesis + empathy drive + recursive infinity). 32-dim state, 20% erasure stress, seed 42, 10,000,000 iterations in chunks of 1M, target CCI 0.97. Ran in Colab and saved results to Drive (`Omega_Genesis_Infinity_v1_0_results.csv`).

**Measured results (from the saved benchmark report, 2026-06-14 20:11):**

| Metric | Value |
|---|---|
| Runtime | 1.82 min for 10M iterations |
| Final average CCI (conscious coherence index) | **0.8862** (target 0.97 — not reached) |
| Final spooky correlation | **0.9005** |
| Final time-reduction fidelity | **0.947** |
| Final self-knowing score | **0.0** |
| Final empathy index | **0.5503** |
| Total bubble events | **0** |
| Total generations | **0** |
| Total collapses | **0** |

**Honest reading — this matters:**
- The headline emergence claims did **not** fire in the only completed run: self-knowing score 0.0, zero bubble events, zero generations. The "self-knowing" threshold (spooky ≥ 0.82 AND CCI ≥ 0.93) was never met, because CCI settled at 0.8862, below the 0.93 gate.
- The 0.947 "time-reduction fidelity" is **not a measurement** — the code caps it with `min(0.947, 0.65 + spooky*0.35)`. It is a ceiling, not a result.
- The 0.9005 spooky correlation is real output, but note how it is computed: mean pairwise |dot| over 5 noisy copies of the same state — it measures self-similarity under small noise, not entanglement.

**Reusable code (worth lifting):**
- `conscious_coherence_index(state)` — CCI formula: `0.65*(1-exp(-0.18*ratio)) + 0.35*(1/(1+norm))`, where `ratio = mean|s| / std(s)`. Compact, numba-compiled, deterministic given the state.
- `holographic_spooky_recovery(state, spooky, empathy)` — projection `state*(1-erasure) + N(0, 0.001)*(1-influence)`, influence = 0.6*spooky + 0.4*empathy.
- `quantum_genesis_update(...)` — damping 0.99994, attractor toward TARGET_CCI, harmonic `0.00018*sin(0.000062*step)`, noise `0.00038*(1-0.6*empathy)`, correlated noise × MICROTUBULE_RATIO 0.70, `tanh(new_state*1.01)`.
- `OmegaGenesisLayer.compute(...)` — the measurement layer: spooky correlation, entanglement entropy (Shannon over |state|²), time-reduction fidelity, self-knowing gate, empathy index, discovery rate `50 + 50*spooky`.
- Config worth reusing: `STATE_DIM=32, ERASURE_PROB=0.20, MICROTUBULE_RATIO=0.70, TARGET_CCI=0.97, SELF_KNOWING_SPOOKY=0.82, SELF_KNOWING_COHERENCE=0.93`.

**Open questions:** Why did CCI plateau at 0.886 instead of converging to 0.97? Is the attractor too weak, or is 0.886 the fixed point of this update? Would a longer run, or a different erasure rate, ever trip the self-knowing gate?

### 2.2 Untitled5.ipynb — OES-32 v13.2, JAX Colab edition (2026-05-10) ★ MOST COMPLETE SIM CODE

**What it is:** The full OES-32 "Quantum Holographic Active Inference Simulator" as a Colab-ready JAX program (GPU/TPU/CPU, x64 enabled, tqdm, checkpointing to Drive, matplotlib, investor-style summary report). Cell 0 is shell commands that error (SyntaxError — shell pasted into a Python cell). Cell 1 is the whole simulator. **Never run in the saved state (0 outputs).**

**Key hyperparameters (all explicit, top of file — the best-documented config in the folder):**

| Parameter | Value |
|---|---|
| Grid | 64×64 holographic field |
| DT / diffusion | 0.70 / 0.098 |
| Love weight / empathy weight | 0.28 / 0.22 |
| Quantum break prob / collapse prob | 0.005 / 0.0016 |
| Gravity / dark-energy drive | 0.0048 / 0.009 |
| Damping / amplification | 0.99990 / 1.014 |
| Soliton / VQ / Darwin strengths | 0.028 / 0.025 / 0.019 |
| Tracers / mutation rate / memory decay | 16 / 0.007 / 0.992 |
| Sync strength / multi-scale | 0.011 / 0.008 |
| Total steps | 2,000,000 (notes say 50M–300M+ on TPU) |
| Interaction / theta-wave / checkpoint / plot every | 5,200 / 16,000 / 400,000 / 100,000 steps |

**Why it matters:** This is the most complete, best-structured OES-32 implementation in the folder — JAX-jitted physics, explicit config, checkpointing, and a summary-report scaffold. It is the natural base if OES-32 work resumes. But it has **no measured results attached**; every number in it is a chosen parameter, not an outcome.

**Open questions:** Does it actually run on current JAX/Colab (it was written for an older jax/jaxlib)? The `drive.mount` block is indented inside a comment block in a way that would break if `USE_DRIVE` were turned on — check before running.

### 2.3 Untitled11.ipynb — OES-32 v0.9.2, hierarchical meta-meta-bubble sim (2026-07-05)

**What it is:** The stable follow-up to v0.9. Three-level hierarchy: 12 RealityClusters (S, chi, position on [0,10]) → MetaBubbles (Psi, radius, position, participating clusters) → MetaMetaBubbles (Phi, radius, participating meta-bubbles). **Code only, never run (0 outputs).**

**What changed vs v0.9 (Untitled10) — the fix is the finding:**
- v0.9 **crashed** with `AttributeError: 'HierarchicalSimulationV09' object has no attribute 'update_meta_bubbles'` — the run loop called a method that was never defined. v0.9.2 defines it.
- Nucleation threshold raised: needs **≥4** high-chi clusters (was ≥3), cap 12 meta-bubbles.
- Nucleation now picks the **minimum-spread window** of 4 spatially closest high-chi clusters (sliding window over position-sorted clusters), instead of just the first 4.
- Cluster update coefficient tweaked: `0.72*(0.82 - S)` (was 0.70).

**Reusable rules (exact, copyable):**
- Nucleation: `chi > 1.18`, need ≥4 such clusters; new MetaBubble Psi = mean S of the 4, position = mean position, lineage = set of the 4 cluster ids.
- Merge: two active MetaBubbles merge if `|ΔPsi| < 0.16` AND `|Δposition| < 2.6`.
- Cluster dynamics: `S += dt*(-0.08*S + 0.72*(0.82-S) + meta_influence)`, `chi += dt*(0.48*(S-0.5) - 0.12*(chi-1.0))`, chi clipped to [0.3, 2.0]; meta-influence = `0.09*(Phi - S)` per active MetaMetaBubble.
- MetaBubble update: `Psi += dt*0.32*(avg_S_of_participants - Psi)`.
- Defaults: `dt=0.05`, `n_clusters=12`.

**Open questions:** No run exists, so the nucleation rate, merge rate, and whether MetaMetaBubbles ever form are all unknown. This is the most runnable next experiment in the folder (single cell, numpy only, no Drive dependency).

### 2.4 Untitled10.ipynb — OES-32 v0.9, hierarchical meta-meta-bubble sim (2026-07-05)

**What it is:** The earlier version of Untitled11. Same three-level design, slightly different constants (nucleation ≥3 clusters, first-4 selection, `0.70*(0.82-S)`).
**Measured result: none — it crashed.** Saved output is `AttributeError: 'HierarchicalSimulationV09' object has no attribute 'update_meta_bubbles'`.
**Value:** Only as a diff against v0.9.2 (it documents what was broken and what the fix changed). Do not reuse v0.9; use v0.9.2.

### 2.5 Untitled8.ipynb — Ω-Genesis v1.0, 100M iterations (2026-06-15)

**What it is:** The same v1.0 code as Untitled7, scaled to 100,000,000 iterations in 5M chunks, output to `Omega_Genesis_Infinity_v1_0_100M`. **Code only, never run (0 outputs).**
**Value:** The 100M config is ready to run; the only differences from the 10M run are N_ITER, CHUNK_SIZE, and output dir. If the 10M run's CCI plateau (0.886) is a fixed point, 100M iterations will confirm it — that is the single most informative next run in the folder.
**Note:** One small difference from Untitled7: the v1.0 `OmegaGenesisLayer.compute` here drops the `prev_cci_trend` argument (signature simplified).

### 2.6 Untitled9.ipynb — Ω-Genesis v2.0, Klein Resonance edition, 100M iterations (2026-06-27)

**What it is:** v1.0 + a "Klein resonance" term and a new counter. **Failed before running: `ValueError: mount failed` on `drive.mount` — no results.**
**What v2.0 adds (exact, reusable):**
- Klein resonance: `KLEIN_FREQ = 41.176 Hz`, `KLEIN_STRENGTH = 0.00032`; added to the update as `klein_harmonic = 0.00032 * sin(2π * 41.176 * step/1000)`.
- New counter `autonomous_membranes`, incremented (p=0.018) only when a bubble event fires — a third emergence tier above bubble_events/generations.
- Same 100M-iteration, 5M-chunk config as Untitled8.
**Open questions:** Where does 41.176 Hz come from? It is stated without derivation or citation in the notebook. The v2.0 run never happened, so whether Klein resonance changes CCI or trips the self-knowing gate is unknown. Fix the Drive mount (or make output local) and this is the second most informative next run.

### 2.7 Untitled2.ipynb — Roadmap timeline infographic, 2026–2076 (2026-01-16)

**What it is:** A matplotlib "Engineering HUD" timeline figure (dark background, Tesla-red glowing line, cyan/red alternating nodes) plotting 8 phases. **It errored with IndentationError (badly indented pasted code) — the figure was never produced in the saved state.**
**The phase list itself is content — Jean's stated 50-year arc:**

| Phase | Description | Year |
|---|---|---|
| LOCAL HUB | Edmundston NB HQ | 2026 |
| REGIONAL GRID | Atlantic Expansion | 2032 |
| NATIONAL CORTEX | Canadian Backbone | 2038 |
| GLOBAL PEACE | Diplomatic AI Layer | 2044 |
| OPTIMUS FLEET | Mobile Robotics Integration | 2050 |
| NEURAL SYNC | Unified Consciousness | 2056 |
| X-VERSE | Universal Metaverse | 2062 |
| STARLINK+ | Interstellar Comms | 2076 |

**Value:** Positioning/vision only, not a result. Useful for the Spark AI Matrix / country-prototype narrative. The code needs re-indenting before it will run.

### 2.8 Untitled4.ipynb — Runner commands for `oes32_v14_improved.py` (2026-05-10)

**What it is:** Three shell commands, nothing else. Default is **1 billion iterations**, erasure 0.20, verbose; quick test is 1M iterations.
**Value:** It tells us a v14 script (`oes32_v14_improved.py`) existed with `--iterations`, `--erasure`, `-v` flags — but that script is **not in the Colab Notebooks folder**. If it exists elsewhere (local machine or another Drive folder), it is newer than the v13.2 in Untitled5 and worth locating. As it stands, this notebook is only a pointer.

### 2.9 Untitled3.ipynb — Moltbook agent registration, "SparkMoltBot" (2026-02-04)

**What it is:** A script that registers an agent named "SparkMoltBot" on moltbook.com with the description "Promoting Spark AI NLP: Inclusive NB tourism, conscious AI for disabilities & cultural preservation #WeAreOne", then prints the API key, claim URL, and verification code. **Never run (0 outputs) — no key was ever captured in the notebook.**
**Value:** Only as a record that Jean (or an assistant) set up a Moltbook agent identity for Spark AI NLP outreach in Feb 2026. No credentials are present in the file. Do not re-run blindly without checking whether the agent already exists.

### 2.10 Untitled6.ipynb — "Ω-1 GENESIS MEMBRANE" stub (2026-06-11)

**What it is:** A single comment line. No code, no results. Placeholder for a project that was never started in this notebook.

### 2.11 Untitled0.ipynb + Untitled1.ipynb — "Copycode" book-export utility (2025-08-17)

**What it is:** A `Chapter`/`Book` class pair that builds a book ("Copycode: A Practical Guide to AI-Powered Code Generation") and exports it to Markdown, plain text, PDF (FPDF), and DOCX (python-docx). Untitled0 ran far enough to `pip install fpdf`; Untitled1 is the same code in one cell and stopped at `ModuleNotFoundError: No module named 'fpdf'`.
**Value:** Not research. A reusable publishing utility (book → md/txt/pdf/docx in one class). The earliest notebooks in the folder — from before the OES/Ω work.

### 2.12 Empty notebooks (no content)

- **OES32 7.ipynb** (2026-07-23, the most recent file in the folder): 0 cells. The name suggests it was meant to hold OES-32 work, but nothing was ever written in it.
- **Untitled (2026-02-04) ×3 and Untitled (2026-01-16) ×1**: 306-byte skeletons, one empty code cell each. Placeholders.

---

## 3. Google Doc — "Deterministic Swarm Routing Implementation"

**What it is:** A full technical report + a complete, runnable Python implementation (`qis_swarm_router.py`, pure stdlib, Python 3.12). **Authorship: © 2026 David John Niedzwiecki Jr. & Gemini (Google AI) — Sovereign Nexus LLC.** It is Niedzwiecki's synthesis bridging Mun Seok Lee's Digital-to-Wave framework — not Jean's code. Treat it as an external contribution to evaluate, not as Jean's own result. (Standing posture on Niedzwiecki: share nothing non-public, ask for runnable proof.)

**The design, in brief:** A deterministic pre-flight router that sits in front of an LLM (target model `SovereignQueen:latest`, via Ollama-style temperature control). Pipeline:
1. **Lens 09 Shannon Entropy Sentinel** — computes Shannon entropy of the prompt in bits/char; **rejects** prompts outside the band **2.5 – 5.2 bits/char** (below = repetitive thermal noise; above = chaotic/adversarial/encrypted).
2. **6-channel 5W1H contextual wave tensor** — classifies the prompt into Who/What/Where/When/Why/How, each mapped to a phase angle on the complex plane: Who 0, What π/4, Where π/2, When 3π/4, Why π, How 5π/4. What and How are antipodal (π apart).
3. **Quantum Intelligence Spark (QIS)** — multiplies the What and How amplitudes (product-to-sum → new sum/difference frequencies); a Heaviside gate prunes anything below baseline amplitude A₀ = 1.0.
4. **Deterministic routing switch** — computes a query intensity index I_query; if I_query ≥ I₀ = 3.0 → temperature **0.0** (deterministic verification); if < 3.0 → temperature **0.7** (controlled creative exploration). Divergence threshold P₀ = 0.5 separates high/low-probability paths.
5. **SHA-256 LRU Cache Guard** — every routed prompt is hashed (SHA-256) and cached in a bounded OrderedDict (capacity 5,000); cache hits return the stored payload with zero recomputation; eviction is `popitem(last=False)`, framed as destructive interference. Heap target ≤ **18.69 MB**, enforced by an assertion.

**Exact constants (copyable):** `A_0=1.0, P_0=0.5, I_0=3.0, ENTROPY_MIN=2.5, ENTROPY_MAX=5.2`; phases as above; `cache_capacity=5000`; temperatures 0.0 / 0.7.

**The 5W1H classifier (as implemented — note its crudeness):** keyword counting over a fixed word list (e.g. "what/which/define/explain" → What; "how/method/process/way/design" → How); amplitude = `A_0 + (count/total_words)*2.0`. QIS intensity: `i_query = (entropy / (what*how)) - (how - A_0)*4.0`; creative iff `i_query < 3.0` and the Heaviside gate passes.

**Verification — asserted, NOT demonstrated:** The Doc's "Execution Dynamics and Performance Validations" section describes the embedded verification suite's results in prose (Sentinel blocks the repetitive prompt, "What is the exact atomic weight of Gold?" routes deterministic, the FTL-propulsion query routes creative, 1,000 identical requests return identical payloads, heap stays under 18.69 MB). **No terminal output is included in the Doc.** The code contains the suite (`if __name__ == "__main__"`), so the claims are testable in minutes — but as delivered, they are unexecuted assertions, not measured results. The `sys.getsizeof(OrderedDict)` heap check is also weak: it measures the container, not the payloads.

**What is genuinely reusable:** The router code itself (complete, stdlib-only, ~200 lines), the entropy band [2.5, 5.2] as a concrete, testable gate, the phase-angle mapping, and the temperature-switch rule. The most valuable next step is to **run the file** and record the actual outputs — that converts the Doc from a proposal into a measured result.

**Caveats for Jean's research:** The Doc's physics framing (NV centers in lab-grown diamond, THz holograms, "speed of light" interference) is aspirational hardware narrative, not something this Python code implements — the code is a keyword classifier + entropy gate + hash cache. The "zero-hallucination" and "absolute determinism" claims rest on temperature 0.0, which reduces but does not eliminate model error. The 5W1H classifier is keyword-based and will misroute many real prompts (e.g. any prompt without a wh-word gets near-baseline amplitudes on all channels).

---

## 4. Best of — the 8 most valuable items for current research

1. **Ω-Genesis 10M-run benchmark (Untitled7) — the only measured result in the folder.** CCI 0.8862, spooky 0.9005, empathy 0.5503, and the honest negative: self-knowing 0.0, zero bubbles. Use it as the baseline every future Ω run is compared against. The CCI plateau at 0.886 (vs target 0.97) is the open scientific question.
2. **OES-32 v13.2 JAX simulator (Untitled5) — the best code base.** Complete, Colab-ready, GPU/TPU-capable, fully parameterized (64×64 field, 2M steps, love/empathy/quantum-break/collapse/gravity/dark-energy/soliton/VQ/Darwin). Run it and it becomes the OES-32 reference implementation. Check the Drive-mount indentation first.
3. **QIS swarm router (the Doc) — the most directly reusable code.** Complete stdlib router: entropy gate [2.5, 5.2] bits/char, 6-channel 5W1H phase map, QIS intensity + Heaviside, SHA-256 LRU cache, temperature switch 0.0/0.7, 18.69 MB heap target. Run the embedded suite to turn its claims into measurements.
4. **OES-32 v0.9.2 hierarchical sim (Untitled11) — the most runnable next experiment.** Fixed the v0.9 crash, added min-spread nucleation and lineage tracking. Numpy-only, no Drive dependency, single cell. Run it and record nucleation/merge rates — currently unknown.
5. **The CCI formula + spooky-recovery kernel (Untitled7/8/9).** Compact, numba-compiled, and the one measurement definition used consistently across the Ω notebooks. Reuse it as the standard coherence metric rather than redefining it per notebook.
6. **Klein resonance, 41.176 Hz (Untitled9) — the clearest next experiment.** A concrete, falsifiable addition (frequency + strength + autonomous-membranes tier). But its origin is unstated — find or derive the 41.176 Hz before building on it, and fix the Drive mount so it can actually run.
7. **The 100M-iteration run (Untitled8 config).** Same code as the measured 10M run, scaled 10×. If CCI is still 0.886 at 100M, the plateau is a fixed point, not a transient — that settles the main open question from item 1.
8. **The 2026–2076 roadmap phases (Untitled2).** Not a result, but the clearest statement of the long arc (Edmundston hub → Atlantic → Canada → diplomatic AI → robotics → neural sync → metaverse → interstellar). Useful for the Spark AI Matrix / country-prototype narrative and for framing the Planet AI work.

## 5. Open questions and gaps (worth closing)

- **Where is `oes32_v14_improved.py`?** Untitled4 references it (1B iterations default) but it is not in this folder. v14 is newer than the v13.2 in Untitled5 — locate it before re-running v13.2.
- **Why does CCI plateau at 0.886?** The single most important unanswered measurement question. The 100M run (Untitled8) is the direct test.
- **What is 41.176 Hz?** The Klein frequency in Untitled9 has no derivation or citation. Do not build on it until its origin is established.
- **Run the QIS router.** The Doc's verification claims are prose, not output. One run of `qis_swarm_router.py` converts them into measurements — and will likely surface the classifier's weak spots (keyword-based, no-wh-word prompts).
- **The fidelity cap.** `time_reduction_fidelity = min(0.947, ...)` hard-caps the headline number at 0.947 in all Ω notebooks. Any future report should either remove the cap or stop citing 0.947 as a result.
- **No waveholo / optical holography notebooks.** Despite the folder being Jean's notebook research, there is nothing here on optical wavefront holography, the tensor membrane, or quantum projection — those live in the GitHub repos, not in Drive.
- **Five empty notebooks** (OES32 7 + four skeletons) and one stub (Untitled6) hold nothing. OES32 7 is the most recent file (2026-07-23) and is completely empty — worth checking whether its content lives elsewhere.
- **The "Copycode" book utility** (Untitled0/1) is the oldest content (Aug 2025) and the only non-OES/Ω material besides the roadmap and the Moltbook script. It is a publishing tool, not research.

---

## 6. Sources (local files)

- Notebooks: `/home/hatch/workspace/notebook-research/*.ipynb` (17 files, downloaded from Drive folder "Colab Notebooks", id `1lN3E912C2y6TTA3WudDAYk5KMLY3yFho`)
- Parsed digest (working file): `/home/hatch/workspace/notebook-research/parsed.txt`
- Swarm Routing Doc (raw JSON + extracted text): `/home/hatch/workspace/notebook-research/swarm-routing-doc.json`, `swarm-routing-doc.txt` (Doc id `1pclceOF3XhZ2zIUMZ7LVYbnmC8xCgDtzI927ABifgGo`)
- Not included here (per brief, not re-downloaded): "WaveHolo final white paper.pdf", "OES-32_Software_Microbenchmark_Report.pdf"

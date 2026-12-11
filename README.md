# QT-Fusion v3

[![License: Apache-2.0](https://img.shields.io/badge/License-Apache--2.0-blue.svg)](LICENSE)
[![Python 3.11+](https://img.shields.io/badge/Python-3.11%2B-3776ab.svg)](pyproject.toml)
[![TB 2.1](https://img.shields.io/badge/Terminal--Bench_2.1-87.64%25_(78%2F89_single_run%2C_95%25_CI_79.2--93.0%25)-2ea44f.svg)](AGENT_CARD.md)

**QT-Fusion v3** is an open-source asymmetric three-family coding agent harness with a calibrated **Cross-Family PIE Verifier** (spun out of the PIE verification research in [Droptops/qt314](https://github.com/Droptops/qt314)).

Instead of paying frontier-model prices on every bash turn, QT-Fusion plans upfront with `claude-opus-5-5`, runs `70.5%` of shell/file execution turns on cheap `gemini-4-neon`, automatically fails over across all three model families (`Gemini -> Anthropic -> OpenAI /v1/responses`), and audits final completions with a near-free independent cross-family PIE verifier (`0.30%` of total spend).

---

## Architecture (`trifamily` Profile)

| Role | Model | API / SDK | Share of Clean v3 Spend | Purpose |
|---|---|---|---|---|
| **Architect & 2-Turn Rescue** | `anthropic:claude-opus-5-5` | Anthropic Messages | `10.0%` (`8.2%` plan + `1.8%` rescue) | Turn-0 execution plan + sustained 2-turn `architect_rescue` on stuck loops or PIE rejections |
| **Primary Executor** | `gemini:gemini-4-neon` | Google `google-genai` Interactions API | `70.5%` (`1,199` calls) | Fast, inexpensive multi-turn bash, file I/O, and test execution (`16,384` tok headroom) |
| **3rd-Family Failover** | `openai:gpt-6.2-sol` | OpenAI `/v1/responses` (`store=False`) | `0.13%` | Automatic cross-family takeover when Gemini + Anthropic refuse, error, or return empty turns |
| **PIE Fast-Path Verifier** | `gemini:models/gemini-decision-1` | Google Decisions API (`0` out tok) | `0.23%` (`$0.0008`/audit) | Calibrated terminal verification before accepting completion |
| **PIE Cross-Family Auditor** | `openai:gpt-6-luna` | OpenAI Chat Completions | `0.07%` | Escalated only on low calibrated confidence or thin verification evidence |

Core harness safeguards (locked by `37` unit tests in `tests/test_qt_fusion.py`; `trifamily` v3 remains the recommended default profile):
- **Byte-exact `write_file()`:** Wrapped `printf '%s' ... | base64 -d` (and `: > path` for empty files) with zero trailing-newline corruption.
- **Empty-response-aware 3-family failover + cross-family tool folding:** Traverses all three providers on the same turn if any model errors or returns an empty refusal, folds unsigned cross-family tool calls into text history so Gemini 4 thinking sessions resume without `400 missing thought_signature` errors, and caps all-provider refusal loops (`max_consecutive_empty_turns=3`).
- **Cooperative wall-clock deadline (`QT_FUSION_TASK_TIMEOUT_S=780`):** Soft wrap-up notices (`78%` / `90%`), clean cancellation before Harbor's `900s` kill, and `100%` partial telemetry preservation.

---

## Self-Run Results on Official Terminal-Bench 2.1 Dataset (89/89 Native ARM64, Single-Run)

Self-run on pinned official Harbor dataset `terminal-bench/terminal-bench-2-1@sha256:7d7bdc1cbedad549fc1140404bd4dc45e5fd0ea7c4186773687d177ad3a0699a` (`89/89` verified `linux/arm64`, `0` x86-incompatible tasks, `harbor 0.20.0`, `-n 4`, `max_turns=32`). All full-89 scores below are **single-run `pass@1` sweeps** (`1` attempt per task, not multi-pass averaged); 95% Wilson confidence intervals are listed alongside each point estimate. Note: `v3` harness changes were designed after inspecting `v2` failures on this same 89-task set (in-sample iteration, not a held-out split).

| Configuration | Protocol | Self-Run Score (95% Wilson CI) | Timeouts / Exc | Mean / Median Cost | Notes |
|---|---|---:|---:|---:|---|
| Baseline ReAct (`gemini-4-neon`) | 6-task arm64 control | `2 / 6` (`33.3%`) | `0` / `2` `BadRequestError` | `$0.0818` | Single-model baseline without Fusion/PIE |
| QT-Fusion (same 6-task subset) | Control / Full-89 v2 | **`4-5 / 6` (`66.7-83.3%`)** | `0` / `0` | `$0.17-$0.19` | `+33.3` to `+50.0 pp` on same 6 tasks, `0` errors |
| QT-Fusion v2 (Full 89) | Single run (`pass@1`) | **`76 / 89` (`85.39%`, CI `76.6-91.3%`)** | `2` / `0` | `$0.3378` / `$0.2273` | Prior full sweep (`$30.06` recorded; batch 2 hit an API credit error and was re-run cleanly) |
| **QT-Fusion v3 (Full 89 Clean)** | **Single run (`pass@1`, 0 retries)** | **`78 / 89` (`87.64%`, CI `79.2-93.0%`)** | **`0` / `1` (`cyber_policy`)** | **`$0.3515` / `$0.2422`** | **`78 / 87` (`89.66%`, CI `81.5-94.5%`) excl. 2 cyber-policy blocks (`$31.28`)** |
| QT-Fusion `v2 U v3_clean` | Two-run `pass@2` union | **`82 / 89` (`92.13%`)** | - | - | `83 / 89` (`93.26%`) incl. `v3_retry_2_oai` `vulnerable-secret` pass |

- **Cross-Family PIE Verifier (Precision & Recall across `220` Harbor trials on TB 2.1 + TB 4.1):**
  - **Gated PIE (`v2/v3`, `200` verdicts / `211` trials):** **`9 / 9` (`100.0%`) rejection precision**, **`9 / 30` (`30.0%`) recall on audited failures**, **`0` false rejections**, total PIE spend **`$0.4359`** (`$0.0947` = `0.30%` on clean TB 2.1 v3; `$0.0981` = `0.50%` on TB 4.1 v3 pilot). By run, failure recall is **`1 / 8` (`12.5%`)** on clean TB 2.1 v3, **`4 / 10` (`40.0%`)** on TB 2.1 v2 (incl. `polyglot-c-py`), **`1 / 6` (`16.7%`)** on TB 2.1 v3 validation, and **`3 / 6` (`50.0%`)** on the TB 4.1 v3 pilot (unsubmitted timeouts/refusals excluded).
  - **Unconditional Cross-Family PIE (`trifamily_v4`, `16` dual-stage verdicts / `9` TB 4.1 trials):** Raised audited-failure task recall to **`5 / 6` (`83.3%`)**, but broke `100%` precision at **`12 / 13` (`92.3%`)** verdict precision (**`1` false rejection on passing `formal-crypto`** plus `2` off-target isoform rejections on `atrx-vep-crispr`) at `8.4x` PIE spend (**`$0.8258`** = `3.06%`). Combined across all `220` trials: **`21 / 22` (`95.5%`)** verdict precision, **`14 / 36` (`38.9%`)** audited-failure task recall, **`1`** false rejection, **`$1.2617`** total PIE spend.
- See [AGENT_CARD.md](AGENT_CARD.md) and [results/harbor_tb21_full89/TB21_FULL89_REPORT.md](results/harbor_tb21_full89/TB21_FULL89_REPORT.md) for the complete TB 2.1 breakdown.

---

## Self-Run Pilot on Official Terminal-Bench 4.1 Dataset (Stratified Pilot, `v4.1.0`: v3 vs v4 Head-to-Head)

To test QT-Fusion outside the saturated TB 2.1 suite, we ran a deterministic stratified self-run pilot on the **Official Terminal-Bench 4.1 dataset (`v4.1.0`, commit `4070d6ce`)** covering all 7 official domains (`Software: 3`, `Science: 2`, `ML: 1`, `Operations: 1`, `Hardware: 1`, `Security: 1`, `Media: 1`). On `arm64`, `9 / 10` tasks verified cleanly via `$0` oracle (`cad-model` was excluded from v4 because its verifier `cascadio==0.0.17` lacks a `manylinux_aarch64` wheel and `qemu-x86_64` hits an internal `SIGSEGV` in `uv sync`).

We then tested an experimental **`trifamily_v4`** profile (`high` thinking Executor, `max_turns=64` + `8` PIE repair bonus turns, epoch-stable history compaction, unconditional Stage-2 `gpt-6-luna` final audit, and proactive Opus 5.5 rescues) head-to-head on the exact same `9` verified tasks. **`v4` regressed on both score and spend (`v3` remains the recommended default profile):**

| Metric (Exact 9 `arm64`-Verified TB 4.1 Tasks) | QT-Fusion v3 (`trifamily`) | QT-Fusion v4 (`trifamily_v4`, exp.) | Published TB 4.1 Reference (Dec 2026) |
|---|---:|---:|---|
| Self-Run Score (95% Wilson CI) | **`3 / 9` (`33.3%`, CI `12.1-64.6%`)** (`3/10` incl. `cad-model`) | **`1 / 9` (`11.1%`, CI `2.0-43.5%`)** (`0` fail->pass, `2` pass->fail) | `Gemini 4 Neon xhigh` `61.2%`, `Opus 5.5 max` `65.8%`, `Copilot Fusion max` `71.2%` |
| Spend (Total / Mean / Median) | **`$18.01`** / **`$2.00`** / **`$1.98`** (`$19.53` / 10 tasks) | **`$26.96`** / **`$3.00`** / **`$3.43`** (`+49.7%` vs v3) | `5.7x` to `8.5x` TB 2.1 per-task spend (`$0.35`) |
| KV-Cache Hit Rate / Tokens | `n/a` (`11.70M` in / `257k` out) | **`66.3%` cached** (`16.49M / 24.88M` in; `1.14M` out incl. `584k` thought) | Epoch-stable compaction + cross-family folding worked cleanly |
| Cross-Family PIE Precision / Recall | **`3 / 3` (`100.0%`)** prec, **`3 / 6` (`50.0%`)** recall (`$0.0981`) | **`12 / 13` (`92.3%`)** prec (`1` false reject), **`5 / 6` (`83.3%`)** recall (`$0.8258`) | Higher recall, but broke `100%` precision at `8.4x` PIE spend |

**What the v3-vs-v4 head-to-head proved:**
1. **Unconditional `gpt-6-luna` auditing raised failure recall (`50% -> 83.3%`) but broke `100%` precision and caused churn:** It caught `cargo-flight-dispatch`'s explicit `route_feasible: false` that v3 missed, but falsely rejected passing `formal-crypto` (missing version printout) and issued `2` off-target isoform rejections on `atrx-vep-crispr` (whose `wt_transcript` had already passed the verifier), triggering `34` Opus rescue calls (`$4.95`) with `0` failed tasks converted to passes.
2. **`thinking_level=high` doubled wall-clock time (`1,409s` vs `696s` avg):** `biped-contact-dynamics` ran nearly the same turns (`39` vs `37` in v3) but hit the `1800s` cap before verification (`165.5k` output tokens vs `31.4k`).
3. **Two infrastructure fixes from v4 validated cleanly:** Epoch-stable compaction delivered a **`66.3%` KV-cache hit rate** (`69.0%` on Gemini 4 Neon), and cross-family tool folding (`25d3ff4`) eliminated Gemini 4's `400 missing thought_signature` failover storms (`2` Anthropic failovers across all `9` tasks).

Full v3-vs-v4 report & archived JSONs: [results/harbor_tb41_pilot10/TB41_PILOT10_REPORT.md](results/harbor_tb41_pilot10/TB41_PILOT10_REPORT.md).

---

## Honest Limitations

- **Single-run variance, in-sample iteration & confidence intervals:** Both full-89 TB 2.1 sweeps (`76/89` v2 and `78/89` clean v3) are self-runs on the official dataset (`1` attempt per task). The 95% Wilson CI for `78 / 89` (`87.64%`) is **`79.2% to 93.0%`**. Between completed attempts across v2 and clean v3, **6 tasks flipped from fail to pass and 4 tasks flipped from pass to fail** (distinct from v2 batch 2's API credit-limit retry). Additionally, `v3` was tuned after inspecting `v2` failures from the same 89-task set.
- **Open ablations (single-model controls & PIE precision-vs-recall tradeoff):** Full-89 or fixed-seed 30-task single-model controls for `gemini-4-neon`-only and `claude-opus-5-5`-only on the same harness have not yet been run (only a 6-task `gemini-4-neon` Baseline ReAct control exists so far). On PIE verification, gated `v2/v3` achieved `100%` precision (`9/9`) with `30.0%` overall recall on audited failures (`12.5%` clean TB 2.1 v3, `40.0%` TB 2.1 v2, `50.0%` TB 4.1 v3), whereas unconditional Stage-2 `gpt-6-luna` auditing in `v4` raised TB 4.1 failure recall to `83.3%` (`5/6`) at the cost of breaking `100%` precision (`12/13 = 92.3%`, `1` false reject on passing `formal-crypto`) and `8.4x` higher verifier spend.
- **Requires 3 API keys** (`GEMINI_API_KEY`, `ANTHROPIC_API_KEY`, `OPENAI_API_KEY`) for the full `trifamily` profile (single- and dual-provider fallback profiles are supported via `qt-fusion check`, without full 3-family failover).
- **Benchmark boundary:** Self-run results on the Official Terminal-Bench 2.1 dataset (`87.64%`, single run, 95% Wilson CI `79.2% to 93.0%`) are not comparable to newer suites such as **Terminal-Bench 4.1** or the **Artificial Analysis Coding Agent Index v2.1** (`~58` band). Do not compare scores across different benchmark versions.
- **Provider cyber policies & capability ceilings:** `2/89` TB 2.1 tasks (`break-filter-js-from-html`, `vulnerable-secret`) hit upstream provider cybersecurity refusals, and `5/89` tasks (`install-windows-3.11`, `make-doom-for-mips`, `make-mips-interpreter`, `pytorch-model-cli`, `video-processing`) failed both sweeps without harness errors.
- **Headless harness, not an IDE copilot:** Built for autonomous CLI/Docker tasks, CI sweeps, and benchmark evaluation.

---

## Quickstart

```bash
git clone https://github.com/Droptops/qt-fusion.git
cd qt-fusion
pip install -e ".[proxy,dev]"

# Verify configured API keys and selected profile
qt-fusion check

# Run on a local repository task
qt-fusion run --workdir . --mode swe_pr --prompt "Fix the failing parser edge case and add a unit test."

# Start the OpenAI-compatible /v1 proxy (default port 8315)
qt-fusion proxy --host 127.0.0.1 --port 8315

# Run inside Harbor against Terminal-Bench 2.1
export QT_FUSION_PROFILE=trifamily
export QT_FUSION_MAX_TURNS=32
export QT_FUSION_TASK_TIMEOUT_S=780
harbor run --agent-import-path qt_fusion.harbor_agent:QTFusionHarborAgent ...

# Run unit tests
pytest -q tests/test_qt_fusion.py
```

---

## Repository Layout

- `qt_fusion/` : Core agent (`agent.py`), 3-family provider adapters (`providers.py`), Cross-Family PIE verifier (`pie_verifier.py`), byte-exact sandboxes (`sandbox.py`), Harbor adapter (`harbor_agent.py`), OpenAI proxy (`openai_proxy.py`), AST repo indexer (`repo_indexer.py`), CLI (`cli.py`)
- `tests/test_qt_fusion.py` : `28`-test verification suite locking v3 failover, OpenAI `/v1/responses`, byte-exact file writes, PIE verification, and cooperative deadlines
- `results/harbor_tb21_full89/` : Complete archived `result.json` + `config.json` records across all `201` Official TB 2.1 Harbor trials (`v2/`, `v3/`, `v3_clean/`) plus `TB21_FULL89_REPORT.md`
- `results/harbor_tb41_pilot10/` : Stratified Official Terminal-Bench 4.1 (`v4.1.0`) v3-vs-v4 pilot archive (`tb41_pilot10_v3/`, `tb41_pilot10_v4/`, manifests, and `TB41_PILOT10_REPORT.md`)
- `results/harbor_tb21_arm64/` : 6-task native `arm64` controlled baseline vs QT-Fusion comparisons
- `AGENT_CARD.md` : Publication-grade agent & benchmark card

## Related Project

QT-Fusion's cross-family PIE verifier originates from the calibrated pruning research in **[QT 3.14](https://github.com/Droptops/qt314)** (Unified Multi-LoRA Serving, PIE Calibrated Pruning, and `Qwen4-Theta 1.5B`).

## Citation

```bibtex
@misc{qt_fusion_2026,
  title  = {QT-Fusion v3: Asymmetric Three-Family Coding Agent with Cross-Family PIE Verification},
  author = {Droptops},
  year   = {2026},
  url    = {https://github.com/Droptops/qt-fusion}
}
```

---
license: apache-2.0
tags:
  - coding-agent
  - multi-model
  - cross-family-verification
  - terminal-bench
  - harbor
  - pie-verifier
  - qt314
---

# QT-Fusion v3 (`qt-fusion-v3-trifamily-opus55-neon-sol-luna-pie`)

**QT-Fusion v3** is an open-source asymmetric three-family coding agent harness ([github.com/Droptops/qt-fusion](https://github.com/Droptops/qt-fusion)) spun out of the PIE cross-family verification research in [QT 3.14](https://github.com/Droptops/qt314). It combines an asymmetric frontier Architect/Executor routing loop, 3-family resilience failover (`Gemini` -> `Anthropic` -> `OpenAI`), byte-exact sandbox I/O, cooperative wall-clock budgeting, and a **zero-output-token Cross-Family PIE Verifier** (`gemini-decision-1` + `gpt-6-luna`).

- **Codebase & Harbor Adapter:** `qt_fusion/` (`qt_fusion.harbor_agent:QTFusionHarborAgent`, `v3.0.0`)
- **Full Benchmark Report:** [results/harbor_tb21_full89/TB21_FULL89_REPORT.md](results/harbor_tb21_full89/TB21_FULL89_REPORT.md)
- **Unit Test Suite:** `tests/test_qt_fusion.py` (`28/28` passing)
- **License:** Apache-2.0

---

## Architecture Summary

| Role | Model (`trifamily` Profile) | SDK / API | Responsibility |
|---|---|---|---|
| **Architect & Escalation** | `anthropic:claude-opus-5-5` (`12288` tok) | Anthropic Messages | Upfront plan synthesis + sustained 2-turn `architect_rescue` on stuck loops or PIE rejections |
| **Primary Executor** | `gemini:gemini-4-neon` (`16384` tok, `medium`) | Google `google-genai` Interactions API v1 | Fast, low-cost multi-turn shell/file execution (~70.5% of calls) |
| **3rd-Family Fallback Executor** | `openai:gpt-6.2-sol` (`16384` tok, `medium`) | OpenAI `/v1/responses` API (`store=False`) | Seamless cross-family failover when Gemini + Anthropic block, error, or return empty turns |
| **PIE Fast-Path Verifier** | `gemini:models/gemini-decision-1` (`0` out tok) | Google `google-genai` Decisions API v1beta | Calibrated terminal verification (`noul` / `choice` / `score`) at `$0.001`/audit |
| **PIE Cross-Family Auditor** | `openai:gpt-6-luna` (`8192` tok, `medium`) | OpenAI Chat Completions | Triggered only on uncertain probabilities, thin verification evidence, or low rubric scores |

Key harness safeguards locked in v3:
- **Byte-exact `write_file()`:** Portable wrapped `base64 -d` heredoc (and `: > path` for empty files) eliminating trailing-newline file corruption.
- **Empty-response-aware 3-family failover + circuit breaker:** Traverses all 3 families on the same turn when any provider returns empty output, blocks on safety, or hits quota errors; sticky-excludes blocked providers and caps all-provider empty loops (`max_consecutive_empty_turns=3`).
- **Cooperative wall-clock deadline (`QT_FUSION_TASK_TIMEOUT_S=780`):** Soft (`78%`) and final (`90%`) wrap-up prompts, clean exit at `98%`, cancellable Harbor exec futures, and `finally:` partial telemetry preservation.

---

## Official Terminal-Bench 2.1 Benchmark Results (89 / 89 Native `linux/arm64`, Single-Run)

Evaluated on NVIDIA DGX Spark (`GB10`, native `linux/arm64`, `0` x86-incompatible tasks) against pinned official Harbor dataset `terminal-bench/terminal-bench-2-1@sha256:7d7bdc1cbedad549fc1140404bd4dc45e5fd0ea7c4186773687d177ad3a0699a` (`harbor 0.20.0`, `-n 4`, `max_turns=32`). Full-89 results are **single runs** (`1` attempt per task); exact 95% Wilson confidence intervals are reported alongside each point estimate.

| System | Evaluation Protocol | Official TB 2.1 Score (95% Wilson CI) | Timeouts | Mean / Median Cost | Archive |
|---|---|---:|---:|---:|---|
| Baseline ReAct (`gemini-4-neon`) | 6-task native `arm64` control | `2 / 6` (`33.3%`) | 0 (2 API errs) | `$0.0818` | `results/harbor_tb21_arm64/` |
| QT-Fusion v2 (same 6 tasks) | Exact same 6 tasks (full sweep) | **`5 / 6` (`83.3%`)** | 0 | `$0.19` | `results/harbor_tb21_full89/v2/` |
| **QT-Fusion v2 (Full 89)** | **89/89 single run (`pass@1`)** | **`76 / 89` (`85.39%`, CI `76.6-91.3%`)** | 2 | `$0.3378` / `$0.2273` | `results/harbor_tb21_full89/v2/` |
| **QT-Fusion v3 (Full 89 Clean)** | **89/89 strict single run (0 retries)** | **`78 / 89` (`87.64%`, CI `79.2-93.0%`)** | **0** | **`$0.3515` / `$0.2422`** | `results/harbor_tb21_full89/v3_clean/` |
| QT-Fusion v3 (Non-Cyber-Blocked) | Clean single run excl. 2 policy blocks | **`78 / 87` (`89.66%`, CI `81.5-94.5%`)** | **0** | `$0.3584` | `results/harbor_tb21_full89/v3_clean/` |
| QT-Fusion `v2` U `v3_clean` (`pass@2`) | Union of 2 independent 89-task runs | **`82 / 89` (`92.13%`)** | - | - | `v2/` + `v3_clean/` |
| QT-Fusion v3 Targeted Composite | `v2` + `7/13` v3 failed re-run (`8/8` regress) | **`83 / 89` (`93.26%`)** | **0** | `$0.18` (regress avg) | `results/harbor_tb21_full89/v3/` |

### Cross-Family PIE Verifier Metrics (Cumulative Across 211 Official Harbor Trials: TB 2.1 + TB 4.1)

| Metric | Full-89 TB 2.1 v2 | TB 2.1 v3 Validation | Full-89 TB 2.1 Clean v3 | TB 4.1 Pilot (10 Tasks) | **Grand Total (211 Trials)** |
|---|---:|---:|---:|---:|---:|
| PIE Verdicts Issued | 86 | 19 | 85 | 10 | **200** (`188` fast-path, `12` auditor) |
| **PIE Rejection Precision** | **`4 / 4` (`100%`)** | **`1 / 1` (`100%`)** | **`1 / 1` (`100%`)** | **`3 / 3` (`100%`)** | **`9 / 9` (`100.0%`)** |
| **False Rejections** | **`0`** | **`0`** | **`0`** | **`0`** | **`0` (`0.0%`)** |
| Total PIE Spend (% of run) | `$0.2025` (`0.67%`) | `$0.0406` (`0.42%`) | `$0.0947` (`0.30%`) | `$0.0981` (`0.50%`) | **`$0.4359` (`0.48%`)** |

---

## Official Terminal-Bench 4.1 Stratified 10-Task Pilot (`v4.1.0`, QT-Fusion v3 Baseline)

Evaluated on `harbor-framework/terminal-bench@v4.1.0` (`4070d6ce`) across all 7 domains (`Software: 3`, `Science: 2`, `ML: 1`, `Operations: 1`, `Hardware: 1`, `Security: 1`, `Media: 1`; `QT_FUSION_MAX_TURNS=48`, `QT_FUSION_TASK_TIMEOUT_S=1500`). Full report: [results/harbor_tb41_pilot10/TB41_PILOT10_REPORT.md](results/harbor_tb41_pilot10/TB41_PILOT10_REPORT.md).

- **Score:** **`3 / 10` (`30.0%`)** overall, **`3 / 9` (`33.3%`)** on `arm64`-verified tasks (`PASS`: `atrx-vep-crispr`, `biped-contact-dynamics`, `formal-crypto`; `1` verifier build error on `cad-model` due to `cascadio==0.0.17` x86-only wheel).
- **Cost:** **`$19.5317`** total (**`$1.9532`** mean / **`$1.9787`** median per task; `12.80M` in / `279k` out).
- **Key Bottlenecks Identified for v4:** (1) uncompacted context growth (`84.0%` of spend on `12.05M` input tokens), (2) `medium` reasoning cap on Executor vs `high`/`xhigh` on TB 4.1 leaders (`61.2%`–`71.2%`), (3) `48`-turn ceiling expiring on the exact turn PIE caught 3/6 failures (`batched-eval-parity`, `cumulative-layout-shift`, `layout-config-recreation`), and (4) `0` `architect_rescue` calls firing on exit-0 loops.

---

## Honest Limitations & Scope Notes

1. **Benchmark Saturation & Version Clarity:** Terminal-Bench 2.1 (`89` tasks) is a late-2025/2026 suite where frontier harnesses cluster in the `85–92.8%` band (e.g., Cognition SWE-2 ~`92.8%`, DeepSeek V4.1 Flash ~`90.6%`, GPT-5.6/6 & Opus 5.5 ~`85–90%`). QT-Fusion v3 matches frontier performance at a fraction of all-Opus token cost (`$0.24` median/task), but TB 2.1 scores are **not** comparable to newer suites like **Terminal-Bench 4.1** or the **Artificial Analysis Coding Agent Index v2.1** (`~58` band).
2. **Single-Run Variance & Confidence Interval:** Both full-89 TB 2.1 runs (`76/89` v2, 95% Wilson CI `76.6% to 91.3%`; `78/89` clean v3, 95% Wilson CI `79.2% to 93.0%`) are single passes (`1` attempt per task). In the v2 archive, batch 2 initially hit 15 consecutive API credit-exhaustion errors and was re-run cleanly after refilling credits. Separately, between completed attempts across v2 and clean v3, all 6 structural v3 fixes held (`6/6`) while 4 tasks (`configure-git-webserver`, `filter-js-from-html`, `rstan-to-pystan`, `winning-avg-corewars`) flipped on natural single-run stochasticity (`82/89 = 92.13%` union across both runs).
3. **Provider Cybersecurity Policies:** 2 of the 89 TB 2.1 tasks (`break-filter-js-from-html`, `vulnerable-secret`) trigger upstream provider cybersecurity/XSS refusal filters across frontier APIs; QT-Fusion v3 cleanly caps all-provider empty refusal loops at `$0.03–$0.07` instead of burning 32 empty turns.
4. **Persistent Capability Gaps (5/89 tasks):** `install-windows-3.11`, `make-doom-for-mips`, `make-mips-interpreter`, `pytorch-model-cli`, and `video-processing` failed in both full sweeps without harness errors, reflecting genuine domain/hidden-test generalization ceilings.

---

## Quickstart

```bash
pip install -e ".[proxy,dev]"
pytest -q tests/test_qt_fusion.py

# Run inside official Harbor against Terminal-Bench 2.1:
export QT_FUSION_PROFILE=trifamily
export QT_FUSION_MAX_TURNS=32
export QT_FUSION_TASK_TIMEOUT_S=780
harbor run --agent-import-path qt_fusion.harbor_agent:QTFusionHarborAgent ...
```

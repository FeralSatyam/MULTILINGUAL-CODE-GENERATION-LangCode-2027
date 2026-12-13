# End-to-End Solution Guide: Multilingual Code Generation

## 1. Executive Summary & Problem Diagnosis

The baseline notebook establishes a working pipeline around `TigerCoder-1B` fine-tuned on 80 trial tasks (`trial.jsonl`) with single-pass greedy decoding (`do_sample=False`, `MAX_NEW_TOKENS=512`). While sufficient for verifying the submission format, this baseline leaves substantial **Pass@1** accuracy untapped due to four structural bottlenecks:

1. **Unused Visible Test Cases:** Every task in `dev.jsonl` (500 tasks) and `test.jsonl` (1,000 tasks) ships with **2 visible test cases** (`in` $\rightarrow$ `out`), and all 6 language runtimes (`python3`, `node`, `gcc`, `php`, `ruby`, `lua`) plus `scorer/lc_harness.py` are pre-installed in the runtime environment. Generating a single blind completion ignores free execution feedback.
2. **Low-Resource Natural Language Degradation:** Across 50 natural languages (including Class 0–2 low-resource languages such as Nepal Bhasa, Bhojpuri, Maithili, etc.), code LLMs lose logical comprehension when parsing complex algorithmic constraints directly from low-resource docstrings, even when they can easily implement the underlying algorithm in English.
3. **Asymmetric Programming Language Proficiency:** Open code models perform substantially better in Python and JavaScript than in C, Lua, Ruby, or PHP—often failing due to language-specific idioms (e.g., Lua 1-based indexing, C pointer/buffer ownership) rather than algorithmic errors.
4. **Under-Capacity Backbone & Small Fine-Tuning Set:** Fine-tuning a 1B parameter model on 80 examples cannot cover the combinatorial space of $50 \text{ natural languages} \times 6 \text{ programming languages}$.

The solution below addresses all four bottlenecks through a modular **Inference-Time Execution Pipeline**, a **Synthetic Data & QLoRA Fine-Tuning Strategy**, and **Deterministic Harness Guardrails**.

---

## 2. System Architecture Overview

```text
┌─────────────────────────────────────────────────────────────────────────┐
│                       INPUT TASK (prompt + 2 tests)                     │
└────────────────────────────────────┬────────────────────────────────────┘
                                     │
                                     ▼
┌─────────────────────────────────────────────────────────────────────────┐
│ STAGE 1: Multilingual Prompt Normalization                              │
│ • Separate docstring/comments from function signature & examples        │
│ • Translate docstring -> English (preserving variable names & types)    │
│ • Construct dual-context prompt (English logic + Original signature)    │
└────────────────────────────────────┬────────────────────────────────────┘
                                     │
                                     ▼
┌─────────────────────────────────────────────────────────────────────────┐
│ STAGE 2: Candidate Generation & Cross-PL Routing                        │
│ • Python / JS: Sample N = 8–16 candidates directly (T = 0.7)            │
│ • C / Lua / PHP / Ruby:                                                 │
│     1. Solve & verify in Python against the 2 visible tests             │
│     2. Transpile verified Python -> Target PL (N = 8 candidates)        │
└────────────────────────────────────┬────────────────────────────────────┘
                                     │
                                     ▼
┌─────────────────────────────────────────────────────────────────────────┐
│ STAGE 3: Sandbox Execution & Iterative Self-Repair                      │
│ • Run candidates in lc_harness.py against visible tests (1s timeout)    │
│ • If 0 pass: Feed compiler stderr / mismatch back to LLM (up to 2 turns)│
└────────────────────────────────────┬────────────────────────────────────┘
                                     │
                                     ▼
┌─────────────────────────────────────────────────────────────────────────┐
│ STAGE 4: Candidate Ranking & Final Selection                            │
│ • Generate 5–8 synthetic edge-case inputs via LLM                       │
│ • Select candidate matching majority output (MBR / Self-Consistency)    │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 3. Inference-Time Search & Execution Pipeline

Because evaluation is **Pass@1** (a single submitted program per task), spending extra compute at inference time to filter and repair candidates yields the highest return on effort.

### 3.1 Execution-Guided Best-of-$N$ Sampling
* **Backbone Selection:** Upgrade from `TigerCoder-1B` to **`Qwen2.5-Coder-7B-Instruct`** (fits in 16 GB VRAM on a T4 GPU in 4-bit) or **`Qwen2.5-Coder-14B / 32B-Instruct`** (on A100 / L4 / vLLM).
* **Sampling Configuration:** Replace greedy decoding with nucleus sampling (`temperature=0.7`, `top_p=0.95`, `max_new_tokens=1536`) to generate $N = 8$ to $16$ diverse completions per task.
* **Sandbox Filtering:** Execute every candidate against the task's 2 visible test cases using the exact evaluation harness (`lc_harness.py`). Immediately discard any candidate that produces:
  * `compile error`
  * `runtime error`
  * `timeout` ($> 1.0\text{s}$)
  * `wrong answer` on either visible test

### 3.2 Error-Driven Self-Repair Loop
When all $N$ initial candidates fail the visible tests, select the candidate that progressed furthest (e.g., compiled cleanly and passed 1 of 2 tests, or failed with a clear runtime/type error) and run **1 to 2 repair turns**:

```text
System: You are an expert {lang} programmer. Fix the bug in the candidate solution below.
Original Problem:
{english_translation}

Target Signature:
{original_prompt}

Failed Code:
{failed_candidate}

Execution Feedback:
Status: {status} (e.g., wrong answer / compile error)
Details: {stderr_or_expected_vs_actual}

Provide only the corrected {lang} implementation.
```

### 3.3 Candidate Selection via Synthetic Edge-Case Consensus
When multiple candidates pass both visible tests, they may still diverge on hidden edge cases (empty lists, negative numbers, integer overflow, Unicode strings). To break ties reliably:
1. Prompt the model to generate **5 to 8 diverse edge-case inputs** matching the JSON input schema of the 2 visible tests.
2. Run all passing candidates on those synthetic inputs.
3. Group candidates by their output tuple across the synthetic inputs and pick the shortest, cleanest solution from the **largest consensus cluster** (Minimum Bayes Risk decoding).

---

## 4. Multilingual & Cross-Programming-Language Strategies

### 4.1 Two-Stage Translate-to-English $\rightarrow$ Solve
Low-resource natural languages suffer from tokenization fragmentation and sparse pretraining coverage. Instead of forcing the code model to reason directly in a low-resource language:
1. **Comment Extraction:** Use regex/AST rules per language (`#` for Python/Ruby, `//` or `/* */` for JS/C/PHP, `--` for Lua) to extract the natural-language problem description while leaving the function signature and inline `input -> output` examples intact.
2. **High-Accuracy Translation:** Translate the extracted description into English using **`NLLB-200-3.3B`** (specifically strong on low-resource Indic, African, and Asian languages) or **`Gemma-3-12B-it`**.
3. **Dual-Context Prompting:** Feed **both** the English translation and the original prompt to the code generator. The English text guarantees accurate algorithmic logic, while the original prompt preserves exact identifier spelling and language boilerplate.

### 4.2 Python-First Anchor Solving + Transpilation
For **C**, **Lua**, **Ruby**, and **PHP**, directly solving complex problems often fails due to syntax or memory-management mistakes.
1. **Step 1 (Python Prototype):** Convert the target signature into an equivalent Python function signature and solve the task in Python, verifying against the 2 visible JSON test cases.
2. **Step 2 (Verified Transpilation):** Once a Python function passes both tests, prompt the model to translate that exact verified Python logic into the target programming language using the original prompt signature.
3. **Step 3 (Target Verification):** Execute the transpiled code in the target language's runtime (`gcc`, `lua`, `ruby`, `php`) against the 2 visible tests.

---

## 5. Data Expansion & QLoRA Fine-Tuning

If fine-tuning a local model (permitted under competition rules using public datasets and models), expand both data scale and linguistic coverage beyond the 80 trial tasks.

### 5.1 Synthetic Multilingual Training Corpus Construction
1. **Base Code Datasets:** Aggregate English-prompted programming tasks with executable unit tests from **MultiPL-E**, **mHumanEval**, and **MBPP** across all 6 target programming languages (`python`, `javascript`, `c`, `php`, `ruby`, `lua`).
2. **Back-Translation to 50 Languages:** Translate the English docstrings into the 50 competition languages using `NLLB-200-3.3B`. Oversample low-resource languages (Resource Classes 0, 1, and 2) by $2\times\text{--}3\times$ relative to high-resource languages.
3. **Execution-Verified Filtering:** Run every `(translated_prompt, canonical_solution)` pair through `lc_harness.py` and retain **only** pairs that pass 100% of unit tests.
4. **Full Trial Set Inclusion:** Include all 100 tasks from `trial.jsonl` in the final training split once hyperparameters are validated on `dev.jsonl`.

### 5.2 QLoRA Training Configuration (T4 / L4 Friendly)
* **Base Model:** `Qwen/Qwen2.5-Coder-7B-Instruct`
* **Quantization:** 4-bit NormalFloat (`nf4`) with double quantization (`bnb_4bit_compute_dtype=bfloat16` or `float16`).
* **LoRA Adapters:** Target all linear projections (`q_proj`, `k_proj`, `v_proj`, `o_proj`, `gate_proj`, `up_proj`, `down_proj`) with rank $r = 32$, $\alpha = 64$, dropout $0.05$.
* **Loss Masking:** Compute cross-entropy loss **only on the assistant completion tokens** (masking out system and user prompt tokens with `-100`) so model capacity is dedicated exclusively to code synthesis.
* **Sequence Length:** `max_seq_length = 2048` to prevent truncation of longer C and PHP prompts.

---

## 6. Language-Specific Guardrails & Harness Fixes

A substantial fraction of baseline errors come from preventable formatting, indexing, and compilation issues. Apply these deterministic fixes in your prompt templates and post-processing pipeline:

### 6.1 Language-Specific Prompt Constraints
Inject tailored system instructions based on `task["lang"]`:

| Language | Mandatory Prompt & Harness Guardrails |
| :--- | :--- |
| **C (`c`)** | • Do **not** write a `main()` function; implement only the requested function signature.<br>• Allocate dynamic output arrays with `malloc()` and set `*out_len` accurately.<br>• Inject `#include <stdio.h>`, `#include <stdlib.h>`, `#include <string.h>`, `#include <stdbool.h>`, and `#include <math.h>` into the harness preamble so standard library calls never fail compilation. |
| **Lua (`lua`)** | • Explicitly remind the model that **Lua arrays/tables are 1-indexed** (`#arr` length, `for i = 1, #arr do`).<br>• Ensure `local` scoping is used to avoid global state pollution across test cases. |
| **PHP (`php`)** | • Ensure the output begins with `<?php` if standalone, or matches the exact function signature without echoing debug output.<br>• Enforce strict scalar/array return types matching the visible test outputs. |
| **JavaScript (`javascript`)** | • Avoid browser-only APIs (`window`, `document`, `prompt`); use standard Node.js/ES2022 built-ins.<br>• Watch integer division (`Math.floor(a / b)` vs `a / b`). |
| **Ruby (`ruby`)** | • Ensure integer division vs float division (`a.fdiv(b)`) matches test expectations and return the final value explicitly or as the last evaluated expression. |
| **Python (`python`)** | • Include `from typing import List, Dict, Tuple, Optional, Any` in the execution preamble so type annotations in signatures never raise `NameError`. |

### 6.2 Robust Post-Processing & Code Extraction
* **Markdown Fence Stripping:** Extract code inside ```` ```{lang} ... ``` ```` blocks; if multiple blocks exist, take the block containing the target function name.
* **Signature Deduplication:** Check whether the model repeated the prompt's function signature or emitted only the function body, and normalize cleanly so `lc_harness.py` does not encounter duplicate function definitions (`redefinition of '...'` in C/PHP).
* **Token Budget:** Set `MAX_NEW_TOKENS = 1536` (up from `512`) so verbose C helper functions (e.g., custom `qsort` comparators or string builders) are never cut off mid-block.

---

## 7. Recommended Implementation Roadmap

1. **Step 1 — Harness & Prompt Upgrade (Immediate Gain):** Upgrade `MAX_NEW_TOKENS` to `1536`, add the C/Python preamble headers, and inject the per-language prompt guardrails. Benchmark on `dev.jsonl`.
2. **Step 2 — Execution-Guided Best-of-8 + Self-Repair:** Switch to `Qwen2.5-Coder-7B-Instruct` (or larger), sample $N=8$ completions per task, filter against the 2 visible tests via `lc_harness.py`, and add a 1-turn error-repair loop.
3. **Step 3 — Dual-Context Translation & Python Transpilation:** Add English comment translation (`NLLB-200-3.3B`) for non-English prompts and route C/Lua/PHP/Ruby tasks through verified Python transpilation.
4. **Step 4 — Synthetic Consensus & QLoRA Fine-Tuning:** Add edge-case consensus ranking for multi-pass ties, and fine-tune the backbone on execution-verified multilingual MultiPL-E + `trial.jsonl`.
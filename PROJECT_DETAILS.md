# LangCode 2027 · Shared Task 1 · Multilingual Code Generation: Project Details and Roadmap

> Written 2026-12-11 after reading every file in the repository: both notebooks (code **and** saved outputs), both datasets, and every file inside `dataset/scorer.zip`.
> This file replaces nothing. `context.md` is an earlier summary, and one of its claims is wrong (see §9).

---

## 1. What the task is

- **Event:** LangCode 2027, the First Language and Code Workshop (NAACL 2027), Shared Task 1.
- **Input:** a function **signature** in one of 6 programming languages (PLs). The problem description sits in a comment or docstring, written in one of **50 natural languages** (NLs). It ends with one worked example.
- **Output:** one complete solution (the function) in the same PL.
- **Neither the NL nor the PL is given.** The PL must be read from the signature (a rule-based detector gets 100/100 on trial).
- **Metric:** **Pass@1**. A task counts as passed only if the solution passes **all** of its ~50 hidden tests. There is no partial credit.
- **Leaderboard columns:** overall `score`, Pass@1 per PL (`python`, `javascript`, `c`, `php`, `ruby`, `lua`), and Pass@1 per **Joshi et al. (2020) language class** (`tier_k`). Ranking uses overall Pass@1.
- **Rules:** any model, tool or public data is allowed, as long as the system paper describes it.

### Links
| What | URL |
|---|---|
| Task website | https://langcode2027.github.io/task1/ |
| Data page | https://langcode2027.github.io/task1/data/ |
| Participate | https://langcode2027.github.io/task1/participate/ |
| Website leaderboard (updated at midnight EST) | https://langcode2027.github.io/task1/leaderboard/ |
| CodaBench competition | https://www.codabench.org/competitions/18470/ |
| Forum | https://www.codabench.org/competitions/18470/#/forum |
| Baseline model | https://huggingface.co/md-nishat-008/TigerCoder-1B |

### Phases and submission limits
| Phase | Data | Visible tests | Limits |
|---|---|---|---|
| Development (**now**) | `dev.jsonl`, 500 tasks | 2 of ~50 per task | 10 a day, 300 in total |
| Test (**opens 2027-01-08**, about 4 weeks from today) | `test.jsonl`, 1,000 tasks (not released yet) | 2 of ~50 per task | **3 a day, 10 in total** |

Failed submissions do not count against the limits. Use **one CodaBench account per team**: submitting for the same team from several accounts can get the team disqualified.

---

## 2. Repository contents

```
.
├── context.md                                   earlier summary (contains one error, see §9)
├── LangCode2027_Task1_starter_prompting.ipynb   baseline 1: prompting TigerCoder-1B (Colab, run, outputs saved)
├── LangCode2027_Task1_starter_finetuning.ipynb  baseline 2: LoRA on 80 trial tasks (Colab, run, outputs saved)
└── dataset/
    ├── trial.jsonl     100 tasks, 5 visible tests, plus canonical_solution
    ├── dev.jsonl       500 tasks, 2 visible tests, no solutions
    └── scorer.zip      the official CodaBench scorer
```

Git: branch `main`, two commits (`ce51217 Initial commit`, `348f994 Add context.md`). The repo has no source package, `requirements.txt`, `.gitignore` or generated artifacts. **The notebooks are the whole implementation.**

---

## 3. Data, in detail

### 3.1 Record formats
| File | Fields |
|---|---|
| `trial.jsonl` | `task_id`, `entry`, `prompt`, `tests` (5), `canonical_solution` |
| `dev.jsonl` | `task_id`, `entry`, `prompt`, `tests` (2) |
| `scorer/reference_trial/reference.jsonl` | `task_id`, `entry`, `pl`, `signature` (`{"args": [[name, type]], "returns": type}`), `tests` (**~50**: 90 tasks have 50, 9 have 51, 1 has 9) |

A test is `{"in": [arg1, arg2, ...], "out": value}`.

Example dev task (C, Mauritian Creole):
```c
/**
 * Fer enn nouvo lis ar bann entye dan list_one, gard zot lord. Enn nonb impair ranplas par trwa fwa son valer. ...
 *
 * Egzanp: process_list([0, 1, 2]) retourn [21, 3, 27]
 */
long long *process_list(const long long *list_one, int list_one_len, int *out_len) {
```
tests: `[[2,4,6]] → [27,33,39]`, `[[1,2,3,4,5,6]] → [3,27,9,33,15,39]`

### 3.2 Statistics
| | trial | dev |
|---|---|---|
| Tasks | 100 | 500 |
| Unique `entry` names | 99 | 478 |
| Visible tests per task | 5 | 2 |
| Hidden tests per task (scored) | ~50 | ~50 |
| PL split | Py 17, JS 17, C 17, PHP 17, Lua 16, Ruby 16 | Py 84, JS 84, C 83, PHP 83, Lua 83, Ruby 83 |
| Average prompt length | ~425 chars | ~423 chars |
| Average reference solution length | ~379 chars | n/a |

**Writing systems** (estimated from the dominant non-ASCII script, as a proxy for the 50 NLs):
- trial: Latin 50, Arabic 12, Cyrillic 12, Devanagari 6, then 2 each of Telugu, Kannada, Bengali, Myanmar, Thaana, Sinhala, Armenian, Georgian, Ethiopic, and other.
- dev: Latin 300, Cyrillic 55, Arabic 30, Armenian 25, Devanagari 15, then 10 each of Georgian, Myanmar, Ethiopic, Sinhala, Telugu, Bengali, and 5 each of Thaana, Kannada, other.
- Dev looks like 50 NLs × 10 tasks. Many are low-resource (e.g. Newari, Mauritian Creole, Dhivehi).

**Types** (spec section 4) are limited to `int`, `bool`, `str`, `list[int]`, `list[bool]`, `list[str]`. On trial:
- argument types: int 55, str 52, list[int] 34, list[str] 9, bool 1
- return types: int 37, str 26, list[int] 15, bool 13, list[str] 9
- argument count: 1 arg 58, 2 args 35, 3 args 5, 4 args 2

**Overlaps:**
- 5 dev `entry` names also appear in trial.
- 15 dev entry names repeat within dev (e.g. `min_operations` ×5, `split_string` ×5). The same name does **not** mean the same problem, so check each one before reusing anything.

**Dev has no `signature` field.** To run dev solutions on the 2 visible tests with `lc_harness`, the signature must be rebuilt (§6.1).

---

## 4. The official scorer (`dataset/scorer.zip`)

It is the same program CodaBench runs (spec v15, sections 6–9). Its files: `score.py`, `lc_harness.py`, `lc_sandbox.py`, `README.md`, and `reference_trial/` (`reference.jsonl`, `phase.json = {"phase":"trial","detailed_results":true}`).

### 4.1 Commands
```bash
python3 score.py --check submission.zip dev.jsonl         # format check only; nothing is executed
mkdir -p run/res && cp submission.jsonl run/res/ && cp -r reference_trial run/ref
python3 score.py run out && cat out/scores.json            # full score on trial (all ~50 tests)
python3 lc_harness.py rows.jsonl [--solution-field X]      # check rows that carry pl/signature/example/tests
```

### 4.2 Submission rules (the whole file is rejected if any is broken)
- The zip holds **exactly one** `submission.jsonl`, encoded in UTF-8, with one JSON object per line: `{"task_id": str, "solution": str}`.
- A `task_id` must not appear twice.

**Rules for each task** (breaking one fails only that task):
- Empty or missing → `missing`.
- After cleaning, the solution must be **≤ 20 KB**.
- It must not contain any identifier matching `(?<![A-Za-z0-9_])\$?lc_` → `rejected`. **Never name anything `lc_...`**: the harness reserves that prefix.
- Cleaning removes **one** surrounding Markdown fence. For PHP it also removes a leading `<?php` and a trailing `?>`.

### 4.3 How a solution is run (`lc_harness.harness`)
- The harness puts the solution **first**, then appends calls to `entry(...)` with literal arguments. Each result is written as one JSON line to `results.jsonl`.
- **Python:** run with `python3 -I`, standard library only. Return values pass through `json.dumps`.
- **JavaScript:** Node, with `JSON.stringify` on the result.
- **PHP:** the scorer adds `<?php` itself. List results are wrapped in `array_values(...)` and encoded with `json_encode`.
- **Ruby:** `ruby --disable-gems`, using `JSON.generate`. `require 'set'` works.
- **Lua 5.4:** results go through custom encoders. A list must be a 1-indexed sequence table, and `#t` decides its length. An integer must be a Lua integer, or a float with an integral value.
- **C:**
  - Compiled with `cc -std=c17 -O0 -w ... -lm`. The harness already includes `stdio.h`, `stdlib.h`, `string.h`, `stdbool.h` and `math.h`, and supplies its own `main`, so **the solution must not define `main`**.
  - Type mapping: `int` → `long long`; `str` → `const char *` arguments and a returned `char *` (malloc it); `bool` → `bool`.
  - A list argument becomes a pointer plus an `int name_len` argument. An empty list is passed as `NULL, 0`.
  - A list return value becomes a returned pointer plus `int *out_len`, which **must be set**: the harness initialises it to −1.
- **Comparison (`same`):**
  - Types are strict: `bool` ≠ `int`, so `True` must not be returned where `1` is expected.
  - An `int` may come back as an integral float.
  - Lists are compared element by element and must have the same length.

### 4.4 Sandbox and limits
- **1 s CPU time per task**, the binding limit. The process is killed with SIGKILL and the task is **not rerun**.
- 3 s wall clock. Wall-clock timeouts are rerun once.
- 512 MB of memory (Node: 1 GB of address space, with the heap capped at 512 MB).
- One 1 MB results file, and **no other files**.
- **480 s budget for the whole submission.** Tasks not started by then count as timeouts, so 500 slow solutions can lose points simply by running out of time.
- A Linux seccomp filter blocks fork/exec, sockets, file creation, chmod/chown, signals to other processes, mount, ptrace and similar calls. Solutions must not spawn processes, use the network or write files.
- Outcome labels: `passed`, `wrong answer`, `runtime error`, `timeout`, `compile error`, `rejected`, `missing`.
- Environment variables (`LC_CPU`, `LC_TIMEOUT`, `LC_BUDGET`, `LC_WORKERS`, `LC_PYTHON`, `LC_NODE`, `LC_CC`, `LC_PHP`, `LC_RUBY`, `LC_LUA`, ...) change the limits and toolchain paths for local runs.
- The trial reference has **no `tier` field**, so `tier_k` columns appear only on dev and test (CodaBench).

### 4.5 Toolchain versions used in the saved notebook runs (Colab)
Python 3.13, Node v22, gcc 13.3, PHP 8.3, Ruby 3.2, Lua 5.4.6.

---

## 5. The two baselines and their saved results

Both notebooks are Colab-ready and ran on a **Tesla T4** in float32. On Ampere or newer GPUs they use bf16. Settings shared by both:
- seed 42
- model `md-nishat-008/TigerCoder-1B` (Gemma-3 architecture, 1.00 B parameters, 262K vocabulary)
- batch size 16, `max_new_tokens=512`, greedy decoding

### 5.1 Shared pipeline
1. **Setup:**
   - Installs `php-cli ruby lua5.4` with apt, plus Node 22.
   - Symlinks the tools into `/usr/local/bin`, because the scorer uses the fixed PATH `/usr/local/bin:/usr/bin:/bin`.
   - Requires `transformers>=4.56` and `accelerate>=0.30` (and `peft>=0.11` for fine-tuning).
2. **Data:** downloads `trial.jsonl`, `dev.jsonl` and `scorer.zip` from the task website and loads `REF_TRIAL`.
3. **`detect_pl(prompt)`:**
   - First line is `def ...:` → Python.
   - Last line is `def` → Ruby.
   - Last line is `function` with a `$` or a `): type {` → PHP; ends with `{` → JS; otherwise → Lua.
   - Anything else → C.
4. **`score(solutions, tasks)`:** writes `run/ref` and `run/res`, calls `score.py`, and parses `detailed_results.html` to get the outcome of each task.
5. **Sanity check:**
   - Reference solutions → 100% in all 6 PLs.
   - Empty submission → 0%.
6. **Prompt:**
   - A chat-template user message: *"Complete the following {PL} function. The problem is described in the comment. Reply with the complete function only, in one ```{pl}``` code block, with no main function, no tests and no printing."* followed by the prompt in a fence.
   - The assistant turn is **prefilled** with ```` ```{pl}\n{prompt} ````, so the model continues *inside* the function. Without this, TigerCoder drifts into Python.
7. **`to_solution`:**
   - Cuts at the first closing fence.
   - Python: drops unindented junk and anything after `if __name__`.
   - C: cuts at `int main(`.
   - PHP: strips `?>`.
   - Prepends a `PREAMBLE` of common imports: Python (`math`, `re`, `heapq`, `bisect`, `string`, `collections`, `functools`, `itertools`), C (`limits.h`, `ctype.h`, `stdint.h`), Ruby (`require 'set'`).
8. **Submission:** writes `submission.jsonl` (`ensure_ascii=False`), zips it, runs `score.py --check`, and downloads the zip.

### 5.2 Prompting notebook, saved results
| | Pass@1 |
|---|---|
| **Trial, all 100 tasks (full ~50 tests)** | **9.0%** |
| Python | 17.6 |
| JavaScript | 17.6 |
| C | 5.9 |
| PHP | 5.9 |
| Ruby | 6.2 |
| Lua | **0.0** |

- **Timing:** trial generation took 204 s; dev generation took 16.8 min. The `--check` passed (500 solutions, `submission.zip` 149 KB).
- **Failure modes seen:**
  - **Degenerate repetition:** T1-trial-0001 (Lua) produced `local team_length_count_count_count...` until the token limit, ending in a runtime error.
  - **Wrong logic:** T1-trial-0002 (Ruby, Telugu) computed a factorial instead of a product of digits, ending in a timeout or wrong answer.
  - Successes are simple JS and Python loops, e.g. T1-trial-0016 `find_position` in Tagalog.

### 5.3 Fine-tuning notebook, saved results
- **Split:** the 100 trial tasks are shuffled with `random.Random(42)`. 20 are held out, as `C 4 / Lua 4 / Py 3 / PHP 2 / Ruby 4 / JS 3`; the other 80 are used for training.
- **Training examples:**
  - Each one is the instruction, then the prefilled start (fence + prompt), then the **body of the canonical solution** + ```` ``` ```` + EOS as the target. The prompt tokens are masked with −100.
  - 79 of the 80 tasks are usable. Tasks whose reference has helper code above the function are skipped.
- **LoRA settings:**
  - r=16, α=32, dropout 0.05, on `q,k,v,o,gate,up,down`. That is 13.0 M trainable parameters (1.29%).
  - 3 epochs, AdamW at lr 2e-4 with weight decay 0, batch size 1 with gradient accumulation 4, `MAX_LEN` 1024.
  - 10% linear warmup then linear decay, gradient clipping at 1.0, gradient checkpointing.
- **Training time:** 5.1 min on a T4.

| Held-out 20 | before | after |
|---|---|---|
| **Overall** | **20.0%** | **25.0%** (+1 task) |
| Python | 0.0 | 0.0 |
| JavaScript | 66.7 | 33.3 |
| C | 0.0 | 25.0 |
| PHP | 50.0 | 50.0 |
| Ruby | 25.0 | 25.0 |
| Lua | 0.0 | 25.0 |

- **Outcome transitions (before → after):**
  - Wrong answer → wrong answer: 7. Passed → passed: 3.
  - Runtime error → wrong answer: 3. Compile error → wrong answer: 1. Timeout → wrong answer: 1.
  - Gained a pass: 2 tasks (runtime error → passed, wrong answer → passed).
  - Lost a pass: 1 task (passed → runtime error).
  - Still failing as a runtime error: 2 tasks (runtime error → runtime error, wrong answer → runtime error).
- **Dev:** generation took 17.2 min and the check passed (zip 152 KB).
- **The notebook's own note:** *"On dev it scores a little below the prompting notebook."* One task is worth 5 points on a 20-task split, so this is noise-level evidence.

### 5.4 What this tells us
- The baseline is very weak: **~9% Pass@1**. Most of the remaining ground is model capability, not plumbing.
- Lua and C are the weakest. Both have unusual conventions: 1-indexed tables, `malloc` plus `*out_len`.
- Fine-tuning on ~80 examples barely moves the score. Better data and better models matter far more.

---

## 6. Local environment status (checked on this machine)

| Tool | Status |
|---|---|
| python3 | ✅ `/home/kyrom/anaconda3/bin/python3` |
| node | ✅ `/usr/bin/node` (the scorer expects v22; check the version) |
| gcc | ✅ |
| php | ❌ missing |
| ruby | ❌ missing |
| lua | ❌ missing (the scorer calls `lua`, so symlink `lua5.4` to it) |
| GPU / CUDA | ❌ no NVIDIA GPU (`torch 2.12.0+cu130`, `cuda.is_available() == False`) |

As a result:
- PHP, Ruby and Lua tasks cannot be scored locally yet: `sudo apt install php-cli ruby lua5.4 && sudo ln -sf "$(command -v lua5.4)" /usr/local/bin/lua`.
- Model inference has to run on Colab, Kaggle or a rented GPU, or go through an API.

### 6.1 Missing piece: dev signatures
`lc_harness.run(row, cases, solution)` needs `row = {"pl", "entry", "signature"}`. Dev rows have no `signature`, so it has to be rebuilt:
- **Python:** parse the annotations in `def f(a: list[int], ...) -> T:`.
- **C:** map `long long` → int, `bool`, `const char *` → str, `const long long *x, int x_len` → list[int], and so on. A list return is shown by `int *out_len`.
- **PHP:** `int`, `bool`, `string` and `array` give the scalar types. For an `array`, the element type comes from the test values.
- **JS, Ruby, Lua:** no types are written, so infer them from test inputs and outputs:
  - Python `bool` is checked before `int`.
  - An empty list needs the example line, or else a fallback.
- **Extra visible test:** the prompt's "Example:" line (translated, e.g. `Egzanp:` or `दसु:`) holds one more input/output pair. Parse it to get 3 visible checks per dev task.

---

## 7. Next steps, in detail (in priority order)

Each step lists what to do, why, and how to know it worked. **Always measure on trial with the full ~50 tests** (local `score.py`). Trial is only 100 tasks (1 task = 1 point), so treat differences under ~3 points as noise. Where possible, keep a fixed **held-out split by NL and PL**, separate from anything used for few-shot examples or fine-tuning.

### Step 0: Housekeeping (½ day)
1. Add `.gitignore` entries: `run/`, `out/`, `submission*.jsonl`, `submission*.zip`, `scorer/`, `__pycache__/`, `*.safetensors`, `adapters/`, `.ipynb_checkpoints/`.
2. Unzip the scorer into `scorer/`, kept out of git, or commit it unzipped. It is small.
3. Install `php-cli ruby lua5.4` and the `lua` symlink locally. Confirm that `score.py` gives 100% on the trial reference solutions, as the notebook does.
4. Add `requirements.txt` (`torch`, `transformers>=4.56`, `accelerate`, `peft`, `pandas`, `tqdm`, plus `vllm` if used).
5. Fix the error in `context.md` (§9).

### Step 1: Turn the notebooks into a reusable pipeline (1–2 days)
A notebook-only workflow makes it hard to run experiments. Proposed layout:
```
langcode/
  data.py        load trial/dev/test, detect_pl, parse the example line, infer signatures (§6.1)
  prompts.py     instruction templates, few-shot builders, per-PL convention notes
  generate.py    backends: HF transformers, vLLM, API (OpenAI-compatible / Anthropic); n samples, temperature
  postprocess.py to_solution per PL, preamble, strip main/demo code, repetition guard
  execute.py     wrap scorer/lc_harness.run for visible-test checks (parallel, with timeouts)
  select.py      choose 1 of N candidates (visible tests → behavioural consensus → fallback)
  evaluate.py    run the official score.py on trial; per-PL / per-NL / per-outcome report + failure dump
  submit.py      write submission.jsonl, zip it, run score.py --check, report sizes and lc_ violations
scripts/run_experiment.py --config configs/xxx.yaml   → writes runs/<name>/{solutions.jsonl, scores.json, report.md}
```
- Cache every model generation to disk, keyed by model, prompt and settings. Selection and post-processing experiments then need no GPU.
- Log every experiment as a table row: config → trial Pass@1, per PL, per outcome.

### Step 2: Cheap fixes on the baseline (1–2 days, TigerCoder or any model)
- **Repetition guard:** detect the same n-gram repeated (the `_count_count_count` case), cut the output there, and resample.
- **Truncation:** if there is no closing fence, increase `max_new_tokens` or add a stopping criterion on ```` ``` ````. Close dangling blocks (`end`, `}`) per language.
- **Per-PL convention notes in the instruction:**
  - **Lua:** tables are 1-indexed; return a sequence table; use `//` for integer division (Lua 5.4) and `math.floor`.
  - **C:** return a `malloc`'d buffer; set `*out_len`; strings must be `malloc`'d and NUL-terminated; no `main`; no `printf`.
  - **PHP:** return a plain list (`array_values` is applied); `intdiv`; strict bool.
  - **Python:** return `bool`, not `0`/`1`; standard library only.
  - **JavaScript:** watch integer overflow beyond 2^53. For very large values, use `BigInt` and convert back. Check how JSON encodes the result.
  - **Ruby:** use the integer `/` correctly; standard library only.
- **Few-shot examples:** 1–2 solved trial tasks in the **same PL** (and ideally a related NL), taken only from the training part of the split.
- **Translate first:** have a model translate the description into English (keeping identifiers, quoted strings and examples verbatim), then generate code. Run it as an ablation for each Joshi class.

### Step 3: Use a stronger model (the biggest single lever)
Any model is allowed. A 1B model at 9% leaves most of the score on the table.
- **Open-weights code and instruct models**, served through vLLM on a single A100/L4/H100, or quantised on a T4: Qwen2.5-Coder-7B/14B/32B-Instruct, DeepSeek-Coder-V2-Lite, Qwen3 or Gemma 3 instruct variants, and so on. Strong multilingual models matter because many NLs are low-resource.
- **API models** (e.g. Claude, GPT-class, Gemini), if the team's rules and budget allow them. Cost: ~1,000 test tasks × N samples. Prompts are short (~420 characters), so this is cheap even with N=10.
- Benchmark 3–5 candidates on trial with the **same** prompt and post-processing. Record Pass@1 by PL and by script/NL group. Pick a primary model and one fallback.
- **Watch for:** models that write `main`, print output, or use non-stdlib imports. Post-processing must handle all three.

### Step 4: Test-time selection with the visible tests (high value, low risk)
- For each task, sample **N candidates** (e.g. N=10–20, temperature 0.6–0.8), plus the greedy one.
- Run each candidate on the **2 visible tests + the prompt's example** (§6.1) with `lc_harness.run`, locally and in parallel.
- **Keep the candidates that pass all visible checks.** Among those, choose by **behavioural consensus**:
  1. Generate ~20 extra inputs per task. Use the model, or mutate the visible inputs, staying within the types.
  2. Run every surviving candidate on them.
  3. Group the candidates by identical outputs, and pick the largest group (AlphaCode/CodeT style).
- **Prefer fast solutions:** drop any candidate that comes close to the 1 s CPU limit on the generated inputs. Hidden tests can be larger than the visible ones.
- **Fallback when no candidate passes:** the greedy output, after a repair attempt (Step 5).
- **Expected effect:** usually a large gain over greedy decoding, often more than doubling Pass@1 for weak models.

### Step 5: Repair loop
For candidates that fail a visible check, send back the compiler or runtime error, or the `input → expected vs got` difference, and ask for a fixed version. Allow 1–3 rounds. This matters most for C (compile errors) and Lua (indexing, nil errors).

### Step 6: Better fine-tuning (only if the chosen primary model is open-weights)
- **More data:**
  - mHumanEval (many NLs), MultiPL-E (many PLs), Bangla-Code-Instruct, MBPP/HumanEval ports.
  - **Synthetic data:** ask a strong model to write problems in this exact format, covering the 6 PLs × 50 NLs and the 6 types. **Verify each solution by execution with `lc_harness`** (`check_row` already checks that a stub fails a test) and keep only verified rows.
- **Leakage:** do not train on dev or test prompts with model-made labels unless the rules allow it and the paper says so. Ask on the forum if unsure.
- Keep the masked-loss format of the notebook: train on the body only, with the same prefilled start of the answer.
- **Tune** rank, learning rate, epochs and target modules against a **cross-validated** held-out set (e.g. 5 folds over trial), not a single 20-task split.
- For the final run, train on all 100 trial tasks plus the external data.

### Step 7: Analysis by language class (for the leaderboard columns and the paper)
- Identify the NL of each prompt, using GlotLID/fastText or a model, and map it to its Joshi class (0–5).
- Report Pass@1 by Joshi class, script and PL. Look for classes where translate-first or few-shot helps.

### Step 8: Robustness and the submission checklist
For every submission:
- 500 lines (or 1,000 for test), every `task_id` exactly once, valid UTF-8.
- No solution over 20 KB, and no `lc_` identifiers anywhere.
- `score.py --check` passes.
- Simulate runtime locally: run the whole submission against the visible tests under the official limits (`LC_CPU=1`). Make sure the total stays well under the **480 s budget**.
- No `main` in C, no stray prints or `__main__` demos, no file or network access, no subprocesses.

### Step 9: Plan the submissions
- **Dev phase** (10 a day, 300 total): submit only clear improvements confirmed on trial, and use dev mainly to confirm that trial gains carry over.
- **Test phase** (opens 2027-01-08; 3 a day, **10 in total**):
  - Freeze the pipeline before it opens.
  - Plan ~3 runs: the best system, the best system with a different model or seed, and the safest fallback.
  - Keep a few spare submissions for a fix.
- Archive the exact code, configs, model IDs, seeds, adapters and the submitted `submission.zip` for each run. The **system paper** must describe every model, tool and dataset used.

### Suggested timeline (today is 2026-12-11)
| Dates | Goal |
|---|---|
| Dec 11–14 | Steps 0–1: environment, pipeline, reproduce the 9% baseline locally on trial |
| Dec 15–21 | Steps 2–3: prompt fixes plus model benchmark; choose the primary model |
| Dec 22–31 | Steps 4–5: sampling, visible-test selection, consensus, repair; dev submissions |
| Jan 1–7 | Step 6 (optional) plus Step 7 analysis; freeze the pipeline; dry-run on a 1,000-task scale |
| Jan 8 onward | Test phase: careful, budgeted submissions; start the system paper |

---

## 8. Risks and pitfalls to remember
- **Strict types:** `bool` vs `int` and `int` vs `str` mismatches fail a task. Lua floats are accepted only when integral.
- **Hidden tests are ~25× the visible ones:** passing the 2 visible tests does not mean passing all 50. Generated edge cases help (empty lists, negatives, zero, large values).
- **1 s CPU limit, never rerun:** O(n²) on large hidden inputs or an accidental infinite loop costs the task.
- **The 480 s total budget** applies to the whole file. Many slow solutions can push later tasks out.
- **PL detection** is rule-based and was validated only on trial. Re-check it on dev and test, e.g. assert that every prompt matches exactly one rule.
- **Repeated entry names** across tasks are different problems. Never key anything by `entry`.
- **Notebook download URLs** point to the task website. If files change upstream (e.g. a new scorer version), compare them with the copies in `dataset/`.

---

## 9. Correction to `context.md`
`context.md` says *"The attached output snapshot for the fine-tuning notebook is empty, so no notebook execution results are available."* That is **wrong**. Both notebooks were committed **with outputs**:
- prompting: 9.0% on trial
- fine-tuning: held-out 20 rose from 20% to 25%; dev generated in 17.2 min

See §5. `context.md` also leaves out the scorer details in §4 (types, C ABI, `lc_` rule, limits), which matter for post-processing.

---

## 10. Open questions for the team
1. **Compute:** which GPU is available (Colab free or Pro, Kaggle, a university cluster, a rented A100 or H100)? There is none on this machine.
2. **Closed models:** are API models (Claude, GPT, Gemini) acceptable for the team's goals and budget, or must the system be open-weights only? The task allows both.
3. **Goal:** is the aim the top leaderboard rank, or a research contribution, such as the best small or open model or an analysis of low-resource NLs? This decides Steps 3 and 6.
4. **Team:** who is on it, and who holds the CodaBench account? Only one account may submit for the team.

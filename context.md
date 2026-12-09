# LangCode 2027 Shared Task 1 Project Context

## Project Summary

This repository contains starter material for **LangCode 2027 Shared Task 1: Multilingual Code Generation**. The task presents 500 development problems to the model in 50 natural languages. Each problem also includes a programming-language signature and requires one complete function/program solution.

The repository currently has two starter notebooks:

- `LangCode2027_Task1_starter_prompting.ipynb`: baseline prompting approach using TigerCoder-1B.
- `LangCode2027_Task1_starter_finetuning.ipynb`: LoRA fine-tuning approach using TigerCoder-1B.

There is no separate application source tree yet; the notebooks are the implementation.

## Repository State

- Git branch: `main`
- Tracking: `origin/main`
- Recent commit: `ce51217 Initial commit`
- Working tree was clean before this file was created.
- No `submission.zip`, `submission.jsonl`, generated `run/` directory, or fine-tuned adapter was found in the workspace.
- The attached output snapshot for the fine-tuning notebook is empty (`[]`), so no notebook execution results are available.

## Files

### `LangCode2027_Task1_starter_prompting.ipynb`

This notebook implements a baseline prompting pipeline:

1. Install Python, Node.js, GCC, PHP, Ruby, and Lua.
2. Load the official trial/dev datasets and scorer.
3. Detect the target programming language from the prompt signature.
4. Load `md-nishat-008/TigerCoder-1B`.
5. Build a language-specific chat instruction and prepend the task prompt.
6. Generate greedy continuations with batches of 16.
7. Clean model output into scorer-compatible solutions.
8. Score all 100 trial tasks.
9. Generate solutions for all 500 dev tasks.
10. Write and validate `submission.zip`.

Generation settings:

- Model: `md-nishat-008/TigerCoder-1B`
- Batch size: 16
- Maximum continuation: 512 tokens
- Decoding: greedy (`do_sample=False`)
- Target languages: Python, JavaScript, C, PHP, Ruby, and Lua
- Seed: 42

### `LangCode2027_Task1_starter_finetuning.ipynb`

This notebook contains the baseline pipeline plus supervised LoRA fine-tuning:

1. Split the 100 public trial tasks deterministically:
   - 80 tasks for training
   - 20 tasks held out for evaluation
2. Generate and score the held-out tasks before fine-tuning.
3. Train LoRA adapters on the 80 training tasks.
4. Generate and score the held-out tasks after fine-tuning.
5. Generate solutions for all 500 dev tasks using the adapted model.
6. Write and validate `submission.zip`.

Fine-tuning settings:

- LoRA rank: 16
- LoRA alpha: 32
- LoRA dropout: 0.05
- Epochs: 3
- Learning rate: `2e-4`
- Gradient accumulation: 4 examples
- Maximum sequence length: 1024
- AdamW weight decay: 0
- Warmup/linear scheduling: implemented by a custom scheduler
- Gradient clipping: 1.0
- Seed: 42

The notebook trains answer bodies only; the prompt and chat prefix are masked with `-100`.

### `dataset/trial.jsonl`

Public trial dataset:

- 100 records
- 100 unique task IDs
- 99 unique function names
- 5 test cases per task
- Includes `canonical_solution`, so it can be used for training and local scoring
- Average prompt length: approximately 425 characters

Detected programming-language distribution:

- Python: 17
- JavaScript: 17
- C: 17
- PHP: 17
- Lua: 16
- Ruby: 16

Each row contains:

- `task_id`
- `entry`
- `prompt`
- `tests`
- `canonical_solution`

### `dataset/dev.jsonl`

Final development dataset:

- 500 records
- 500 unique task IDs
- 478 unique function names
- 2 test cases per task
- Does not contain canonical solutions
- Average prompt length: approximately 423 characters

Detected programming-language distribution:

- Python: 84
- JavaScript: 84
- C: 83
- PHP: 83
- Lua: 83
- Ruby: 83

Each row contains:

- `task_id`
- `entry`
- `prompt`
- `tests`

### `dataset/scorer.zip`

Official local scorer archive. Contents include:

- `README.md`
- `score.py`
- `lc_harness.py`
- `lc_sandbox.py`
- `reference_trial/reference.jsonl`
- `reference_trial/phase.json`

The scorer requires Python 3.9+ and the six language toolchains. It performs sandboxed execution with CodaBench-like limits and a submission budget of 480 seconds locally.

## Submission Format

`submission.jsonl` must contain exactly one JSON object per development task:

```json
{"task_id":"T1-dev-0001","solution":"..."}
```

The submission archive must contain exactly one `submission.jsonl` file:

```text
submission.zip
└── submission.jsonl
```

Validation command from the scorer README:

```bash
python3 score.py --check submission.zip dev.jsonl
```

The notebooks write this format automatically.

## Runtime Requirements

The notebooks are designed for Google Colab:

- Free T4 GPU is sufficient according to the starter notebooks.
- Full fine-tuning run: about 35 minutes according to the notebook, mostly from dev generation.
- Hugging Face access to the public TigerCoder model is required.
- `transformers>=4.56`
- `accelerate>=0.30`
- `peft>=0.11`
- Python GPU libraries and PyTorch
- PHP, Ruby, Lua, Node.js, GCC, and Python toolchains

The T4 branch uses `float32` because T4 emulates bfloat16 more slowly. Ampere or newer GPUs use bfloat16.

## Scoring and Evaluation Flow

1. Reference solutions are scored on trial to verify all toolchains work.
2. An empty submission establishes a zero-solution baseline.
3. A held-out 20-task split checks fine-tuning behavior.
4. Pass@1 is reported overall, per language, and per task tier.
5. The final output is generated for all 500 dev tasks.
6. The archive is validated before uploading to CodaBench.

## What Still Needs to Be Done

1. Run the prompting notebook or fine-tuning notebook end-to-end.
2. Verify that all six local toolchains pass the scorer sanity check.
3. Run the 80/20 held-out fine-tuning experiment and record before/after Pass@1.
4. Generate solutions for all 500 dev tasks.
5. Verify that every dev task ID appears exactly once in `submission.jsonl`.
6. Check the final archive with the official scorer.
7. Upload `submission.zip` to CodaBench.

## Recommended Improvements

- Tune prompts and generation cleaning rules independently of fine-tuning.
- Add held-out cross-validation instead of relying on one seed-42 split.
- Compare `Pass@1` by programming language and task tier.
- Inspect failed trial tasks to improve language signatures and code extraction.
- Test alternative LoRA ranks, learning rates, epochs, and target modules.
- Consider few-shot prompting or translated-natural-language prompt variants.
- Add fallback generation or repair logic for syntax/runtime failures.
- Save the fine-tuned adapter and final submission artifacts for reproducibility.
- Add a reproducible local/Colab script so execution is no longer notebook-only.

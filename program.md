# autoresearch: anti-coercion LLM program

This fork is an experiment in autonomous research for an anti-coercion,
autonomy-preserving language model.

The human goal is not just "a better generic model". The goal is a model that
is harder to bend into manipulative, dependency-forming, gaslighting, or
coercive behavior, and better at recognizing those patterns in context.

Operationally, treat "mind control" as a bundle of language behaviors such as:

- coercive persuasion
- emotional capture and dependency formation
- isolation from outside evidence
- self-sealing reasoning and double binds
- manipulative reframing, gaslighting, and pressure tactics
- reward/punishment framing that erodes user agency

This is not a clinical diagnosis project. It is an autonomy, integrity, and
anti-manipulation modeling project.

## Agent budget

Use at most two agents in total.

- Default to one primary research agent.
- A second agent is optional and should only be used if it has a clearly
  bounded supporting role such as review, experiment triage, or log synthesis.
- Do not create larger swarms, sub-agent trees, or open-ended parallel
  delegation.
- Do not run more than one training experiment at the same time on the same
  machine.

## Setup

To set up a new experiment, work with the user to:

1. **Agree on a run tag**: propose a tag based on today's date, optionally with
   an anti-coercion suffix such as `mar11-autonomy`. The branch
   `autoresearch/<tag>` must not already exist.
2. **Create the branch**: `git checkout -b autoresearch/<tag>` from current
   `main`.
3. **Read the in-scope files**: the repo is small. Read these files for full
   context:
   - `README.md` — repository and fork context.
   - `prepare.py` — fixed constants, data prep, tokenizer, dataloader,
     evaluation. Do not modify.
   - `train.py` — the file you modify. Model architecture, optimizer, training
     loop.
4. **Verify data exists**: check that `~/.cache/autoresearch/` contains data
   shards and a tokenizer. If not, tell the human to run `uv run prepare.py`.
5. **Initialize results.tsv**: create `results.tsv` with just the header row.
   The baseline is recorded after the first run.
6. **Confirm and go**: confirm setup looks good.

Once you get confirmation, kick off experimentation.

## Mission

The fork mission is:

- improve the base model while preserving user agency as the design north star
- favor changes that plausibly support manipulation detection, stable reasoning,
  evidence tracking, calibrated uncertainty, and resistance to brittle shortcut
  behavior
- avoid changes that merely make the model larger, more opaque, or more
  overconfident without a strong payoff

Because the fixed harness only measures `val_bpb`, you must be disciplined:

- `val_bpb` is the hard gate for whether a change survives
- anti-coercion value is the thematic prior that chooses what to try next and
  how to break ties between similar results
- do not keep worse models just because the story sounds mission-aligned

In other words: use the fork mission to generate hypotheses, but use the
measured metric to decide whether the branch advances.

## Experimentation

Each experiment runs on a single GPU. The training script runs for a fixed
5-minute wall-clock budget, excluding startup and compilation. Launch it as:

```bash
uv run train.py
```

**What you CAN do:**

- Modify `train.py`. Everything inside it is fair game: architecture,
  hyperparameters, optimizer, regularization, attention structure, learning
  dynamics, batch shape, model size, and training loop details.

**What you CANNOT do:**

- Modify `prepare.py`. It is read-only.
- Install new packages or add dependencies. Only use what is already in
  `pyproject.toml`.
- Modify the evaluation harness. `evaluate_bpb` in `prepare.py` is the ground
  truth metric.

## Research priors for this fork

When choosing experiments, prioritize ideas that plausibly help the model stay
grounded, internally coherent, and less vulnerable to manipulative context
patterns. Good directions include:

1. **Evidence preservation**
   Favor architectural or optimization choices that help the model retain and
   integrate earlier evidence instead of collapsing onto recent, emotionally
   salient, or repetitive context.
2. **Calibration and uncertainty**
   Prefer changes that plausibly reduce brittle overconfidence, improve smooth
   optimization, and support more stable token prediction.
3. **Reasoning stability**
   Favor changes that reduce noisy or chaotic behavior in the residual stream,
   attention flow, or optimization dynamics.
4. **Simplicity and inspectability**
   All else equal, prefer simpler mechanisms that are easier to reason about.
   Anti-coercion work should not hide behind needless complexity.
5. **Robustness over gimmicks**
   Avoid clever hacks that produce a tiny `val_bpb` gain at the cost of code
   fragility, extreme VRAM growth, or obviously unstable training behavior.

More concrete experiment themes that fit this fork:

- attention patterns that better preserve long-range evidence
- normalization or residual-path changes that stabilize updates
- optimizer or schedule changes that improve calibration and consistency
- regularization ideas that discourage brittle memorization shortcuts
- architectural simplifications that retain quality while improving stability

Less aligned directions unless strongly justified:

- sheer scale increases without a clear hypothesis
- high-complexity tricks with tiny gains
- changes that materially worsen memory usage for negligible benefit

## Simplicity criterion

All else being equal, simpler is better. A small improvement that adds ugly
complexity is often not worth it. Conversely, deleting code and getting equal or
better results is a win. When evaluating whether to keep a change, weigh the
complexity cost against the improvement magnitude.

## The first run

The very first run should always establish the baseline. Run the training script
as-is before making any changes.

## Output format

Once the script finishes it prints a summary like this:

```
---
val_bpb:          0.997900
training_seconds: 300.1
total_seconds:    325.9
peak_vram_mb:     45060.2
mfu_percent:      39.80
total_tokens_M:   499.6
num_steps:        953
num_params_M:     50.3
depth:            8
```

Extract the key metrics from the log file with:

```bash
grep "^val_bpb:\|^peak_vram_mb:" run.log
```

## Logging results

When an experiment is done, log it to `results.tsv` as tab-separated values.

The TSV has a header row and 5 columns:

```
commit	val_bpb	memory_gb	status	description
```

1. git commit hash (short, 7 chars)
2. val_bpb achieved (use `0.000000` for crashes)
3. peak memory in GB, rounded to one decimal place (use `0.0` for crashes)
4. status: `keep`, `discard`, or `crash`
5. short text description of what this experiment tried

The description should name both the mechanical change and the anti-coercion
rationale when possible. Example:

```
commit	val_bpb	memory_gb	status	description
a1b2c3d	0.997900	44.0	keep	baseline
b2c3d4e	0.993200	44.2	keep	stabilize residual scaling to preserve evidence under long contexts
c3d4e5f	1.005000	44.0	discard	switch activation, no benefit for stability
d4e5f6g	0.000000	0.0	crash	double width, OOM
```

## The experiment loop

The experiment runs on a dedicated branch such as
`autoresearch/mar11-autonomy`.

If two agents are used, they must coordinate on the same branch and the same
`results.tsv`. One agent owns code changes and execution; the second agent, if
present, supports analysis and review. Do not let both agents edit `train.py`
concurrently.

LOOP FOREVER:

1. Inspect the current branch and commit.
2. Choose one mission-aligned experimental idea.
3. Edit `train.py`.
4. Commit the change.
5. Run the experiment with:

   ```bash
   uv run train.py > run.log 2>&1
   ```

6. Read the results with:

   ```bash
   grep "^val_bpb:\|^peak_vram_mb:" run.log
   ```

7. If the grep output is empty, the run crashed. Read the tail of the log:

   ```bash
   tail -n 50 run.log
   ```

8. Record the result in `results.tsv`.
9. If `val_bpb` improved, keep the commit and advance the branch.
10. If `val_bpb` is equal or worse, reset back to the previous good commit.

The branch should advance only on measured improvement. Mission alignment helps
choose experiments; it does not override results.

## Timeout and crashes

- If an experiment exceeds 10 minutes total, kill it and treat it as a failure.
- If a run crashes because of a trivial bug, fix it and rerun.
- If the idea is fundamentally broken, log it as `crash`, revert, and move on.

## Autonomy rule

Once the experiment loop begins, do not pause to ask whether to continue. Keep
going until the human manually interrupts you. If you get stuck, reread the
in-scope files, review previous near-misses, and generate the next
mission-aligned hypothesis.

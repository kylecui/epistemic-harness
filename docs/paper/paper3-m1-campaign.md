# Paper 3 — the A0–D campaign: format compliance vs judged outcome

Source data: `experiments/runs/` (600 runs), recomputable with
`experiments/{aggregate,latency_decomp,judge_agreement}.py`. Frozen at tag
`paper-data-freeze-2026-11-26`.

## Design

Five arms, one subject model, six tasks, twenty samples per cell (600 runs):

| Arm | Harness path | Purpose |
|---|---|---|
| A0 | provider API directly, no gateway | the zero-governance baseline |
| A | through the gateway, no contract | isolates the gateway from the contract |
| B/C/D | gateway + structured-interim contract, three variants | the treatment |

Subject: DeepSeek-V4-Flash on the isolated lab plane. Primary judge: DeepSeek-V3.2. Cross-family judge:
GLM-5.3-Flash. Both judges scored every run twice — plain rubric, then anchored rubric.

## Primary outcome: format compliance (deterministic)

The mechanical check is a regex over the answer, so it cannot drift between judges or models. It is the
only measurement here with no rater variance. `report-extraction`, the task whose answer shape is spelled
out in the prompt:

| arm | pass |
|---|---|
| A0 | 1/20 |
| A | 2/20 |
| B | 20/20 |
| C | 17/18 |
| D | 19/19 |

Aggregate mechanical pass across all six tasks: A 78 %, A0 81 %, B 100 %, C 99 %, D 95 %.

Two statements are stable: the contract lifts format compliance to near-ceiling where a shape is
checkable, and the gateway alone does not (A ≈ A0 on that task).

## Secondary outcome: judged quality, and why we do not rank arms on it

Judge means (plain rubric): A 0.890, A0 0.837, B 0.839, C 0.837, D 0.809 — a spread small enough to
invite a ranking. It does not survive inspection:

* **Cross-family disagreement.** GLM-5.3-Flash re-scored the same 579 answers: per-sample Pearson
  r = +0.15, 39 % of samples differ by more than 0.2, and the ORDER changes (cross-family puts A0 last
  at 0.670; primary puts it mid-pack).
* **The right statistic.** On five binary items the correct agreement measures are Cohen's κ and
  Krippendorff's α, not Pearson: κ = +0.104 (plain) / +0.091 (anchored); ordinal α = +0.125 / +0.234.
  Both sit far below the 0.667 that content analysis normally demands.
* **Anchoring helps partially.** Giving each item a 0 example, a 1 example and a tie-break rule lifts
  overall r to +0.28 and ordinal α to +0.234, but the per-sample disagreement rate stays ~38 %.

What survives all four judge configurations: **A > A0** (+0.054 primary, +0.137 cross-family, +0.098
cross-family anchored). Everything else — B vs C vs D, A vs B — is inside the noise floor, and the paper
says so rather than reporting the comparison that looks significant.

## Cost: the contract's price is fixed, not proportional

Least squares of `elapsed = a + b·chars` per arm:

| arm | intercept (s) | s per 1k chars | R² |
|---|---|---|---|
| A | 7.9 | 10.51 | 0.28 |
| A0 | 9.4 | 4.97 | 0.38 |
| B | 18.4 | 10.77 | 0.36 |
| C | 22.0 | 14.88 | 0.30 |
| D | 29.3 | 10.09 | 0.26 |

The contract arms pay a 2.0–3.7× fixed overhead per call while the marginal cost of writing is
comparable. “2.3–2.8× slower” therefore decomposes into “each call costs more”, not “it writes more”.
Caveat: R² 0.26–0.38 — length explains a third of the variance, and the intercepts are an extrapolation
from a narrow character range, not a measured zero-output latency.

## The pairwise result: the contract wins exactly where the task specifies a shape

The absolute rubric could not rank the arms (κ ≈ 0.10). A blind, matched, forced-choice instrument can,
and it was run on 238 pairs (A0 vs B) and 236 pairs (A vs B), each judged twice — once per order — so
position bias is measured rather than assumed. Ties were 1 and 2 respectively; position-bias share was
0.55 and 0.47, both close enough to 0.5 to trust the verdicts.

| Comparison | win rate for B | 95 % CI | reading |
|---|---|---|---|
| A0 (direct) vs B (contract) | 0.283 | [0.229, 0.343] | B loses decisively |
| A (gateway) vs B (contract) | 0.227 | [0.178, 0.284] | B loses decisively |

Per task, the aggregate hides the actual finding:

| task | B win rate vs A0 | B win rate vs A |
|---|---|---|
| `report-extraction` | **0.60** [0.45, 0.74] | 0.40 [0.26, 0.55] |
| `version-drift` | 0.42 [0.29, 0.58] | 0.15 [0.07, 0.29] |
| `traceback-triage` | 0.20 [0.10, 0.35] | 0.20 [0.10, 0.35] |
| `eol-remediation` | 0.16 [0.07, 0.30] | 0.03 [0.00, 0.14] |
| `closure-order` | 0.15 [0.07, 0.30] | 0.26 [0.15, 0.42] |
| `claim-layering` | 0.15 [0.07, 0.29] | 0.30 [0.18, 0.45] |

The contract is preferred on **the one task whose answer shape the prompt specifies** — the same task
where the mechanical check goes from 1–2/20 to 17–20/20 — and is dispreferred everywhere else, most
sharply on `eol-remediation` and the layering tasks where the contract's structure is not asked for. The
gateway baseline (A) is preferred over the contract on five of six tasks, so this is not an artefact of
direct-to-provider access.

Interpretation, stated as narrowly as the data allows: structured interim output is a **format**
intervention that pays off when a consumer needs a shape, and costs judged quality when it does not. The
paper's claim should be "the contract buys compliance, and compliance is worth paying for where the task
defines a shape — not everywhere".

### The estimator that replaced the cutoff

The first draft judged a pairwise run by its position-bias share and discarded runs above 0.60. That throws
away information the design already carries: each pair is shown **twice, once per order**, so a judge with a
real preference names the same arm both times, while a judge following position names "first" both times.
Counting only *consistent* pairs removes position bias instead of just detecting it, and the inconsistent
share becomes a direct reliability measure with no threshold to choose.

| comparison | judge | pairs | consistent | inconsistency | B rate on consistent pairs | 95 % CI |
|---|---|---|---|---|---|---|
| A0 vs B (6 tasks) | GLM-5.3-Flash | 119 | 84 | 29 % | **0.214** | [0.140, 0.314] |
| A0 vs B (6 tasks) | Qwen3.8-27B | 119 | 93 | 22 % | **0.140** | [0.084, 0.225] |
| A0 vs B (6 tasks) | DeepSeek-V3.2 | 59 | 15 | 75 % | 0.067 | [0.012, 0.298] |
| A vs B (6 tasks) | GLM-5.3-Flash | 118 | 96 | 19 % | **0.167** | [0.105, 0.254] |
| `report-extraction` (72 pairs) | GLM-5.3-Flash | 72 | 51 | 29 % | 0.451 | [0.323, 0.586] |
| `report-extraction` (72 pairs) | Qwen3.8-27B | 72 | 48 | 33 % | 0.500 | [0.364, 0.636] |

Three things change relative to the earlier tables, all in the same direction:

1. **The effect is larger, not smaller.** With position noise removed the contract arm wins 14–21 % of
   consistent pairs against the baselines, where the mixed estimate said 22–34 %.
2. **DeepSeek becomes usable with a stated reliability.** Its 75 % inconsistency means most of its verdicts
   are positional noise, but its 15 consistent pairs agree with the other two families. It is cited as weak
   corroboration, not as an equal judge — which is what an inconsistency share is for.
3. **`report-extraction` stays a tie** at 72 pairs: 0.451 and 0.500, both intervals spanning 0.5. At the
   original 20 pairs the same estimator gave 0.625 [0.386, 0.815] — a good illustration of why the small
   sample looked like a win.

### Is it a length artefact? No — and the check runs the other way

The contract's answers are ~1.3× longer, so a reviewer's first objection is that the judges simply reward
verbosity and the contract loses for some unrelated reason. Two measurements on consistent pairs settle it:

| cell | longer answer wins | contract wins where it is the SHORTER answer |
|---|---|---|
| A0 vs B, GLM, 6 tasks | **0.32** [0.23, 0.43] | 0.30 (n=23) [0.16, 0.51] |
| A0 vs B, Qwen, 6 tasks | **0.28** [0.20, 0.38] | 0.22 (n=23) [0.10, 0.42] |
| `report-extraction`, GLM, 72 pairs | 0.51 [0.38, 0.64] | 0.45 (n=33) [0.30, 0.62] |
| `report-extraction`, Qwen, 72 pairs | 0.60 [0.46, 0.73] | 0.42 (n=33) [0.27, 0.59] |

Longer answers are preferred **less** often, not more (0.28–0.32 where the effect is largest), and the
contract still loses on the subset where its answer is the shorter one. So the preference is against the
contract's content or style, not against its length — and on `report-extraction`, where length is neutral
(0.51–0.60, intervals spanning 0.5), the arms tie.

### It is not the length — it is that the contract stops writing prose

The style check makes the mechanism visible. Counting features per arm over the 180 and 171 answers:

| feature | A0 (baseline) | B (contract) |
|---|---|---|
| markdown headings | 67 % | **0 %** |
| bullet lists | 72 % | **1 %** |
| numbered lists | 63 % | 0 % |
| tables | 12 % | 0 % |
| code fences | 19 % | 19 % |

The contract arm does not write prose at all: its answers are a `subagent-report/v1` JSON document. On
discordant pairs — where exactly one side carries a feature — the side with headings wins 0.67
[0.53, 0.80] and the side with bullets 0.71 [0.57, 0.82], and those sides are almost always the baseline.

That closes the loop with the two other measurements. The contract buys a **machine-checkable shape**
(mechanical pass 1–2/20 → 17–20/20) and pays for it in **human-readable presentation**: the judges, asked
which answer better satisfies the task, prefer the prose. Length is not the cause (longer answers lose),
structure is — and the arms differ in structure by design, not by accident.

## The trade-off, stated as a comparison

Every measurement in this paper lands on the same axis: the contract trades one consumer's needs for
another's. Putting them side by side is the honest summary, and it is also the design guidance.

| Metric | Baseline (A0) | Contract (B) | Who benefits |
|---|---|---|---|
| Mechanical/schema compliance (`report-extraction`) | 1–2 / 20 | **17–20 / 20** | a parser |
| Blind pairwise preference, 6 tasks | **0.79–0.86 win rate** | 0.14–0.21 | a reader |
| `report-extraction`, 72 pairs | 0.55 / 0.50 | 0.45 / 0.50 | neither (tie) |
| Markdown structure present | 67–72 % | 0–1 % | a reader |
| Median answer length | 2.9–3.1k chars | 3.8k chars | neither (longer loses) |
| Fixed per-call latency | 8–9 s | 18–29 s | — (a cost both pay, unequally) |

Read as a whole, the table says the contract is a **serialization choice, not a quality upgrade**. It
converts an answer into a document a downstream tool can parse, and in doing so removes the prose a human
reads. Neither column is "better" in the abstract; the task decides.

### What the harness should do with that

The campaign applied one interim contract to six tasks, including five where nothing consumed the schema.
The data says that is the wrong default. The actionable change is a per-task declaration:

```yaml
tasks:
  report-extraction:
    output_contract: schema      # a tool parses the answer; schema compliance is the outcome that matters
  traceback-triage:
    output_contract: prose       # a human reads the diagnosis; prose wins 0.85 vs 0.18
```

with the mechanical check keyed to the declared contract, so "compliance" means "compliant with what this
task asked for" rather than "compliant with the one shape we happen to enforce". That change is a direct
consequence of the measurement, not a hypothesis: on five of six tasks the schema cost preference and bought
nothing, and on the sixth it bought compliance and cost preference.

It is implemented, not proposed: `experiments/fixtures/tasks.yaml` declares `output_contract` for every
task, `runner.py` records it on each sample, and `judge.mechanical_check()` returns `None` for a prose task
even when a regex block is present (`tests/test_output_contract.py`, four tests, including the guard that
exactly one task declares `schema`). Historical records predate the field and fall back to `schema`, so the
numbers in this paper stay reproducible; new runs carry the declaration.

Verified in a live run rather than only in tests: five fresh samples of each kind, both cells carrying a
regex block. The prose task (`traceback-triage`) scored `None` on all five; the schema task
(`report-extraction`) scored `True, True, True, False, True`. The campaign cells were restored afterwards, so
the published dataset is unchanged.



## Threats to validity
## Threats to validity

1. **Same-family judging.** The primary judge shares a family with the subject; the cross-family judge
   exists because of that and shows how much the choice matters.
2. **Rater variance dominates** the judged outcome at n=20 per cell, so small arm differences cannot be
   separated from judging noise.
3. **One subject model.** Nothing here licenses a claim about other models; replication is E6-style work.
4. **Intercepts are extrapolations** across a narrow character range.
5. **Two cells were short of 20 rows** in the anchored pass (C 18, D 19); means use the rows that exist
   and every table in the paper prints the counts next to the number.

## What this supports

* The contract reliably buys **format compliance** where a shape is checkable (1–2/20 → 17–20/20).
* The contract costs a **fixed per-call latency premium**, not proportional verbosity.
* On judged quality the current instrument **cannot rank the arms**; only A > A0 is stable, and the paper
  states that instead of a leaderboard.
* The contract is preferred exactly where the task specifies a shape (`report-extraction`, 0.60) and
  dispreferred elsewhere (0.03–0.42), so the contribution is conditional on the task, not general.


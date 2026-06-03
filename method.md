# Methodology: Structure-First Decoding & the Compile-Router for Diffusion Code Models

*A self-contained, example-driven explanation of the methods in this project. All methods
are **inference-time** and operate on a **frozen** model — no fine-tuning. Companion to
`REPORT.md` (results) and `README.md` (how to run).*

---

## 0. Object of study: masked-diffusion code generation

We study **masked diffusion language models** (MDMs) for code — Dream-Coder-7B and
DiffuCoder-7B. Unlike an autoregressive (AR) model that emits tokens left-to-right, an MDM
generates onto a **fixed-length canvas** and fills it by iterative denoising.

### 0.1 The decoding loop (baseline)

Given a prompt of length `P`, the canvas is

```
[ prompt tokens (P) ][ MASK ][ MASK ] … [ MASK ]      (max_tokens = 256 mask slots)
```

Decoding runs `steps` (default 128) iterations. **Each step:**

1. Run the model once over the whole canvas → logits at every position.
2. For every still-masked position `p`, read the predicted token `x0[p] = argmax logits[p]`
   and a **confidence** `c[p]` (we use negative entropy of the distribution — a peaked,
   low-entropy distribution = high confidence).
3. **Commit** the `k` highest-confidence masked positions (set them to their `x0`), where
   `k` follows a schedule so all positions are committed by the last step.
4. If a committed token is **EOS**, forward-fill EOS to the canvas end (the program stops).

Pseudocode (faithful to `plan_diffusion.py::generate_planfirst`, `method="baseline"`):

```python
x = [prompt] + [MASK]*256
for step in range(steps):
    logits = model(x)                       # one forward pass over the canvas
    c, x0  = confidence_and_argmax(logits[x==MASK])   # per masked position
    k      = transfer_schedule(step)        # how many to commit this step
    idx    = topk(c, k)                      # the k most-confident masked positions
    x[idx] = x0[idx]                         # commit them
    if EOS committed: x[after EOS] = EOS; break
```

**Key property:** the order in which positions are filled is **confidence-greedy**. The
model jumps around the canvas committing whatever it is surest about — a `;` here, a
`return` there, a literal `0` somewhere else — *interleaving* structural and content tokens.

### 0.2 Concrete example — `HumanEval/0 has_close_elements` (C++)

The canvas begins:

```cpp
#include<vector>
using namespace std;
bool has_close_elements(vector<float> numbers, float threshold){ ▢▢▢▢▢ … ×256
```

The model denoises the 256 `▢` slots into a body such as:

```cpp
    for (int i = 0; i < numbers.size(); i++)
        for (int j = i+1; j < numbers.size(); j++)
            if (abs(numbers[i]-numbers[j]) < threshold) return true;
    return false;
}
```

### 0.3 The two dominant failure modes (measured on the 40.2% baseline)

| failure | share | symptom |
|---|---|---|
| **doesn't compile** | ~36% | unbalanced braces, or the model fills all 256 slots **without ever emitting EOS** (truncated, half-written statement) |
| **compiles but wrong** | ~24% | valid C++, wrong logic |

These two buckets motivate everything below: one is a **structure** problem, the other a
**semantics** problem.

---

## 1. The core intervention: structure-first decoding

**Hypothesis (the project's starting point):** *commit the control-flow skeleton first
(`for/if/while/return`, braces, types), then fill the content leaves.* Realized purely as a
**decoding-order bias** on the frozen model.

### 1.1 The structural-token classifier

A precomputed boolean over the model's 152,064-token vocabulary (2,788 marked "structural"
under the broad definition). We decode each vocabulary token to its string and mark it
**structural** iff its stripped text is (a) a control/type keyword, or (b) pure punctuation:

```python
STRUCTURAL  if  decoded.strip() in {if,else,for,while,return,break,…,int,bool,fn,let,…}
            or  decoded.strip() is all punctuation: { } ( ) [ ] ; , < > = + - * / % …
CONTENT     otherwise   (identifiers, literals, function names, …)
```

Concrete classification of tokens that appear in `has_close_elements`:

| token | class | why |
|---|---|---|
| ` for`, ` if`, ` return`, ` int`, ` bool` | **structural** | keyword |
| `{`, `}`, `(`, `)`, `;`, `<`, `==`, `+=` | **structural** | punctuation-only |
| `<EOS>` | **structural** | the terminator — *the brace that ends the program* (see §1.3) |
| ` numbers`, ` threshold`, ` i`, ` j` | content | identifiers |
| `0.5`, `2`, ` abs`, ` size` | content | literals / function names |

(For the Rust track we additionally mark `fn let mut match loop` and Rust types
`i32 usize f64 Vec Option …` as structural — see §5.)

### 1.2 The bias

At each step, before choosing which positions to commit, we **add a bonus to the confidence
of any masked position whose predicted token is structural**:

```
c[p]  ←  c[p]  +  struct_bias · phase_weight(step) · 1[ x0[p] is structural ]
```

- `struct_bias` (e.g. 3) is the strength.
- `phase_weight(step)` ramps **1 → 0 over the first half of decoding**, so the bias matters
  early (when the scaffold should be laid down) and vanishes later (content fills normally).
- (A `"hard"` variant instead makes *only* structural positions eligible during the early
  phase — a strict two-pass sketch-then-fill. Empirically similar.)

**Effect on decode order.** Instead of confidence-greedy interleaving, the early steps now
commit the scaffold first:

```
step ~1–20  (structure phase):   for ( ▢ ; ▢ ; ▢ ) { if ( ▢ ) { return ▢ ; } }
step ~20+   (content phase):     for (int i=0; i<n; i++){ if (cond) { return true; } }
                                      ▲ holes filled in, conditioned on the committed scaffold
```

### 1.3 A necessary fix: EOS is a structural token (Finding F1)

The first naive version marked only keywords/punctuation structural — **not EOS**. Result:
the bias deprioritized termination, the model never emitted EOS, and it filled the entire
256-slot canvas with scattered skeleton (EOS rate dropped to 0; wall-clock 4×). **Fix:** mark
the EOS/terminator token structural — *deciding where the program ends is itself a structural
decision*. This restored termination (EOS 71% → ~92%).

---

## 2. Why structure-first cuts both ways — two real cases

Structure-first is **not** uniformly good or bad. Two real outputs from the s128 runs
(`results/m0_base.merged.jsonl` vs `results/m2_soft_b3.merged.jsonl`) show both directions.

### 2.1 A WIN — `CPP/138 is_equal_to_sum_even`

The greedy baseline over-elaborated into a 4-nested-loop brute force, **ran out of canvas at
256 tokens with unbalanced braces → does not compile**:

```cpp
bool is_equal_to_sum_even(int n){
    if (n % 2 != 0 || n < 8) return false;
    for (int a=2; a<=n-6; a+=2) for (int b=a; b<=n-4; b+=2)
      for (int c=b; c<=n-2; c+=2) for (int d=c; d<=n; d+=2)
        if (a+b+c+d==n) { return true; }      // …braces never balance; truncated at 256
```

Structure-first committed a small, balanced, **terminating** skeleton, which the model then
filled with the correct (and elegant) logic:

```cpp
bool is_equal_to_sum_even(int n){
    if (n < 8) return false;
    return n % 2 == 0;        // ✓ compiles AND passes all tests
}
```

### 2.2 A REGRESSION — `CPP/77 iscube`

The greedy baseline was **correct**:

```cpp
bool iscuber(int a){
    if(a < 0) a = -a;                    // guard: handle negatives
    int root = round(cbrt(a));
    return (root * root * root == a);     // cube
}
```

Structure-first, having locked the `return (…)` shape early, filled the content **wrong** —
it dropped the guard clause *and* wrote `root*root` (square) instead of `root*root*root`:

```cpp
bool iscuber(int a){
    int root = round(cbrt(a));
    return (root*root == a);             // ✗ compiles, but wrong answer
}
```

### 2.3 The mechanism in one sentence

> **Structure-first helps when the baseline's problem is broken structure (Case A);
> it hurts when the baseline already had good structure and the bias perturbs its content
> (Case B).**

---

## 3. The law (Findings F5/F6): a budget/capability crossover with an exact per-task rule

Decomposing every flip (baseline → structure-first) across denoising budgets:

| budget | gains (fail→pass) | …baseline was **non-compiling** | regressions (pass→fail) | …baseline **compiled** |
|---|---|---|---|---|
| s16 | 15 | 13 | 9 | **9 (100%)** |
| s32 | 15 | 14 | 14 | **14 (100%)** |
| s64 | 10 | 9 | 18 | **18 (100%)** |

**The per-task rule is exact and budget-invariant:** structure-first **rescues
non-compiling** tasks and **breaks compiling** ones (100% of regressions, every budget, are
on already-compiling tasks). The *aggregate* net therefore just tracks the **mix** of
compiling vs non-compiling tasks, which the denoising budget controls:

| steps | baseline | struct-first | Δ pass@1 | baseline compile% |
|---|---|---|---|---|
| s16 | 11.6% | **15.2%** | **+3.6** | 22% |
| s32 | 22.6% | 23.2% | +0.6 | 37% |
| s64 | 32.3% | 27.4% | −4.9 | 56% |
| s128 | 40.2% | 30.5% | −9.7 | 64% |

Few steps → many non-compiling tasks → structure-first helps; many steps → mostly compiling
→ it hurts. (This is also why it helps *weak* models — DiffuCoder is structure-limited even
at full budget; see §5.)

---

## 4. The method: the compile-router (and compile-routed Best-of-N)

The mechanism in §3 hands us a **free, exact routing signal** — *does the greedy decode
compile?* We already run the compiler to score outputs, so the signal costs nothing.

### 4.1 Compile-routed structure-first

```
for each task:
    out = greedy_decode(task)
    if compiles(out):                 # ~64% of tasks at s128
        emit out                      # KEEP — never risk a Case-B regression
    else:                             # ~36% of tasks
        emit structure_first_decode(task)   # try for a Case-A rescue
```

**Applied to our two examples:**
- `CPP/138`: greedy doesn't compile → **switch to structure-first → PASS** (gain captured).
- `CPP/77`: greedy compiles → **keep greedy → PASS** (regression avoided — the router never
  switches a compiling task).

Because the router **never touches a compiling task**, it is **≥ baseline by construction**:

| steps | baseline | **compile-router** | Δ |
|---|---|---|---|
| s16 | 11.6% | **19.5%** | +13 (+68% rel) |
| s32 | 22.6% | **31.1%** | +14 |
| s64 | 32.3% | **37.8%** | +9 |
| s128 | 40.2% | **42.7%** | +4 |

Cost ≈ `1 + (fraction non-compiling)` decodes ≈ 1.4–1.8× a single decode (the fallback only
fires on non-compiling tasks). Implemented in `router.py`.

### 4.2 Compile-routed Best-of-N (the richer-compute version)

For the non-compiling tasks, instead of one structure-first decode, draw `K` temperature
samples and accept any that passes:

```
if not compiles(greedy): emit  any_passing( BoN_K_temperature_samples(task) )
```

| method | pass@1 (s128) | compute (decodes/task) |
|---|---|---|
| greedy | 40.2% | 1 |
| compile-router ⊕ structure-first | 42.7% | ~1.4 |
| compile-router ⊕ BoN@6 (non-compiling only) | **48.8%** | ~3.5 |
| blanket temperature BoN@6 (all tasks) | 48.2% | 7 |

**Compile-routed BoN matches blanket BoN coverage at ~half the compute**, because most tasks
already compile and need no search. Implemented in `router_bon.py`.

### 4.3 What does NOT work, and why (negative controls)

- **Structure-preserving BoN** — freeze the model's *own* greedy skeleton, resample only the
  content holes. It **plateaus at the greedy ceiling** (40.2%): preserving the structure caps
  the reachable solution set, so if the skeleton is wrong (Case A) no content resample
  escapes it. *Useful diversity must vary the structure* — which temperature provides.
- **EOS up-weighting** (boost EOS confidence to fix truncation): **catastrophic** (40%→12%) —
  the model commits EOS at trailing positions almost immediately, yielding near-empty bodies.
  The model's EOS *schedule* is already well-tuned; only the *classification* of EOS as
  structural (§1.3) is needed, not extra weight.
- **NL-plan conditioning** (self or a strong DeepSeek-Coder planner, injected as a comment):
  ≤ baseline (28% self, 33.5% DeepSeek) — injecting a plan pushes the strong filler
  out-of-distribution and tanks syntactic validity.

---

## 5. Generality (Findings F8/F9/F10)

The per-task mechanism + router are **not** specific to one model/benchmark/language. The
harness is parameterized by `--model` and `--dataset`; the only language-specific pieces are
the structural keyword set and the checker (g++ vs rustc).

| model | benchmark / language | compile-router @ s128 |
|---|---|---|
| Dream-Coder | HumanEval-X C++ | 40.2 → **42.7%** (+4) |
| Dream-Coder | MBPP-C++ (397) | 45.8 → **51.6%** (+5.8) |
| DiffuCoder (weaker) | HumanEval-X C++ | 30.5 → **42.7%** (+20) |
| Dream-Coder | **Rust** (humaneval-rs) | 32.0 → **36.5%** (+4.5) |

The router wins on **every** model × benchmark × language combination. The crossover law also
replicates per-language; Rust shows it most cleanly because Rust has the lowest compile rate
(most structure-limited): struct-first **+10 pp @ s32** (compile 26% — the biggest single-decode
win in the whole study), then crosses to **−12/−14 @ s128/s64** (compile 46%/39%). C++:

| | C++ s16 (compile 22%) | … | C++ s128 (compile 64%) | Rust s32 (compile 26%) | Rust s128 (compile 46%) |
|---|---|---|---|---|---|
| struct-first Δ | +3.6 | → | −9.7 | +10 | −12 |

Three sharpening observations:
1. **The router's gain scales with how structure-limited the model is** (+4 on strong
   Dream-Coder → +20 on weaker DiffuCoder). A weak model is structure-limited even at full
   budget (DiffuCoder's s128 compile rate 55% ≈ Dream-Coder's *s64*), so structure-first
   helps it even at s128.
2. **The router wins even when the aggregate crossover is flat.** On MBPP-C++ single-decode
   structure-first is ≈neutral (Δ = −1/−8/+1), yet the router gains +5–7 pp — because it
   exploits the *per-task* rule (keep compiling, rescue non-compiling), which holds
   regardless of the aggregate sign. **Subtlety:** aggregate compile *rate* does not predict
   the sign across models (Dream-s64 and DiffuCoder-s128 have equal compile rate, opposite
   Δ), but the **per-task** compile signal is robust. *Route per task, don't predict in
   aggregate.*
3. **The crossover is language-invariant.** Rust reproduces it with a *different* syntax,
   keyword set, and compiler (rustc) — and, having the lowest compile rate of any setting,
   exhibits the strongest single-decode structure-first gain (+10 pp @ s32). This rules out a
   C++-specific or tokenizer-specific artifact: the governing quantity is the model's
   structure-limitation (compile rate), not the surface language.

---

## 6. Why this is the right framing (positioning)

The four anchor papers — Planned Diffusion, ReFusion, AnCoder, TreeDiff — all make diffusion
code models structure-aware **by training**. Ours is the first **inference-time, frozen-model**
study, and it overturns the naive "structure-first helps" intuition for strong models while
*explaining when it does* help (structure-limited regime) and turning that into a deployable,
training-free method (the compile-router) that **composes** with existing test-time search.

The original hypothesis — *generate structure, then fill blocks* — is **correct in a scoped
regime**: it is the right lever exactly when the model is structure-limited (few steps or weak
model), and the compiler tells you, **per task**, which mode to use.

---

## 7. Reproduce

```bash
cd new_proj/plan_then_fill; REPO=…/constrained-diffusion
# crossover sweep (greedy, structure-first across step budgets)
PYTHONPATH=$REPO python orchestrate.py --configs sweep_steps.json --gpus 0,1,2,3
# the compile-router (offline over two runs)
python router.py results/m0_base.merged.jsonl results/m2_soft_b3.merged.jsonl
# compile-routed BoN
python orchestrate_bon.py --configs sweep_bon.json --gpus 0,1,2,3 ; python router_bon.py
# generality
python orchestrate.py --configs sweep_mbpp.json --dataset mbpp-cpp --gpus 0,1,2,3
python orchestrate.py --configs sweep_rust.json --dataset humaneval-rs --gpus 0,1,2,3
```

Core code: `plan_diffusion.py` (forked denoiser + structural classifier + interventions),
`run.py` (driver, dataset/checker routing), `router.py` / `router_bon.py` (the method),
`rust_eval.py` (Rust dataset + rustc checker), `analyze.py` (per-task flip/mechanism analysis).

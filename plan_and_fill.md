# Plan-Then-Fill: Four Ways We Tried to "Create / Inject Structure" — and Why They Fail

*The hypothesis: have the frozen model **first produce a plan / control-flow structure, then
fill the content blocks** — all at inference time, one model. This document records the four
concrete forms we tried, each with worked examples, and the single unifying reason they fail.*

**Bottom line up front.** None of the four beats the 40.2% greedy baseline. The decisive
reason is not the *fill* step — it is the **plan** step: a strong **instruct**-tuned diffusion
coder **will not emit a partial structure / skeleton**; it is trained to always output complete,
working code. So inference-time plan-then-fill is blocked before it starts. The only structure
you *can* obtain (extracted post-hoc from the model's own full draft) is frozen to that draft
and plateaus at the greedy ceiling. This is exactly why the related training-time methods
(Planned Diffusion) **train** the plan-emitting behavior in — it cannot be prompted into a
frozen model.

| # | Form | What is "created/injected" first | Result vs 40.2% baseline |
|---|---|---|---|
| 1 | NL-plan → fill | a natural-language numbered plan (injected as a comment) | **28.0%** (−12.2) |
| 2 | Structure-preserving refill | a code skeleton *extracted from the model's own greedy draft* | **plateaus at 40.2%** |
| 3 | Explicit skeleton, zero-shot | the model is asked to emit a `HOLE`-marked skeleton | model refuses: **0/6** emit a skeleton |
| 4 | Explicit skeleton, few-shot | same, with a worked example in the prompt | model refuses: **1/6** |

Shared setup: Dream-Coder-7B (frozen, bf16), HumanEval-X C++, g++ pass@1; the canvas is the
prompt + 256 mask slots, denoised over `steps` iterations (see `METHODOLOGY.md §0`).

---

## Form 1 — NL-plan → fill (the literal "plan then fill")

**Idea.** Pass 1: the model writes a short natural-language plan for the function body. Pass 2:
inject that plan as a leading `/* … */` comment and let the model fill the code, now
*conditioned on its own plan*. (Also tried with a **stronger** planner — DeepSeek-Coder-6.7B —
instead of self-planning.)

**Procedure.**
```
Pass 1 prompt (system): "Write a very concise step-by-step plan (3–6 steps). Output ONLY the plan."
Pass 2 assistant prefix: ```cpp
                         /* Plan:
                         1. …
                         2. … */
                         <function signature>{        ← model fills from here
```

**Concrete example — `CPP/10` (make_palindrome).** The plan the model produced is *reasonable*:
```
1. Check the input string: if empty, return an empty string.
2. Find the longest palindromic suffix: iterate from the end to find the longest palindrome suffix.
3. Reverse the prefix to append …
```
But conditioning on it, the **fill got worse** — it emitted broken code:
```cpp
    int(str.empty())                 // ← nonsensical statement
    return str;
    int n = str.size();
    for(int i=n-1;i>=0[--i){          // ← SYNTAX ERROR: '[' instead of ';'
        if(is_palindrome(str.substr(i))){ … }
```

**Result.** Self-plan **28.0%** (−12.2 pp); DeepSeek-plan **33.5%** (still −6.7, and syntactic
validity dropped to 50%). Across the board, injecting a plan **lowered syntactic validity**.

**Why it fails.** The plan is prose in a code comment — *out of distribution* for the fill
behavior the model was tuned for. It commits the model to one (sometimes flawed) verbalized
strategy and strips the implicit hedging that makes its direct decoding good. A strong instruct
coder already "knows" the solution; narrating a plan first only perturbs it.

---

## Form 2 — Structure-preserving refill (inject structure *extracted* from the model itself)

**Idea.** Since the model won't *emit* a skeleton (Forms 3–4), *derive* one from its own output:
generate a greedy draft, **keep the structural scaffold** (control-flow keywords, braces,
`;`, `(`,`)`, and EOS), **re-mask the content leaves** (identifiers, literals), and **resample
only the holes** — the truest "freeze the structure, fill the blocks." Run as Best-of-N (the
holes are resampled with temperature for diversity).

**Concrete example — `has_close_elements`.** Greedy draft → keep structure, blank content:
```cpp
// draft:        for (int i=0; i<numbers.size(); i++)
//                 for (int j=i+1; j<numbers.size(); j++)
//                   if (abs(numbers[i]-numbers[j]) < threshold) return true;
//               return false;
// preserved →   for (int ▢=▢; ▢<▢.▢(); ▢++)
//                 for (int ▢=▢; ▢<▢.▢(); ▢++)
//                   if (▢(▢[▢]-▢[▢]) < ▢) return ▢;
//               return ▢;
// then resample the ▢ holes (the scaffold for/if/return/braces is fixed)
```

**Result.** BoN coverage curve over K samples:
`37.8 → 39.6 → 40.2 → 40.2 → 40.2 → 40.2 %` — it **saturates at the greedy ceiling (40.2%) by
K=3** and never improves.

**Why it fails.** Fixing the skeleton **caps the reachable solution set.** If the draft's
structure is right, content resampling just re-converges to (near) the same content — no gain.
If the draft's structure is *wrong* (e.g. the `CPP/138` case where the greedy draft was a
truncated 4-nested-loop brute force), no amount of content resampling inside that wrong
scaffold can reach the correct 2-line solution. **Useful diversity must be allowed to change
the structure** — which only temperature sampling (not structure-preservation) provides.

---

## Form 3 — Explicit skeleton generation, zero-shot (ask the model to emit structure)

**Idea.** Directly ask the model to emit *only* a control-flow skeleton, with the token `HOLE`
wherever logic goes. Then (Pass 2) replace each `HOLE` with a budget of mask tokens, commit the
skeleton, and diffusion-fill the holes (`init_canvas`). This is the cleanest "structure first,
then fill the blocks."

**Prompt (system).** *"Do NOT write a full solution. Output ONLY the control-flow skeleton of
the function body … wherever a concrete expression/condition/statement is required, write the
single token HOLE … structure and HOLE placeholders only, no real logic."*

**Concrete example — `CPP/101` (words_string).** Despite "no real logic," the model emitted the
**complete, correct solution** — no `HOLE` anywhere:
```cpp
    vector<string> words;
    string word;
    for (int i = 0; i < s.length(); ++i) {
        if (s[i] == ' ' || s[i] == ',') {
            if (!word.empty()) { words.push_back(word); word.clear(); }
        } else { word += s[i]; }
    }
    if (!word.empty()) words.push_back(word);
    return words;
```
`CPP/102` likewise came out as full code (it even appended a `main()` reading from `cin`).

**Result.** **0 / 6** tasks produced a skeleton with `HOLE`. Pass 2 never even runs — there is
no skeleton to fill.

**Why it fails.** The model ignores the "skeleton only" instruction entirely and writes a
finished program. Emitting *incomplete* code is out-of-distribution.

---

## Form 4 — Explicit skeleton generation, few-shot (show it what a skeleton looks like)

**Idea.** Same as Form 3, but the prompt now contains a **worked example** of the desired
`HOLE`-marked skeleton, to teach the format:
```
EXAMPLE  Problem: return the largest even integer in [x, y], or -1.
Skeleton:
    int HOLE = HOLE;
    for (HOLE; HOLE; HOLE) { if (HOLE) { HOLE } }
    return HOLE;
Now output ONLY the skeleton (HOLE placeholders, no real logic) for the given problem.
```

**Concrete example — the *one* task (out of 6) that used `HOLE` at all, `CPP/102`:**
```cpp
    int HOLE = -1;
    if (x > y) { int temp = x; x = y; y = temp; }   // ← real logic, not a HOLE
    for (int i = x; i <= y; ++i) {
        if (i % 2 == 0) { HOLE = i; break; }
    }
    return HOLE;
    }                                                // ← stray brace
    for (int i = y; i >= x; --i) {                   // ← duplicated, contradictory loop
        if (i % 2 == 0) { HOLE = i; break; }
    }
    return HOLE;
```
Even this "success" is **mostly full code** — `HOLE` is used only as a *variable name*, not as a
structural placeholder — and the structure is **malformed** (a stray `}` and two contradictory
loops). The other 5/6 were complete solutions with no `HOLE`.

**Result.** **1 / 6**, and the one is not a usable skeleton.

**Why it fails.** Few-shot demonstration does not override the instruct-tuning prior. The model
will produce complete, eager code regardless of the requested format.

---

## Synthesis — the single reason, and what it implies

All four forms reduce to one obstacle:

> **A strong instruct-tuned diffusion coder cannot, by prompting, be made to emit a partial
> plan/structure or to defer content.** RLHF/instruct tuning optimizes for *complete, working
> code on the first try*, which is the opposite of "sketch now, fill later." Forms 3–4 fail
> outright (it won't emit a skeleton). Form 1 fails because the one plan it *will* emit (prose)
> is OOD for the fill and degrades it. Form 2 fails because the only skeleton you can *extract*
> (from its own draft) freezes the search to that draft.

**The bottleneck is the *plan* step, not the *fill* step.** Every form that depends on the
model producing a usable structure is blocked there.

**Three implications:**

1. **This is why the related work *trains*.** Planned Diffusion fine-tunes the model to emit
   `<topic, len>` plan tags and fill in parallel; ReFusion trains a slot/permutation objective.
   The plan-emitting behavior must be **installed by training** — it cannot be prompted into a
   frozen instruct model. Our four negatives are the inference-time complement that motivates
   the training-time approach you flagged as the natural follow-on.

2. **Don't fight the model — use its natural output + a free signal.** The model's natural
   "plan" *is* a full solution. The productive inference-time move is therefore not to extract
   or inject structure, but to take the full draft and **route on the compiler**: keep it if it
   compiles, otherwise re-decode (structure-first at low budget / Best-of-N at high budget).
   This **compile-router** beats baseline across 2 models × 2 benchmarks × 2 languages
   (see `REPORT.md §5.6–5.11`, `METHODOLOGY.md §4`).

3. **If you want true plan-then-fill, train it.** A small LoRA SFT that teaches Dream-Coder to
   emit a `HOLE`-skeleton then fill (using the post-hoc skeletons of Form 2 as supervision) is
   the clean next experiment — and would test whether *installed* structure-emission beats the
   compile-router.

---

## Reproduce
```bash
cd new_proj/plan_then_fill; REPO=…/constrained-diffusion
# Form 1 (NL-plan, self / DeepSeek)
PYTHONPATH=$REPO python orchestrate.py --configs sweep.json --gpus 0,1,2,3        # tag m1_plan
PYTHONPATH=$REPO python orchestrate.py --configs sweep_arplan.json --gpus 0,1,2,3 # DeepSeek planner
# Form 2 (structure-preserving BoN)
PYTHONPATH=$REPO python orchestrate_bon.py --configs sweep_bon.json --gpus 0,1,2,3 # tag spreserve
# Forms 3 & 4 (explicit skeleton, zero-/few-shot — edit SKEL_SYS for the few-shot example)
CUDA_VISIBLE_DEVICES=0 PYTHONPATH=$REPO python try_skeleton.py --limit 6 --probe
```
Code: `run.py` (Form 1 `nl_plan`), `run_bon.py` + `plan_diffusion.build_struct_preserve_canvas`
(Form 2), `try_skeleton.py` (Forms 3–4).

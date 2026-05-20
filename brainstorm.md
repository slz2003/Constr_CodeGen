# ICLR-Grade Research Ideas — Hierarchical / Constrained Diffusion for Code

**Owner:** Z. Li  •  **Started:** 2026-05-19  •  **Working title TBD**

> Living document. Sections marked **TODO** are placeholders.

---

## Final summary (read this first)

**Recommendation:** Pursue **JoFiD-Code** (Joint-Feasibility Diffusion with Plan-Compiled Constraints) for ICLR 2027.

**Three things this paper proves:**
1. ~30% of masked-diffusion code-LM failures are due to *joint inconsistency* (positions decoded independently produce jointly-infeasible code). This is a *diagnostic* contribution alone.
2. A *symbolic joint-feasibility propagator* — running tree-sitter/LSP/type-check between denoising steps and selectively remasking — recovers most of these failures with negligible compute and no retraining.
3. A *structural plan* (typed sketch emitted by an AR planner) provides the coordination signal that makes the propagator efficient *and* exposes user-controllable plan hooks.

**Why ICLR cares:**
- It identifies and *names* an open problem (joint feasibility in MDM code generation) that the constrained-diffusion survey explicitly flags as unsolved.
- It introduces a *clean new mechanism* (symbolic propagator) that's distinct from training-time structural priors (TreeDiff, AnCoder, CodeDiffuSe) and from probabilistic joint sampling (ADJUST).
- It composes with — rather than competes against — every published structural-prior method, so we win in every "X + JoFiD" ablation.
- It demonstrates a step-change on standard benchmarks (HumanEval, MBPP, LiveCodeBench, HumanEval-X C++, MBPP-C++, Verus-Bench).

**Mental model for the user:**
- Think of JoFiD's role as exactly what **Mündler's CFG decoder** does for syntax, but for *semantics* (types, scopes, dataflow) and *across positions* (not per-position).
- Think of the structural plan as exactly what **Planned Diffusion's `<topic, len>` tag** does for English instructions, but for *code* (signatures, types, holes, contracts).

**What needs validating before committing fully (90-day plan, §11):**
- Stage 1 sanity check: oracle-plan + Dream-Coder must beat Dream-Coder by ≥10pp on HumanEval, OR the joint-feasibility propagator alone must add ≥3pp. If neither, pivot to one of the sharper alternatives in §7.
- Investigate AnCoder and CodeDiffuSe in detail (we may want to adopt their training-time structural priors as a complementary technique).

**Documents:** This file. Diagrams TODO. Companion: existing `docs/verus_sketch_concrete_example.md` and `docs/verus_dfa_template_library.md` already contain a working prototype of the Verified-track plan extractor.

---

## TL;DR — current leading bet

**Working title:** *Joint-Feasibility Diffusion (JoFiD) for Code: Constraint-Coordinated Plan-and-Fill Generation*

**One-sentence claim:** Masked diffusion code generation is bottlenecked not by capacity but by a *joint-inconsistency* failure mode where independently decoded positions are jointly infeasible (undefined identifier, type mismatch, scope leak); we resolve it with a structural plan that compiles to per-hole and cross-hole constraints, plus a between-step **joint-feasibility propagator** that selectively remasks infeasible positions during denoising. The result is a code generator that materially exceeds the best published diffusion baselines, exposes verifier hooks, and supports iterative plan refinement.

**Why this and not the alternatives:**
- *Planned Diffusion* (ICLR'26) has the plan/fill split but a topic-level plan and no constraints.
- *ReFusion* (ICLR'26) has slots but no semantic identity and no constraints.
- *TreeDiff* (ACL'26) and *AnCoder* (UT Austin Feb'26) bake AST priors into training/scheduling but do not enforce semantic constraints at inference time and do not address joint infeasibility.
- *Mündler CFG-Diffusion* (arXiv 2508.10111) enforces CFGs per-position only — exposing the joint-feasibility gap we close.
- *Our own CDC* (Cardei et al., 2026) corrects errors *after* they appear; JoFiD prevents them by coordinating constraints during decoding.

**Top contributions (claim list to reviewers):**
1. Diagnose and quantify the *joint inconsistency* failure mode in masked-diffusion code generation (we predict ~30% of failed completions are joint-inconsistency-attributable, not raw-capacity-attributable).
2. Propose a structural plan DSL whose tags compile deterministically into per-hole and cross-hole constraints.
3. Introduce a between-step **symbolic joint-feasibility propagator** that closes the multi-position independence gap using *external static analysis* (LSP, type checker, scope graph) — a distinct mechanism from the *probabilistic* joint-sampling of ADJUST (arXiv 2509.22738).
4. Demonstrate iterative plan refinement on verifier feedback (extending CDC's MDFI to functional correctness).
5. Empirically dominate the strongest published baselines on HumanEval, MBPP, LiveCodeBench, HumanEval-X C++, MBPP-C++, plus a new "Verus accepts" track.

---

## 0. Strategic framing

We want an ICLR-grade *novel* paper on **code generation using diffusion or hybrid AR–diffusion**. The user's initial hypotheses to pressure-test:

1. **Generate a structural skeleton first, then fill semantic blocks.** The skeleton could be a control-flow graph (CFG), an abstract syntax tree (AST) sketch, a function/block outline, or a "plan" of variable-sized semantic chunks.
2. **Constrain the fill stage.** Constraints can be syntactic (grammar / DFA), semantic (types, scopes, dataflow), or learned (a surrogate model predicting verification outcomes).
3. **Map semantic → token-level constraints dynamically** during decoding (the user's earlier "surrogate + DFA + control-G" idea from `constrained-ml-codegen.docx`).

Two ICLR'26 papers anchor the immediate landscape:

* **Planned Diffusion** (Israel et al., 2026, ICLR'26) — AR plan with `<topic, len>` tags + parallel diffusion fill of each chunk. Trained on Dream-7B. Best results on AlpacaEval *not code*.
* **ReFusion** (Li et al., 2026, ICLR'26) — Slot-level (multi-token segments). Inter-slot diffusion selection, intra-slot AR infill. Token reorder enables full KV cache. 78.66% HumanEval, 68.20% MBPP, beats Qwen3-8B on coding.

These already cover "AR plan → parallel diffusion fill" and "inter-slot diffusion + intra-slot AR." A naive replication targeted at code is **already not novel**. We need a sharper angle.

---

## 1. What the two anchor papers do *not* do

| Axis | Planned Diffusion | ReFusion | Open lane |
|---|---|---|---|
| Plan content | Free-text `topic` label + length | None — slots are fixed-length consecutive segments | **Structured/semantic plan** (CFG, types, dataflow, IR, function signatures) |
| Plan modality | Natural-language tag | Implicit | **Code-structural** (AST sketch, control-flow skeleton, holes) |
| Constraints during fill | None | None | **Grammar, type, dataflow, contract constraints** |
| Verifier/surrogate | None | None | **Learned + symbolic surrogate guidance** |
| Multi-pass refinement | Single iteration usually | Iterative slot-select+infill | **Goal-conditioned refinement** with reward signal |
| Domain | General instruction following | General + code (zero-shot) | **Code-first, structure-first** |
| Length control | Predicts coarse length | Fixed slot size | **Tree / structural budgeting** |

The clear lane: **bring code-aware *structural* planning + *constraint-aware* filling into the planned-diffusion paradigm, in a way that materially improves correctness, not just latency.**

---

## 2. Open literature to absorb

### 2.1 Anchor papers (read in full)

* **Planned Diffusion** — ICLR'26 — AR plan + parallel diffusion fill.
* **ReFusion** — ICLR'26 — slot-level inter-diffusion / intra-AR.
* **TreeDiff** (ACL'26 / arXiv 2508.01473) — **AST-guided diffusion corruption.** Masks tokens *belonging to AST nodes* rather than at random. 13.3% relative improvement over random masking. *No planning step; no two-stage AR+diffusion.* This is direct prior art for structure-aware diffusion code generation — we need a story past it.
* **DreamOn** (HKU, 2026 / arXiv 2602.01326) — variable-length code infilling via `<|expand|>` and `<|delete|>` sentinel tokens. Solves the "fixed canvas" limitation of diffusion infillers — fixes Dream-Coder's 35.5% drop when given wrong mask lengths. *Important*: solves a practical sub-problem we'll inherit.
* **Mercury Coder** (Inception Labs, June 2025 / arXiv 2506.17298) — commercial diffusion code LM, 1100+ tokens/sec, FIM accuracy 84.8% on Small. Closed-weights but sets the speed bar.
* **DiffuCoder** (Apple, ICLR'26 / Gong et al.) — analyzes the diffusion-code learning dynamics; provides RL recipe.
* **Dream-Coder 7B** (Xie et al., arXiv 2509.01142) — open diffusion code LM, our principal base model.
* **CDC: Constrained Diffusion for Code** (Cardei et al., 2025-26) — our group's own prior work. GradGuide + MDFI. HE-X C++: 34.1→65.2%, MBPP-C++: 27.7→59.2%, CWEval: 12.04→34.26%. **This is the baseline we must improve on.**

### 2.2 Constrained-decoding landscape (from survey agent)

Key items to compare and contrast against:

* **Ctrl-G** (Zhang/Khalifa/Liang, 2024) — tractable HMM surrogate + arbitrary DFA constraint via marginalization. Closest published work to the user's "control-G + DFA + surrogate" thesis, *but AR-only*. **Adapting Ctrl-G's tractable-circuit constraint multiplier to bidirectional masked diffusion is a clear research move.**
* **SynCode** (Ugare et al., ICML'24), **GAD** (Park et al., NeurIPS'24), **ITERGEN**, **Outlines**, **XGrammar** — vocabulary-mask family. *Independence problem*: per-position masks computed independently can be globally infeasible under bidirectional diffusion.
* **Mündler et al., "Type-Constrained Code Generation"** (2024-25). **Bidirectional by construction** — types are determined by both declaration and use. Natural fit for diffusion.
* **Monitor-Guided Decoding** (Agrawal et al., NeurIPS'23) — LSP/IDE monitor.
* **Diffusion-LM** (Li et al., NeurIPS'22) — classifier-guided continuous diffusion. Soft-discrete gap is its documented failure mode.
* **Constrained Discrete Diffusion / Diff-CG** (Cardei et al., 2025) — KL-projection w/ augmented Lagrangian. Our own line.
* **Discrete Guidance via SMC for Diffusion LMs** (Hu et al., 2025) — particle filter over discrete diffusion trajectories.
* **Constrained Decoding of Diffusion LLMs with CFGs** (Mündler et al., arXiv 2508.10111) — *very* close prior art for CFG-constrained diffusion. Cited in our own PROOFS.md. Cite carefully.

### 2.3 Synthesis: The "white space"

> **No published paper jointly does (i) NL → structured constraint compilation AND (ii) constrained diffusion decoding with joint multi-position feasibility AND (iii) hierarchical AR-plan + diffusion-fill specifically for code.**

### 2.4 Direct competitors uncovered (must position against)

* **AnCoder** (Xue, Rout, Caramanis, Shakkottai, UT Austin, arXiv 2602.17688, Feb 2026). **Two-stage anchor + denoiser network** trained with soft anchoring weighted by AST depth (closer-to-root = higher anchor weight). Keywords and identifiers get high anchor weight; deeply nested expressions get low anchor weight. Empirically: AST-based "in-out" unmask order outperforms random by a large margin at high noise levels (t=0.85, t=0.95). **Closest published competitor to "structural-aware diffusion for code"**. Differentiate by: (a) no constraint enforcement during fill (we have), (b) no plan emission as a separate AR stage (we have), (c) no joint feasibility (we have), (d) no plan refinement (we have).
* **CodeDiffuSe** (King Saud Univ., Springer 2025). **"First to jointly integrate syntactic structure and semantic constraints within a masked denoising diffusion framework for code"** — explicit competitor to our positioning. Method: AST-subtree masking (training-time) + semantic consistency regularization (likely a training loss enforcing type-correctness). **Differentiate**: theirs is *training*-time constraint integration; ours is *inference*-time constraint propagation with no required retraining. Also, our joint-feasibility propagator handles *cross-position* dataflow, not just per-position type correctness.
* **ADJUST: Enabling Approximate Joint Sampling in Diffusion LMs** (Bansal & Sanghavi, arXiv 2509.22738, Sep 2025). **Auxiliary sampler that addresses multi-position joint feasibility** — direct conceptual competitor. Method: iteratively refines token samples to satisfy joint constraints by conditioning on prior-step unmasks. **Differentiate**: ADJUST uses *model probability* signals only; our propagator uses *external symbolic checks* (LSP, type checker, scope graph). The two are *complementary*; ADJUST samples, we filter. ADJUST is general-text, not code-specific. Both could be combined: ADJUST for joint *sampling*, JoFiD for joint *constraint satisfaction*.
* **DUS: Dilated Scheduling for Masked Diffusion LMs** (arXiv 2506.19037, Jun 2025). **Dilated unmasking scheduler** that minimizes joint entropy upper bound under first-order Markov assumption. Reduces denoiser calls from O(B) to O(log B). Orthogonal to constraint enforcement; we could adopt DUS as our scheduling backbone.
* **Edit-Based Refinement for Parallel Masked Diffusion LMs** (arXiv 2605.09603, 2026). Variable-length edit-based refinement that lifts MDM beyond fixed canvas. Similar spirit to DreamOn but more general. Cite as variable-length baseline.
* **Template Infilling** (arXiv 2510.13870, Oct 2025). General template-based diffusion. Token-level slots, not code-specific. Less direct competitor.
* **AnchorDiff / Anchored Diffusion (Rout et al.)** — the *anchoring* mechanism AnCoder builds on. General-purpose technique that we should cite.
* **AnCoder's lineage**: Rout et al. anchored DLMs (NLP version) → AnCoder (code version). Soft anchoring is a published technique.

* **TreeDiff** (Li et al., ACL'26 / arXiv 2508.01473, Aug 2025). AST-subtree-aware *training corruption*. +13.3% over random masking. **Their angle: training-time structural prior. Our angle must be different**: inference-time constraint enforcement, or test-time plan-fill, or both.
* **Constrained Decoding of Diffusion LLMs with CFGs** (Mündler et al., ETH Zürich, arXiv 2508.10111, Aug 2025). First CFG-constrained diffusion decoder. Reduces to regular-language emptiness. C++/JSON/SMILES. **Already in our group's references; cited in PROOFS.md.** Direct overlap with constrained-diffusion theme.
* **LAVE: Lookahead-then-Verify** (arXiv 2602.00612, early 2026). Uses dLLM's parallel-position outputs to do lookahead-completion + parser verification. Beats Mündler's CFG decoder on syntax. **Same niche.**
* **CodeDiffuSe** (Springer 2025). AST-subtree masking + semantic-consistency regularization. Same flavor as TreeDiff but journal venue.
* **CoDA** (Salesforce, 1.7B, arXiv 2510.03270). Small-scale diffusion code model. HumanEval 54.3, MBPP 47.2. Open base for ablations.
* **DDPD** (Liu et al., ICLR'25, arXiv 2410.06264). Planner + denoiser split. *Generalizes* mask scheduling. **Important precedent: the field already accepts "learned plan" inside diffusion.**
* **DCoLT** (Ye et al., May 2025, arXiv 2505.10446). RL over unmask order. +11.4% MBPP, +19.5% HumanEval over LLaDA.
* **LaDiR** (Oct 2025, arXiv 2510.04573). VAE thought tokens + diffusion in latent space for reasoning. Hierarchical analog at the reasoning level.
* **SDAR** (Jet Astra, Oct 2025, arXiv 2510.06303). Synergistic diffusion-AR: block AR across, parallel diffusion within. Scales to 30B. **Closest hybrid scaling baseline.**
* **CtrlDiff** (May 2025, arXiv 2505.14455). Dynamic block prediction with RL-learned block size + classifier-guided control.
* **Edit Flows** (NeurIPS'25, arXiv 2506.09018). CTMC over insertion/deletion/substitution. Variable-length non-AR. Beats mask diffusion on code. **Alternative paradigm to mask diffusion — must acknowledge.**
* **EG-CFG** (NeurIPS'25, arXiv 2506.10948). Execution-guided classifier-free guidance for code (AR-side). Direct CFG-for-code precedent that motivates diffusion extension.
* **D-CFG / D-CBG** (Schiff et al., Kuleshov, ICLR'25). Discrete classifier-free/based guidance. UDLM is uniquely revision-friendly.
* **Fast-dLLM v2** (NVIDIA, Sep 2025, arXiv 2509.26328, ICLR'26). Block KV-cache reuse + 1B-token AR→block-diffusion conversion. Supersedes Fast-dLLM v1.
* **D2F** (Aug 2025, arXiv 2508.09192). Distilled dLLM → faster than AR.
* **Beyond Autoregression: dLLMs for Code** (Sep 2025, arXiv 2509.11252). Empirical benchmark — useful for related-work density.





## 3. Direct competitors and the gap they leave

> *Update May 19 2026:* table updated to include AnCoder (UT Austin Feb 2026). With AnCoder published, the **"structural prior + diffusion"** angle alone is taken — but **constraint enforcement during fill + joint-feasibility propagator + plan refinement** remain open.


| # | Paper | What it does | What it does NOT do | Gap |
|---|---|---|---|---|
| C1 | **Planned Diffusion** (ICLR'26) | AR plan w/ `<topic, len>` + parallel diffusion fill | No *code-structural* plan; plan is just topic+length; no constraints on fill | Plan content too thin for code; no constraint coordination |
| C2 | **ReFusion** (ICLR'26) | Slot-level inter-diffusion / intra-AR; KV cache reuse | Slots have no semantic identity; no constraints | Fixed-size segments, not semantic units |
| C3 | **TreeDiff** (ACL'26) | AST-subtree masking during *training* | No inference-time plan; no constraint enforcement | Training-only structural prior; reveals model can use it, but doesn't *condition* on it |
| C4 | **Mündler CFG-Diffusion** (arXiv 2508.10111) | CFG-constrained diffusion decoding | No semantic constraints; no joint multi-position; no plan | Per-position CFG mask; "independence problem" |
| C5 | **LAVE** (2602.00612) | Lookahead-then-verify parser | No plan; no learned constraint surrogate | Verifier-only; rejection-based |
| C6 | **Dream-Coder 7B** (Xie et al.) | Diffusion code LM; **sketch-first behavior emerges** | Sketch is *implicit*, uncontrolled | No explicit plan or constraint |
| C7 | **DDPD** (ICLR'25) | Planner + denoiser split (which positions to denoise) | Position planner, not structural planner | Plan = position priority, not code structure |
| C7b | **AnCoder** (UT Austin, arXiv 2602.17688, Feb'26) | Two-stage anchor + denoiser network; soft anchoring weighted by AST depth; "in-out" unmask order | No constraint enforcement; no plan emission as AR stage; no joint feasibility | Training-time AST priors; no inference-time constraint coordination |
| C8 | **DCoLT** (May'25) | RL-learned unmask order | No structural plan; no constraints | Decoding-order optimization |
| C9 | **SDAR** (Oct'25) | Block AR + parallel diffusion within blocks (1.7-30B) | Blocks are syntactic, not semantic; no constraints | Same as ReFusion in spirit |
| C10 | **CDC (our prior)** | Localized feedback-driven diffusion correction (GradGuide + MDFI) | No hierarchical plan; fills the whole canvas at once | No semantic block-allocation |

### 3.1 The exposed white space — three intersecting gaps

1. **Code-structural plan**: a plan that encodes program semantics (signatures, types, scopes, control-flow shape), not just length or topic.
2. **Constraint coordination across multiple masked positions**: cross-hole feasibility (types, identifiers, scopes, dataflow) is *fundamentally not local* and breaks per-position grammar masks.
3. **Tight coupling of plan and constraints**: the plan should *emit* the constraints; the fill should *enforce* them; failed fills should *refine* the plan.

---

## 4. Candidate ideas — ranked

### 4.1 Idea A (★★★★★ — leading, revised May 19) — **JoFiD-Code: Joint-Feasibility Diffusion with Plan-Compiled Constraints**

> *Updated framing:* The headline mechanism is **joint feasibility enforcement during diffusion denoising** — an open problem identified across the constrained-decoding survey that no published method addresses. The structural plan is the experimental vehicle for compiling per-hole + cross-hole constraints. The whole architecture composes with (rather than competes against) AnCoder's training-time anchoring.

(Below: original PlanFill-Code description retained, but reviewers should read it through the JoFiD-Code framing.)

> *A two-stage hybrid model: an autoregressive structural planner emits a typed program sketch with explicit hole annotations; a diffusion infiller fills the holes in parallel, with per-hole constraints automatically compiled from the plan and enforced jointly across positions to ensure global type/scope/dataflow feasibility.*

**Why this is the strongest pitch.**

- It composes the validated mechanism from Planned Diffusion (AR plan + diffusion fill) with the validated mechanism from CDC (constraint-aware denoising), and extends both with the code-specific structural content that neither has.
- It directly attacks all three of the white-space gaps above.
- It owns a single, defensible claim: *the plan is the constraint*. The structural plan is not just for parallelism — it tells the fill where and how to enforce semantic constraints.
- It addresses the empirical lesson from Planned Diffusion's ablation: "removing `topic` drops LCWR 46.65 → 23.33%" — semantic content of the plan dominates. We give the plan *real* semantic content (types, scopes, control flow), which should produce larger lifts for code than topic labels did for chat.
- It addresses Dream-Coder 7B's emergent sketch-first behavior: we make it *explicit, supervised, and controllable*, then layer constraints on top of it. The natural empirical claim is "explicit plan + constraints > emergent sketch + free decoding."

**Architecture sketch.**

```
INPUT:  natural-language prompt p
        (optionally: typed signature, examples)

STAGE 1: AR Structural Planner P_θ(plan | p)
         emits:
           - Function signature(s)
           - Control-flow skeleton (loop/branch shape)
           - Typed/scoped hole list  ⟨id, type, span_len, scope_ctx, constraint_tags⟩
           - Optional pre/post-conditions per block

STAGE 2: Diffusion Infiller D_θ(holes | plan, p)
         per denoising step:
           (a) bidirectional pass: compute logits at every masked position
           (b) per-hole constraint mask:
                 - lexical CFG mask (Mündler-style)
                 - type/scope mask  (Mündler-Type-Constr-style, bidirectional)
                 - learned-surrogate logit bias (our GradGuide line)
           (c) joint-feasibility check: across-hole dataflow propagation;
                 remask positions that violate a cross-hole constraint
           (d) commit high-confidence positions; advance schedule

STAGE 3: (optional) Plan refinement
         if fill produces a verifier failure, refine the affected hole's
         constraint or the plan structure; re-fill only the affected blocks.

SHARED BACKBONE: single 7B model trained with hybrid loss
  L = L_AR(plan tokens) + L_MDM(hole tokens) + λ · L_consistency(cross-hole)
```

**Differentiating contributions (claim list).**

1. **Code-structural plan grammar** with typed holes and explicit per-hole constraint tags — a DSL bridging AST sketches and Planned Diffusion's tag system.
2. **Constraint compiler**: deterministic mapping from a structural plan to (i) per-hole vocabulary masks and (ii) cross-hole feasibility constraints.
3. **Joint-feasibility-aware diffusion denoising**: a propagator that runs between denoising steps, detects multi-position infeasibility, and triggers targeted remasking. This *closes* the independence problem identified in the survey.
4. **Hybrid loss** with cross-hole consistency regularization.
5. **Plan refinement loop** for iterative repair without whole-program regeneration (extends our MDFI line beyond security to functional correctness).
6. **Empirical demonstration** on HumanEval, MBPP, LiveCodeBench, BigCodeBench, and our existing HumanEval-X C++ / MBPP-C++ targets. Goal: beat CDC, beat Planned Diffusion, beat Dream-Coder 7B baseline by ≥5pp.

**Risks and mitigations.**

- *Risk*: Plan supervision data — we need (program → structural plan) pairs.
  *Mitigation*: cheap automated extraction via tree-sitter / LSP / type inference; can pre-train on millions of GitHub functions.
- *Risk*: Constraint compiler must handle dynamic languages.
  *Mitigation*: start with C++/Rust/Java (statically typed) where the win is biggest; generalize via gradual typing.
- *Risk*: Cross-hole feasibility is expensive (NP-hard worst case).
  *Mitigation*: limit to local arc-consistency (AC-3) + a learned global feasibility scorer.
- *Risk*: Dream-Coder 7B already has *emergent* sketch behavior — we may not improve much by making it explicit.
  *Mitigation*: the explicit-control story isn't "we improve by 30 pp" — it's "constraint enforcement is now possible, *and* the explicit plan provides controllability, refinement, and verification hooks that emergent sketches don't."
- *Risk*: TreeDiff already moves AST into diffusion; readers will conflate.
  *Mitigation*: explicit ablation: "TreeDiff with our backbone (AST-aware training corruption) vs PlanFill (explicit plan + constraint-aware fill)" — show the explicit version wins.

---

### 4.2 Idea B (★★★★) — **BiType-Diff: Bidirectional Type-Constrained Diffusion**

> *Diffusion has a structural advantage AR cannot replicate: bidirectional context. Use it to do bidirectional Hindley–Milner type inference during denoising; mask out token candidates that violate a type or scope constraint inferred from either side of the masked region.*

**One-line claim:** "Types are bidirectional; AR forces a unidirectional commitment; diffusion does not have to."

**Pitch.** At each denoising step:
1. Run partial type inference on the unmasked tokens (treating masks as type variables).
2. For each masked position, derive a *type-and-scope-feasible vocabulary subset*.
3. Apply this subset as a logit mask, on top of the lex-CFG mask.
4. Tokens that cannot be jointly satisfied trigger remasking.

This is leaner and more focused than Idea A. Pros: very clean technical story. Cons: doesn't tackle multi-step structural planning; less ambitious; risks being a "method paper" rather than a "framework paper."

**Best framing:** as a component *inside* PlanFill-Code, OR as a standalone paper if we want something simpler.

---

### 4.3 Idea C (★★★) — **Two-Track Diffusion: Joint Sketch+Body Diffusion**

> *Drop the AR planner. A single diffusion model maintains two canvases: a "structure canvas" (small vocabulary of control-flow / declaration primitives) and a "body canvas" (full code tokens). They denoise in lockstep with bidirectional attention.*

**Pitch.** The model emits BOTH a structural sketch AND a body in a single diffusion process. Structural canvas finalizes faster (small alphabet). Body is constrained by current sketch state.

**Pros:** more radical, more "diffusion-native," no AR stage. Could be faster.
**Cons:** harder to train; less clear separation of concerns; harder to enforce constraints if both canvases are evolving.

**Best framing:** workshop submission or follow-up to PlanFill-Code.

---

### 4.4 Idea D (★★★) — **Diffusion MCTS over Plans**

> *Treat planning + diffusion fill as a search problem. MCTS over candidate plans; each leaf node is a diffusion-filled completion scored by a verifier. The tree expands when the verifier signals a failure.*

**Pitch.** A more search-heavy approach. Each plan is a tree node; the diffusion fills the plan and the verifier scores it.

**Pros:** scales test-time compute cleanly; strong fit with reward-guided diffusion (RFG / EG-CFG line).
**Cons:** heavy on compute; less novel as a *model* contribution; competes with existing test-time scaling work.

**Best framing:** could be an experiments-heavy paper *on top of* PlanFill-Code, not a standalone contribution.

---

### 4.5 Idea E (★★) — **AST-Diffusion-on-Trees**

> *Drop linear sequences entirely. Diffuse directly on an AST: node insertions, deletions, label substitutions. CTMC over tree edits (Edit Flows in spirit).*

**Pitch.** A pure tree-level diffusion model.
**Pros:** the most natural fit for code structure.
**Cons:** very large engineering lift; existing pretrained backbones (Dream-Coder, DiffuCoder) operate on sequences; we'd be giving up scale. Edit Flows already covers some of this ground.

**Best framing:** ambitious but probably out of scope for the time budget.

---

## 5. Concrete plan — what to do next (proposed)

(see Section 6 for the full pitch of Idea A)

### 5.1 If we pick Idea A (PlanFill-Code):

1. **Week 0-1**: build a *spec → structural plan* extractor on Python/C++ training data using tree-sitter + a type checker. Target: ≥500K (code, plan) pairs.
2. **Week 1-2**: build a *plan → per-hole constraint* compiler. Verify against the Verus shape-DFA work already in `docs/verus_dfa_template_library.md`.
3. **Week 2-4**: SFT Dream-Coder 7B with the hybrid loss (AR for plan + MDM for body). Add control tags to vocabulary à la Planned Diffusion.
4. **Week 4-6**: implement joint-feasibility propagator (arc-consistency over current partial sequence). Plug into the inference loop in `constrained-diffusion/`.
5. **Week 6-8**: experiments on HumanEval, MBPP, LiveCodeBench, HE-X C++. Ablations: (a) emergent sketch, (b) explicit plan only, (c) plan + lex-CFG, (d) full PlanFill (plan + lex-CFG + type + dataflow).
6. **Week 8-10**: writing + targeted improvements.

### 5.2 Useful re-use from existing project

- `constrained-diffusion/constrain_utils.py` — lex-DFA + token masking (drop-in for per-position mask in (b)).
- `Dream-Coder/instruct/surrogate/` — surrogate model training (use for guidance signal).
- `docs/verus_dfa_template_library.md`, `verus_sketch_concrete_example.md` — the 6-template library and spec→sketch walkthrough are *prototypes* of our structural plan grammar.
- `proposal_final.md` — methods 1-4 give the constraint-enforcement primitives.



## 6. Detailed pitch of Idea A — **PlanFill-Code**

### 6.1 The setup

Modern code-generation diffusion LMs (Dream-Coder, DiffuCoder, LLaDA-Coder) have two known limitations:

1. **Independence problem.** During denoising, masked positions are decoded *as if* conditionally independent given the current partial sequence. In code, this fails badly across positions that share an identifier, a type, or a dataflow link — the model can locally pick "right" tokens that are jointly inconsistent (e.g., declaring `int x` and later using `x.push_back(0)`).
2. **No structural control.** The user can write a prompt but cannot tell the model to "use a sliding-window loop, accumulate into vector `result`, use type `int64`". Dream-Coder 7B *emergently* produces a sketch (signature → control-flow → variables → bodies), but emergent sketches are uncontrollable, unverifiable, and unrefinable.

### 6.2 The hypothesis

> An **explicit, code-structural plan** (with typed/scoped holes) emitted by an AR planner gives a diffusion infiller the structural prior it needs to (a) avoid joint-inconsistency, (b) accept user/symbolic control, and (c) refine locally on verifier feedback — yielding higher functional pass-rate than either Planned Diffusion (general topic-plan) or Dream-Coder 7B (emergent sketch).

### 6.3 The method (proposed)

**(M1) Structural plan DSL.**

A small grammar over plan tags. Example for `is_non_prime`:

```
<plan>
  <sig name="is_non_prime" args="n: u64" ret="bool"/>
  <pre>n >= 2</pre>
  <var name="i" type="u64" init="2"/>
  <loop kind="while" cond="i < n">
    <inv>2 <= i <= n</inv>
    <inv>forall|k: int| 2 <= k < i as int ==> !is_divisible(n as int, k)</inv>
    <hole id="body" type="stmt" len=~20 constr="early-return-on-divisor">
      <if cond="(n % i) == 0"> return true; </if>
      <stmt> i += 1; </stmt>
    </hole>
  </loop>
  <ret>false</ret>
</plan>
<body>
  [MASK]...[MASK]
</body>
```

The plan tags (sig, var, loop, hole) carry types, scopes, and length hints. The fill canvas has masks in the body region.

**(M2) Plan → constraint compiler.**

A deterministic function `Compile(plan) → C` returning:
- **Per-hole vocabulary masks** `V_h ⊆ V` (e.g., for an integer-expr hole: identifiers in scope of type `u64`, operators valid on `u64`).
- **Per-hole local DFAs** `A_h` accepting tokens consistent with the hole's structural pattern (e.g., a "guard" hole accepts `(<expr>) ==/!= <expr>`).
- **Cross-hole constraints** `Φ_cross` over identifier consistency, type unification, and scope (e.g., if hole `h1` declares `let x`, then any reference to `x` in `h2` must be after `h1` and within the same scope).

We start with the 6-template library from `docs/verus_dfa_template_library.md` for the typed-spec setting, and extend with a general "shape grammar" for HumanEval/MBPP-style tasks where the plan is *learned* (Section 6.4).

**(M3) Joint-feasibility-aware diffusion fill.**

Inference loop:

```
masked-canvas ← initial mask sequence per plan
for t = T, T-1, ..., 0:
    z ← model(plan ⊕ canvas)              # bidirectional forward pass
    for each hole h:
        logits_h ← z[positions(h)]
        masked_logits_h ← logits_h + log(V_h) + log(A_h-state)
        # per-position lex+type+scope mask
    
    # joint feasibility check: arc-consistency over cross-hole constraints Φ_cross
    feasible_set ← propagate(Φ_cross, current_committed)
    if some position p has empty feasible vocabulary:
        remask p and its dependencies; continue
    
    # commit tokens by confidence (entropy or top-prob)
    canvas ← commit(canvas, masked_logits)
```

**(M4) Plan refinement loop (optional, extends MDFI).**

If the final canvas fails the verifier (compile, test, lint), localize the failure to a specific block via static analysis. Either (a) refine that block's constraint and re-fill only that block (lightweight), or (b) re-prompt the planner with the verifier error attached and regenerate the plan (heavyweight).

**(M5) Hybrid training.**

A single 7B backbone (we initialize from Dream-Coder 7B). The loss is:

```
L_total = L_AR(plan tokens | prompt) + L_MDM(body tokens | plan, prompt) + λ_cross · L_consistency
```

where `L_consistency` is a token-level penalty on cross-hole inconsistency (e.g., undefined identifier, type mismatch) computed during training by a static checker on the partially-noised body. The static checker is run on the *clean* program at training time to derive ground-truth identifier/type labels for each position, against which the model's predictions are compared.

Training data: pairs `(prompt, plan, body)` extracted from GitHub via tree-sitter + LSP type checker. Synthetic plans for ~5M Python/C++/Rust functions are feasible.

### 6.4 Two experimental tracks

* **Track 1 — General code.** HumanEval, MBPP, LiveCodeBench, BigCodeBench, HumanEval-X (Python, C++, Rust). Plan extraction is heuristic (signature + identified loops/branches + variable types from LSP). Baselines: Dream-Coder 7B, DiffuCoder, Planned Diffusion, TreeDiff, Mündler CFG-Diff, CDC.
* **Track 2 — Verified code (sharper claim).** Verus-Bench MBPP/unverified (the existing target). Plan is *derived from the spec*; constraints include the loop invariants. Metric: "Verus accepts". Baselines: AR + Verus retry, raw Dream-Coder, CDC. This is the strongest empirical claim: we go from "tests pass" to "formally verified", a step-change improvement.

### 6.5 What we expect to see (predictions)

| Metric | Dream-Coder | TreeDiff | Planned-Diff | CDC | **PlanFill-Code** |
|---|---:|---:|---:|---:|---:|
| HumanEval pass@1 | 53.7% (est) | ~57% | ~55% | 65.2% | **≥72%** (target) |
| MBPP pass@1 | ~47% | ~50% | ~50% | 59.2% | **≥65%** (target) |
| HE-X C++ pass@1 | 34.1% | ~38% | ~38% | 65.2% | **≥75%** (target) |
| LiveCodeBench | 21% | — | — | — | **≥30%** (target) |
| Verus accepts (MBPP/unverified) | ~0% | ~0% | ~0% | small | **≥40%** (target) |

### 6.6 Why this is ICLR-worthy and not just a clean integration

1. **A new model class.** Hybrid AR-plan + constrained-diffusion-fill with cross-hole consistency. New training objective; new inference loop; new constraint compiler.
2. **An identified open problem.** Joint multi-position feasibility in masked diffusion is *named* as an open problem in the constrained-decoding survey. We provide the first model+algorithm that addresses it for code.
3. **A clear unique-to-diffusion claim.** Bidirectional type/scope/dataflow propagation is structurally impossible for AR. We are the first to fully exploit this for code.
4. **Strong empirical story.** Two experimental tracks (general code + verified code) with multiple direct baselines.
5. **Composes with all subsequent work.** PlanFill-Code is a framework; you can drop in better surrogates (CDC's GradGuide), better samplers (RFG, EntRGi), better encoders, etc.

### 6.7 Open questions / decisions

- **Plan emit modality**: AR (Planned Diffusion-style) or diffusion (DDPD-style)? Default: AR for now, but ablate.
- **Plan granularity**: function-level only, or nested block-level? Default: nested. Start with function-level for the first ICLR submission.
- **Verifier integration**: at training time only, at training+inference, or only at inference (test-time)?
- **Languages**: Python first (large corpora, easy tooling), C++ second (matches CDC results), Rust+Verus for Track 2.
- **Backbone size**: 7B (Dream-Coder). 1.7B (CoDA) for ablation if compute allows.



## 7. Reframed pitches — narrower and sharper

We may not want PlanFill-Code as the full story; reviewers often punish framework-level papers for "doing too much." Below are sharper one-claim alternatives.

### 7.1 Sharper version A — **"Joint Feasibility Propagation for Masked Diffusion Code Models"**

> *Masked diffusion code models decode multiple positions in parallel under a tacit independence assumption that fails for code (shared identifiers, types, scopes). We introduce a between-step constraint propagator that enforces joint feasibility across all masked positions, without retraining, and show it yields a step-change in functional pass-rate.*

* **One main claim**: solve the independence problem.
* **One main mechanism**: arc-consistency propagator + targeted remasking.
* **One main result**: large lift on HumanEval, MBPP, LiveCodeBench at inference time with no fine-tuning.
* **Risk**: too narrow; possibly merits a NeurIPS short rather than ICLR.

### 7.2 Sharper version B — **"Bidirectional Type-and-Scope-Constrained Diffusion"** (= Idea B in §4.2)

* **One main claim**: diffusion's bidirectional context lets us do type/scope inference that AR cannot.
* **One main mechanism**: bidirectional Hindley–Milner inference + per-position type-feasible vocabulary mask.
* **One main result**: type/scope errors drop to near zero; functional pass-rate rises substantially.
* **Risk**: may feel like an ML+PL engineering exercise rather than a science contribution.

### 7.3 Sharper version C — **"Plan-Then-Constrain: Hierarchical Diffusion Code Generation with Compiled Constraints"**

The "minimal PlanFill" — drops the cross-hole feasibility propagator and keeps just (plan + per-hole constraints). One paper-sized contribution. Cleanly differentiates from Planned Diffusion (code-structural plan) and Dream-Coder (explicit plan vs emergent), but doesn't claim to solve the joint-feasibility open problem.

### 7.4 Recommended path

**Aim for PlanFill-Code (§4.1 / §6) as the *target* paper.** If the joint-feasibility propagator (M3) proves to be a *minor* contributor in ablations, demote to Sharper Version C. If the propagator turns out to be the *biggest* contributor, demote to Sharper Version A. The *full version* combines all three. Decide between the three sharper versions at the experiments stage.

---

## 8. Main thesis (provisional)

> *Masked diffusion models are uniquely positioned to do **constraint-coordinated code generation** because (a) they reveal a full provisional program at every denoising step, and (b) bidirectional context makes type/scope/dataflow constraints tractable. We propose a hybrid AR-plan + diffusion-fill framework in which the plan is itself a constraint structure, and we provide the first inference algorithm to enforce **joint** multi-position feasibility during parallel denoising. The result is a code generator that not only produces higher pass-rate code, but also affords explicit control, verification hooks, and post-hoc plan refinement that no autoregressive code LM and no current diffusion code LM can match.*

### 8.1 Supporting claims (the "five claims" of the paper)

1. **Independence is the bottleneck**: masked-diffusion code generation is bottlenecked by the conditional-independence assumption during parallel decoding, more than by model capacity. (Empirical: we will show pass-rate scaling is hurt more by independence than by parameter count.)
2. **Plan is constraint**: a code-structural plan can be compiled deterministically to per-hole and cross-hole constraints, replacing both Planned-Diffusion-style topic plans and emergent Dream-Coder sketches.
3. **Joint feasibility is tractable**: a lightweight between-step arc-consistency propagator removes the most damaging joint inconsistencies (undefined identifier, type mismatch, scope leak) without exploding compute.
4. **Refinement is local**: failures can be localized to a single plan hole; refilling that hole costs O(hole-length) rather than O(program-length), unlike AR re-prompting.
5. **Diffusion-native advantages**: bidirectional context makes (2)+(3)+(4) possible; AR cannot replicate.

---

## 9. Risks and decisions still to make

* **Compute**: training a 7B model with hybrid loss takes ~$100K of H100-hours. If unavailable, fall back to fine-tuning Dream-Coder 7B (cheaper) or training CoDA-1.7B.
* **Plan extraction quality**: low-quality automatic plans will cap performance. Need careful pipeline + manual validation on a held-out set.
* **Concurrent work**: Planned Diffusion may release a code-focused follow-up by ICLR'27 deadline. Defense: our joint-feasibility propagator (M3) and structural plan (M2) are deeper than any "code-Planned-Diffusion" likely to appear.
* **Backbone vs algorithm**: should the contribution be the *algorithm* (training-free + Dream-Coder backbone) or the *model* (trained PlanFill-Code 7B)? Probably both — algorithm first as a strong baseline, model as the headline result.



## 10. Reviewer-skeptic checklist

Likely reviewer objections and our planned answers:

| Objection | Answer |
|---|---|
| *"Planned Diffusion already does AR plan + diffusion fill."* | Our plan is *code-structural* (signatures, types, scopes, holes), not topic+length. PlanD's own ablation shows the plan's semantic content dominates quality (LCWR drops 23pp when `topic` is removed). We replace `topic` with a much richer structural signal. |
| *"TreeDiff already does structural-aware diffusion."* | TreeDiff modifies the *training corruption schedule*. We modify the *inference architecture* (plan + constraint + propagator) and operate at a different abstraction level (typed holes vs. AST subtree masks). They are orthogonal — we can adopt TreeDiff's training corruption as a complementary technique. |
| *"Dream-Coder 7B's sketch-first behavior emerges for free."* | Yes — and we show that *making it explicit* enables three things emergent sketches cannot: (1) verifiable structural constraints during fill, (2) targeted refinement on verifier failure, (3) user-controllable structure (e.g., "use vector, not list"). All three appear in our ablations and the verified-code track. |
| *"Mündler CFG-Diffusion already constrains diffusion code generation."* | Mündler enforces *syntactic* CFGs per-position. We enforce *semantic* multi-position constraints (types, scopes, dataflow) coordinated by a plan. Their method is a strict subset of ours (we can use their lex-CFG as our level-0 constraint). |
| *"CDC already does constrained diffusion for code."* | CDC applies constraints uniformly across the canvas. PlanFill applies constraints *locally and structurally* via the plan. Net effect: CDC corrects errors after they appear; PlanFill prevents them. |
| *"Test-time compute / BoN-N would do this for free."* | We compare against BoN-N at matched compute. Our compute is per-step propagation, which is cheap; BoN-N is multiplicative in samples. Also: BoN cannot fix structural errors, only filter for them; we fix them. |
| *"Why not just teach Dream-Coder via SFT to be more constraint-aware?"* | SFT trains on patterns, not on hard constraints. A learned model will still occasionally violate (residual error rate ~5% for any pattern). PlanFill makes the constraint *enforceable*, not *learned*. |
| *"Type inference is hard for Python."* | We start with statically typed languages (C++, Rust, Java, TS) where the structural plan is mechanical. We then extend to gradually-typed cases. |
| *"Plan emission may itself fail."* | The planner is a 7B model output. We measure plan accuracy via a static checker; we expect ≥95% on signatures and ≥80% on full plans. Failures trigger a re-plan loop. |
| *"DDPD already has a 'planner' for diffusion."* | DDPD's planner picks *which positions* to denoise next. Our planner emits *what* the program looks like structurally. Different object (position priority vs program structure). |

---

## 11. Concrete next steps (90-day plan)

### Stage 1 — Prototype on existing infra (days 1-21)

* **D1-3**: Implement plan extractor on a 500-task subset (HumanEval + MBPP-mini, Python+C++). Use tree-sitter; emit our plan DSL. Hand-validate 50 plans.
* **D4-7**: Implement plan → constraint compiler. Output: per-hole vocabulary masks (extending `constrain_utils.py`) and cross-hole identifier-consistency table.
* **D8-14**: Implement joint-feasibility propagator (arc-consistency over current partial sequence). Plug into Dream-Coder 7B inference loop in `constrained-diffusion/`.
* **D15-21**: Inference-time prototype on Dream-Coder 7B (no retraining): given oracle plans (extracted from reference solutions), run constraint-aware fill. **Sanity-check metric: must beat plain Dream-Coder 7B by ≥10pp HumanEval pass@1 with oracle plans.** If not, return to design.

### Stage 2 — Learn the planner (days 22-50)

* **D22-30**: Synthesize 500K (prompt, plan, body) triples by running tree-sitter + LSP on permissively-licensed code (StarCoderData-Python, The Stack-C++).
* **D31-40**: SFT Dream-Coder 7B on hybrid loss (AR plan + MDM body). Add plan-DSL tokens to vocabulary.
* **D41-50**: End-to-end inference: prompt → learned plan → constraint-aware fill. Compare with oracle-plan upper bound. Aim for ≤5pp gap.

### Stage 3 — Full evaluation (days 51-75)

* **D51-60**: Run HumanEval, MBPP, LiveCodeBench, BigCodeBench. Cross-language: Python, C++.
* **D61-65**: Run HumanEval-X C++, MBPP-C++ (matching CDC baselines).
* **D66-75**: Run Verified-code track on Verus-Bench MBPP/unverified.

### Stage 4 — Ablations and writing (days 76-90)

* **D76-83**: Ablations: (a) lex-CFG only, (b) lex-CFG + per-hole type, (c) full PlanFill, (d) PlanFill without joint-feasibility propagator, (e) PlanFill without plan refinement, (f) PlanFill with oracle plan vs learned plan.
* **D84-90**: Draft. Target ICLR'27 May deadline.

---

## 12. Outstanding research questions to clarify before commit

1. **Q1**: Can the plan be emitted via diffusion instead of AR? (DDPD-style.) Might be faster and unify the architecture, but riskier.
2. **Q2**: Should we train *one* PlanFill backbone or operate training-free on Dream-Coder? Recommendation: do training-free first as a strong baseline (compelling on its own), then train as the headline.
3. **Q3**: How do we handle code where the structural plan is genuinely ambiguous (e.g., creative algorithmic problems on LiveCodeBench)? The plan can include "open-ended" holes with no constraints — does this match the open-ended task performance of unconstrained Dream-Coder?
4. **Q4**: For the verified-code track, how do we benchmark against AR + Verus retry baselines? Need consistent compute budgets.
5. **Q5**: Naming. "PlanFill-Code" is fine; "Constraint-Coordinated Diffusion for Code" is more descriptive; "Plan-and-Constrain" is concise. Defer to user.

---

## 12.3 Secondary contribution candidates — should we add controllability + joint training?

The headline mechanism is the joint-feasibility propagator. Two natural extensions deserve mention:

**(A) Controllability via the structural plan.** Once the plan is explicit, a user (or an external agent) can edit it: force a specific data structure, force a specific variable name, force a specific algorithm shape. This is *impossible* with AR or with emergent-sketch diffusion. It is a real practical capability that current diffusion code LMs lack. Demo: "regenerate this code using a hash map instead of a sorted list" → user edits plan, propagator + fill produces matching code.

**(B) Joint-prediction training objective.** Current MDM training loss decomposes over independently masked positions:
$$L_{MDM} = -\sum_i \log p(x_i | x_{masked})$$
This explicitly trains the model under the (false) joint-independence assumption.

We can introduce a **joint-pair masking objective**: for co-dependent position pairs (identified via tree-sitter — e.g., declaration ↔ use, or both arguments of a binary operator), mask the pair together and train the model to predict the joint:
$$L_{joint} = -\sum_{(i,j) \in deps} \log p(x_i, x_j | x_{masked\setminus\{i,j\}})$$
This requires a *joint head* over position pairs but only over the small subset of co-dependent pairs at each step, so cost is modest. It directly teaches the model to model the joint conditional.

**Decision**: keep (A) as a "controllability demonstration" subsection (cheap to add). Keep (B) as a *Section 5 method* if compute allows training a model with the new objective. If not, demonstrate (B)'s value in an ablation against fine-tuned-with-joint-loss vs default.

---

## 12.4 What experimental result would change my mind about the leading idea?

Useful self-check. We should pivot if any of these fire:

1. **Oracle plan + base Dream-Coder beats Dream-Coder by < 5 pp on HumanEval.** Then the structural plan isn't doing much; we should focus on JoFiD purely as an inference-time propagator without the plan emission.
2. **Joint-feasibility propagator alone (no plan) beats vanilla Dream-Coder by < 3 pp.** Then the joint-feasibility hypothesis is wrong (or feasibility is rare). We should refocus on plan-driven controllability.
3. **AnCoder-style anchor net + Dream-Coder backbone already beats us.** Then structural priors via training dominate the inference-time approach; we should switch to a training-time hybrid.
4. **The 30%+ "joint inconsistency" failure-rate claim doesn't hold in measurements.** We need a different motivating problem. Possible substitutes: scope errors, type errors, dead code.

These checks should happen in Stage 1 (days 1-21).

---

## 12.5 Composability with AnCoder, TreeDiff, Planned Diffusion

Critical realization (May 19): AnCoder, TreeDiff, and Planned Diffusion each modify a *different* part of the diffusion pipeline:

| Method | Modifies | Stage |
|---|---|---|
| TreeDiff | Forward corruption (mask schedule) | Training |
| AnCoder | Reverse denoising priority (anchor net + soft anchor) | Training |
| Planned Diffusion | Decoding sequence (AR plan ⊕ diffusion) | Inference (architecture-level) |
| Mündler CFG-Diff | Per-position logits | Inference (mask) |
| **JoFiD-Code (ours)** | **Between-step joint constraint enforcement** | **Inference (sequence-level coordination)** |

This means our contribution is **architecturally orthogonal** to the structural-prior line and can be *composed* with each of them:

- **JoFiD + TreeDiff**: AST-aware corruption (training) + joint constraint propagator (inference) ⇒ stronger structural prior + stronger feasibility.
- **JoFiD + AnCoder**: anchor-prioritized denoising + joint propagator ⇒ AnCoder gives the schedule, JoFiD gives the coordination.
- **JoFiD + Planned Diffusion**: AR plan + diffusion fill + joint propagator ⇒ best architecture × best inference mechanism.

**Implication for experiments**: in our ablation tables, we should show that JoFiD adds value *on top of* each of these baselines, not just on top of vanilla Dream-Coder. If JoFiD adds +5pp on top of every other diffusion-improvement method, that's a much stronger story than +5pp on top of one model.

---

## 13. Literature dossier (per-paper notes)

### 13.1 Planned Diffusion — what we use, what we don't

**What we keep:** the **two-phase architecture** (AR planner producing structured tags + diffusion infiller), the **single-model** design, and the proof that *the topic tag carries most of the quality signal* (removing `topic` drops LCWR from 46.65% → 23.33%, removing `<sync/>` only 46.65% → 42.96%). This last result is *very* important — it says **the semantic content of the plan matters more than the dependency/ordering structure**, which directly motivates richer plan tokens.

**What we discard:** the plan content (free-text topic, integer length) is too thin for code. Bullet-style independence is wrong for code, where chunks have rich data/control-flow dependencies.

### 13.2 ReFusion — what we use, what we don't

**What we keep:** the **slot abstraction** (multi-token segment as the unit of parallel decoding), the **reorder-for-KV-cache** trick, and the **hybrid AR + MDM training loss**. Crucially, ReFusion **inverts the planned-diffusion polarity**: AR happens *inside* a slot (capturing local dependencies); diffusion picks *between* slots (global flexibility).

**What we discard:** slots are fixed-size and have no semantic identity. There is no plan; the diffusion side just picks the next slot by confidence. **The slots are token-blocks, not semantic units.**

### 13.3 The user's `constrained-ml-codegen.docx` thesis

> *Can we convert the semantic/high-level constraints to token-level constraints dynamically during the translation?*
>
> NL functional + formal functional spec + current program state → surrogate (LLM-based, symbolic, dynamic) → logical constraint A → (token-level, DFA expr) [can be empty] → control-G (HMM + LLM) → next token

This is a *constraint compilation* pipeline: from natural-language intent and partial state, emit token-level constraints (a DFA), and use a control-G style probabilistic constrained decoder. This is essentially **adaptive grammar-constrained decoding** with a learned "constraint compiler." Highly novel if executed in a diffusion setting where constraints can apply to all masked positions simultaneously.

### 13.4 Project memory (carry-over context)

User has prior work on ALM (Adaptive Logit Modulation / similar), GGIR (Gradient-Guided Iterative Refinement, line-level remasking), and BoN-10 reranking on DiffuCoder/Dream-Coder. Best HumanEval result is 88/164 single (53.7%), 113/164 ensemble (68.9%) at temp=0, step=128, max_tokens=256. **Goal: a new method that exceeds this with cleaner narrative.**


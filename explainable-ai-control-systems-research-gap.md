# Research Gaps in Explainable AI for Control Systems

*A structured gap analysis — August 2026*

## 1. Scope and motivation

Control systems increasingly embed machine-learning components: learned
dynamics models, deep reinforcement-learning (DRL) policies, neural
perception front-ends, and data-driven model predictive control (MPC). These
components deliver performance that classical control cannot, but they are
opaque. In safety-critical, regulated, and human-supervised loops — process
plants, power grids, autonomous vehicles, aerospace, robotics — opacity is a
blocker to certification, operator trust, and accountability.

**Explainable AI (XAI) for control** sits at the intersection of two mature
fields that have historically spoken different languages:

- **XAI**, which grew up around *static, one-shot predictions* (image
  classifiers, tabular risk scores) with methods like SHAP, LIME, saliency
  maps, and surrogate models.
- **Control theory**, which reasons about *closed-loop, time-evolving,
  feedback* behavior with tools like Lyapunov stability, reachability, and
  formal verification.

The central observation of this analysis: **most XAI methods explain a
decision; control needs to explain a *behavior over time under feedback*.**
That mismatch is the source of nearly every gap below.

## 2. The state of the art (what already exists)

| Area | Representative direction | Maturity |
|---|---|---|
| Post-hoc feature attribution | SHAP / LIME on fault-diagnosis and FDD models | High (dominant, ~most-used) |
| Policy distillation | DRL teacher → decision-tree / symbolic student | Growing |
| Formal verification of NN controllers | Reachability, reward martingales, shielding | Active research |
| Program-synthesis controllers | Interpretable + verifiable programmatic policies | Emerging |
| Stability with learned perception | Lyapunov / robust guarantees around DL perception | Sparse |
| Human-in-the-loop trust | Transparency → operator acceptance studies | Qualitative, early |

The field is productive but lopsided: attribution methods for **fault
detection and diagnosis (FDD)** dominate, while explanation of the *control
action itself* — and of the *closed loop* — is thin.

## 3. The gaps

### Gap 1 — Explaining behavior over time, not a single decision
Almost all deployed XAI (SHAP/LIME/saliency) explains one prediction in
isolation. A controller produces a *trajectory* of coupled decisions under
feedback. There is no mature, standard method to answer "why did the
closed loop behave this way over this window?" — temporal attribution,
counterfactual *trajectories*, and causal accounting across the feedback path
are largely missing.

### Gap 2 — Explanations decoupled from stability / safety guarantees
Explanation and verification are pursued in separate communities. An
attribution map does not tell you whether the policy is stable, and a
Lyapunov certificate is not human-legible. The gap: **explanations that are
themselves formally sound** — tied to reachable sets, invariants, or barrier
functions — so that an explanation carries a guarantee rather than a
plausible-looking heuristic.

### Gap 3 — Real-time / on-line explainability
SHAP and kernel methods are computationally heavy; the literature repeatedly
flags "restricted real-time performance." Control loops run at kHz rates with
hard deadlines. There is little work on explanations that are cheap enough to
generate *inside the loop* and useful to an operator *during* an event rather
than in post-mortem.

### Gap 4 — Faithfulness and the accuracy/interpretability trade-off
Surrogate and distilled explanations can misrepresent the true policy
(low faithfulness), and simplifying for interpretability often costs
control performance. There is no agreed way to *measure* how faithful a
control explanation is, nor principled methods that hold performance while
raising transparency.

### Gap 5 — No standardized evaluation metrics or benchmarks
This is the most-cited gap across every XAI survey and it is acute for
control. There are no shared benchmarks, no task suites, and no metrics that
measure whether an explanation actually improved an *operator's* decision,
intervention, or trust calibration in a control setting. Evaluation is
ad-hoc and rarely user-centric.

### Gap 6 — Human factors: operator trust, cognitive load, over/under-reliance
Studies establish that transparency builds operator trust, but they stop at
correlation. Missing: how to design explanations that *calibrate* trust
(avoid both automation complacency and disuse), that fit an operator's
cognitive budget during an alarm flood, and that account for reaction delay
in human-in-the-loop stability.

### Gap 7 — Whole-stack (perception-to-actuation) explainability
Autonomous-vehicle and robotics stacks chain perception → estimation →
planning → control. Explainability work targets single modules; there is
almost no method that traces a causal explanation *across* the stack, so a
faulty actuation cannot be attributed back to a perception error in a
principled way.

### Gap 8 — Regulation, certification, and accountability
Explainability has already moved from "nice to have" to a legal requirement.
The **EU AI Act** mandates it for high-risk AI — technical documentation of
logic, parameters, and interpretability (Art. 11 / Annex IV), instructions for
use and human oversight (Arts. 13–14), and "clear and meaningful explanations"
for affected persons (Annex III). A control component is squarely in scope when
it is a **safety component** of a product under Annex I harmonization law that
requires third-party conformity assessment. Yet there is no accepted mapping
from XAI outputs to *admissible certification evidence*, for three concrete
reasons:

1. **Two regimes that don't connect.** Functional-safety standards
   (IEC 61508, ISO 13849, ISO 26262, ISO 14971) apply within their sectors but
   are explicitly *not* part of the AI Act's horizontal risk-classification
   process. Providers must satisfy both with no bridge between them.
2. **ML breaks the safety-case foundation.** ML functions have no classical
   specification; their weaknesses are inherent performance limits, not
   malfunctions. Classical safety cases rely on *deterministic* evidence —
   formal verification, exhaustive test coverage — that ML cannot supply.
3. **The substitute evidence is immature.** Proposed replacements (statistical
   performance guarantees, uncertainty quantification, runtime monitoring) are
   research-stage, and emerging transparency standards (ISO/IEC 12792,
   ISO/IEC 6254) only *guide assessment* — they do not tell an auditor what an
   XAI output actually proves.

The deeper gap: an explanation is not the *kind* of evidence a classical safety
case is built to accept, and the standards meant to bridge that are nascent.

### Gap 9 — Uncertainty, distribution shift, and OOD explanation
Controllers operate under disturbance and model uncertainty. Explanations
rarely communicate *confidence* or flag when the system is out of its
training/verified envelope — precisely the moments an operator most needs to
know the model may be untrustworthy.

### Gap 10 — Explainability for adaptive / continually-learning controllers
Adaptive and online-learning controllers change over time. Static, one-shot
explanations become stale. There is little work on explanations that track a
*moving* policy, or on explaining *why the controller adapted*.

## 4. Cross-cutting root causes

1. **Semantic mismatch** — XAI explains predictions; control needs
   behavioral, temporal, causal, feedback-aware explanations.
2. **Two disconnected communities** — the XAI and formal-verification/control
   literatures rarely co-design methods.
3. **No evaluation substrate** — without benchmarks and human-centered
   metrics, "explanation quality" for control is unfalsifiable.
4. **Compute vs. deadline tension** — heavyweight explainers cannot meet
   real-time control constraints.

## 5. High-leverage research directions

- **Temporal / trajectory-level explanation methods** with counterfactual
  "what-if" rollouts of the closed loop.
- **Guarantee-carrying explanations**: couple attribution with reachability,
  barrier functions, or Lyapunov certificates so an explanation is verified,
  not just plausible.
- **Lightweight in-the-loop explainers** designed to a compute/latency budget.
- **A benchmark + metric suite** for control XAI, including operator-in-the-
  loop studies that measure decision quality and trust calibration, not just
  fidelity.
- **Whole-stack causal attribution** for perception-to-actuation pipelines.
- **XAI-to-certification mapping** aligned to the EU AI Act and functional-
  safety standards.
- **Uncertainty- and OOD-aware explanations** that surface when the model
  leaves its verified envelope.

## 6. One-line thesis

> The dominant XAI toolkit explains *static predictions*, but control demands
> explanations of *closed-loop behavior over time that carry safety
> guarantees, run in real time, and measurably help a human operator* — and
> that combination is where the field is most underdeveloped.

## Sources

- [Explainable Artificial Intelligence: A Survey of Needs, Techniques, Applications, and Future Direction (arXiv:2409.00265)](https://arxiv.org/abs/2409.00265)
- [Explainable Artificial Intelligence: A Systematic Review of Progress and Challenges (ScienceDirect)](https://www.sciencedirect.com/science/article/pii/S2667305325001218)
- [Explainable AI (XAI): A systematic meta-survey of current challenges and future opportunities (ResearchGate)](https://www.researchgate.net/publication/367028382_Explainable_AI_XAI_A_systematic_meta-survey_of_current_challenges_and_future_opportunities)
- [Beyond Explainable AI (XAI): An Overdue Paradigm Shift and Post-XAI Research Directions (arXiv:2602.24176)](https://arxiv.org/pdf/2602.24176)
- [Explainable Reinforcement Learning via Physics-Aware Policy Distillation (arXiv:2607.24672)](https://arxiv.org/html/2607.24672)
- [Finding Safety Violations of AI-Enabled Control Systems through Synthesized Proxy Programs (arXiv:2410.04986)](https://arxiv.org/pdf/2410.04986)
- [A formal methods approach to interpretable reinforcement learning for robotic planning (Science Robotics)](https://www.science.org/doi/10.1126/scirobotics.aay6276)
- [Reinfier and Reintrainer: Verification and Interpretation-Driven Safe Deep RL Frameworks (arXiv:2410.15127)](https://arxiv.org/pdf/2410.15127)
- [Robustness Verification of Deep RL Based Control Systems using Reward Martingales (arXiv:2312.09695)](https://arxiv.org/pdf/2312.09695)
- [Interpretable, Verifiable, and Robust Reinforcement Learning via Program Synthesis (Springer)](https://link.springer.com/chapter/10.1007/978-3-031-04083-2_11)
- [Explainable AI for industrial fault diagnosis: A systematic review (ScienceDirect)](https://www.sciencedirect.com/science/article/pii/S2452414X25001281)
- [Explainable AI Techniques for Accurate Fault Detection and Diagnosis: A Review (arXiv:2404.11597)](https://arxiv.org/pdf/2404.11597)
- [Fault Detection and Diagnosis in Industry 4.0: A Review on Challenges and Opportunities (PMC11723332)](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC11723332/)
- [Safety and Stability Guarantees for Control Loops With Deep Learning Perception (IEEE Xplore)](https://ieeexplore.ieee.org/iel7/7782633/9462165/09463407.pdf)
- [Towards Explainability in Modular Autonomous Vehicle Software (arXiv:2212.00544)](https://arxiv.org/pdf/2212.00544)
- [Keeping the human in the loop: are autonomous decisions inevitable? (De Gruyter)](https://www.degruyterbrill.com/document/doi/10.1515/icom-2024-0068/html?lang=en)
- [Assessing High-Risk AI Systems under the EU AI Act: From Legal Requirements to Technical Verification (arXiv:2512.13907)](https://arxiv.org/html/2512.13907v3)
- [Assessing Model-Agnostic XAI Methods against EU AI Act Explainability Requirements (arXiv:2604.09628)](https://arxiv.org/pdf/2604.09628)
- [AI and Product Safety Standards Under the EU AI Act (Carnegie Endowment)](https://carnegieendowment.org/research/2024/03/ai-and-product-safety-standards-under-the-eu-ai-act)
- [High-level summary of the AI Act (EU Artificial Intelligence Act)](https://artificialintelligenceact.eu/high-level-summary/)
- [An Analysis of ISO 26262: Using Machine Learning Safely in Automotive Software (Semantic Scholar)](https://www.semanticscholar.org/paper/An-Analysis-of-ISO-26262:-Using-Machine-Learning-in-Salay-Queiroz/cb86d55bdf8bc0de1ccb2d0852aa11f17b4d96ab)

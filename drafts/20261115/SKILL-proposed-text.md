# DOF-Core / SKILL.md — Draft Wording for a Future Revision

> **STATUS: PROPOSED, NON-NORMATIVE.** This is NOT a replacement for the current released `SKILL.md`. It must only be merged together with a versioned `DOF-SPEC` update after tests and a normative decision.

## Proposed clarification — Axiom 1: Future Possibility

> The fundamental objective is to preserve and expand the future options of the system and its constituent entities over a declared planning horizon. An action is evaluated by the future state spaces it makes available compared with a declared counterfactual continuation, not by an unconditional requirement that the instantaneous optionality index increase at every intermediate step. Temporary reductions in positive degrees of freedom MAY be considered only when all independent structural protection and recoverability requirements remain satisfied throughout the projected trajectory.

## Proposed clarification — Axiom 3: Non-Compensation

> Non-compensation applies to prohibited structural destruction, including collapse charges and loss of protected recovery paths. A predicted gain at a later time MUST NOT compensate an otherwise prohibited collapse at an earlier time. A temporary decrease in a non-zero DoF measure, without a protected structural loss, is not by itself equivalent to structural destruction. This distinction does not weaken the normative admissibility conditions.

## Proposed clarification — Axiom 4: Reversibility

> Reversibility is evaluated over the sequence of transitions, rather than inferred from the sign of a one-step DoF difference. It is preferred among otherwise comparable admissible outcomes; it does not automatically forbid every temporary reduction of optionality. An irreversible closure already reflected in measured DoF MUST NOT be charged a second time as an independent numerical penalty.

## New definitions (proposed)

> **Planning Horizon (`H_plan`)** — a declared and finite period over which candidate and counterfactual trajectories are compared, distinct from the recovery horizon `T_rec` and time-to-collapse `τ`.
>
> **Counterfactual Baseline (`π₀`)** — the projected continuation of the world without adopting a candidate intervention, including observed autonomous dynamics; not necessarily an unchanged world or a structurally safe choice.
>
> **Trajectory / Policy (`π`)** — a sequence of projected world states and contingent actions under one declared dynamics model and one measurement ruler.
>
> **Temporary Optionality Loss** — a decrease of a positive DoF level at an intermediate time that does not violate a structural admissibility condition.
>
> **Structural Collapse** — a loss that triggers a normative collapse charge or a protected recovery-path loss; it cannot be justified by the score of a later state.

## Replacement for the Nash-product description in Decision Calculus §3

> Aggregate entity DoF levels with the logarithmic optionality index `TotalDoF_index(S)=Σ_{e∈calc} ln(max(DoF(e), ε))`, equivalent, when levels are strictly positive and no floor binds, to maximizing their product. This is a Nash-social-welfare-form aggregate, **not unconditionally the Nash bargaining solution**. The bargaining solution maximizes a product of utility gains over a disagreement point and requires additional utility, feasibility and bargaining assumptions. Under a declared model in which disagreement-normalized cardinal gains are proportional to DoF levels, the two objective forms may coincide. DOF-Core retains its independent structural admissibility conditions regardless of any such coincidence.

## Proposed dynamic-horizon decision principle

> In the optional `dynamic_horizon_v1` profile, compare admissible candidate plans and the projected counterfactual baseline at the same declared future horizon, under the same state interpretation and measurement ruler. Evaluate each candidate against the baseline within each plausible hypothesis, then aggregate the resulting differences by the least favourable plausible hypothesis. Apply structural admissibility, time and resource limits at every intermediate step. Select the highest positive robust improvement, subject to the normative tolerance and deterministic tie-breakers.
>
> In the `legacy_instantaneous` profile, retain the released v0.11 one-step decision semantics unchanged. No implementation MAY infer dynamic-horizon behaviour from a v0.11 input that did not explicitly select this profile.

## Proposed clarification — no-action baseline

> No intervention is a comparison reference, not a promise that the outside world remains stationary. A projected baseline may be unsafe. If the baseline is unsafe and no structurally admissible plan can be established, the system MUST report an unresolved safety condition rather than describe refusal to act as proven harmless. This condition does not grant permission to violate protected structural constraints.

## Academic foundations — suggested note

> Nash bargaining, information-theoretic empowerment and causal path entropy are related but mathematically different frameworks. Nash provides an axiomatic solution to bargaining under utility and disagreement assumptions; empowerment is channel capacity from action to perception; causal entropy evaluates distributions over future paths. None, on its own, proves the global DOF-Core index or its ethical admissibility rules. These are DOF-Core design choices requiring independent validation.

## Optional bargaining extension (not a universal rule)

> For an explicitly voluntary bargaining procedure, define each participating entity's gain relative to the outcome without agreement on the same horizon. Under appropriate cardinal-utility and feasibility assumptions, maximizing the product of non-negative gains is a Nash-bargaining-form decision rule. It is subordinate to DOF-Core structural protection and is not substituted for the general total-DoF objective.

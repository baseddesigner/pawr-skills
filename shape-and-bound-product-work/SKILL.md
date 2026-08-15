---
name: shape-and-bound-product-work
description: Shape raw product ideas into bounded, decision-ready bets with an explicit problem, appetite, owner, core solution, exclusions, risks, verification, and aftercare. Use when proposing or reviewing a feature, product change, initiative, project scope, roadmap item, prioritization choice, pitch, specification, or drifting work that needs scope cuts before implementation. Do not use for routine implementation of work whose product scope is already settled.
---

# Shape and Bound Product Work

Turn an idea into the smallest coherent bet worth making. Adapt the method to the stakes and available context; do not impose ceremony for its own sake.

## Workflow

### 1. Establish the decision context

- Inspect relevant product, customer, technical, and prior-decision context first when available.
- Distinguish verified facts, user-provided constraints, assumptions, and proposals.
- Ask only questions whose answers would materially change the recommendation. Make a labeled assumption when the cost of doing so is low.
- State the strongest scope, value, or risk objection early.

### 2. Pressure-test the decision

Determine:

- Whether a decision is actually required now.
- Who has the best context to own it.
- What changes for the customer versus only for the organization.
- Whether the decision can be made smaller or more reversible.
- Which missing information could reverse the recommendation.
- What downstream work the decision creates or removes.
- Whether the likely return justifies the appetite.

For a cheap, reversible decision, prefer a small real-world test over prolonged analysis.

### 3. Frame the bet

Define:

- **Problem and baseline:** What is happening now, for whom, and what evidence shows it matters?
- **Outcome:** What meaningful change should result, without defining success as merely shipping a feature?
- **Appetite:** What maximum time, effort, or complexity is this worth?
- **Owner:** Who makes the call and carries the result?
- **Core solution:** What is the smallest complete approach that addresses the problem?
- **Boundaries:** What is explicitly out of scope?
- **Rabbit holes:** What unknowns could consume the appetite or invalidate the approach?
- **Criticality:** What is the consequence of failure or reversal?

If no appetite is supplied, propose one and label it as an assumption.

### 4. Shape at the right level

- Make the approach rough enough to preserve implementation freedom but solved enough to expose important interactions and risks.
- Describe essential elements and their relationships before polishing screens or implementation details.
- Explore alternatives only when they represent meaningfully different bets.
- Resolve high-risk unknowns early. Defer details that do not affect feasibility, value, or scope.

### 5. Hammer the scope

- Separate must-haves from nice-to-haves.
- Prefer substitutions over additions: when adding something, identify what leaves.
- Cut scope before extending time.
- Preserve a complete end-to-end outcome rather than delivering many disconnected fragments.
- Reject grab-bags. Split unrelated problems into separate bets.
- If a good version cannot fit the appetite, stop and reshape instead of silently expanding the project.

### 6. Define confidence and aftercare

Match verification to criticality:

- **Low:** Presentation-only changes, isolated new surfaces, or easily reversible experiments.
- **Medium:** Important workflows, integrations, or changes affecting existing behavior.
- **High:** Data mutation, authentication, payments, security, privacy, legal exposure, or difficult migrations.

Specify the evidence required before shipping, who watches the result after shipping, what demands immediate repair, and when to stop iterating and move on.

## Default Output

Produce a concise decision brief unless the user asks for another format:

1. **Recommendation**
2. **Problem and baseline**
3. **Appetite**
4. **Decision owner**
5. **Core solution**
6. **Must-haves**
7. **No-gos**
8. **Rabbit holes and risks**
9. **Verification**
10. **Aftercare**
11. **Open decisions**, only if genuinely unresolved

Keep the brief proportional to the bet. A one-day change should not produce a six-week planning document.

## Guardrails

- Do not treat a requested feature as proof of a validated problem.
- Do not confuse internal convenience, novelty, or implementation effort with customer value.
- Do not use fixed scope plus fixed time while pretending quality has no trade-off.
- Do not lower the quality floor to preserve optional scope.
- Do not require consensus when one informed owner should decide.
- Do not let seniority substitute for evidence or relevant context.
- Do not copy any named product framework mechanically; retain useful principles and adapt the practices.

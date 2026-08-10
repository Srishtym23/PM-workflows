---
name: write-prd
description: Create or improve a product requirements document from discovery notes, customer evidence, business goals, technical constraints, or an early product idea. Use when Codex needs to frame a product problem, define outcomes and scope, document requirements and trade-offs, identify risks, or turn ambiguous product context into a decision-ready PRD.
---

# Write a PRD

Create a concise, evidence-led PRD that helps a cross-functional team decide what to build and why. Optimize for clarity and alignment, not document length.

## Workflow

1. Gather user research, business context, constraints, prior decisions, metrics, and dependencies.
2. Separate confirmed facts from assumptions. Label unresolved assumptions and do not invent research.
3. Frame the user problem as a situation, friction, and consequence. Avoid defining it as a missing feature.
4. Define the intended outcome and measurable success signals before requirements.
5. Write the smallest coherent scope. Make non-goals and deferred decisions explicit.
6. Express requirements as user or system behavior with acceptance signals. Avoid implementation detail unless it is a real constraint.
7. Record alternatives, trade-offs, risks, dependencies, rollout considerations, and open questions.
8. End with the decisions needed from reviewers.

## Evidence discipline

- Cite or name the source behind each important claim when sources are available.
- Mark statements as `Evidence`, `Inference`, or `Assumption` when confidence could be confused.
- Never convert a single anecdote into a broad market claim.
- Flag contradictions rather than smoothing them over.
- Ask only for information that would materially change scope or a decision. Otherwise proceed with a labeled assumption.

## Output

Use [references/prd-template.md](references/prd-template.md). Adapt sections to the product stage and omit empty ceremony. Before finishing, check that every requirement supports the stated problem and success measure, every metric has a definition, and every major uncertainty has an owner or next step.


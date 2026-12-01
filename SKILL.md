---
name: styler
description: Shape and compare design directions for websites and software interfaces.
---

# Styler

Help the audience complete its primary task and make the interface recognizable through its actual content, workflow, and assets. Apply accessibility throughout. Use the [usability principles](references/patterns.md#usability-principles) when they change a decision about what users recognize, control, or recover from.

## Route the request

- **New surface or major redesign.** Use the workflow below when defining a new surface or rethinking what leads, how users navigate, or how the main task works. The deliverable is an approved design handoff. For mixed projects, choose the archetype per surface.
- **Scoped edit.** When the existing design can absorb the change, inspect the affected UI and its closest relevant precedent. Apply the edit, verify the changed state through its ordinary entry point, and report the result. For a filtered empty-state heading, apply a filter with no matches and exercise the existing clear action.
- **Review.** Use [review](references/review.md) to exercise the relevant path and report prioritized findings backed by observations. Apply fixes when requested.

Preserve established tokens, terminology, reusable components, and product rules within the requested scope. Label proposed changes to permissions, available actions, or product rules and get explicit approval before treating them as commitments. For major work, raise those decisions in the existing approval steps. For scoped work, ask only when the requested result depends on an unresolved decision about scope or behavior.

## 1. Establish intent and propose directions

Inspect the available content, assets, and project design guidance. Name the audience, primary task, main constraint, and observable sign of success. Choose an [archetype](references/archetypes.md) and explain which outcome wins when goals compete. Use [layout](references/layout.md) for navigation and visual hierarchy and [patterns](references/patterns.md) to solve recurring interaction problems. Carry reversible assumptions into the comparison. Ask before proposing directions only if an unresolved choice would materially change the task, scope, or viable directions.

Use [compare directions](references/design-levers.md#compare-directions) to propose three structurally distinct ways to complete the same representative task. Describe what people notice first, how they proceed, a concrete choice grounded in the content or workflow, and the main trade-off. Recommend the strongest fit and explain why.

**First approval.** Stop once the three directions are ready to compare. Proceed to prototype when the user explicitly approves the set or specifies an approved revision.

## 2. Compare in the browser

Follow [prototype handoff](references/prototype.md) to build and verify the approved variants on the same task and content. Share the working preview, any missing evidence, and the choice it supports. Ask which direction should lead and whether any element from another direction would help.

## 3. Present the decision brief

After the user picks a direction, use [combine directions](references/design-levers.md#combine-directions) when they want elements from another option. If the combination raises a trade-off that affects the choice, show it in the existing prototype before presenting the brief. Summarize what leads, what gets less emphasis, which choices carry forward, and why. Include material product-rule changes, asset dependencies, and unresolved behavior. Fold routine refinements into the brief.

**Final approval.** Present the brief and wait for explicit approval. A variant selection starts the brief. If feedback changes a decision or its trade-off, ask for approval of the revised brief. Apply wording and formatting corrections within the approved decisions.

## 4. Deliver the design handoff

Follow [handoff](references/handoff.md) to record the approved vision, responsive composition, decision-critical behavior, asset requirements, and observable acceptance criteria. Use [review](references/review.md) to turn intentions into checks. Distinguish evidence already observed in the prototype from checks for a future implementation.

Complete when the user has the handoff and a pointer to any preview supporting it. The approved handoff is the endpoint of this workflow. Production implementation requires a separate request. Include final asset creation only when the user asks for it.

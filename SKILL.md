---
name: styler
description: Shape and compare design directions for websites and software interfaces.
disable-model-invocation: true
---

# Styler

Produce deliberately crafted interfaces with a clear vision carried through information, interaction, and visual design. Let the surface's primary user outcome settle trade-offs. Every element should earn its place. Apply accessibility throughout.

## Route the request

- **New surface or major redesign.** Run the approval workflow below. For mixed projects, choose the archetype per surface.
- **Scoped edit.** Inspect the affected UI, neighboring screens, components, and design guidance. Apply only the relevant design guidance. Complete when the requested change works through its ordinary entry point and has a focused check.
- **Review.** Use [review](references/review.md). Exercise the primary path and report prioritized findings with location, observed effect, and a concrete fix. Apply fixes when requested.

Preserve established tokens, terminology, and reusable components unless the requested direction requires changing them. Explore changes to functionality when they serve the primary outcome. Explicitly identify proposed changes to permissions, available actions, or product rules for user approval before treating them as commitments. Keep prototype effects local and reversible.

## 1. Establish intent and propose directions

Read [archetypes](references/archetypes.md) for whole-surface work and [design levers](references/design-levers.md) when shaping directions. Inspect the available content, assets, and project design guidance. Identify the audience, primary job, and constraint that matters most. Recommend an archetype and name the outcome it prioritizes. Resolve archetype ambiguity with the user only when it would materially change the directions. Use [layout](references/layout.md) for composition or responsive hierarchy and [patterns](references/patterns.md) for recurring interactions.

Propose three structurally distinct directions for the same brief. Give each a lead idea, the concrete changes a person would see or experience, and its main trade-off. Keep the primary job and representative content comparable. Recommend the strongest fit and explain why.

**First approval.** Stop once the three directions are ready to compare. Proceed to prototype when the user explicitly approves the set or specifies an approved revision.

## 2. Compare in the browser

Follow [prototype handoff](references/prototype.md) after the first approval. Build switchable variants in the requested project context using the same representative content and task. Render the visual and interaction details needed to judge the options, including the narrow composition when it matters. Verify the preview opens, each option can be reached directly and through the switcher, and the decision-critical details are visible. Share how to open it and ask the user to pick or combine options.

## 3. Present the decision brief

After the user picks a direction or combination, summarize what leads, what gets less emphasis, which choices carry forward, and why they serve the primary outcome. Call out material product-rule changes, asset dependencies, and unresolved behavior. If a combination introduces meaningful uncertainty, show the combined result before seeking approval.

**Final approval.** Present the brief and wait for explicit approval. Selection of a variant is input to this brief. If the user changes the brief, confirm the revised version before finalizing.

## 4. Deliver the design handoff

Follow [handoff](references/handoff.md) to record the approved vision, responsive composition, decision-critical behavior, asset requirements, and observable acceptance criteria. Use [review](references/review.md) to turn intentions into checks. Distinguish evidence already observed in the prototype from checks for a future implementation.

Complete when the user has the handoff and a pointer to any preview supporting it. The approved handoff is the endpoint of this workflow. Production implementation requires a separate request. Include final asset creation only when the user asks for it.

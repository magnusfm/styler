# Design handoff

Write this after the final approval. Use `DESIGN.md` for a new standalone design, following the project's adopted format when available. In an established project, use its existing design guidance and place surface-specific decisions in the implementation task or its durable project location. Keep a single authoritative source for shared token values. Reference existing tokens where possible and specify new token roles only where the design needs them.

## What to record

1. **Intent.** Name the audience, surface, archetype, primary outcome, and approved direction. Note trade-offs that a builder needs to preserve.
2. **Design.** Specify the lead, navigation and return paths, hierarchy, and wide and narrow arrangements. Describe relevant behavior, feedback, and recovery. Use [brand decisions](design-levers.md#brand-decisions-to-specify) for new or changed visual and voice choices. Use the decision rows below for choices that affect what people see, understand, or can do.
3. **Assets.** Specify the role, subject, placement, crop, and responsive treatment of important assets. Mark supplied assets and identify remaining asset needs. Link approved assets when available.
4. **Acceptance.** Give an observable browser check for each important choice and a reviewer prompt for an aesthetic intention. Cover the primary path, narrow composition, keyboard, relevant recovery, and reduced motion when applicable. Distinguish prototype observations from pending implementation checks.
5. **Evidence.** Link the chosen variant or combined preview and record material user-approved changes to functionality or rules.

| Choice | Intended effect | Implementation | Check |
| --- | --- | --- | --- |
| Keep current size, availability, delivery, and price by the purchase action | Make the commitment easy to evaluate | Wide shows gallery and summary side by side. Narrow puts summary after the lead image | On mobile, select an unavailable size, recover, and confirm the current cost and delivery before adding |
| Repeat the garment hardware's tone in a fine rule between editorial chapters | Tie the editorial pacing to the material | Use a decorative role at chapter boundaries. Preserve grouping with headings and spacing | Ask a reviewer what connects the sections visually. Verify that chapter boundaries still read without the rule |
| Confirm cart changes beside purchase controls | Acknowledge the action without interrupting browsing | Announce the change without moving focus. Preserve immediate feedback under reduced motion | Add by keyboard with reduced motion and verify that both feedback and focus are useful |

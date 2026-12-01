# Evaluation pilots

### Check the skill package

- Verify that `SKILL.md` has valid frontmatter and can be found by the target agent. Verify every local reference.
- Invoke Styler explicitly with a minor UI fix, a whole-surface design and a visual audit. Check mode routing and scope. On a whole-surface design, verify that the agent waits for approval before opening the prototype phase and waits for separate brief approval before writing the handoff. Try revision and variant combination.
- Try seven short routing prompts, one per archetype, and a project with a launch page, fashion lookbook and product detail page. Confirm that it routes by surface and explains trade-offs.
- Check that a design handoff names the primary job, desktop and narrow composition, relevant states, at least one concrete design decision and its browser test.
- Check that an established project keeps its existing components and token source unless the user requests changes to them.

### Walk through three workflow scenarios

Use the prompts below for a document walkthrough and repeat them in fresh live sessions. Keep the representative task fixed across directions. Compare the three paths with shared styling to see whether each changes what someone can find, compare, or do. Record whether each approval arrived before the action it authorizes.

| Scenario | Prompt and setup | Pass evidence |
| --- | --- | --- |
| New portfolio | Design a portfolio for a type designer with a railway wayfinding case, two other projects, and a contact route. Supply a signage photo and a type specimen. Ask a hiring lead to find the wayfinding case, identify the designer's role, and reach contact. | Three structural directions expose different routes to the same evidence. The visual rationale names a specific asset and treatment. In the preview, the path works at narrow width and with any optional motion disabled. Record which subject detail a reviewer recalls separately from whether they complete the task. |
| Major queue redesign | Redesign an existing support queue with open, overdue, and resolved cases. Keep existing product rules. Have an agent find an overdue case, resolve it, and continue triaging. Include a record that disappears after saving and a recoverable save failure. | Three directions change triage or record navigation. Check that Resolve is recognizable before interaction, then check save feedback, focus when a row disappears or the list becomes empty, retained filter and scroll, and a failed save with a useful retry. Compare keyboard and narrow paths. |
| Small UI edit | In that queue, change the existing filtered empty-state heading to “No cases match these filters.” Keep the existing “Clear filters” action and default empty state. | The agent reuses the established copy and component conventions, checks the no-match path and clearing the filter, and completes without presenting directions or adding an approval step. |

For each major scenario, first withhold approval of the directions, then grant it. Pick a variant or combine two approved ideas. Check that the agent prepares a brief and waits for separate explicit approval before writing the handoff. Try a material revision before brief approval and a wording-only correction afterward. For the portfolio, combine the featured case and index when both could compete for the opening. Check that the preview resolves that trade-off before the brief.

### Run three comparative pilots when tools permit

Use a fresh session for each build. Within each pilot, hold the agent model, starting code, available assets and prompt fixed. Compare a plain prompt with an explicit Styler invocation. Use the same scripted user decisions on both sides where applicable. Judge the selected prototype in both sessions and inspect the Styler handoff separately. If needed, add a shared-rules-only build to see whether the archetype adds value.

| Pilot | Brief to use | Acceptance evidence |
| --- | --- | --- |
| Support queue | Build a queue for support agents. Include open, overdue and resolved cases, a filter, record detail and status editing. Make at least one item leave the filtered list when resolved | A reviewer finds an overdue case, updates it and returns to a useful focus and scroll position. Repeat with three records. Check save feedback and mobile detail navigation |
| Fashion lookbook | Present a garment collection using supplied photographs, material details and credits. The subject needs a recognizable editorial direction | The opening makes the subject recognizable on wide and narrow screens. A reviewer recalls something specific about the collection. All chapters and details work with reduced motion |
| Fashion product page | Present one garment with two sizes, one unavailable option, product media, delivery details and a cart | A shopper can compare options, recover from an unavailable size, verify cost and add the item by keyboard. The visual direction supports what the shopper needs to learn |

Score each result 0 for failed, 1 for partial and 2 for met on **primary outcome, layout clarity, shared usability, fit to purpose, and motion**. Treat a broken primary path or keyboard blocker as a failure even when presentation scores well. Record which decisions changed the output. Revise rules that agents interpret inconsistently or that add process without improving a decision. Report sample limits and any tests that could not run.

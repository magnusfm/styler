# Evaluation pilots

### Check the skill package

- Verify that `SKILL.md` has valid frontmatter and can be found by the target agent. Verify every local reference.
- Invoke Styler explicitly with a minor UI fix, a whole-surface design and a visual audit. Check mode routing and scope. On a whole-surface design, verify that the agent waits for approval before opening the prototype phase and waits for separate brief approval before writing the handoff. Try revision and variant combination.
- Try seven short routing prompts, one per archetype, and a project with a launch page, fashion lookbook and product detail page. Confirm that it routes by surface and explains trade-offs.
- Check that a design handoff names the primary job, desktop and narrow composition, relevant states, at least one concrete design decision and its browser test.
- Check that an established project keeps its existing components and token source unless the user requests changes to them.

### Run three comparative pilots when tools permit

Use a fresh session for each build. Within each pilot, hold the agent model, starting code, available assets and prompt fixed. Compare a plain prompt with an explicit Styler invocation. Use the same scripted user decisions on both sides where applicable. Judge the selected prototype in both sessions and inspect the Styler handoff separately. If needed, add a shared-rules-only build to see whether the archetype adds value.

| Pilot | Brief to use | Acceptance evidence |
| --- | --- | --- |
| Support queue | Build a queue for support agents. Include open, overdue and resolved cases, a filter, record detail and status editing. Make at least one item leave the filtered list when resolved | A reviewer finds an overdue case, updates it and returns to a useful focus and scroll position. Repeat with three records. Check save feedback and mobile detail navigation |
| Fashion lookbook | Present a garment collection using supplied photographs, material details and credits. The subject needs a recognizable editorial direction | The opening makes the subject recognizable on wide and narrow screens. A reviewer recalls something specific about the collection. All chapters and details work with reduced motion |
| Fashion product page | Present one garment with two sizes, one unavailable option, product media, delivery details and a cart | A shopper can compare options, recover from an unavailable size, verify cost and add the item by keyboard. The visual direction supports what the shopper needs to learn |

Score each result 0 for failed, 1 for partial and 2 for met on **primary outcome, layout clarity, shared usability, fit to purpose, and motion**. Treat a broken primary path or keyboard blocker as a failure even when presentation scores well. Record which decisions changed the output. Revise rules that agents interpret inconsistently or that add process without improving a decision. Report sample limits and any tests that could not run.

# Patterns and design rules

## Usability principles

Use these prompts where they change the design. Compare the trade-off and carry the relevant checks into review.

| Principle | Design decision | Example and check |
| --- | --- | --- |
| Consistency | Give recurring actions predictable labels, cues, and behavior. Use product and platform conventions people already know. Vary density and composition by task. Reserve departures from an established pattern for a meaningful difference, such as a consequence that needs extra attention. | Use “Resolve” in row and detail views and “Case resolved” in feedback. Keep the portfolio's navigation and voice familiar as it moves from a spacious opening to a denser case study. |
| Universal usability | Keep the core path available across input methods, viewport sizes, language needs, and experience levels. Provide help or shortcuts when they improve the task. | Show a labeled action for newcomers and an optional shortcut for repeat users. Test the labeled path by keyboard and touch, with long text and zoom. |
| Feedback | Match the response to the action's frequency and consequence. Put status where the change happens and make meaningful asynchronous results perceivable. | A saved status gets a local acknowledgement. If the record disappears from the filter, announce the result and place focus at the next useful target. |
| Closure | Give a meaningful sequence an identifiable finish, visible outcome, and a clear next action where useful. | After a batch update, show how many records updated and how many still need attention. Check that the user can tell where work remains. |
| Error prevention and recovery | Clarify the target and consequence before a risky change. Preserve valid input and explain how to recover from a failure. | Show selected count and scope before a bulk update. Simulate a denied or failed update and check that the user can identify and retry eligible records. |
| Reversal | Use cancel, back, or undo at the level where users need to recover. Verify what reversal actually restores. Use confirmation when a serious consequence cannot be reversed. | If reopening is supported, check that Undo restores the prior status and shows where the case went. |
| User control | Keep commands predictable, make automation visible, and let people start, stop, or leave flows where the task allows. | Let an agent choose “Next case” or “Back to queue” after a save. Verify that focus and selection stay predictable. |
| Memory load | Put the needed facts at the decision point and retain relevant context between views. | Carry the active filter, record identity, and scroll position across queue and detail. Test resuming the task after opening a case. |

Adapted from [Ben Shneiderman's Eight Golden Rules of Interface Design](https://www.cs.umd.edu/users/ben/goldenrules.html).

### Twelve reusable interaction patterns

| Use when | Pattern | Build rule | Verify |
| --- | --- | --- | --- |
| Users process a queue of records | Queue → detail → queue | Preserve filter, sort, and scroll. Return focus to the origin row if it remains. Otherwise use a nearby result or the results heading when the list is empty. | Resolve the last visible match and confirm the outcome, useful focus, and retained filters. Repeat with remaining results. |
| Users act on selected records | Selection toolbar | Show the selected count and available actions on selection. State whether selection covers the page or every match. | Change pages or filters. The action scope is still clear. |
| A decision requires comparison | Metric → comparison → detail | Put unit, interval and baseline beside the value. Carry the time range and filters into drill-down. | Open the detail and confirm it describes the same data slice. |
| A task has meaningful stages | Guided flow | Group inputs by user goal. Show progress when the path is known. Keep answers when users go back. | Go back, correct an answer and complete the flow. |
| A retry can recover a failure | Inline recovery | Explain what failed and how to fix it. Keep the retry control beside the problem and retain entered data. | Trigger failure, fix it and retry without re-entry. |
| A page can legitimately lack results | Useful empty state | Distinguish no data from no matches. Offer a specific next action for each. | A first-time user can begin. A filtered user can clear or change filters. |
| A short decision blocks progress | Modal decision | Name the consequence. Place focus inside the modal and return it to the trigger when the modal closes and the trigger is still present. | Complete and cancel the decision by keyboard. |
| Options differ on comparable attributes | Comparison table | Use the same units, billing intervals and attributes for every option. Mark unavailable values explicitly. | Compare total cost and meaningful differences on a narrow screen. |
| An offer needs credibility | Promise → proof → action | Show the offer and next action early. Put verifiable evidence beside the claim it supports. | A reader can state the offer, cite the evidence and find the next step. |
| Behavior explains a product better than prose | Demo with fallback | Show one realistic task. Provide a clear start or play control and a static alternative. | Explain the outcome using the fallback alone. |
| Users browse a large collection | Search → results → detail | Keep the query and filters visible. Show useful distinctions in result labels. Restore list position on return. | Find an item and return without rebuilding the query. |
| The subject benefits from a visual story | Editorial sequence | Lead with one characteristic asset. Give each section a reason to exist. Keep the full story in reading order. | Read all sections and reach details with effects disabled. |

### Fourteen starting rules

| Use when | Apply | Intended effect and check |
| --- | --- | --- |
| Operations · People clear a queue repeatedly | Restore filters, scroll position and a useful focus target after record edits | Work resumes without reorientation. Update three records and verify the return behavior |
| Operations · The tool should communicate control | Align status and edit controls and keep spacing compact within each row | Work feels orderly. Ask operators to find what changed and where to act |
| Analytics · The job requires a magnitude comparison | Use aligned positions on a shared scale and display the unit and baseline | Users can compare accurately. Ask for the largest change and its size |
| Analytics · The tool should communicate precision | Label comparison scope directly and distinguish stale, missing and zero values | Readers can explain what the values represent. Check all three conditions with realistic fixtures |
| Guided · Users return to correct a prior answer | Retain entered values and place recovery beside the problem | Users can continue without unnecessary re-entry. Trigger an error and finish |
| Guided · The process should feel calm | Use one task column, clear headings and quiet local feedback | Users know where they are and what follows. Ask a reviewer to identify the next action |
| Commerce · Choices affect price or stock | Keep variant, price, availability and delivery near the purchase control | Buyers can explain the commitment. Switch between available and unavailable options |
| Commerce · The product should feel tangible | Show material, scale or fit with deliberate crops and useful captions | Buyers can judge a relevant product quality. Ask what the images show about the item |
| Marketing · The audience needs proof before acting | Put evidence near the claim and repeat the main action after it | Claims become easier to evaluate. Ask users which evidence supports the offer |
| Marketing · A youth event calls for energy | Use bold type, a vibrant accent and a deliberate opening composition. Keep ticket controls stable and readable | The event feels lively and the date and ticket action remain apparent. Check both impressions and navigation |
| Content · Readers return from results | Retain the query, filters and list position | Browsing continues from the same place. Open a result and use Back |
| Content · A publication should feel editorial | Use a focused text measure, a clear heading hierarchy and purposeful captions | Reading feels coherent. Ask someone to find and skim a named section |
| Showcase · A story uses animated reveals | Use one focal reveal at a time and preserve the complete static reading order | Motion can direct attention while content remains available. Review with effects enabled and disabled |
| Showcase · A collection should feel refined | Give the lead photograph space. Use a thin metallic divider between chapters when it echoes the material | The composition supports the intended character. Ask viewers what they recall about the work and how they describe it |

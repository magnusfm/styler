# Patterns and design rules

### Twelve reusable interaction patterns

| Use when | Pattern | Build rule | Verify |
| --- | --- | --- | --- |
| Users process a queue of records | Queue → detail → queue | Keep filters and sort near the list. Restore scroll and focus to the record row when users return. | Open a record from a filtered list, update it and return to the same working position. |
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

### Translate intent into choices

Use **context → archetype → desired outcome or trait → design choice → check**.

| Descriptor | Meaning | Example |
| --- | --- | --- |
| Subtype | A recognizable kind of surface | Webshop product detail |
| Trait | What the interface should communicate | Transparent, refined, energetic |
| Style direction | The visual approach | Editorial, photographic, utilitarian |
| Pattern | Recurring interaction or composition | Variant selection, queue/detail, guided flow |
| Element or device | Concrete UI used to execute a choice | Size guide, thin metallic divider, saturated accent |

Suggest a few tags that follow from the brief. Translate each selected tag into a real choice. A trait can change layout, behavior, typography, color, imagery or motion. Use more than one device only when each serves the intended effect. Useful aesthetic associations are hypotheses to review. Behavioral checks should be observable in the browser.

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

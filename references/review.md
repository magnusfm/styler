# Review

Use the checks relevant to the request and its primary path. Use the [usability principles](patterns.md#usability-principles) to connect observed friction to a specific decision. Report the highest-impact findings first. For each, give the location, observed effect, reproduction where relevant, and proposed or applied fix. Flag checks you could not run.

| Check | What to exercise |
| --- | --- |
| Primary outcome | Complete the main task using meaningful content. When observing a user, give them the task without naming the control or path |
| Layout | Check narrow and wide widths, text zoom, longer labels and realistic data. Check reading order, visible focus, sticky regions and touch controls |
| Action discoverability | Before hover or tap, check whether people can distinguish links and buttons from static content. Look for false targets where static elements reuse the same cues. [NN/G eye-tracking study](https://www.nngroup.com/articles/flat-ui-less-attention-cause-uncertainty/) |
| Interaction | Test loading, empty, error and success where possible. Recover from one failure. Check Back state and whether a repeated action does the same predictable thing |
| Accessibility | Exercise keyboard navigation, focus order and return, accessible control names and perceivable status. Check contrast against the real background, including images and enabled themes |
| Motion | Enable reduced motion. Check that the same information, primary actions and feedback remain available. Try interrupting routine transitions |
| Art direction | Review the opening and narrow composition. Check that the strongest emphasis serves the job. Ask what the design communicates or makes memorable and record that evidence separately from task completion. [Study of aesthetics and perceived usability](https://www.ise.bgu.ac.il/faculty/noam/papers/00_nt_ask_di_iwc.pdf) |
| Handoff | Check that implementation matches the chosen layout, behavior and reusable values. When available, run the project’s token validation and browser checks |

A token linter can check the design file and some value relationships. Rendered contrast, accessibility, responsive behavior and task success need checks on the actual interface. For WCAG AA text contrast, use the thresholds and exceptions in [WCAG 2.2 contrast minimum](https://www.w3.org/WAI/WCAG22/Understanding/contrast-minimum).

**Example finding.** On the narrow overdue-case detail, “Resolve” looks like the adjacent status text until hover. On touch, the action is hard to distinguish before tapping. Use the queue's existing labeled button treatment and retest finding and activating it by touch and keyboard.

### Detailed checks

#### Hierarchy and visual design

1. Give the main task or message the strongest visual emphasis.
2. Add a card, border, divider or badge only when it identifies a group, boundary or state.
3. Number content only when sequence, priority or reference matters.
4. Use copy, imagery and data that fit the actual subject.
5. Choose a type scale and spacing system before styling individual components.
6. Label actions with their outcome. Use the same verb in the action and its confirmation.

#### Accessibility and input

7. Use native buttons for actions and links for navigation. Preserve their built-in behavior.
8. Give each control an accessible name. Keep field labels visible after entry.
9. Make every interactive control operable by keyboard. Make focus visible and keep it clear of sticky UI.
10. Provide a visible control for any action offered only through hover, drag or swipe.
11. Pair status colors with text, icons or patterns that carry the same meaning.
12. For WCAG AA text contrast, verify 4.5:1 for normal text and 3:1 for large text where the criterion applies. Check the actual background, including imagery and enabled themes.
13. Give touch controls enough room to hit reliably. Use the target size guidance for the delivery platform.
14. Describe meaningful images and provide captions or transcripts for media where applicable.

#### State and continuity

15. Design loading, empty, error and success states wherever the interaction can enter them.
16. Keep field values after recoverable errors. Explain the fix beside the relevant field.
17. Support paste, autofill and input types that fit the data.
18. Show pending feedback after submission. Prevent repeated submissions when they would duplicate work.
19. Announce meaningful asynchronous results to assistive technology without moving focus unnecessarily.
20. Offer undo for consequential changes that can be reversed. Confirm consequential changes that cannot.
21. Preserve Back behavior and meaningful view state. Give shareable, non-sensitive views a URL that restores them.

#### Layout and motion

22. Reserve space for media and common asynchronous updates so nearby controls stay put.
23. Keep content readable and controls reachable at narrow widths, with text zoom and with realistic long values.
24. Acknowledge actions immediately. Keep routine transitions short and interruptible.
25. Animate to show feedback, preserve spatial context, guide attention or set a story's pace. Remove effects with no clear job.
26. Keep essential content and feedback available under reduced motion. Show the final readable state.
27. Name the CSS properties you transition. Prefer transform and opacity for movement and fades. Keep hit targets stable.
28. Run the primary path at a narrow and a wide viewport. Check keyboard focus, a relevant recovery state and reduced motion where effects are present.

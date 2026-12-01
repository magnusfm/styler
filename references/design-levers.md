# Design levers

Start with the surface's primary outcome. Identify which changes would most improve what people understand, do, or remember. Carry the chosen direction across the design so its details support the same intent. Check whether each element serves the user, the content, or the intended character.

| Lever | Choices | Example |
| --- | --- | --- |
| Functionality | Actions, permissions, defaults, shortcuts, automation, and undo | Let an operator resolve selected cases together |
| Information | Content, omission, labels, units, metadata, comparisons, and detail | Show delivery cost beside price |
| Information architecture | Grouping, categories, navigation, search, filters, and routes | Group help articles by the job they support |
| Flow | Step order, decisions, branching, review, recovery, and return paths | Let users review and edit an application before submission |
| Layout | Position, alignment, spacing, scale, density, grid, and responsive order | Put the purchase summary after the lead image on mobile |
| Typography | Typeface, size, weight, measure, line height, and alignment | Use tabular numerals for comparable amounts |
| Color | Palette, contrast, accent, semantic roles, and distribution | Pair status colors with clear labels |
| Imagery and media | Photography, illustration, iconography, video, crop, framing, and detail | Show a garment's weave and stitching in close-up |
| Shapes and surfaces | Borders, rules, radius, elevation, texture, and backgrounds | Echo a garment's hardware with a metallic section divider |
| Interaction and input | Click, tap, keyboard, gestures, drag, validation timing, and focus | Provide keyboard-operable controls for reordering |
| States and feedback | Loading, empty, selected, disabled, error, success, and stale states | Show save confirmation in the affected row |
| Motion | Trigger, timing, easing, direction, sequence, and reduced motion | Briefly highlight the value that changed |
| Copy and voice | Labels, instructions, explanations, errors, confirmations, and tone | Pair “Save changes” with “Changes saved” |
| Timing and performance | What appears when, what stays usable, and what shifts | Retain visible results during a filter refresh |

Apply accessibility across the choices. Exercise relevant keyboard, touch, zoom, long content, assistive technology, and reduced-motion behavior.

## Compare directions

Describe the same task from the same starting point for each direction. Describe what users see first, what they must compare or decide, and where they land. Each pair should differ in information hierarchy, navigation, task flow, or which content users can see together. Imagine all three with the same type and palette. If two paths expose the same evidence in the same order and lead to the same decision in the same way, replace one.

| Brief and shared task | Three ways to organize it | Trade-off to test |
| --- | --- | --- |
| A type designer's portfolio. A hiring lead needs to find a wayfinding project, understand the designer's role, and reach contact. | Open with the wayfinding case and its signage in use. Open with a project index showing disciplines and roles. Open with capabilities such as multilingual legibility, each linked to evidence in relevant cases. | The featured case establishes a point of view quickly. The index helps visitors compare breadth. Capability entry helps visitors match a specific brief and requires care where projects overlap. |
| Support queue. An agent finds an overdue case, changes status, then resumes triage. | Keep an aligned queue beside record detail. Group the queue into urgency sections with counts and full-page detail. Open one case at a time from the filtered list with an explicit next-case action and a return to the queue. | The split view supports comparison. Grouped triage makes workload distribution visible. The sequential view gives long records room and makes neighboring cases less visible. |

Use the strongest available subject-specific evidence to develop the visual direction. For the portfolio, a station sign photographed in context can establish scale, while a labeled crop can show the bilingual letterforms. The purpose of each view should determine the crop, caption, and placement. Use realistic stand-ins and flag missing assets when the source material is unavailable.

## Combine directions

Carry forward one direction's primary task path and hierarchy. Borrow an element only if it solves a specific problem and fits that path. If borrowed elements compete for the same focal position, duplicate a route, or give different meanings to the same action, choose which serves the task and give the other a supporting role or omit it.

- **Portfolio.** Keep the featured station case as the opening for quick recognition. Place the project index below it and expose “All projects” in navigation so hiring leads can assess breadth. Two competing openings would leave the priority unclear. In the combined preview, ask someone to find the station case and identify the designer's role, then find another project on a narrow screen.
- **Queue.** Keep split-pane triage for rapid comparison. Use urgency section headings in the same list only if they make scanning easier while retaining one filter scope and one return path. Check that the selected case remains clear and that an agent can resolve it and continue triaging when it leaves the filter.

## Brand decisions to specify

Use the project's design system or brand guide as the source for existing decisions. For new or changed choices, record enough detail for a builder to reproduce the result. Select topics that affect the surface. Treat unknown values, asset rights, owners, and dates as open items.

| Topic | What to specify | Example from a fictional railway wayfinding portfolio |
| --- | --- | --- |
| Logo | Approved asset and variants, measured clear space, minimum rendered size, and excluded placements | Keep 8 px clear on each side of the wordmark and render it at 96 px wide or larger. Use it on the solid header. Exclude placement over signage photos. |
| Color | For each color introduced, give hex, token, semantic role, and relevant contrast pairing or state | `color.surface` `#F7F4EE` for the page and `color.text` `#20201E` for reading. `color.link` `#194A3B` for underlined links on that surface. Verify rendered contrast. |
| Typography | Give each affected role a family, fallback, weight, size, line height, and responsive change or reference the existing token | Case title uses Inter, Arial, sans-serif at 600 and 48/52 px wide, 32/36 px narrow. Body uses the same family at 400 and 16/24 px. |
| Voice | Pair generic copy with a concrete rewrite for representative entry, action, or feedback states | “Explore my work” → “View the station signage case.” “Project details” → “Role, languages, and field tests.” |
| Imagery | Describe subject, lighting, composition, crop, texture, color treatment, and responsive alternative where relevant | Use soft daylight and straight verticals. Keep the sign and platform in the wide crop. At narrow widths, lead with a tighter crop that retains both scripts. Preserve the enamel grain and neutral whites. |
| Exclusions | Name off-limits treatments, stock imagery, or words when the brief or approved direction supports them | Exclude stock train photos, metallic gradients, and claims like “world-class.” Show the installed work and name the designer's contribution. |
| Stewardship | For shared or evolving guidance, record the maintainer and agreed review cadence or trigger | The portfolio owner reviews asset rights and captions before each new case goes live. |

## Terms

- **Archetype** identifies which outcome wins when goals compete. Commerce prioritizes informed purchase.
- **Trait** describes what the interface should communicate, such as calm or precision.
- **Lever** is a design property or behavior the agent can change, such as focus order.
- **Pattern** describes how parts work together to solve a recurring problem, such as search, results, and detail.
- **Element or component** is a piece the agent builds or reuses, such as a gallery or dialog.

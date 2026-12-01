# Prototype handoff

Use this after approval of the directions. When the `prototype` skill is available, follow its UI workflow within the approved scope. The contract below also works in a workspace without that skill. If the question is state or business logic, its logic-demo branch can supplement the visual comparison when that question affects the choice.

- State the question the variants answer. Prefer an existing route or app shell when the surrounding UI matters. Otherwise use a clearly named temporary preview. Follow local tooling and give the user one simple way to open it.
- Use the approved directions and shared representative content. Vary structure, hierarchy, composition, or interaction in ways that answer the question. Use the fidelity required by that decision. Keep unrelated behavior and data simple.
- Provide shareable, reload-stable variant URLs and a visible, keyboard-operable switcher. Scope shortcuts away from text entry and keyboard-controlled widgets. Keep the switcher and variants out of the shipped UI.
- Preserve the host route's access rules. Use stubbed actions or local state so variant exploration has no production side effects.
- Open the preview and exercise each variant with its direct URL and the switcher. Check wide and narrow views when the choice depends on both. Report any decision-critical checks you could not run, and provide the best usable preview the environment supports.
- Share the preview and name the design question. If the user combines parts, render the combination when it creates a trade-off they have yet to see. Record the approved decision and preview pointer in the handoff. Preserve prototype source in the authorized project location when requested.

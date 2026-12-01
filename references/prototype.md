# Prototype handoff

Use this after approval of the directions. This contract covers the comparison. If the user also authorizes the `prototype` skill, use its UI mechanics or its logic demo where useful within Styler's approved scope.

- State the question the variants answer. Prefer an existing route or app shell when the surrounding UI matters. Otherwise use a clearly named temporary preview. Follow local tooling and give the user one simple way to open it.
- Use the approved directions and shared representative content. Make the differences visible by exercising the same task in each variant. Include a relevant error, return path, or outcome state when it could change the choice. Keep unrelated behavior and data simple.
- Provide shareable, reload-stable variant URLs and a visible, keyboard-operable switcher. Scope shortcuts away from text entry and keyboard-controlled widgets. Keep the switcher and variants out of the shipped UI.
- Preserve the host route's access rules. Use stubbed actions or local state so variant exploration has no production side effects.
- Open the preview and exercise each variant with its direct URL and the switcher. Check wide and narrow views when the choice depends on both. Report any decision-critical checks you could not run, and provide the best usable preview the environment supports.
- Share the preview and name the design question. Record the approved decision and preview pointer in the handoff. Preserve prototype source in the authorized project location when requested.

# Archetypes

### Overview

| Archetype | Main user outcome | Signature layout | Motion default | Communicate |
| --- | --- | --- | --- | --- |
| Internal operations | Resolve work accurately and repeatedly | Queue and record detail | Stable frame, local feedback | Control and competence |
| Analytics and monitoring | Interpret a change and decide what to inspect | Main comparison with context and drill-down | Stable scales, selective change cues | Precision and transparency |
| Guided self-service | Complete an unfamiliar or consequential task | Focused task column with review | Quiet step and state transitions | Clarity and reassurance |
| Commerce | Evaluate and complete a purchase | Product evidence beside the buying decision | Immediate cart and variant feedback | Trust and transparency |
| Marketing and conversion | Understand an offer and decide to act | Proposition, proof and next action | Selective emphasis | Relevance and credibility |
| Content and discovery | Find, understand and resume reading | Search or index leading to a focused reading view | Mostly still | Legibility and orientation |
| Brand and concept showcase | Experience and remember a subject | Editorial sequence built around a focal moment | Deliberate, selective choreography | Character and point of view |

**Does Commerce mean webshop?** A webshop is the main example. Commerce also covers marketplaces, product configuration, subscriptions, digital purchases and paid bookings when the core job is evaluating an offer and committing to a transaction. The archetype follows the surface. A store homepage can be Marketing, the product catalogue can use Commerce with discovery patterns, and the checkout can use Commerce with guided-flow patterns. A booking flow is Guided self-service when finding a workable appointment is the main difficulty. Use Commerce when price, terms and purchase commitment dominate the decision.

### Profile 1 · Internal operations

**Ranked goals** · Accuracy → throughput → recoverability → visual expression.  
**Subgoals** · Find urgent work, compare records quickly, prevent wrong-target changes and resume after interruption.  
**Traits** · Controlled, dependable, efficient.

- **Layout and design.** Start on the working surface. Put filters, result counts and queue scope together. Align comparable fields in a compact table or list. Keep the primary action in a predictable location. Use a split view when simultaneous list and detail access saves work. On narrow screens, open a full-width detail view with a reliable return path.
- **Distinctive patterns.** Queue → detail → same queue state. Bulk toolbar with selected count and explicit scope. Inline edit with local feedback. Audit history for material changes.
- **Elements.** Search, saved views, column headings, status text, action toolbar, selection count and record history when needed.
- **Motion.** Keep the frame still. Acknowledge saves at the affected row or field. If status changes remove a row from the current view, explain what happened and keep focus useful.
- **Cognitive basis.** Visible options, status and stable placement let users recognize what to do. Preserved filters and position reduce the need to reconstruct context after an interruption. [Nielsen Norman Group usability heuristics](https://media.nngroup.com/media/articles/attachments/Heuristic_Summary_Letter_compressed.pdf)
- **Example tags.** Subtypes: admin console, support queue, inventory, scheduling. Patterns: saved views, bulk actions. Style directions: compact, quiet, structured.
- **Verify.** Process three records in a filtered queue. Check wrong-target risk, visible outcomes, keyboard focus and the return position.

### Profile 2 · Analytics and monitoring

**Ranked goals** · Correct interpretation → fast comparison → investigation.  
**Subgoals** · Establish scope, identify a material change, distinguish signal from missing or stale data and inspect the underlying evidence.  
**Traits** · Precise, transparent, accountable.

- **Layout and design.** Put the main comparison first. Align supporting views by time, category or scale where meaningful. Place units, baseline and active time range beside the data. Use a restrained palette with semantic colors that remain distinguishable without color alone. On narrow screens, lead with the decision-critical comparison.
- **Distinctive patterns.** Overview → investigation → underlying records. Aligned small multiples for like-for-like comparison. Explicit stale, partial and missing-data states. Time-range or filter context carried into detail.
- **Elements.** Trend chart, comparison bars, table alternative, direct labels, time controls, baseline and freshness indicator where relevant.
- **Motion.** Keep chart positions and scales stable when the comparison still fits. Use a brief highlight for a meaningful update. Show precise values immediately and keep essential detail available by keyboard.
- **Cognitive basis.** For precise magnitude comparisons, position on a shared scale generally supports more accurate judgments than area or angle. Use aligned bars or dots when the question is “how much more?” [Heer and Bostock, graphical perception](https://doi.org/10.1145/1753326.1753357)
- **Example tags.** Subtypes: operational monitoring, KPI reporting, exploratory analysis. Patterns: drill-down, comparison baseline. Style directions: precise, restrained, data-dense.
- **Verify.** Ask someone to identify the largest change and explain the unit, period and baseline. Follow their drill-down and confirm it describes the same data slice.

### Profile 3 · Guided self-service

**Ranked goals** · Correct completion → recovery → confidence → speed.  
**Subgoals** · Set expectations, ask for relevant information, prevent re-entry and make the consequence of submission clear.  
**Traits** · Calm, plainspoken, supportive.

- **Layout and design.** Use a focused task column with visible labels and help in context. Group inputs by user goal. Split the flow into steps when that improves comprehension or recovery. On narrow screens, preserve the order of the question, input, help and next action.
- **Distinctive patterns.** Eligibility check before a long form. Branching steps where answers matter. Review and edit before commitment. Confirmation with a reference and next steps when useful.
- **Elements.** Step heading, conditional progress indicator, labeled controls, inline errors, back action and summary.
- **Motion.** Use a short transition only if it helps orient the user. Put attention on the next heading or error through focus and clear text. Keep validation calm and input stable.
- **Cognitive basis.** Working memory is limited. Keep needed facts, choices and earlier answers available where users make the decision. Group by meaning and test comprehension rather than applying a fixed field or step count. [Cowan, working-memory review](https://pubmed.ncbi.nlm.nih.gov/11515286/) · [Nielsen Norman Group usability heuristics](https://media.nngroup.com/media/articles/attachments/Heuristic_Summary_Letter_compressed.pdf)
- **Example tags.** Subtypes: onboarding, application, account setup, appointment booking. Patterns: progressive disclosure, save and resume, review and edit. Style directions: calm, spacious, direct.
- **Verify.** On mobile, go back, trigger validation, recover and complete the task. Confirm that earlier answers survive and the final outcome is clear.

### Profile 4 · Commerce

**Ranked goals** · Informed choice → predictable commitment → purchase completion → brand expression.  
**Subgoals** · Compare offers, understand fit and availability, see the full cost and retain control over the order.  
**Traits** · Trustworthy, transparent, tangible.

- **Layout and design.** Place product evidence beside price, selected option, availability and the purchase action. Carry those details into the cart. On mobile, keep current selection and cost easy to recover when the media pushes controls below the fold. Use a sticky purchase action only if it preserves context and avoids blocking content.
- **Distinctive patterns.** Catalogue with meaningful filters. Variant selection synchronized with price, media and availability. Editable cart with clear totals. Checkout with review before commitment.
- **Elements.** Gallery, comparison specifications, size or fit guide where relevant, delivery estimate, returns terms, order summary and receipt.
- **Motion.** Give variant and cart changes immediate local feedback. Keep controls stable when prices or stock change. Make product media user-controlled where interaction matters.
- **Cognitive basis.** Show comparable attributes together to reduce back-and-forth. Expose price components early so users can judge the commitment. Baymard’s checkout research identifies extra costs and checkout friction as reported reasons for abandonment. [Baymard checkout research](https://baymard.com/blog/audit-checkout-flow-hidden-friction)
- **Example tags.** Subtypes: webshop, marketplace, subscriptions, digital goods, paid booking. Patterns: product comparison, product detail, checkout. Style directions: practical, tactile, premium, catalogue-led.
- **Verify.** Compare options, change a variant and edit the cart. Verify that selected items, timing and total are clear before payment.

### Profile 5 · Marketing and conversion

**Ranked goals** · Comprehension → credibility → qualified action.  
**Subgoals** · Establish relevance, explain the offer in concrete terms, answer the main objection and show what the next action starts.  
**Traits** · Relevant, confident, credible.

- **Layout and design.** Put the offer and action in the opening section. Make the strongest proof or demonstration the main visual where it can explain the offer. Put evidence beside the claim it supports. Use section spacing to set the reading pace.
- **Distinctive patterns.** Proposition → proof → action. Demo before abstract feature explanation. Comparison led by user criteria. Repeat the main action after useful evidence.
- **Elements.** Specific headline, product example, verified evidence, comparison, concise answers to objections and a clear primary action.
- **Motion.** Use one purposeful emphasis or a user-controlled demo. Keep the proposition and action available immediately. Use a still or textual equivalent when motion carries explanatory material.
- **Cognitive basis.** Visual search is guided by prominence and what the person is looking for. Make the proposition and action easy to recognize through placement, wording and scale. Use evidence to support the reader’s decision. [Wolfe and Horowitz, visual search](https://www.nature.com/articles/s41562-017-0058)
- **Example tags.** Subtypes: product launch, service landing page, pricing page, lead generation. Patterns: proof near claim, interactive demo, comparison. Style directions: product-led, direct, editorial.
- **Verify.** Ask a new reviewer to name the intended audience, describe the offer and say what the main action will do.

### Profile 6 · Content and discovery

**Ranked goals** · Findability → comprehension → reading continuity.  
**Subgoals** · Predict where a link leads, narrow a collection, understand page structure and resume browsing without losing place.  
**Traits** · Legible, orderly, useful.

- **Layout and design.** Give results distinguishable titles and meaningful metadata. Use a focused reading column and clearly grouped sections. Add a table of contents when readers need to jump through long material. Move secondary navigation or metadata out of the way on narrow screens while keeping it reachable.
- **Distinctive patterns.** Search → results → detail → same results. Browse by topic with clear category labels. In-page navigation for long material. Related content placed where the reader has context to judge it.
- **Elements.** Search, filters, index, section headings, breadcrumb when depth justifies it, byline or date when useful.
- **Motion.** Keep text and reading position stable. Use subtle feedback for active filters or navigation. Update results without unnecessarily relocating attention or focus.
- **Cognitive basis.** Information scent is the evidence people use to judge whether a link or category will lead to what they need. Use headings, labels and snippets that communicate what is behind the next action. [Nielsen Norman Group, Information Scent](https://www.nngroup.com/videos/information-scent/)
- **Example tags.** Subtypes: documentation, publication, knowledge base, catalogue, archive. Patterns: search and filter, facets, in-page navigation. Style directions: editorial, utilitarian, reading-first.
- **Verify.** Find a specific item, skim to a named section and return to the same results position.

### Profile 7 · Brand and concept showcase

**Ranked goals** · Distinctive art direction → visual impact → discovery.  
**Subgoals** · Establish identity quickly, pace the experience, make one visual idea memorable and preserve access to the full work.  
**Traits** · Expressive, intentional, characteristic of the subject.

- **Layout and design.** Start with the subject’s most characteristic image, object, material or typographic idea. Use scale, crop, spacing and alignment to create a visual sequence. Deliberately recompose the focal moment on narrow screens. Keep project details and navigation easy to reach.
- **Distinctive patterns.** One focal opening followed by editorial chapters. Lookbook with accessible project details. Case study arranged around the work. Optional interactive exhibit with a complete static route.
- **Elements.** Characteristic imagery, intentional display type, captions, project index, credits and media controls when applicable.
- **Motion.** Choose one focal reveal or transition at a time. Let users scroll and navigate normally. Under reduced motion, show the complete readable sequence with still assets or simple state changes.
- **Cognitive basis.** A distinctive element can stand out from its context. Memory studies on distinctiveness provide a reason to test one memorable focal element. Validate recall of the subject with reviewers, since a striking effect can become the thing they remember. [Distinctiveness in recall and recognition](https://pubmed.ncbi.nlm.nih.gov/40788721/) · [W3C guidance on motion](https://www.w3.org/WAI/WCAG22/Understanding/animation-from-interactions)
- **Example tags.** Subtypes: fashion lookbook, portfolio, exhibition, launch concept. Patterns: editorial sequence, project reveal, visual essay. Style directions: photographic, typographic, cinematic, playful.
- **Verify.** Show the opening on wide and narrow screens. Ask what the reviewer remembers about the subject. Check the full story with reduced motion.

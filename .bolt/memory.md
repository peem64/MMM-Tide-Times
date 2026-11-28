# Project memory

## Product intent & audience

- MagicMirror module project ("tide module") with an accompanying demo page.
- Intent is iterative visual styling of the module to match its surrounding UI.

## Brand personality & voice

- Casual, helpful tone in responses; concise summaries offered after changes.

## Visual design & UX direction

- Page (`body`) background is dark grey; white text used for readability.
- The "tide module" is contained in a `.mirror-frame` element.
- `.mirror-frame` background is now `#1c2634` (dark blue-grey), per explicit user choice.
- `.mirror-frame` is distinct from the page `body` background; only `.mirror-frame` was updated.
- Styling must be kept in sync between the module's own stylesheet and the demo page.

## Decisions, constraints & rationale

- `.mirror-frame` background evolved: black → grey → darker grey → `#1c2634` (dark blue-grey) per iterative user requests.
- `#1c2634` applied in both the module stylesheet and the demo page to keep them consistent.
- Page `body` background left unchanged; only the module container was targeted.
- User needed a reminder to restart MagicMirror to see live changes take effect.
- Build passed after each change.

## Open questions & assumptions

- `#1c2634` intentionally differs from the page background; no assumption that they should match going forward.
- No `.bolt/prompt` authoritative instructions present; all context is inferred from turns.
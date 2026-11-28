# Project memory

## Product intent & audience

- MagicMirror module project ("tide module") with an accompanying demo page.
- Intent is iterative visual styling of the module to match its surrounding UI.

## Brand personality & voice

- Casual, helpful tone in responses; concise summaries offered after changes.

## Visual design & UX direction

- Page background is dark grey; white text used for readability.
- The "tide module" is contained in a `.mirror-frame` element.
- `.mirror-frame` background is now dark grey, matching the preview page background.
- Color palette is monochrome (greys + white).
- Styling must be kept in sync between the module's own stylesheet and the demo page.

## Decisions, constraints & rationale

- `.mirror-frame` background changed from black → grey → darker grey to match preview page background, per iterative user requests.
- Background color applied in both the module stylesheet and the demo page to keep them consistent.
- User needed a reminder to restart MagicMirror to see live changes take effect.
- Build passed after each change.

## Open questions & assumptions

- Exact hex value of the "dark grey" is matched to the preview page background; further fine-tuning may be requested.
- No `.bolt/prompt` authoritative instructions present; all context is inferred from turns.
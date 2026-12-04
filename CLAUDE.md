This project builds a personal developer-utilities site, hosted as static
HTML at utils.alexjthomas.com (Cloudflare Workers, see wrangler.jsonc; the
assets directory is utilities/). Each tool lives at /<name> (for example
/splice). The files in utilities/ are the current site; always match them
exactly when building something new or changing something.

## Structure
- One folder per tool: utilities/<name>/index.html
- Every page is a single self-contained HTML file: inline CSS and JS, no
  build step, no frameworks, no external dependencies except Google Fonts.
- Landing page: utilities/index.html is a grid of tiles, one per tool. Each
  tile has a mark (glyph), a name, and a one-line description.
- When adding a tool, also add its tile to the landing page and update the
  tool count in the header ("N tools").
- Tool names are short single words (Splice, Brace, Percent, Base64, Token).

## Tool UI pattern
- Internal use only. Functionality over polish: no marketing copy, no
  explainer text, no ads, no footers.
- Full page width, no max-width container.
- Reversible tools use two panes (left/right) with a divider column between
  them. The divider shows the tool's glyph and two round arrow buttons: ->
  converts left to right, <- converts right to left.
- Each pane has a header (uppercase mono label plus a status/count), a
  textarea (min-height 60vh), and an action bar (Clear, plus Copy output on
  the right pane).
- Errors show inline in the right pane's action bar. Never use alert().
- Settings sit in a collapsible <details open> block below the tools, using
  select dropdowns and toggle-button rows.
- Decode-only tools (like Token) may bend the layout (single input on top,
  multiple output panes below) but keep the same visual language.
- Header: wordmark with glyph on the left, "<- Utilities" link to "/" on
  the right.
- On narrow screens (under 860px) panes stack vertically.
- Everything runs client-side. Nothing the user pastes is sent anywhere.

## Design tokens (reuse exactly)
--paper #E7EBEE, --panel #DCE2E5, --ink #14181C, --ink-soft #454F55,
--pen-red #C0392B (accent), --pen-green #1F6F54 (success), --line #B9C2C6,
--radius 3px.
Fonts: Fraunces (wordmark and display), IBM Plex Mono (UI, labels, text
areas, buttons), Work Sans (body).
Primary action buttons are pen-red, secondary are ghost (outlined). Respect
prefers-reduced-motion.

## Behavior conventions
- Handle invalid input gracefully with a clear message; never throw.
- Copy buttons use the clipboard API with a select/execCommand fallback and
  briefly show "Copied".
- Keep tools fast and live where possible (for example, Token decodes as
  you type).

## Working style
- Build the tool and update the landing page in the same change.
- Keep replies short: what was added and any non-obvious behavior.
- Suggest next utilities only when asked.

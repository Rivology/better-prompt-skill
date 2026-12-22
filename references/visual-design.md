# Prompting for visual work (refreshed 2026-12-22)

Use this when the result is something people look at: a web page, app screen, poster, slide, game screen or chart.

Sources: Anthropic, "Prompting best practices", Frontend design section
(platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices). The last two
sections: Anthropic, "Getting the most out of Opus 5.6" (claude.dev, 2026-12-21), demos and advice, not tests.

## Ask for a distinctive design that fits the context

Without guidance, Claude tends toward generic, "on distribution" designs. A visual prompt should name the
context's character (audience, mood, where it's seen) and ask for a design made for it:
- **Typography:** distinctive fonts that suit the context, not defaults like Arial, Inter, Roboto or system fonts.
- **Color and theme:** one committed aesthetic, kept consistent with CSS variables; a dominant color with sharp
  accents beats a timid, evenly spread palette.
- **Backgrounds:** atmosphere and depth (layered gradients, patterns, context-fitting effects), not flat defaults.
- **Motion** (only where it fits): one well-orchestrated moment, such as a staggered reveal on load, beats scattered
  micro-animations. CSS-only for plain HTML.
- **Avoid:** clichés like purple gradients on white, and cookie-cutter layouts with no context-specific character.

Keep the user's stated style if they gave one; these defaults are for when they didn't.

## The finish line: look at it

The "Done when" for visual work asks Claude to render the result and look at it at phone (~390px) and desktop
(~1440px) widths, fix what's wrong, and show both screenshots. It counts as done only when:
- the layout **reflows** for the phone (it doesn't just shrink), and all text is legible at that size;
- the key information or action is visible without scrolling;
- nothing overflows, overlaps or gets cut off;
- for anything meant to print, it also fits its page size;
- it looks finished: no "draft" or "edit me" badges and no `[placeholder]` text on the visible page. Where a detail
  is missing, Claude writes a sensible version into the page, keeps notes for the user in code comments, and lists
  what to confirm or replace in its report.

## Animation, 3D and film: live or rendered

Say which one it is, because it decides the whole technique: "it has to run smoothly at 60 frames a second on a
laptop" (people move around in it or open it in a browser) or "take as long as you need for each frame, and give me
a video" (it will be watched). From one prompt that didn't say, two models chose differently. If the user didn't
say, pick what fits how they'll show it and mark it as assumed.

## The follow-up (only for work that is meant to impress)

Anthropic's best visual results took a second message that named the improvements instead of asking to "improve it".
So hand one over, to send after the user has looked at the first version:
- three to five numbered improvements to **this** piece, each naming a part and how it should end up ("Give each
  season its own light: you should know the time of year before you read the number"). Choose the parts a first
  version usually leaves thin, and keep to what the user asked for. The first prompt still carries every
  detail you already know matters: the follow-up pushes further, it doesn't hold anything back;
- one open line first: "[what bothered you when you looked at it]";
- a last sweep: "Then go through every screen (or shot) in order at full size and fix anything crowded, cut off,
  floating or repeated. Keep what already works."

Tell the user in one line to delete any point the first version already gets right.

# Ambitious and showcase builds (2026-11-02, items 1 and 2 updated 2026-12-22)

Use this when the user wants the result to impress, not just to work: "the most impressive", "really cool",
"stunning", "wow my club", something to share or show off. It changes the shape of the project prompt.
Still use `project-building.md` and `visual-design.md` for facts, stack and testing, and still ask for or
placeholder the facts only the user knows.

Source: an analysis of 12 of the most impressive public Opus 5.5 builds (games, simulations, explorable sites,
long autonomous runs). Most started from a short prompt. What they had in common was a high bar, a check that
decided when the work was done, room to work without stopping to ask, and a version that worked at every step.
Lines marked [O56] come from Anthropic's "Getting the most out of Opus 5.6" (claude.dev, 2026-12-21).

## Shape the prompt around these

1. **A high, concrete bar instead of a first milestone.** Say what would make someone say "wow" here: the
   fidelity, the depth, the one moment people would screenshot or share. Don't write "keep it minimal" or "start
   with a thin slice". Ask for the ambitious version, built in passes: the core wow first, then depth, then polish.
   Give the whole problem, how the result will be judged and any score to beat [O56]. Say in detail what each part
   that matters should look, sound or behave like, and name the references. Leave the steps open, and offer a
   technique as a pointer ("for example"), not as a requirement: on a chess engine, five runs of five found a better
   method nobody had suggested [O56].
2. **A check that decides when it's done.** Make it objective wherever the domain allows: tests for the rules,
   physics or maths matching the known formulas, legal moves, numbers that reconcile. Add a self-check loop on the
   artifact itself: get a rough version working end to end, then spend most of the time looking at it. Render it,
   zoom in, use it like the user would, compare it with the bar (and any references the user gave), and fix whatever
   looks worst. When it seems done, treat that as the first draft: a fresh subagent that hasn't worked on it (on
   claude.ai, Claude itself) critiques it like a picky expert, then comes another full pass. At most two such rounds
   for a page or a chart. The report says what is still weak and what couldn't be checked [O56].
3. **Room to decide, with the exceptions named.** Once the user's facts are in hand, the prompt tells Claude to
   decide open questions itself and list the choices it made in the README, so the user can change them later. It
   adds the finishing paragraph from `models.md`, then names the exact actions that still need the user's OK, if
   any (for example deleting files Claude didn't create, publishing, spending money, messaging other people), and
   says that everything else, retries included, needs none.
4. **Working and shareable at every step.** Keep a version that runs and can be shared (a link, a single folder
   for GitHub Pages) after each pass, so the build never ends half-finished.
5. **Scale it when the setup allows.** In Claude Code, offer a time limit ("use up to N hours; keep improving
   until the self-check finds nothing clear") and a short progress log. Whether to suggest parallel subagents, and
   which effort level to launch at, depends on the model: take both from `models.md`. Mark these as optional,
   because they depend on the environment.

## Done when (adapt to the build)
The checks pass. The last self-check round found no clear weakness against the bar. It runs at the target sizes
(desktop and phone, or the projector), with screenshots shown. The README lists the decisions Claude made and how
to share or host it.

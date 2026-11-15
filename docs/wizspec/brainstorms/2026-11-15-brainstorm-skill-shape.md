# What the brainstorm skill should be

Status: chosen
Started 2026-11-15.

## The spark

The first draft of `brainstorm` worked like a consultant's menu: read past decisions, then rounds of
three to five options with upsides, downsides and cost. The user wants something else: a way to
experiment with ideas freshly, without overfitting to what was decided before. A creative partner
to talk with, for when an idea is in their head but they cannot write it down, or they want to push
it further and meet things they had not thought of.

## Where it stands

A conversational partner that draws an idea out by offering rough versions to react to, in an open
gear with no judging and no past. The user switches to a narrowing gear, where cost comes in and
past decisions return as reminders, never as rules. Every session saves a Brainstorm with a status.

## Sketches

- **Reorder the first draft**: keep the rounds, move past decisions to the end, drop early cost.
  Reaction: not chosen; fixes the order but not the feel.
- **A partner that draws the idea out**: say back what the user is reaching for, offer concrete
  rough versions, welcome strange ones. Reaction: yes, the core.
- **Two gears**: open with no judging, cost or past; narrowing when the user says so. Reaction: yes,
  as the one firm boundary.
- **Outside voices** (fresh-eyes, a contrarian, personas) feeding the conversation: kept only as
  something the agent offers when the conversation circles.

## Reminders

- **[0002](../decisions/0002-child-gets-knowledge-after-its-idea.md) and
  [0004](../decisions/0004-child-ignores-difficulty.md)**: in `fresh-eyes`, knowledge comes after
  the idea and difficulty is ignored while imagining. Still applies? Yes, the same reasoning holds
  for a brainstorm.

## Outcome

Rough versions to react to over questions. Past decisions help ground the idea as reminders of
earlier blockers or calls, but the user decides; they do not shape ideas directly. A file every
session, with a status (`exploring`, `narrowing`, `chosen`, `parked`, `dropped`).

## Dropped

- **Reorder the first draft**: still a menu, no help with an idea that cannot be said yet.
- **Outside voices at the core**: slow and costly every session, and blurs the line with
  `fresh-eyes`.

## Open questions

- Whether past decisions should be read only at the switch, or known quietly from the start and
  held back. Chose the switch, so they cannot colour the open gear.

## Next

- [skills/brainstorm/](../../../skills/brainstorm/), rewritten to this shape.
- [Decision 0006](../decisions/0006-brainstorm-reads-the-past-only-when-narrowing.md).

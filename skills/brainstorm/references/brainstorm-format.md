# Brainstorm format

One file per brainstorm in `docs/wizspec/brainstorms/`, named `YYYY-MM-DD-<slug>.md`: the date it
started and a short title in lowercase words joined by hyphens. If that name is taken, add a word.

## Status

The status sits at the top and is the one line that keeps changing.

| Status | Meaning |
| --- | --- |
| `exploring` | In the open gear, or stopped there. |
| `narrowing` | The user has switched to narrowing; directions are being weighed. |
| `chosen` | The user picked a direction. "Next" says where it went. |
| `parked` | Not now. Say what would make it worth reopening. |
| `dropped` | Let go on purpose. Say why, so it is not chased again blindly. |

A parked or exploring brainstorm that is picked up again continues in the same file: add to it and
update the status. A chosen or dropped one is history; a new brainstorm on the same topic is a new
file that links to it.

## Template

Keep the sketches to their substance and the user's reaction, not the whole conversation. The
sections after "Sketches" appear when they have something in them.

```md
# {The idea, as a short title}

Status: {exploring | narrowing | chosen | parked | dropped}
Started {YYYY-MM-DD}.

## The spark

{What the user first said, close to their own words, and what they seemed to be reaching for.}

## Where it stands

{The idea as it is now, in a few sentences. Rewrite this as it changes; the sketches keep the path.}

## Sketches

- **{Sketch}**: {what it was}. Reaction: {what the user said}.
- **{Sketch, marked as an outside suggestion if it was}**: …

## Reminders

- **{Past decision or blocker, linked}**: {what it said and why}. Still applies? {what the user
  decided}.

## Narrowing

- **{Direction}**: {what it would take}. {Kept or let go, and why.}

## Outcome

{The direction chosen and why; or why it was parked or dropped, and what would reopen it.}

## Open questions

- {What is left to settle.}

## Next

{Links to the decisions, specs or work it led to, added as they are made.}
```

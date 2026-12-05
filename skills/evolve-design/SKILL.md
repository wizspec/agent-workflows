---
name: evolve-design
description: Find a design by showing instead of asking - make several variants the user can look at, let them pick the ones they like, then build the next round from those picks by keeping them, mixing them into new variants, and adding a few jumps further away so new ideas keep arriving; repeat until one is right. Use only when the user asks for it. When the user has design work they will judge by looking at it and cannot fully describe in advance, offer it in a line and wait for a yes; never start it on your own.
license: MIT
---

# Evolve design

People can rarely describe the design they want, but they recognise it when they see it. So this
skill does not try to get the description right first. You make variants, the user picks the ones
they like, and the next round grows out of the picks, until one of them is the design.

A design here is anything the user will judge by looking at it. What it is, and how finished it has
to be, comes from the request.

This skill runs when the user asks for it. If you are here because a request looked like design
work, do not start the loop: say in a line what it would do and wait for a yes. It takes several
rounds of the user's attention, and someone who wanted one version made should get one version.

The user's eye does the choosing. Show the variants without ranking them, and keep your own
favourite to yourself unless you are asked: once you have said which you prefer, the user is
reacting to your opinion as much as to the designs.

## Before the first round

A first round answers most questions better than asking them would. So ask only what would make
every variant unusable if you guessed it wrong: what the design is for, what it has to fit, and
anything the user already knows they want or cannot stand. Ask the few the request leaves open
together, in plain text rather than through a tool with preset choices, and skip the step when the
request already answers them.

What the design has to fit is a hard limit on every variant: where it will be used, a size or a
format, something existing it must sit beside. How the project has looked before is not a limit
unless the user says it is. Taken as a starting point, it makes every variant a relative of what
already exists.

If making a round costs money, or showing it publishes it somewhere other people can see, say so
before the first round rather than after it.

## Showing a round

The user has to see the variants, not read about them. Use whatever your runtime has that puts them
in front of the user: a page they can open, a preview, images, files. When nothing can render them,
write them as files and say how to open them.

A pick is only useful when it is about the design, and a few things keep it that way:

- Show the whole round together, so the variants can be compared at a glance. Picking is comparing.
- Make each variant finished enough that the user's reaction to it is the one they would have to the
  real thing, and bring them all to the same level of finish, so that none wins on polish.
- Look at each one yourself before the user does, where you can. A broken variant gets passed over
  for the breakage, and you will read that as a verdict on its idea.
- Give each variant a short label that is never reused, such as the round number and a letter, so
  the user can answer with labels and can ask for an old variant back many rounds later.
- Under each new variant, say in a line where it came from: which picks it mixes, or that it is a
  jump. Leave out what you think of it.

With each round, ask which labels they like, and say that a reason is welcome but not needed.

Keep every round. The user may go back to a variant they passed over, and what they chose between
is the only record of why the design is what it is. When rounds are files, keep them together in one
folder where the project keeps working material, or where its instructions say, and out of the
product itself. Beside them, keep a short note of each round: what was shown, what was picked, and
what the user said. A long session gets summarised and a later one starts cold, so that note is all
the loop remembers.

## The first round

Nothing is known yet, so spread wide. Make the variants differ in kind, not in degree, so that a
pick tells you something: a round of shades of one idea can only tell you which shade.

Variants made one after another by the same line of thought tend to come out as relatives. When
they do, and your runtime can spawn agents, have separate fresh agents make some of them, each
given only what the user wants and the hard limits.

## Every round after

Each later round is made of three kinds of variant.

**Picks** are carried forward unchanged, under the label they already have. They are what the new
variants have to beat, and a mix can easily be worse than both of the things it came from, so
nothing the user liked should disappear because you tried to improve it. A pick the user does not
choose again drops out of the next round and stays in the rounds you kept.

**Mixes** are new variants that combine picks. A pick tells you the user liked a variant, not what
they liked about it, and mixes are how you find out: have each one take something different from the
picks it combines, and the next picks will show which parts mattered. A mix takes something definite
from each side and holds together as a design of its own. The average of two designs the user liked
is usually a third with the character of neither.

When the user says what they liked or did not, that outranks anything you inferred from the picks,
so build the mixes on it. When they picked a single variant there is nothing to mix it with, so make
close variations on it instead.

**Jumps** are new variants made away from the picks. The user can only choose among what you
thought to show them, so without jumps the loop settles on the best of the first round and polishes
it. A jump answers the same want, fits the same hard limits, and stays clear of what the user has
said they do not want, but it owes nothing to the picks.

You are badly placed to make a jump. You have been looking at the picks all session, and your jumps
will tend to land near them. When they do, say so and offer to get the jumps from outside: from
`fresh-eyes`, or from a fresh agent given only what the user wants and the hard limits. Offer it
rather than starting it, since it costs time and agents.

Not being picked is not the same as being disliked. The user chose what they liked most among what
was there, and a variant they passed over may hold half of what they are looking for. Only what they
say they do not want is ruled out.

A round with no picks has still said something: the design is not near here. If the user has not
said what was missing, ask, in one plain question. Then make the next round wide again, away from
this one.

## How many

There is no set number. A round is as large as the user can compare in one look and as each variant
is worth making, so show fewer when each is large or slow and more when they are small and cheap.
When the user names a number, use it.

Lean towards jumps while the picks are still scattered and towards mixes as they start to agree,
and do not let a round go without a jump until the user says they are closing in. Whether they have
converged is your guess, and a jump is a cheap way of finding out you were wrong.

## Closing in

The user decides when exploring is over. You may notice it first, when the same pick has come
through several rounds and nothing new has beaten it, and you can say so, but ask rather than
decide. Once they say one variant is it, or nearly, stop the jumps. What is left is changes to that
one variant, each shown beside the version before it, for as long as the user wants to keep
adjusting.

## Ending

The loop ends when the user says a variant is the design. Finish that one: bring it to the fidelity
and the form the request asked for, and check it against the hard limits. Then tell the user where
it is, which picks it came from, and where the rounds are kept. Building it into whatever it is for
is separate work, and goes wherever that work fits.

If the user stops before landing on one, leave the rounds and the note where they are and say where,
so that a later session can start from the last picks.

# Civil Unrest — Expansion Rules Documentation Design

Date: 2026-11-28

## Overview

Document the two expansion decks — *Civil Unrest: America* and *Civil Unrest:
Banana Republic* — in one consistent way across the rules handbook, the digital
edition’s Rules Summary, and the public landing page. The goal is to answer the
common question “Is Banana Republic used like America?” without changing any
game behavior.

## Problem

The physical Game Crafter listing describes Banana Republic as an optional deck
drawn on fist icons, the same trigger used by America. The digital edition and
landing page describe Banana Republic as a standalone 45-card deck that replaces
all six color decks. The Rules Handbook predates Banana Republic and documents
only America under Optional Rules, so players have no single place that explains
the relationship.

## Decisions

- Document **both** Banana Republic variants instead of declaring one correct.
- Use **separate expansion subsections** rather than a comparison table:
  - one shared paragraph explaining that expansion decks do not change core rules;
  - one subsection for America;
  - one subsection for Banana Republic with “Physical game” and “Digital edition”
    notes.
- Make the handbook the canonical source; mirror shortened wording in the
  in-game Rules Summary and landing page.
- Do **not** change the engine, deck data, setup toggles, or physical card art.

## Handbook copy

The new **Expansions** section is inserted before **Closing Note**:

> **Expansions**
>
> Expansion decks add new event cards to *Civil Unrest*. They do not change how
> you roll, move, score unrest, handle held reform cards, collapse, or win. Use
> the rules in this handbook for everything except the draw instructions below.
>
> **Civil Unrest: America**
>
> Mix the America cards into the six color decks. When you land on a fist space,
> draw from that combined deck instead of drawing from the space’s color. If you
> are not using the expansion, a fist space is a logo/relief space and triggers
> no event.
>
> **Civil Unrest: Banana Republic**
>
> Banana Republic is a 45-card event deck about fruit-company rule, coups,
> foreign interference, and reform. Its cards use the normal base-game scoring
> rules: *Use Card Value*, ± points, ×1.5 or ×2 multipliers, effects that give
> unrest to all players or another player, and reform cards that reduce unrest.
>
> **Physical game:** Add the Banana Republic deck to the fist-icon event layer,
> the same way you add America. Land on a fist space and draw a Banana Republic
> card. Without the expansion, a fist space is a logo/relief space.
>
> **Digital edition:** The Banana Republic option swaps in the 45-card deck as a
> standalone alternate deck. Every colored space draws from it instead of from
> its normal color deck, using that space’s circle value. Red/reform cards still
> reduce unrest.

## Files to touch

1. `CivilUnrest/Civil Unrest_ Rules Handbook .odt` — source document; insert the
   new section before **Closing Note**.
2. `CivilUnrest/Civil Unrest_ Rules Handbook.pdf` — regenerate from the edited
   ODT with LibreOffice so the shipped PDF matches.
3. `game/js/main.js` — replace the existing America and Banana Republic bullets
   in `showRules()` with two subsection-style entries that preserve the same
   physical/digital distinction in shorter form.
4. `index.html` — add a short shared expansion note above the expansion cards and
   clarify the Banana Republic card so it mentions both the physical fist-icon
   version and the digital standalone-deck version.

## Verification

- Extract text from the edited ODT and regenerated PDF; confirm the
  **Expansions** section, both subsections, and both Banana Republic variants
  are present and readable.
- Grep `game/js/main.js` and `index.html` for the key distinctions
  (“fist space”, “standalone”, “colored space”).
- Run `node tools/smoke_test.js`; it must pass, demonstrating that no game logic
  changed.
- Leave unrelated untracked files untouched.

## Out of scope

- Changing the digital engine so Banana Republic uses fist spaces.
- Changing the physical Game Crafter listing or card/box art.
- Rewriting the base-game sections of the handbook.

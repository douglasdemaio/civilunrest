# Civil Unrest — Expansion Play Modes Design

Date: 2026-11-28

## Overview

Make the way an addition deck is brought into play a shared rule rather than a
per-deck or per-platform quirk. Every addition — America, Banana Republic, and
any future deck — uses the same two options for its specialty cards, while all
base-game scoring rules stay unchanged.

## Problem

The current handbook says Banana Republic is added to fist-icon draws in the
physical game but replaces the color decks in the digital edition. That reads as
two different rules tied to two platforms. The website actually supports the
standalone mode, and users want that option stated as a normal rule available
for every addition, including future ones.

## Decisions

- Add one shared "choosing how to play an addition" paragraph to the handbook's
  **Expansions** section. It applies to all additions, present and future.
- Define two modes:
  - **Fist-space draw** — add the deck to the fist-icon event layer; land on a
    fist (safety) space to draw one card. Without an addition in that mode, a
    fist space is a relief space.
  - **Standalone deck** — replace the six color decks with that deck; draw on
    every colored landing using that space's circle value. Spent cards go to a
    discard pile that is reshuffled when the draw pile is empty. Red/reform
    cards still reduce unrest.
- Present the modes as choices, not as physical-vs-digital variants. Both are
  valid in any edition; players agree on the mode before starting.
- Keep all base-game scoring rules and the existing card data/engine untouched.
- Mirror the shared rule in the in-game Rules Summary and the landing page so
  the three rules surfaces say the same thing.
- Add a prominent **Rule Handbook** download link on the landing page, next to
  each "Buy Civil Unrest" button. It points to a clean `/rules.pdf` copy of the
  regenerated handbook at the site root rather than the long encoded source
  path, so the download is short, shareable, and always current.

## Canonical handbook copy

Insert/extend within **Expansions**, before **Closing Note**:

> **Expansions**
>
> Expansion decks add new event cards to *Civil Unrest*. They do not change how
> you roll, move, score unrest, handle held reform cards, collapse, or win. Every
> addition — America, Banana Republic, and future decks — uses the same
> base-game scoring rules for its specialty cards.
>
> **Choosing how to play an addition:** Before the game, agree on one of two ways
> to use each addition deck:
>
> - **Fist-space draw:** Add the deck to the fist-icon event layer. Land on a fist
>   (safety) space to draw one card from it. Without an addition in this mode, a
>   fist space is a logo/relief space and triggers no event.
> - **Standalone deck:** Set the deck out in place of the six color decks. Draw
>   from it on every colored landing, using that space's circle value. When the
>   draw pile runs out, reshuffle the spent cards and keep drawing. Red/reform
>   cards still reduce unrest.

**Civil Unrest: America** — keep the deck description, state it can be used in
either mode, and note that fist spaces are relief spaces when no addition is in
play in fist-space mode.

**Civil Unrest: Banana Republic** — keep the 45-card description and the list of
normal scoring rules. Replace the "Physical game" / "Digital edition" notes with
the two modes: draw on fist landings, or draw on every colored landing from the
standalone deck with reshuffling.

Update the **Fist Spaces** special-space bullet and the **Optional Rules**
America bullet to say "any addition" and "either mode" rather than naming only
America as the trigger.

## Files to touch

1. `CivilUnrest/Civil Unrest_ Rules Handbook .odt` — canonical source.
2. `CivilUnrest/Civil Unrest_ Rules Handbook.pdf` — regenerate from the ODT with
   LibreOffice so the shipped PDF matches.
3. `game/js/main.js` — replace the three expansion bullets in `showRules()` with
   a shared two-mode bullet plus one short bullet per deck.
4. `index.html` — add the shared two-mode note above the expansion grid; reword
   both expansion cards' descriptions and feature bullets; add a distinct
   `btn-rules` / `rules-btn` style and "Rule Handbook" links beside the buy
   buttons in the nav, hero, and bottom CTA banner, plus a footer link.
5. `rules.pdf` — site-root copy of the regenerated handbook PDF.

## Verification

- Extract text from the edited ODT and regenerated PDF; confirm both mode names,
  the reshuffle sentence, and both deck subsections are present.
- Grep `game/js/main.js` and `index.html` for "fist-space", "standalone", and
  "reshuffle" to confirm the shared rule is mirrored.
- Confirm `rules.pdf` exists at the site root, matches the regenerated handbook,
  and appears as a "Rule Handbook" link beside the nav, hero, and bottom CTA
  buy buttons.
- Run `node tools/smoke_test.js`; it must pass, demonstrating no game logic
  changed.
- Leave unrelated untracked files untouched.

## Out of scope

- Changing the deck data, digital engine, setup toggles, or card art.
- Adding a new mode in which one game mixes both modes for the same deck.
- Changing the base-game sections of the handbook or the Game Crafter listings.

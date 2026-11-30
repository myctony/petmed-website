# PetMed — product website

Product website for **PetMed**, Team A3T2's automatic meal + medication dispenser concept (BU Questrom Core, Fall 2026).

## View it

It's a single static page with no build step and no dependencies.

- **Locally:** download or clone the repo and open `index.html` in any browser.
- **Hosted preview:** the same page is published as a private Claude artifact; ask Tony for the link.

## What's on the page

| Section | What it shows |
|---|---|
| Hero | Animated dispenser illustration (wheel turns, pill drops, food falls); tilts with the mouse |
| Why PetMed | The three owner problems: pill spat out, missed doses, sitter handoff |
| How it works | Four-step walkthrough that auto-advances; click a step to pause |
| Plan a week | Interactive 7-day / 14-dose wheel: load slots, run doses one at a time |
| Features | Six feature cards |
| Safety | Whole pills by default; crushing only with vet approval |
| Compare | PetMed vs. pill pockets, handheld pill dispenser, timed auto-feeder |
| Specs | Prototype dimensions (7 × 9 × 17 in exterior, 6 × 6 × 10 in food bin) |
| Pricing | $270 one-time, no subscription (matches the team deck) |
| FAQ | Six common questions |

Motion is turned off automatically for visitors whose system is set to reduce motion.

## Editing

Everything — HTML, CSS and JavaScript — lives in `index.html`.

- **Colors** are CSS variables at the top of the `<style>` block: `--ink` is the deck navy (#0B1F5B), `--accent` the brighter blue, `--dose` the orange used for pills.
- **Comparison table rows** and **FAQ questions** are arrays near the bottom of the `<script>` block.
- **Copy** is plain HTML in each `<section>`.

## Content notes for the team

- The dispensing mechanism isn't final, so the page describes it generically ("the wheel turns one slot") rather than naming a screw or other design.
- Competitor prices in the comparison table are approximate category prices from our secondary research.
- The page states that PetMed is a prototype, not for sale, and not a medical device.

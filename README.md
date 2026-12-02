# PetMed — product website

Product website for **PetMed**, Team A3T2's automatic meal + medication dispenser concept (BU Questrom Core, Fall 2026).

## View it

**Live site:** https://myctony.github.io/petmed-website/ (GitHub Pages, deployed from `main`).

It's a single static page with no build step. To run it locally, download or clone the repo and open `index.html` in any browser.

## Companion app demo

**Live:** https://myctony.github.io/petmed-website/app/ (source: `app/index.html`, one file, no build step).

A clickable phone demo of the PetMed app. It is a simulation: nothing connects to a real device. You can pair, serve each meal, and step through the whole week.

- **Today**: next serving, today's two meals, a "This week" grid of every dose and how it went, plus low-food and low-wheel alerts
- **Plan**: meal times and portions, medications, and the vet-gated crush setting
- **Wheel**: the 14-section medicine wheel; mark sections loaded or empty, or refill
- **Device**: phone-away simulation, food level and refill, cleaning checklist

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
| Specs | Labelled drawing of the prototype (lift-off cap, medicine wheel, food window, bowl in a rounded foot) with its dimensions |
| Pricing | $270 one-time, no subscription (matches the team deck) |
| FAQ | Five common questions |

## Scroll effects

| Effect | How it's done |
|---|---|
| Smooth, weighted scrolling | [Lenis](https://github.com/darkroomengineering/lenis) |
| "How it works" pins and steps through its four stages as you scroll | GSAP ScrollTrigger (pin + progress) |
| Features slide sideways while the page is pinned | GSAP ScrollTrigger (pin + scrub) |
| Statement text lights up word by word | GSAP ScrollTrigger (scrub) |
| Flowing gradient behind the hero and the Safety section | A small WebGL fragment shader, no library |
| Headings rise in word by word; ticker speeds up with scroll velocity | CSS + IntersectionObserver; Web Animations API |
| A dog walks to its bowl as you scroll, leaving paw prints | GSAP ScrollTrigger (scrub) driving an inline SVG |
| A cat peeks over the pricing card and watches the cursor | CSS reveal + pointer tracking |

GSAP and Lenis load from public CDNs. If they fail to load, or on phones and small windows, the page falls back to the plain layout: nothing is hidden behind the effects. Motion is turned off automatically for visitors whose system is set to reduce motion.

## Editing

Everything — HTML, CSS and JavaScript — lives in `index.html`.

- **Colors** are CSS variables at the top of the `<style>` block: `--ink` is the deck navy (#0B1F5B), `--accent` the brighter blue, `--dose` the orange used for pills.
- **Comparison table rows** and **FAQ questions** are arrays near the bottom of the `<script>` block.
- **Copy** is plain HTML in each `<section>`.

## Content notes for the team

- The dispensing mechanism isn't final, so the page describes it generically ("the wheel turns one slot") rather than naming a screw or other design.
- Competitor prices in the comparison table are approximate category prices from our secondary research.
- The page states that PetMed is a prototype, not for sale, and not a medical device.

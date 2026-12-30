# Quiet Arcade

A calm, lightweight, single-page **Bored Button** and directory of **233 ad-free, zero-stress browser games and interactive web toys**. Built with pure HTML, CSS, and vanilla JavaScript — no frameworks, no external trackers, and no autoplay media.

## Features

- **233 curated, ad-free links** across 7 peaceful categories: *Cozy Builders*, *Zen Puzzles*, *Sandboxes & Toys*, *Nature & Space*, *Logic & Word*, *Ambient Audio*, and *Classic Chill*.
- **Calm Bored Button** (or press `R` anytime) that prioritizes unvisited games first so every press feels fresh.
- **Visited tracking & filters** (`All` / `Unvisited` / `Visited`) with `✓ Visited` badges saved in `localStorage`.
- **Quiet Procrastination Stats** — live Time Peacefully Wasted, Mouse Traveled (in feet & fun real-world equivalents), Games Visited progress bar, and Clicks & Scrolls.
- **Quiet Milestones** — unlockable badges as you explore, scroll, and wander.
- **Real-time search** (`/` to focus), **Sort / Shuffle**, **Favorites**, and **Dark Slate / Soft Sage** themes.

## Live Site

https://beep588.github.io/quiet-arcade/

## Customizing the Game List

Open `app.js` and edit the `GAMES` array at the top of the file. Each entry follows this format:

```js
{
  title: "Townscaper (Web Demo)",
  url: "https://oskarstalberg.com/Townscaper/",
  category: "Cozy Builders",
  description: "Click to sculpt charming pastel island towns with organic roofs, arches, and gardens.",
}
```

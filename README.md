# Quiet Arcade

A calm, lightweight, single-page directory of **148 ad-free, zero-stress browser games and interactive web toys**. Built with pure HTML, CSS, and vanilla JavaScript — no frameworks, no external trackers, and no autoplay media.

## Features

- **148 curated, ad-free links** across 7 peaceful categories: *Cozy Builders*, *Zen Puzzles*, *Sandboxes & Toys*, *Nature & Space*, *Logic & Word*, *Ambient Audio*, and *Classic Chill*.
- **Real-time search** across titles, categories, and descriptions (press `/` to focus search).
- **Category filter pills** and a live counter.
- **Favorites** saved automatically in `localStorage`.
- **Surprise Me!** button to launch a random relaxing game from the current view.
- **Low-glare theme toggle** between *Dark Slate* (default) and *Soft Sage Mist*.

## Running Locally

Open `index.html` directly in any browser, or open the folder in Visual Studio Code and run **Live Server**.

## Deploying to GitHub Pages

1. Push the contents of this folder (`index.html`, `styles.css`, `app.js`) to a GitHub repository.
2. Go to **Settings → Pages** and select the `main` branch (`/ (root)`).
3. Your Quiet Arcade will be live in about a minute.

## Customizing the Game List

Open `app.js` and edit the `GAMES` array at the top of the file. Each entry follows this simple format:

```js
{
  title: "Townscaper (Web Demo)",
  url: "https://oskarstalberg.com/Townscaper/",
  category: "Cozy Builders",
  description: "Click to sculpt charming pastel island towns with organic roofs, arches, and gardens.",
}
```

# Zen New Tab

A start page for the browser's new tab, set in a mountain landscape that follows the time of day. Built with plain HTML, CSS, and JavaScript — no frameworks, no build step.

**Live:** https://hanifauliya.github.io/NewTabZenBrowser/

## Features

- Layered mountains, pine forest, and clouds, with sky colors that change from sunrise to night
- Sun and moon that move through the day; stars, shooting stars, and fireflies after dark
- Mountain layers that shift with the cursor for a sense of depth
- Rolling clock, greeting, and a date that opens into a monthly calendar
- Search bar with switchable engines (Google, Brave Search, DuckDuckGo) that remembers your choice; typing a URL opens it directly, and `/` focuses the search
- Quick shortcuts to GitHub, YouTube, Gmail, Reddit, Gemini, and Claude
- Respects the system's reduced motion setting

## Usage

Set `https://hanifauliya.github.io/NewTabZenBrowser/` as the new tab or home page in your browser (for example in Zen Browser or with a "custom new tab" extension), or open `index.html` locally.

To preview another time of day, add `?hour=` with a number from 0 to 24, for example [`?hour=17.5`](https://hanifauliya.github.io/NewTabZenBrowser/?hour=17.5).

## Customize

Near the top of the script in the page:

- `NAME` sets the name in the greeting
- `SKY` sets the sky colors for each hour

The shortcuts and the quote are in the `<footer>`.

`index.html` (served at the live URL) and `home.html` are identical, so apply any change to both.

## Tech

HTML, CSS, vanilla JavaScript, Font Awesome, Google Fonts (Hanken Grotesk).

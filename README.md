# Calling Card

A one-page personal profile in semantic HTML and plain CSS: about, skills, projects and contact, easy to read on a phone and easy to use with a keyboard.

**Built for:** Workora Web Development, Task 1 (Personal Profile Page in HTML and CSS)

**See it live:** https://divoshini.github.io/profile-page/

**Repository:** https://github.com/divoshini/profile-page

![Calling Card in a browser](images/screenshot.png)

## What it does

- Semantic HTML: header, nav, main with four sections, and footer
- A head that phones and search engines understand: language, viewport, title and description
- Project cards with pictures that have alt text and a fixed shape while they load
- Colours named once with custom properties, and lines short enough to read
- A skills list that wraps and a project grid that fits any width, mobile first
- A visible outline for keyboard users, and a link to skip to the content

## Running it locally

You need Node.js 20 or newer for the small web server and the checks. There is nothing to install with npm.

1. In this folder, run `node serve.mjs`.
2. Open http://localhost:8080 in your browser.
3. Run the checks: `node check.mjs`.

## How I checked it

- `node check.mjs` runs the checks that came with the task, and all 28 pass.
- I tested the page at 360 px wide in Chrome's device mode to make sure nothing scrolls sideways, and I pressed Tab through the whole page to see that every link shows a focus outline.

## What this project taught me

Building this page taught me how much the structure of HTML matters: using header, nav, main, section and footer makes the page easier for screen readers and search engines, not only easier to style. The hardest part was a CSS bug where a missing closing brace trapped my styles inside a media query, so the purple header only showed on wide screens and not in my phone view. Next I want to add my own Figma prototypes to the project cards and learn JavaScript so the page can do more.
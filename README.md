# ledionbrati.com

My personal site. Live at **[ledionbrati.com](https://www.ledionbrati.com)**.

## Why I built it

I wanted one link I could send instead of a PDF CV. A place that says who I am, what I'm building and how to reach me.

It also tells the part a CV can't: why I do this. That starts with my dad, who came to Santorini in 1993 with almost nothing and built a construction company from zero.

## What's on it

- **Story:** where my drive comes from
- **What I do:** AI building, web development, content, competitions
- **Work:** projects I've built, like an invoice dashboard and websites for Santorini businesses
- **About and Connect:** how I think, and links to reach me

## How it's built

On purpose, it's the simplest thing that works:

- **One file.** All the HTML, CSS and JavaScript live in `index.html`. No framework, no build step.
- **Two fonts** from Google Fonts: Syne for headings, Space Mono for labels.
- **A bit of JavaScript:** the mobile menu, highlighting the section you're on in the nav, and fading sections in as you scroll (both use `IntersectionObserver`).
- **Responsive** down to phone width.
- **Hosted on Vercel**, with my own domain pointed at it.

## What I learned

- **Simple ships.** One HTML file means there's nothing to build and little to break. Changing a line and redeploying takes a minute.
- **A personal site is never done.** What I'm working on changes faster than the page does, so I update it as projects come and go.

## Run it

Open `index.html` in a browser. That's it.

To deploy your own copy:

```bash
vercel --prod
```

## Status

Live. The Work section is behind: newer projects like x-copilot and aurora-ai aren't on it yet.

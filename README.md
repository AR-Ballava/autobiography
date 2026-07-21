# The Boy Who Lost The Road, But Never Stopped Walking

A premium, single-page autobiography website built with React, Tailwind CSS, and Framer Motion — built to feel like a scrapbook journal come to life on scroll.

## What's inside

- **Welcome intro** — a full-screen "Welcome" reveal on load, letter-by-letter, before curtain-wiping up into the book cover.
- **Signature scroll journey** — a "road" rail down the left edge of the screen (desktop) with a walking figure that travels down it as you scroll through the book, plus a slim gold progress bar across the top on every screen size.
- **12 chapters**, using the exact copy from your book pages: My Story, The Dream, The Fall, A Different Road, the guava-farm duties, the tractor, The Silent Battle, The Broken Heart, The Weight I Carry, The Dream That Still Lives, and Not a Failure.
- Scroll-triggered reveals, parallax hero art, polaroid-style photo cards, sticky-note quotes, and a closing pledge strip (Keep Working / Keep Learning / Keep Believing / Make Your Parents Proud).
- Fully responsive, keyboard-focusable, and respects `prefers-reduced-motion`.

## Photos

No source photography was supplied, so every "photo" (polaroids, farm crew, family silhouette, etc.) is an original illustrated placeholder built from gradients + icons in `src/components/Polaroid.jsx`, matching the tones of your original pages. **To use your real photos:**

1. Drop your images into `src/assets/` (create the folder).
2. In `Polaroid.jsx`, replace the gradient `<div>` with an `<img src={yourPhoto} className="w-full h-full object-cover" />`.
3. Do the same anywhere else you'd like a real photo (Hero background, MyStory portrait, chapter illustrations).

## Run it locally

Requires [Node.js](https://nodejs.org) 18+.

```bash
npm install
npm run dev
```

Open the printed local URL (usually `http://localhost:5173`).

## Build for production

```bash
npm run build   # outputs static files to /dist
npm run preview # serve the production build locally to check it
```

## Deploy

`/dist` after `npm run build` is a static site — drag that folder into Netlify Drop (app.netlify.com/drop), or connect the project folder to Vercel / Netlify / Cloudflare Pages and use:

- Build command: `npm run build`
- Output directory: `dist`

## Project structure

```
src/
  components/
    Preloader.jsx          welcome intro animation
    TrailPath.jsx           the road / scroll-progress signature element
    Hero.jsx                 book cover
    MyStory.jsx
    Chapter1Dream.jsx ... Chapter7DreamLives.jsx, FinalChapter.jsx
    Footer.jsx
    Polaroid.jsx, StickyNote.jsx, ChapterTag.jsx, Reveal.jsx   shared UI + animation helpers
  App.jsx
  index.css
```

## Customizing text or colors

- All copy lives directly in each chapter component under `src/components/` -- search for the paragraph you want to change.
- Colors and fonts are defined once in `tailwind.config.js` (palette: ink, paper, gold, forest, wine, navy, soil, clay) so retheming is a one-file change.

# Oak & Ember – coffee house menu

The menu page of a made-up coffee house: 73 items in four categories, in a dark and a light theme.

Live site: https://hkhodkar.github.io/coffee-menu/

![The menu in the dark theme, on the Hot Drinks tab](docs/screenshot.jpg)

## What it does

- Shows hot drinks, cold drinks, pastries and desserts in tabs that stay at the top while you scroll.
- Marks popular items, and greys out the ones that are sold out.
- Goes from one column on a phone to four on a wide screen.
- Remembers the theme. It is applied before the first paint, so the page never flashes.

## Built with

React 19, TypeScript, Vite, Tailwind CSS 4, and shadcn/ui components on Base UI.

The items live in `src/assets/DATA.ts`. The colours are theme tokens in `src/index.css`, so the components do not know which theme is on.

## Run it

```bash
npm install
npm run dev
```

Then open http://localhost:5173/coffee-menu/.

# The Shelf

A personal movie collection, styled as a physical media shelf you can browse and filter.

## Editing your movie list

Open `src/MovieShelf.jsx` and find the `SAMPLE_MOVIES` array near the top of the file.
Each film is one object:

```js
{
  id: 207,                 // any unique number
  title: "Some Movie",
  year: 2010,
  director: "Some Director",
  genre: "Drama",          // reuses existing genres or creates a new filter automatically
  rating: 8,               // 1-10, used for sorting
  color: "#3A3A3A",        // hex code for the spine
  note: "Your thoughts on it.",
}
```

Add a new entry by copying an existing block, giving it a new unique `id`, and filling in your details.
The genre dropdown and sorting update automatically — no other code needs to change.

## Local development

```bash
npm install
npm run dev
```

This starts a local dev server (usually at `http://localhost:5173`) so you can preview changes before pushing.

## Deploying to Vercel

1. Push this project to a GitHub repo.
2. Go to [vercel.com](https://vercel.com) → "Add New Project" → import the repo.
3. Vercel auto-detects the Vite + React setup — no configuration needed. Click Deploy.

After the first deploy, any time you push new commits (e.g. after adding more movies), Vercel
automatically redeploys the live site within about a minute.

## Tech

- React + Vite
- No backend, no database — all data lives in `SAMPLE_MOVIES` inside the component file

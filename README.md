# Steven Hurley — Game Development Portfolio

A static portfolio site built with [Hugo](https://gohugo.io/) and the [Blowfish](https://blowfish.page/) theme (included as a Git submodule at `themes/blowfish`).

## Local Development

Clone with submodules initialized:

```bash
git clone --recurse-submodules <repo-url>
```

Start the local dev server:

```bash
hugo server --minify -D -E -F
```

Or via npm:

```bash
npm run dev
```

Build the production site:

```bash
hugo --gc --minify
```

## Content Structure

- `content/games/` — Commercial and shipped games
- `content/projects/` — Game jams and experiments
- `config/_default/` — Hugo and Blowfish site configuration
- `assets/img/` — Site-level processed images (avatar, etc.)

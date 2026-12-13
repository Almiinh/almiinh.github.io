# Portfolio Website

This is my portfolio website built with Astro. Take a look here : <https://almiinh.github.io/>

## Quickstart
1. Install [bun](https://bun.com/docs/installation#installation).
2. Download files and install dependencies
```sh
git clone <this repo url>
cd <this repo folder>
bun install
```
3. Run it
```sh
bun run dev
```

## 🚀 Project Structures

```text
/
├── public/
│   └── favicon.svg
└── src/
    ├── content/
    │   └── blog/
    │       └── {Articles}.md
    │
    ├── layouts/
    │   └── Layout.astro
    └── pages/
        └── index.astro
```

## Commands

All commands are run from the root of the project, from a terminal:

| Command                   | Action                                           |
| :------------------------ | :----------------------------------------------- |
| `bun install`             | Installs dependencies                            |
| `bun run dev`             | Starts local dev server at `localhost:4321`      |
| `bun run build`           | Build your production site to `./dist/`          |
| `bun run preview`         | Preview your build locally, before deploying     |
| `bun run astro ...`       | Run CLI commands like `astro add`, `astro check` |
| `bun run astro -- --help` | Get help using the Astro CLI                     |

© 2024-2026 Minh-Hoang HUYNH. All rights reserved.
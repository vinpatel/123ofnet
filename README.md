# [123ofnet.com](https://123ofnet.com)

> Est. 1999. Back online in 2026.

The first website Vin Patel ever built, revived with its original 1999 look
and rebuilt for the AI era: a human-curated directory of the good web.
Come in at [https://123ofnet.com](https://123ofnet.com).

- **Roadmap:** [PLAN.md](PLAN.md)
- **Look & feel:** [DESIGN.md](DESIGN.md)
- **For AI agents/contributors:** [AGENTS.md](AGENTS.md)
- **The directory as an open list:** [vinpatel/awesome-ai-tools](https://github.com/vinpatel/awesome-ai-tools) (built weekly by `scripts/build-awesome.mjs`; removed tools with reasons go in `data/removed.json`)

## What's Inside

- **AI tools directory.** A human-curated list of AI tools, sorted by the job you want done. Live at [123ofnet.com/directory](https://123ofnet.com/directory/). In this repo the source of truth is `data/directory.json`. See [how we check](https://123ofnet.com/how-we-check/).
- **Open list.** The same directory, published as [vinpatel/awesome-ai-tools](https://github.com/vinpatel/awesome-ai-tools).
- **The original site.** Archived pages from the old portal, shown at [123ofnet.com/1999](https://123ofnet.com/1999/).
- **The 2001 look.** Pastel title bars, blue underlined links, and a layout that still likes 800x600. See [DESIGN.md](DESIGN.md).

## Local Development

You need Node.js 18 or newer, plus npm.

```bash
npm install
npm run dev
```

`npm run dev` runs `eleventy --serve`. Open [http://localhost:8080](http://localhost:8080).

```bash
npm run build
```

`npm run build` runs `eleventy` and writes the static site to `_site/`.

## Stack
- Static site: Eleventy → GitHub Pages (`123ofnet.com`)

## Recover the original
```bash
./scripts/fetch-wayback.sh 123ofnet.com
```

*Best viewed in Netscape Navigator 4.0 at 800x600.* 🚧

# anthnyung.com/yc public production mirror

This folder contains the complete production payload publicly delivered by `https://anthnyung.com/yc` on 2026-08-13:

- server-rendered HTML
- Next.js production JavaScript chunks
- page and global CSS
- local copies of all visible images and fonts
- the original Three.js/WebGL ticket animation and interaction code

Analytics is disabled in the local mirror. The folder does not include private source files, Git history, server code, environment variables, or deployment configuration that the website does not publish to browsers.

## Run

```bash
npm install
npm run dev -- --host 0.0.0.0 --port 4180
```

Open `http://localhost:4180/yc`.

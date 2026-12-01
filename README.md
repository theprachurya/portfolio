# Prachurya's Portfolio

A responsive, static portfolio showcasing selected full-stack, computer vision, and multimodal ML projects (`PageTurn`, `Saveur`, `InkQuest`, `SightLine`, and `VeriGate`). Features include persistent dark/light theme preferences, omnibox filtering, Escape-dismissible architecture inspector dialogs, and live GitHub REST API repository synchronization cached cleanly in `localStorage`.

## Run locally

Open `index.html` in a browser, or serve the repository root with any static file server:

```bash
python -m http.server 8000
```

Then visit [http://localhost:8000](http://localhost:8000).

## Publish

The repository deploys to GitHub Pages from `master` with the workflow in `.github/workflows/static.yml`. It serves the repository root as-is; no package installation or build step is required. Project links and copy live directly in `index.html`.

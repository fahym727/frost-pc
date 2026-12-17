# Frost

[Live PC showcase](https://frost-pc.pages.dev/)

Explore a Ryzen 5 7500F and Zotac RTX 5060 build in 3D. Rotate the case, inspect parts, reveal the CPU and SSDs, or open Airflow to split the chambers and adjust the fans. Drag the Smiski near a vent to try the airflow simulation.

## Run locally

Open index.html in a WebGL-enabled browser, or run the following command from this directory and open http://localhost:8000.

    python -m http.server 8000 --bind 127.0.0.1

No build or package installation is required. To deploy on a static host, serve this directory with index.html at the root.

## Publishing

The maintainer’s local checkout pushes main commits to GitHub and publishes the committed site files to Cloudflare Pages through a local Git hook. Other clones and GitHub web edits do not trigger this hook. The hook uses local GitHub CLI and Wrangler authentication. Credentials are outside the repository.

## Files

- index.html contains the page, CSS, scene geometry, animations, simulation and component data.
- three.min.js is the bundled Three.js runtime. LICENSE.txt covers Three.js.
- Ice.png, part-* and zotac-* are the visual assets. Product imagery and trademarks belong to their respective owners.

Workload temperatures, fan behavior and FPS comparisons are illustrative estimates. The page does not read hardware sensors.

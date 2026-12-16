# Rug repeat workbench (local copy)

## Run it
The page loads its images and saved layouts from files, so it must be served, not opened by double-click.

1. Open a terminal in this folder.
2. Run: `python3 -m http.server 8000`  (any static web server works)
3. Open http://localhost:8000 in your browser.

## Your work
- `saved-layouts.json` holds the layouts, pieces, settings and repeat markers exported from the online workbench on 16 Dec 2026. They show up the first time you open each rug.
- Changes you make locally are saved in this browser only (localStorage). They are not sent back to the online workbench, and a different browser or computer will not see them.
- To start over from the exported layouts, clear this site's data in your browser.

## Files
- `index.html`: the whole app (HTML, CSS and JavaScript in one file)
- `hi/`: larger rug photos used for cutting
- `th/`: thumbnails for the rug strip

# sevmorris.github.io

The landing page for my macOS apps, served at <https://sevmorris.github.io/>.

Hand-written HTML in `docs/`, served by GitHub Pages from `/docs` on `main`, with `.nojekyll` and no build step. Each app keeps its own page at `sevmorris.github.io/<App>/`; this page links to them. The one exception is Big Louie Browser, whose page lives here in `docs/big-louie-browser/`: its repository is a fork that keeps GitHub Actions off, and Pages can't build without Actions. Pages stays off in that repository, since a project site would claim the same path.

`docs/icons/` holds 256 px copies of each app's icon. Download buttons link to each repository's latest release, and a small script swaps in the DMG's direct URL and the current version from the GitHub API when it can, so a release needs no edit here. A new app, or a new icon, does.

To preview, open `docs/index.html`, or serve the folder:

```bash
python3 -m http.server 8765 --directory docs
```

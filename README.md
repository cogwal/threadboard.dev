# threadboard.dev

Landing page for [Threadboard](https://github.com/cogwal/threadboard), served by GitHub Pages at <https://threadboard.dev>.

It's one static `index.html` with no build step. Push to `main` and Pages deploys it.

- `img/` holds the app screenshots (JPEG copies of the ones in the app repo's `.github/readme/`). `board.jpg` is also the link-preview image.
- The board at the top of the page is a live simulation in plain JS, at the bottom of `index.html`.
- Download links and the version number come from the GitHub API's latest stable release, so a new release needs no change here. The `FALLBACK` constant in the script is used when the API can't be reached; bump it now and then.

# al-maisan.github.io

The source of the GitHub Pages user site at <https://al-maisan.github.io/>.

The site is one static page. It lists al-maisan's open-source projects (name,
one line, language, the licence where one is shown, link to the repo) and has
a contact section with a link to the GitHub profile.

## Files

| File | What it is |
| --- | --- |
| [`index.html`](index.html) | The page: header, "Projects" (tools and services, infrastructure), "Contact", footer. |
| [`style.css`](style.css) | All styling, with a light and a dark colour scheme. |
| [`favicon.svg`](favicon.svg) | The browser tab icon. |

The page uses no scripts, no cookies and no third-party requests. A
`Content-Security-Policy` in `index.html` enforces this in the browser: only
styles and images from the site itself are allowed. So inline styles, scripts
and files from other hosts will not load; put styles into `style.css`.

`index.html` links `/style.css` and `/favicon.svg` with absolute paths, so the
files must be served from the root of a host (see "Preview locally").

## How it is published

GitHub Pages publishes this repo with the "Deploy from a branch" setting:

| Setting | Value |
| --- | --- |
| Branch | `main` |
| Folder | `/` (repo root) |
| HTTPS | enforced |
| Custom domain | none |

There is no workflow file and no build step of our own in this repo. Every
push to `main` starts GitHub's own `pages build and deployment` run. It has a
`Build with Jekyll` step (the repo has no `.nojekyll` file), and Jekyll copies
the files as they are. This `README.md` is published too, at `/README.md`. The site is live when the run is green (the
last one took under a minute).

Check the current setting and the last build:

```sh
gh api repos/al-maisan/al-maisan.github.io/pages
gh api repos/al-maisan/al-maisan.github.io/pages/builds --jq '.[0]'
```

## Preview locally

Any static file server works. With Python 3:

```sh
git clone https://github.com/al-maisan/al-maisan.github.io.git
cd al-maisan.github.io
python3 -m http.server 8000 --bind 127.0.0.1
```

Open <http://127.0.0.1:8000/>. It serves the same files as the
published site.

## Change the site

1. Edit `index.html` or `style.css` on a branch and open a pull request.
2. After the merge to `main`, wait for the `pages build and deployment` run.
3. Check the result:

   ```sh
   curl -sS https://al-maisan.github.io/
   ```

   GitHub's CDN caches pages for 10 minutes, so a browser may show the old
   version for a short while.

Treat every file in this repo as public. Jekyll skips files and folders whose
names start with `_` or `.`, so not every file in the repo root ends up on the
site. Do not rely on that to hide anything: the repo itself is public.

# syos-site

The SYOS website. Plain HTML, no build step.

- `public/` is what gets published. `public/index.html` is the landing page.
- To add a page, add a file to `public/`, for example `public/about.html`.

## Publishing

The site is meant to be hosted on Cloudflare Pages, connected to this repository:

| Setting | Value |
| --- | --- |
| Production branch | `main` |
| Framework preset | None |
| Build command | `exit 0` |
| Build output directory | `public` |

Changes are made on a branch and opened as a pull request, which gets a preview link.
Merging into `main` publishes the change.

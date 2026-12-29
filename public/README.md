# SYOS website

Static page. No build step and no dependencies.

    index.html             page content
    404.html               shown when an address does not exist
    css/style.css          all styling
    img/                   2 portraits and 8 company logos
    favicon.svg            browser tab icon (the split O)
    favicon.ico            tab icon for older browsers
    apple-touch-icon.png   icon when saved to a phone
    share-founders.png     preview image when the link is shared

Keep file names and folders as they are. Paths are case sensitive.

## Settings on Cloudflare Pages

- Framework preset: None
- Build command: leave empty
- Build output directory: `/`

## When something changes

- New site address: replace `https://syos.pages.dev/` in the `<head>` of `index.html` (`og:url` and `og:image`).
- New photo, logo, style or icon: raise the `?v=` number next to it in `index.html`, so visitors get the new file.
- Search engines: `index.html` has a `noindex` line that asks Google to skip the page. Delete it when the site should be findable.

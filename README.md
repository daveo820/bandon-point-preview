# Bandon Point

Marketing site for [Bandon Point](https://bandonpoint.com), a coastal retreat in development on six private acres above the Pacific, a few minutes from Bandon Dunes. The residence is expected to open in summer 2028. It is not yet built and is not yet available to book.

Davis Olson (LuminArch) designed and built the site for the client. Photographs, video, the logo, and the written copy belong to Bandon Point. See [LICENSE.md](LICENSE.md).

This repository is the compiled site Vercel serves. The pages are edited in a private source repository and committed here as build output. There is no application framework and no install step in this tree.

The tree on `main` was compiled from source revision `759668c`.

## Pages

| URL | File | Contents |
| --- | --- | --- |
| `/` | `index.html` | Home: the property, the residence, the setting, and the list |
| `/gallery` | `gallery.html` | Photo gallery, with a lightbox |
| `/nearby-courses` | `nearby-courses.html` | Golf courses near the property |
| `/faq` | `faq.html` | Questions and answers |
| `/privacy` | `privacy.html` | Privacy policy |
| any other path | `404.html` | Not found |

`vercel.json` turns on clean URLs and turns off trailing slashes, so `/faq` is `faq.html`.

`llms.txt` and `llms-full.txt` are plain-text summaries for assistants. `robots.txt` allows crawling and points at `sitemap.xml`. Canonical and Open Graph URLs use `https://bandonpoint.com`.

## Stack

- Static HTML. CSS and JavaScript are inlined in each page, so the first view does not wait on a separate stylesheet or bundle.
- Self-hosted [EB Garamond](https://github.com/octaviopardo/EBGaramond) (Latin woff2), with `font-display: swap`.
- Responsive images in AVIF, WebP, and JPEG. The hero also has a portrait crop and three H.264 videos: desktop, smaller screens, and phones.
- The list form on the home page posts to [Formspree](https://formspree.io). It still submits without JavaScript. A honeypot field is included.
- JSON-LD on the public pages (`Organization`, `WebSite`, and `WebPage`, plus a `VacationRental` on the home page).

## Layout

```
index.html  gallery.html  nearby-courses.html  faq.html  privacy.html  404.html
llms.txt  llms-full.txt  robots.txt  sitemap.xml  site.webmanifest
favicon.ico  favicon-32.png  apple-touch-icon.png  icon-192.png  icon-512.png  og-image.jpg
vercel.json
assets/fonts/      three woff2 files
assets/img/        responsive stills and the logo
assets/courses/    course photography
assets/video/      hero loops
```

Filenames under `assets/` include a content hash. Those paths are the public URLs.

## Deploy

The Vercel project is `bandon-point-preview`. The framework is unset and there is no build command: Vercel serves this directory as a static site. A push to `main` deploys to production at [bandonpoint.com](https://bandonpoint.com) and [www.bandonpoint.com](https://www.bandonpoint.com). Other branches get preview deployments and do not replace production.

`vercel.json` is the deploy config:

- Clean URLs, no trailing slash.
- `/assets/(.*)` is cached with `Cache-Control: public, max-age=31536000, immutable`.
- Every response sends `X-Content-Type-Options: nosniff`, `Referrer-Policy: strict-origin-when-cross-origin`, `X-Frame-Options: DENY`, and `Permissions-Policy: camera=(), microphone=(), geolocation=()`.
- `x-vercel-skip-toolbar: 1` keeps the Vercel toolbar off the site.
- Permanent redirects: `/photos` to `/gallery`, `/faqs` to `/faq`, and `/bandon-dunes-golf-rental` to `/`.

On the live domain, Vercel also sends `Strict-Transport-Security: max-age=63072000`. HTML is served with `Cache-Control: public, max-age=0, must-revalidate`.

## Performance

- The hero poster is preloaded as AVIF, with a separate preload for the portrait crop on tall screens.
- Hero video uses `preload="metadata"` and fades in over the poster. If playback is refused, the still stays up.
- The three font files are preloaded. Only the Latin subsets used on the page are shipped.
- Images below the fold use `loading="lazy"` and declare `width` and `height`.
- A content change produces a new hashed filename, which is what makes the one-year asset cache safe.

## Accessibility

- A skip link, landmarks, and a labeled primary nav.
- The menu button exposes `aria-expanded`. While the menu is open, `main`, the footer, and the skip link are `inert`.
- `:focus-visible` draws the focus ring for keyboard use. A pointer click does not leave a ring on the control.
- `prefers-reduced-motion: reduce` turns off the entrance motion, the hero scale-in, and the scrolling indicator.
- Form fields have visible labels. The email error is tied to the input with `aria-describedby`, and the field is marked `aria-invalid` when the address is missing or malformed.
- Photographs that carry the story have alt text. The logo images are decorative (`alt=""`).

## Credits

Site by Davis Olson, LuminArch.

Photographs, video, the logo, and the copy are owned by Bandon Point. All rights reserved.

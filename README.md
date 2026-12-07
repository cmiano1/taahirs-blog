# Taahir's Blog (2008–2010)

> *"Life is really simple, but we insist on making it complicated."* (Confucius, the blog's tagline)

A preserved, self-contained copy of **Taahir's Blog**, originally hosted on WordPress.com at `sidyam.wordpress.com`.

**Live site:** <https://sidyam.party/>

Taahir started this blog in December 2008 while he was a student at Temple University in Philadelphia. He mainly wanted to share his fall 2009 semester in Rome with family and friends. Over time it grew to cover his travels around Europe, road trips, family, his photography and the Philly bar scene, up to his last post in May 2010.

Taahir is one of my oldest friends, and I show up in a few of these posts. I rebuilt the site to look the way it did at his last entry, as a time capsule, so these memories aren't lost if the old WordPress.com blog ever goes offline.

## What's in the archive

| | |
|---|---|
| Posts | 65 (from *Welcome!*, Dec 7 2008, to *It's coming to an end…*, May 10 2010) |
| Pages | 3: About me, Bucket List, Grubbing in Philly |
| Comments | 80, kept with their threads |
| Photos | 1,044 images, June 2009 to May 2010 |
| Categories | Europe · Family Stuff · Photography · Random Thoughts · Road Trip · Uncategorized |

## How it works

There's no WordPress, no database and no build step. The whole site is one static page:

- **`index.html`** holds every post, page and comment as embedded data. A small script turns it into the original blog layout in the browser.
- **`img/t/`** has thumbnails and **`img/l/`** has larger versions of every photo. Both are WebP files, sorted into `YYYY/MM/` folders like the original uploads.
- **`CNAME`** points GitHub Pages at the custom domain.
- **`.nojekyll`** tells GitHub Pages to serve the files as they are.

The links work the way they did on the original blog:

| URL | Shows |
|---|---|
| `/#/` | Home page, newest posts first, 8 per page |
| `/#/2009/09/` | Monthly archive |
| `/#/category/road-trip/` | One category |
| `/#/about-me/` | A page or single post, by its original path |
| `/#/?s=philly` | Search results |

Click a photo to open it larger. You can step through the gallery with your keyboard.

## Viewing it locally

Clone the repo and open `index.html` in a browser. To serve it the way GitHub Pages does, run:

```bash
python3 -m http.server 8000
```

Then go to <http://localhost:8000>.

## Hosting

The site is hosted on **GitHub Pages** from the `main` branch root, at the custom domain in `CNAME`. Changes go live when you push to `main`.

## Credits

- **Every post, page and photo was written, taken and posted by Taahir Khan.** The comments belong to the people who left them.
- The only new parts are the page code and a rebuilt copy of the original WordPress.com theme. Nothing loads from WordPress.com, so the site keeps working even if the original blog goes away.

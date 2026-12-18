REDPEN — Independent Digital Journal (landing page)
===================================================

OPEN LOCALLY
  Double-click index.html. No build step, no backend.

FILES
  index.html        Page markup, SEO and Open Graph metadata
  style.css         Styles (mobile-first)
  script.js         Menu, year, current-section highlight, Blogger feed
  config.js         Official links and feed settings
  assets/           favicon.svg, hero.svg, og-image.png

GITHUB PAGES
  1. Create a repository and upload the contents of this folder (index.html at the root).
  2. Settings > Pages > Deploy from branch > main / root.

OFFICIAL LINKS
  Blog:      https://redpen-resistance.blogspot.com/
  Instagram: https://www.instagram.com/redpen_resistance
  Facebook:  https://www.facebook.com/profile.php?id=61591523680007
  The links are written directly into index.html so they work even without JavaScript.
  If you change them, update index.html and config.js.

LATEST POSTS
  script.js reads the blog's public Blogger feed and shows real titles and dates.
  If the feed cannot be loaded, the page shows a link to the blog instead.
  Nothing is invented.

BEFORE PUBLISHING
  - Open Graph image: social sites need an absolute URL. Once you know your final
    address, change content="assets/og-image.png" in index.html to the full URL
    (for example https://yourname.github.io/redpen/assets/og-image.png).
    Also update the og:url and canonical tags if the site is not hosted on the blog.
  - Fonts (Newsreader, Public Sans, Noto Serif Bengali, Hind Siliguri) load free from
    Google Fonts. Offline, the page falls back to system serif and sans-serif fonts.

PARASHAT HASHAVUA — WEBSITE, FIRST VERSION
================================================

What this is
------------
A small static website: one page per weekly Torah portion, each holding
the reading PDFs, the full Hebrew audio, and the nine one-page extras.
Built November 1, 2026. NOT published yet — these files are the upload
package, nothing here is live on the internet until you upload it.

Contents
--------
index.html                  Home page, list of portions
vayera.html                 Parashat Vayera page (example portion)
vayera/                     Vayera kit files
  vayera-reading-large-print.pdf    (18 pages, pointed Hebrew)
  vayera-reading-compact-print.pdf  (7 pages, print version)
  vayera-full-reading.mp3           (17:12, all 147 verses)
  extras/                   Nine one-page PDFs
chayei-sara.html              Parashat Chayei Sara page (second portion)
chayei-sara/                  Chayei Sara kit files
  chayei-sara-reading-large-print.pdf    (12 pages, pointed Hebrew)
  chayei-sara-reading-compact-print.pdf  (5 pages, print version)
  chayei-sara-full-reading.mp3           (12:03, all 105 verses)
  extras/                   Nine one-page PDFs
images/vayera-illustration.png      Artwork shown on the Vayera page
images/chayei-sara-illustration.png Artwork shown on the Chayei Sara page
toldot.html                   Parashat Toldot page (third portion, added November 13, 2026)
toldot/                       Toldot kit files
  toldot-reading-large-print.pdf         (12 pages, pointed Hebrew)
  toldot-reading-compact-print.pdf       (5 pages, print version)
  toldot-full-reading.mp3                (12:42, all 106 verses)
  extras/                   Nine one-page PDFs
images/toldot-illustration.png      Artwork shown on the Toldot page (cropped from the illustration extra: Isaac blesses Jacob, Genesis 27:18-29)
vayetzei.html                 Parashat Vayetzei page (fourth portion, added November 29, 2026)
vayetzei/                     Vayetzei kit files
  vayetzei-reading-large-print.pdf       (17 pages, pointed Hebrew)
  vayetzei-reading-compact-print.pdf     (7 pages, print version)
  vayetzei-full-reading.mp3              (16:39, all 148 verses)
  extras/                   Nine one-page PDFs
images/vayetzei-illustration.png    Artwork shown on the Vayetzei page (Jacob dreams of the ladder, Genesis 28:11-12)
vayishlach.html               Parashat Vayishlach page (fifth portion, added November 29, 2026)
vayishlach/                   Vayishlach kit files
  vayishlach-reading-large-print.pdf     (17 pages, pointed Hebrew)
  vayishlach-reading-compact-print.pdf   (7 pages, print version)
  vayishlach-full-reading.mp3            (16:41, all 153 verses)
  extras/                   Nine one-page PDFs
images/vayishlach-illustration.png  Artwork shown on the Vayishlach page (Jacob wrestles at the river, Genesis 32:25-29)

How to publish it free (Cloudflare Pages)
------------------------------------------
1. Create a free account at dash.cloudflare.com (no card needed).
2. Go to Workers & Pages, then "Create application", then Pages,
   then "Upload assets".
3. Drag this whole folder (or the zip) in, give the project a name,
   and deploy. You get a free address like your-site.pages.dev.
4. Later, a custom domain can be added free in the same dashboard.

Adding a new portion each Friday
--------------------------------
1. Create a folder for the portion (for example: chayei-sara/).
2. Put its two reading PDFs, audio, and nine extras inside.
3. Copy vayera.html to the new portion's page and change the title,
   dates, verses, and file links.
4. Add one entry to the Portions list in index.html.
5. Re-upload the folder to Cloudflare Pages.

Notes
-----
- Vayera carries the October 31 kit: quiz in English, words page with
  written translations. Its candle-lighting times were switched to
  Jerusalem on November 5, 2026. From Chayei Sara
  onward, kits follow the updated format: quiz in Hebrew, word
  meanings as sketches, Jerusalem candle-lighting times.
- Total size of this package: about 77 MB uncompressed (about 76 MB as a zip).
  Largest single file is the audio at about 7 MB — well under Cloudflare
  Pages' 25 MB per-file limit. No bandwidth cap applies to static files.

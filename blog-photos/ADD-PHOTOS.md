# blog-photos

Image files for the photo blog live here. Everything is served straight from the
repo — the blog's security policy (Content-Security-Policy in `blog.html`) only
allows same-origin images, so photos must be committed here, not hot-linked from
another site.

## Add a photo to the "Recent frames" feed

1. Drop the image in this folder, e.g. `2027-03-14-gtr.jpg`.
2. Add an entry to the **top** of `../photos.json` (newest first):

   ```json
   [
     {
       "src": "blog-photos/2027-03-14-gtr.jpg",
       "alt": "Silver GT-R at dusk",
       "caption": "Dusk pull-up",
       "date": "Mar 2027"
     }
   ]
   ```

   `src` and `alt` are required. `caption` and `date` are optional (shown on hover
   and in the lightbox). Optional `width`/`height` numbers help avoid layout shift.

## Add a full post (the "Recent posts" section)

Posts are written directly in `blog.html` between the `<!-- POSTS:START -->` and
`<!-- POSTS:END -->` markers. Copy the commented template just above those markers,
put your images in this folder, and point the `src` attributes here. Only the newest
post lives there: move the one it replaces to the top of the gallery, between the
`<!-- GALLERY:START -->` and `<!-- GALLERY:END -->` markers.

## Tips

- Keep files reasonably sized (long edge ~1600px, compressed) so the page loads fast.
- Full-size exports can go in `originals/`. Git ignores that folder, so they stay on your computer and never get published.
- Use lowercase, dash-separated names: `2027-05-30-import-alliance-01.jpg`.

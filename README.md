# quinn.ie

Landing page for quinn.ie: a static one-pager linking to Andy's projects
(Fógra and Áinle on its subdomains, Mortar on mortar.ie).

Trail-map theme built around trail running in the Tatras: paper texture,
topographic contours, and the three projects laid out as waypoints along a route.

Hosted on GitHub Pages. No build step: `index.html` is the whole site, with
`assets/` holding the hero photograph, card illustrations, paper tile and
generated contour SVG. `CNAME` pins the custom domain; `.nojekyll` skips
Jekyll processing. Type is Anton / Oswald / Lora / Caveat, self-hosted as
latin-subset woff2 files in `assets/fonts/` (no third-party requests). Caveat
is subset to the glyphs of the footer's "Let's connect." only.
`assets/og.jpg` is the 1200×630 share image, cropped from the hero.

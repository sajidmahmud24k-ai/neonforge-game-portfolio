# assets/ — EMBERFALL images, video and audio

`../index.html` is the whole site; everything it shows lives here.
File names carry their version (`v11-`, `v12-`, `v14-`, `v15-`) because
each design round generated new art instead of overwriting the old.

## Used by the live site (80 files)

These are referenced by `index.html` directly or built by its JavaScript
(hero/stage/gallery/beast/devlog data). Do not rename or move them —
the live URLs point at these exact names. Older unprefixed files in this
list (for example `kael.webp`, `ashbound-army.webp`) are the error
fallbacks the page swaps in if a newer image fails to load.

- `ambient.mp3`
- `army-loop.mp4`
- `ashbound-army.jpg`
- `ashbound-army.webp`
- `bram-loop.mp4`
- `bram.webp`
- `explore-loop.mp4`
- `explore-sq.mp4`
- `feat-beast.mp4`
- `fight-kael.jpg`
- `fight-kael.webp`
- `fight-loop.mp4`
- `fight-sera.jpg`
- `fight-sera.webp`
- `fight-sq.mp4`
- `forge-loop.mp4`
- `hero-desk.mp4`
- `hero-portrait.mp4`
- `ilya.webp`
- `kael.jpg`
- `kael.webp`
- `keyart.jpg`
- `maren.jpg`
- `maren.webp`
- `sera-loop.mp4`
- `sera-sq.mp4`
- `sera.jpg`
- `sera.webp`
- `trailer-v13-poster.webp`
- `trailer-v13.mp4`
- `trailer.mp4`
- `v12-band-wide.webp`
- `v12-beast-eye.webp`
- `v12-devlog-combat.webp`
- `v12-devlog-forge.webp`
- `v12-devlog-map.webp`
- `v12-editions-bg-phone.webp`
- `v12-editions-bg.webp`
- `v12-gallery-bram-wall.webp`
- `v12-gallery-fight-kael.webp`
- `v12-gallery-fight-sera.webp`
- `v12-gallery-ilya-lantern.webp`
- `v12-gallery-maren-forge.webp`
- `v12-gallery-region-peaks.webp`
- `v12-gallery-region-vale.webp`
- `v12-gallery-sera-hunt.webp`
- `v12-gallery-shot-coast.webp`
- `v12-gallery-shot-forge.webp`
- `v12-hero-tablet.webp`
- `v12-map-world.webp`
- `v12-stage-kael.webp`
- `v12-stage-sera.webp`
- `v12-story1.webp`
- `v12-story2.webp`
- `v12-story3.webp`
- `v12-world-coast.webp`
- `v12-world-peaks.webp`
- `v12-world-vale.webp`
- `v13-archer.mp4`
- `v13-knight.mp4`
- `v14-beast-brute.webp`
- `v14-beast-eye.webp`
- `v14-beast-wraith.webp`
- `v14-bram.webp`
- `v14-fight-kael.webp`
- `v14-fight-sera.webp`
- `v14-forge.webp`
- `v14-hero-phone-kael.webp`
- `v14-hero-phone.webp`
- `v14-hero-wide.webp`
- `v14-ilya.webp`
- `v14-map.webp`
- `v14-maren.webp`
- `v14-story-army.webp`
- `v14-story-road.webp`
- `v14-world-coast.webp`
- `v15-bram.mp4`
- `v15-ilya.mp4`
- `v15-map.mp4`
- `v15-maren.mp4`

## Not used by the current site (73 files) — archive candidates

Earlier design rounds (mostly v11 and superseded loops/trailers). Nothing
in `index.html` references them. They are kept, not deleted: move them to
`assets/archive/` in one commit when ready, then re-check the live site.
Until that move happens they sit beside the used files above.

- `army-sq.mp4`
- `beast-brute.webp`
- `beast-eye.jpg`
- `beast-eye.webp`
- `beast-wraith.webp`
- `feat-fight.mp4`
- `feat-world.mp4`
- `fight-loop2.mp4`
- `fight-loop3.mp4`
- `hero-fg.webp`
- `hero-loop.mp4`
- `hero-loop2.mp4`
- `hero-loop4.mp4`
- `hero-portrait.webm`
- `hero-portrait2.mp4`
- `hero-portrait2.webm`
- `hero-poster3.webp`
- `hero-poster4.webp`
- `ilya-loop.mp4`
- `keyart.webp`
- `map-world.webp`
- `region-coast-a.webp`
- `region-coast-b.webp`
- `region-peaks-a.webp`
- `region-peaks-b.webp`
- `region-vale-a.webp`
- `region-vale-b.webp`
- `shot-coast.webp`
- `shot-forge.webp`
- `story1.webp`
- `story2.webp`
- `story3.webp`
- `trailer-final.mp4`
- `trailer-story.mp4`
- `trailer-world.mp4`
- `trailer2.mp4`
- `trailer3.mp4`
- `v11-beast-brute.webp`
- `v11-beast-eye.webp`
- `v11-beast-wraith.webp`
- `v11-devlog-combat.webp`
- `v11-devlog-forge.webp`
- `v11-devlog-map.webp`
- `v11-editions-wishlist-bg-wide.webp`
- `v11-editions-wishlist-bg.webp`
- `v11-gallery-bram-wall.webp`
- `v11-gallery-ilya-lantern.webp`
- `v11-gallery-maren-forge.webp`
- `v11-gallery-sera-hunt.webp`
- `v11-stage-bram.webp`
- `v11-stage-ilya.webp`
- `v11-stage-kael.webp`
- `v11-stage-maren.webp`
- `v11-stage-sera.webp`
- `v11-trailer-poster-wide.webp`
- `v11-trailer-poster.webp`
- `v11-world-coast.webp`
- `v11-world-peaks.webp`
- `v11-world-vale.webp`
- `v12-beast-brute.webp`
- `v12-beast-wraith.webp`
- `v12-hero-phone.webp`
- `v12-hero-wide-1280.webp`
- `v12-hero-wide.webp`
- `v12-stage-bram.webp`
- `v12-stage-ilya.webp`
- `v12-stage-maren.webp`
- `v12-trailer-poster.webp`
- `v12-trailer-story-poster.webp`
- `v12-trailer-world-poster.webp`
- `veo2-bram.mp4`
- `veo2-ilya.mp4`
- `veo2-maren.mp4`

`keyart.jpg` is also the social-share (og:image) picture and the
profile README thumbnail — it must stay at this exact path.

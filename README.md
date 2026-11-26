# Cantwell Family Lawyers — design preview

Watermarked design preview of a site for **Cantwell Family Lawyers**, North Melbourne.

- **Live preview:** https://cremasc0.github.io/cantwell-family-lawyers-melbourne/

> **This deployment is a design demonstration, not a live site.** It is not operated by,
> endorsed by, or affiliated with the practice.

## What was done

This repo adds the demo watermark layer to the supplied file and nothing else — no content
alignment, no copy or claims changes.

| Where | What it does |
| --- | --- |
| `<head>` | `[DEMO]` title prefix; `noindex, nofollow, noarchive, nosnippet, noimageindex` |
| Banner | Blue bar above the header stating it is a design preview. Sits in normal flow, so it scrolls away with the page and leaves the sticky header unobstructed |
| Overlay | Fixed, tiled `DEMO / DESIGN PREVIEW` watermark at 5.5% opacity, `pointer-events: none` so the form and the Quick Exit control stay fully usable |
| Print | A `SPECIMEN ONLY — NOT A VALID CANTWELL FAMILY LAWYERS FORM` strip inside Form CFL-01, since the print stylesheet isolates that sheet |
| Footer | Disclaimer naming the demo nature and the source of the practice information |

### Removing demo mode

Search for `[DEMO LAYER` and delete all four blocks, then drop the `<meta name="robots">`
tag and the `[DEMO]` prefix in `<title>`.

## Still to do on this file

Not touched, because this task was watermark-only:

- The utility bar still shows the placeholder text **"Insert exact logo image"**.
- Content has not been checked against the practice's live site.
- The banner does not auto-hide on scroll the way the other two previews do; the sticky
  header on this page would need offsetting for that to work.

## Hero photograph (Fig. 01)

`assets/hero-melbourne.jpg` is the supplied black-and-white Melbourne skyline, cropped to
the 4:3 hero mount and saved at 2× (716×538) for retina screens. The source was 852×269 —
a 3.17:1 panorama — so a 4:3 window can only show a 358px-wide slice; the left slice was
chosen because it keeps St Paul's spire, the tower cluster and the river reflections.

The frame's inline linework illustration and its load/replace/remove controls are hidden
by the `has-photo` state, which is what the page's own photo code toggles.

Source resolution is the limit here: an 852px-wide panorama cannot fill a 430px-wide hero
at 2× without upscaling. A higher-resolution original, or a wider hero mount, would look
sharper.

## Deployment

Hosted with **GitHub Pages** from the `main` branch, repository root. Any push to `main`
republishes the site.

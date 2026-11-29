# Brand assets

[Organization profile](../profile/README.md) · [Brand rights](../BRANDING.md) · [Documentation license](../LICENSE)

The supplied [malystack-concept.svg](malystack-concept.svg) is the approved source for the geometric M and lower chevron. Its geometry is preserved. The previous stacked-layer placeholder has been replaced at the existing [primary logo path](logo.svg), so existing references pick up the supplied mark. The uploaded source is retained unchanged.

## Asset inventory

- [Primary logo](logo.svg) — graphite square and off-white mark; copied from the supplied vector.
- [Light-background logo](brand/logo-light.svg) — graphite mark on off-white.
- [Dark-background logo](brand/logo-dark.svg) — off-white mark on graphite.
- [Light-background wordmark](brand/wordmark-light.svg) and [dark-background wordmark](brand/wordmark-dark.svg) — the approved mark with lowercase malystack lettering.
- [Organization avatar](brand/avatar.png) — 512 × 512 PNG for manual upload in organization settings, with a graphite canvas for a clean circular crop.
- [Organization profile banner](brand/profile-banner.svg) — 720 × 192 self-contained SVG with the mark, wordmark, and tagline.

The roadmap keeps a local copy of the profile banner as `assets/header.svg`. A local copy lets its pull request and future clones render independently; update both copies together.

## Visual direction

- Graphite: `#14171B` — primary background and light-surface mark.
- Off-white: `#F5F7FA` — primary lettering and dark-surface mark.
- Steel: `#71717A` — reserved neutral for supporting graphics.
- Slate: `#64748B` — restrained accent when needed.

The current assets use graphite and off-white only. No accent is needed for the README headers. Preserve the supplied path geometry, avoid gradients and decorative additions, and leave clear space around the mark. Use lowercase malystack and the tagline “Build better systems.”

## Typography and provenance

Wordmarks use Geist Regular; the tagline uses Geist Mono Regular. Lettering is converted to SVG paths so there are no external font requests, embedded font files, or assumptions about installed reader fonts. Accessible titles and descriptions identify every SVG; substantive content and the tagline remain readable in Markdown as well.

Fonts were obtained from [vercel/geist-font](https://github.com/vercel/geist-font/tree/ef2597cfc42f4797676df105517ccc0a1cfa6569), commit `ef2597cfc42f4797676df105517ccc0a1cfa6569`:

- `fonts/Geist/ttf/Geist-Regular.ttf`
- `fonts/GeistMono/ttf/GeistMono-Regular.ttf`

The original font copyright and SIL Open Font License are preserved in [Geist-OFL.txt](licenses/Geist-OFL.txt). No font binaries are distributed. Third-party font rights remain separate from malystack's brand-asset reservation.

## Updating assets

The supplied source is the authority for the logo. Keep its paths, stroke width, joins, and cap style unchanged when producing variants; change only the foreground and background colors. Use the existing variant SVGs as small, editable vector sources.

To revise a wordmark or header, use the pinned Geist fonts in a vector editor, convert the lettering to outlines, and preserve the SVG title and description. Re-export the organization avatar directly from the primary vector at 512 × 512 pixels on a graphite canvas. Keep the roadmap header byte-identical to `brand/profile-banner.svg` and preserve the font notice in both repositories.

No asset-build dependencies or runtime font files are required by either repository.

Review geometry, dimensions, light/dark surfaces, narrow layouts, accessible descriptions, and PNG output after any change. The README header uses an opaque graphite canvas that works in either GitHub theme. Markdown inherits GitHub's own typography and theme; no custom CSS or website is required.

## Rights

Logo, wordmark, avatar, and banner assets remain excluded from CC BY 4.0 under the existing [branding notice](../BRANDING.md): all rights reserved to the extent applicable. This guide changes no licensing or legal policy and claims no trademark registration. Preserve third-party notices when redistributing applicable materials.

# Changelog

All notable changes to this project are documented in this file.

Changes are organized into the following categories:

- **Added:** New features or functionality introduced to the project.
- **Changed:** Modifications to existing functionality that do not add new features.
- **Fixed:** Bug fixes that resolve issues or correct unintended behavior.
- **Removed:** Features or components that have been removed from the project.

## [Unreleased]

- Changes for the next release are available in development branches.

## [v2.1.1] - 2026-12-31

> [!NOTE]
> The page looks the same. See
> [issue #9](https://github.com/dileepadev/links-dileepa-dev/issues/9).

### Changed - v2.1.1

- Astro 7.2.10 → 7.5.5 and Vite 8.4.6, with the affected transitive packages. Seven reports remain,
  in Astro's SVG optimiser and the Tailwind typography plugin. Both run only at build time, on this
  repository's own files, and neither has a compatible fix yet.

### Fixed - v2.1.1

- The structured data lists the profile links again. `sameAs` was empty, because the layout read the
  link groups as if they were links.

## [v2.1.0] - 2026-11-02

### Added - v2.1.0

- Floating back-to-top button with the main site's reading-progress ring,
  responsive sizing, keyboard focus and reduced-motion support.
- QR preview zoom controls from 50% up to the largest size that fits the window, opening at up to 520px so a shared code reads across a room, with a percentage readout
  and keyboard focus kept inside the dialog. The code is never cut off or scrolled.

### Changed - v2.1.0

- Match the main site's copy behaviour: two-second success tick on the pressed
  button, polite screen-reader confirmation, fallback copying and failure-only toast.
- Match the main site's footer typography, legal/meta alignment, spacing,
  external-link arrows and panel treatment in both themes.
- Link the footer version to its matching GitHub release, with the main site's
  tag icon; match its Get in touch button and main-site contact destination.
- Match the main site's sticky profile panel, edge-to-edge desktop portrait and
  soft surfaces, with a compact profile panel above the grouped links on mobile.
- Adopt the monochrome design contract: medium-weight headings, three text
  contrast levels, capsule controls and panel/card surfaces in Carbon and Paper.
- Links and 404 pages, identity and link panels, capsule actions, QR modal and copy feedback.
- Match the website's rail sizes in the profile panel: 1.625rem name with -0.035em tracking,
  category pills at the same padding and line height, the same height-aware spacing, and a
  portrait frame that gives up height before anything below it, down to 13rem.
- Centre the profile panel's role and description below 1024px (the token sheet's 68ch paragraph
  cap left them off-centre) and start the panel on the same edge as the header and the links
  panel.
- Match the website's text and link arrows: group labels in the section-label style, link names
  at the tile-title size, and the website's icon arrows (↗ off the page, → for email).
- Profile panel reads "AI Engineer, Sri Lanka".
- Correct the README, AGENTS and TODO to the released state.
- Refresh the served OG card and portrait favicon set from the canonical root.
- Drop the vendored `docs/brand/` folder (logo, icons, covers and a second copy of the OG card and
  favicons). Only `public/` serves the OG card and favicons; the originals stay in `dileepadev`.
- Record the exact vendored source and font-loading adaptation; update release
  scope, package/lockfile version and repository instructions.

## [v2.0.0] - 2026-09-02

### Added - v2.0.0

- `@astrojs/sitemap`, generating `sitemap-index.xml`
- `robots.txt`
- Prettier with the Astro plugin
- Person and WebSite JSON-LD, matching the shape `dileepa-dev` builds
- `src/icons/link-icons.ts` - a maintainable icon set keyed by name, replacing inline SVG
  strings in the data file
- The "AI Engineer" role label under the hero name
- Links grouped by category (Site, Social, Contact) in `links.json`
- A QR code action on every link card: click to see the link as a scannable code in a modal,
  rendered client-side with `qrcode-generator`
- The radial spotlight theme transition, ported from `dileepa-dev`'s `ThemeToggle.tsx`, with the
  same instant-swap fallback for unsupported browsers and reduced motion
- Footer "Source" and version links, matching `dileepa-dev`'s `.footer-meta` treatment
- `docs/brand-tokens.css` and `docs/brand/` (icons, covers) vendored alongside `DESIGN.md`,
  `docs/brand-guide.md`, and `docs/design-system.md`, completing the mirrored doc set

### Changed - v2.0.0

- Astro 5.17.1 → 7.2.10, done as its own commit ahead of the rebrand
- Tailwind CSS 4.1.x → 4.3.x
- Full rebrand against the v2.0.0 design system: brand tokens vendored from
  `dileepadev/docs/brand/brand-tokens.css`, Manrope + JetBrains Mono at weights 400/500/700,
  emerald as the only accent, the platform's lockup, nav, card and theme-toggle treatment
- `src/data/links.json` - inline SVG strings replaced with icon keys; the Blog entry repointed
  from `blog.dileepa.dev` to `dileepa.dev/blog` ahead of the blog's decommission (#3); restructured
  into named groups instead of one flat list
- Theme toggle now persists under the shared `dileepa-theme` storage key and keys off
  `data-theme`, matching every other platform surface
- The API-integration question is closed: link data stays static in `links.json`
- `README.md` trimmed to stack, features, and getting started - brand and design-system detail
  moved to `AGENTS.md`, where the rest of the platform's agent-facing documentation lives

### Fixed - v2.0.0

- The hero role and lead paragraphs no longer drift left of centre above roughly 580px viewport
  width - the token sheet's `p { max-width: 68ch }` was overriding their centring
- Restored the space between the last link card and the footer, lost to a
  `.link-group:last-of-type` selector that never matched (`QrModal` and `#toast` are also
  `<div>`s after it in the DOM)
- The Facebook link now points at `facebook.com` rather than `www.facebook.com`

### Removed - v2.0.0

- `src/components/Welcome.astro` and `src/styles/components/welcome.css` - unused Astro
  starter scaffolding
- Microsoft Clarity and Google Analytics tags
- v1 brand assets: navy/silver palette, Inter font, the old profile and banner images
- `public/images/favicon.ico`, an unreferenced duplicate of `public/favicon.ico`

## [v1.0.0] - 2026-03-08

### Added - v1.0.0

- Set up Astro project structure
- Add Tailwind CSS
- Configure layouts and global styles
- Add light and dark theme mode support
- Add brand theme
- Add home page (links landing page)
- Display social media and external links
- Add version to the footer
- Custom 404 page
- Optimize spacing and layout for mobile devices
- Ensure accessible link styles and focus states
- Improve link card hover and active interactions
- Implement reusable link/card components
- Implement basic routing and navigation
- Ensure responsive design across devices
- Respect system theme preference where possible
- Configure SEO basics (meta tags, social preview)
- Add README with setup and usage instructions
- Add analytics and monitoring:
  - Microsoft Clarity
  - Google Analytics
- Add links:
  - Website
  - Blog
  - Links
  - GitHub
  - LinkedIn
  - X (Twitter)
  - Instagram
  - YouTube
  - Facebook
  - Email

<!-- e.g., -->
<!-- Unreleased -->
<!-- v2.0.0 -->
<!-- v2.1.1 -->
<!-- v2.1.0 -->
<!-- v1.0.0 -->
<!-- v0.0.1 -->

[Unreleased]: https://github.com/dileepadev/links-dileepa-dev/branches
[v1.0.0]: https://github.com/dileepadev/links-dileepa-dev/releases/tag/v1.0.0
[v2.0.0]: https://github.com/dileepadev/links-dileepa-dev/releases/tag/v2.0.0
[v2.1.0]: https://github.com/dileepadev/links-dileepa-dev/releases/tag/v2.1.0
[v2.1.1]: https://github.com/dileepadev/links-dileepa-dev/releases/tag/v2.1.1

# REF Builders website: Version 1 (Light)

This is the handoff for continuing the **Version 1 (Light)** build in Claude Code. It stands on its own and doesn't depend on the other version's folder.

- **Client:** REF Builders (RObedgardflam Corporation DBA REF Builders), a residential and commercial general contractor in Campbell, CA.
- **Podio item:** https://podio.com/outsource-plug/website-ticketing/apps/web-dev-accounts/items/95
- **Podio task (assigned to John Tubay):** https://podio.com/tasks/320005269, "REF Builders | Website Development"
- **Status:** first-build HTML prototype. All copy is a developer draft for Gelmarc's audit. Nothing is published. Not yet reviewed by Aryan, Mary or Anthony.
- **Sibling version:** Version 2 (Dark), ref-builders-v2-dark. It has the same layout and content; only the color theme differs.

## Rules this build must follow
Every change must follow both workflows. Re-check the build against them before showing anything.
1. **Aryan's Developer Layout Workflow:** https://docs.google.com/document/d/13S1iT7avVAWgXMc8UTiTb_Lo_CzG9QJB3bpbaW4jy7E/edit (header, hero, homepage order, forms, footer, page types, legal).
2. **Gelmarc's SEO Workflow and page templates:** https://docs.google.com/document/d/1vcfNmyldq5y0H_mADSxokD2qe-twiWL6KUfbT4_yVi4/edit (section order per page, FAQ counts, metadata, headings).

The key rules already applied, which you should keep:
- **Pages:** exactly the 25 in the Podio Website Pages doc (https://docs.google.com/document/d/1zycOmfqc9XPYibUX6th_TFWyaJ3xFSQb4bzMpcVB1nY/edit), plus Privacy and Terms. Don't add pages.
- **Menu:** Home, About (with FAQs and Blogs in its dropdown), Services, Projects, Service Areas, Contact. Every parent has a dropdown. There is one header button, and it goes to `contact.html#form`.
- **Hero:** full-screen muted looping video with only an H1, a subtitle and one button.
- **Homepage order:** About, Why choose us, Services, How we work, Service areas, Featured projects, FAQ (10), then the footer form band. Professional Affiliations and Reviews are left out because nothing is verified for either.
- **FAQs:** 10 on every non-project page, 20 on `faqs.html`, and none on Projects or project pages.
- **Footer form band** on every page except Contact, which has its own form and no band.
- **Form:** two SMS boxes, non-marketing first. Both are required and start unticked, with the paid ads team's wording and daily frequency. Privacy and Terms links go under the submit button.
- **Footer credit, exactly:** `© 2026 REF Builders | Designed & Managed by Apex Operations`, with "Apex Operations" linking to https://apexops.agency.
- **Banned:** em dashes, hover zoom on images, tilted cards, marquees, a giant footer wordmark, and any fact that isn't in Podio.
- **Headings:** one H1 per page, no skipped levels. The generator sentence-cases H1 and H2.

## Verified facts (Podio onboarding form and brief only)
- Phone (831) 566-9040 (`tel:+18315669040`). Owner (669) 299-9204. Email refbuilders@gmail.com.
- Address: 710 E McGlincy Ln, Ste 109, Campbell, CA 95008.
- Instagram https://www.instagram.com/refbuilders/ and Yelp https://www.yelp.com/biz/ref-builders-campbell.
- Coverage: Santa Clara County, San Mateo County, Alameda County and San Francisco. City pages: Palo Alto, Stanford, Redwood City, Saratoga and Los Gatos.
- People: Roberto Flamenco (owner, 25+ years, rough construction) and Paula (finishes).
- Services (8): Full Home Remodeling, New Home Construction, Kitchen Remodeling, Bathroom Remodeling, Home Additions, ADU Construction, Commercial Construction & Tenant Improvements, Fire Restoration & Reconstruction.

## Project structure
```
ref-builders-v1-light/
  CLAUDE.md              this handoff
  build/
    theme.py             THEME = "light"
    content.py           all page copy: services, cities, projects, blog posts, FAQs
    build.py             static site generator; writes every page into ../site/
    make-hero-video.sh   turns a Drive drone clip into the hero video (needs ffmpeg)
  site/                  generated output; open site/index.html
    assets/css/site.css  design system (base)
    assets/js/site.js    menu, reveals, service explorer, accordion, slider, form validation
    assets/img/          webp photos (1800px and -sm 900px), logos, favicon, hero poster
    assets/video/ref-hero.mp4
```
**How to work:** edit copy in `build/content.py`, page markup in `build/build.py` and styles in `site/assets/css/`. Then run:
```
cd build && python3 build.py      # rebuilds all 27 HTML pages in ../site
```
Don't hand-edit the generated `site/*.html` files, because the next build overwrites them.

## Design system (Version 1 (Light))
**Dec 2 split:** the inner pages (everything except the homepage) use the pushed "design refresh" look from `site.css` only: dark full-screen heroes, inset dark panels with photo backgrounds, explore cards, dark form band. The theme stylesheet below loads on the **homepage only** (`head()` adds it when `canon == ""`).
**Homepage look: "Warm editorial" + Vericlean ideas**, set by `STYLE = "editorial"` in `build/theme.py`: framed hero video, equal photo tiles, a horizontal service rail (`svc_rail()`), photo stage with floating cards and a rotating seal (`seal()`), FAQ photo with badge and numbered questions, dark closing band with a white form card.
- `site/assets/css/theme-editorial.css`: cream and champagne surfaces, light oversized headlines, numbered letter-spaced labels in gold-taupe, soft 14-18px photo corners, pill buttons without the arrow circle, captions under photos, and inner heroes with the title on cream above an edge-to-edge photo.
- The earlier "Light architectural" look is kept in `site/assets/css/theme-light.css`; set `STYLE = "light"` and rebuild to switch back. Notes for that look follow.

**Alternative V1 look: "Light architectural"** (so V1 clearly differs from V2 dark)
- Lives in `site/assets/css/theme-light.css`, loaded after `site.css` (the same pattern as V2's `dark.css`).
- Palette (theme-light `:root`): paper `#fbfaf7`, stone `#f2efe9`, ink `#1b1e1c`, hairline `rgba(27,30,28,.13)`, red `#c8141b` as a fine accent. No dark panels: former `.sec--dark` sections and the footer form band are light stone sheets with a washed project photo and a faint red glow.
- Crisp geometry: 6px / 4px / 3px corners, rectangular buttons, a full-width header bar (white when scrolled), blueprint grid surfaces and hairlines between sections.
- Section labels are numbered at build time ("01", "02" ... inside `<main>`); the second phrase of a heading (`<em>`) is solid red.
- The logo's house line (`house()` in build.py) frames the hero copy, the homepage About photos, and sits as a watermark in panels and the form band.
- Inner pages: light "drawing sheet" hero with a framed photo, tags and an "On this page" list built from the page's H2s.
- The footer is light and uses the dark logo (`ref-logo.png`).
- The notes below describe the shared base in `site.css`; theme-light overrides its shapes and colors.

Shared components (in `site.css`, defined once for both versions):
- Floating pill header with a blur effect. It's see-through over the home hero and becomes a dark bar once you scroll.
- Rounded corners: 28px for large panels, 20px for cards. Eyebrows are small pills with a red dot.
- Buttons are red pills with a dark arrow circle; `.btn--light` is the white variant.
- Home components: `.ab` (About, with a floating 25+ badge), `.vcards` (four staggered value cards), `.sx` (service explorer: hovering a tile swaps the large photo), `.scards` (six step cards with red number badges), `.mappanel` (dark map with a city list), `.inset` (featured-projects drone panel with glass cards).
- Motion (Dec 2, modelled on the Pruneyard build): headings blur in word by word (`data-split`); all other text blurs in and rises as staggered blocks (`.rv`, plus `.tx` added by site.js to untagged text); photos mask-wipe up from the bottom while settling from 1.25x (`.wipe`); Lenis smooth scroll (loaded from unpkg, mouse and trackpad only); homepage hero video zooms in on load and shrinks into a rounded frame on scroll; homepage form band zooms up as it scrolls in; light parallax (`data-para`). Tilted entrances from the reference are left out (tilted cards are banned). All of it respects reduced motion.
- Fonts: Outfit for headings and Inter for body, both from Google Fonts. There's no brand font guide, so the headings use a sans serif as the rules require.

## Open items before handoff or launch
1. **Hero video.** It's currently a slideshow built from the media-shoot photos. Download `DJI_20261117112411_0164_D.MP4` from the Drive drone folder (an 18-second descent toward the finished home). Then run `./build/make-hero-video.sh /path/to/DJI_..._0164_D.MP4 1 14`. The backup clip is `DJI_20261117112321_0163_D.MP4`.
2. **Logo.** There's no official file in Podio or Drive; the current one was captured from refbuilders.com. Ask Mary to get the vector file.
3. **Privacy and Terms.** REF has no entry in the paid ads master, so these adapt the standard contractor format. The paid ads team needs to review them, and the effective date is a placeholder.
4. **Project photos.** Both project placeholders use the Nov 17 shoot (one house), with the house number blurred. Replace them with Paula's organized Dropbox photos once they arrive, and confirm the project names with Gelmarc.
5. **Commercial and fire pages** use residential photos for now.
6. **License.** The logo shows LIC #977818, but Podio has no license field, so the license isn't shown anywhere else until Mary confirms it.
7. **Google Business Profile.** The link isn't confirmed as verified, so it's left out.
8. **Content route.** Gelmarc audits all copy; this is the developer draft.
9. **Branding check.** REF is pre-branded per Mary (Nov 9), so the build goes straight to the developer.

## Next steps (Aryan's workflow)
1. Present Version 1 (light) and Version 2 (dark) to Anthony as the two homepage directions, and get his pick.
2. Push the chosen version to an Apex GitHub org repo and deploy a staging preview on Vercel, Cloudflare Pages, Hostinger or GitHub Pages. Put both links in the Podio project fields and leave a Podio note each night.
3. Run QC (section 12 of Aryan's workflow) at 1440px, 768px and 390px: no console errors and no sideways scroll. Check that the menus and forms work, and aim for 90+ on accessibilitychecker.org.
4. Port to Duda: save a native Site Backup first. Use one HTML element per section, put the header and footer in Duda's global header and footer, CSS in site.css under Developer Mode, and media in the File Library. Wire the forms to a hidden Duda form with default notifications. **Never publish** until Aryan types "publish REF Builders".
5. Once it's on Duda, assign Gelmarc the content and SEO audit task.

## QC script idea
Playwright and Chromium work in Claude Code. Screenshot each page at 1440px and 390px and check:
- `document.documentElement.scrollWidth - innerWidth === 0`
- exactly one `<h1>` per page
- the FAQ count (`.acc__i`)
- that every internal `href` resolves to an existing file

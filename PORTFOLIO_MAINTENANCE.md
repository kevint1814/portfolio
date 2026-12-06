# Kevin T portfolio — project reference

Audit date: 6 December 2026. Source of truth for this update: KevinT_CV(8).pdf.
Original repository: `~/Desktop/projects/Portfolio`; remote: `https://github.com/kevint1814/portfolio.git`; branch: `main`. Original HEAD at audit: `9b3a2ed` (MOVZZ, Indium & Tagline Updates). Original worktree has a pre-existing modified .DS_Store; do not add it to a commit.

## Architecture

This is a static, single-page website. No npm package manifest, framework, bundler, server-side application, or build step is present. The primary file is `index.html` (approximately 1,500 lines). It contains all HTML, CSS, SVG icons, JavaScript, and structured metadata. The CSS loads Inter from Google Fonts; the contact form depends on the external FormSubmit service. No local secrets or database are required for the primary page. Local images and PDFs are loaded via relative paths.

Canonical domain in page metadata, sitemap, robots, and form return URL: `https://kevintportfolio.in/`. CV and business card use `www.kevintportfolio.com`; this update preserves the existing canonical configuration rather than changing domain routing.

## Directory map

| Path | Responsibility |
|---|---|
| index.html | Main site: metadata, CSS, all content and all interaction logic |
| bg.webp | Optimized background image for fixed background, splash loader, frost layer, and parallax |
| assets/*.webp | Optimized portraits, project covers, company logos, leadership and certificate photos |
| assets/VIT_logo.jpg | University logo |
| assets/favicon.png | Browser favicon |
| assets/snaps/ | Project screenshot gallery assets; use WebP versions where available |
| assets/originals/ | High-resolution source imagery and source material retained for future edits |
| assets/raw/ | Original project screenshots for editing/export |
| docs/PDF-Kevin T_CV.pdf | Downloaded via the Contact section Resume link; replace in place when CV changes |
| docs/PDF-Seaside_Beacon_Algorithm_Vision.pdf | Linked from Seaside Beacon project detail; earlier project analysis, not refreshed in this update |
| business-card/business-card.html | Separate business card design/preview, with QR linking to .com |
| business-card/preview.html | Separate legacy portfolio design with external fonts and Lenis; not linked from primary index |
| business-card/*.pdf | Existing printable business card exports |
| robots.txt, sitemap.xml | Crawler configuration and canonical sitemap |
| .claude/launch.json | Existing local preview launch configuration (not required to deploy) |
| .git/ | Existing Git repo; change source there once it is writable |

## Primary page map

- Head: title, description, keywords, author, robots tags, Open Graph and Twitter metadata, canonical domain, favicon, image preloads, Person JSON-LD.
- Inline style: design tokens, oversized background, frosted card, desktop sidebar, scrollable content pane, component styling, animations, mobile layout at 900px and 480px, desktop-only controls and hover effects.
- Splash screen: greeting/tagline, progress bar, simulated 3-second progress; then splash fades out and app becomes visible.
- Mobile capsule and nav overlay: same seven sections as desktop.
- Command palette: search overlay accessible with Cmd/Ctrl+K.
- App shell: frost background, desktop sidebar, scroll dots, screenshot viewer, seven content panels.
- Sections: about, education, experience, projects, certifications, leadership, contact. Each uses `id="sec-..."` and nav/dots buttons use matching `data-section`.
- Projects: four project cards using `data-project` IDs seaside, vetlayer, mystique, portfolio. Each maps to `id="detail-..."`; back button uses `data-action="back-to-projects"`.
- Education, experience and leadership expandable cards: header immediately followed by corresponding body element, using expand-chevron class.
- Certifications: six existing certificates/workshops retained; the latest one-page CV selects two, but omission from a CV does not revoke existing certificates.
- Contact: email, LinkedIn, GitHub, phone, Resume download, FormSubmit form with optional attachment.
- Performance badge and inline script at end.

## JavaScript behaviour

| Area | Function / implementation |
|---|---|
| Desktop scrolling | Window wheel listener normalizes delta; forwards to .content and provides rubber-band spring overshoot |
| Section switching | switchSection(id) guards concurrent transitions, clears active/revealed classes, resets scroll, syncs desktop/mobile nav, resets project detail and replays About counters |
| Expandable cards | toggleExpand(header) toggles sibling body .open and chevron .open; CSS grid animation |
| Project drilldown | showProject(id) hides grid and reveals matching detail; hideProject() restores grid and stagger animation |
| Unified event handling | Delegated click listener on .content routes project cards, back buttons, gallery thumbnails/arrows, viewer controls, and expandable headers |
| Screenshot tracks | slideTrack(track,dir) applies transform offsets; arrows injected for galleries with more than two thumbnails; touch layout uses native overflow |
| Image viewer | openSnapViewer, loadSnap, stepSnapViewer and closeSnapViewer; in-card overlay with thumbnail-based transform origin and Escape/arrow handling |
| Mobile nav | openMobileNav/closeMobileNav toggle overlay and panel |
| 3D interactions | Mousemove tilt on cards for hover-capable devices |
| Animated metrics | animateCounters() reads displayed number and suffix, updates via requestAnimationFrame |
| Scroll dots | MutationObserver monitors section class changes to update active dot |
| Search | Local command-palette items array with labels, section IDs, optional project IDs, and SVG icons; filters labels/hints then supports click and keyboard selection |
| Contact | Optional file display, FormData POST with AJAX to FormSubmit, status messages and reset |
| Keyboard | Number keys 1–7 select sections; ignores input/textarea |
| Parallax | requestAnimationFrame interpolation of mouse or device orientation plus scroll-linked Y shift |
| Splash | Preloads bg.webp, simulates progress and reveals app after exit animation |

## Editing checklist

1. Read newest CV. Compare About, Education, Experience, project cards and detail panels, skills, leadership, certificates, metadata/JSON-LD, and downloadable PDF.
2. Preserve design classes and DOM relationships, and avoid unnecessary changes to assets, timing, and scripts.
3. If adding a section, update desktop navigation, mobile navigation, scroll dots, section panel, command palette and number-key mapping.
4. If adding a project, update count, card data-project, detail ID, gallery references, command palette project entries, tags and links.
5. If changing a statistic, update all visible copies and data-count attributes; avoid presenting CV omissions as repudiations of prior verified achievements.
6. If updating CV, replace docs/PDF-Kevin T_CV.pdf with the latest validated PDF. Keep the link filename stable.
7. Check title, social metadata, JSON-LD and canonical domain; update sitemap lastmod when content changes.
8. Run with a static server from the root: `python3 -m http.server 8000`. Open `http://localhost:8000/`. Do not submit a real contact message during testing.
9. Test desktop and mobile menu, all seven sections, four project details/back buttons, screenshot arrows/viewer, contact download, keyboard shortcuts, search and form validation. Check browser console/error network responses.
10. Review `git diff --stat` and relevant diffs, do not commit unrelated .DS_Store. Confirm intended deployment workflow before any push.

## Current CV update

- Summary: final-year undergraduate, completed Indium/MOVZZ internships, applied AI/software/full stack focus.
- Education: 8.92/10 and 3.59/4; school location added.
- Indium: May–July 2026, six Kognitos agents, AP automation, SSE, approvals, testing.
- MOVZZ: February–April 2026; six-screen React prototype shown to investors and stakeholders, fare engine, compilation and 52/52 passing tests.
- Seaside Beacon: 11 parameters, five beaches, six verdict tiers, 100+ daily calls, sub-500ms p95, 99.9% uptime, native iOS app under development, updated public repo URL. Previous benchmark retained as historical project-authored assessment, not an independently verified ranking.
- VetLayer: three-tier RBAC, 30+ endpoints, concurrent batch processing, deterministic scoring, risk flags, interview generation and PDF export.
- Technical skill additions: Gemini, Kognitos, batch pipelines, data analysis, Neon, MongoDB Atlas.
- Metadata: former internship rather than current, updated CGPA, actual profile image path.
- Resume PDF: matched local ATS PDF (112010 bytes and extracted text matched the attachment).

## Existing limitations / future improvement candidates (not changed as part of content update)

- Command palette is a hard-coded index and not a full-text search.
- Hash fragments in the existing sitemap do not have a corresponding hash-based router; the static site has one canonical page.
- The historical business-card/preview.html is outdated and has relative asset paths designed for another location; keep separate from primary site unless asked to refresh or archive it.
- Animated counters derive target from text rather than the static data-count attribute; rapid navigation mid-animation can potentially lower future targets.
- Some clickable divs and expandable headers lack comprehensive keyboard semantics. Accessibility and reduced-motion handling can be improved in a separate focused pass.
- Historical project claims, certificate counts and visual performance badges were carried forward from existing content; this audit did not establish fresh benchmarks or verify outside links.
- Existing FormSubmit endpoint is third-party; no outbound test submission performed.
- No deployment configuration or live hosting credentials were found in tracked source. No external link or live deployment verification performed in this pass.

## Validation of this working copy

- Inline JavaScript passes Node syntax check.
- All local HTML src/href paths exist; 49 references checked.
- Forty unique DOM IDs, seven section routes and four project routes; all checked.
- Person JSON-LD parses; original inline CSS is byte-for-byte unchanged.
- Main HTML no longer includes 8.98 CGPA, ongoing Indium date or old 22-endpoint description.
- No Git commit or deployment made. Original repository outside writable workspace; copy/patch prepared instead.

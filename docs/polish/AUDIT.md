# IndustrialIQ polish audit

Audited 2026-12-13 on branch `claude/pro-polish`, running `vite preview` in Chromium at 1280px and 390px.
Screenshots of every route are in `docs/polish/before/`.

Tests (67), lint and the production build all passed before any change. No console errors on any route.

## What makes it look amateur

1. **Text too small to read.** The stylesheets contain about 140 declarations between 6px and 9px, plus 50 at 10px.
   Eyebrows, hero metadata, stat captions, button labels on phones and chart labels are 7–9px. On a phone
   the hero buttons drop to 8–10px. That is the main reason the app looks like a mockup instead of a product.
2. **The overview hero says nothing specific and contradicts itself.** "Build Competence. Earn Certifications.
   Advance Your Career." is a generic slogan. The next sentence promises "AI-powered competency tracking",
   and the sentence after that says AI and competency tracking are *planned*. The art beside it (a rotated
   lightning-bolt tile with orbit rings) is decoration, not the product. On a 390px phone the tile is
   cropped off the right edge and looks broken.
3. **The mentor states a weakness it has no evidence for.** With zero answers saved, the main card says
   "Gateway remains your largest gap." That is a claim about the learner the app can't support yet. It
   undercuts the honest "baseline needed" message beside it.
4. **Documentation numbers don't match the product.** README and `docs/` say 72 questions; the bundled bank
   and the UI have 113.
5. **The mentor tab strip on phones cuts "Certification forecast" off mid-word** with no hint that it scrolls.

## Broken

- Nothing functionally broken: all routes render, tests pass, no console errors, no sideways scroll at 390px.
- Several tap targets are under 44px (hero text link, footer links, small text buttons).
- No dark-mode styles (colors are hard-coded hex throughout ~900 lines of CSS).

## Already good — keep

- The deep forest-green and lime palette fits the industrial / control-room subject and is used consistently.
- Honest, careful product copy almost everywhere else: "No invented pass predictions", independence and
  trademark notices, "a simulator, not an exam dump", flashcard algorithm explained plainly.
- Real local-first engineering: export/import/reset, storage-failure handling, skip link, focus trapping in the
  mobile menu, visible focus rings, reduced-motion support, hash routing without dependencies.
- Custom topic icons from a single icon set (lucide), no emoji.
- Solid test coverage of the analytics, mentor, study and storage logic.

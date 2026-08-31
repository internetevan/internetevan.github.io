# Portfolio Site

Personal portfolio, deployed via GitHub Pages. Vanilla HTML/CSS/JS, no build step.

## Design system
- **Type:** Fraunces (display/headings), Inter (body/UI), IBM Plex Mono (code, labels, small caps).
  Load via Google Fonts or self-host in /fonts.
- **Palette:** deep navy base, muted sage green accent. Define as CSS custom properties
  in :root (--navy, --sage, plus tints) — never hardcode hex inline.
- **Hero:** animated SVG biosignal waveform. Keep it a standalone, well-commented
  <svg> + CSS/JS animation so it's easy to iterate on.
- Prefer semantic HTML, system-friendly dark navy background, generous whitespace.
  Accessible contrast (WCAG AA), respects prefers-reduced-motion for the waveform.

## Sections (in order)
1. Hero (waveform + name/role)
2. UCSF research experience (Kornblith / Emergency Data Lab)
3. INSIGHTS — LLM clinical-summarization pipeline
4. NeuroLit Agent — async Python LLM agent w/ PubMed tool-calling
5. Biosignal / recovery project

## Conventions
- One index.html for the single-page layout; styles in /css, scripts in /js.
- No frameworks, no bundler. Keep it deployable straight from the repo.
- Mobile-first; test at 375px, 768px, 1280px.

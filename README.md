# Klantsite De Vlerk Amphitours

Statische one-pager (transplantatie van het amfibie-ontwerp) op de BBs-code-basis: semantische HTML5, één css/style.css met :root-tokens, data-section-labels en BEM-achtige classes. CrocoBuilder-ready via NOVAMIRA.md.

## Structuur

- index.html: one-pager met hero, uitjes (services), gelegenheden (about), de Corazon (text), huwelijk (about), bedrijfsquote (reviews), praktisch (text), contact en aanvraagformulier (form)
- css/style.css: alle styling, tokens bovenaan in :root
- js/main.js: scroll-header, menubalk, reveal-animaties, modal, formulierstatus (progressive enhancement)
- privacy/index.html: privacypagina met placeholderblokken
- 404.html, robots.txt, llm.txt, favicon.svg, .pages.yml.example, sitemap.xml.example, _headers, _redirects.example
- AGENTS.md: code-standaard (bron van waarheid voor AI-tools); NOVAMIRA.md: conversieregels naar WordPress/CrocoBuilder

## Nog te doen

1. Binaire assets overnemen uit amfibietest: assets/img/*.webp, assets/fonts/*.woff2, favicon.ico, apple-touch-icon.png (de API kan geen binaire bestanden kopiëren).
2. Aanvraagformulier: n8n-webhook als action + honeypot; nu vangt js/main.js de verzending af.
3. Privacyteksten laten opstellen en juridisch laten controleren.
4. Bij go-live: sitemap.xml activeren, Sitemap-regel in robots.txt, og-image 1200×630, domeinkoppeling via Cloudflare Pages.

## Werken aan deze repo

Eén klus = één branch; PR naar main. De PR-controle staat in .github/workflows/pr-validatie.yml. Code-standaard: AGENTS.md in de repo-root.

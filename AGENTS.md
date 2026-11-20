# AGENTS.md — code-standaard voor deze repo

Dit bestand is de bron van waarheid voor alle AI-tools die aan deze repo werken (Mistral Code CLI, GitHub Copilot, Cursor, Vibe CLI, Cline, Devin, Novamira). De instructiebestanden .github/copilot-instructions.md en .cursor/rules/ verwijzen hiernaartoe; wijzig regels dus alleen hier.

Deze repo is de klantsite van De Vlerk Amphitours, gerold vanuit BBs Site-basis (transplantatie van het amfibie-ontwerp). Afwijkingen van de basis staan in het kopje Klantafwijkingen onderaan.

## HTML-code-basis (CrocoBuilder-ready)

1. **Semantische HTML5 zonder onnodige wrappers.** Gebruik section, header, nav, article en footer. Geef secties, header en footer precies één .container voor de contentbreedte en gebruik daarbinnen alleen een extra Flex- of Grid-div waar de layout dat vereist, zoals .cards, .reviews en .faq. Dit komt overeen met CrocoBuilder Block- en Grid-elementen (en met Spectra- en Divi 5-containers).
2. **Eén centraal CSS-bestand met design tokens.** Alle styling zit in css/style.css. Kleuren, typografie, radius en spacing staan als tokens bovenaan in :root, met bij deze site onder andere de eigen tokens --blue, --blue-deep, --cyan, --navy, --ink, --muted, --bg-soft, --focus, --font-body, --font-display, --radius, --radius-lg, --container en --header-h. Voor onderhoud pas je alléén het token-blok aan.
3. **Geen Tailwind-utility-soep en geen inline styles.** Schone component-classes zetten vele malen sneller om naar visueel bewerkbare stijlregels.

## Structuurconventies

- Elke sectie krijgt een anker-id, ook de hero (id="hero"), én een data-section-attribuut met het sectielabel. Vaste labels: hero, services, reviews, about, faq, contact, page-header, text, team, pricing, gallery, cta, posts, form, map. Nieuwe labels komen eerst hier.
- Heading-regels: precies één h1 per pagina, in de hero (one-pager) of in .page-header (subpagina's). Niveaus volgen de structuur (sectietitel h2, kaarttitel h3), de grootte komt uit de class; niveaus nooit overslaan.
- Elke klikbare actie krijgt expliciete knop-classes (btn btn--primary), ook de navigatie-CTA. Tekstkleur via de on-tokens.
- Optioneel reviews-blok tussen diensten en over: klantquotes als figure/blockquote met figcaption.
- Responsive: pas op smalle schermen voor secties alleen --space-section aan; de bestaande navigatiecompacting op 30em blijft behouden; de navigatie-CTA blijft op mobiel altijd zichtbaar; geen horizontale scrollbalk, ook niet op 360px.
- Standaard sectieprofiel (one-pager): hero, services, about, faq, contact. Reviews is optioneel en valt als eerste weg bij een limiet van vijf secties; secties worden expliciet meergegeven, niet afgeleid.
- AI-tools bedenken géén bedrijfsinhoud: ontbrekende bedrijfsgegevens, talen, dienstnamen, FAQ-antwoorden of formuliervelden blijven [placeholders] tot de opdrachtgever ze aanlevert.
- Astro is bewust geen onderdeel van de v1-basis, maar een logische latere stap voor echte component-hergebruik.

## Multi-pagina (vanaf de tweede pagina)

- Vaste structuur: /[pagina]/index.html met kebab-case namen.
- Alle interne links en assets root-relatief (/css/style.css, /#contact); links zonder .html (Cloudflare Pages stuurt de .html-versie door, dus met extensie kost elke klik een extra redirect). Root-relatieve paden werken niet via file://, preview dus altijd via een http-server.
- De actieve link krijgt aria-current="page".
- Header en footer staan tussen vaste commentaar-markers (header:start/header:end, footer:start/footer:end) en zijn op elke pagina identiek (op aria-current na). Wijzig ze altijd op alle pagina's tegelijk; één AI-tool past anders maar één pagina aan.
- Breadcrumbs vanaf het tweede niveau: nav met ol, laatste item aria-current="page", plus een BreadcrumbList in de JSON-LD uit dezelfde tekst.

## Afbeeldingen

- Inhoudelijke beelden altijd als img met width en height; de alt-tekst beschrijft wat het beeld doet; decoratieve beelden krijgen alt="".
- loading="lazy", behalve de hero-afbeelding (fetchpriority="high").
- Formaat WebP, maximaal circa 2000px breed; bestanden in /assets/img/ met beschrijvende namen (die worden de titels in de Media Library).
- figure met figcaption alleen bij een echt inhoudelijk onderschrift.

## Formulieren (regel; niet standaard in het template)

- Versturen zonder JS-afhankelijkheid: form method="post" action="[endpoint]" naar een eigen endpoint. Standaardkeuze: een n8n-webhook (eigen stack); alternatief een Cloudflare Pages Function. Na versturen een bedankpagina met noindex.
- Elk veld heeft een label met for; browser-validatie (required, type="email", autocomplete); een verborgen honeypot-veld als spamfilter, geen captcha.
- Bij de verzendknop staat een privacyzin met link naar de privacypagina; een akkoord-vinkje alleen als de gegevens voor meer dan beantwoording worden gebruikt, en nooit vooraf aangevinkt.
- BEM: .form__field, .form__label, .form__input, .form__error.

## Externe embeds, widgets en statistieken

- Embeds (YouTube, Maps, Calendly, Instagram): klik-om-te-laden. Eerst een statische afbeelding met een gewone link naar de bron; de iframe (met title en loading="lazy") laadt pas na een klik.
- Eigen widgets alleen als extra laag: de HTML bevat altijd een fallback-link; scripts staan in /js/ met defer.
- Statistieken uitsluitend cookieloos, dan is geen cookiebalk nodig. Is een toestemmingsbalk onvermijdelijk, dan een eigen lichte balk met een even zichtbare weigeren-knop.
- Mededelingsbalk (bijv. vakantiesluiting): een statische aside met class notice en aria-label="Mededeling" boven de header. De tekst staat altijd in de HTML; wegklikken mag als JS-extra.

## Navigatie bij veel items

- Vanaf 5 items in de navigatie (inclusief CTA) krijgt mobiel een vast menupatroon dat ook zonder JS werkt; de CTA blijft erbuiten en altijd zichtbaar. Daaronder volstaat compactere links (het demo-menu met 4 items valt dus nog onder de drempel).
- Submenu's maximaal één niveau diep.

## Meertaligheid

- Per taal een eigen map (/en/, /ro/ ...) met een eigen lang-attribuut; op elke pagina hreflang-links inclusief x-default.
- De taalwissel bestaat uit tekstlinks in de taal zelf, geen vlaggen.
- Alle vaste UI-teksten (skip-link, aria-labels, 404-pagina, JSON-LD, og:locale) horen bij de vertaling.

## Head-blok per pagina (checklist)

- title-patroon: [Pagina] — [Bedrijfsnaam].
- Absolute canonical; absolute og:url en og:image (1200x630 in /assets/); og:locale; twitter:card summary_large_image.
- favicon.svg in de root; per klant aanvullen met favicon.ico en apple-touch-icon (180px).

## Sitemap, robots en preview-URL's

- Per klant een sitemap.xml met alle indexeerbare pagina's als absolute URL's (zonder 404- en bedankpagina's); activeer de Sitemap-regel in robots.txt.
- _headers zet X-Robots-Tag: noindex op alle *.pages.dev-URL's, zodat alleen het productiedomein indexeerbaar is.
- Sitemap, llm.txt en navigatie bijwerken bij elke nieuwe pagina.

## Relaunch en oude URL's

- Inventariseer vóór het koppelen van het domein de bestaande URL's van de oude site (oude sitemap of crawl) en leid elke oude URL om met een permanente 301 in _redirects (Cloudflare Pages) of .htaccess (eigen server). Deze stap hoort standaard in de snelstart, vóór de domeinkoppeling.

## Wettelijke footer en privacy

- De footer bevat altijd bedrijfsnaam, vestigingsadres, e-mail, KvK-nummer en btw-identificatienummer, plus een link naar de privacypagina.
- De vaste privacypagina staat op /privacy/index.html met placeholderblokken; definitieve teksten laten controleren door iemand met juridische kennis.

## Fonts en iconen

- Standaard de system-ui-stack uit --font-family. Wil de klant een eigen font, dan zelf hosten als woff2 in /assets/fonts/ met font-display: swap, maximaal twee families, gekoppeld via --font-family. Geen Google Fonts of andere CDN-afhankelijkheid.
- Iconen als inline SVG met aria-hidden="true"; nooit icon-fonts.

## Pages CMS bij meerdere pagina's

- Per bewerkbare pagina een eigen entry in .pages.yml, met tekst en beelden als structured fields. Zonder fields opent Pages CMS de volledige HTML in de raw-file editor (incl. head, header en footer); activeer een entry dus pas nadat de fields zijn gemodelleerd. De klant bewerkt alleen die fields.

## Aanvullende regels

- Kerninhoud staat altijd statisch in de HTML; de pagina moet zonder JavaScript volledig leesbaar zijn.
- FAQ's als native details/summary-elementen.
- Geen CDN-afhankelijkheden.
- Toegankelijkheid: skip-link direct na body (href naar id="main" op main), tekstcontrast ruim boven 3:1, randen: decoratieve en betekenisdragende randen (minimaal 3:1) hebben elk hun eigen token, prefers-reduced-motion respecteren, zichtbare focusstijlen.
- SEO: JSON-LD-blokken (LocalBusiness en FAQPage) uit dezelfde placeholders vullen als de FAQ-sectie.
- Eén placeholder-notatie: alles tussen [ ]. Vaste lijst die [placeholder] blijft tot de opdrachtgever het aanlevert: bedrijfsgegevens, tweede taal en taalwissel-teksten, dienstnamen en FAQ-inhoud, formuliervelden, privacyteksten, eigen fonts, FAQ-openstand bij start. Vóór go-live levert zoeken op [ en op "voorbeeld" in de sitebestanden niets meer op (AGENTS.md en NOVAMIRA.md vallen erbuiten).

## Go-live-checklist

1. Geen [ of "voorbeeld" meer in de sitebestanden (*.html, css/style.css, llm.txt, robots.txt, sitemap.xml, .pages.yml); AGENTS.md en NOVAMIRA.md vallen erbuiten.
2. JSON-LD gevalideerd.
3. sitemap.xml, robots.txt en llm.txt bijgewerkt.
4. Redirects van de oude site getest.
5. .pages.yml bewust aan- of uitgezet.
6. Alle head-tags gevuld (canonical, og:url, og:image, og:locale, twitter:card).

## Werkwijze

- Eén klus = één branch; merge pas naar main na controle.
- Deze klantsite heeft alleen een main-branch; de readme-branch, de asymmetrie-regel en de tien-bestanden-sync-lijst van de basis zijn hier niet van toepassing.
- Eerst een audit (alleen rapporteren), daarna een fix met diff per wijziging; niets pushen zonder akkoord.
- Nooit twee AI-tools tegelijk actief op dezelfde repo.
- Elke PR wordt automatisch gecontroleerd door .github/workflows/pr-validatie.yml; de name-check en sync-controles komen uit de basis en kunnen per klant worden aangepast of verwijderd.

## CrocoBuilder-omzetting (waar van toepassing)

1. Importeer het volledige css/style.css (:root-tokens én álle component-classes) in CrocoBuilder Global Style Tools (CSS/JSON-import of MCP).
2. Laat Novamira eerst assets naar de WordPress Media Library uploaden en de benodigde pagina's aanmaken; JetEngine CPT's alléén als items afzonderlijk beheerd, hergebruikt of gearchiveerd moeten worden (NOVAMIRA.md regel 7).
3. Maak in de CrocoBuilder Theme Builder eerst het paginatemplate of conditieknooppunt aan met de juiste weergaveconditie, bouw daarna header en footer en wijs ze aan dat template toe, en zet ten slotte per pagina de HTML-secties om naar native Block-, Grid- en Link-elementen gekoppeld aan de geïmporteerde classes.
4. De gedetailleerde vertaalregels staan in NOVAMIRA.md; volg die bij elke omzetting.

## Klantafwijkingen (transplantatie)

- De vormgeving en class-namen komen uit het amfibie-ontwerp (hero__, card__, occasion, practical-grid, request-form); de letterlijke voorbeeldnamen uit de basis (.card__title, .faq__item) zijn indicatief, niet aanwezig in deze site.
- Token-namen: dit ontwerp gebruikt eigen :root-tokens; voer die niet terug naar basis-namen.
- Het aanvraagformulier heeft nog geen echt endpoint: action ontbreekt en js/main.js vangt de verzending af. Vóór go-live: n8n-webhook als action, honeypot-veld (regel Formulieren) en een bedankpagina met noindex.
- sitemap.xml en de Sitemap-regel in robots.txt activeren bij go-live; og:image is nu de hero (og-afbeelding 1200×630 opstellen bij go-live).
- Geen readme-branch: klantsites hebben geen documentatiesplitsing.
- Binaire assets (assets/img/*.webp, assets/fonts/*.woff2, favicon.ico, apple-touch-icon.png) zijn niet via de API overgezet; ze moeten nog uit amfibietest gekopieerd worden (git of Cline).

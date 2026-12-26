# Jurnal de modificări — CADENȚA

Format: SemVer MAJOR.MINOR.PATCH. Date: AAAA-LL-ZZ.

## 2.2.0 — 2026-12-26

- Buton „Caută versiune nouă” în subsol (română și engleză). Numai la apăsare citește `app.json` de pe cadenta.chiuta.ro (serverul vede adresa IP), compară versiunile și arată rezultatul, cu o legătură care se deschide în filă separată. Nu reîncarcă pagina și nu oprește sunetul.
- Tot nu există anunțuri sau verificări automate; afirmațiile despre rețea din README și din antetul paginii spun acum acest lucru. CSP permite `connect-src` către cadenta.chiuta.ro.

## 2.1.0 — 2026-12-26

- Versiunea și data sunt afișate în subsol și declarate în pagină (`application-version`, `last-updated`).
- Fără anunț de „versiune nouă”: aplicația nu are service worker (o reîncărcare a paginii aduce versiunea publicată), promite că nu face cereri de rețea, iar în timpul unui spectacol o reîncărcare ar opri sunetul.

## 2.0.1 — 2026-12-19

- Compatibilitate cu motoare de browser vechi; CNAME pentru cadenta.chiuta.ro.
- Completare fără număr nou (2026-12-22): Content-Security-Policy.

## 2.0.0 — 2026-12-19

- Prima publicare: generator poliritmic 1:1 · 1:6 · 1:12, offline, într-un singur fișier HTML.

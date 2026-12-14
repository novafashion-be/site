# Duurzaam verpakkingsbeleid – Nova Fashion

Statische website (schoolproject; Nova Fashion is een fictief bedrijf).

## Publiceren met GitHub Pages
1. Zet alle bestanden uit deze map in de hoofdmap van een GitHub-repository.
2. Ga naar **Settings → Pages**, kies **Deploy from a branch**, branch `main`, map `/ (root)`.
3. Na een minuut staat de site op `https://<gebruikersnaam>.github.io/<repository>/`.

Alle paden zijn relatief, dus de site werkt ook vanuit een submap.

**Tip:** sommige sociale netwerken tonen de deelafbeelding alleen met een volledig adres.
Vervang daarom in `index.html` `content="img/og-image.png"` door
`content="https://<gebruikersnaam>.github.io/<repository>/img/og-image.png"`.

## Inhoud
- `index.html` – de website
- `404.html` – pagina voor onbekende adressen
- `favicon.svg`, `favicon.ico`, `img/` – icoontjes en deelafbeelding
- `site.webmanifest` – app-informatie voor telefoons
- `fonts/` – Archivo en Inter, zelf gehost (SIL Open Font License)

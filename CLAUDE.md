# Ampov Distillery — règles de design (voulues par le client)

À respecter pour tout changement sur ce site :

- **Texte jamais noir.** Gris foncé uniquement : `--fg` (#3b3834) pour titres/menu, `--text` (#4a4743) pour le texte courant. Pas de `#000`, pas de quasi-noir (`#1…`), y compris sur les boutons.
  Sur fond sombre (photo, bandeau vert) : texte blanc ou doré, jamais gris foncé.
- **Texte courant : Barlow 400, 15 px** (`0.9375rem`, soit 2 px de moins que l'ancien 17 px). Gras = Barlow 600.
- **Titres : Barlow Semi Condensed 600** (H1 en majuscules), tous réduits de 2 px par le client : chaque taille de titre est écrite `calc(<taille d'origine> - 2px)`. Tout nouveau titre doit suivre la même règle.
- Polices auto-hébergées (`src/assets/fonts/`, licence OFL), jamais depuis Google Fonts.
- Boutons : un seul système `.btn` (primaire / `ghost`, version `on-dark` sur fond sombre) — voir `src/styles/global.css`.
- Thème clair (crème) ; les couleurs sont des variables en haut de `global.css`.
- Le site reste en `noindex` tant que `PUBLIC_INDEXABLE=true` n'est pas défini sur le build de production.
- Rythme des pages : on peut insérer **une seule** section sombre (vert `#011a09`, texte blanc/doré) au milieu d'une page pour casser la monotonie — `<Feature dark>` sur Savoir-faire et Terroir. Le bandeau « visite » du pied de page compte à part.
- Filigranes : dessins au trait très légers (canne `canne.svg`, bouteille `bottle.svg`) en fond de quelques sections claires, via `.has-deco` + `decoStyle()` (`src/data/deco.ts`) ou `<Feature deco="canne">`. Accent à ~7 %, jamais sur fond sombre, 1 par section, avec parcimonie.
- Mesure d'audience : Google Analytics 4 (`G-S9E2GDFXVV`) chargé **uniquement après consentement** (`Analytics.astro`, bandeau + lien « Gérer les cookies » du pied de page) et seulement sur le build de production. Toute modification doit rester cohérente avec le § 5 de la page Mentions légales.

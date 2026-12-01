# Ampov Distillery — site vitrine (Astro)

Site statique en français, remplaçant WordPress / Elementor / Crocoblock.

## Démarrer

Node ≥ 22.23.4 requis (`.nvmrc`).

```sh
npm install
npm run dev      # http://localhost:4321
npm run build    # astro check + build statique dans dist/
npm run preview
```

## Où modifier quoi

| Besoin | Fichier |
| --- | --- |
| Coordonnées, réseaux sociaux, menus | `src/data/site.ts` |
| Points de vente (« Où nous trouver ») | `src/data/partners.ts` |
| Rhums (un Markdown par rhum → `/gamme/<id>/`) | `src/content/gamme/*.md` |
| Actualités (corps vide = carte seule, sans page article) | `src/content/actualites/*.md` |
| Pages | `src/pages/**/*.astro` |
| Couleurs / typographie | `src/styles/global.css` (variables `:root`) |
| Images | `src/assets/<dossier>/` |

### Images « à déposer »

Les pages cherchent chaque image par son chemin dans `src/assets/` (ex. `home/home-page-1.webp`). Une image absente est simplement omise ; dès qu'on dépose le fichier au bon endroit, avec le bon nom, elle apparaît au build suivant, optimisée (WebP, tailles responsives). Le logo se place en `src/assets/brand/logo.webp`.

### URLs conservées

Les URLs WordPress sont reprises à l'identique (`/savoir-faire/`, `/terroir-canne/`, `/nos-creations/`, `/gamme/<slug>/`, `/ou-nous-trouver/`, `/actualites/`, `/actualites/dans-la-presse/`, `/contact/visiter-la-distillerie/`, `/mentions-legales/`…), donc pas de redirections à prévoir pour ces pages. Restent à fournir : le HTML des 9 fiches `/gamme/…` (texte), des 4 articles `/actualite/…` et de `/contact/`.

### Formulaire de visite

Le formulaire envoie ses champs en JSON au webhook n8n de production (`ampov-visit-booking`), qui ajoute une ligne au Google Sheet « Ampov Visits » — c'est le même webhook et les mêmes noms de champs que la page `rum.ampov-distillery.com` (`full_name`, `nationality`, `email`, `phone`, `visit_date`, `time_slot`, `guests`, `has_children`, `children_count`, `transport`, `notes`, `submitted_at`). Dans n8n, le nœud Webhook doit autoriser l'origine `https://ampov-distillery.com` (option « Allowed Origins (CORS) »). Pour utiliser un autre webhook (test), définir `PUBLIC_FORM_ENDPOINT`.

### Contrôle d'âge

Fenêtre « Avez-vous plus de 18 ans ? » (`src/components/AgeGate.astro`), mémorisée dans le navigateur ; non affichée aux robots d'indexation.

## Migration depuis WordPress

Le HTML et les images de l'ancien site sont dans `source-content/` (non publié) ; ce dossier peut être supprimé une fois la migration terminée.

## Déploiement (Cloudflare Workers Builds)

Sortie 100 % statique (`dist/`), pas de PHP ni de base de données. Le projet Cloudflare « Workers & Pages → ampov-distillery » est relié à ce dépôt GitHub.

| Réglage (Settings → Builds) | Production | Previews Base |
| --- | --- | --- |
| Branche | `main` (Production branch) | toutes les autres branches |
| Build command | `npm run build` | `npm run build` |
| Commande de déploiement | `npx wrangler deploy` | `npx wrangler preview` |
| Variables | `PUBLIC_INDEXABLE=true` | aucune (previews en `noindex`) |

`wrangler.jsonc` déclare un Worker « assets seuls » qui sert `dist/` tel quel (le nom `ampov-distillery` doit rester identique à celui du Worker dans Cloudflare) ; le bloc `"previews": {}` est requis par `wrangler preview`. Node ≥ 22.23.4 (`.nvmrc`).

**Seule la branche `main` met le site en ligne.** Les autres branches et les PR ne produisent que des previews.

### Mise en ligne sur ampov-distillery.com

La zone DNS est déjà chez Cloudflare ; les enregistrements mail (MX, SPF, DKIM, DMARC, Brevo) et `rum` (page anglaise) ne changent pas.

1. Production branch = `main` et `PUBLIC_INDEXABLE=true` (voir tableau), puis un build de `main` au statut *Ready*.
2. n8n : le nœud Webhook `ampov-visit-booking` autorise `https://ampov-distillery.com` et `https://www.ampov-distillery.com` (Allowed Origins / CORS).
3. Noter les anciens enregistrements (retour arrière) : `A ampov-distillery.com → 159.223.85.20` et `CNAME www → woocommerce-1330928-6486187.cloudwaysapps.com`.
4. Workers & Pages → ampov-distillery → Settings → Domains & Routes → Add → Custom domain : `ampov-distillery.com`, puis `www.ampov-distillery.com` (supprimer d'abord l'ancien `A` / `CNAME` si Cloudflare signale un conflit).
5. Règle de redirection (Rules → Redirect Rules) : hôte `www.ampov-distillery.com` → `concat("https://ampov-distillery.com", http.request.uri.path)`, 301, en conservant la query string.
6. Vérifier : accueil, `/savoir-faire/`, `/terroir-canne/`, une ancienne URL WordPress (ex. `/shop/`), l'envoi du formulaire de visite (nouvelle ligne dans le Google Sheet « Ampov Visits »), un e-mail reçu sur `contact@`, et l'absence de `noindex` dans le code source.
7. Search Console : soumettre `https://ampov-distillery.com/sitemap-index.xml`.
8. Sauvegarde Cloudways, puis arrêt de l'ancien WordPress après environ une semaine.

**Retour arrière :** retirer les deux domaines personnalisés dans Cloudflare et recréer les deux enregistrements de l'étape 3.

### Indexation

Chaque page porte `<meta name="robots" content="noindex, nofollow">` tant que `PUBLIC_INDEXABLE` n'est pas `true` au moment du build. `public/_headers` marque aussi les prévisualisations `pages.dev` en `noindex`.

## E-commerce (plus tard)

Le schéma produit (`src/content.config.ts`) porte déjà `sku`, `priceEur`, `volumeCl`, `abv`. Pistes, de la plus simple à la plus lourde :

- **Shopify Storefront API / Snipcart / Stripe Payment Links** : pages produit restent statiques, le panier est un îlot JS ; le plus rapide à mettre en place.
- **Medusa / Saleor (headless)** : plus de contrôle, plus de maintenance.

Dans tous les cas : ajouter un adaptateur Astro et passer uniquement les routes dynamiques (panier, compte) en rendu à la demande ; la vitrine reste statique. Vente d'alcool en ligne : prévoir vérification d'âge, TVA/accises, licence de vente à distance, CGV.

## Conformité

- Mention « L’abus d’alcool est dangereux pour la santé » en pied de page (loi Evin).
- Compléter `src/pages/mentions-legales.astro` : n° d’enregistrement, directeur de la publication, hébergeur (les mentions de l’ancien site citaient Cloudways et Cloudflare).
- Aucun cookie ni traceur pour l’instant. Si analytics ajouté : outil sans cookies (Plausible, Umami) pour éviter la bannière de consentement.

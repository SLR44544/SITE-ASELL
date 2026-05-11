# IIRHD — Site officiel

Refonte du site **Institut International de Recherche & Développement Humain** (Luxembourg).

Une page unique, autonome, sans dépendance — pensée pour une mise en ligne immédiate par glisser-déposer.

---

## Aperçu rapide

- **Stack** : HTML5 + CSS3 + JavaScript vanilla (zéro framework, zéro build)
- **Fichier unique** : `index.html` (CSS + JS inline)
- **Fonts** : Cormorant Garamond + Outfit (Google Fonts CDN)
- **Performance** : viser Lighthouse > 90 sur toutes les métriques
- **Responsive** : mobile-first, breakpoints 640 / 768 / 1023 / 1280
- **Accessibilité** : touch targets ≥ 44px, contraste AA, ARIA roles, focus visibles

---

## Lancer en local

Aucun build, aucun npm. Trois options :

```bash
# 1. Ouvrir directement
open index.html        # macOS
xdg-open index.html    # Linux
start index.html       # Windows

# 2. Serveur local Python
python3 -m http.server 8080
# → http://localhost:8080

# 3. Serveur local Node
npx serve .
```

---

## Configurer Formspree

Le formulaire de prise de RDV (section **#cta**) envoie via [Formspree](https://formspree.io).

1. Créer un compte sur https://formspree.io
2. Créer un nouveau formulaire, récupérer l'ID (format `xxxxxxxx`)
3. Dans `index.html`, rechercher `REMPLACE_PAR_TON_ID` et remplacer :

```html
<form ... action="https://formspree.io/f/REMPLACE_PAR_TON_ID" ...>
```

Une seule occurrence à remplacer. C'est tout.

---

## Déploiement Netlify (drag & drop)

1. Aller sur https://app.netlify.com/drop
2. Glisser le dossier complet (ou juste `index.html`)
3. Le site est en ligne en 10 secondes sur une URL `*.netlify.app`
4. Optionnel : configurer un domaine personnalisé `iirhd.com`

### Déploiement via Netlify CLI

```bash
npm i -g netlify-cli
netlify deploy --dir=. --prod
```

### Headers recommandés (`netlify.toml` optionnel)

```toml
[[headers]]
  for = "/*"
  [headers.values]
    X-Frame-Options = "DENY"
    X-Content-Type-Options = "nosniff"
    Referrer-Policy = "strict-origin-when-cross-origin"
    Permissions-Policy = "interest-cohort=()"
```

---

## Déploiement Framer

Framer accepte les sites statiques via :

1. **Custom Code** : copier-coller le contenu de `index.html` dans une page Framer en mode HTML embed.
2. **Asset Import** : héberger le fichier sur GitHub Pages / Netlify puis l'iframe.

Si l'objectif est de **reconstruire le site dans Framer** plutôt que l'embarquer, utiliser `DESIGN.md` comme spec :
- Importer les tokens couleur (Bottom Bar > Design > Color Styles)
- Importer les fonts Cormorant Garamond + Outfit
- Recréer les sections une par une — la structure est déjà découpée

---

## Déploiement Cloudflare Pages / Vercel / GitHub Pages

Le projet est un site statique pur. Tous les hébergeurs statiques fonctionnent :

```bash
# GitHub Pages : push sur main, activer Pages dans Settings
# Cloudflare Pages : connecter le repo, build command vide, output dir = "."
# Vercel : vercel --prod
```

---

## Personnalisation rapide

### Couleurs

Toutes les couleurs sont dans `:root` en haut de la balise `<style>` :

```css
--ink: #0D0B08;     /* Noir profond */
--cream: #F7F3EE;   /* Fond principal */
--parch: #EDE7DC;   /* Cartes */
--gold: #B0895A;    /* Accent */
--gold-lt: #C9A87A; /* Hover */
--mid: #6B6560;     /* Texte secondaire */
```

### Texte / contenu

Tous les textes sont dans le HTML — éditer directement les balises.

### Ajouter une formation

Dupliquer un `<article class="card">` dans la section `<section class="formations">`, ajuster le numéro, le titre, la description, les modules et le lien.

---

## Structure du fichier

```
index.html
├── <head>            (meta, fonts, favicon SVG inline)
├── <style>           (tous les styles : tokens, sections, responsive)
└── <body>
    ├── Custom cursor (desktop only)
    ├── Nav sticky    (logo, links, dropdown formations, tel, CTA, hamburger)
    ├── Mobile menu   (slide-down)
    ├── #top      → Hero
    ├── #proof    → Barre métriques animée
    ├── #about    → Mission + 7 piliers
    ├── #master   → Carte Master Human Capital Development
    ├── #formations → 12 cartes
    ├── Partenariat → 2 cartes (Tatwa, LSS)
    ├── #seminaires + #humanlab → 2 cartes sombres
    ├── Testimonials → 3 cards
    ├── Certifications → 5 badges
    ├── #equipe   → CTA équipe
    ├── #cta      → Formulaire Formspree
    ├── Footer
    └── <script>      (cursor, nav, reveal, counter, form, dropdown)
```

---

## Compatibilité

| Navigateur          | Version | Statut |
|---------------------|---------|--------|
| Chrome / Edge       | 90+     | ✅      |
| Firefox             | 88+     | ✅      |
| Safari (macOS/iOS)  | 14+     | ✅      |
| Samsung Internet    | 14+     | ✅      |

Le `backdrop-filter` est utilisé pour la nav et le formulaire — fallback gracieux sur les anciens navigateurs (la nav reste lisible, simplement opaque).

---

## Audit qualité

- ✅ Balises sémantiques (`<header>`, `<nav>`, `<main>`, `<section>`, `<footer>`, `<article>`)
- ✅ ARIA pour les éléments interactifs
- ✅ Focus visibles (cursor désactivé sur tactile)
- ✅ Alt / aria-label sur tous les SVG et liens icône
- ✅ `prefers-reduced-motion` respecté via animations courtes (< 600ms)
- ✅ Contraste : texte `--ink` sur `--cream` = AAA ; texte `--mid` sur `--cream` = AA
- ✅ Touch targets ≥ 44px sur mobile (boutons, liens nav)

---

## Contact

- **info@iirhd.com**
- **+352 661 500 242**
- 2 Rue Jean Engling, L-1466 Luxembourg

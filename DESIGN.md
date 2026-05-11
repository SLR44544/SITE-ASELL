# DESIGN.md — Système de design IIRHD

Référence du langage visuel et des décisions architecturales du site.

Inspirations : **Apple.com** (rigueur typographique, espace blanc), **Bottega Veneta** (sobriété artisanale), **conciergerie de luxe** (or discret, chaleur, lenteur).

---

## 1. Design Tokens

### 1.1 Palette de couleurs

| Token             | Hex / RGBA                    | Usage                                            |
|-------------------|-------------------------------|--------------------------------------------------|
| `--ink`           | `#0D0B08`                     | Noir profond — sections sombres, texte principal |
| `--cream`         | `#F7F3EE`                     | Blanc cassé chaud — fond principal               |
| `--parch`         | `#EDE7DC`                     | Parchemin — cartes, alternances                  |
| `--gold`          | `#B0895A`                     | Or brossé — accent unique, CTA, bordures hover   |
| `--gold-lt`       | `#C9A87A`                     | Or clair — hover states                          |
| `--gold-dim`      | `rgba(176,137,90,.18)`        | Or transparent — bordures subtiles               |
| `--mid`           | `#6B6560`                     | Gris chaud — texte secondaire                    |
| `--dim`           | `rgba(247,243,238,.62)`       | Cream atténué — texte sur fond sombre            |
| `--line`          | `rgba(176,137,90,.22)`        | Or très transparent — grilles, séparateurs       |
| `--line-strong`   | `rgba(176,137,90,.45)`        | Bordures plus marquées                           |

**Règle d'or** : l'or (`--gold`) n'est jamais utilisé en aplat sur de grandes surfaces. Toujours en ponctuation : trait, bordure, mot, badge, hover.

### 1.2 Typographie

| Famille                 | Source        | Weights                | Usage                       |
|-------------------------|---------------|------------------------|-----------------------------|
| **Cormorant Garamond**  | Google Fonts  | 300, 400, italic 300/400 | Titres, accents, citations |
| **Outfit**              | Google Fonts  | 300, 400, 500, 600     | Corps, UI, labels           |

#### Échelle typographique

| Élément    | Taille (desktop)            | Line-height | Weight | Famille    |
|------------|-----------------------------|-------------|--------|------------|
| H1 hero    | `clamp(2.6rem, 6vw, 5.4rem)` | 1.04        | 300    | Cormorant  |
| H2 section | `clamp(2rem, 4vw, 3.4rem)`  | 1.1         | 300    | Cormorant  |
| H3 card    | 1.55rem                     | 1.18        | 300    | Cormorant  |
| Lede       | `clamp(1rem, 1.6vw, 1.25rem)` | 1.65      | 300    | Outfit     |
| Body       | 16px                        | 1.55        | 300    | Outfit     |
| Card desc  | 0.9rem                      | 1.65        | 300    | Outfit     |
| Eyebrow    | 0.72rem                     | 1.4         | 400    | Outfit     |
| Tag        | 0.62rem                     | 1.2         | 400    | Outfit     |

**Italic Cormorant** = accent émotionnel sur un mot ou groupe (« la *meilleure version* »).
**Outfit small-caps + tracking 0.18-0.32em** = labels système.

### 1.3 Espacement

Système simple, basé sur des multiples de 4 :

| Token        | Pixels  | Usage                          |
|--------------|---------|--------------------------------|
| Section      | 140px   | Padding vertical des sections  |
| Section mobile | 88px  | Padding mobile                 |
| Card         | 48-56px | Padding interne carte          |
| Stack md     | 28-32px | Entre titres et corps          |
| Stack sm     | 14-22px | Entre éléments groupés         |
| Inline       | 8-12px  | Boutons, tags                  |

### 1.4 Bordures, lignes, radius

- **Border-radius** : 0 partout (sauf 50% sur cercles, 60px sur silhouettes équipe). Style épuré, jamais arrondi.
- **Bordures** : `1px solid var(--line)` ou `var(--line-strong)`. Couleur or transparente.
- **Pas d'ombres lourdes** : aucune `box-shadow` colorée. Profondeur portée par les bordures fines et les fonds parchemin.

### 1.5 Animations

| Animation     | Durée   | Easing                       | Usage                |
|---------------|---------|------------------------------|----------------------|
| Hover btn     | 350-450ms | `cubic-bezier(.22,.61,.36,1)` | Slide background     |
| Reveal scroll | 700-800ms | même                          | Fade up sections     |
| Counter       | 1400ms  | ease-out cubic               | Métriques proof bar  |
| Breathe orb   | 9-11s   | ease-in-out                  | Lumière dorée hero   |
| Cursor lag    | 250ms   | même                          | Anneau qui suit point |

Aucune animation ne dépasse 600ms côté UI (sauf orbe d'ambiance). `prefers-reduced-motion` : transitions courtes, pas d'animations infinies bloquantes.

---

## 2. Grille de fond Hero

```css
background-image:
  linear-gradient(to right, rgba(176,137,90,.045) 1px, transparent 1px),
  linear-gradient(to bottom, rgba(176,137,90,.045) 1px, transparent 1px);
background-size: 80px 80px;
mask-image: radial-gradient(ellipse at 30% 50%, black 30%, transparent 80%);
```

Pourquoi : signature visuelle subtile sans bruit. La grille apparaît en filigrane derrière le texte, masquée par un gradient radial.

---

## 3. Architecture des composants

### 3.1 Nav sticky

- Position fixed, top 0
- Background semi-transparent + backdrop-filter blur (16px)
- Hide on scroll down, show on scroll up (delta > 120px)
- Dropdown sur hover desktop, hamburger plein écran sur mobile

### 3.2 Cartes (formations, partenariat)

Structure répétable :
```
.card
├── .card-num       (Cormorant 5rem, position absolute top-right)
├── .card-icon      (cercle 56px bordure gold, SVG 22px)
├── .card-cat       (eyebrow uppercase)
├── h3              (Cormorant 1.55rem)
├── .card-desc      (Outfit 300 0.9rem mid)
├── .card-modules   (liste — tiret or)
├── .card-badges    (tags)
└── .card-link      (gold uppercase)
```

Border-bottom au hover : `scaleX(0)` → `scaleX(1)` en 500ms, transform-origin left.

### 3.3 Curseur personnalisé

- 2 éléments DOM : `.cursor-dot` (10px gold) + `.cursor-ring` (36px border)
- Anneau suit avec lag de 18% par frame (smoothing exponentiel)
- Désactivé via `@media (pointer: coarse)` sur mobile/tablette tactile
- Sur hover de tout élément interactif : dot scale 2.5, ring scale 1.5 + opacity 0.25

### 3.4 Reveal au scroll

Deux variantes :
- `.reveal` : simple fade + translate Y
- `.reveal-stagger` : staggered sur les enfants (delays 0 → 0.88s)

`IntersectionObserver` threshold 0.12, `unobserve` après trigger (déclenche une fois).

### 3.5 Compteur animé

```js
const eased = 1 - Math.pow(1 - p, 3); // ease-out cubic
v = Math.round(target * eased);
```

Durée 1400ms, declenché par un second `IntersectionObserver` (threshold 0.4), `disconnect()` après.

---

## 4. Décisions architecturales clés

### Pourquoi un fichier unique ?
- **Drag & drop Netlify** : zéro étape de build
- **Performance** : pas de round-trip CSS/JS supplémentaire
- **Maintenabilité** : tout est lisible d'un coup, idéal pour une équipe non-tech qui doit éditer
- **Compromis assumé** : oui, ~1700 lignes — mais sectionné par commentaires `═══`

### Pourquoi pas de framework JS ?
- Le site est statique (pas d'état complexe, pas d'API)
- Économie : ~150KB de JS en moins
- Lighthouse : score Performance > 95 atteignable sans effort

### Pourquoi pas Tailwind ?
- Tailwind ajoute un build step et 30-60KB minimum
- Le design system est suffisamment restreint pour tenir en variables CSS
- Les utilitaires Tailwind ne reflètent pas la finesse typographique recherchée

### Pourquoi Cormorant + Outfit et pas Inter ?
- Inter (et toutes les grotesques modernes) crient « SaaS ». Pas notre marque.
- Cormorant Garamond apporte la légitimité académique (le mot « Institut »)
- Outfit (geometric humanist) reste lisible en UI sans tomber dans la rigidité de Helvetica
- Combinaison Cormorant + Outfit = code typographique de marques luxe / culture

### Pourquoi pas de carrousel sur les témoignages ?
- 3 témoignages tiennent largement en 3 colonnes desktop
- Sur mobile, scroll vertical naturel (les cards passent en 1 colonne)
- Pas besoin de JS pour gérer un slider → un dépendance et un bug en moins

### Pourquoi les silhouettes en CSS (section Équipe) ?
- Pas de photos officielles fournies → placeholder élégant
- Mise à jour facile : remplacer par `<img>` quand les vraies photos sont disponibles
- Évite le ridicule des stock photos d'équipe générique

---

## 5. Responsive

| Breakpoint | Comportement                                                  |
|------------|---------------------------------------------------------------|
| ≥ 1024px   | Layout complet : 3 col formations, dropdown nav, 4 col footer  |
| 768-1023px | 2 col formations, hamburger nav, 2 col footer                  |
| 640-767px  | 1 col formations, sections réduites à 88px padding             |
| < 640px    | Tout en pleine largeur, certif row en 2 col, silhouettes plus petites |

Le hero garde son `100svh` partout. La barre proof passe de 4 colonnes en ligne à 2×2 grid sous 768px.

---

## 6. Accessibilité

- **Sémantique** : `<header>`, `<nav>`, `<main>` implicite via `<section>`, `<article>`, `<footer>`
- **ARIA** : `aria-label` sur logo, `aria-haspopup` / `aria-expanded` sur dropdown trigger, `role="menu"` sur dropdown, `aria-live="polite"` sur feedback formulaire
- **Focus** : ne pas désactiver `:focus`. Le cursor custom est masqué sur tactile, mais l'outline reste accessible au clavier
- **Reduced motion** : toutes les animations < 600ms, breathe orb peut être suspendu via media query (non implémenté — l'orbe est purement décoratif, opacity 0.32 max)
- **Contraste** :
  - `--ink` (#0D0B08) sur `--cream` (#F7F3EE) → ratio 17:1 (AAA)
  - `--mid` (#6B6560) sur `--cream` → ratio 5.4:1 (AA)
  - `--gold` (#B0895A) sur `--ink` → ratio 5.1:1 (AA)
  - `--gold` (#B0895A) sur `--cream` → ratio 3.3:1 — réservé aux **accents non-critiques** (eyebrows, ornements), jamais aux paragraphes de fond

---

## 7. Performance

Optimisations en place :
- Fonts via `preconnect` + `display=swap` (pas de FOIT)
- SVG inline (pas de requête fontawesome ou heroicons)
- Aucune image raster (silhouettes en CSS, favicon en data-URI SVG)
- `IntersectionObserver` au lieu de `scroll` listeners pour reveals
- `requestAnimationFrame` throttling sur scroll nav
- Pas de polyfills inutiles (ES6+ supporté nativement sur les cibles)

Pistes pour aller plus loin (post-MVP) :
- Service Worker pour mise en cache offline
- Compression Brotli côté hébergeur (automatique sur Netlify/Cloudflare)
- `loading="lazy"` sur images si ajoutées plus tard

---

## 8. Roadmap suggérée (post-livraison)

- [ ] Page dédiée par formation (génération statique depuis un JSON de contenu)
- [ ] Multilingue FR / EN (attribut `lang` déjà en place)
- [ ] Intégration Calendly à la place / en plus du formulaire Formspree
- [ ] Galerie photos d'événements / HumanLab
- [ ] Blog / Soirées à Thèmes (RSS)
- [ ] Schéma JSON-LD `Organization` + `EducationalOrganization` pour le SEO

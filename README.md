# Le Bibliobus de Pascal — Galerie GIF hors-ligne

<!-- bloc-github:debut -->
> 📦 **Dépôt GitHub de la collection « 3200_J_Gif_Animer »** — fichiers texte uniquement ; les médias restent sur le site.

- 🌐 **Site en ligne** : <https://filedn.eu/llN3kr5vmyEBPIWCwFj3O6h/3200_J_Gif_Animer/index.html>
- 💾 **En local** : copiez le dossier complet (avec les médias) et double-cliquez sur `index.html`.

## 📁 Contenu du dossier

| Dossier | Contenu (premier niveau) |
|---|---|
| racine | HTML : 1 · code : 1 · sous-dossiers (non versionnés) : 2 |
| `image/` | sous-dossiers (non versionnés) : 32 |
| `musique/` | HTML : 1 · audio : 7 |

## 🚫 Ce que ce dépôt GitHub contient (et ne contient pas)

- Seuls les **fichiers texte** (HTML, CSS, JS, JSON, Markdown, TXT, scripts) de la racine et des sous-dossiers directs sont versionnés, 10 Mo maximum par fichier.
- **Ne sont pas versionnés** : images, audio, vidéos, polices, curseurs, PDF et ebooks, archives, exécutables, ainsi que tous les sous-dossiers de 2e niveau et plus.
- Un clone du dépôt ne contient donc pas les médias : la consultation complète se fait en ligne ou avec une copie locale du dossier.
<!-- bloc-github:fin -->


Site web **statique**, **hors-ligne**, en **français**, généré pour le dossier
`3200_J_Gif_Animer`. HTML/CSS/JS pur, sans framework, navigable directement
depuis le système de fichiers local (`file://`). Thème visuel **009 — Bibliobus
itinérant** (rouge brique, crème, vert bouteille, brun cuir, bleu ciel).

---

## 1. Ouverture locale

**Double-cliquez sur `index.html`** à la racine du dossier. La page d'accueil
s'ouvre dans votre navigateur (Chrome, Firefox, Edge, Opera, Brave récents) et
tout fonctionne **sans connexion Internet**.

Aucun serveur n'est nécessaire. Les liens internes sont tous relatifs.

---

## 2. Structure du site

```
3200_J_Gif_Animer/
├── index.html                  ← Accueil racine (33 tuiles de collections)
├── README.md                   ← ce fichier
├── image/
│   ├── 01/
│   │   ├── index.html          ← Gifs Animés 01, page 1 (50 gifs)
│   │   └── page-2.html         ← Gifs Animés 01, page 2 (50 gifs)
│   ├── 02/  …  32/             ← idem, 2 pages chacun
│   └── …                       (32 collections × 100 gifs = 3200 gifs)
└── musique/
    ├── index.html              ← 7 pistes audio (lecteur HTML5)
    └── Musique (1..7).mp3
```

- **66 pages HTML** au total : 1 accueil + 32 × 2 pages galerie + 1 page musique.
- **Pagination** : tout dossier de plus de 50 médias est scindé en pages de 50
  (« Précédent · 1 · 2 · Suivant », la page courante n'est pas cliquable).

---

## 3. Fonctionnalités

### Trois menus sur chaque page (centrés horizontalement)
1. **Menu principal** (`nav.main-menu`) — 11 entrées vers le site en ligne de
   Pascal Delfosse (s'ouvrent dans un nouvel onglet, `target="_blank"`).
2. **Menu social** (`nav.social-menu`) — Pinterest, Flickr, Tumblr, X, YouTube.
3. **Barre d'outils** (`header.toolbar`) — 4 boutons :
   - **Musique** : ouvre `musique/index.html` dans une fenêtre séparée
     (480×380). L'audio continue pendant la navigation.
   - **Police** : cycle de 5 polices (Special Elite, Courier, Georgia,
     Trebuchet, Verdana), mémorisé (`localStorage["font-idx"]`).
   - **Accueil** : retour relatif vers la racine.
   - **Clair / Sombre** : bascule du thème, mémorisé (`localStorage["theme"]`).

> Le centrage des trois menus est verrouillé par **trois mécanismes** (CSS
> `!important`, attribut `style` `!important`, et un script unique au chargement)
> pour résister à toute feuille de style externe.

### Galeries
- Grille adaptative ; chaque vignette affiche **nom de fichier + dimensions + taille**.
- **Lightbox** : clic sur une image → plein écran ; **Échap** ferme ;
  **flèches ←/→** naviguent ; clic sur le fond ferme.
- Formes de tuiles variées (cercle, hexagone, losange, trapèze, rectangle, carré)
  et en-têtes / motifs différents d'une page à l'autre.

### Musique
- 7 lecteurs HTML5 natifs, `preload="none"` (le son n'est chargé qu'au clic).
- Lien de téléchargement par piste.

### Curseurs
- Aucun fichier curseur (`.cur` / `.ani`) dans ce dossier : page non générée.
  (Le générateur sait les produire avec les instructions d'installation Windows
  si de tels fichiers sont présents.)

---

## 4. Ressources externes (échec silencieux)

Chaque page référence des ressources facultatives hébergées sur
`filedn.eu/llN3kr5vmyEBPIWCwFj3O6h/` (favicon, `style.css`, `basedusite.css`,
`script.js`). Elles sont chargées avec `onerror="this.remove()"` : **si elles
sont injoignables (hors-ligne), elles disparaissent sans casser la page.** Tout
le CSS et le JS nécessaires au fonctionnement sont **inlinés** dans chaque page.

- `menu.js` distant est **volontairement exclu** : il exécute
  `header.innerHTML = menuContent + header.innerHTML`, ce qui détruirait les
  boutons de la barre d'outils. Le menu est reproduit en HTML inline à la place.
- `script.js` distant est conservé (il enrichit les liens sociaux) ; ses
  modifications du DOM n'affectent pas l'interface car tous les gestionnaires
  d'événements utilisent la **délégation sur `document`** (ils survivent à toute
  réécriture du DOM).

---

## 5. Menu principal — table de cibles vérifiée

Cibles validées au pré-flight (catalogue source :
`https://filedn.eu/llN3kr5vmyEBPIWCwFj3O6h/index_links.js`). Dernière
vérification : **2026-06-03** — 11/11 raccordées (HTTP 200).

| # | Libellé | URL | Statut | Source |
|---|---------|-----|--------|--------|
| 1 | Accueil | `…/index.html` | 200 | racine |
| 2 | Menu Rapide | `…/index.html` | 200 | **fallback racine** (aucun équivalent au catalogue) |
| 3 | Aleatoire | `…/sitealeatoire/index.html` | 200 | catalogue |
| 4 | Mes Bannieres | `…/Les_Bannieres_De_Pascal/index.html` | 200 | catalogue |
| 5 | Musique Pascal | `…/La_Musique_Libre/index.html` | 200 | catalogue |
| 6 | Menu Sociaux | `…/menusociaux/index.html` | 200 | catalogue |
| 7 | Mon Arts | `…/Les_Toiles_De_Pascal/index.html` | 200 | catalogue |
| 8 | Video en ligne | `…/Video_En_Ligne/index.html` | 200 | catalogue |
| 9 | Clips Video | `…/clipenligne/index.html` | 200 | catalogue |
| 10 | Folie De Pascal | `…/Index_De_Folie_De_Pascal/index.html` | 200 | catalogue |
| 11 | Illution Optique | `…/300_illusions_Optiques/index.html` | 200 | catalogue |

> Base commune : `https://filedn.eu/llN3kr5vmyEBPIWCwFj3O6h/`.
> Le fichier `_menu_targets.json` (préfixé `_` = **artefact de build, hors
> livrable**) conserve ce mapping pour comparaison lors d'un futur passage.

---

## 6. Récapitulatif chiffré

| Élément | Nombre |
|---------|--------|
| Collections | **33** (32 galeries GIF + 1 musique) |
| Médias indexés | **3207** (3200 GIF + 7 MP3) |
| Pages HTML | **66** |
| Entrées menu principal | 11 / 11 raccordées (HTTP 200) |

---

*Thème 009 — Bibliobus itinérant · navigation hors-ligne · `<html lang="fr">` · UTF-8.*

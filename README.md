# Le Voyage de la Donnée 🌐

Expérience immersive **WebXR / A-Frame** pour le **Haut-Commissariat au Plan (HCP) Maroc**.

Consultable sur **Meta Quest 3S** via le navigateur intégré.

## Lancer localement

```bash
npx serve .
# puis ouvrir http://localhost:3000
```

## Déploiement GitHub Pages

Le fichier `index.html` est servi directement depuis la racine du repo.

Activer **GitHub Pages** → Source : `main` branch → `/ (root)`.

## Structure du projet

```
.
├── index.html      # Scène WebXR complète (single file)
├── .nojekyll       # Désactive le traitement Jekyll
└── README.md
```

## Fonctionnalités

| Station | Thème | Hologramme |
|---------|-------|------------|
| 01 · COLLECTE | Enquêtes & recensements | Carte du Maroc 3D |
| 02 · TRAITEMENT | GSBPM v5.1 | Engrenages animés |
| 03 · ANONYMISATION | Loi 09-08 / k-anonymat | Bouclier + cadenas |
| 04 · DIFFUSION | Open Data HCP | Globe + orbites |
| 05 · IA | Agents souverains | Réseau neuronal 3D |

- **Audio ambiant** : drone synthétique en boucle (Web Audio API)
- **Sons de transition** : carillon quand on approche une station
- **Interactions gaze** : regarder un panneau 2 s affiche les détails
- **Flèches au sol** : navigation pulsante entre les stations
- **Flux de particules** : données qui circulent le long des chemins
- **Compatible Quest 3S** : WebXR, joystick, regard

## Stack technique

- A-Frame 1.4.2
- HTML/CSS/JS pur — aucun bundler
- GitHub Pages

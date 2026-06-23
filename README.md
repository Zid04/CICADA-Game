# Cicada Game

Un jeu interactif amusant et engageant construit avec React et Vite.

## Fonctionnalités

- **Roue de la fortune** - Tourner la roue pour jouer
- **Scanner QR** - Intégration QR code pour partager et accéder
- **Questions** - Jeu de questions interactif
- **Glossaire** - Définitions et termes utiles
- **Règles** - Instructions du jeu
- **Tableau des vainqueurs** - Voir les gagnants
- **Conseils** - Aide contextuelle pendant le jeu

## Installation

### Prérequis
- Node.js (v14 ou supérieur)
- npm ou yarn

### Étapes d'installation

1. Cloner le repository :
```bash
git clone https://github.com/Zid04/Cicada-Game.git
cd Cicada-Game
```

2. Installer les dépendances :
```bash
npm install
```

3. Lancer le serveur de développement :
```bash
npm run dev
```

4. Accéder à l'application sur `http://localhost:5173`

## Structure du projet

```
src/
├── components/          # Composants React
│   ├── layout/         # Composants de mise en page
│   │   ├── advice.jsx
│   │   ├── footer.jsx
│   │   ├── navbar.jsx
│   │   ├── question.jsx
│   │   └── wheel.jsx
│   └── ui/             # Composants UI réutilisables
│       ├── section.jsx
│       └── terms.jsx
├── pages/              # Pages de l'application
│   ├── home.jsx
│   ├── glossary.jsx
│   ├── rules.jsx
│   └── scanner.jsx
├── data/               # Données statiques
│   ├── advices.js
│   ├── images.js
│   ├── questions.js
│   ├── themeOfWheel.js
│   └── winnerData.js
└── utils/              # Utilitaires
    └── history.js
```

## Build

Pour créer une version optimisée pour la production :
```bash
npm run build
```

## Stack technologique

- **React** - Bibliothèque UI
- **Vite** - Bundler ultra-rapide
- **Tailwind CSS** - Framework CSS utilitaire
- **PostCSS** - Processeur CSS
- **ESLint** - Linter de code

## Auteur

Zida Veronique Fanta

## License

MIT

## Support

Pour toute question ou problème, veuillez ouvrir une issue sur GitHub.

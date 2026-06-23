<<<<<<< HEAD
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
=======
# React + Vite

This template provides a minimal setup to get React working in Vite with HMR and some ESLint rules.

Currently, two official plugins are available:

- [@vitejs/plugin-react](https://github.com/vitejs/vite-plugin-react/blob/main/packages/plugin-react) uses [Babel](https://babeljs.io/) (or [oxc](https://oxc.rs) when used in [rolldown-vite](https://vite.dev/guide/rolldown)) for Fast Refresh
- [@vitejs/plugin-react-swc](https://github.com/vitejs/vite-plugin-react/blob/main/packages/plugin-react-swc) uses [SWC](https://swc.rs/) for Fast Refresh

## React Compiler

The React Compiler is enabled on this template. See [this documentation](https://react.dev/learn/react-compiler) for more information.

Note: This will impact Vite dev & build performances.

## Expanding the ESLint configuration

If you are developing a production application, we recommend using TypeScript with type-aware lint rules enabled. Check out the [TS template](https://github.com/vitejs/vite/tree/main/packages/create-vite/template-react-ts) for information on how to integrate TypeScript and [`typescript-eslint`](https://typescript-eslint.io) in your project.
>>>>>>> 2e6024bc0ff2bb458d7f50385902fbaeebe15a30

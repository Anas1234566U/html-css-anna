Projet : Intégration d’une maquette Figma

Objectif
Ce projet consiste à intégrer une maquette réalisée sur Figma en site web statique responsive.
L’accent est mis sur l’accessibilité (navigation clavier & focus visible), ainsi que sur la prise en charge du mode sombre et clair (Dark & Light theme), selon les standards modernes du web.

Fonctionnalités principales
• Intégration fidèle de la maquette Figma
• Respect de la structure, des styles et de l’identité visuelle
• Organisation des sections et des composants selon la maquette proposée
• Navigation clavier accessible
• Chaque élément interactif (, boutons…) bénéficie d’un focus visible et contrasté
• Utilisation des standards `:focus-visible` pour garantir un parcours clavier optimal
• Structure logique des balises pour faciliter la navigation des utilisateurs et des lecteurs d’écran
• Thème Dark & Light automatique
• Palette de couleurs gérée via des variables CSS dynamiques
• Détection automatique des préférences utilisateur (`prefers-color-scheme`)
• Possibilité d’ajouter facilement un toggle manuel pour changer le thème côté client
• Responsive Design
• Adaptation sur desktop et mobile
• Grilles CSS (grid/flex), typographies et marges fluides

Stack technique
• HTML5 : structuration sémantique, balisage accessible
• CSS3 : Grid/Flex, media queries, custom properties, gestion des thèmes

Structure des fichiers
/ (racine projet)
│── index.html
│── style/style.css
│── image/
│  
│── README.md

Accessibilité
• Focus visible : Les liens (`<a>`), boutons et éléments interactifs disposent d’un effet d’outline et fond coloré personnalisés lors de la navigation au clavier.
• Contraste des couleurs : Les palettes pour le mode clair et sombre sont conçues pour offrir un bon contraste  
• Navigation structurée : Ordre logique des sections et des éléments, balises sémantiques, titres hiérarchisés.

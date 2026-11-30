# BUILD

Arbre de progression interactif du parcours **Software Building** de Becoming.

## Utilisation

- Ouvrir `index.html` dans un navigateur moderne (aucune installation nécessaire).
- Sélectionner un défi disponible, valider chaque critère et fournir une preuve.
- Les défis suivants se débloquent uniquement lorsque tous leurs prérequis sont accomplis.
- Les acquis sont conservés dans le stockage local du navigateur. Exporter/importer un JSON pour sauvegarder ou transférer la progression.

## Architecture

- `index.html` : interface, styles, données des 23 défis, logique de dépendances et persistance.
- Les données sont intégrées dans le bloc JSON identifié par `data`. Les identifiants des défis doivent rester stables pour préserver les sauvegardes.
- Les connexions représentent un graphe orienté acyclique : un défi peut avoir plusieurs prérequis.
- Aucun compte, aucune dépendance externe, aucun serveur et aucune donnée confidentielle nécessaire.

## Publication GitHub Pages

Dans Settings → Pages, choisir Deploy from a branch → main → / (root) → Save si GitHub Pages est disponible pour le dépôt. Un dépôt privé nécessite un forfait GitHub compatible. Le site publié peut être public même si le dépôt est privé : ne pas inclure de données personnelles.

URL attendue après activation : https://evenson0.github.io/BUILD/

Accès de secours via le blog : https://evenson0.github.io/build/

## Évolution

Ce dépôt devient la source de développement indépendante de BUILD. La copie du blog reste temporairement disponible jusqu'à confirmation du déploiement indépendant. Les deux copies ne sont pas synchronisées automatiquement. La progression ne synchronise pas non plus les autres domaines de Becoming.

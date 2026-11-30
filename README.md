# BUILD

Tableau de progression personnelle avec dix arbres de compétences et 275 défis issus de Becoming.

## Domaines

Recherche, actuariat, mathématiques, Lean, écriture, carrière et leadership, création logicielle, anglais, capital et finance, condition physique.

## Utilisation

Ouvrir https://evenson0.github.io/BUILD/ ou `index.html` dans un navigateur moderne. Choisir un domaine, sélectionner un défi disponible, valider ses critères et fournir une preuve. Les successeurs deviennent disponibles lorsque tous leurs prérequis sont validés, y compris entre domaines.

La progression globale et par domaine est calculée automatiquement. Les acquis restent dans le navigateur (clé `build.progress.v1`, compatible avec la version précédente). Exporter/importer un JSON pour les transférer. Aucun compte ni serveur nécessaire. Ne pas enregistrer de données confidentielles dans les preuves. Les jalons physiques privilégient les routines soutenables et les capacités, sans objectifs chiffrés de poids.

## Architecture

`index.html` contient l'interface, les styles, les données JSON des défis et le moteur de dépendances. Les identifiants stables préservent les sauvegardes. Le graphe doit rester acyclique. Les critères sont généralement repris en anglais depuis Becoming. Aucun acquis n'est déclaré automatiquement.

## Publication

GitHub Pages : branche main, racine du dépôt. L'application est indépendante du blog ; les anciens tableaux Becoming ne sont pas synchronisés automatiquement avec les acquis locaux de BUILD.

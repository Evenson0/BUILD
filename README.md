# BUILD · Personal Development System

**FR / EN** · https://evenson0.github.io/BUILD/

## Français

BUILD est un système de progression personnelle autonome : 275 défis, dix domaines, 814 critères bilingues, prérequis inter-domaines, points d'expérience et journal. Sur mobile, la liste est le mode par défaut ; l'arbre reste accessible avec zoom et défilement. Les défis peuvent être épinglés, recherchés et filtrés.

Les titres, descriptions et critères sont personnalisables dans l'éditeur FR/EN. Les notes, preuves, cases cochées et brouillons d'édition sont sauvegardés localement ; Enregistrer applique les modifications au défi, Valider enregistre un acquis et déverrouille ses successeurs. Les prérequis sont conservés. Les données d'origine sont rétablissables.

Dans Réglages, exporter une sauvegarde JSON contenant les acquis, notes, modifications, brouillons, priorités, journal et préférences. L'import remplace les données locales. Les anciennes sauvegardes v1 sont compatibles. Les données ne sont ni synchronisées entre appareils ni chiffrées ; ne pas y saisir d'informations confidentielles. Les changements personnels ne sont pas des commits GitHub.

## English

BUILD is a standalone personal development system: 275 challenges, ten domains, 814 bilingual criteria, cross-domain prerequisites, experience points and an activity journal. Mobile defaults to list view; the tree remains available with zoom and scrolling. Challenges can be pinned, searched and filtered.

Titles, descriptions and criteria are customizable in the FR/EN editor. Notes, evidence, checkboxes and editing drafts are stored locally; Save applies edits, Complete records an achievement and unlocks successors. Prerequisites stay intact. Original challenge text can be restored.

In Settings, export a JSON backup with achievements, notes, edits, drafts, priorities, activity and preferences. Import replaces local data. Legacy v1 backups are supported. Data is neither synced between devices nor encrypted; do not enter confidential information. Personal edits are not GitHub commits.

## Architecture

- `index.html`: responsive UI and bilingual challenge dataset.
- `app.js`: dependency engine, views, localization and persistence.
- `build.workspace.v2`: local storage workspace, migrated from `build.progress.v1`.
- No external runtime dependencies; GitHub Pages deploys the main branch root.
- The former Becoming dashboard is not synchronized automatically.

# Règles du projet

## HTML5 sémantique
- Utiliser `header`, `nav`, `main`, `aside`, `section`, `footer`.
- Un seul `main` et un seul `h1` par page, titres dans l'ordre.
- Un lien pour naviguer, un `button` pour une action.

## Accessibilité (RGAA, niveau AA)
- `lang="fr"` et un `title` pertinent sur chaque page.
- Alternative textuelle sur les images (`alt=""` si décorative).
- Contraste d'au moins 4,5:1 pour le texte courant, 3:1 pour le grand texte.
- Navigation possible au clavier, focus visible.
- Chaque champ de formulaire a une étiquette.

## Git
- Conventional Commits : `feat:`, `fix:`, `docs:`, `style:`, `refactor:`, `chore:`.
- Une branche par tâche (`feat/nom`, `fix/nom`), pas de commit direct sur `main`.
- Ne jamais versionner `.env` ; tenir `.env.example` à jour.

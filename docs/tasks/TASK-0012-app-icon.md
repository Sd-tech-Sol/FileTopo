# TASK-0012 — Icône de l'application

- **Statut :** `IMPLEMENTED`
- **Ouverte le :** 2026-12-26
- **Livrée le :** 2026-12-26
- **Branche :** `task/0012-app-icon`
- **Autorisation humaine :** GO explicite du propriétaire du 2026-12-26 pour
  créer une nouvelle icône (« crée-en un nouveau, c'est correct »). Ce GO lève,
  pour cette tâche seulement, l'interdiction de `TASK-0011` sur un nouveau
  logo. Le propriétaire a aussi donné le GO pour publier (« go, fais tout »).

## Objectif

Remplacer l'icône par défaut de Tauri, et le favicon par défaut de Vite, par
une icône propre à FileTopo.

## Choix

- Courbes de niveau d'une colline vue de haut, en vert relief `#b8db82` sur un
  fond nuit. C'est la même idée que la marque déjà dessinée dans l'en-tête de
  l'interface (`.brand-mark` : trois courbes de niveau). La marque de l'en-tête
  ne change pas.
- Source vectorielle : `src-tauri/icons/icon-source.svg`.

## Périmètre

- `src-tauri/icons/` : les 16 fichiers déjà listés, regénérés par
  `tauri icon` à partir d'un rendu 1024 × 1024 de la source; ajout de
  `icon-source.svg`. Aucun nouveau format de plateforme (Android, iOS) n'est
  ajouté.
- `public/favicon.svg` et `index.html` : favicon de FileTopo à la place de
  celui de Vite.
- `docs/images/app-icon.svg` : la même icône, utilisée en tête de
  `README.md` et `README.fr.md`.

## Interdictions

- aucune modification du code Rust, des tests ou de la CI;
- aucune réécriture historique, aucun force-push, aucun tag.

## Validations

1. `pnpm check` et `pnpm test` réussis.
2. Icône regardée de 512 à 16 px sur fond sombre et sur fond clair.
3. CI Windows de la PR (compilation Tauri avec la nouvelle icône).

## Rapport d'implémentation

- Validations 1 et 2 faites : `pnpm check` réussi, `pnpm test` 36/36, icône
  lisible jusqu'à 32 px. À 16 px, on ne voit plus qu'une forme verte arrondie.
- Validation 3 : CI Windows de la PR #6 réussie; PR #6 fusionnée (`a2e7dc5`).
- Suite : `docs/images/social_preview.png` reprend la nouvelle icône; la même image est l'aperçu social du dépôt.
- Non testé localement : compilation Tauri et tests Rust (pas de Windows dans
  l'environnement de l'agent).

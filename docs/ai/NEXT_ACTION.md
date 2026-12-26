# NEXT_ACTION.md — Prochaine action

**Dernière mise à jour :** 2026-12-26

Ce fichier contient **exactement une** action.

---

## ACTION-0018 — Vérification indépendante de la présentation et de l'icône

- **Tâches visées :** `TASK-0011`, `TASK-0012`
- **Statut :** `PROPOSED`
- **Exécutant :** propriétaire ou orchestrateur (pas l'exécuteur des tâches)
- **Phase :** maintenance de la publication source

### Objet

Regarder le site (https://sd-tech-sol.github.io/FileTopo/), la bande-annonce,
les trois guides et la nouvelle icône, puis poser `VERIFIED` sur preuves, ou
noter ce qui doit changer.

### Point de départ vérifié le 2026-12-26

- La PR #5 est fusionnée dans `main` (`9714091`) et GitHub Pages est actif.
- `TASK-0012` : `pnpm check` réussi, `pnpm test` 36/36. La compilation Tauri
  avec la nouvelle icône est faite par la CI Windows de sa PR.
- La PR #1 est fermée sans merge : elle était déjà couverte par `main`.

### Interdit dans cette action

- aucune réécriture historique, aucun force-push, aucun tag.

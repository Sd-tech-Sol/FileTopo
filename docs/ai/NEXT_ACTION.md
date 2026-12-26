# NEXT_ACTION.md — Prochaine action

**Dernière mise à jour :** 2026-12-25

Ce fichier contient **exactement une** action.

---

## ACTION-0017 — Revue humaine de la présentation

- **Tâche visée :** `TASK-0011`
- **Statut :** `PROPOSED`
- **Exécutant :** propriétaire
- **Phase :** maintenance de la publication source

### Objet

Examiner la PR #5 (`presentation/site-videos-readme` vers `main`) et le site
de la branche `gh-pages`, regarder la bande-annonce et les trois guides, puis
décider du merge et de l'activation de GitHub Pages.

### Point de départ vérifié le 2026-12-25

`TASK-0011` est `IMPLEMENTED`, non `VERIFIED`. `pnpm check` et `pnpm test`
(36/36) sont réussis; aucun code d'application, test ou CI n'est modifié. Le
site a été affiché en anglais, en français et en largeur téléphone, sans
erreur de console ni débordement. La recherche de traces dans les fichiers
ajoutés n'a rien trouvé.

### Interdit dans cette action

- aucun merge, aucun paramètre de dépôt modifié par un agent sans GO;
- aucune réécriture historique, aucun force-push, aucun tag;
- aucun nouveau logo : l'identité visuelle finale reste non décidée.

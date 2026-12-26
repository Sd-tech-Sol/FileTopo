# TASK-0011 — Page de présentation, site et vidéos de démonstration

- **Statut :** `IMPLEMENTED`
- **Ouverte le :** 2026-12-25
- **Livrée le :** 2026-12-25
- **Branche locale :** `presentation/site-videos-readme`
- **Autorisation humaine :** demande du propriétaire du 2026-12-25 : donner à
  ses projets sérieux une présentation professionnelle commune (README FR/EN,
  site GitHub Pages, vidéo de présentation et tutoriels FR/EN), montrer le
  résultat avant toute publication, puis livrer un script final que le
  propriétaire exécute lui-même pour activer les pages.

## Objectif

Rendre FileTopo compréhensible en moins d'une minute pour un visiteur ou un
recruteur : un en-tête de README plus clair, une bande-annonce, trois courts
tutoriels sous-titrés FR/EN et une page de présentation bilingue.

## Périmètre autorisé

- tourner les vidéos uniquement sur l'aperçu Web local et sa démonstration
  synthétique de 128 éléments (`src/lib/demo.ts`), sans aucun dossier réel;
- ajouter des images et vidéos sous `docs/images/` et sur une branche
  `gh-pages` dédiée au site;
- réécrire l'en-tête de `README.md` et `README.fr.md` sans retirer les
  sections existantes ni changer leurs limites déclarées;
- pousser la branche `presentation/site-videos-readme`, ouvrir une PR en
  brouillon, pousser la branche `gh-pages`.

## Interdictions

- aucun merge dans `main` sans nouveau GO du propriétaire;
- aucune décision d'identité visuelle finale : aucun nouveau logo; seule la
  marque déjà présente dans l'en-tête de l'interface est reproduite;
- aucune modification du code de l'application, de ses tests ou de sa CI;
- aucune réécriture historique, aucun force-push, aucun tag;
- aucune donnée personnelle, aucun chemin local réel, aucun ancien nom de
  compte dans le contenu ajouté;
- aucun paramètre de dépôt modifié par l'agent (Pages, About, sujets) : ils
  restent au script final exécuté par le propriétaire.

## Livrables

1. `docs/images/` : aperçu animé, image de partage social.
2. Bande-annonce et trois tutoriels (installer depuis la source, explorer la
   carte, utiliser l'index accessible), sous-titres FR/EN.
3. Site bilingue sur la branche `gh-pages`.
4. En-têtes de `README.md` et `README.fr.md`.

## Validations requises

1. `pnpm check` et `pnpm test` inchangés et réussis.
2. Lecture des images clés de chaque vidéo à pleine taille.
3. Site affiché en FR, en EN et en largeur téléphone, sans débordement ni
   erreur de console.
4. Recherche de traces (chemins personnels, ancien compte, courriels) dans
   tous les fichiers ajoutés.

## Critères d'acceptation

- les vidéos ne montrent que la démonstration synthétique;
- chaque affirmation du README et du site correspond au comportement actuel de
  la version `0.1.0-alpha.1` (source seulement, Windows, lecture seule);
- l'état `VERIFIED` n'est posé que par une vérification indépendante.

## Rapport d'implémentation

- Commit `3c42743` sur `presentation/site-videos-readme`, PR #5 en brouillon.
- Branche `gh-pages` (commit `494a7ce`) : `index.html`, `style.css`,
  `logo.svg`, `media/` (4 vidéos, affiches, vignettes, sous-titres FR/EN,
  image de partage), `.nojekyll`.
- Validations 1 à 4 exécutées : `pnpm check` réussi, `pnpm test` 36/36; images
  clés de chaque vidéo lues à pleine taille; site sans erreur de console ni
  débordement en EN, FR et à 390 px; 0 trace dans les fichiers ajoutés.
- Non testé : compilation Tauri et tests Rust (aucun code Rust modifié).
- GitHub Pages n'est pas activé : c'est un paramètre de dépôt réservé au
  script du propriétaire.

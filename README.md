# kiwi-flow-test

Repo bac à sable pour tester le workflow de branches avant de l'appliquer à Kiwi.

## Branches

| Branche  | Rôle                              | Reçoit depuis                                         |
|----------|-----------------------------------|-------------------------------------------------------|
| `main`   | Développement                     | Travail quotidien + merge auto depuis `stage`         |
| `stage`  | QA (gelée pendant un cycle QA)    | Merge de `main` à un commit choisi + fixes QA         |
| `stable` | Version validée, lecture seule    | `stage` uniquement (fast-forward), taggée à chaque promotion |

## Règles

1. **main → stage** : on merge un commit précis de `main` où le projet est « propre »
   (`git merge <sha>`). Le travail en cours doit être désactivé par défaut
   (maps hors cook, features derrière une cvar / un flag à `false`).
2. **Pendant un cycle QA**, `stage` ne reçoit plus rien de `main`, uniquement des fixes (`[Fix] ...`),
   poussés directement (pas de PR).
3. **Fixes** : faits sur `stage`, puis **mergés automatiquement** `stage → main` par une GitHub Action
   (merge, pas cherry-pick, pour garder une base commune à jour et éviter les conflits sur les binaires).
   En cas de conflit, l'action prévient au lieu de forcer.
4. **stage → stable** : en fin de QA, fast-forward + tag de version. Personne ne pousse directement sur `stable`.

## Merge auto stage → main

Workflow : [`.github/workflows/auto-merge-stage.yml`](.github/workflows/auto-merge-stage.yml), déclenché à chaque push sur `stage`.

| Situation | Ce que fait l'action |
|---|---|
| `main` contient déjà `stage` | Rien. |
| Merge sans conflit | Commit `[Auto] Merge stage into main` poussé sur `main` + message Discord (vert) avec la liste des commits. |
| Conflit | Rien n'est poussé sur `main`. Création d'une branche `auto-merge/stage-<sha>` (copie de `stage`) et d'une **PR vers `main`**, message Discord rouge avec le lien de la PR. |
| Conflit alors qu'une PR `auto-merge/` est déjà ouverte | Pas de nouvelle PR : commentaire sur la PR existante + message Discord. |
| PR `auto-merge/` mergée | Suppression de la branche `auto-merge/`, puis nouveau merge auto pour reporter les fixes arrivés entre-temps sur `stage`. |
| `main` a bougé pendant le run | Re-fetch et nouvelle tentative (3 max). |

**En cas de conflit**, un dev résout la PR avec Fork :

1. **Fetch**, puis checkout de la branche `auto-merge/stage-<sha>`.
2. Clic droit sur `main` → **Merge into current branch**.
3. Résoudre les conflits, commit, **Push**.
4. Sur GitHub, quand la PR est verte : **Merge pull request**.

`stage` n'est jamais modifiée par ce flow. Ne jamais merger `main` dans `stage`.

**Réglages du repo nécessaires**

- *Settings → Actions → General* : « Allow GitHub Actions to create and approve pull requests » activé.
- *Settings → General → Pull Requests* : seul « Allow merge commits » est activé (pas de squash ni de rebase,
  qui feraient perdre à `main` la trace de ce qui vient de `stage`, comme un cherry-pick).

**Limites connues**

- Le push de l'action sur `main` ne déclenche pas le workflow `Notify Discord` (sécurité anti-boucle de GitHub).
  C'est l'action elle-même qui envoie le message Discord du merge.
- L'action ne peut pas pousser sur `main` un merge qui modifie un fichier de `.github/workflows/`
  (le jeton automatique n'a pas ce droit). Toute modif de workflow sur `stage` doit être mergée dans `main`
  à la main, en poussant `main` **avant** `stage`.
- Un fichier binaire (`.uasset`, `.umap`) modifié des deux côtés donne toujours un conflit :
  il faut choisir une des deux versions.

## Fichiers de test

- `Notes/feature.txt` : fichier texte pour tester les conflits classiques.
- `Content/**/*.uasset` : faux assets binaires (Git LFS) pour tester les conflits binaires.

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

## Fichiers de test

- `Notes/feature.txt` : fichier texte pour tester les conflits classiques.
- `Content/**/*.uasset` : faux assets binaires (Git LFS) pour tester les conflits binaires.

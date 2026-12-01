# kiwi-flow-test

Repo bac à sable pour tester le workflow de branches avant de l'appliquer à Kiwi.

## Branches

| Branche  | Rôle                              | Reçoit depuis                                         |
|----------|-----------------------------------|-------------------------------------------------------|
| `main`   | Développement                     | Travail quotidien + merge auto depuis `stage`         |
| `stage`  | QA (gelée pendant un cycle QA)    | Merge de `main` à un commit choisi + fixes QA         |
| `stable` | Version validée, lecture seule    | `stage` uniquement, par PR, taggée à chaque promotion |

## Règles

1. **main → stage** : on merge un commit précis de `main` où le projet est « propre »
   (`git merge <sha>`). Le travail en cours doit être désactivé par défaut
   (maps hors cook, features derrière une cvar / un flag à `false`).
2. **Pendant un cycle QA**, `stage` ne reçoit plus rien de `main`, uniquement des fixes (`[Fix] ...`),
   poussés directement (pas de PR).
3. **Fixes** : faits sur `stage`, puis **mergés automatiquement** `stage → main` par une GitHub Action
   (merge, pas cherry-pick, pour garder une base commune à jour et éviter les conflits sur les binaires).
   En cas de conflit, l'action prévient au lieu de forcer.
4. **stage → stable** : en fin de QA, PR `stage` → `stable` mergée (merge commit) + tag de version.
   Personne ne peut pousser directement sur `stable` (bloqué par GitHub).

## Protections (rulesets GitHub)

*Settings → Rules → Rulesets*. Disponibles sur un repo public, ou privé avec un plan payant (Pro / Team).

| Branche | Règles | Conséquence |
|---|---|---|
| `stable` | PR obligatoire (0 approbation, merge commit uniquement), pas de force-push, pas de suppression | Push direct refusé (`GH013 … Changes must be made through a pull request`). Promotion = PR `stage` → `stable`. |
| `main`, `stage` | Pas de force-push, pas de suppression | Pushes directs libres (fixes QA, travail dev, merge auto de l'action). |

**Promouvoir une version** (fin de cycle QA) :

La promotion est **manuelle** : aucune PR n'est créée automatiquement.
Un merge `stage` → `stable` fait en local puis poussé (Fork ou ligne de commande) est **refusé** par GitHub
(`GH013 … Changes must be made through a pull request`) : il faut passer par une PR.

1. **Ouvrir la PR** `stage` → `stable`, au choix :
   - sur GitHub : *Pull requests → New pull request*, base `stable` ← compare `stage`, titre du genre `Release 0.3` ;
   - en ligne de commande :
     ```
     gh pr create --base stable --head stage --title "Release 0.3" --fill
     ```
2. **Relire la PR** (la liste des commits = ce qui part en stable), puis **Merge pull request**.
   Le contenu de `stable` devient identique à celui de `stage`
   (`stable` reçoit un commit de merge, mais n'a jamais de contenu propre).
3. **Tagger** le commit de merge : `git fetch` puis `git tag v0.3 origin/stable` et `git push origin v0.3`
   (ou clic droit sur le commit → *New Tag* dans Fork, puis push du tag).
4. **Prévenir l'équipe** sur Discord (le push sur `stable` est déjà notifié par `Notify Discord`).
5. Le cycle QA suivant peut commencer : merge d'un commit choisi de `main` dans `stage`.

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

Après le merge de la PR : supprimer sa branche locale `auto-merge/...` dans Fork (clic droit → **Delete**).

Pour que les branches distantes supprimées sur GitHub (`origin/auto-merge/...`) disparaissent aussi à chaque fetch,
lancer une fois par poste :

```
git config --global fetch.prune true
```

Le réglage vaut pour tous les repos du poste, et Fork le respecte (il utilise la config Git).
Pour ne l'activer que sur ce repo : la même commande sans `--global`, lancée dans le dossier du projet.
Les branches **locales** ne sont jamais supprimées automatiquement.

### Conflit sur un binaire (`.uasset`, `.umap`) : le fix QA d'abord, puis on refait le travail dev

Git ne sait pas fusionner deux versions d'un binaire : on garde **le fix QA en entier**,
puis on **refait le travail dev par-dessus, dans Unreal, sur `main`**.
Le travail dev n'est jamais perdu : sa version reste dans l'historique.

**Qui est qui** pendant la résolution (on est sur `auto-merge/...` = copie de `stage`, et on y merge `main`) :

| Fork / Git | Version | |
|---|---|---|
| *ours* / *mine* / branche courante | `stage` (fix QA) | ✅ à garder |
| *theirs* / `main` | travail dev | à refaire ensuite |

**1. Résoudre la PR en gardant le fix**

Dans Fork : merge de `main` dans la branche `auto-merge/...`, choisir la version de la branche courante pour le binaire,
commit, push, puis **Merge pull request** sur GitHub. En ligne de commande :

```
git merge origin/main
git checkout --ours Content/Chemin/Asset.uasset
git add Content/Chemin/Asset.uasset
git commit --no-edit
git push
```

**2. Retrouver la version écrasée**

Le commit du dev : `git log origin/main -- Content/Chemin/Asset.uasset` (ou l'historique du fichier dans Fork).
Son auteur est la bonne personne pour refaire le travail.

- **Dans Unreal** (le plus pratique pour un Blueprint) : ouvrir l'asset → *Revision Control → History* →
  sélectionner la révision du dev → **Diff**. Le plugin Git doit être actif.
- **En copie de fichier**, pour l'ouvrir dans un autre checkout :
  ```
  git show <sha_dev>:Content/Chemin/Asset.uasset | git lfs smudge > C:\temp\Asset_dev.uasset
  ```
  ⚠️ `git show` seul donne le *pointeur* LFS (3 lignes de texte), pas le binaire : le `git lfs smudge` est obligatoire.
  Ne pas copier ce fichier dans `Content/` à côté de l'original (deux packages identiques → problèmes dans Unreal).

**3. Refaire le travail sur `main`**

Le dev reproduit ses modifs dans l'éditeur, sur la version qui contient le fix, et commit **sur `main`**
(pas sur `stage` : c'est du travail dev, pas un fix QA). Exemple :
`Reapply: nouveau pattern de deplacement BP_Target (sur base du fix hitbox)`.

*Variante* : faire les étapes 1 et 3 d'un coup dans la PR (garder le fix + refaire le travail dev dans le commit de merge).
`main` n'est jamais sans le travail dev, mais le commit de merge mélange résolution et nouveau travail : moins lisible.

**Pour limiter ces cas** : prévenir sur Discord avant de toucher un asset partagé pendant un cycle QA
(« je touche à `BP_Target` »). Le verrouillage LFS (`lockable`) le rendrait automatique, mais un verrou bloque
le fichier sur **toutes** les branches.

**Réglages du repo nécessaires**

- *Settings → Actions → General* : « Allow GitHub Actions to create and approve pull requests » activé.
- *Settings → General → Pull Requests* : seul « Allow merge commits » est activé (pas de squash ni de rebase,
  qui feraient perdre à `main` la trace de ce qui vient de `stage`, comme un cherry-pick).
- *Settings → Secrets and variables → Actions* :
  - secret `DISCORD_COMMITS_WEBHOOK` : URL du webhook Discord ;
  - variable (onglet *Variables*) `DISCORD_CONFLICT_MENTION` : qui pinger sur les alertes de conflit.
    Vide ou absente = pas de ping. Valeurs possibles : `@everyone`, `@here`, ou un rôle `<@&ID_DU_ROLE>`
    (ID du rôle : Discord en mode développeur → *Paramètres du serveur → Rôles* → clic droit sur le rôle → *Copier l'identifiant*).

## Alerte : fichier en conflit modifié sur main

Workflow : [`.github/workflows/conflict-watch-main.yml`](.github/workflows/conflict-watch-main.yml), déclenché à chaque push sur `main`.

Si un fichier poussé sur `main` fait partie d'une PR `auto-merge/` encore ouverte, message Discord orange (avec le ping
`DISCORD_CONFLICT_MENTION`) : *« X a poussé sur main des fichiers en conflit dans la PR #N »*.
Pour un binaire, c'est la version du fix QA qui sera gardée : la modif poussée devra être refaite après le merge de la PR.
**Tant qu'une PR de conflit est ouverte, ne pas toucher aux fichiers qu'elle contient sur `main`.**

**Limites connues**

- Le push de l'action sur `main` ne déclenche pas le workflow `Notify Discord` (sécurité anti-boucle de GitHub).
  C'est l'action elle-même qui envoie le message Discord du merge.
- L'action ne peut pas pousser sur `main` un merge qui modifie un fichier de `.github/workflows/`
  (le jeton automatique n'a pas ce droit). Toute modif de workflow sur `stage` doit être mergée dans `main`
  à la main, en poussant `main` **avant** `stage`.
- Un fichier binaire (`.uasset`, `.umap`) modifié des deux côtés donne toujours un conflit :
  il faut choisir une des deux versions (voir la procédure plus haut).

## Fichiers de test

- `Notes/feature.txt` : fichier texte pour tester les conflits classiques.
- `Content/**/*.uasset` : faux assets binaires (Git LFS) pour tester les conflits binaires.

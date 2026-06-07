# Mission 00 — Défis

> **Arc 1 — Bienvenue à bord** · Mission 00/24 · précédent : — · suivant : `01-contacts-urgence`

------

> ⚠️ **Règle livre fermé.** Ces défis se font sans ouvrir l'atelier. Les **docs officielles**
> sont autorisées ([uv](https://docs.astral.sh/uv/), [git-scm.com](https://git-scm.com/doc)).
> L'atelier est interdit. L'IA refuse tout indice : si tu lui demandes de l'aide pendant un
> défi, elle répondra « livre fermé — tu connais la règle. »
>
> Chaque défi est **chronométré**. Lance le chrono avant de commencer, note l'heure de fin.
> Le temps dépensé est une information pour toi, pas une sanction.

------

## Défi 1 — Refaire de zéro (15 min)

**Situation :** Tu dois préparer le poste d'un nouveau membre de l'équipe qui arrive
demain matin. Son laptop est neuf. Rien n'est installé, aucun dépôt n'existe.

**Travail à faire :** Reproduis l'intégralité du setup de la mission 00 dans un dossier
jetable, sans rouvrir l'atelier.

```bash
# Crée un dossier de travail isolé
mkdir -p /tmp/onboarding-blanc
cd /tmp/onboarding-blanc
```

Depuis cet endroit, reconstitue :

1. Un projet Python initialisé avec `uv` (src layout, Python 3.12).
2. Un dépôt Git sur la branche `main`.
3. Un `.gitignore` couvrant au minimum `.venv/`, `__pycache__/` et `.env`.
4. Un `README.md` minimal (nom du projet, description, instructions de démarrage).
5. Un premier commit avec un message Conventional Commits valide.
6. Un tag `mission-00-done`.

**Critère de réussite :** Les commandes de `validation.md` (adaptées à
`/tmp/onboarding-blanc/`) passent toutes au vert — à l'exception des critères suivants
qui ne s'appliquent pas ici :
- **Critère 8** (assets Claude) : le dossier `karukera-ap` n'est pas accessible depuis `/tmp`.

**Preuve exigée :** Montre la sortie de ces deux commandes avant de cocher le défi comme
réussi :

```bash
git log --oneline
git tag
```

------

## Défi 2 — Sabotage : un secret dans l'historique (10 min)

**Situation :** La commande `setup.md` a été appliquée. Un fichier `.env` contenant une
clé d'API a été commité par erreur. Tu arrives le matin, tu regardes le log, et tu
réalises le problème.

**Point de départ :** Applique le sabotage décrit dans `setup.md`, puis reviens ici.

---

**Travail à faire :**

**1. Constater le problème (2 min)**

Examine l'état du dépôt et l'historique. Réponds à ces deux questions *avant* de toucher
quoi que ce soit :

- Quel commit a introduit le fichier `.env` ?
- Quelle est la valeur exposée dans ce commit ?

**2. Expliquer le risque (1 min)**

En une ou deux phrases : pourquoi ce commit est-il problématique, même si on supprime
le fichier au prochain commit ?

**3. Corriger proprement sans réécrire l'historique (7 min)**

Retire le fichier `.env` de l'index Git et assure-toi qu'il ne sera plus jamais commité,
sans toucher à l'historique existant.

> ⚠️ **Contrainte :** Ne pas réécrire l'historique (`git rebase -i`, `git reset --hard`,
> `git filter-branch`, `git filter-repo` sont **interdits** pour ce défi). La réécriture
> d'historique est une opération à part entière qui sera abordée plus tard dans le
> parcours. Ici, on apprend d'abord à contenir le problème proprement.

**Preuve exigée :** Montre la sortie de ces deux commandes après correction. Elles doivent
être exactement telles qu'indiquées ci-dessous pour que le défi soit réussi :

```bash
git status
# Attendu : rien dans l'index, .env listé comme "untracked"

git log --oneline
# Attendu : au moins trois commits visibles — bootstrap + sabotage + correction
```

**Critère de réussite :** `git check-ignore -q .env && echo "ignoré"` affiche `ignoré`.
`git ls-files --cached .env` ne retourne rien. `.env` est présent sur le disque (non
supprimé) mais non suivi par git. L'historique compte au moins trois commits
(bootstrap + sabotage + correction).

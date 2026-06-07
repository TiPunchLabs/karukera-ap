# Mission 05 — Défis à livre fermé

> **Arc 1 — Bienvenue à bord** · Mission 05/24 · précédent : `04-script-sans-peur` · suivant : `06-une-alerte-cest-quoi`

------

> ⚠️ **Règle des défis — livre fermé.**
> L'atelier (`atelier-guide.md`) est **interdit**. Les docs officielles Python
> ([docs.python.org](https://docs.python.org)) et la page de ruff ([docs.astral.sh/ruff](https://docs.astral.sh/ruff))
> sont autorisées. Pas d'IA, pas de Slack, pas de Stack Overflow.
>
> Critère de réussite : tous les critères de `validation.md` passent au vert.

------

## Défi 1 — Refaire de zéro (30 min)

**Contexte :** Tu viens de rejoindre l'équipe Karukera AP. On te donne l'accès au dépôt
à l'état de la mission 04 (`mission-04-done`) et le ticket de Rudy. Tu dois faire le
refactoring complet sans regarder l'atelier.

**Mise en place (obligatoire avant de commencer) :**

Crée un espace de travail isolé sans toucher ton dépôt principal :

```bash
# Clone ton dépôt dans un dossier temporaire pour ce défi
cd /tmp
git clone /chemin/vers/ton/karukera-alertes karukera-alertes-defi1
cd karukera-alertes-defi1
git checkout mission-04-done
```

> ⚠️ Ne travaille **jamais** sur ce clone avec `git push` — ce n'est pas ton dépôt
> de référence. C'est un bac à sable.

**Objectif :** À partir de l'état `mission-04-done`, reproduire le refactoring :

1. Créer une branche de travail.
2. Créer les trois modules dans `src/karukera_alertes/` (`dates`, `config` avec les
   chemins **et** la boîte géographique, `io_utils`).
3. Faire importer les **trois** scripts depuis le package : `water_report.py`
   (dates + config + io_utils), `quake_report.py` (la bbox depuis `config`), et
   `show_contacts.py` (le chemin `data/` depuis `config`).
4. Corriger les tests pour qu'ils restent verts.
5. Installer ruff, formater le projet, et vérifier que `ruff check .` passe au vert.
6. Commiter avec un message Conventional Commits, merger, supprimer la branche.

**Preuve attendue :** Tous les critères de `validation.md` passent au vert dans ton
clone. Copie la sortie des commandes de validation dans un fichier texte.

------

## Défi 2 — Sabotage : import circulaire (15 min)

**Contexte :** Marco vient de regarder ton code. Il a l'air satisfait — mais il vient
de te faire une remarque bizarre : « Lance le script et regarde ce qui se passe. »

Pour ce défi, applique d'abord le sabotage décrit dans `setup.md` (bloc « Défi 2 »),
puis diagnostique et répare.

**Objectif :**

1. Appliquer le sabotage (voir `setup.md`).
2. Lancer le script :

```bash
uv run python scripts/water_report.py data/coupures.csv
```

3. Lire le traceback **de bas en haut** (rappel mission 04).
4. Identifier le type d'erreur et la cause — sans ouvrir l'atelier.
5. Réparer le code.
6. Relancer le script : il doit fonctionner à nouveau.

**Preuve attendue :**

- La ligne exacte du traceback qui nomme l'erreur (copie-la).
- Une phrase qui explique pourquoi cette erreur se produit.
- Le code corrigé (quelle ligne as-tu supprimée ou déplacée ?).

------

## Défi 3 — Audit Marco : l'historique Git (15 min)

**Contexte :** Marco regarde l'historique Git du repo et te dit : « Je veux comprendre
qui a fait quoi sans lire une ligne de code. Là, c'est illisible. »

Pour ce défi, applique d'abord le sabotage décrit dans `setup.md` (bloc « Défi 3 »),
qui crée deux commits non conformes dans l'historique. Puis répare.

**Objectif :**

1. Applique le sabotage (voir `setup.md`).
2. Lance `git log --oneline` — constate les deux commits non conformes.
3. Réécris le message du **dernier commit** avec `git commit --amend`.

```bash
git commit --amend -m "type: message conforme à Conventional Commits"
```

4. Tente de réécrire le message de l'avant-dernier commit. Tu te heurteras à une
   limite : `git commit --amend` ne touche que le **dernier** commit. Pour les plus
   anciens, il faudrait `git rebase -i` — hors périmètre de cet arc.
   Note cette limite dans ta preuve.

**Preuve attendue :**

- Capture du `git log --oneline` avant (2 commits non conformes visibles).
- Capture du `git log --oneline` après (au moins le dernier commit est conforme).
- Une phrase qui explique pourquoi `git commit --amend` ne suffit pas pour les commits
  plus anciens.

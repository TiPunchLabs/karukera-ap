# Mission 05 — Validation

> **Arc 1 — Bienvenue à bord** · Mission 05/24 · précédent : `04-script-sans-peur` · suivant : `06-une-alerte-cest-quoi`

------

> Exécute chaque commande depuis le dossier `karukera-alertes/`. Chaque critère doit
> afficher `OK` pour que la mission soit validée.

------

## Checklist

**1. Les trois modules du package existent**

```bash
test -f src/karukera_alertes/dates.py && \
test -f src/karukera_alertes/config.py && \
test -f src/karukera_alertes/io_utils.py && \
echo OK
```

*Vérifie que les trois modules partagés ont bien été créés dans le package.*

---

**2. Le package est importable et `parse_date` est accessible**

```bash
uv run python -c "from karukera_alertes.dates import parse_date; print('OK')"
```

*Le package est installé dans le venv par uv — l'import doit fonctionner sans erreur.*

---

**3. Aucune définition de `strptime` ne reste dans `scripts/`**

```bash
! grep -rn "strptime" scripts/ && echo OK
```

*La logique de parsing de dates est uniquement dans `src/karukera_alertes/dates.py`.*

---

**4. `quake_report.py` importe la boîte géographique depuis le package**

```bash
grep -q "from karukera_alertes.config import" scripts/quake_report.py && \
! grep -qE "^LON_MIN *=" scripts/quake_report.py && \
echo OK
```

*Les bornes `LON_MIN`…`LAT_MAX` ne sont plus codées en dur dans `quake_report.py` —
elles viennent de `config.py`. Plus de constante géographique dupliquée dans un script.*

---

**5. `show_contacts.py` importe le chemin des données depuis le package**

```bash
grep -q "from karukera_alertes.config import DATA_DIR" scripts/show_contacts.py && echo OK
```

*Le chemin `data/` n'est plus codé en dur dans `show_contacts.py` — il vient de `config.py`.
Les trois scripts importent désormais depuis `karukera_alertes`.*

---

**6. Les tests pytest passent**

```bash
uv run pytest -q 2>&1 | grep -qE "[0-9]+ passed" && echo OK
```

*Le refactoring n'a rien cassé — les tests prouvent que le comportement est inchangé.*

---

**7. Ruff ne signale aucune erreur**

```bash
uv run ruff check . && echo OK
```

*Le code est propre selon les règles ruff.*

---

**8. Le script water_report fonctionne avec le package**

```bash
uv run python scripts/water_report.py data/coupures.csv > /dev/null && echo OK
```

*Le script s'exécute sans erreur avec les données réelles.*

---

**9. L'historique Git contient un commit de type `refactor:`**

```bash
git log --oneline | grep -qE "^[0-9a-f]+ refactor:" && echo OK
```

*La convention Conventional Commits a été appliquée pour ce chantier.*

---

**10. La branche de travail a été mergée et supprimée**

```bash
! git branch | grep -q "refactor/shared-package" && echo OK
```

*La branche de feature est supprimée — `main` intègre tout le travail.*

------

## Résultat

Si toutes les commandes affichent `OK` :

```
Mission 05 validée. Arc 1 terminé.
```

Pose le tag de fin de mission :

```bash
git tag mission-05-done
```

------

## Arc 1 terminé

Tu viens de terminer l'**Arc 1 — Bienvenue à bord**. Cinq missions, un repo produit
qui grandit, les fondations techniques posées : scripts robustes, tests, package,
linter, Git en équipe.

Avant de passer à l'Arc 2, lance `/retro` pour faire le bilan des compétences avec
l'équipe — ou relis les fiches de révision des cinq missions pour consolider.

Mission suivante : [`../06-une-alerte-cest-quoi/`](../06-une-alerte-cest-quoi/)

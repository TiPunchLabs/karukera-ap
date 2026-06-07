# Mission 04 — Validation

> **Arc 1 — Bienvenue à bord** · Mission 04/24 · précédent : `03-coupures-eau` · suivant : `05-range-ce-code`

------

> Exécute chaque commande depuis le dossier `karukera-alertes/`. Chaque critère doit
> afficher `OK` pour que la mission soit validée.

------

## Checklist

**1. Le script existe**

```bash
test -f scripts/water_report.py && echo OK
```

*Vérifie que le fichier script est bien présent dans `scripts/`.*

---

**2. Un fichier absent produit un message d'erreur (pas un traceback Python)**

```bash
uv run python scripts/water_report.py /inexistant.csv 2>&1 | grep -qi "introuvable" && \
! uv run python scripts/water_report.py /inexistant.csv 2>&1 | grep -qi "traceback" && \
echo OK
```

*Le script doit produire un message contenant « introuvable » ET ne pas produire de traceback.*

---

**3. Un fichier absent produit un code de sortie 1**

```bash
uv run python scripts/water_report.py /inexistant.csv >/dev/null 2>&1
test $? -eq 1 && echo OK
```

*Convention Unix : code 0 = succès, code 1 = erreur. Le script signale l'échec correctement.*

---

**4. Le script affiche un usage compréhensible avec `--help`**

```bash
uv run python scripts/water_report.py --help | grep -qi "usage" && echo OK
```

*Vérifie que `--help` produit une aide contenant le mot « usage ».*

---

**5. Les tests pytest passent**

```bash
uv run pytest -q 2>&1 | grep -qE "[0-9]+ passed" && echo OK
```

*Au moins un test doit passer. La mission exige 3 tests verts minimum.*

---

**6. Le script est idempotent — deux exécutions successives donnent le même résultat**

```bash
uv run python scripts/water_report.py data/coupures.csv >/dev/null && \
uv run python scripts/water_report.py data/coupures.csv >/dev/null && \
echo OK
```

*Deux exécutions successives se terminent sans erreur.*

---

**7. Le commit de durcissement est présent dans l'historique**

```bash
git log --oneline | grep -qi "harden" && echo OK
```

*Vérifie qu'un commit mentionnant « harden » existe dans l'historique Git.*

------

## Résultat

Si toutes les commandes affichent `OK` :

```
Mission 04 validée. Tu peux passer à la mission 05.
```

Pose le tag de fin de mission :

```bash
git tag mission-04-done
```

Mission suivante : [`../05-range-ce-code/`](../05-range-ce-code/)

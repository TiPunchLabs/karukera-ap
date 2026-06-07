# Mission 03 — Validation

> **Arc 1 — Bienvenue à bord** · Mission 03/24 · précédent : `02-seisme-whatsapp` · suivant : `04-script-sans-peur`

------

> Exécute chaque commande depuis le dossier `karukera-alertes/`. Chaque critère doit
> afficher `OK` pour que la mission soit validée.

------

## Checklist

**1. Le script existe**

```bash
test -f scripts/water_report.py && echo OK
```

*Vérifie que le fichier script a bien été créé dans `scripts/`.*

---

**2. Le fichier de données est en place**

```bash
test -f data/coupures.csv && echo OK
```

*Vérifie que le fichier CSV SMGEAG a bien été copié dans `data/`.*

---

**3. Le script produit un rapport pour l'export courant**

```bash
uv run python scripts/water_report.py data/coupures.csv && ls reports/water-*.txt >/dev/null && echo OK
```

*Vérifie que le script s'exécute sans erreur et crée le fichier de rapport dans `reports/`.*

---

**4. Le rapport mentionne Sainte-Anne**

```bash
grep -qi "sainte-anne" reports/water-*.txt && echo OK
```

*Vérifie que la commune de Sainte-Anne apparaît bien dans le rapport (elle a des coupures
actives et planifiées).*

---

**5. Le rapport ne contient pas les coupures terminées — test Dubedou**

```bash
! grep -qi "Dubedou" reports/water-*.txt && echo OK
```

*Dubedou (Sainte-Anne) n'a que des coupures `done` dans l'export — il ne doit pas
apparaître dans le rapport. Ce critère vérifie robustement l'exclusion des coupures
terminées.*

---

**6. Le rapport ne contient pas les coupures terminées — test Douville**

```bash
! grep -qi "Douville" reports/water-*.txt && echo OK
```

*Douville (Petit-Bourg) n'a que des coupures `done` dans l'export — même vérification
sur un second quartier.*

---

**7. Le script affiche un message d'usage si aucun argument n'est fourni**

```bash
uv run python scripts/water_report.py 2>&1 | grep -qi "usage" && echo OK
```

*Vérifie que le script produit un message contenant le mot « usage » quand lancé sans
argument — et ne plante pas.*

---

**8. Le commit contenant le script est présent dans l'historique**

```bash
git log --oneline | grep -qi "water" && echo OK
```

*Vérifie qu'un commit mentionnant « water » existe dans l'historique Git.*

------

## Résultat

Si toutes les commandes affichent `OK` :

```
Mission 03 validée. Tu peux passer à la mission 04.
```

Pose le tag de fin de mission :

```bash
git tag mission-03-done
```

Mission suivante : [`../04-script-sans-peur/`](../04-script-sans-peur/)

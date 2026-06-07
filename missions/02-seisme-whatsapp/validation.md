# Mission 02 — Validation

> **Arc 1 — Bienvenue à bord** · Mission 02/24 · précédent : `01-contacts-urgence` · suivant : `03-coupures-eau`

------

> Exécute chaque commande depuis le dossier `karukera-alertes/`. Chaque critère doit
> afficher `OK` pour que la mission soit validée.

------

## Checklist

**1. Le script existe**

```bash
test -f scripts/quake_report.py && echo OK
```

*Vérifie que le fichier script a bien été créé dans `scripts/`.*

---

**2. Le fichier de données est en place**

```bash
test -f data/usgs-week.json && echo OK
```

*Vérifie que le fichier GeoJSON a bien été copié dans `data/`.*

---

**3. Le script affiche des séismes significatifs au seuil 4.0**

```bash
uv run python scripts/quake_report.py data/usgs-week.json 4.0 | grep -qE 'M[45]\.[0-9]' && echo OK
```

*Vérifie que le script retourne des séismes de magnitude 4 ou 5 pour le seuil 4.0.*

---

**4. Le script se termine proprement quand aucun séisme ne correspond**

```bash
uv run python scripts/quake_report.py data/usgs-week.json 9.9 >/dev/null 2>&1 && echo OK
```

*Vérifie que le script se termine avec un code de retour 0 (pas d'exception non gérée)
même quand aucun séisme ne passe le filtre.*

---

**5. Le script affiche un message d'usage si aucun argument n'est fourni**

```bash
uv run python scripts/quake_report.py 2>&1 | grep -qi "usage" && echo OK
```

*Vérifie que le script produit un message contenant le mot « usage » quand il est lancé
sans argument — et ne plante pas.*

---

**6. Le filtre géographique exclut Puerto Rico**

```bash
! uv run python scripts/quake_report.py data/usgs-week.json 2.0 | grep -qi "puerto rico" && echo OK
```

*Vérifie qu'avec un seuil bas (2.0), le séisme de Puerto Rico (M5.8, lon -67.22)
n'apparaît pas dans la sortie — il est hors de la zone Guadeloupe.*

---

**7. Le filtre géographique exclut Trinidad**

```bash
! uv run python scripts/quake_report.py data/usgs-week.json 2.0 | grep -qi "trinidad" && echo OK
```

*Vérifie que le séisme de la région de Trinidad (lat 10.42) est bien filtré par zone.*

---

**8. Le commit contenant le script est présent dans l'historique**

```bash
git log --oneline | grep -qi "earthquake" && echo OK
```

*Vérifie qu'un commit mentionnant « earthquake » existe dans l'historique Git.*

------

## Résultat

Si toutes les commandes affichent `OK` :

```
Mission 02 validée. Tu peux passer à la mission 03.
```

Pose le tag de fin de mission :

```bash
git tag mission-02-done
```

Mission suivante : [`../03-coupures-eau/`](../03-coupures-eau/)

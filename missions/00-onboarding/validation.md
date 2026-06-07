# Mission 00 — Validation

> **Arc 1 — Bienvenue à bord** · Mission 00/24 · précédent : — · suivant : `01-contacts-urgence`

------

> Exécute chaque commande depuis le dossier `karukera-alertes/`. Chaque critère doit
> afficher `OK` pour que la mission soit validée.

------

## Checklist

**1. uv est installé et fonctionnel**

```bash
uv --version && echo OK
```

*Vérifie que `uv` est accessible dans le PATH et retourne un numéro de version.*

---

**2. Python ≥ 3.12 est disponible dans le projet**

```bash
uv run python -c 'import sys; assert sys.version_info >= (3, 12), f"Python {sys.version_info} < 3.12"; print("OK")'
```

*Vérifie que l'environnement Python du projet est bien en version 3.12 ou supérieure.*

---

**3. Le dépôt Git existe et contient au moins un commit**

```bash
test -d .git && git log --oneline | grep -q . && echo OK
```

*Vérifie que `.git/` est présent et que l'historique n'est pas vide.*

---

**4. Le fichier de configuration du projet existe**

```bash
test -f pyproject.toml && echo OK
```

*Vérifie que `pyproject.toml` est présent à la racine du dépôt.*

---

**5. Le package Python est initialisé**

```bash
test -f src/karukera_alertes/__init__.py && echo OK
```

*Vérifie que la structure src layout est en place avec le fichier d'entrée du package.*

---

**6. Le fichier `.env` est déclaré dans `.gitignore`**

```bash
grep -qE '^\.env$' .gitignore && echo OK
```

*Vérifie que la ligne exacte `.env` est présente dans `.gitignore` pour protéger les secrets.*

---

**7. Le dossier `.venv/` est ignoré par Git**

```bash
git check-ignore -q .venv && echo OK
```

*Vérifie que l'environnement virtuel ne peut pas être commité accidentellement.*

---

**8. Les assets Claude du parcours sont en place**

```bash
test -f CLAUDE.md && test -d .claude/commands && echo OK
```

*Vérifie que `CLAUDE.md` et les commandes IA (`/brief`, `/revue`, etc.) sont disponibles.*

---

**9. Le tag de fin de mission est posé**

```bash
git tag | grep -q mission-00-done && echo OK
```

*Vérifie que le snapshot de fin de mission est enregistré dans l'historique Git.*

------

## Résultat

Si toutes les commandes affichent `OK` :

```
Mission 00 validée. Tu peux passer à la mission 01.
```

Pose le tag si ce n'est pas encore fait :

```bash
git tag mission-00-done
```

Mission suivante : [`../01-contacts-urgence/`](../01-contacts-urgence/)

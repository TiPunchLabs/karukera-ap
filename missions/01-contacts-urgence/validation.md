# Mission 01 — Validation

> **Arc 1 — Bienvenue à bord** · Mission 01/24 · précédent : `00-onboarding` · suivant : `02-seisme-whatsapp`

------

> Exécute chaque commande depuis le dossier `karukera-alertes/`. Chaque critère doit
> afficher `OK` pour que la mission soit validée.

------

## Checklist

**1. Le script existe**

```bash
test -f scripts/show_contacts.py && echo OK
```

*Vérifie que le fichier script a bien été créé dans `scripts/`.*

---

**2. Le fichier de données est en place**

```bash
test -f data/contacts.csv && echo OK
```

*Vérifie que le fichier CSV a bien été copié dans `data/`.*

---

**3. Le script affiche les contacts d'une commune existante**

```bash
uv run python scripts/show_contacts.py Sainte-Anne | grep -qi "sainte-anne" && echo OK
```

*Vérifie que le script retourne des résultats pour une commune présente dans le fichier.*

---

**4. Le script ne plante pas si la commune est inconnue**

```bash
uv run python scripts/show_contacts.py CommuneInconnue >/dev/null 2>&1 && echo OK
```

*Vérifie que le script se termine avec un code de retour 0 (pas d'exception non gérée)
même quand la commune demandée n'existe pas dans le fichier.*

---

**5. Le script affiche un message d'usage si aucun argument n'est fourni**

```bash
uv run python scripts/show_contacts.py 2>&1 | grep -qi "usage" && echo OK
```

*Vérifie que le script produit un message contenant le mot « usage » quand il est lancé
sans argument — et ne plante pas.*

---

**6. Le commit contenant le script est présent dans l'historique**

```bash
git log --oneline | grep -qi "contacts" && echo OK
```

*Vérifie qu'un commit mentionnant « contacts » existe dans l'historique Git.*

------

## Résultat

Si toutes les commandes affichent `OK` :

```
Mission 01 validée. Tu peux passer à la mission 02.
```

Pose le tag de fin de mission :

```bash
git tag mission-01-done
```

Mission suivante : [`../02-seisme-whatsapp/`](../02-seisme-whatsapp/)

# Mission 01 — Défis

> **Arc 1 — Bienvenue à bord** · Mission 01/24 · précédent : `00-onboarding` · suivant : `02-seisme-whatsapp`

------

> ⚠️ **Règle livre fermé.** Ces défis se font sans ouvrir l'atelier ni les fichiers de
> la mission. Les **docs officielles Python** sont autorisées
> ([docs.python.org/fr](https://docs.python.org/fr/3/)). L'atelier est interdit.
> L'IA refuse tout indice : si tu lui demandes de l'aide pendant un défi, elle répondra
> « livre fermé — tu connais la règle. »
>
> Chaque défi est **chronométré**. Lance le chrono avant de commencer, note l'heure de fin.
> Le temps dépensé est une information pour toi, pas une sanction.

------

## Défi 1 — Refaire de zéro (20 min)

**Situation :** Rudy transmet une demande urgente : Marco a besoin du même outil
sur une nouvelle machine. Pas d'accès au code existant — seulement le fichier de données
et le ticket métier. Tu reproduis le script de mémoire.

**Point de départ :**

```bash
mkdir -p /tmp/m01-defi1/data /tmp/m01-defi1/scripts
cp karukera-alertes/data/contacts.csv /tmp/m01-defi1/data/
```

**Travail à faire :**

Depuis `/tmp/m01-defi1/`, écris un script `scripts/show_contacts_v2.py` qui :

1. Lit le fichier `data/contacts.csv`.
2. Prend le nom d'une commune comme premier argument (`sys.argv[1]`).
3. Affiche un message d'usage si aucun argument n'est fourni (le script se termine sans
   planter).
4. Affiche les contacts de la commune demandée sous forme tabulaire (au moins : nom,
   organisation, téléphone).
5. Affiche un message clair si la commune est inconnue (le script se termine sans planter).

**Critère de réussite :** Les critères de `validation.md` (critères 1 à 6) passent au vert
quand les commandes sont adaptées pour pointer vers `/tmp/m01-defi1/`.

**Preuve exigée :** Montre la sortie des deux commandes suivantes avant de déclarer le
défi réussi :

```bash
python /tmp/m01-defi1/scripts/show_contacts_v2.py Basse-Terre
python /tmp/m01-defi1/scripts/show_contacts_v2.py CommuneInexistante
```

La sortie pour `Basse-Terre` doit afficher au moins 4 contacts.
La sortie pour `CommuneInexistante` doit être un message lisible, sans traceback Python.

------

## Défi 2 — « Le script ment » (20 min)

**Situation :** Élodie revient vers Rudy avec un retour terrain :

> « J'ai regardé la sortie pour Pointe-à-Pitre. Quelque chose cloche — il y a des
> doublons, et les numéros de téléphone sont dans tous les sens. On ne peut pas envoyer
> ça à la mairie comme ça. »

Rudy te transmet le constat : le fichier CSV d'Élodie contient des lignes en double et
les numéros de téléphone ne sont pas dans un format cohérent. **Le rapport de bug, c'est
ça — diagnostiquer le reste, c'est ton travail.**

**Travail à faire :**

Dans `karukera-alertes/scripts/`, crée un nouveau script `scripts/show_contacts_v2.py`
qui corrige les deux problèmes :

**1. Dédupliquer les lignes identiques**

Certaines lignes du CSV sont des doublons exacts (toutes les colonnes identiques).
Elles ne doivent apparaître qu'une seule fois dans l'affichage.

**2. Normaliser les numéros de téléphone au format `+590XXXXXXXXX`**

Le CSV contient trois formats différents :
- `0590 XX XX XX` (espaces, indicatif local)
- `+590 590 XX XX XX` (indicatif international, espaces)
- `0590XXXXXX` (compact, sans espaces)

Tous les numéros doivent être affichés au format `+590XXXXXXXXX` (sans espaces,
indicatif international `+590`, suivi des 9 chiffres locaux sans le `0` initial).

Format cible : `+590` (indicatif pays) suivi des 9 chiffres locaux — attention, les
numéros fixes de Guadeloupe commencent eux-mêmes par 590 : `0590 38 41 20` devient
`+590590384120` (indicatif pays +590, puis le numéro local `590384120` sans son 0
initial). Le `590` apparaît donc deux fois : c'est normal.

Tableau des formats rencontrés dans le CSV :

| Format CSV | Signification | Résultat attendu |
|---|---|---|
| `0590 38 41 20` | 0 initial à supprimer, espaces à retirer | `+590590384120` |
| `+590 590 XX XX XX` | indicatif pays déjà présent ; le `590` suivant est le préfixe local à **garder** | `+590590XXXXXX` |
| `0590XXXXXX` | compact, même règle : supprimer le 0 initial | `+590590XXXXXX` |

**3. Gérer proprement les champs vides**

Les lignes avec un champ `role` ou `phone` vide doivent s'afficher normalement
avec `—` pour les champs manquants.

**Preuve exigée :**

Montre la sortie **avant** et **après** tes corrections pour la commune `Pointe-à-Pitre` :

```bash
# Avant (script original)
uv run python scripts/show_contacts.py Pointe-à-Pitre
```

```bash
# Après (nouveau script)
uv run python scripts/show_contacts_v2.py Pointe-à-Pitre
```

**La sortie du script corrigé doit satisfaire ces trois conditions :**

- Les deux lignes identiques de Sylvie Larose et Jean-Claude Montout n'apparaissent
  qu'**une seule fois** chacune.
- Tous les numéros de téléphone commencent par `+590`.
- Les champs vides affichent `—`.

> 💡 **Indice de départ (il est dans le ticket, pas dans l'atelier) :** Le fichier CSV
> fourni par Élodie contient des doublons exacts et trois formats de numéros de téléphone
> différents. C'est le constat — la solution, c'est toi qui la trouves.

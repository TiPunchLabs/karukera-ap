# Mission 05 — Briefing

> **Arc 1 — Bienvenue à bord** · Mission 05/24 · précédent : `04-script-sans-peur` · suivant : `06-une-alerte-cest-quoi`

------

## Contexte

Ce matin, Élodie a reçu une confirmation : le rendez-vous investisseurs est calé dans
trois semaines. Le prototype doit être solide — pas seulement fonctionnel, mais lisible
et maintenable par n'importe qui dans l'équipe. Elle a demandé à Marco de faire un
point rapide sur l'état du code.

La réunion a duré dix minutes. Conclusion de Marco : « Les scripts marchent. Le problème,
c'est que chacun a résolu ses problèmes d'infrastructure dans son coin. Le rapport eau
a un parseur de dates robuste et une écriture atomique — que les deux autres scripts
n'ont pas. Le rapport séismes a la boîte géographique de la Guadeloupe codée en dur dans
le fichier, alors que tout le produit va en avoir besoin. Et les chemins `data/`,
`reports/` sont écrits en dur partout. »

Il a ajouté, en désignant le tableau : « Regarde la mission 04 : on a durci `water_report`,
écriture atomique comprise. `quake_report`, lui, a toujours l'écriture non sécurisée
qu'on avait avant. Le même bug attend juste son tour. La duplication, ça ne s'attend
pas — ça se prévient. Si ces fondations restent éparpillées dans des scripts, chaque
nouveau module de l'Arc 2 va les recopier. *Ça*, c'est la duplication qu'on est en
train de fabriquer. Le moment de ranger, c'est maintenant — avant les investisseurs,
avant que le vrai produit se construise par-dessus. »

Rudy a ouvert un ticket dans la foulée.

------

## Ticket Rudy

**Contexte :**
L'équipe a trois scripts qui lisent des données et produisent des rapports. Chacun a été
écrit lors d'une mission différente, et chacun a résolu ses besoins d'infrastructure
localement : `water_report` a un parseur de dates et une écriture atomique, `quake_report`
a les seuils géographiques de la Guadeloupe, et les chemins de dossiers sont codés en dur
dans chaque fichier. Ces briques ne sont pour l'instant partagées nulle part.

**Problème :**
Le produit va grandir. Tant que ces briques communes (lecture de dates, écriture sûre,
constantes géographiques, chemins) vivent à l'intérieur d'un script, le prochain module
qui en a besoin n'a qu'une option : les recopier. C'est ainsi que la duplication apparaît —
non pas parce qu'on l'a voulue, mais parce qu'on n'a pas rangé à temps. On le voit déjà :
`water_report` a gagné une écriture atomique en mission 04, `quake_report` ne l'a jamais
reçue.

**Livrable attendu :**
Un seul endroit dans le code où chaque règle commune est définie — lecture de dates,
écriture atomique, constantes (chemins et boîte géographique). Quand on corrige ou
améliore une de ces règles, tous les scripts qui l'importent en bénéficient en même temps.

**Critères d'acceptation :**

1. Corriger un bug de lecture des dates (ou de l'écriture, ou un seuil géographique) =
   corriger **un seul endroit** dans le code.
2. Un nouveau membre de l'équipe peut trouver le code partagé **en moins de 30 secondes**
   en regardant la structure du projet.
3. L'historique des modifications **raconte clairement qui a fait quoi** — lire la liste
   des changements suffit à comprendre l'intention sans ouvrir le code.
4. Les scripts continuent de produire les mêmes résultats qu'avant.

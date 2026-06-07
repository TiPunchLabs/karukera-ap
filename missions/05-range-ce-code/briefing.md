# Mission 05 — Briefing

> **Arc 1 — Bienvenue à bord** · Mission 05/24 · précédent : `04-script-sans-peur` · suivant : `06-une-alerte-cest-quoi`

------

## Contexte

La semaine dernière, Marco a remarqué que la liste des communes de Guadeloupe était
dupliquée à trois endroits différents dans le code. Il l'a signalé dans le canal Slack
de l'équipe en ajoutant juste : *« à corriger avant qu'on parte en sprint investisseurs »*.

Ce matin, Élodie a reçu une confirmation : le rendez-vous investisseurs est calé dans
trois semaines. Le prototype doit être solide — pas seulement fonctionnel, mais lisible
et maintenable par n'importe qui dans l'équipe. Elle a demandé à Marco de faire un
point rapide sur l'état du code.

La réunion a duré dix minutes. Conclusion de Marco : « Les scripts marchent. Le problème,
c'est que si on trouve un bug dans la façon dont on lit les dates, on doit le corriger
à trois endroits différents. La semaine dernière, Rudy a corrigé un bug de date dans
le rapport eau — personne n'a pensé à vérifier le rapport séismes. On a distribué
un rapport avec des heures décalées pendant deux jours. »

Rudy a ouvert un ticket dans la foulée.

------

## Ticket Rudy

**Contexte :**
L'équipe a trois scripts qui lisent des données et produisent des rapports.
Ces scripts partagent des règles communes — notamment la façon d'interpréter les dates
et les seuils géographiques. Ces règles sont répétées séparément dans chaque script.
Quand on corrige une règle dans l'un, les autres ne sont pas mis à jour automatiquement.

**Problème :**
La semaine dernière, une correction sur le rapport eau n'a pas été répercutée sur le
rapport séismes. Résultat : deux rapports ont circulé avec des informations différentes
sur les mêmes événements. Le bug a été découvert deux jours après par hasard.

**Livrable attendu :**
Un seul endroit dans le code où la règle de lecture des dates est définie. Si on corrige
cette règle, tous les scripts bénéficient de la correction en même temps.

**Critères d'acceptation :**

1. Corriger un bug de lecture des dates = corriger **un seul endroit** dans le code.
2. Un nouveau membre de l'équipe peut trouver le code partagé **en moins de 30 secondes**
   en regardant la structure du projet.
3. L'historique des modifications **raconte clairement qui a fait quoi** — lire la liste
   des changements suffit à comprendre l'intention sans ouvrir le code.
4. Les scripts continuent de produire les mêmes résultats qu'avant.

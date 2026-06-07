# Mission 03 — « Trie-moi ces coupures d'eau »

> **Arc 1 — Bienvenue à bord** · Mission 03/24 · précédent : `02-seisme-whatsapp` · suivant : `04-script-sans-peur`

------

## 🎫 Ticket — Rudy Maximin

**Contexte :** Ce matin, la mairie de Sainte-Anne a rappelé. Nadège Cornély, la secrétaire
générale, voulait savoir quels quartiers sont privés d'eau en ce moment — et jusqu'à quand.
Elle avait appelé le SMGEAG directement, n'avait eu personne, et cherchait une autre source.

Ce n'est pas un cas isolé. Le SMGEAG envoie chaque semaine un export de leurs coupures
programmées — un fichier brouillon plat qui mélange les coupures passées, les coupures
en cours et celles à venir, sans ordre particulier, avec des formats de date qui varient
selon l'agent qui a saisi. C'est inutilisable tel quel pour répondre à une mairie.

Élodie a transféré le fichier de la semaine dans le dossier partagé.

**Problème :** La mairie a besoin de savoir ce qui se passe maintenant et ce qui est prévu.
Les coupures terminées ne l'intéressent pas — elles encombrent la lecture. L'ordre dans le
fichier brut ne correspond à rien d'utile : les coupures d'une même commune sont éparpillées,
les horaires ne se suivent pas.

**Livrable :** Un outil en ligne de commande qui prend l'export du SMGEAG et produit un
rapport texte propre — lisible, structuré, qu'on peut transférer tel quel à une mairie sans
explication supplémentaire.

**Critères d'acceptation :**

- Les coupures terminées n'apparaissent pas dans le rapport.
- Le rapport est groupé par commune et trié par heure de début à l'intérieur de chaque
  commune — les coupures les plus proches d'abord.
- Pour chaque coupure, le rapport indique : le quartier, les heures de début et de fin,
  la durée, et le motif.
- Le rapport est écrit dans un fichier récupérable — pas seulement affiché dans le terminal.
- Le fichier à traiter est passé en paramètre : on ne veut pas recoder l'outil à chaque
  nouvel export.
- Si l'export ne contient aucune coupure en cours ou à venir, le rapport le mentionne
  clairement.

---
*Rudy Maximin · PM · Karukera AP*

------

## 🗓️ Contexte — l'appel de Sainte-Anne

Il est 9h45. Rudy pose son téléphone et tape un message dans le canal Slack de l'équipe.

Élodie vient de lui faire un résumé de l'appel : Nadège Cornély, la secrétaire générale de
la mairie de Sainte-Anne, avait besoin de savoir si des quartiers de sa commune étaient en ce
moment sans eau, et si d'autres allaient l'être dans la journée. Elle coordonne les équipes
terrain et elle ne peut pas appeler le SMGEAG à chaque fois — les lignes sont saturées les
jours de maintenance.

— Le SMGEAG nous envoie leur export toutes les semaines, dit Marco, qui a rejoint la
conversation. Le problème c'est que personne ne peut lire ce fichier en cinq secondes.
Il y a des coupures de la semaine dernière dedans, des coupures pour la semaine prochaine,
deux formats de date différents selon l'agent qui a saisi… C'est un vrai chantier.

— Et la mairie a besoin de ça aujourd'hui, dit Rudy. Pas dans trois semaines.

Marco se tourne vers toi.

— T'as vu le ticket ?

— Je lui mets le fichier en pièce jointe dans le canal, ajoute Rudy. Commence par
l'ouvrir et regarde ce que tu as avant d'écrire quoi que ce soit.

*Pour en savoir plus sur l'équipe : [`../../univers/personnages.md`](../../univers/personnages.md)*

# Mission 02 — « Le séisme de mardi, on l'a appris par WhatsApp »

> **Arc 1 — Bienvenue à bord** · Mission 02/24 · précédent : `01-contacts-urgence` · suivant : `03-coupures-eau`

------

## 🎫 Ticket — Rudy Maximin

**Contexte :** Mardi matin, 7h14. Un séisme s'est produit à huit kilomètres au sud-est
de Capesterre-Belle-Eau. Magnitude 4.9 — ressenti dans toute la Basse-Terre. On l'a
appris par le groupe WhatsApp familial de Rudy, avant tout canal officiel.

Élodie était furieuse — à raison. On est une startup d'alertes civiques. On n'aurait pas
dû apprendre ça par une tante de Capesterre.

Marco a expliqué la situation : l'USGS publie un export hebdomadaire de tous les séismes
de la zone. Il a téléchargé le fichier. Mais le fichier brut, c'est illisible pour un
humain. Dedans il y a tout — les microséismes à Puerto Rico, les petites secousses au
large de Trinidad, et aussi les séismes qui nous concernent vraiment.

**Problème :** L'équipe a accès aux données — elles existent, elles sont téléchargées.
Mais personne ne peut les lire d'un coup d'œil. Il faudrait pouvoir lancer une commande
et voir en trente secondes : est-ce qu'il s'est passé quelque chose de significatif
près de chez nous cette semaine, et si oui, quand et où ?

**Livrable :** Un outil en ligne de commande qui lit l'export de la semaine et affiche
les événements importants proches de la Guadeloupe, du plus récent au plus ancien,
de façon lisible sans formation technique.

**Critères d'acceptation :**

- L'outil n'affiche que les séismes qui nous concernent — pas ceux à l'autre bout
  de l'arc antillais ou hors zone.
- On peut régler le seuil de magnitude sans modifier le code — c'est un paramètre
  qu'on passe au lancement.
- L'affichage est lisible directement dans le terminal : magnitude, date, lieu, profondeur.
- Les séismes les plus récents apparaissent en premier.
- Si aucun séisme ne correspond aux critères, l'outil l'indique clairement et se termine
  sans erreur.
- Le fichier à lire est passé en paramètre — on ne veut pas recoder l'outil pour changer
  de fichier.

---
*Rudy Maximin · PM · Karukera AP*

------

## 🗓️ Contexte — la scène du WhatsApp

Il est 9h30. Élodie a convoqué une réunion courte dans la grande pièce. Pas une réunion
avec un ordre du jour — une de celles qui commence par « j'ai besoin qu'on règle quelque
chose ».

— Mardi matin, dit-elle, j'ai appris le séisme par le groupe WhatsApp de Rudy. Sa tante
à Capesterre avait posté une vidéo du plafonnier qui oscillait. Vingt-sept likes. Le
canal officiel de l'USGS, lui, n'avait rien transmis chez nous.

Marco hoche la tête.

— On a les données. L'USGS sort un export toutes les semaines, en accès libre. J'en ai
téléchargé un ce matin. Le problème c'est que personne dans l'équipe ne peut ouvrir ce
fichier et dire en trente secondes « voilà ce qui s'est passé près de nous cette semaine ».

— Donc on est dans la même situation que tout le monde, dit Élodie. On a la donnée, mais
on ne peut pas s'en servir.

— Pour l'instant, oui.

Elle regarde dans ta direction.

— C'est le ticket de la semaine. Marco t'a mis le fichier de la mission.

Rudy note quelque chose sur son téléphone.

— Je vous mets le ticket dans le canal. Les critères d'acceptation, c'est ce qu'Élodie
vient de dire : lisible en un coup d'œil, filtré sur notre zone, trié par date.

La réunion est terminée. Marco reste un instant.

— T'as regardé le format du fichier ? Non ? Commence par là. Ouvre-le et lis-le avant
d'écrire une ligne.

*Pour en savoir plus sur l'équipe : [`../../univers/personnages.md`](../../univers/personnages.md)*

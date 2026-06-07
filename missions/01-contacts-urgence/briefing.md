# Mission 01 — La liste des contacts d'urgence est un fichier Excel

> **Arc 1 — Bienvenue à bord** · Mission 01/24 · précédent : `00-onboarding` · suivant : `02-seisme-whatsapp`

------

## 🎫 Ticket — Rudy Maximin

**Contexte :** Élodie gère la liste des contacts d'urgence institutionnels depuis le
début de la startup — mairies, SMGEAG, EDF Guadeloupe, préfecture, Croix-Rouge. La liste
vit dans un tableur Excel sur son poste. Quand elle doit en partager une version, elle
l'exporte et envoie le fichier par mail ou WhatsApp.

Le problème, c'est que maintenant on est quatre. Marco m'a partagé sa version à lui ce
matin. Élodie m'en a envoyé une autre hier. Les deux ne correspondent pas exactement —
je ne sais pas laquelle est à jour. Et pendant une alerte, quand quelqu'un cherche le
contact de la cellule de crise de Sainte-Anne, il ne devrait pas avoir à fouiller dans
sa messagerie.

**Problème :** La liste existe, mais on ne sait pas quelle version est la bonne, personne
ne sait où la chercher, et rien ne permet d'interroger rapidement « qui appeler à
Sainte-Anne ce soir à 22h ». Pendant une montée en vigilance cyclonique, perdre deux
minutes à chercher un numéro de téléphone, c'est deux minutes de trop.

**Livrable :** Un outil en ligne de commande qui prend le nom d'une commune en entrée et
affiche proprement la liste des contacts disponibles pour cette commune.

**Critères d'acceptation :**

- L'outil affiche les contacts d'une commune demandée de façon lisible, sans qu'un
  non-technicien ait besoin d'explications.
- Si la commune demandée n'existe pas dans la liste, l'outil le dit clairement — il ne
  plante pas et n'affiche pas de message d'erreur incompréhensible.
- Si on lance l'outil sans préciser de commune, il explique comment l'utiliser.
- La liste de référence est le fichier fourni par Élodie ce matin — c'est lui qu'on lit,
  pas une autre source.

---
*Rudy Maximin · PM · Karukera AP*

------

## 🗓️ Contexte — le chaos du tableur

Il est 14h. Marco est en appel avec un fournisseur d'accès. Rudy s'arrête devant ton bureau.

— Élodie m'a demandé de te passer ce ticket. C'est pas urgent-urgent, mais ça fait
plusieurs semaines qu'on se dit qu'on va régler ça.

Il pose son téléphone sur le bureau, ouvert sur une conversation WhatsApp.

— Hier soir j'ai dû appeler la mairie de Capesterre. J'avais trois versions du fichier
Excel. J'ai mis cinq minutes à trouver le bon numéro. Le pire, c'est que j'étais même pas
sûr que c'était le bon.

Il reprend son téléphone.

— Élodie a exporté la dernière version ce matin. C'est dans le dossier de la mission.
Le fichier, c'est son export — il est « en l'état », comme elle dit. C'est ce qu'elle
nous a donné. À toi de voir ce qu'on en fait.

Il repart vers la pièce d'à côté.

— Marco sera là pour t'aider si tu bloques. Mais essaie d'abord.

*Pour en savoir plus sur l'équipe : [`../../univers/personnages.md`](../../univers/personnages.md)*

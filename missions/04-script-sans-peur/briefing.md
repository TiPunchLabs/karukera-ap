# Mission 04 — « Un script qu'on peut relancer sans peur »

> **Arc 1 — Bienvenue à bord** · Mission 04/24 · précédent : `03-coupures-eau` · suivant : `05-range-ce-code`

------

## 🎫 Ticket — Rudy Maximin

**Contexte :** Ce matin, Marco a lancé le script de rapport sur un mauvais fichier. Le
script a planté à mi-chemin : le rapport a été partiellement écrit dans le dossier
`reports/` — un fichier tronqué en plein milieu, la fin manquait, Basse-Terre n'y figurait pas. Personne
n'a osé le relancer de peur d'écraser des données ou de produire un résultat encore plus
corrompu. Résultat : la mairie de Sainte-Anne a attendu.

Ce n'est pas acceptable. Les scripts de l'équipe doivent pouvoir être relancés sans
réfléchir. Si quelque chose se passe mal, on doit savoir quoi, pourquoi, et comment
corriger — pas rester bloqué devant un mur de texte technique incompréhensible.

**Problème :** Les scripts produisent parfois des résultats à moitié écrits quand une
erreur survient. Quand ils échouent, le message d'erreur ne dit pas à l'utilisateur ce
qu'il a fait de travers ni comment corriger. On ne peut pas les relancer sans vérifier
manuellement l'état des fichiers.

**Livrable :** Les scripts doivent être fiables à relancer : quand quelque chose va mal,
l'erreur est claire et l'utilisateur sait quoi corriger ; les fichiers produits sont soit
complets, soit absents — jamais à moitié écrits.

**Critères d'acceptation :**

- On peut relancer le script sans réfléchir : le résultat est identique à la première
  exécution, quel que soit le nombre de fois qu'on le lance.
- Si le fichier d'entrée est absent ou illisible, le script le dit clairement — sans
  mur de texte technique — et s'arrête immédiatement.
- Si les données d'entrée sont malformées, le script indique précisément quelle valeur
  pose problème.
- Le script produit un message d'aide compréhensible quand on l'appelle sans argument.
- On a une preuve automatique que le script fait ce qu'il doit faire — pas une déclaration.

---
*Rudy Maximin · PM · Karukera AP*

------

## 🗓️ Contexte — le rapport corrompu

Il est 8h30. Marco est debout devant l'écran, bras croisés.

— J'ai voulu tester le script sur une copie de sauvegarde. Mauvais chemin. Le script a
planté en plein milieu. Et là j'ai un fichier `water-2026-06-05.txt` dans `reports/` qui
fait 12 lignes — tronqué net, la fin manquait, Basse-Terre n'y figurait pas. Et personne n'ose le relancer
parce qu'on ne sait pas ce que ça va faire.

Il se tourne vers toi.

— Un script d'équipe, tu dois pouvoir le relancer les yeux fermés. S'il échoue, il échoue
PROPREMENT. L'erreur dit quoi corriger, et quand tu as corrigé, tu relances — tu ne vérifies
pas à la main si les fichiers sont dans le bon état.

Rudy acquiesce depuis l'autre bureau.

— J'ai mis le ticket. Les critères sont là. Et j'ai besoin que ce soit fait avant que la
mairie rappelle.

Marco ajoute, en retournant à son écran :

— Et une fois que c'est fait, on a une preuve que ça marche. Pas une déclaration — une
preuve.

*Pour en savoir plus sur l'équipe : [`../../univers/personnages.md`](../../univers/personnages.md)*

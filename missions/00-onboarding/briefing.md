# Mission 00 — Onboarding

> **Arc 1 — Bienvenue à bord** · Mission 00/24 · précédent : — · suivant : `01-contacts-urgence`

------

## 🎫 Ticket — Rudy Maximin

**Contexte :** Tu rejoins Karukera AP aujourd'hui. L'équipe est petite — quatre personnes
en tout — et tout le monde code ou contribue directement au produit. On n'a pas de
département IT qui prépare les postes : chacun installe et configure son environnement
lui-même, selon nos standards internes.

**Problème :** Il n'existe pas encore de dépôt pour le produit qu'on va construire ensemble.
Avant d'écrire la première ligne de code métier, il faut que ce dépôt existe, qu'il soit
configuré correctement et que n'importe qui dans l'équipe puisse le reprendre sans
te demander comment ça marche.

**Livrable :** Un dépôt `karukera-alertes` prêt à accueillir le code, sur lequel n'importe
quel membre de l'équipe pourrait travailler demain.

**Critères d'acceptation :**

- N'importe qui dans l'équipe peut cloner le dépôt et comprendre immédiatement
  à quoi il sert et comment démarrer.
- La structure du dépôt est celle qu'on utilise pour tous nos projets — pas quelque
  chose qu'il faudra réorganiser dans trois semaines.
- Aucun secret, aucune donnée sensible, aucun artefact de machine locale ne peut
  finir dans l'historique du dépôt — ni maintenant, ni par inadvertance plus tard.
- L'historique du dépôt commence par une entrée propre et explicite qui indique
  à quoi correspond l'état initial du projet.

---
*Rudy Maximin · PM · Karukera AP*

------

## 🗓️ Premier jour — narration

Il est 9h du matin. Marco t'a envoyé un message hier soir : *« Demain 9h, bureau de
Pointe-à-Pitre. Prends ton laptop. »*

Le bureau de Karukera AP occupe deux pièces dans un immeuble du centre-ville, à cinq
minutes à pied de la préfecture. Quand tu arrives, Marco est déjà là, un café à la main
et un terminal ouvert sur son écran.

— Bienvenue. Je te laisse dix minutes pour poser tes affaires, et on commence.

Il te désigne le bureau d'en face. Rudy est dans la pièce d'à côté, tu l'entendras surtout
par tickets interposés. Élodie n'est pas là ce matin — réunion à la préfecture, une de plus.

Marco revient avec un second café.

— Rudy t'a posé le ticket de la journée. Avant de l'ouvrir, je vais t'expliquer ce qu'on
fait ici et pourquoi c'est important de le faire bien dès le départ.

Il s'assoit en face de toi.

— Karukera AP va grossir. Pas tout de suite, mais ça va arriver. Les outils qu'on installe
aujourd'hui, la façon dont on structure le code, les habitudes qu'on prend — tout ça va
survivre bien au-delà du prototype. C'est pour ça qu'on n'improvise pas le setup. On fait
les choses correctement, une fois, et on n'y revient plus.

Il pose son café.

— On a des standards internes pour la gestion de l'environnement Python et pour l'outillage
Git. Je ne t'impose pas des outils au hasard : on les a choisis parce qu'ils résolvent de
vrais problèmes qu'on a rencontrés. Je t'expliquerai lesquels au fur et à mesure.

Il ouvre un nouvel onglet sur son terminal.

— Une chose avant que tu commences : la règle des secrets. Chez nous, les clés d'API, les
mots de passe, les tokens — tout ça ne touche jamais un dépôt Git. Jamais. Pas « en
attendant de faire mieux ». Jamais. On configure ça dès le premier jour parce que c'est
infiniment plus simple d'avoir la bonne habitude d'emblée que de nettoyer un historique
compromis plus tard. Je t'expliquerai comment dans l'atelier.

Il se lève.

— L'atelier est dans le dossier de la mission. Lis-le étape par étape, ne saute pas les
points de vérification. Si tu bloques, tu sais où me trouver.

*Pour en savoir plus sur l'équipe : [`../../univers/personnages.md`](../../univers/personnages.md)*

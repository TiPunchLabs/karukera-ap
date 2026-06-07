# 🏝️ Karukera AP — la startup

> **Ce document est la bible narrative de la startup.** Il sert de référence à toute
> personne qui écrit un briefing de mission, joue un personnage ou crée un contenu
> pédagogique lié à l'univers Karukera AP. Chaque fait ici est canonique.

------

## 1. 📖 Genèse

### 1.1 Le déclencheur

Août 2022. Un ouragan de catégorie 3 traverse l'arc antillais et balaie la Guadeloupe
sur deux jours (événement fictif — ouragan « Maële » ; l'univers est une fiction réaliste). Le bilan humain est limité — les évacuations ont eu lieu. Mais
l'information, elle, a été un désastre.

En quarante-huit heures, les administrés ont reçu :
- des communiqués de la **préfecture** par SMS et par le site officiel (avec un décalage
  de plusieurs heures entre les deux) ;
- des bulletins de **Météo France** sur le portail Outre-mer, mis à jour toutes les trois
  heures mais sans alertes push ;
- des coupures d'électricité annoncées par **EDF en Guadeloupe (EDF SEI — Systèmes Énergétiques Insulaires)** sur leur
  application mobile, indisponible faute de réseau ;
- des fermetures de routes publiées sur le compte Facebook de **Routes de Guadeloupe**,
  noyées sous des questions de particuliers ;
- des coupures d'eau signalées par les mairies et le **SMGEAG** sur des canaux distincts ;
- et, surtout, une avalanche de rumeurs circulant sur **WhatsApp** — les plus rapides,
  les moins fiables.

Élodie Marcelin, alors cadre à la cellule de crise de la sécurité civile en Guadeloupe,
a passé ces quarante-huit heures à trier, vérifier et rediffuser des informations que
chaque source publiait dans son propre coin. À la fin de l'épisode, elle avait une
conviction : le problème n'était pas le manque d'information. C'était l'absence de
lieu unique où la rassembler.

### 1.2 Les fondateurs

**Élodie Marcelin, CEO et cofondatrice.** Quinze ans dans la sécurité civile en
Guadeloupe. Elle connaît les chaînes d'alerte réglementaires par cœur, sait qui signe
quoi à la préfecture, et a des contacts dans chaque collectivité de l'archipel. Elle
n'a pas de formation technique — elle ne prétend pas en avoir. Ce qu'elle apporte, c'est
la vision métier et le réseau institutionnel sans lequel le produit resterait un projet
GitHub.

**Marco Dantin, CTO et cofondateur.** Développeur back-end formé à Bordeaux, rentré en
Guadeloupe en 2020 après dix ans passés entre Paris et Lyon. Il a choisi de revenir —
et il n'en fait pas mystère. Pragmatique, il arbitre vite entre dette technique assumée
et fondations solides. Pédagogue de nature, il encadre les juniors sans paternalisme.

Les deux se sont rencontrés lors d'une réunion de crise post-ouragan organisée par la
préfecture. Élodie cherchait un développeur capable de comprendre les contraintes
institutionnelles ; Marco cherchait un problème qui justifiait qu'il reste au pays.

Karukera AP est créée en janvier 2023 à Pointe-à-Pitre.

------

## 2. 🎯 Mission et ambition

### 2.1 La mission

> **« Une seule source fiable pour toutes les alertes de Guadeloupe. »**

La proposition de valeur tient en une phrase : quand un risque existe — cyclone, séisme,
coupure d'eau, coupure d'électricité, route coupée, alerte préfectorale — les habitants,
les collectivités et les agents de terrain doivent pouvoir trouver l'information en un
seul endroit, à jour, sourcée et vérifiable.

Pas de contenu éditorial. Pas de journalisme. Pas de rumeur. Seulement les sources
officielles, agrégées, normalisées, accessibles.

### 2.2 L'ambition géographique

La Guadeloupe d'abord — c'est le marché de validation, le terrain que l'équipe connaît.
Ensuite l'**arc antillais** : Martinique, Dominique, Sainte-Lucie. Les contraintes
techniques sont similaires (même sismicité, même saison cyclonique, même fragilité des
réseaux électriques) ; les acteurs institutionnels sont différents. Cette extension n'est
pas une option lointaine — c'est ce qui transforme un service local en entreprise viable.

------

## 3. 🏗️ Le produit — Karukera Alerte & Prévention

### 3.1 Principe

**Karukera Alerte & Prévention** est un agrégateur d'alertes. Il ne produit pas
d'information ; il collecte, normalise et redistribue les alertes émises par les sources
officielles existantes. Le produit est une couche de fiabilité posée sur un écosystème
informationnel fragmenté.

### 3.2 Les types d'alertes et leurs sources

| Type d'alerte | Source officielle | Notes techniques |
|---|---|---|
| **Cyclones** | Vigilance Météo France (flux RSS / API) | Hors phénomène suivi : bulletins de veille du CMRS Antilles-Guyane (basé en Martinique) sans cycle fixe ; en phénomène cyclonique suivi : bulletins toutes les 3h |
| **Séismes** | USGS GeoJSON feed + Observatoire Volcanologique et Sismologique de Guadeloupe (OVSG — IPGP) | USGS couvre l'arc antillais ; l'OVSG affine les données locales |
| **Coupures d'eau** | SMGEAG + collectivités territoriales | API et flux variables selon les mairies ; nécessite des adaptateurs par source |
| **Coupures d'électricité** | EDF Guadeloupe (SEI) | Flux propriétaire ; scraping en fallback |
| **Routes fermées et trafic** | Routes de Guadeloupe | Voir note ci-dessous |
| **Alertes préfectorales** | Préfecture de Guadeloupe (flux RSS officiel) | Couvre l'ensemble des alertes réglementaires (préfet, DGS, ORSEC) |

> 💡 **Note — Routes fermées et trafic** : le trafic en temps réel n'est pas traité comme
> un type d'alerte distinct. Il est intégré au type « routes fermées » : seules les
> fermetures réglementaires (arrêtés, coupures post-intempéries) sont collectées. Les
> données de fluidité du trafic courant sont hors périmètre — elles n'ont pas de source
> officielle stable et introduiraient une dépendance à des fournisseurs commerciaux
> (Google Maps, Waze) incompatible avec le positionnement de source fiable de Karukera AP.

> ⚠️ **Note — OVSG** : l'OVSG (IPGP) publie ses bulletins en PDF et via son portail web,
> sans flux structuré public de type GeoJSON. Dans le produit, l'USGS est la source
> structurée primaire pour les séismes ; l'OVSG est une source de contexte et de
> validation humaine, non une source ingérée automatiquement.

### 3.3 Ce que le produit n'est pas

- Un réseau social ou un canal de signalement citoyen.
- Un concurrent des sources officielles — il les amplifie.
- Un service de météo général — il se limite aux alertes.
- Un agrégateur temps-réel en push (pas encore : Arc 5 introduit les alertes
  automatiques, mais le produit de base est pull — voir § 5. Chronologie du scénario).

------

## 4. 🔐 Caractéristiques non négociables

Ces principes ne sont pas des valeurs décoratives. Ils contraignent les décisions
techniques et narratives à chaque mission.

### 4.1 Startup ambitieuse et crédible

Karukera AP n'est pas une association militante ni une vitrine de bonne volonté.
C'est une entreprise qui doit vivre de son produit — abonnements collectivités, API
payantes pour les acteurs institutionnels, éventuellement licences pour les autres îles.
Le ton est celui d'une startup B2B sérieuse : les décisions se justifient par des
arguments produit ou économiques, pas par de l'enthousiasme.

### 4.2 Équipe petite, avancement rapide, dette assumée

Quatre personnes au démarrage du scénario (Arc 1). Un budget serré. Des délais réels.
L'équipe ne réécrit pas tout proprement avant chaque rendez-vous — elle priorise,
documente les compromis et planifie les refactorings. La dette technique n'est pas une
honte ; c'est une décision de gestion. Les missions du parcours font vivre cela : le
code qu'on écrit en Arc 1 sera refactorisé en Arc 4, et l'apprenant comprendra pourquoi.

### 4.3 L'ancrage guadeloupéen est un atout stratégique, jamais un folklore

La Guadeloupe n'est pas un décor exotique. C'est un contexte technique et institutionnel
avec des contraintes réelles qui justifient les choix produit :

- **La saison cyclonique** (juin–novembre) impose un pic de charge prévisible : le
  collecteur Météo France doit tenir sous pression, les alertes doivent sortir en
  quelques secondes, pas en quelques minutes.
- **La sismicité de l'arc antillais** (zone de subduction Caraïbes–Amérique du Nord)
  justifie deux sources distinctes pour les séismes (USGS + OVSG) : la redondance n'est
  pas de l'over-engineering, c'est de la fiabilité métier.
- **Le réseau électrique fragile** de l'archipel — îles, câbles sous-marins, production
  locale insuffisante — rend les coupures d'électricité plus fréquentes qu'en métropole
  et justifie qu'EDF Guadeloupe (SEI) soit une source de premier rang.

Dans les missions, les personnages ne font jamais de remarque touristique sur leur
environnement. Ils parlent de SLA, de temps de réponse, de contrats avec les mairies.
L'île est leur marché, pas leur carte postale.

------

## 5. 📊 Chronologie du scénario

Ce tableau positionne chaque arc dans la vie réelle de la startup. Il permet aux auteurs
de missions d'ancrer chaque situation dans une réalité d'entreprise cohérente.

| Arc | Phase de la startup | Équipe | Situation narrative |
|---|---|---|---|
| **Arc 1** — Bienvenue à bord | Pré-produit, scripts internes | 4 personnes (Élodie, Marco, Rudy, + l'apprenant) | Pas encore de produit déployé. L'équipe travaille sur des scripts internes. Jessica n'est pas encore là. |
| **Arc 2** — Le prototype investisseurs | Prototype, recherche de financement | 4 personnes | Rendez-vous investisseurs à préparer. La démo doit tenir 20 minutes. Les vraies API sont requises. |
| **Arc 3** — Ouvrir le produit | Premiers clients, early access | 4 personnes + Jessica (recrutée) | La démo a convaincu. Une mairie test le produit. Jessica arrive et prend en charge les revues de code. |
| **Arc 4** — Grandir sans casser | Levée réussie, embauches, qualité | 5 personnes + un stagiaire data | La levée de fonds est actée. L'équipe s'agrandit. Jessica impose les standards. L'apprenant gagne en autonomie. |
| **Arc 5** — Survivre en production | Produit en production, saison cyclonique | Équipe complète | Saison cyclonique. Le produit est utilisé pour de vrai par des clients réels. Plus aucun filet. |

> 💡 **Note** : Jessica n'apparaît pas en Arc 1 par choix narratif — son niveau
> d'exigence ne serait pas crédible pour une équipe en phase de bootstrap. Marco
> est le mentor naturel de cette phase. Jessica monte en présence à partir de
> l'Arc 3 et devient la figure centrale de la qualité en Arc 4.

------

## 6. 📝 Règles d'écriture de l'univers

Ces règles s'appliquent à tout contenu de l'univers Karukera AP : missions, dialogues,
fiches personnages, documentation interne fictive.

### 6.1 Interdits

| Interdit | Exemple à ne pas écrire | Pourquoi |
|---|---|---|
| Clichés sur les îles | « Ici en Guadeloupe on prend le temps de vivre » | Condescendant et faux dans un contexte startup |
| Folklore gratuit | Références systématiques à la plage, au rhum, au soleil | Hors sujet dans une conversation produit |
| Irréalisme technique | API parfaite sans erreurs, démo qui marche du premier coup | Brise l'apprentissage par l'expérience réelle |
| Personnages caricaturaux | Le CTO geek asocial, la CEO qui ne comprend rien au tech | Détruit la crédibilité pédagogique |
| Urgence permanente | Chaque mission est une crise de vie ou de mort | Dilue l'impact des vraies urgences (saison cyclonique, Arc 5) |

### 6.2 Obligations

| Obligation | Exemple correct |
|---|---|
| Contraintes réelles et nommées | « Le SMGEAG n'a pas d'API publique — on négocie un accès direct » |
| Vocabulaire startup crédible | sprint, ticket, PR, dette technique, SLA, onboarding, roadmap |
| Décisions motivées | Si on choisit SQLite plutôt que PostgreSQL, Marco l'explique (prototype, pas de prod) |
| Pressions d'entreprise réelles | Délai investisseurs, budget limité, client qui remonte un bug en prod |
| Ancrage institutionnel précis | Nommer les vraies institutions (SMGEAG, OVSG, EDF Guadeloupe (SEI), préfecture) |
| Cohérence temporelle | Respecter le tableau des arcs — ne pas introduire un client prod en Arc 1 |

### 6.3 Le test du crédible

Avant d'écrire un dialogue ou une situation, posez la question : **« Est-ce qu'une
vraie startup civic-tech de quatre à six personnes selon l'arc ferait ça ? »** Si la réponse est non,
la situation est à réécrire.

------

> **Document créé le** : 2026-06-07
> **Auteur** : Xavier Gueret
> **Version** : 1.0

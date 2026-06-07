# Mission 00 — Setup

> **Arc 1 — Bienvenue à bord** · Mission 00/24 · précédent : — · suivant : `01-contacts-urgence`

------

## Prérequis

- Un terminal fonctionnel (Linux ou macOS).
- Un accès internet (nécessaire pour installer `uv` et Python).
- Le dépôt `karukera-ap` cloné localement.

Aucun tag Git requis pour cette mission — c'est la première. Le dépôt produit
`karukera-alertes` n'existe pas encore : l'atelier te guide pour le créer.

------

## Sabotage — défi 2

Applique ce bloc dans le dépôt `karukera-alertes` après avoir terminé l'atelier et
validé la mission. Ne lis pas la suite avant de revenir aux défis.

```bash
cd karukera-alertes
echo "USGS_API_KEY=fake-key-123" > .env
git add -f .env && git commit -m "chore: add config"
```

# Changelog

## 2.1.0 — 2026-12-27

- Nouvelle page « Inventaire » : saisir le nombre de sacs comptés remet le stock à jour. L'écart apparaît dans les mouvements et ne compte pas dans la consommation.

## 2.0.2 — 2026-11-14

- Autonomie, prix moyen et conso d'hier gardent leurs statistiques à long terme (plus d'alerte « n'a plus de classe d'état »).

## 2.0.1 — 2026-11-14

- « Déstocker un sac » prend le dernier lot acheté : poids du sac et rattachement au lot, sans réglage. Le champ « poids d'un sac » disparaît de la configuration.

## 2.0.0 — 2026-11-14

- L'appli devient une app Home Assistant : interface web dans la barre latérale, base dans les sauvegardes HA, reprise d'une base existante depuis `/share/pellets/`.
- Nouvelle intégration Home Assistant : stock, autonomie, conso, prix moyen, alerte stock bas et bouton « Déstocker un sac », sans configuration YAML.

# 🎮 Premiers pas

## Le principe

1. Tu **crafts un équipement** (armure, arme, outil) : il reçoit **1 à 3 slots** aléatoires (`slot.min` / `slot.max`).
2. Tu **crafts un perk** : la recette est visible dans `/perks codex`.
3. Tu poses l'équipement et le perk dans la **table de forge** : le perk occupe un slot libre.
4. Tu récupères l'équipement amélioré, avec les perks affichés dans le lore.

## Monter un perk de niveau

Craft **N perks du même niveau** dans une table de craft (`level.upgrade_cost`, 2 par défaut) pour obtenir le niveau suivant.

## Ajouter des slots

Craft le **Cristal d'emplacement**, puis utilise-le en table de forge avec l'équipement : **+1 slot** par utilisation, **6 maximum** par défaut.

## Équipements acceptés

Casques, plastrons, jambières, bottes, épées, haches, pioches, pelles, boucliers, plus la liste `slots.extra_items` du cristal (houes, arc, arbalète, trident, mace, élytres, canne à pêche).

## Si l'équipement se casse

Les perks appliqués **tombent au sol** avec leur niveau.

## Sécurité des items de perk

- Ils sont **invulnérables** (feu, explosions…) et **ne despawnent jamais**.
- S'ils tombent dans le vide, ils sont déposés dans un **coffre à Y = 64**.

## Le Codex

`/perks codex` ouvre un menu 54 slots : liste paginée des perks (triée par rareté), puis détail avec l'interface de craft.

| Menu principal | Craft |
|---|---|
| ![](https://raw.githubusercontent.com/Antidino72/SMPplugin/master/docs/screenshoot/codex-main.png) | ![](https://raw.githubusercontent.com/Antidino72/SMPplugin/master/docs/screenshoot/codex-craft.png) |

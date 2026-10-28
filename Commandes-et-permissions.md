# ⌨️ Commandes et permissions

## Commandes

| Commande | Description | Permission |
|---|---|---|
| `/perks codex` | Ouvre le codex | `smp.perks.codex` |
| `/perk reload` | Recharge `config.yml`, `rarity.yml`, les perks, les crafts et le cristal | `smp.admin.perk` |
| `/perk give <perk\|slot_expander> [nombre] [niveau]` | Donne un perk ou un cristal | `smp.admin.perk` |
| `/perk slot init` | Initialise les slots de l'item en main principale | `smp.admin.perk` |
| `/perk slot apply` | Applique le perk (main principale) à l'item (main secondaire) | `smp.admin.perk` |

### Détails de `/perk give`

- `nombre` : entre **1 et 64**.
- `niveau` : entre **1** et le niveau max du perk.
- Réservé aux **joueurs** (pas la console).
- Les IDs sont ceux de la page [[Perks]] (ex. `magnet_perk`).

## Permissions

| Permission | Description | Défaut |
|---|---|---|
| `smp.admin.perk` | Commandes d'administration `/perk` | op |
| `smp.perks.codex` | Ouvrir le codex | **tous** |
| `smp.perks.codex.give` | Utiliser le bouton GIVE du codex | op |

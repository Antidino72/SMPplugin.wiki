# ❓ FAQ et points d'attention

## FAQ

**Le plugin ne démarre pas.**
Vérifie Java 25 et Paper 26.3+. Spigot n'est pas supporté.

**Mes modifications de YAML ne s'appliquent pas.**
Lance `/perk reload`.

**Je ne vois pas la recette d'un perk.**
Ouvre `/perks codex`. Les recettes sont découvertes à la connexion et après `/perk reload`.

**Un message affiche « Message introuvable ».**
La clé manque dans ton fichier `lang/*.yml` : compare avec `fr_FR.yml`.

**Impossible d'appliquer un 3e perk épique.**
Limite `max_per_item` de la rareté (voir [[Raretes]]).

## Points d'attention connus

- **`id:` des YAML ignoré** : les identifiants réels viennent de `PerkTypeId`.
- **Table de forge** : la recette `SmithingTransformRecipe` réutilise le même `RecipeChoice` pour le modèle et l'ajout ; à valider en jeu selon la version de Paper.
- **`PerkManager.reload()`** appelle `registerDefaults()` puis enregistre le lifesteal séparément : à unifier.
- **`lifesteal.yml`** n'est pas dans `ConfigPerkManager.FILES` (il est généré par une liste séparée).
- **`VoidItemSaver`** s'arrête à la première entité non-perk (`return` au lieu de `continue`) : à corriger si la tâche est activée.
- **Historique des crafts** (`smp_player_perks`) non alimenté pour l'instant.

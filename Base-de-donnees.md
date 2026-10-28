# 🗄️ Base de données

SQLite, fichier `plugins/SMPplugin/database.db`, pool HikariCP (10 connexions max, `SMP-HikariPool`).

```sql
CREATE TABLE IF NOT EXISTS smp_players (
    uuid VARCHAR(36) PRIMARY KEY,
    username VARCHAR(16)
);

CREATE TABLE IF NOT EXISTS smp_player_perks (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    uuid VARCHAR(36),
    perk_id VARCHAR(64),
    created_at DATETIME
);
```

- À la connexion, le joueur est inséré dans `smp_players` s'il n'existe pas (asynchrone).
- `smp_player_perks` est prévue pour l'historique des crafts ; l'appel est actuellement commenté dans `CraftingListener`.

# 🚀 Installation

## Prérequis

| Outil | Version |
|---|---|
| JDK | **25** |
| Maven | 3.9+ (uniquement pour compiler) |
| Serveur | **Paper 26.3+** (`api-version: '26.3'`) |

> ⚠️ Le plugin utilise l'API Paper (Adventure, MiniMessage, `EquipmentSlotGroup`…). Il ne fonctionne **pas** sur Spigot ou CraftBukkit.

## Compiler

```bash
git clone https://github.com/Antidino72/SMPplugin.git
cd SMPplugin
mvn clean package
```

Le JAR shadé (SQLite et HikariCP embarqués) est généré ici :

```text
target/smpplugin-1.0-SNAPSHOT.jar
```

Le workflow GitHub Actions `maven.yml` compile aussi le projet à chaque push / pull request sur `master` et publie le JAR en artefact.

## Installer

1. Copie le JAR dans `plugins/` de ton serveur Paper.
2. Lance le serveur :
   ```bash
   java -Xms2G -Xmx2G -jar paper.jar --nogui
   ```
3. Au premier démarrage, le plugin génère :
   ```text
   plugins/SMPplugin/
   ├── config.yml
   ├── rarity.yml
   ├── slot_expander.yml
   ├── database.db
   ├── lang/
   └── perks/
   ```
4. Vérifie en jeu (en op) : `/perk give health_perk` puis `/perks codex`.

## Mettre à jour

Remplace le JAR, redémarre, puis utilise `/perk reload` après chaque modification de YAML.

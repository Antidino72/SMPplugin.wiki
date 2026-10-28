# SMPplugin

Plugin **Paper** pour serveur SMP qui ajoute un système de **perks** : des items craftables que l'on applique sur une armure, une arme ou un outil via la **table de forge**. Chaque équipement possède un nombre limité d'**emplacements (slots)** de perks, extensible avec un item dédié. Les perks peuvent avoir des **niveaux**, un **cooldown**, des **bonus et des malus**, le tout configurable en YAML.

- **Package racine** : `fr.antidino.smp`
- **Groupe / artefact Maven** : `fr.antidino.smp:smpplugin:1.0-SNAPSHOT`
- **Classe principale** : `fr.antidino.smp.CorePlugin`
- **Langue des messages en jeu** : français (format MiniMessage)

---
<div align="center">
  <a href="#codex-main">
    <img src="https://github.com/Antidino72/SMPplugin/blob/master/docs/screenshoot/codex-main.png" width="40%" alt="Menu Codex Principal">
  </a>
  <a href="#codex-craft">
    <img src="https://github.com/Antidino72/SMPplugin/blob/master/docs/screenshoot/codex-craft.png" width="40%" alt="Interface de Craft">
  </a>
  <br>
  <sub><b>Menu Principal</b> &nbsp;&bull;&nbsp; <b>Interface de Craft</b></sub>
</div>

## Sommaire

1. [Fonctionnalités](#fonctionnalités)
2. [Prérequis](#prérequis)
3. [Compiler le plugin](#compiler-le-plugin)
4. [Installer et lancer sur un serveur](#installer-et-lancer-sur-un-serveur)
5. [Commandes et permissions](#commandes-et-permissions)
6. [Comment jouer avec les perks](#comment-jouer-avec-les-perks)
7. [Liste des perks](#liste-des-perks)
8. [Configuration](#configuration)
9. [Stack technique](#stack-technique)
10. [Architecture du code](#architecture-du-code)
11. [Guide développeur](#guide-développeur)
12. [Base de données](#base-de-données)
13. [Points d'attention connus](#points-dattention-connus)
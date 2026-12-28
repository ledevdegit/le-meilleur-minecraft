# Le meilleur Minecraft

Jeu de construction et d'aventure dans l'esprit de Minecraft, basé sur le projet open source [Minecraft: Pi Edition: Reborn](https://github.com/MCPI-Revival/minecraft-pi-reborn) (licence MIT).

## Objectifs

- Une version moderne et légère, **sans le End ni le Nether**.
- **Sans monstres** : le jeu démarre directement sans monstres, les animaux (poulet, vache, cochon, mouton) restent.
- **Ambiance douce** : le jeu est toujours en journée, sans ombres sombres, et sans cavernes par défaut sur les serveurs.
- Jouable seul ou avec des amis : invitations et chat directement dans le jeu.
- Compatible entre toutes les plateformes : PC (Windows, Mac, Linux), navigateur, Android et iOS.

## Feuille de route

1. **Étape 1 — Version PC** : une base saine qui compile et se lance, en solo.
2. **Étape 2 — Multijoueur** : invitations, chat dans le jeu, compatibilité entre plateformes.
3. **Étape 3 — Navigateur et mobile** : version navigateur, puis adaptation Android / iOS.

## Statut

Projet au démarrage — étape 1 en cours : le code de Reborn 3.0.4 est intégré, la compilation est automatisée par GitHub Actions.

## Compiler la version PC

Prérequis : [Node.js](https://nodejs.org/) et Git.

```sh
git clone --recursive https://github.com/ledevdegit/le-meilleur-minecraft.git
cd le-meilleur-minecraft
node scripts/install-dependencies.mjs build AMD64
node scripts/build.mjs appimage AMD64
```

Sous Windows (via WSL) : `node scripts/build.mjs zip windows`.

La documentation détaillée se trouve dans `docs/INSTALL.md`. Le workflow `.github/workflows/build.yml` compile automatiquement le jeu à chaque push (AppImage Linux et zip Windows).

## Crédits

- Base du jeu : [Minecraft: Pi Edition: Reborn](https://github.com/MCPI-Revival/minecraft-pi-reborn) © TheBrokenRail, licence MIT (voir `LICENSE`).
- Inspiré de Minecraft: Pi Edition, original de Mojang. Les sons et textures Minecraft d'origine ne sont pas inclus dans ce dépôt.

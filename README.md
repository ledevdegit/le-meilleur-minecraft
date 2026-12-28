# Le meilleur Minecraft

Jeu de construction et d'aventure dans l'esprit de Minecraft, basé sur le projet open source [Minecraft: Pi Edition: Reborn](https://github.com/MCPI-Revival/minecraft-pi-reborn) (licence MIT).

## Objectifs

- Une version moderne et légère, **sans le End ni le Nether**.
- Jouable seul ou avec des amis : invitations et chat directement dans le jeu.
- Compatible entre toutes les plateformes : PC (Windows, Mac, Linux), navigateur, Android et iOS.

## Feuille de route

1. **Étape 1 — Version PC** : une base saine qui compile et se lance, en solo.
2. **Étape 2 — Multijoueur** : invitations, chat dans le jeu, compatibilité entre plateformes.
3. **Étape 3 — Navigateur et mobile** : version navigateur, puis adaptation Android / iOS.

## Statut

Étape 1 terminée : le code de Reborn 3.0.4 compile pour Linux et Windows (CI GitHub Actions).
Étape 2 en cours : multijoueur Windows ↔ Linux, invitations et chat filtré.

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

## Multijoueur (étape 2)

- **Entre Windows et Linux** : les deux versions utilisent le même protocole de jeu, on peut jouer ensemble sur un même serveur dédié. (La version Windows a besoin de WSL pour fonctionner.)
- **Invitations** : sur le serveur, mets `whitelist=true` dans `server.properties`, puis ajoute les IP ou les pseudos de tes amis dans `whitelist.txt` (une ligne par ami). Les joueurs non invités sont expulsés à la connexion.
- **Chat filtré** : les messages contenant des liens ou des mots bloqués sont refusés **côté serveur**, donc pour tout le monde (Windows comme Linux).

Lancement du serveur : lance le jeu avec l'option `--server` (voir `docs/DEDICATED_SERVER.md`).

## Crédits

- Base du jeu : [Minecraft: Pi Edition: Reborn](https://github.com/MCPI-Revival/minecraft-pi-reborn) © TheBrokenRail, licence MIT (voir `LICENSE`).
- Inspiré de Minecraft: Pi Edition, original de Mojang. Les sons et textures Minecraft d'origine ne sont pas inclus dans ce dépôt.

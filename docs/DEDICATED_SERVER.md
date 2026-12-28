# Dedicated Server
The dedicated server is a version of Minecraft: Pi Edition modified to run in a headless environment.
It loads settings from a `server.properties` file.

Compatibility with vanilla MCPE/MCPI can be enabled;
however, this will break compatibility with many configurations of MCPI-Reborn.

## Setup
To use, run the normal AppImage with the `--server` argument. It will generate the world and `server.properties` in the current directory.

## Whitelist (Invitations)
Set `whitelist=true` in `server.properties` to only allow invited players.
Edit `whitelist.txt` in the profile directory: add one entry per line, either an IP address or a player pseudo.
Players whose IP address and pseudo are both not listed are kicked on join.

## Chat Filter
Server-side chat filtering drops messages containing links (`http://`, `https://`, `www.`) or blocked words, and logs them on the server.
Filtering happens on the server, so it applies to every client (Windows and Linux).

## Cross-Play (Windows <-> Linux)
The Windows and Linux builds run the same game binary and network protocol,
so players can join the same dedicated server from either platform.
Note: the Windows build requires WSL to run the game.

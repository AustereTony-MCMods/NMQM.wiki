Overview
-----

Simple utility for disabling quick moving items in any container. Container blacklist managed with chat commands. It is for both server and client.

_Supported MC versions: 1.6.4, 1.7.10, 1.8.9, 1.9.4, 1.10.2, 1.11.2, 1.12.2._

Features
-----

Disabling quick move:
- only for specified containers
- all containers, except specified

Navigation
-----

## [Usage](https://github.com/AustereTony-MCMods/NMQM/wiki/Usage)

Technical Information
-----

This mod based on coremod and will apply bytecode transformations (using ASM lib) to some vanilla classes and supported mods classes. It will not cause any damage to worlds and world data or change behavior not provided by mod features.

All logic running only at server side. All settings saved and used on server side. Configuration and settings files will be created on first game start after mod installation. Mod data saved in standalone files in configs directory.

Mod also supports configuration and settings loading from mod jar file. Look for guide at overall settings page.

Server-Only Usage
-----

This mod can be used server-side only and will support all of its features.

If mod will absent on client any time player attempt to use items quick moving items they will expirience visual glitch - item will be moved in container, but will go back in a moment and item just will be grabbed. If NMQM installed on client, items just will be grabbed on shift-click. Also configuration commands localization will absent too.

Also you should set "server_only" flag in "config.json" to "true". It will prevent vain data syncronization logic.



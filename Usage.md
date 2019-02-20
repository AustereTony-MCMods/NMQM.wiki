Mod Configuration
-----

After first world load will be created configuration files "config.json" and "containers.json" at "game/config/lockeddrop/" folder. File "containers.json" will be empty until any settings applied.

Mod base behavior is configured via "config.json". Available settings:

* "external_config" - mod has internal configuration file within its jar at "assets/nmqm/", so you can use it instead external one. Set this value to "false" within external config and external one will be ignored. Also you will need transfer all settings from external "locked_items.json" to empty internal one.
* "server_only" - if "true" all synchronization logic will be disabled. Set it to "true" if installed server-only.
* "custom_update_checker" - if "true" custom update checker will be enabled and you will recieve update message on world join if update available.
* "list_mode" - if you want prohibit items quick moving for specified containers set it to "0" (zero), if for all containers except specified  set to "1".
* "enable_autosave" - if "true" any changes with "/ld" command will be saved automaticaly.

Usage
-----

Type "/nmqm help" to see available commands with description. Here some examples:

### Disabling Quick Moving

1. While in game type command "/nmqm enable-conf" ("enable" before ver: 1.2.0) to enable configuration mode. Any changes can only be applied if configuration mode is enabled.
2. Open container and click any slot. You will recieve chat message with container name.
3. Use command "/nmqm deny" ("add" before ver: 1.2.0) to disable quick move in this container.
4. Use "/nmqm save" to save changes. All changes will be applied immeadetely and synced with all players online.
5. Don't forget "/nmqm disable-conf" ("disable" before ver: 1.2.0) to disable configuration mode.

### Enabling Quick Moving

If you need to enable quick moving in previously listed container:

1. Use "/nmqm enable-conf".
2. Open container and click any slot.
3. Use command "/nmqm allow" ("remove" before ver: 1.2.0) to enable quick move for container.
4. Use "/nmqm save" to save changes.
5. Use "/nmqm disable-conf".

While in configuration mode you will recieve info chat messages when interacting with containers slots. You can see latest container with "/nmqm latest".

To see containers blacklist use "/nmqm settings". If you want reset blacklist, type "/nmqm clear-all" while in configuration mode.

All setting for plants is saved in "containers.json" in "config/nmqm" folder.
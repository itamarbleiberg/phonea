# Pocket Phone for Minecraft Java 1.21.11

[Download Pocket Phone v1.0.0](https://github.com/itamarbleiberg/phonea/releases/tag/v1.0.0). The release contains two different jars:

| Download | Where it goes |
| --- | --- |
| [Fabric client mod](https://raw.githubusercontent.com/itamarbleiberg/phonea/refs/tags/v1.0.0/downloads/pocketphone-fabric-1.21.11-1.0.0.jar) | Every player's `mods/` folder, alongside [Fabric API 0.141.7+1.21.11](https://modrinth.com/mod/fabric-api/version/0.141.7+1.21.11). |
| [Paper server plugin](https://raw.githubusercontent.com/itamarbleiberg/phonea/refs/tags/v1.0.0/downloads/pocketphone-paper-1.21.11-1.0.0.jar) | The Paper 1.21.11 server's `plugins/` folder. Restart the server after installation. |

Press **J** to open or close the phone and **K** to switch between compact and centered views. Both shortcuts can be changed in Minecraft's controls. The phone does not occupy an inventory slot. Swipe upward from the phone's bottom handle to leave an app.

The phone includes Rail Runner, private messages with photos and calls, and a weather and events almanac. For voice calls, install [Simple Voice Chat for Fabric](https://modrinth.com/plugin/simple-voice-chat/version/fabric-1.21.11-2.6.20) on both players' clients and the [matching Bukkit/Paper plugin](https://modrinth.com/plugin/simple-voice-chat/version/bukkit-2.6.20) on the server. Voice Chat is optional for the other phone features.

Operators can publish an announcement with `/phoneevent update <message>` or schedule an event with `/phoneevent add YYYY-MM-DDTHH:MMZ <title>` (UTC).

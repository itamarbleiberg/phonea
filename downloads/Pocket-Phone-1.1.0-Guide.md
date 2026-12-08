# Pocket Phone 1.1.0 · Minecraft Java 1.21.11

A white handset that your character holds in their left hand. It is a cosmetic model, not an inventory item: it needs no slot, recipe, equip command, or resource pack. Nearby players on the server can see it. Your right hand and real inventory still work normally.

## Install or upgrade

| Where | File |
| --- | --- |
| Every player’s Fabric 1.21.11 instance | `mods/pocketphone-fabric-1.21.11-1.1.0.jar` and [Fabric API 0.141.7+1.21.11](https://modrinth.com/mod/fabric-api/version/0.141.7+1.21.11). Use [Fabric Loader](https://fabricmc.net/use/installer/) (built with 0.20.1) and Java 21. |
| Paper 1.21.11 server | `plugins/pocketphone-paper-1.21.11-1.1.0.jar`, on Java 21. Paper does not load the Fabric jar. |
| For voice or FaceTime | [Simple Voice Chat 2.6.20 for Fabric](https://modrinth.com/plugin/simple-voice-chat/version/fabric-1.21.11-2.6.20) on the calling players’ clients and [2.6.20 for Bukkit/Paper](https://modrinth.com/plugin/simple-voice-chat/version/bukkit-2.6.20) on the server. Configure the [voice UDP port](https://modrepo.de/minecraft/voicechat/wiki/server_setup) (default 24454). Both players need permission to speak and listen. Voice groups can remain disabled. |

Replace the 1.0.0 jars rather than loading both versions. **Upgrade the server and players together:** the new call protocol is version 2; Paper checks it before world entry. Stop the server and back up `plugins/PocketPhone/` first. Existing private messages, photos, bulletins and read positions retain their storage format. The runner, photos, messages, weather and schedule do not require Voice Chat. The runner and local wallpaper also work without the Paper plugin.

## Hold and customize the phone

- **J** opens or closes the phone. **K** switches between the held view and a larger centered view. Neither screen pauses or dims the world. Both keys are configurable under **Options → Controls → Key Binds → Pocket Phone**.
- **Drag the bottom handle up and release** to leave an app. Escape closes the phone. If you bind a phone shortcut to the primary mouse button, click *outside* the open handset to use it. With the defaults, **Alt+J / Alt+K** inserts the literal shortcut letter in a DM draft, and paste works normally.
- Choose **Choose wallpaper** on Home, or drop a single local PNG or JPEG onto the Home screen. The picker accepts images up to 12 MiB, 24 megapixels and 8192 pixels per side. It crops and saves a private copy in `config/pocketphone-wallpaper.png`; the original is untouched. **Reset** restores the Stillwater artwork. Your chosen wallpaper is never sent to the server or other players.

## Rail Runner: the Lantern Line

Your own wide- or slim-model Minecraft skin runs through **Copper Exchange**, **Fern Viaduct** and **Amethyst Bore**. The rails, trains, station buildings, coins and animated runner are drawn as a 3D scene inside the handset. **↑** starts, jumps or retries; **↓** slides; **←/→** change lanes. The original lane, coin and collision rules still apply. Runner input stays on your client.

## Messages, voice, and FaceTime

Choose a contact to open their thread. Skin avatars, contact previews, dated message groups and timestamps help you follow conversations. Press **Enter** or **Send** to send a draft. The camera button opens a preview of the world; **Send photo** shares it with that contact and **Discard** sends nothing. DM photos are at most 256×160, 22 KiB.

**Call** rings the other phone. Accepting connects a private, two-player audio route using Simple Voice Chat’s microphone and playback. Pocket Phone neither creates nor joins a voice group. Your normal push-to-talk or voice activation still applies. **Mute mic** stops your outgoing call audio. Tap **Earpiece** to switch to **Speaker on**: the earpiece plays at 35% of your normal call gain, the speaker at your configured volume. Speaker mode does not make the call audible to bystanders. **Hang up** ends the call; closing the phone with J does not.

**FaceTime** invites the other player to share live Minecraft video in both directions. Nothing is captured while it rings. The recipient must click **Join video**. The default selfie camera uses Minecraft’s front third-person perspective, so the other person sees your skinned character and surroundings. You see the other player's feed and a small self-preview. **Flip to world** shares your normal view; **Camera off** stops your feed without muting voice. J lets you move and play with a small peer preview while the call continues. Hangup releases the feed and restores the perspective the phone changed. If you change perspective yourself, your choice takes priority.

Video samples the Minecraft world before the hand and GUI passes. It does not use a webcam or capture the desktop, private messages, or wallpaper. Other mods’ **world** rendering can appear in the image. Capture pauses on other screens, hidden/minimized or unfocused windows, overlays and missing worlds. Streams are bounded to **192×108 at up to 4 frames per second per player** to limit load. These are low-bandwidth live previews, not full-motion HD. Paper validates the frames and forwards them only to the accepted peer; Pocket Phone does not record audio or save video to chat or disk. As with any call, the server and the other participant must be trusted.

## Almanac

Almanac shows the player’s current dimension and its weather. Operators, console, and anyone granted `pocketphone.events` can publish:

```text
/phoneevent add 2027-04-18T19:30Z Village build night
/phoneevent update The market will move to spawn after the next restart
```

Use a future UTC time (`YYYY-MM-DDTHH:MMZ`); clients display it in local time. Titles may use 160 UTF-8 bytes. The compact top-left banner remains unread until it has been visible for about four seconds. People who were offline receive each missed notice after reconnecting. The calendar shows the latest 128 publications plus up to 32 future events.

## Storage and building

`plugins/PocketPhone/phone.db` uses Paper’s SQLite driver. The plugin retains the latest 64 deliveries per phone and at most 4096 total; offline DMs need a contact in the sender’s retained history. Messages and DM photos are server-stored, not end-to-end encrypted. Event history is separate. The live call relay has no database path.

With JDK 21, run `./gradlew build release` (Windows: `gradlew.bat build release`). Install the **remapped** Fabric jar and the Paper jar from `.kiro/artifacts/`. `client/` contains the handset, artwork, runner, media and HUD; `paper/` contains admission, private routing, persistence and admin commands; `shared/` contains the wire and image codecs. For a live check, use two voice-enabled clients: accept FaceTime, move on both, mute each mic, flip each camera, and verify a nearby third player does not hear the call.

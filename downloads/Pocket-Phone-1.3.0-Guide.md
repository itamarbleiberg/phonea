# Pocket Phone 1.3.0 · Minecraft Java 1.21.11

A cosmetic white handset for Fabric players on a Paper server. It renders in the left hand without adding an inventory item. Version 1.3 fixes FaceTime cameras that never turned on, holds the phone near the middle of the screen with the arm coming in from the left, lets you look around with the mouse while you drive the phone with the arrow keys, and adds group chats with group voice calls of up to 10 people, about a hundred colour emoji, selfie photos, Simple Voice Chat mute/deafen switches on the phone, dateless announcements and a livelier Rail Runner.

## Install or upgrade

| Where | What to install |
| --- | --- |
| Each player | `pocketphone-fabric-1.21.11-1.3.0.jar` and [Fabric API 0.141.7+1.21.11](https://modrinth.com/mod/fabric-api/version/0.141.7+1.21.11) in the Fabric instance’s `mods/` directory. Built with Fabric Loader 0.20.1 and Java 21. |
| Server | `pocketphone-paper-1.21.11-1.3.0.jar` in `plugins/` on Paper 1.21.11 with Java 21. Do not put the Fabric jar on Paper. |
| Voice calls, group calls and FaceTime | [Simple Voice Chat for Fabric](https://modrinth.com/plugin/simple-voice-chat/version/fabric-1.21.11-2.6.27) on the callers’ clients and [for Bukkit/Paper](https://modrinth.com/plugin/simple-voice-chat/version/bukkit-2.6.27) on the server (2.6.20 or newer; 2.6.27 is current). Configure the [voice UDP port](https://modrepo.de/minecraft/voicechat/wiki/server_setup), normally 24454. Callers need to be connected to voice chat and allowed to speak and listen. No voice group is created. |

Stop the server and back up `plugins/PocketPhone/`. Replace the old plugin and mod rather than loading duplicate jars. **Upgrade all players and the server together**: 1.3.0 requires phone protocol 4, checked before entering the world. On first start the plugin takes a consistent backup (`phone.db.pre-v3-….bak`) and then upgrades the database. Messages, photos and voice notes are kept. Old scheduled events that are still in the future stay up until their time (at most one day); all other old bulletins are retired so they don't pop up again. If you roll back, restore the backup with the server stopped; 1.2.0 cannot read the new database.

## Holding and driving the phone

- **J** opens or closes the phone. **K** switches between **held** and **centered**. Rebind both under **Options → Controls → Key Binds → Pocket Phone**.
- **Held** (the default): the phone sits just left of the middle of the screen in your left hand. The mouse turns your view as usual and your movement keys keep working, so you can walk and look around with the phone up. Mouse buttons do nothing while held. Drive the phone with the keyboard:
  - **Arrow keys** move the gold focus ring. On Home it starts on the first app.
  - **Enter** opens or presses what is focused. On a text field it starts typing.
  - **Backspace** goes back, or Home from an app’s first screen. The footer shows this hint.
  - **Escape** closes the phone. While typing, **Escape** or **Tab** stops typing first.
  - The **scroll wheel** scrolls the list you are in.
- **Centered**: the phone moves to the middle for reading and the mouse cursor is free again. Click and scroll as in 1.2; drag the bottom handle upward to go Home. World movement is blocked while centered and while typing.
- With the default keys, **Alt+J / Alt+K** type those letters in a draft. Paste works.
- Simple Voice Chat’s push-to-talk always works with the phone open, and its **M** (mute) and **N** (disable) keys work too, except while you type.
- The status bar shows two switches on every screen: the **microphone** (Simple Voice Chat mute) and the **headphones** (Simple Voice Chat deafen, which also stops your microphone). Red means off. Focus and press Enter, or click them in centered view.
- On Home, the **Wallpaper** pill imports a local PNG/JPEG (or drop one onto the handset); **Reset** appears while a custom wallpaper is set. The private, cropped copy is saved at `config/pocketphone-wallpaper.png`.

## Messages, groups, emoji and photos

Conversations with people and groups are listed together, most recent first, with unread counts. Live HUD cards announce new messages and calls without revealing their text.

- **Text:** open a conversation, focus the message field (Enter) and type; Enter sends.
- **Emoji:** the smiley in the message field opens 108 colour emoji on three pages. They appear inline in bubbles and previews; a message of one to three emoji is shown large.
- **Group chats:** **+ Group** → tick 1–9 people → optionally name it (32 characters) → **Create**. A group holds at most **10 people** including you. In a group, **Members** lists everyone, **Add people** fills it up to 10, and **Leave group** asks before leaving. Any member can add people. If the creator leaves, the longest-standing member takes over; an empty group is deleted. You can invite people who are online or who Pocket Phone has seen on this server (since 1.3.0, or from 1.2 message history).
- **Calls:** a person’s conversation has **Call** and **FaceTime**. A group has **Call** only (voice, no FaceTime). When a group call is running, the button shows **Join call (n)**.
- **Photos:** **Photo** opens the camera with a **World / Selfie** switch. Selfie turns your view to face you from close up with your character holding the phone up toward the camera; press the shutter to take it, then send or discard it. Leaving the camera, the conversation or the phone puts your view back. During a call the photo uses your normal view. Photos go up to **1920×1080**; tap one to load the full-size original.
- **Voice notes:** **Voice note → Record with device mic** records up to **20 seconds** from your default OS microphone. Play the draft, discard it or tap **Send**. Recipients play it with **Play**. Group photos and voice notes work the same way.

Uploads count as sent only after Paper stores them; a timeout or rejection keeps the draft for a retry. Attachments are stored on the server for the participants (not end-to-end encrypted), and people who leave a group lose access to its attachments.

## Calls and FaceTime

The other side must answer: **Answer** for a voice call, **Join video** for FaceTime, **Join** for a group call. When a call rings while you play Rail Runner, press **Enter** to open the call screen with **Join** focused.

- **Mute** and **Deafen** are Simple Voice Chat’s own switches, so the phone, the status bar and SVC’s keys always agree. Muting or deafening never ends a call; in group calls the member grid shows who is muted.
- **Speaker / Earpiece** switches incoming call audio between earpiece volume (35%) and your normal voice-chat volume. Nearby players don’t hear the call.
- **Group calls** are voice only and hold up to 10 people. Everyone online in the group rings for 30 seconds; people can join later with **Join call**. The member grid shows who is connected, still ringing or muted. **Leave** takes you out while the others carry on.
- **J** closes the UI without hanging up; **End/Leave** ends your part.

**FaceTime video** sends **1280×720 at 30 frames per second** with the bundled VP8 codec, or **compatibility video** (640×360 at 12 frames per second, pure Java) when either side can’t run the HD codec. The camera now recovers by itself after an error instead of switching video off until restart, and its tile explains what it is doing (for example *Starting camera…*, *HD video*, *Compatibility video*, *Camera paused: F3 open*). It pauses while the F3 screen, a menu or the player list is open or the window is unfocused; pinned debug entries such as the Performance profile’s FPS counter no longer stop it. The selfie view shows your character holding the phone. Only the world is captured — never chat, the HUD or the phone screen.

For smooth HD video use a window of at least 1280×720, a frame rate above 30, and about **4 Mbit/s upload and download per caller**. The server relays video on the normal Minecraft connection and keeps all 30 frames per second even when it runs as slowly as 15 TPS. Native HD builds are included for **Windows x64**, **macOS 11+ (Intel and Apple Silicon)** and **glibc Linux x64/ARM64**; everything else, or a machine that blocks the native library, uses compatibility video.

## Announcements

**Almanac → New post** is available to operators and players with `pocketphone.events`. Write the **message** (up to 160 UTF-8 bytes, emoji allowed) and how long it **lasts in seconds** (5–86,400, empty means 60; the 30 s / 1 min / 5 min / 1 h chips fill it in), then **Post**. There are no dates or time zones any more.

A post appears at once for everyone online as a small top-left banner with a draining time bar, and stays in the Almanac with a live countdown (“ends in 4m 12s”) until it expires. Players who join while it is live see it for the time that is left. Up to 32 announcements can be live. The console and operators can also run `/phoneevent <seconds> <message>`; `90s`, `10m` and `2h` work too.

## Rail Runner: Blue Hour Express

Your own skin runs through Copper Exchange, Cobalt Quay, Fern Viaduct, Saffron Mesa and Amethyst Bore. **↑** starts, jumps or retries, **↓** slides, **←/→** change tracks; the arrow keys belong to the game while you play. 1.3 adds a streak multiplier (×1–×5), score pop-ups, near-miss flashes, a coin **magnet** power-up, crash shake, speed lines, dust and coin sparkles, plus signal gantries, a rock tunnel, beacons, track detail, lit skylines and per-stop lighting.

## Storage and building

Paper keeps 64 direct-message deliveries per phone and 4,096 across the server, and separately 64 messages per group per phone, 192 group messages per phone and 4,096 across the server, so group traffic never pushes out direct messages. A player can be in up to 32 groups. Full photos and voice recordings are stored once and fetched on demand by current participants; originals are capped at 128 MiB in total and 16 MiB / 32 originals per sender.

Build with JDK 21: `./gradlew build release` (Windows: `gradlew.bat build release`). The release task copies the remapped Fabric JAR, the Paper plugin JAR and this guide to `.kiro/artifacts/`. `client/codec/README.md` documents the shipped libvpx binaries and their licenses; no native compiler is needed for a normal build.

## Credits

Emoji: Twemoji 15.1.0 graphics © Twitter, Inc. and other contributors ([github.com/jdecked/twemoji](https://github.com/jdecked/twemoji)), licensed [CC-BY 4.0](https://creativecommons.org/licenses/by/4.0/). Resized and packed into an atlas; the notice ships in the mod under `META-INF/licenses/pocketphone-emoji/`. The HD video codec uses libvpx (BSD-style license; notices under `META-INF/licenses/pocketphone-hd/`).

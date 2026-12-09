# Pocket Phone 1.2.0 · Minecraft Java 1.21.11

A cosmetic white handset for Fabric players on a Paper server. It renders in the left hand without adding an inventory item. Version 1.2 adds 720p FaceTime, full-resolution photo attachments, private voice notes, held-screen movement, an in-app event editor, and the Blue Hour Express rail course.

## Install or upgrade

| Where | What to install |
| --- | --- |
| Each player | `pocketphone-fabric-1.21.11-1.2.0.jar` and [Fabric API 0.141.7+1.21.11](https://modrinth.com/mod/fabric-api/version/0.141.7+1.21.11) in the Fabric instance’s `mods/` directory. Built with Fabric Loader 0.20.1 and Java 21. |
| Server | `pocketphone-paper-1.21.11-1.2.0.jar` in `plugins/` on Paper 1.21.11 with Java 21. Do not put the Fabric jar on Paper. |
| Live voice calls and FaceTime | [Simple Voice Chat 2.6.20 for Fabric](https://modrinth.com/plugin/simple-voice-chat/version/fabric-1.21.11-2.6.20) on the callers’ clients and [2.6.20 for Bukkit/Paper](https://modrinth.com/plugin/simple-voice-chat/version/bukkit-2.6.20) on the server. Configure the [voice UDP port](https://modrepo.de/minecraft/voicechat/wiki/server_setup), normally 24454. Both players need to be connected and allowed to speak and listen. No voice group is created. |

Stop the server and back up `plugins/PocketPhone/`. Replace the old plugin and mod rather than loading duplicate jars. **Upgrade all players and the server together**: 1.2.0 requires phone protocol 3, checked before entering the world. Start the server normally after installing plugins; do not hot-load Voice Chat. On first opening an existing 1.x phone database, the plugin takes a consistent backup (`phone.db.pre-v2-….bak`) before adding the attachment tables. Old messages, photos, events and read positions remain intact. If rolling back, restore the backup with the server stopped; an older plugin cannot read the new database version.

## Phone controls

- **J** opens or closes the phone. In the **held** view, your usual keyboard movement bindings work while you browse. **K** brings the phone to the center for reading, which blocks world movement. Typing in a message or event field also blocks world movement. Click outside the field to resume in held view. The mouse operates the phone; its clicks do not attack or use items.
- Rebind J/K under **Options → Controls → Key Binds → Pocket Phone**. With the defaults, use **Alt+J / Alt+K** to insert those letters in a draft instead of triggering the shortcut. Paste is supported. If a phone shortcut uses the primary mouse button, click outside the handset to activate it.
- Drag the middle-bottom handle upward to leave an app. Escape closes the phone. Neither view pauses the multiplayer world.
- On Home, click **Choose wallpaper** or drop one local PNG/JPEG onto the handset. The private, cropped copy is saved at `config/pocketphone-wallpaper.png`. Reset restores the original art without deleting the source photo. Imports are limited to 12 MiB, 24 megapixels, and 8192 pixels per side.

## Calls and FaceTime

Open a conversation and choose **Call** or **FaceTime**. The recipient must answer; FaceTime requires **Join video**. **Mute mic** affects only outgoing call audio. **Speaker** switches your incoming call from earpiece volume (35%) to your normal voice-chat volume, without broadcasting it to nearby players. J closes the UI without hanging up. Use **Hang up** to end the call.

FaceTime targets **1280×720 at 30 frames/s per direction** with a bundled low-latency VP8 codec. The camera reads world frames on the render loop rather than waiting for the 20 Hz game tick. The selfie view shows your skinned character. Flip to the world view, switch your camera off, or use **Fill** to enlarge the peer view. When the screen is closed, a small video tile remains visible. The camera does not use the desktop or a webcam; it pauses on other screens, overlays, or loss of focus. Other mods’ world graphics can appear in the transmitted game scene.

**For clear, smooth video:** use a game window with at least 1280×720 framebuffer pixels, a game frame rate above 30 (60 or more gives capture and presentation more headroom), and allow roughly **4 Mbit/s upload and download per caller**, plus overhead. The server relays both streams on the normal Minecraft connection; video needs no extra port. A smaller window is letterboxed rather than inventing detail by upscaling. Hardware, world rendering load, Minecraft network compression, server TPS, proxies and bandwidth all affect the frame rate you see. The pipeline drops late work and recovers at a keyframe rather than playing an ever-growing backlog. Live video and live call audio are never written to the phone database.

The mod includes the native video codec for **Windows x64**, **macOS 11+ on Intel and Apple Silicon**, and **glibc Linux on x64 and ARM64**. Other platforms or machines where native loading is blocked cannot use HD video; the rest of the phone does not need that codec. There is no external media server, player codec installer or runtime download.

## Messages, full-size photos and voice notes

Recent conversations appear first. Dated message groups, sender faces and attachment controls distinguish text, photos and notes. Live incoming DMs and calls have compact HUD cards with the sender’s identity. They do not reveal private message text, automatically open the conversation, or play recordings. Historical messages do not generate a burst of new-message cards when you join.

- **Text:** select the person, type your message, then press **Enter** or **Send**.
- **Photo:** tap **Photo** to capture your current Minecraft world at its native aspect ratio, up to **1920×1080**. Review the image, then send or discard it. The inbox uses a small thumbnail for fast scrolling. **Tap the photo to load the full-size original**; use scroll/zoom buttons, tap to pan, or reset to fit. Old, low-resolution photos remain at their original resolution.
- **Voice note:** tap **Voice note**, then **Record with device mic**. This uses your **default OS microphone**, not push-to-talk. Recording is limited to **20 seconds**. Stop to get a local draft; play it back, discard it, or explicitly tap **Send**. A recipient hears it only after tapping **Play**. Navigating away while recording cancels capture. If prompted, grant Minecraft/Java microphone access in your OS. A missing or busy input/output device produces a local error.

Media uploads are not confirmed until Paper stores them. After a timeout or rejection the addressed draft can be retried; resending a committed transfer does not duplicate its message. Offline sends work for a contact in your retained message history. Voice messages do not require Simple Voice Chat. `pocketphone.voicenotes` defaults to true; if SVC is installed, its recording policy and speak/listen permissions also apply. Sent attachments are stored on the server for the participants, not end-to-end encrypted. Limit access to the server directory and backups.

## Events: no command required

**Almanac → New post** is available to operators and players granted `pocketphone.events`. Choose **Announcement** to send an update immediately or **Future event** to add a scheduled event. Enter up to **160 UTF-8 bytes** of text; scheduled posts take a future time in **UTC** (`YYYY-MM-DD HH:mm`). Submit using the publish button. The form keeps the draft on rejection and clears it after the server confirms the write. Paper checks permission at submission even if a player has lost OP since opening the form.

Players see server weather in Almanac and read event times in their own time zone. New bulletins appear one at a time as small HUD notices; unseen bulletins remain available to offline players after reconnecting. Operators and the console can still use `/phoneevent update <message>` or `/phoneevent add YYYY-MM-DDTHH:MMZ <title>`.

## Rail Runner: Blue Hour Express

Your own Minecraft skin runs through **Copper Exchange, Cobalt Quay, Fern Viaduct, Saffron Mesa and Amethyst Bore**. Use **↑** to start, jump or retry, **↓** to slide, and **←/→** to change tracks. The arrow keys belong to the game while you play it. The opening approach gives the same reaction time as 1.1.0. Later sections run faster, use six obstacle sequences, and leave less space between rows. Mint chevrons mark the safe path. Round fares are worth 25 points; optional diamond fares are worth 50.

## Storage and building

Paper retains up to 64 message deliveries per phone and 4,096 across the server. Full photos and voice recordings are stored once and fetched on demand only for retained participants. Original attachments are capped at 128 MiB globally and 16 MiB / 32 originals per sender; inbox thumbnails count separately. When the last retained delivery is pruned, the original is removed. Event data and read cursors are separate.

Build with JDK 21: `./gradlew build release` (Windows: `gradlew.bat build release`). The release uses the remapped Fabric JAR and the Paper plugin JAR; packaged copies and the versioned guide appear under `.kiro/artifacts/`. `client/codec/README.md` documents the shipped libvpx binaries, platform checks, licenses, and reproducible native build. No native compiler is required for a normal build or for players.

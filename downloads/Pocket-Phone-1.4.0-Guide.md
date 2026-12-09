# Pocket Phone 1.4.0 · Minecraft Java 1.21.11

A cosmetic phone for Fabric players. It renders in your left hand without adding an inventory item. Version 1.4 works **without the server plugin**: on any server, texts go out as Minecraft private messages, and on servers with Simple Voice Chat you can make voice calls and group calls too. The optional Pocket Phone plugin adds FaceTime, photos, voice notes, offline delivery and announcements for one server. 1.4 also moves the phone to the lower left, redesigns the whole phone (home screen, clock, wallpaper, Messages, call screens and notifications), adds a Settings app, first-run tips and key hints, original sounds, and new Rail Runner items.

## Install or upgrade

| Where | What to install |
| --- | --- |
| Each player | `pocketphone-fabric-1.21.11-1.4.0.jar` and [Fabric API 0.141.7+1.21.11](https://modrinth.com/mod/fabric-api/version/0.141.7+1.21.11) in the Fabric instance’s `mods/` folder. Built with Fabric Loader 0.20.1 and Java 21. |
| Voice calls and group calls | [Simple Voice Chat for Fabric](https://modrinth.com/plugin/simple-voice-chat/version/fabric-1.21.11-2.6.27) on each caller’s client, and Simple Voice Chat on the server (2.6.20 or newer; 2.6.27 is current). |
| Optional: one server’s full phone | `pocketphone-paper-1.21.11-1.4.0.jar` in `plugins/` on Paper 1.21.11 with Java 21, next to [Simple Voice Chat for Bukkit/Paper](https://modrinth.com/plugin/simple-voice-chat/version/bukkit-2.6.27). Don’t put the Fabric jar on Paper. |

**Upgrading from 1.3:** replace the mod. The 1.4 mod and the 1.3 plugin understand each other (phone protocol 4), so the server can be updated later. The 1.4 plugin uses the same database as 1.3; no conversion runs. It adds `plugins/PocketPhone/config.yml` with `require-mod: true`, which keeps 1.3’s rule that only players with the mod can join. Set `require-mod: false` and restart to let everyone join: players with the mod still get the full phone. Stop the server and back up `plugins/PocketPhone/` before replacing the plugin.

## Two ways the phone connects

The phone checks the server when you join. **Settings → Connection** says which one you have.

| | With the Pocket Phone plugin | Without it (any server) |
| --- | --- | --- |
| Texts and group chats | Stored by the server, delivered when people come online | Sent as private messages (`/msg`) to players who are **online**, mod or not; up to 256 characters |
| Emoji | Yes | Yes (players without the mod see Minecraft’s own symbols) |
| Voice calls, group calls (up to 10) | Private voice routes on the server | A password-protected Simple Voice Chat group that the caller’s phone creates |
| FaceTime, photos, voice notes, announcements | Yes | Not available; the buttons say why |
| Other players see your phone | Yes | No |

**Without the plugin, keep in mind:**
- Your texts are real Minecraft private messages, so server staff and server logs can see them, like any `/msg`.
- Pocket Phone hides the texts it handles from chat. **Settings → Also show texts in chat** shows them too.
- Your phone keeps the conversation history in `config/pocketphone/history/` on your own computer, as a plain, unencrypted file, separately for each server and account.
- A call’s voice chat group is listed in Simple Voice Chat’s group screen, but nobody can join without its password.
- Players without the mod get a readable message (“📞 Alex is calling you. No Pocket Phone? Press V → Group → “📱 Alex · call”, password …”) and can join by hand.
- The phone paces its messages so Minecraft’s chat spam limit never kicks you, even during big group texts. It needs the server to allow `/msg`; stricter anti-spam plugins may still slow it down.

## Holding and driving the phone

- **J** opens or closes the phone. **K** switches between **held** and **centered**. Rebind them under **Options → Controls → Key Binds → Pocket Phone**.
- **Held** (the default): the phone sits in your left hand in the lower left of the screen. The mouse turns your view and your movement keys keep working. While you hold it, chat moves to the right of the phone so you can still read it. Mouse buttons do nothing. Use the keyboard:
  - **Arrow keys** move the gold focus ring.
  - **Enter** opens or presses what is focused. On a text field it starts typing.
  - **Backspace** goes back, or Home.
  - **Escape** closes the phone; while typing, **Escape** or **Tab** stops typing first.
  - The **scroll wheel** scrolls the list you are in.
- **Centered**: the phone moves to the middle with a free mouse cursor. Click and scroll; drag the bottom handle up to go Home. Movement is blocked while centered and while typing.
- The bar at the bottom of the phone always shows which keys do what right now.
- The first time you open the phone, a short **How to use your phone** tour explains all of this. Open it again any time from **Settings → How to use your phone**.
- J and K type normally while you’re typing a message.
- Simple Voice Chat’s push-to-talk and its mute (**M**) and disable (**N**) keys work with the phone open, except while you type. The status bar’s **microphone** and **headphones** switches mute and deafen Simple Voice Chat; red means off.

## Settings

- **Sounds:** a master switch and volumes for the ringtone, alerts, Rail Runner and key clicks. Minecraft’s own Master and UI volume sliders apply too.
- **Wallpaper:** choose a PNG or JPEG (or drop one on the Home screen); reset to the built-in “Daybreak” picture. Your copy is saved at `config/pocketphone-wallpaper.png`.
- **Chat:** also show whisper texts in Minecraft chat.
- **Connection:** what this server supports.
- **About:** version and keys.

## Messages, groups and emoji

Conversations with people and groups are listed together, most recent first, with unread badges. Each text shows **Sending…**, then **Sent**. If the server refuses it, it shows **Not sent** with **Retry** and **Delete**.

- **Text:** open a conversation, focus the message field (Enter), type, then Enter or **Send**.
- **Emoji:** the smiley in the message field opens 108 colour emoji. A message of one to three emoji is shown large.
- **Group chats:** **+ Group** → tick 1–9 people → optionally name it → **Create**. A group holds at most 10 people. **Members** lists everyone, **Add people** fills it up to 10, and **Leave group** asks first. Without the plugin, group texts reach the members who are online; members without the mod see them as `👥 Group: text`.
- **Photos and voice notes** (plugin servers): **Photo** opens the camera with a **World / Selfie** switch; **Voice note** records up to 20 seconds from your default microphone.

## Calls and FaceTime

- **Answering:** when a voice call rings, press **J** and then **Enter** to answer, because opening the phone puts the focus on Answer. Answer and Decline are also at the top of every app while it rings. A FaceTime invitation is always answered on the call screen itself (**Join video**), so a quick Enter can never turn your camera on.
- **During a call:** big labelled **Mute**, **Deafen**, **Speaker/Earpiece** and **End** buttons. Mute and deafen are Simple Voice Chat’s own switches and never end a call.
- **Group calls:** up to 10 people. Everyone online in the group rings for 30 seconds, and later arrivals can **Join call**. The grid shows who is connected, ringing or muted.
- **Notifications:** messages and calls play a short sound and show a card in the top left. The cards never show the text. A missed call leaves a card.
- **FaceTime** (plugin servers): 1280×720 at 30 frames per second with the bundled VP8 codec, or 640×360 compatibility video when a computer can’t run it. The camera only shares the world, never chat, the HUD or the phone screen.

## Announcements

On servers with the plugin, operators and players with `pocketphone.events` can open **Almanac → New post**, write a message (up to 160 bytes) and how long it **lasts in seconds** (5–86,400; empty means 60), then post it. It appears at once as a banner with a time bar and stays in the Almanac until it expires; players who join meanwhile still see it. The console can use `/phoneevent <seconds> <message>`. Without the plugin the Almanac shows the weather and explains that announcements need it.

## Rail Runner: Blue Hour Express

**↑** starts, jumps or continues, **↓** slides, **←/→** change tracks. Leaving the app, opening the tips or switching windows pauses the run; **↑** continues after a 3-2-1. Pickups (their name and effect pop up, and a timer shows while they last):

| Pickup | What it does |
| --- | --- |
| Magnet | Pulls in every coin for 10 s |
| Jetpack | Fly over the trains along a coin trail for 9 s, then land on clear track |
| Super Sneakers | Higher, longer jumps for 10 s |
| Hoverboard | Survives one crash (15 s) |
| Score ×2 | All points count double for 12 s |
| Mystery Box | A random power-up, a streak star or a purse of coins |
| Streak Star | Raises the streak multiplier (up to ×5) |

The game has its own sounds for coins, jumps, slides, crashes and power-ups. Set their volume with **Settings → Game**.

## Storage and building

With the plugin, Paper keeps 64 direct messages per phone (4,096 server-wide) and, separately, 64 messages per group per phone, so group traffic never pushes out direct messages. Photos and voice recordings are stored once and fetched only by participants. Without the plugin, Pocket Phone stores nothing on the server.

Build with JDK 21: `./gradlew build release` (Windows: `gradlew.bat build release`). The release task copies the remapped Fabric jar, the Paper plugin jar and this guide to `.kiro/artifacts/`. `client/design/` contains the generators for the artwork (`PearlArtwork.java`, `RunnerArtwork.java`, `EmojiAtlas.java`) and the sounds (`SoundDesign.py`).

## Credits

Emoji: Twemoji 15.1.0 graphics © Twitter, Inc. and other contributors ([github.com/jdecked/twemoji](https://github.com/jdecked/twemoji)), licensed [CC-BY 4.0](https://creativecommons.org/licenses/by/4.0/); resized and packed into an atlas. All sounds are original, synthesized for Pocket Phone. The HD video codec uses libvpx (BSD-style license). Notices ship in the mod under `META-INF/licenses/`.

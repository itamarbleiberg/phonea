# Pocket Phone 1.6.0 · Minecraft Java 1.21.11

A cosmetic phone for Fabric players. It renders in your hand without adding an inventory item. It texts other Pocket Phone users on any server. The optional Pocket Phone plugin adds calls, FaceTime, photos, voice notes, offline delivery and announcements on one server.

What's new in 1.6:
- **Search in Messages.** Type a name in **Search players** at the top of Messages to find people and groups.
- **Tilt the phone.** **Settings → Phone position** now tilts the phone you hold up, down, left and right, as well as moving and resizing it.
- **Rail Runner:** the screen no longer moves when you jump. A cop and his dog chase you from far behind: bump into the side of a train and they come close, bump again while they're close and you're caught.

New in 1.5:
- **Calls never use a voice chat group.** You hear the person you call wherever they are, and nobody else does. Calls need the Pocket Phone plugin on the server, which routes the call's voice privately through Simple Voice Chat.
- **Texts only go to players who have Pocket Phone.** Players without the mod no longer get your texts as whispers. Without the plugin, the first text to someone sends them one short check line, and that line is all a player without the mod ever sees (see [Texting without the plugin](#texting-without-the-plugin)).
- **Settings → Phone position** moves and resizes the phone you hold, anywhere on the screen. On the right half of the screen your right hand holds it.
- **Rail Runner keys** can be changed in Settings or in Minecraft's Controls menu.

## Install or upgrade

| Where | What to install |
| --- | --- |
| Each player | `pocketphone-fabric-1.21.11-1.6.0.jar` and [Fabric API 0.141.7+1.21.11](https://modrinth.com/mod/fabric-api/version/0.141.7+1.21.11) in the Fabric instance's `mods/` folder. Built with Fabric Loader 0.20.1 and Java 21. |
| Calls | The Pocket Phone plugin (below) and [Simple Voice Chat for Bukkit/Paper](https://modrinth.com/plugin/simple-voice-chat/version/bukkit-2.6.27) on the server, and [Simple Voice Chat for Fabric](https://modrinth.com/plugin/simple-voice-chat/version/fabric-1.21.11-2.6.27) on each caller's client (2.6.20 or newer; 2.6.27 is current). |
| Optional: one server's full phone | `pocketphone-paper-1.21.11-1.6.0.jar` in `plugins/` on Paper 1.21.11 with Java 21, next to Simple Voice Chat for Bukkit/Paper, which calls and voice notes need. Don't put the Fabric jar on Paper. |

**Upgrading from 1.5:** replace the mod. The 1.6 plugin is the 1.5 plugin with a new version number, so a server running 1.5 doesn't need to update.

**Upgrading from 1.4 or 1.3:** replace the mod and the plugin. Versions 1.3 to 1.6 all speak phone protocol 4, so a newer mod works with an older plugin and the other way round, and you can update the server later. The plugin uses the same database and `config.yml` as 1.4; no conversion runs. Coming from 1.3, it adds `plugins/PocketPhone/config.yml` with `require-mod: true`, which keeps 1.3's rule that only players with the mod can join. Stop the server and back up `plugins/PocketPhone/` before replacing the plugin.

**Mixed versions:**
- Without the plugin, a 1.5 or 1.6 phone can only text other 1.5 or 1.6 phones, because 1.4 phones don't answer the check. Texts from a 1.4 phone arrive as ordinary private messages in chat. A 1.4 phone that calls a 1.5 phone hears that it can't take calls.
- With a 1.3 or 1.4 plugin, the server doesn't tell phones who has Pocket Phone. The phone then treats every player it can see as a Pocket Phone user, as 1.4 did.

## Two ways the phone connects

The phone checks the server when you join. **Settings → Connection** says which one you have.

| | With the Pocket Phone plugin | Without it (any server) |
| --- | --- | --- |
| Texts and group chats | Stored by the server and delivered when people come online | Sent to Pocket Phone users who are **online**, up to 248 characters |
| Who you can text | Players the server lists as Pocket Phone users, and people you already talk to | Players whose phone answered the check, until one of you leaves |
| Emoji | Yes | Yes |
| Voice calls and group calls (up to 10) | Yes, private and without a voice chat group | No |
| FaceTime, photos, voice notes, announcements | Yes | No; the buttons say why |
| Other players see your phone | Yes | No |

## Texting without the plugin

A server without the plugin can't say who has the mod, so phones ask each other:
- The first time you text someone, your phone sends them one short private message: `📱 Pocket Phone check — you can ignore this. [pp1:check]`. Their phone answers within a moment and your text follows. While it waits, the text shows **Sending…**.
- A player without the mod sees only that line, never your text. If no answer comes within 7 seconds, Messages shows **No Pocket Phone** for them, marks the text **Not sent** and closes the text field.
- The phone checks the same player at most once every 10 minutes. **Check again** above the text field shows how long is left.
- Once someone's phone has answered, you can text them until one of you leaves the server. When they come back, the next text checks again.
- Messages lists online players nobody has checked yet under **Other players**. Groups can only include players whose phone has answered; tap a player in the group picker to check them.
- Your texts are real Minecraft private messages (`/msg`) between the two phones, so server staff and server logs can see them. Pocket Phone keeps them out of chat. **Settings → Also show texts in chat** also shows the texts you get in chat.
- Private messages that people type themselves (`/msg`) stay in chat and don't go into the phone.
- Your phone keeps the conversation history in `config/pocketphone/history/` on your own computer, as a plain, unencrypted file, separately for each server and account.
- The phone paces its messages so Minecraft's chat spam limit never kicks you, even during big group texts. The server must allow `/msg`; stricter anti-spam plugins may still slow it down.

## Servers with the plugin

- The plugin tells each phone which online players have Pocket Phone. Messages lists those players and the people you have already talked to.
- The plugin refuses texts, photos and voice notes to players who have never used Pocket Phone on the server, and won't add them to groups. The sender is told why.
- `plugins/PocketPhone/config.yml` has `require-mod: true`, so only players with the mod can join. Set `require-mod: false` and restart to let everyone join; players without the mod just can't be texted.
- Vanish plugins that hide players the normal Bukkit way (`hidePlayer`) work with the phone. A player hidden from you counts as offline: your texts wait for them. While you are hidden from someone, they show as **Unavailable** and you can't text them.

## Holding and driving the phone

- **J** opens or closes the phone. **K** switches between **held** and **centered**. Rebind them under **Options → Controls → Key Binds → Pocket Phone**.
- **Held** (the default): you hold the phone in the lower left of the screen, unless you moved it (see [Phone position](#phone-position)). The mouse turns your view and your movement keys keep working. Chat moves aside so you can still read it. Mouse buttons do nothing. Use the keyboard:
  - **Arrow keys** move the gold focus ring.
  - **Enter** opens or presses what is focused. On a text field it starts typing.
  - **Backspace** goes back, or Home.
  - **Escape** closes the phone; while typing, **Escape** or **Tab** stops typing first.
  - The **scroll wheel** scrolls the list you are in.
- **Centered**: the phone moves to the middle with a free mouse cursor. Click and scroll; drag the bottom handle up to go Home. Movement is blocked while centered and while typing.
- The bar at the bottom of the phone always shows which keys do what right now.
- The first time you open the phone, a short **How to use your phone** tour explains all of this. Open it again any time from **Settings → How to use your phone**.
- J and K type normally while you're typing a message.
- Simple Voice Chat's push-to-talk and its mute (**M**) and disable (**N**) keys work with the phone open, except while you type. The status bar's **microphone** and **headphones** switches mute and deafen Simple Voice Chat; red means off.

## Phone position

**Settings → Phone position** starts moving the phone you hold, on the screen itself:
- **Arrow keys** move it. Hold **Shift** for bigger steps.
- **+** and **−** (or the keypad's) make it bigger or smaller, from 60 % to 150 %.
- **R** puts it back in the automatic place.
- **T** switches the arrow keys to tilting: **↑** and **↓** tilt the top of the phone away from you or towards you, **←** and **→** turn its screen to face left or right, up to 30° each way (2.5° a press, 10° with **Shift**). While tilting, **R** makes it straight again. **T** goes back to moving.
- **Enter** saves the place, size and tilt. **Escape** cancels and puts it all back.

Move it onto the right half of the screen and your right hand holds it. Chat and the phone's notifications make room wherever it is. On a small window the phone may not fit at the size you chose; the card then says what **Enter** saves, and a bigger window shows it at that size. Other players always see the phone in your left hand, and they don't see the tilt. Near the edges of a small window the phone may not tilt as far as you ask; the card says so. With a shader pack (Iris) turned on, the phone is held straight; turn shaders off to tilt it.

## Settings

- **How to use your phone:** the tips tour.
- **Phone position:** move, resize and tilt the held phone (above).
- **Sounds:** a master switch and volumes for the ringtone, alerts, Rail Runner and key clicks. Minecraft's own Master and UI volume sliders apply too.
- **Wallpaper:** choose a PNG or JPEG (or drop one on the Home screen); reset to the built-in "Daybreak" picture. Your copy is saved at `config/pocketphone-wallpaper.png`.
- **Rail Runner keys:** the keys for moving left and right, jumping and sliding (below).
- **Chat:** on servers without the plugin, also show the texts you get in Minecraft chat.
- **Connection:** what this server supports.
- **About:** version and keys.

## Messages, groups and emoji

Conversations with people and groups are listed together, most recent first, with unread badges. Each text shows **Sending…**, then **Sent**. If it can't be delivered, it shows **Not sent** with **Retry** and **Delete**.

- **Search:** type in **Search players** at the top of Messages to find people and groups by name, including offline members of your groups. **Enter** or **↓** goes to the results; **×** or **Backspace** clears the search.
- **Text:** open a conversation, focus the message field (Enter), type, then Enter or **Send**.
- **Emoji:** the smiley in the message field opens 108 colour emoji. A message of one to three emoji is shown large.
- **Group chats:** **+ Group** → tick 1–9 people → optionally name it → **Create**. A group holds at most 10 people. **Members** lists everyone, **Add people** fills it up to 10, and **Leave group** asks first. Without the plugin, group texts reach the members who are online.
- **Photos and voice notes** (plugin servers): **Photo** opens the camera with a **World / Selfie** switch; **Voice note** records up to 20 seconds from your default microphone.

## Calls and FaceTime

Calls work on servers with the Pocket Phone plugin and Simple Voice Chat. Nobody joins a voice chat group: while you're in a call, the plugin sends your voice only to the others in the call, at full volume wherever they are, and players standing next to you don't hear it. Without the plugin, the call buttons explain that calls need it.

- **Answering:** when a voice call rings, press **J** and then **Enter** to answer, because opening the phone puts the focus on Answer. Answer and Decline are also at the top of every app while it rings. A FaceTime invitation is always answered on the call screen itself (**Join video**), so a quick Enter can never turn your camera on.
- **During a call:** big labelled **Mute**, **Deafen**, **Speaker/Earpiece** and **End** buttons. Mute and deafen are Simple Voice Chat's own switches and never end a call.
- **Group calls:** up to 10 people. Everyone online in the group rings for 30 seconds, and later arrivals can **Join call**. The grid shows who is connected, ringing or muted.
- **Notifications:** messages and calls play a short sound and show a card in the top left. The cards never show the text. A missed call leaves a card.
- **FaceTime:** 1280×720 at 30 frames per second with the bundled VP8 codec, or 640×360 compatibility video when a computer can't run it. The camera only shares the world, never chat, the HUD or the phone screen.

## Announcements

On servers with the plugin, operators and players with `pocketphone.events` can open **Almanac → New post**, write a message (up to 160 bytes) and how long it **lasts in seconds** (5–86,400; empty means 60), then post it. It appears at once as a banner with a time bar and stays in the Almanac until it expires; players who join meanwhile still see it. The console can use `/phoneevent <seconds> <message>`. Without the plugin the Almanac shows the weather and explains that announcements need it.

## Rail Runner: Blue Hour Express

By default **↑** starts, jumps or continues, **↓** slides, and **←/→** change tracks. The picture stays still when you jump. Leaving the app, opening the tips or switching windows pauses the run; jump continues after a 3-2-1.

**The cop and his dog** chase you from far behind, so you only see the top of his cap and the dog's ears at the bottom of the picture. At the start of a run they're close for a moment, then fall back.
- Change lanes into the side of a train and you stumble back instead of crashing. Your streak ends, the dog barks, and they come close for 6 seconds.
- Bump into a train again while they're close and you're caught, unless a hoverboard breaks instead.
- Running head-on into a train, barrier or signal still ends the run.
- When the run ends, the cop or the dog catches you, you flash red and fall over like in Minecraft, and Retry works as quickly as before.

**Changing the keys:** in **Settings → Rail Runner keys**, choose **Change** next to a control and press the new key or mouse button (**Escape** cancels). If another control had that key, the two swap. **Use the arrow keys** puts the defaults back. The same four keys are under **Options → Controls → Key Binds → Pocket Phone**. While Rail Runner is open, its keys only play the game and never walk your player. Enter, Backspace and Escape always work the phone, so they can't be chosen.

Pickups (their name and effect pop up, and a timer shows while they last):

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

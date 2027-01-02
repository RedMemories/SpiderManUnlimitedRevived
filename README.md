# Spider-Man Unlimited Revived

<p align="center">
  <a href="screenshots/main-menu.png"><img src="screenshots/main-menu.png" alt="Main menu" width="280"></a>
</p>

> Spider-Man is a trademark of Marvel. The Spider-Man Unlimited mobile game is by Gameloft. This is a non-commercial fan project, not affiliated with Marvel, Disney or Gameloft. The game and its servers were shut down years ago. This repo is my private archive, please don't share the release files.

## What I did

I didn't remake the game and I didn't touch the gameplay. The runs, the story, the Spider-Men and their ranks are exactly the ones from the last version, 4.6.0 from December 2018.

Spider-Man Unlimited was an always-online game: it downloaded its data at the first launch, logged you in, and asked Gameloft's servers for almost everything. Those servers are gone, so the game couldn't even start. On top of that, on today's Android it crashed most of the time while loading, and when it didn't, Spider-Man was a pink wireframe. That one wasn't a server problem: the engine stored distances between its memory blocks in 32 bits, and modern Android spreads memory much further apart. I gave the engine one contiguous memory area, like the phones of its time, and the crashes and the pink Spider-Man are gone.

Then I rebuilt, on the phone, the parts that used to live on the server:

- recruiting from portals, ranking up and refilling stamina work offline. Portals are cheaper than in 2018, and you don't get copies of a Spider-Man you've already maxed out
- every Spider-Man that you could only get from events is in a recruit portal now, so the whole collection is reachable
- daily challenges and the daily login bonus work again, and they renew every day
- everything is saved on the phone

<p align="center">
  <a href="screenshots/title.png"><img src="screenshots/title.png" alt="Title screen" width="240"></a>
  &nbsp;
  <a href="screenshots/run.png"><img src="screenshots/run.png" alt="Running" width="240"></a>
</p>

It also runs like a modern app: full screen on today's tall displays, edge to edge, and at 60 fps instead of the original 30.

The game is now fully offline, with no ads and no tracking, and it doesn't need any special permission. The buttons that sent you to services that don't exist anymore (Gameloft Connect, video ads, leaderboards, friends, customer care, privacy and terms pages) are gone. The old downloader is gone too: the game data is packed inside the APK, so there's nothing to download separately.

The real-money store still opens, but every ISO-8 pack is free: tap it and the crystals are yours. If you'd rather earn them, just play: the better you score in a run, the more ISO-8 you get. The first pack also unlocks the VIP portals, as the game always promised, and they cost ISO-8 too.

<p align="center">
  <a href="screenshots/store.png"><img src="screenshots/store.png" alt="ISO-8 store" width="240"></a>
  &nbsp;
  <a href="screenshots/vip-portals.png"><img src="screenshots/vip-portals.png" alt="VIP portals" width="240"></a>
</p>

When I publish a new version, a small notice appears on the main menu, and tapping it opens the release page. That check is the only thing the app does online, and only once a day.

## Events

The events came from Gameloft's servers too, so I rebuilt their calendar on the phone:

- **EVENTS menu:** 6 events at a time (New York 2099, Venom, Spider-Queen, Jennix, Hydro-Man, Vulture and more), new ones every 3 days, on the event missions of the original game
- **SPECIAL EVENT map:** a separate map with 13 missions, 3 special ones, its own story and bosses. It lasts 4 weeks, then starts again. There are two:
  - **Symbiote World**, with Venom, Carnage and Scream
  - **World 2099**, in three chapters of 16 missions, with Morlun, Daemos, Karn, Solus and Goblin 2099. The last version of the game had lost the goals of these missions: some come from the original texts and videos, the others are mine. The final rewards are the original ones

If you've just started the game, the SPECIAL EVENT button appears later, when the game unlocks it.

## Mods: your own skins, voices and characters

<p align="center">
  <a href="screenshots/mods.png"><img src="screenshots/mods.png" alt="Mods window" width="240"></a>
  &nbsp;
  <a href="screenshots/new-character.png"><img src="screenshots/new-character.png" alt="A new character" width="240"></a>
</p>

From version 2.2 you can change the game's suits and add new characters right from the app. Tap the **REVIVED** logo on the main menu, then **Mods (skins, voices and characters)**:

- **Install a mod:** tap **Add a mod**, choose a ZIP, a picture or a sound from your phone, then **Restart game**
- **Make a skin:** tap **Save a suit as a picture**, paint over it in any drawing app, then add it with **Add a mod**
- **Create a new character:** choose the Spider-Man to start from, write a name and pick the pictures. He joins your collection without replacing anyone. From version 2.4 a mod can also bring his own 3D model
- **Change a voice:** from version 2.5 any character can say your own lines: choose who, when, and the sounds
- **Share:** tap **Share** next to a character or a voice to save it as a ZIP for your friends

The original files never change, and you can turn each mod off when you like. New characters are also written in your save, so export it first: the app reminds you.

**[Full guide, with the format for mod makers →](MODS.md)**

## Save and options

Tap the **REVIVED** logo on the main menu to:

- **export** your save to a file and **import** it, for example on a new phone
- choose which special event map to play
- add [mods](#mods-your-own-skins-voices-and-characters)
- change a few options, like easier story goals or the original portal prices

Every release also has an optional **100% save** with everything unlocked. It replaces your progress, so export yours first.

## Install

1. Download the APK from **[Releases](https://github.com/RedMemories/SpiderManUnlimitedRevived/releases/latest)**: `SpiderManUnlimitedRevived.apk` if you don't have the game yet, `SpiderManUnlimitedRevived-update.apk` if you already have it
2. Install it
3. Open it. The first launch takes a few seconds to unpack the game, after that it starts right away

To update, install over the old version without uninstalling it: your progress is kept.

No PC, no extra downloads, no account.

## Requirements

- 64-bit Android phone with Android 10 or newer
- about 3 GB of free space

I play it on a Galaxy S26 Ultra with Android 17. If you play on a different phone, let me know how it runs.

## Credits

Revived by **RedMemories**

Thanks to Doug Lea for dlmalloc, the memory allocator that keeps the engine's memory in one place.

Original game by Gameloft.

## 🎮 What should I revive next?

Request a game or vote for the next one on **[redmemories.it](https://www.redmemories.it)**: the most voted games are the first ones I look at.

## ☕ Support my work

If you enjoy my projects and would like to support my work, you can send a tip in **USDC on the Polygon network**. Every project I create is and will always remain free, but any support is greatly appreciated and helps me keep working on new projects and improvements.

```
0x0e1C11ccA29E9D2AAa9384eE0d5464f4d079E61D
```

⚠️ Send only **USDC on Polygon** to this address: other tokens or networks could be lost.

Thank you for your support! ❤️

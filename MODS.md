# Mods: skins, voices and new characters

Everything is done in the app, on the phone: no PC, no modified APK, no game files to touch. You need **Revived 2.2** or newer. Mods with their own 3D models need **2.4**, and voices need **2.5**.

Tap the **REVIVED** logo on the main menu, then **Mods (skins, voices and characters)**.

- [Add a mod](#add-a-mod)
- [Make a skin](#make-a-skin)
- [Create a new character](#create-a-new-character)
- [Give a character a new voice](#give-a-character-a-new-voice)
- [Share what you made](#share-what-you-made)
- [Good to know](#good-to-know)
- [For mod makers: what goes in the ZIP](#for-mod-makers-what-goes-in-the-zip)
- [List of suits](#list-of-suits)

## Add a mod

1. Tap **Add a mod** and choose the file from your phone. It can be a **ZIP**, one or more **pictures** (PNG, JPG, WEBP, TGA) or one or more **sounds** (MP3, OGG, WAV, M4A and the other formats Android can play)
2. If a picture has a name the game doesn't know, Revived asks **who wears it**: choose the Spider-Man. For a sound it asks **who says it** and **when**
3. Tap **Restart game**

In the same window you can turn each mod on or off, or remove it with **✕**. If two mods change the same thing, the one added last wins.

## Make a skin

A skin changes the look of a Spider-Man who is already in the game. His name, abilities and rank stay the same.

1. Tap **Save a suit as a picture** and choose a Spider-Man: you get the original texture as a PNG. It looks like a flattened suit, with each part of the body in its own place
2. Paint over it in any drawing app. Keep every part where it is, and save it as PNG
3. Add it with **Add a mod**. If you kept the file name, Revived already knows where it goes

The size doesn't matter much: Revived resizes the picture to match the original. The limit is 8192 pixels per side and 64 MB per file.

## Create a new character

A new character is **added** to your collection and doesn't replace anyone. He has his own name, suit, card and story, while the body, moves and abilities are those of the Spider-Man you start from.

1. Paint the suit first, as explained in [Make a skin](#make-a-skin)
2. Tap **Create a new character**, choose the Spider-Man to start from and how rare the new one is
3. Write the name and, if you want, his first appearance and story
4. Choose the **suit picture** and, if you want, a **card picture**. A portrait picture works best, about 600 × 900: Revived puts it in the frame of that rarity. Without a card picture, he uses the card of the Spider-Man you started from
5. Tap **Create**, read the message, then **Add and restart**

He joins your collection at rank 1. His duplicates, to rank him up, come from **Recruit → Special**, in the portal with the name of his rarity: *Common*, *Uncommon*, *Rare*, *Epic*, *Legendary* and *Infinite* (the ones without a number), or *Garden of the Titans*.

## Give a character a new voice

Any Spider-Man can say your lines, including the characters you created. The others keep their own voice, even if they share it with him.

1. Tap **Give a character a new voice** and choose who it's for
2. Choose **when** he says it: when you pick him for the team, when he jumps, attacks, gets hurt, wins and so on
3. Choose one or more sounds. With more than one, the game picks a line at random and never says the same one twice in a row
4. Repeat for the other moments, then tap **Restart game**

Where you don't add anything, the original voice stays. If you'd rather not hear it at all, tap **Silence all the other original lines**.

Each sound can last up to 20 seconds and weigh up to 8 MB. Short lines work best: in a run there's always something happening. The volume follows the sound effects slider in the game's settings.

To remove the lines for a moment, tap that moment again, then **Remove them**. To remove the whole voice, tap **✕** next to it.

## Share what you made

- **A character:** tap **Share** next to his name to save him as a ZIP. Anyone with Revived 2.2 can add it with **Add a mod**
- **A voice:** tap **Share** next to it to save it as a ZIP. Anyone with Revived 2.5 can add it with **Add a mod**. If it's the voice of a character you created, sharing the character includes it
- **A skin:** just send the picture, with its original file name

## Good to know

- **Back up your save before adding a character.** New characters are also written in your save. Revived reminds you, and the **Back up first** button exports it for you
- **If you remove a character**, he leaves your collection and your team, and the rest of your progress stays. If you add the same ZIP again, you get his rank back
- **The original game files never change**: with all the mods off, the game is exactly as before
- **If a mod makes the game close twice in a row while it starts**, Revived turns all the mods off by itself, so you can remove the wrong one
- **Files the game can't use are skipped**, and Revived tells you why
- **Mods aren't part of the exported save.** On a new phone, add them again after importing the save. Characters get their rank back
- Mods only change the game on your phone. Add files only from people you trust

## For mod makers: what goes in the ZIP

### Replacing something in the game

Put the files in the ZIP with **the same name they have in the game**. Folders don't matter.

| What | File name | Notes |
|---|---|---|
| Suit | `SpidermanMorales_D.tga` | see the [list of suits](#list-of-suits). PNG, JPG and WEBP are fine too: `SpidermanMorales_D.png` |
| Normal map, specular, shadow ramp | `SpidermanMorales_N.tga`, `SpidermanMorales_S.tga`, `shadowRamp_….tga` | the name the game uses for that suit. PNG works too. See [the other textures](#the-other-textures-of-a-suit). Needs Revived 2.5 |
| Card | `Costume_Ultimate_R4.png` | the base name in the list. A portrait picture is put in the original frame, a square one replaces the whole card, frame included |
| Texts | `spiderman_text_en` | the whole text file of one language |
| Models and the rest | `mesh_*.bdae`, `suit_*.bdae`… | in the 64-bit format of the 4.6 game. Models from older 32-bit versions are skipped. Needs Revived 2.4 |
| Whole data files | `file000013.dat` | Revived takes only what's different from the original |

### The other textures of a suit

Besides the main picture (`_D`), a suit can have a normal map (`_N`, the relief), a specular map (`_S`, the shine) and a shadow ramp (`shadowRamp`, the colors of light and shadow).

- **With the name the game uses**, each one goes to its place by itself
- **With a name of your own**, end it with `_N` or `_S`, or start it with `shadowRamp`: `mysuit_D.png`, `mysuit_N.png`, `mysuit_S.png`, `shadowRamp_mysuit.png`. Revived asks who wears the suit only once
- **Some suits share a map with others.** If you add yours with a name of your own, only the suit you choose changes
- **If a model names a texture that the game doesn't have**, put that texture in the same ZIP. If it's missing, Revived tells you: without it, the suit can turn black

### Voices

A `voice` folder, with one folder for each character and the sounds inside:

```
voice/
  Costume_Agent_Anti_V_R5/
    attack_1.mp3
    attack_2.mp3
    hurt_1.ogg
    select.wav
    mute.txt
```

The folder is named after the suit in the [list](#list-of-suits), like `AGENT ANTI-VENOM`, or after one of its base names. The name of the file says when the line is played:

| File name | When |
|---|---|
| `select` | you choose him for the team, or tap him in My Team |
| `start` | he enters the action |
| `place` | he reaches a new place, like Oscorp |
| `jump` | he jumps |
| `attack` | he attacks |
| `combo` | he keeps a combo going |
| `closecall` | he dodges at the last moment |
| `hurt` | he gets hurt |
| `death` | he is defeated |
| `pickup` | he collects mission items |
| `win` | he wins or levels up |
| `lose` | he fails the mission |

Add a number for more than one line: `attack_1`, `attack_2`. An empty `mute.txt` silences all his other original lines. The names of the game's own events work too, like `EVO_ARRIVE_OSCORP.mp3`, if you want a line for just one of them.

### New characters

A ZIP with a `character.json` and the pictures next to it:

```json
{
  "name": "Green Hero",
  "base": "Costume_Agent_Anti_V_R5",
  "suit": "suit.png",
  "card": "card.png",
  "comic": "Revived #1",
  "bio": "Made right on the phone.",
  "id": "GREENHERO1"
}
```

| Field | | What it is |
|---|---|---|
| `name` | required | up to 40 characters |
| `base` | required | who he starts from: body, moves, abilities and rarity. Take it from the [list of suits](#list-of-suits) |
| `suit` | required | the suit picture, painted on the texture of `base` |
| `model` | optional | his own 3D model, like `mesh.bdae`, rigged on the skeleton of `base`. It must be in the 64-bit format of the 4.6 game. Textures it names that the game doesn't have are taken from the same folder, by file name. Needs Revived 2.4 |
| `normal` | optional | the normal map, painted on the one of `base`. Needs Revived 2.4 |
| `specular` | optional | the specular map, painted on the one of `base`. Needs Revived 2.5 |
| `ramp` | optional | the shadow ramp. Needs Revived 2.5 |
| `card` | optional | the card picture, better if portrait |
| `comic` | optional | first appearance, up to 60 characters |
| `bio` | optional | the story, up to 600 characters |
| `id` | optional | 4 to 16 letters and numbers, different for each character. Revived recognizes the character by this: don't change it when you update your mod, or players lose his rank |

To give him a voice, put a `voice` folder next to his `character.json`, with the sounds directly inside: `voice/attack_1.mp3`. The names are the same as in [Voices](#voices).

To put more characters in one ZIP, give each one his own folder with his `character.json` and pictures.

## List of suits

<details>
<summary>All 233 suits: texture and base names</summary>

The last part of the base name is the rarity: `C` Common, `UC` Uncommon, `R1` Rare, `R2` Epic, `R3` Legendary, `R4` Titan, `R5` Infinite.

| Spider-Man | Texture | Base names |
|---|---|---|
| 1602 SPIDER-MAN (NATIVE AMERICAN) | `Native_american_D.tga` | `Costume_Native_American_R4` |
| AGENT ANTI-VENOM | `Agent_Anti_Venom_D.tga` | `Costume_Agent_Anti_V_R5` |
| AGENT NINE | `Agent_nine_D.tga` | `Costume_Agent_Nine_R4` |
| AGENT VENOM | `Spiderman_AgentV_D.TGA` | `Costume_Agent_V_R4`, `Costume_Agent_V_R5` |
| AGENT VENOM (FLASH THOMPSON UNMASKED) | `FlashThompson_unmasked_D.tga` | `Costume_Agent_Venom_Unmasked_R3`, `Costume_Agent_Venom_Unmasked_R4` |
| AGONY | `Agony_D.tga` | `Costume_Agony_R3`, `Costume_Agony_R4` |
| AI APAEC | `AiApaec_D.tga` | `Costume_AiApaec_R4` |
| ALISTAIR SMYTHE | `Alistaire_Smythe_D.tga` | `Costume_Alister_Smythe_R4` |
| ALL-NEW AGENT VENOM | `All_new_agent_venom_D.tga` | `Costume_New_Agent_Venom_R4` |
| ALL-NEW SPIDER-MAN | `spiderman_newdesign_D.tga` | `Costume_New_Design_R3`, `Costume_New_Design_R4` |
| ALL-NEW SPIDER-MAN 2099 | `2099_New_D.tga` | `Costume_2099_new_R3`, `Costume_2099_new_R4` |
| ANA SORIA | `Adriana_Soria_D.tga` | `Costume_ANA_SORIA_R4` |
| Anansi the Spider God | `SpidermanGod_D.tga` | `Costume_Anansi_R1`, `Costume_Anansi_R3`, `Costume_Anansi_R4` |
| ANCIENT VENOM | `AncientVenom_D.tga` | `Costume_Ancient_Venom_R4` |
| ANNIE PARKER | `AnnieParker_D.tga` | `Costume_Annie_Parker_R3`, `Costume_Annie_Parker_R4` |
| ANTI-VENOM | `Anti_venom_D.tga` | `Costume_Anti_Venom_R2`, `Costume_Anti_Venom_R3`, `Costume_Anti_Venom_R4`, `Costume_Anti_Venom_R5` |
| ARACHNO-MAN | `ArachnoMan_D.tga` | `Costume_Arachno_R4` |
| Aracnido Jr. | `SpidermanMexican_D.tga` | `Costume_Aracnido_Jr_R2`, `Costume_Aracnido_Jr_R3`, `Costume_Aracnido_Jr_R4` |
| ARAÑA | `Arana_gymnast_D.tga` | `Costume_Arana_R4` |
| Assassin Spider-Man | `SpidermanMerc_D.tga` | `Costume_Assassin_R1`, `Costume_Assassin_R2`, `Costume_Assassin_R3`, `Costume_Assassin_R4` |
| BAAL | `Baal_D.tga` | `Costume_Baal_R4` |
| Battle-Damaged Spider-Man | `SpidermanBattleDamaged_D.tga` | `Costume_BattleDamaged_UC`, `Costume_BattleDamaged_R1`, `Costume_BattleDamaged_R2`, `Costume_BattleDamaged_R4` |
| BETTY BRANT (SPIDER-GIRL) | `BettyBrant_D.tga` | `Costume_Betty_Brant_R4` |
| Big Time Spider-Man (Sonic) | `SpidermanStealth_Red_D.tga` | `Costume_BigTime_Red_UC`, `Costume_BigTime_Red_R2`, `Costume_BigTime_Red_R4` |
| Big Time Spider-Man (Stealth) | `SpidermanStealth_D.tga` | `Costume_BigTime_Green_R2`, `Costume_BigTime_Green_R3`, `Costume_BigTime_Green_R4` |
| BLACK CAT | `BlackCat_D.tga` | `Costume_Black_Cat_R3`, `Costume_Black_Cat_R4`, `Costume_Black_Cat_R5` |
| BLACK CAT (INKLING) | `BlackCatVenom_D.tga` | `Costume_Black_Cat_Ink_R4` |
| BLACK SUIT KRAVEN | `Kraven_D.tga` | `Costume_Symbiote_Kraven_R4` |
| BLACK SUIT SPIDER-GIRL | `BlackSuit_SpiderGirl_D.tga` | `Costume_BlackSuit_SpiderGirl_R4` |
| Black Suit Spider-Man (2018) | `Symbiote_2018_D.tga` | `Costume_Symbiote_new_R4` |
| BLACK SUIT SWINEY-GIRL | `Black_Suit_Swiney_Girl_D.tga` | `Costume_Swiney_Girl_R4` |
| BLACK TARANTULA | `Black_Tarantula_D.tga` | `Costume_Black_Tarantula_R3`, `Costume_Black_Tarantula_R4` |
| Blood Spider | `SpidermanBlood_D.tga` | `Costume_Blood_R3` |
| BLOOD SPIDER (MODERN) | `MichaelBingham_D.tga` | `Costume_New_Blood_R4` |
| BOMBSHELL | `Lana_Baumgartner_D.tga` | `Costume_Lana_Baumgartner_R4` |
| Bullet Points Spider-Man | `SpidermanBulletPoints_D.tga` | `Costume_BulletPoints_R1`, `Costume_BulletPoints_R3`, `Costume_BulletPoints_R4` |
| Bulletproof Spider-Armor | `SpidermanNewArmor_D.TGA` | `Costume_New_Armor_UC`, `Costume_New_Armor_R1`, `Costume_New_Armor_R2`, `Costume_New_Armor_R3`, `Costume_New_Armor_R4` |
| BUZZ | `Buzz_D.tga` | `Costume_Buzz_R4` |
| Captain Spider | `Spiderman_Captain_D.tga` | `Costume_Captain_R3` |
| CARLIE COOPER (SPIDER ISLAND) | `CarlieSpiderIsland_D.tga` | `Costume_Carlie_R3`, `Costume_Carlie_R4` |
| CARNAGE | `Carnage_D.tga` | `Costume_Carnage_R2`, `Costume_Carnage_R3`, `Costume_Carnage_R4`, `Costume_Carnage_R5` |
| CARNAGE (VENOMVERSE) | `Venom_verse_carnage_D.tga` | `Costume_Carnage_Venomverse_R4` |
| Classic Spider-Woman | `SpiderWoman_D.tga` | `Costume_Woman_Classic_R1`, `Costume_Woman_Classic_R3` |
| Classic Superior Spider-Man | `SpidermanSuperiorB_D.tga` | `Costume_Superior_R1`, `Costume_Superior_R2`, `Costume_Superior_R3` |
| Clone Hunter Spider-Man | `SpidermanQuickChange_D.tga` | `Costume_Hunter_R3`, `Costume_Hunter_R4` |
| Cosmic Spider-Man | `SpidermanCosmic_D.tga` | `Costume_Cosmic_R1`, `Costume_Cosmic_R2`, `Costume_Cosmic_R3`, `Costume_Cosmic_R4` |
| Cyber Scarlet Spider | `Spiderman_ScarletJoe_D.tga` | `Costume_Evil_Scarlet_R3`, `Costume_Evil_Scarlet_R4` |
| Cyborg Spider-Man | `Spiderman_Cyborg_D.tga` | `Costume_Cyborg_R1`, `Costume_Cyborg_R3`, `Costume_Cyborg_R4` |
| DEAD AIM | `DeadAim_D.tga` | `Costume_Dead_Aim_R4` |
| DEATHSTORM | `GabrielGant_D.tga` | `Costume_Deathstorm_R4` |
| DEVIL SPIDER II | `DevilSpider_D.tga` | `Costume_DSpider_R3` |
| DORMAMMUVERSE SPIDER-MAN | `Dorma_D.tga` | `Costume_Dorma_R3` |
| Dr. Aikman Spider-Man | `Spiderman_Aikman_D.tga` | `Costume_Aikman_R2`, `Costume_Aikman_R3` |
| DUSK | `Black_Char_body.tga` | `Costume_Dusk_R3`, `Costume_Dusk_R4` |
| Earth X Spider-Man | `SpiderEarthX_D.tga` | `Costume_EarthX_R2`, `Costume_EarthX_R3`, `Costume_EarthX_R4` |
| Electro-Proof Spider-Man | `SpidermanElectroProof_D.tga` | `Costume_Electroproof_UC`, `Costume_Electroproof_R1`, `Costume_Electroproof_R2`, `Costume_Electroproof_R4` |
| Ends of the Earth Spider-Man | `SpidermanEOE_D.tga` | `Costume_EndsOfEarth_UC`, `Costume_EndsOfEarth_R1`, `Costume_EndsOfEarth_R2`, `Costume_EndsOfEarth_R4` |
| Exoskeleton Araña | `Arana_D.tga` | `Costume_Exo_Arana_R3`, `Costume_Exo_Arana_R4` |
| EZEKIEL | `Ezekiel_D.tga` | `Costume_Ezekiel_R4` |
| FATHER SPIDER | `FatherSpider_D.tga` | `Costume_Father_R4` |
| FEAR ITSELF SPIDER-MAN | `FearItself_D.tga` | `Costume_Fearitself_R4` |
| FLIPSIDE | `Flipside_D.tga` | `Costume_Flipside_R3`, `Costume_Flipside_R4` |
| Future Foundation Spider-Man | `SpidermanFan4_D.tga` | `Costume_FutureFoundation_C`, `Costume_FutureFoundation_R1`, `Costume_FutureFoundation_R2` |
| Ghost Spider | `SpidermanGhost_D.tga` | `Costume_Ghost_R1`, `Costume_Ghost_R3`, `Costume_Ghost_R4` |
| GUARDIAN (SPIDER-CLONE) | `Guardian_D.tga` | `Costume_Guardian_R4` |
| GWENOM | `Gwenom_D.tga` | `Costume_Gwenom_R4` |
| HAMMERHEAD (INKLING) | `hummerhead_D.tga` | `Costume_Hammerhead_R4` |
| HELIX (RAFAEL CARAGO) | `Rafael_Carago_D.tga` | `Costume_Rafael_Carago_R4` |
| HORNET | `SpidermanHornet_D.tga` | `Costume_Hornet_R3`, `Costume_Hornet_R4` |
| House of M Spider-Man | `SpidermanHouseM_D.tga` | `Costume_HouseOfM_C`, `Costume_HouseOfM_R1`, `Costume_HouseOfM_R2` |
| HUNTER ARAÑA (ANYA CORAZON) | `HunterArana_D.tga` | `Costume_Hunter_Arana_R4` |
| ICHOR | `Ichor_D.tga` | `Costume_Ichor_R4` |
| IGUANA | `Iguana_D.tga` | `Costume_Iguana_R4` |
| Iron Spider | `SpidermanIron_D.tga` | `Costume_Iron_UC`, `Costume_Iron_R1`, `Costume_Iron_R2`, `Costume_Iron_R3`, `Costume_Iron_R4` |
| IRON SPIDER (INFINITY WAR) | `IronSpiderNew_D.tga` | `Costume_InfinityWar_R4`, `Costume_InfinityWar_R5` |
| IRON SPIDER -- BATTLE MODE (INFINITY WAR) | `IronSpiderNewWithTentackles_D.tga` | `Costume_Combat_Mode_Iron_R4` |
| J. JONAH JAMESON | `Jonah_Mutant_D.tga` | `Costume_Jonah_Mutant_R3`, `Costume_Jonah_Mutant_R4` |
| JESSICA DREW | `Jessica_Drew_D.tga` | `Costume_Jessica_Drew_R4` |
| KNULL | `Knull_D.tga` | `Costume_Knull_R4` |
| KUNG FU SPIDER-MAN | `Kung_FU_D.tga` | `Costume_Kung_FU_R2` |
| Lady Spider | `SpidergirlSteamPunk_D.tga` | `Costume_Steampunk_R1`, `Costume_Steampunk_R2`, `Costume_Steampunk_R3`, `Costume_Steampunk_R4` |
| LASHER | `Lasher_D.tga` | `Costume_Lasher_R3`, `Costume_Lasher_R4` |
| LASHER (CELL-12) | `Lasher_Cell_D.tga` | `Costume_Lasher_Earth616_R4` |
| Last Stand Spider-Man | `SpidermanLastStand_D.tga` | `Costume_LastStand_UC`, `Costume_LastStand_R1`, `Costume_LastStand_R2` |
| LITTLE VENOM | `Small_ed_brook_D.tga` | `Costume_Edward_Brock_Earth71912_R5` |
| LIZARD-SPIDER | `lizard_D.tga` | `Costume_Lizard_R3`, `Costume_Lizard_R4` |
| MAC GARGAN (INKLING) | `Mac_Gargan_D.tga` | `Costume_Mac_gargan_R4` |
| MACE | `Mace_D.tga` | `Costume_Mace_R4` |
| MADAME WEB | `MadamWeb_D.tga` | `Costume_Madam_Web_R4` |
| MANGAVERSE BLACK CAT | `Mangaverse_Black_Cat_D.tga` | `Costume_Mangaverse_Black_Cat_R3`, `Costume_Mangaverse_Black_Cat_R4` |
| Mangaverse Spider-Man | `SpidermanManga_D.TGA` | `Costume_MangaVerse_C`, `Costume_MangaVerse_R1`, `Costume_MangaVerse_R2`, `Costume_MangaVerse_R4` |
| MANGAVERSE SPIDER-WOMAN | `MangaverseGirl_D.tga` | `Costume_Manga_Woman_R3`, `Costume_Manga_Woman_R4` |
| MANIA | `Mania_D.tga` | `Costume_Mania_R4` |
| MANIAC (LEE PRICE) | `Maniac_D.tga` | `Costume_Maniac_R4` |
| MARY JANE (IRON SPIDER) | `MJIron_D.tga` | `Costume_MJ_Iron_R3`, `Costume_MJ_Iron_R4` |
| MARY JANE (SPIDER ISLAND) | `MJ_Sexy_D.tga` | `Costume_MJ_Cover_R4` |
| MARY JANE IN A REGENT POWER SUIT | `MJ_Regent_Power_Suit_D.tga` | `Costume_MJ_Regent_R3` |
| MATTIE FRANKLIN (BATTLE COSTUME) | `Mattie_Franklin_5_D.tga` | `Costume_Mattie_Franklin_Battle_R4` |
| MATTIE FRANKLIN (BODY SUIT) | `Mattie_Franklin_Body_Suit_D.tga` | `Costume_Mattie_Body_Suit_R4` |
| MAYHEM | `Maniacal_Mayhem_D.tga` | `Costume_Maniacal_Mayhem_R3`, `Costume_Maniacal_Mayhem_R4` |
| MC2 SCARLET SPIDER (FELICITY HARDY) | `FelicityHardy_D.tga` | `Costume_MC2_Scarlet_R4` |
| MJ VENOM | `MJ_Venom_D.tga` | `Costume_MJ_Venom_R3`, `Costume_MJ_Venom_R4` |
| MORBIUS | `MichaelMorbius_D.tga` | `Costume_Morbius_R4` |
| NICK FURY | `NickFury_D.tga` | `Costume_Nick_Fury_R3`, `Costume_Nick_Fury_R4`, `Costume_Fury_R5` |
| NINJA SPIDER-MAN | `Spider_ninja_D.tga` | `Costume_Ninja_R4` |
| NUROTOX SPIDER-MAN | `Nurotox_D.tga` | `Costume_Nurotox_R4` |
| OCTO-SPIDEY | `The_Amazing_Octo_Spidey_D.tga` | `Costume_Octo_Spidey_R4` |
| PATIENT ZERO | `PeterParkerEarth11080_D.tga` | `Costume_Patient_Zero_R4` |
| PAYBACK | `Payback_D.tga` | `Costume_Payback_R4` |
| PETER PARKER | `PeterParker_D.tga` | `Costume_Parker_R4` |
| PETER PARKER (EARTH-62412) | `Earth62412_D.tga` | `Costume_62412_R4` |
| PETER PARKER -- CIVIL WAR (SECRET WARS) | `CivilWarPeterParker_D.tga` | `Costume_CivilWar_Parker_R4` |
| PHAGE | `Phage_D.tga` | `Costume_Phage_R3`, `Costume_Phage_R4` |
| POISON | `Poison_D.tga` | `Costume_Poison_R3`, `Costume_Poison_R4` |
| POISON DOCTOR OCTOPUS | `Poison_Doctor_Octopus_D.tga` | `Costume_Poison_Doc_R4` |
| POISON KRAVEN THE HUNTER | `Poison_Hunter_D.tga` | `Costume_Poison_Kraven_R4` |
| POISON RHINO | `PoisonRhino_D.tga` | `Costume_Poison_Rhino_R4` |
| POISON SPIDER-MAN | `PoisonSpiderMan_D.tga` | `Costume_Poison_Spider_R4` |
| PORK GRIND | `Pork_Grind_D.tga` | `Costume_Pork_Grind_R3` |
| Prodigy | `SpidermanProdigy_D.tga` | `Costume_Prodigy_R3`, `Costume_Prodigy_R4` |
| PROWLER | `Prowler_D.tga` | `Costume_Prowler_R3`, `Costume_Prowler_R4` |
| PROWLER (SPIDER-MEN) | `Aaron_Davis_D.tga` | `Costume_Aaron_Davis_R4` |
| QUEEN CAT | `Lily_Hollister_D.tga` | `Costume_Queen_Cat_R4` |
| RAPTOR | `damon_ryder_D.tga` | `Costume_Damon_Ryder_R4` |
| RAZE | `Raze_D.tga` | `Costume_Raze_R3`, `Costume_Raze_R4` |
| RED 9 | `Wallace_Jackson_D.tga` | `Costume_Wallace_Jackson_R4` |
| RED GOBLIN | `RedGoblin_D.tga` | `Costume_RedGoblin_R4`, `Costume_RedGoblin_R5` |
| RIOT | `Riot_D.tga` | `Costume_Riot_R3`, `Costume_Riot_R4` |
| Scarlet Spider (Ben Reilly) | `SpidermanScarlet_D.tga` | `Costume_Scarlet_UC`, `Costume_Scarlet_R1`, `Costume_Scarlet_R2`, `Costume_Scarlet_R4` |
| SCARLET SPIDER (FELICITY HARDY) | `ScarletGirl_D.tga` | `Costume_FH_Scarlet_R4` |
| Scarlet Spider (Spider_Scarlet_D) | `Spider_Scarlet_D.tga` | `Costume_Scarlet_Spider_R4` |
| Scarlet Spider (SpidermanScarletModern_D) | `SpidermanScarletModern_D.tga` | `Costume_ModernScarlet_R1`, `Costume_ModernScarlet_R2`, `Costume_ModernScarlet_R3`, `Costume_ModernScarlet_R4` |
| SCARLET SPIDER-HAM | `Scarlet_SpiderHam_D.tga` | `Costume_Scarlet_Spider_Ham_R3` |
| SCARLET SPIDER-HAM (BEN REILLY) | `Scarlet_SpiderHam_BenReilly_D.tga` | `Costume_Scarlet_Spider_Ham_Ben_R2` |
| SCORN | `Scorn_D.tga` | `Costume_Scorn_R4` |
| SCREAM | `Scream_D.tga` | `Costume_Scream_R3`, `Costume_Scream_R4`, `Costume_Scream_R5` |
| Secret War Spider-Man | `SpidermanSecretWar_D.tga` | `Costume_SecretWar_C`, `Costume_SecretWar_UC`, `Costume_SecretWar_R1`, `Costume_SecretWar_R2` |
| SHE-VENOM | `SheVenom_D.tga` | `Costume_She_Venom_R3`, `Costume_She_Venom_R4` |
| Silk (Cindy Moon) | `SpidergirlSilk_D.tga` | `Costume_Cindy_R2`, `Costume_Cindy_R3`, `Costume_Cindy_R4` |
| Silk (ModernSilk_D) | `ModernSilk_D.tga` | `Costume_Modern_Silk_R4` |
| Silk (SpidergirlSilk2_D) | `SpidergirlSilk2_D.tga` | `Costume_Silk_Suit_R1`, `Costume_Silk_Suit_R2`, `Costume_Silk_Suit_R3` |
| SILVER SABLE | `SilverSable_D.tga` | `Costume_Silver_Sable_R3`, `Costume_Silver_Sable_R4`, `Costume_Silver_Sable_R5` |
| SP//DR | `SPdr_D.tga` | `Costume_SPDR_R4` |
| SPACE SUIT SPIDER-MAN | `SpaceSuit_D.tga` | `Costume_Cosmic_Spidey_R3` |
| SPIDER (IZUMI) | `Izumi_D.tga` | `Costume_Spider_Izumi_R4` |
| SPIDER HERO (HOBIE BROWN) | `Hobie_D.tga` | `Costume_Spider_Hero_R4` |
| Spider-Armor | `SpidermanArmored_D.tga` | `Costume_Armor_UC`, `Costume_Armor_R1`, `Costume_Armor_R2`, `Costume_Armor_R4` |
| Spider-Ben | `SpidermanUncleB_D.tga` | `Costume_Uncle_Ben_R2`, `Costume_Uncle_Ben_R3`, `Costume_Uncle_Ben_R4` |
| SPIDER-CARNAGE | `Spider_Carnage_D.tga` | `Costume_Spider_Carnage_R4` |
| SPIDER-COWBOY | `SpiderCowboy_D.tga` | `Costume_Cowboy_R4` |
| SPIDER-DEMON | `SpiderDemon_D.tga` | `Costume_Spider_Demon_R4` |
| SPIDER-DOPPELGÄNGER | `Doppleganger_D.tga` | `Costume_Doppelganger_R4` |
| Spider-Girl | `Spidergirl_D.tga` | `Costume_Girl_UC`, `Costume_Girl_R1`, `Costume_Girl_R2` |
| Spider-Girl (Anya Corazon) | `SpidergirlAnya_D.tga` | `Costume_Girl_Anya_R1`, `Costume_Girl_Anya_R2`, `Costume_Girl_Anya_R3`, `Costume_Girl_Anya_R4` |
| SPIDER-GIRL (APRIL PARKER) | `Mayhem_D.tga` | `Costume_Mayhem_April_Parker_R4` |
| Spider-Girl (Ashley Barton) | `SpidergirlABarton_D.tga` | `Costume_Ashley_R2`, `Costume_Ashley_R3`, `Costume_Ashley_R4` |
| Spider-Gwen | `SpidermanGwen_D.tga` | `Costume_Gwen_R1`, `Costume_Gwen_R2`, `Costume_Gwen_R3`, `Costume_Gwen_R4` |
| SPIDER-GWEN (ERIN HASKO) | `SpiderGwen_Earth1036_D.tga` | `Costume_ERIN_HASKO_R4` |
| SPIDER-GWEN (GWEN STACY UNMASKED) | `GwenStacy_unmasked_D.tga` | `Costume_Gwen_Unmasked_R3`, `Costume_Gwen_Unmasked_R4` |
| SPIDER-HAM | `SpiderHam_D.tga` | `Costume_Spider_Ham_R3` |
| SPIDER-HAM (PETER PORKER UNMASKED) | `Peter_Porker_unmasked_D.tga` | `Costume_Spider_Ham_Unmasked_R3` |
| SPIDER-HAM 2099 | `SpiderHam2099_D.tga` | `Costume_Spider_Ham_2099_R3` |
| SPIDER-HERC | `Spider_Herc_D.tga` | `Costume_Spider_Herc_R3`, `Costume_Spider_Herc_R4` |
| SPIDER-JAMESON, THE SUPER ASTRONAUT | `SpiderJameson_D.tga` | `Costume_Jameson_R3`, `Costume_Jameson_R4` |
| Spider-Knight | `Knight_D.tga` | `Costume_Camelot_R1`, `Costume_Camelot_R2`, `Costume_Camelot_R3`, `Costume_Camelot_R4` |
| SPIDER-MA'AM | `Spidermaam_D.tga` | `Costume_Spider_Maam_R3` |
| Spider-Man | `SpidermanUltimate_D.tga` | `Costume_Amazing_C`, `Costume_Amazing_UC`, `Costume_Amazing_R1`, `Costume_Amazing_R2`, `Costume_Amazing_R3`, `Costume_Amazing_R4`, `Costume_Amazing_R5` |
| SPIDER-MAN (BEN REILLY UNMASKED) | `Ben_Reilly_unmasked_D.tga` | `Costume_BenReily_Unmasked_R3` |
| Spider-Man (Ben Reilly) | `SpidermanAston_D.tga` | `Costume_BenReily_UC`, `Costume_BenReily_R1`, `Costume_BenReily_R2` |
| SPIDER-MAN (HOMECOMING) | `SpiderManHomecoming_D.tga` | `Costume_Spiderman_Homecoming_R4`, `Costume_Spiderman_Homecoming_R5` |
| SPIDER-MAN (HOMEMADE SUIT) | `Hommade_D.tga` | `Costume_Spiderman_Homecoming_homemade_R4` |
| SPIDER-MAN (SURVEILLANCE SUIT) | `SurveillanceSuit_D.tga` | `Costume_Surveillance_R4` |
| SPIDER-MAN (WINTER OUTFIT) | `New_Year_Spiderman_D.tga` | `Costume_NYSpidey_R4` |
| Spider-Man 1602 | `Spiderman1602_D.TGA` | `Costume_1602_R1`, `Costume_1602_R3`, `Costume_1602_R4` |
| SPIDER-MAN 2020 | `Spiderman2020_D.tga` | `Costume_Spider_2020_R2` |
| Spider-Man 2099 | `Spiderman2099_D.tga` | `Costume_2099_R1`, `Costume_2099_R2`, `Costume_2099_R3`, `Costume_2099_R4` |
| Spider-Man 2211 | `Spiderman2211_D.tga` | `Costume_2211_R3` |
| Spider-Man Noir | `SpidermanNoir_D.tga` | `Costume_Noir_UC`, `Costume_Noir_R1`, `Costume_Noir_R2`, `Costume_Noir_R3`, `Costume_Noir_R4` |
| SPIDER-MAN NOIR (WEB WARRIORS) | `NoirNew_D.tga` | `Costume_New_Noir_R4` |
| SPIDER-MAN REIGN | `Who_D.tga` | `Costume_Spider_Reign_R4` |
| Spider-Man: India | `SpidermanInida_D.tga` | `Costume_India_R1`, `Costume_India_R3`, `Costume_India_R4` |
| Spider-Mech | `SpidermanMech_D.tga` | `Costume_Mech_R3`, `Costume_Mech_R4` |
| SPIDER-MJ | `SpiderMJ_D.tga` | `Costume_Spinneret_R4` |
| Spider-Punk | `SpidermanPunk_D.tga` | `Costume_Punk_R2`, `Costume_Punk_R3`, `Costume_Punk_R4` |
| SPIDER-PUNK (HOBART BROWN UNMASKED) | `HobartBrown_D.tga` | `Costume_Punk_Unmasked_R3` |
| Spider-UK | `SpidermanUK_D.tga` | `Costume_UK_R2`, `Costume_UK_R3`, `Costume_UK_R4` |
| SPIDER-VENOM | `SpiderVenom_D.tga` | `Costume_Spider_Venom_R3`, `Costume_Spider_Venom_R4` |
| Spider-Woman | `SpiderWomanNew_D.tga` | `Costume_Woman_Suit_R2`, `Costume_Woman_Suit_R3` |
| SPIDER-WOMAN (CHARLOTTE WITTER) | `CharlotteWitter_D.tga` | `Costume_Charlotte_Witter_R3`, `Costume_Charlotte_Witter_R4` |
| SPIDER-WOMAN (JULIA CARPENTER) | `Julia_Carpenter_D.tga` | `Costume_Julia_Cerpenter_R3`, `Costume_Julia_Cerpenter_R4` |
| SPIDER-WOMAN (MATTIE FRANKLIN) | `MattieFranklin_D.tga` | `Costume_Mattie_Franklin_R3`, `Costume_Mattie_Franklin_R4` |
| SPIDER-WOMAN (MAY PARKER UNMASKED) | `MayParker_unmasked_D.tga` | `Costume_May_Parker_Unmasked_R3`, `Costume_May_Parker_Unmasked_R4` |
| SPIDER-WOMAN (MAY PARKER) | `Mayday_D.tga` | `Costume_May_Parker_R2`, `Costume_May_Parker_R4` |
| Spider-X | `Spiderman_X_D.tga` | `Costume_Spiderx_R3`, `Costume_Spiderx_R4` |
| SPIDERS MAN | `SpidersMan_D.tga` | `Costume_Spiders_R3`, `Costume_Spiders_R4` |
| 'SPINNER | `Spider_spiner_D.tga` | `Costume_Spinner_R4` |
| SPYDER-MAN (ARMOR WARS) | `Peter_Urich_D.tga` | `Costume_Peter_Urich_R4` |
| STARVED VENOM | `EdwardBrock_Earth11080_D.tga` | `Costume_Venom_Klyntar_R4` |
| Steel Spider | `SpidermanSteel_D.tga` | `Costume_Steel_R3`, `Costume_Steel_R4` |
| SUPERIOR CARNAGE | `SuperiorCarnage_D.tga` | `Costume_Superior_Carnage_R4` |
| SUPERIOR OCTOPUS | `Octavius_D.tga` | `Costume_Octavius_R4` |
| Superior Spider-Man | `SpidermanSuperior_D.tga` | `Costume_New_Superior_R2`, `Costume_New_Superior_R3`, `Costume_Superior_R4` |
| Superior Venom | `SpidermanSupVenom_D.tga` | `Costume_Superior_Venom_R2`, `Costume_Superior_Venom_R3`, `Costume_Superior_Venom_R4` |
| SWIFT-1 | `Swift_D.tga` | `Costume_Swift_R4` |
| Symbiote Spider-Man | `SpidermanSymbiote_D.tga` | `Costume_Symbiote_R3`, `Costume_Symbiote_R4` |
| Tarantula | `Spiderman_Tarantula_D.tga` | `Costume_Tarantula_R2`, `Costume_Tarantula_R3`, `Costume_Tarantula_R4` |
| THE AMAZING SPIDER | `The_Amazing_Spider_D.tga` | `Costume_Amazing_Spider_R4` |
| THE ANSWER | `AaronNicholson_D.tga` | `Costume_Aaron_R4` |
| The Bombastic Bag-Man | `SpidermanBagHead_D.tga` | `Costume_BagHead_C`, `Costume_BagHead_R1`, `Costume_BagHead_R2`, `Costume_BagHead_R3`, `Costume_BagHead_R4` |
| THE GOBLIN | `GoblinSpider_D.tga` | `Costume_The_Goblin_R4` |
| The Masked Marvel | `SpidermanMmarvel_D.tga` | `Costume_Masked_Marvel_R3` |
| THE OTHER | `other_d.tga` | `Costume_Other_R4` |
| THE SIX-ARMED SPIDER-MAN | `SixArmed_SpiderMan_D.tga` | `Costume_Six_Armed_R4` |
| THE SPIDER (PETER PARKER) | `The_Spider_Peter_Parker_D.tga` | `Costume_The_Spider_R4` |
| TIME-SLIP SPIDER-MAN | `Timesleep_D.tga` | `Costume_Time_Slip_R4` |
| TOXIN | `Toxin_D.tga` | `Costume_Toxin_R2`, `Costume_Toxin_R3`, `Costume_Toxin_R4` |
| TOXIN (EDDIE BROCK) | `Enraged_Toxin_D.tga` | `Costume_Enraged_Toxin_R3`, `Costume_Enraged_Toxin_R4` |
| Ultimate Black Widow (Jessica Drew) | `SpidergirlBlackWidow_D.tga` | `Costume_Widow_R2`, `Costume_Widow_R3` |
| ULTIMATE CARNAGE | `CarnageUltimate_D.tga` | `Costume_ULTIMATE_CARNAGE_R4` |
| ULTIMATE SPIDER-HAM | `Ultimate_SpiderHam_D.tga` | `Costume_Ultimate_Spider_Ham_R3` |
| Ultimate Spider-Man (Miles Morales Unmasked) | `MilesMoralesDemasked_D.tga` | `Costume_Ultimate_Unmasked_R4` |
| Ultimate Spider-Man (Miles Morales) | `SpidermanMorales_D.tga` | `Costume_Ultimate_R1`, `Costume_Ultimate_R2`, `Costume_Ultimate_R3`, `Costume_Ultimate_R4` |
| Ultimate Spider-Woman (Jessica Drew) | `SpidergirlUltimateDrew_D.tga` | `Costume_Clone_Drew_R2`, `Costume_Clone_Drew_R3` |
| UNMASKED IRON SPIDER (INFINITY WAR) | `IronSpiderUnmasked_D.tga` | `Costume_Unmasked_Iron_R4` |
| VENOM | `Venom_D.tga` | `Costume_Venom_R2`, `Costume_Venom_R3`, `Costume_Venom_R4`, `Costume_Venom_R5` |
| VENOM (MAY PARKER) | `VenomX_D.tga` | `Costume_Venom_X_R3`, `Costume_Venom_X_R4` |
| VENOM (SECRET WARS) | `Edward_Brock_D.tga` | `Costume_Edward_Brock_R4` |
| VENOM 2099 | `Venom_2099_D.tga` | `Costume_Venom_2099_R2`, `Costume_Venom_2099_R3`, `Costume_Venom_2099_R4` |
| VENOM ANGELO FORTUNATO | `Angelo_Fortunato_D.tga` | `Costume_Venom_Angelo_R4` |
| VENOM ZOMBIE | `VenomZombie_D.tga` | `Costume_Venom_Zombie_R4` |
| WEBSLINGER | `WebSlinger_D.tga` | `Costume_WebSlinger_R4` |
| WEREWOLF SPIDER-MAN | `Werewolf_D.tga` | `Costume_Werewolf_R4` |
| WRAITH | `Wraith_D.tga` | `Costume_Wraith_R3` |

</details>

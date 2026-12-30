<p align="center"><img src="img/banner-en.webp" alt="Raidborn: records your Tarkov raids and leaves the clips ready" width="100%"></p>

<p align="center">
  <a href="https://github.com/FCollante/raidborn-descargas/releases/latest/download/Raidborn-Setup.exe"><img src="img/boton-en.png" alt="Download for Windows" width="280"></a>
</p>

<p align="center">Windows 10 and 11 · Free · In English and Spanish · <a href="README.md">Léelo en español</a></p>

<p align="center"><img src="img/lamina-clips-en.webp" alt="Play. The clips show up on their own: of the players and bosses you kill, of every F8 mark and of the ending" width="100%"></p>

Open Raidborn once and it stays next to the Windows clock. When a raid starts, it records. When you are back in the menu, it leaves you the full raid and its clips.

While you play it only records, using your graphics card. Everything else happens afterwards.

The game, Discord and your mic are kept apart: you can mute any of them when you watch a clip and when you send it. If you stop recording by accident, one button picks it up again.

<p align="center"><img src="img/lamina-mandar-en.webp" alt="One button and it’s on Discord. Or vertical, for TikTok and Shorts" width="100%"></p>

The clip stays under 20 MB and gets copied: paste it in the chat with **Ctrl + V**. And your best firefights of the week come together in a single video.

<p align="center"><img src="img/lamina-objetos-en.webp" alt="A market like the game’s: the list of what you still need and the LEDX sheet, at 578,000 roubles" width="100%"></p>

The current price, whether to keep it, who pays you the most and which maps to look on.

<p align="center"><img src="img/lamina-mapas-en.webp" alt="Explore the map before you go in: Shoreline with your quests, extracts, locked doors and valuable loot" width="100%"></p>

Zoom in, switch on what you want to see (extracts, bosses, keys, crates, loot) and search for anything. And in a raid it shows where you are whenever you open your inventory: you set it up once in Tarkov's controls. The quests you take and hand in are ticked off for you, separately for your seasonal, main and PvE characters.

If you play with friends, you share the map: the Group button at the top creates a group; send them the code and everyone sees where the others are, the plan you draw and the enemies you mark.

<p align="center"><img src="img/lamina-armas-en.webp" alt="Several builds per weapon, and what each is for: six M4A1 builds with recoil, ergonomics and price" width="100%"></p>

The ones tested on video link to the video.

<p align="center"><img src="img/lamina-kappa-en.webp" alt="What you still need for Kappa: tick off the items you have stashed" width="49%">
<img src="img/lamina-numeros-en.webp" alt="Your numbers and your week: raids, time in raid, firefights and shots" width="49%"></p>

<p align="center"><img src="img/vision-en.webp" alt="The app’s cover with night vision on" width="100%"></p>

<p align="center"><sub>The N key turns night vision on. It does nothing useful, but it looks amazing.</sub></p>

## Is it safe for my account?

Raidborn only looks at the game from the outside:

- it reads the log files Tarkov writes to your disk;
- it records the game's window and sound through Windows, like any other recorder;
- in the menu, it looks at that same window to learn your level, the in-game time, which quests each trader shows you and how your hideout is going. It does not save those images;
- it reads two Tarkov settings, without changing them: the key that opens your inventory and your screen mode;
- afterwards, it reads who you killed from the end screens that were recorded;
- it gets your position from the names of the screenshots you take with the game's own key. It never opens those images, and it only deletes them if you ask for it in Settings, so they don't pile up.

It does not open the game's process, read its memory, inject anything or send it any keys.

Over the game it can only show two windows of its own, and they come turned off: the panel that appears when you open your inventory, and a two-second sign when you mark a clip, which turns on along with the panel.

Battlestate has not approved or reviewed this app, so nobody can promise you more than that.

Your raids and clips are not uploaded: they stay in your `Videos/Raidborn` folder. The app goes online to download the guide's data and maps (tarkov.dev and Steam) and to check GitHub for new versions.

If you join a group, it also sends your name while the window is open (so your friends can see you're around), your position only during a raid, what you draw and, if you take two screenshots in a row, which way you were looking: that is the "saw someone that way" signal, and you can turn it off in Settings. It is encrypted with the group's code, so only the people who have it can read it, and it is deleted from the server after 3 hours. Without a group it sends nothing.

## Install

1. Download [Raidborn-Setup.exe](https://github.com/FCollante/raidborn-descargas/releases/latest/download/Raidborn-Setup.exe) and open it. It installs by itself and opens the app.
2. Windows may say "Windows protected your PC", because the installer has no paid certificate. Choose **More info** and then **Run anyway**.
3. In Tarkov, use the **Borderless** screen mode.

New versions install themselves when they won't get in your way, never during a raid, and if the app is open it tells you on Home. If you would rather press a button, you can change that in Settings.

## What is not perfect yet

- It finds firefights by sound and kills from the list at the end. If it can't make sense of that list, it keeps a clip of every firefight. Reading kills is new too.
- Your position on the map doesn't follow you by itself: it updates with every in-game screenshot. This is new and still being tested.
- The map shared with friends is new too, and so are the 3D maps.
- This is an early version and still needs testing in more raids and on more PCs. If something breaks, [tell us here](https://github.com/FCollante/raidborn-descargas/issues).

## Credits

- Quests, items, weapons and prices: [tarkov.dev](https://tarkov.dev)
- Maps: Shebuka and the [tarkov.dev](https://github.com/the-hideout/tarkov-dev-svg-maps) community, [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/). The photos from above are loaded from tarkov.dev
- Builds: the Tarkov Gun Builds channel, with a link to each video
- Cover photos, public domain: Cpl. Kevin Jones (U.S. Marine Corps), Sgt. Charles Probst (U.S. Army) and "Iraq-dusk", on Wikimedia Commons. Their appearance does not imply endorsement by the U.S. Department of Defense.
- Goggle sound: CC0 recordings by Joao_Janz, Puerta118m, rylandbrooks, alisonmartinez and Nightflame, on Freesound
- Typeface: [Manrope](https://github.com/sharanda/manrope), SIL Open Font License
- Video: includes [FFmpeg](https://ffmpeg.org) 9.0.2, built by [gyan.dev](https://www.gyan.dev/ffmpeg/builds/), under the [GPL v3](https://www.gnu.org/licenses/gpl-3.0.html). It is a separate, unmodified program; its [source code](https://ffmpeg.org/download.html) is public.

Escape from Tarkov is a trademark of Battlestate Games. Raidborn is a personal project and is not affiliated with them.

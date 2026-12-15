<p align="center"><img src="img/banner-en.webp" alt="Raidborn: records your Tarkov raids and leaves the clips ready" width="100%"></p>

<p align="center">
  <a href="https://github.com/FCollante/raidborn-descargas/releases/latest/download/Raidborn-Setup.exe"><img src="img/boton-en.png" alt="Download for Windows" width="280"></a>
</p>

<p align="center">Windows 10 and 11 · Free · In English and Spanish · <a href="README.md">Léelo en español</a></p>

<p align="center"><img src="img/lamina-clips-en.webp" alt="Play. The clips show up on their own: one per firefight, one per F8 mark and one of the ending" width="100%"></p>

Open Raidborn once and it stays next to the Windows clock. When a raid starts, it records. When you are back in the menu, it leaves you the full raid and its clips.

While you play it only records, using your graphics card. Everything else happens afterwards.

<p align="center"><img src="img/lamina-mandar-en.webp" alt="One button and it’s on Discord. Or vertical, for TikTok and Shorts" width="100%"></p>

The clip stays under 20 MB and gets copied: paste it in the chat with **Ctrl + V**. And your best firefights of the week come together in a single video.

<p align="center"><img src="img/lamina-objetos-en.webp" alt="What every item is worth now, and whether to keep it. The LEDX, at 578,000 roubles on the flea market" width="100%"></p>

The in-game flea market price, who pays you the most and which quests want it.

<p align="center"><img src="img/lamina-mapas-en.webp" alt="What to do on every map, before you go in: your quests on Shoreline, numbered on the map, with the extracts" width="100%"></p>

It ticks off the quests you take and hand in, separately for your seasonal, main and PvE characters. Extracts, bosses and keys are there too.

<p align="center"><img src="img/lamina-armas-en.webp" alt="Several builds per weapon, and what each is for: six M4A1 builds with recoil, ergonomics and price" width="100%"></p>

The ones tested on video link to the video.

<p align="center"><img src="img/lamina-kappa-en.webp" alt="What you still need for Kappa: tick off the items you have stashed" width="49%">
<img src="img/lamina-numeros-en.webp" alt="Your numbers and your week: raids, time in raid, firefights and shots" width="49%"></p>

<p align="center"><img src="img/vision-en.webp" alt="The app’s cover with night vision on" width="100%"></p>

<p align="center"><sub>The N key turns night vision on. It does nothing useful, but it looks amazing.</sub></p>

## Is it safe for my account?

Raidborn only looks at the game from the outside:

- it reads the log files Tarkov writes to your disk;
- it records the game's window and sound through Windows, like any other recorder.

It does not open the game's process, read its memory, inject anything, draw over it or send it any keys. Battlestate has not approved or reviewed this app, so nobody can promise you more than that.

It does not upload anything of yours either. Raids stay in your `Videos/Raidborn` folder. It only goes online to download the guide's data (tarkov.dev and Steam) and to check GitHub for new versions.

## Install

1. Download [Raidborn-Setup.exe](https://github.com/FCollante/raidborn-descargas/releases/latest/download/Raidborn-Setup.exe) and open it. It installs by itself and opens the app.
2. Windows may say "Windows protected your PC", because the installer has no paid certificate. Choose **More info** and then **Run anyway**.
3. In Tarkov, use the **Borderless** screen mode.

New versions show up inside the app and install with one button, never during a raid.

## What is not perfect yet

- It finds firefights by sound, so it may cut too many or too few clips. You can set how many shots it takes in Settings.
- It knows there were shots, not whether you got the kill.
- This is an early version and still needs testing in more raids and on more PCs. If something breaks, [tell us here](https://github.com/FCollante/raidborn-descargas/issues).

## Credits

- Quests, items, weapons and prices: [tarkov.dev](https://tarkov.dev)
- Maps: Shebuka and the [tarkov.dev](https://github.com/the-hideout/tarkov-dev-svg-maps) community, [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/)
- Builds: the Tarkov Gun Builds channel, with a link to each video
- Cover photos, public domain: Cpl. Kevin Jones (U.S. Marine Corps), Sgt. Charles Probst (U.S. Army) and "Iraq-dusk", on Wikimedia Commons. Their appearance does not imply endorsement by the U.S. Department of Defense.
- Goggle sound: CC0 recordings by Joao_Janz, Puerta118m, rylandbrooks, alisonmartinez and Nightflame, on Freesound
- Typeface: [Manrope](https://github.com/sharanda/manrope), SIL Open Font License
- Video: includes [FFmpeg](https://ffmpeg.org) 9.0.2, built by [gyan.dev](https://www.gyan.dev/ffmpeg/builds/), under the [GPL v3](https://www.gnu.org/licenses/gpl-3.0.html). It is a separate, unmodified program; its [source code](https://ffmpeg.org/download.html) is public.

Escape from Tarkov is a trademark of Battlestate Games. Raidborn is a personal project and is not affiliated with them.

![Need for Speed: Most Wanted for PS Vita](assets/header.jpg)

# Need for Speed: Most Wanted for PS Vita

An unofficial port of *Need for Speed: Most Wanted* (PS2, Black Edition, SLUS-21351) to the PS Vita.

> **This project does not include any game data.** You need your own legal copy of the game. The steps below read your disc and prepare the files for the Vita.

## Reporting issues

Found a bug or a crash? Please open an issue in the [Issues](../../issues) tab of this repository. Include:

- Your Vita's firmware version and the release you installed.
- What you were doing when the problem happened, and whether it happens again.
- The log file `ux0:data/nfsmw/nfsmw.log`, if the game wrote one.
- After a crash, the newest `psp2core-*.psp2dmp` file in `ux0:data/`. If the game freezes, hold **L + R + Select** for 3 seconds: it closes and writes that file.

Check the status spreadsheet first: a known problem may already be listed there.

## What you need

| Item | Why |
| --- | --- |
| A PS Vita with homebrew enabled | To run the game. |
| Your copy of *Need for Speed: Most Wanted* Black Edition for PS2 (SLUS-21351), disc or ISO | The game data comes from it. |
| A computer with Python 3 | To run the data script. Windows, macOS or Linux. |
| ffmpeg (optional) | To prepare the movies. Without it the game runs without movies. |
| About 2 GB free on the computer and on the Vita | The game data is about 1.3 GB and the converted movies about 0.2 GB. |

## Why a script is needed

The PS2 disc does not store file names. The game finds each file by a number computed from its name. The Vita port reads normal files, so the script reads that index and writes each file under its real name. It also converts the movies, because the Vita only plays them in MP4 format.

The script does not download anything, does not change your disc, and writes only into the folder you choose.

## Installation

1. **Install the game** on the Vita: download `nfsmw.vpk` from the [Releases](../../releases) page and install it with VitaShell.
2. **Get the disc contents** on your computer. Extract the ISO with any tool (for example 7-Zip), or copy the disc's files. The folder must contain `SYSTEM.CNF` and the `NFS` folder.
3. **Install ffmpeg** (optional, for the movies). Check that it works by running `ffmpeg -version` in a terminal.
4. **Download this repository** and run the script from its folder:

   ```bash
   python3 scripts/extract-game-data.py "path/to/disc-folder" "path/to/game-data"
   ```

   On Windows, use `python` instead of `python3`.

   The script first copies the game files, then converts the movies one by one, showing its progress. The movies are the slow part: leave it running until it prints `Done`.

5. **Copy the contents of `game-data`** (the folders and files inside it, not the folder itself) to `ux0:data/nfsmw/` on the Vita. Create the `nfsmw` folder inside `data` if it does not exist.
6. **Start the game** from the LiveArea.

### Script options

| Command | What it does |
| --- | --- |
| `python3 scripts/extract-game-data.py DISC OUT` | Copies the game files and converts the movies. Needs ffmpeg for the movies. |
| `python3 scripts/extract-game-data.py DISC OUT --no-movies` | Copies the game files only. No ffmpeg needed. |

Running the script again is safe: it skips the files already in `OUT`, so you can run it again after installing ffmpeg to add the movies.

### Voices in other languages (optional)

The texts of ten languages come with the Black Edition: pick one in **Options > Gameplay > Language**. The voices on that disc are English only. For dubbed police radio, phone calls and story movies, run the script a second time with a European PS2 disc, into the same `OUT` folder:

| European disc | Voices it adds |
| --- | --- |
| SLES-53559 | Italian, Spanish |
| SLES-53558, SLES-53857 (Black Edition) | French, German |

It copies only the dubbed files (about 250 MB per language with the movies). Copy them to `ux0:data/nfsmw/` like the rest. A language without its voices plays the English ones. Dutch, Swedish, Danish, Finnish and Polish were never dubbed.

### Updating from an earlier version

Some versions need game files that earlier versions of the script did not copy. To update:

1. Download the latest `scripts/extract-game-data.py`.
2. Run it again with the same `OUT` folder. It only copies what is missing, so it takes a few seconds.
3. Copy the new files to `ux0:data/nfsmw/`. The release notes list them; for 1.2.0 they are `SOUND/SPEECH/COPSPEECH_EN.IDX` and `SOUND/STREAMS/NISAUDIO.IDX`.
4. Install the new `nfsmw.vpk`.

## Video settings

Open **Options > Video** from the main menu or the pause menu. Settings are split across two pages (**More Options**) and saved to `ux0:data/nfsmw/config.ini` when you leave the screen.

| Setting | Values | Default | What it does |
| --- | --- | --- | --- |
| Resolution | 480x272, 640x368, 720x408, 960x544 | 640x368 | The size the game draws at. The Vita scales it to the screen in hardware at no cost. Applies after a restart. |
| Widescreen | On, Off | On | On: 4:3 menus with a 16:9 HUD and wider view. Off: stretched 16:9 look (1.5.0). |
| Frame Rate | 30, 60 | 30 | The frame rate limit. Applies at once. |
| Anti-Aliasing | Off, 2x, 4x | Off | MSAA on the display target (note: post-processing filters use an intermediate buffer). Applies after a restart. |
| Texture Filter | Bilinear, Mipmaps | Bilinear | Trilinear mipmaps reduce distance texture shimmer. |
| Level of Detail | Normal, High | Normal | Keeps detailed car and scenery models visible from further away. |
| Car Reflections | Off, Static, Dynamic, Dynamic HQ | Static | Reflection map mode on cars; Dynamic HQ doubles dynamic resolution. |
| Car Paint | Shader, Classic | Shader | Dual-lobe metallic + clearcoat shader shading or classic PS2 approximation. |
| Car Interior | On, Off | Off | Shows the seats and dashboard of your own car while driving. The PS2 game only has them in the menus and draws a black interior on the road, so the windows look dark. Applies the next time the car loads (leaving the safe house or starting a race). |
| Car Shadows | On, Off | On | Projected shadows underneath cars. |
| Skid Marks | On, Off | On | Tire skid marks on the road. |
| MW Color Filter | On, Off | On | The yellow *Most Wanted* look of the PS2 game. Applies at once. |
| Speed Blur | On, Off | Off | Full-screen radial motion blur at high speed. |
| Car Light Glow | On, Off | Off | Draws headlights and brake lights at full brightness. Applies at once. |

**Resolution.** 960x544 is the screen's native resolution and the sharpest, but the hardest on the GPU, which limits the 3D scene. 720x408 and 640x368 are in between. 480x272 is the fastest but looks blurry. The menu shows *(restart)* until you restart the game.

**Frame Rate.** At 30 the game shows a new frame every second screen refresh, at 60 on every refresh. 60 is not guaranteed: a frame that takes longer than 16.6 ms is shown late, so the pace is less even. 30 is steady and uses less battery.

**MW Color Filter.** The tint, bloom and brightness curves of the PS2 game's visual treatment, drawn over the 3D view. Turning it off gives neutral colors without the yellow haze, and saves up to about 3 ms a frame: the game then skips that whole pass unless motion blur needs it.

**Car Light Glow.** With it on, headlight and brake light textures are drawn without shading, so a lit brake light looks lit even when the car is in shadow. With it off they are shaded like the rest of the car and look dimmer. It costs no performance.

### Overclocking

The game raises the CPU to 444 MHz, the Vita's standard maximum. The frame rate depends a lot on the CPU: an overclocking plugin that runs it at 500 MHz gives noticeably smoother races (in one race, 20-26 FPS at 500 MHz against 15-21 FPS at 444 MHz).

**Overclocking drains the battery faster and makes the Vita run warmer.** It is optional and at your own risk. It does not fix crashes or freezes, so please report those as usual.

## Stick sensitivity

**Options > Gameplay > Stick Sensitivity**, from the main menu or the pause menu, sets how far the left stick steers for the same push, from 1 to 10. It works with the game's layout and with your own (Options > Controls), and applies at once. The game saves it to `config.ini` as `steer_sensitivity`.

- **5** (the default) is the PS2 game's response.
- **Below 5** the car steers less for the same push, for finer control near the center, and the stick at the edge no longer reaches full lock. At 1, half way steers under a tenth of full lock and the edge steers 70%.
- **Above 5** the car reaches full lock before the stick is at the edge. At 10, a fifth of the way is full lock.

The d-pad always steers at full lock.

## Multiplayer

Main menu > **Multiplayer** supports two players in circuit and sprint races across four modes:

- **Online:** peer-to-peer over the Internet (no dedicated server). Create Game opens UDP port `7777` via UPnP (or manual port forwarding if UPnP is unavailable) and gives a 16-letter room code. Cannot host behind ISP CGNAT.
- **LAN:** two consoles on the same Wi-Fi network; Join Game discovers the host automatically.
- **Ad Hoc:** Sony console-to-console ad hoc mode, no router needed.
- **Split Screen:** one view each (top and bottom). Player 2 needs a second controller:
  - **PS TV:** pair two controllers.
  - **PS Vita:** player 1 uses the Vita's own controls and player 2 a DualShock through [ds34vita](https://github.com/MERLev/ds34vita).
    - **With one DualShock**, also install [reVita](https://github.com/MERLev/reVita) (before ds34vita in `config.txt`), turn on **Profile > Controller > "Vita as virtual DS4"** (menu: START + SQUARE), then reconnect the DualShock.
    - **With two DualShocks**, ds34vita alone is enough.
    - **DS4Vita and DS3Vita can't be used for player 2:** they feed the controller into the Vita's own buttons.

## Trophies

The game has 45 trophies of its own, listed in **Options > Trophies**. They work on every Vita, with no plugin, and each profile keeps its own.

### System trophies (optional)

With the **NoTrpDrm** plugin by Rinnegatamante, the same trophies also unlock in the Vita's **Trophies** app, with the system's notice. The plugin only runs on firmware 3.60, 3.65, 3.67 and 3.68.

1. Download `NoTrpDrm.suprx` (v.1.1 or newer) from the plugin's [Releases](https://github.com/Rinnegatamante/NoTrpDrm/releases) page and copy it to `ux0:tai/`.
2. Open your taiHEN `config.txt` (`ux0:tai/config.txt` if you have one, otherwise `ur0:tai/config.txt`) and add the plugin under the `*main` section. If the file has no `*main` line, add both lines:

   ```
   *main
   ux0:tai/NoTrpDrm.suprx
   ```

3. Reboot the Vita and start the game.

The trophies your profile already has unlock when it loads, and the platinum unlocks by itself when you have all the others. These trophies stay on the Vita: they are not synced with PSN. Without the plugin, the game works as before, with only its own trophies.

## Using your PS2 save

You can continue a career from the PS2 game. Only saves from the **Black Edition (NTSC-U, SLUS-21351)** work, the same version the port needs; saves from the original release, the Greatest Hits, PAL or other consoles are refused.

1. Get the save out of the memory card in any of these forms:
   - A **.max** (Max Drive) or **.psu** (uLaunchELF, myMC) export, like the ones on save sharing sites.
   - The whole **`BASLUS-21351-<NAME>`** folder, copied from a real memory card with uLaunchELF or from a PCSX2 folder memory card.
   - The profile file inside that folder (also called `BASLUS-21351-<NAME>`, 62,689 bytes).
2. Copy it as it is into `ux0:data/nfsmw/save/`. Do not rename it.
3. Start the game. It converts the save into a profile named after the one on the PS2 and moves what you copied to `ux0:data/nfsmw/save/ps2-original/`.

If the profile does not appear, what you copied is in `ux0:data/nfsmw/save/ps2-not-imported/` and the log (`ux0:data/nfsmw/nfsmw.log`) has a `[memcard]` line with the reason: another version of the game, a damaged file, or a profile with the same name already on the Vita (rename or delete that one first, then move the save back to `save/`).

### Taking your Vita save back to the PS2

The game keeps a PS2 copy of every profile, updated each time it saves: `ux0:data/nfsmw/save/ps2-export/BASLUS-21351-<NAME>.psu`. It is the save folder the PS2 game makes, icon included, for the same Black Edition (SLUS-21351).

- **Real PS2:** copy the `.psu` to a USB stick and paste it onto the memory card with uLaunchELF (it imports `.psu` files).
- **PCSX2:** import it into the `.ps2` memory card file with myMC or myMC+.

### Editing your save (third-party tool)

[nfsmw-vita-save-editor](https://github.com/7misfortunes/nfsmw-vita-save-editor) by 7misfortunes edits the port's profiles: cash, career progress, bounty, Junkman tokens, car performance, and adding or replacing cars in the garage. It is not part of this project, so I can't vouch for future versions.

- Back up `ux0:data/nfsmw/save/` before you edit anything.
- The experimental cars (cutscene, traffic and police vehicles, hidden variants) are not meant to be driven in the career and may crash the game or break the profile.
- If you report a bug, please say whether the save was edited.

## What the script does, step by step

- Checks that the disc is *Need for Speed: Most Wanted* Black Edition (SLUS-21351). Any other disc is refused.
- Reads the disc's file index and copies the 1232 game files, byte for byte, into `OUT`.
- Converts the 34 movies with ffmpeg, to MP4 files in `OUT/MOVIES`. The settings match the Vita's video decoder.
- Writes only into `OUT`. It has no network access.

## Troubleshooting

- **"SYSTEM.CNF not found" or "not the root of a PS2 disc":** the folder you gave is not the root of the disc. Choose the folder that contains `SYSTEM.CNF` and `NFS`.
- **"This is not Need for Speed: Most Wanted Black Edition":** the disc is another game or another version.
- **"ffmpeg was not found":** install ffmpeg, or use `--no-movies`.
- **The game runs without movies:** the movies were not converted. Install ffmpeg and run the script again.
- **The game shows an error about missing data:** check the log at `ux0:data/nfsmw/nfsmw.log` and confirm that the `game-data` folder was copied in full.
- **The game warns that sound files are missing:** some files did not reach `ux0:data/nfsmw/`. Run the latest script again with the same output folder and copy the `game-data` folder again. Without those files the game crashed after the race against Bull.

## Legal notice

This project is not affiliated with or endorsed by Electronic Arts. *Need for Speed* and *Most Wanted* are trademarks of their respective owners. This project does not distribute game data: you need your own legal copy to use it.

## Third-party libraries and licenses

The game links several open-source libraries into `eboot.bin`: vitaGL and vitaShaRK (LGPL 3.0), SceShaccCgExt, mpg123 and the VitaSDK pthread library (LGPL 2.1), libogg, libvorbis and libFLAC (BSD) and math-neon (MIT), among others. Their licenses and exact versions are in [port/licenses](port/licenses), and in the VPK in `ux0:app/NFSMWVITA/licenses/`.

The LGPL lets you replace those libraries with your own versions. For that, each release has two more files on the [Releases](../../releases) page:

- `nfsmw-vita-<version>-relink.zip`: the game's object files and the exact link command, to rebuild `eboot.bin` with your own build of an LGPL library.
- `nfsmw-vita-<version>-lgpl-sources.zip`: the source code of the LGPL libraries at the versions used in the release.

## Credits

- [VitaSDK](https://vitasdk.org) and [vitaGL](https://github.com/Rinnegatamante/vitaGL): toolchain and renderer.
- To [dbalatoni13 decompilation](https://github.com/dbalatoni13/nfsmw) which served as starting point for the decompilation for this port. 

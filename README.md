![github logo](https://github.com/YunyunsFriends/Konosuba-JGG-ENG-TL/assets/110912092/2e9d81e2-6b63-4d9f-8868-1313f5e53e2b)
## Konosuba: Judgment on this Greedy Game! English Patch
This patch adds a full English translation for PC, Nintendo Switch, PS Vita, and Android.

### PC Patch Features
- All 25,569 lines have received a base translation from H. Berry, and a few files from Kiril K.
- Does not overwrite original game files: adds `KONOSUBA_EN.exe` and an `eng` folder, while `KONOSUBA.exe` still launches the untouched Japanese game.
- The game now runs using Vulkan instead of DirectX (a Vulkan-capable GPU is required).
- Updated video codec to render high quality Switch OP and ED with built-in subtitle support.
- The game's window size can be adjusted or snapped, and `F11` toggles fullscreen.
- `Options > PORT SETTINGS` includes window, frame rate, Sharp Text, and trophy settings.
- Keyboard, mouse, and controller support, with controller button prompts in menus.
- Built-in installation error explanations when game files are missing.
- Optional debug menu (`Options > PORT SETTINGS`).
- Discord Rich Presence.
- Swimsuit DLC enabled in game (`Options > Change Clothes`, alongside the bath towel).
- Trophy support.

### Switch and PS Vita Patch Features
- Full English translation (same translation as PC): story, choices, menus, backlog, trials, every shown manual page, dialogs, and OP/ED subtitles.
- Swimsuit DLC enabled in game (`Options > Change Clothes`, alongside the bath towel).
- Switch (`0100FA301372E000`) requires Atmosphere (or an emulator such as Ryujinx and its successors).
- PS Vita (`PCSG01028`) requires the `rePatch` plugin (or Vita3K). Built from game version 1.00.

### Android App Features
- Android app (version 0.3.3, requires Android 8.0 or newer) with the English patch and OP/ED subtitles built in.
- Does not include the game: on first start, you pick your own Japanese copy from Switch, PS Vita, or Windows PC.
- Touch controls (Menu, Log, Auto, Skip, Back; tap skips the opening) and controller support.

## Where to buy the game
Windows (PC version only): **[DMM DLSOFT](https://dlsoft.dmm.com/detail/images_0013/)**
- You need to use a VPN set to Japan to view and purchase the game due to the page being blocked outside of Japan.

Nintendo Switch: **[Japanese Nintendo eShop](https://store-jp.nintendo.com/item/software/D70010000035750)**
- Download only. You need a Nintendo Account with its region set to Japan.

PS Vita: PlayStation Store on the PS Vita
- Sony's website no longer shows PS Vita game pages. Open the PlayStation Store on your PS Vita with a Japanese account to purchase the game.

Android:
- You need your own legally owned copy of the Japanese Switch, PS Vita, or Windows PC version.

## FAQ
### Do I need the game?
Yes, the files in releases only contain the patch (and on Android, the app with the patch built in), not the game itself. On PC, the patch does not overwrite any game files: extract it into your Japanese game folder and run `KONOSUBA_EN.exe` (if the game files are missing, you will get an error). Switch, PS Vita, and Android also require your own Japanese copy of the game.
### Can I play this on a Steam Deck?
Steam Deck support is in testing.

## Credits & Thanks
### Cheese
- Texture Editing / Redrawing
- Proofreading
- Video Editing / Subtitling
- Initial POC release on [Reddit](https://www.reddit.com/r/Konosuba/comments/10ic5hm/konosuba_vnjudgement_on_this_greedy_game_eng/)
### Shaggy
- Texture Editing
- Texture Adjustments / Remapping & Implementation
- Text Implementation
### H. Berry
- Translation
### Kiril K.
- Translation
### Goku
- Menu TL
### nikvoid / ErisOrder
- Provided tools ([suba-yoku-dbg](https://github.com/ErisOrder/suba-yoku-dbg) [konosuba-yokubukai](https://github.com/ErisOrder/konosuba-yokubukai))
- [Fixed](https://github.com/Shaggythecat/Konosuba-JGG-ENG-TL/issues/1) the debug menu.
- Patch loading change

## Tools Used
### **[FreeMote Toolkit](https://github.com/UlyssesWu/FreeMote)**
- Unpack and Repack game PSBs and SCNs.
### **[suba-yoku-dbg](https://github.com/ErisOrder/suba-yoku-dbg)**
- Outputs debug information.
### **[konosuba-yokubukai](https://github.com/ErisOrder/konosuba-yokubukai)**
- A repo to assist K:JGG translation projects.
### **[VNTranslationTools](https://github.com/arcusmaximus/VNTranslationTools)**
- Exports and imports strings from .scn files to a spreadsheet.
- Used to port edited strings from PC to Switch and Vita.
### [KAW Texture Pinpointer](https://github.com/YunyunsFriends/KaleidoADV-Texture-Coordinates)
- Aids in texture mapping and remapping.
### **[ScnEditorGUI](https://github.com/hiroshiyuri/scn-editor-gui)**
- Used to directly edit script files.

## Disclaimers
This project is not associated with or endorsed by Kadokawa or MAGES./5pb.

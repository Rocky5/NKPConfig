NKPConfig 2.20: on-console settings editor for NKPatcher 1.2

soilengreen and Claude (Anthropic) 2026, GPL v2

It edits E:\NKP12\nkpatcher.ini on the console with the controller, with no PC needed.

Settings
Every nkpatcher.ini setting: LED, FAN, VIDEO, FLICKER, REPEATMODE, SHADOWC, HDD, BIOSCHECK, DASH, DUALBOOT, LED_DUALBOOT, DASH_DUALBOOT, IGR_DASH, IGR_GAME and IGR_FULL.
Validated with NKPatcher's own rules, so NKPConfig never writes a value NKPatcher would reject. FAN 20 % is shown as "default".
Each setting has a two-line help text on screen.
Guarded settings: BIOSCHECK, HDD, SHADOWC and REPEATMODE only change with LT + A. Pressing A alone shows a red "Beware: …" warning that explains the risk, and moving to another setting clears it.
REPEATMODE (new in 2.20, needs NKPatcher U25): 1 (the default) fixes the scrambled picture of some games in 480p on a v1.6 Xbox, such as Serious Sam, Fable or Panzer Dragoon Orta. 0 turns it off.
Dashboards and IGR
File browser for DASH and DASH_DUALBOOT: drives C, E, F, G, with folders and only .xbe files shown. It starts in the current dashboard's folder.
On-screen keyboard to type a path by hand. A path is only accepted if it is valid for NKPatcher (127 characters at most).
IGR capture: hold the button combination for 2 seconds to record it. X turns an IGR off or restores the previous one.
CCI LOADERS
Patches the Repackinator (Hermes) loader of every CCI game so it accepts .cci images under NKPatcher. It is the same patch as the PC .bat.
Searches E:\Games, F:\Games, G:\Games or a folder you choose. It shows the count and asks for confirmation before changing anything.
The original is kept as default.xbe.cerbios. Restore puts it back.
Modern loader: if attach.bin (the modern loader, unpatched, not included) is next to NKPConfig, every OLD loader is replaced by the modern one. NKPConfig keeps the game's certificate (Title ID, title, regions, keys) and icon, and recomputes the section SHA1s before patching.
A summary at the end lists the folders that had problems.
Saving and exit
The whole file is written on save: settings first, English help after, about 2.5 KB. NKPConfig warns if the file would go over NKPatcher's 8 KB read limit. No .bak copy is made.
Exit (2.20): always a full reboot, so NKPatcher runs again with the new settings. NKPConfig asks first if there are unsaved changes. The old "launch the dash" choice is gone.
Build and install
Built with the Xbox XDK. make_nkpconfig.bat creates a NKPConfig\ folder with default.xbe and the unpacked resources. Copy that folder to the Xbox (for example E:\Apps\).
Artwork included: a default.jpg icon for dashboards, plus default.tbn, fanart.jpg, icon.png and _resources for XBMC4Gamers.
Picture: a full-screen linear texture, so it looks right in 480i, 480p, 720p and 1080i.
License: GPL v2. The font has its own license (LICENSE-font.txt).
Controls
Button	Action
Up / Down	choose a setting
Left / Right	change the value (not the guarded settings)
LT + A	change BIOSCHECK, HDD, SHADOWC, REPEATMODE
LT / RT	FAN in steps of 10 %
A	DASH: file browser · IGR: capture · CCI LOADERS: patch / restore
Y	DASH: on-screen keyboard
X	IGR: off / previous value
Start	save
Back	exit (full reboot)

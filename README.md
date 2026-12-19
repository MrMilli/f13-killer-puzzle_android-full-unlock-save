# Friday the 13th: Killer Puzzle – full unlock save (Android)

I really liked this game and finished the main story. It was removed from Google Play a long time ago and in-app purchases don't work anymore, so the extra chapters (like the return to the 80s) can't be bought. I made this save for people who, like me, finished the story and want more.

![Unlocked chapters](screenshot.webp)

**Unlocked:** all chapters, all weapons, all Jason skins. (If the new chapters don't start the first time, open the chapter select screen instead of hitting play right away. That fixes it for good.)

## How to use

Close the game and put the file from this repo into `Android/data/com.bluewizard.f13puzzle/files/`, replacing the old one.

On Android 11 and newer you can't open `Android/data` with a regular file manager. What worked for me: Shizuku (started through wireless debugging) plus Material Files. ADB from a computer works too.

Tested on game version 19-20, Android 14.

## How it was made

The save is just JSON compressed with LZMA. I asked Claude to decode it, flip the "locked" flags and pack it back.

There are no game files or APK here, only the save. I'm not affiliated with the developers. Use at your own risk, and if the rights holders ask, I'll take the repo down. Though I'm just a fan :)
## Credits

Friday the 13th: Killer Puzzle (2018) was made and published by the Canadian indie studio [Blue Wizard Digital](https://bluewizard.com/). Game design by Jason Kapalka, produced by Nate Schmold.

Fun fact: the game still gets a new Daily Kill every day, and [this YouTube channel](https://www.youtube.com/@frostybootyo/videos) posts walkthroughs of them. Worth a look if you love the game.

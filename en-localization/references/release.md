# Pre-release checks and handling bug reports

Distribution itself (hosting, release pages, announcements) is out of scope here. This file only covers how to verify the quality of what you ship.

## Pre-release checklist

### Build
- [ ] The build is clean, with no test code.
  - Search the DLL for strings to confirm no test identifiers, cmd.txt or log strings remain.
  - Make the zip-building script refuse a test DLL.
- [ ] Your own PE files have VERSIONINFO, no RWX sections, and as few raw plain-text strings as possible.
- [ ] A proxy DLL has the same number of exports as the real one (192 for winmm).
  - With the proxy loaded first, confirm that LoadLibrary of other system DLLs such as dinput.dll still succeeds.
- [ ] For DOSBox titles, checks for every DOSBox build (Steam, GOG, SVN, ...) are in place.
- [ ] A version check is in place, and the patch does nothing on an unknown version.
- [ ] dbg() disappears together with its arguments in the release build, so never put calls with side effects in dbg() arguments.

### Text and fonts (English)
- [ ] Every font and size the game uses draws the full planned set: upper and lowercase, digits, punctuation, and the typography the style sheet chose (’ “ ” — …, é, ō). Check the small fonts too (status lines, numbers, tooltips), not only the dialogue font.
- [ ] No letter is swallowed after punctuation or at line starts, and no stray CJK glyph appears (testing.md, "English checks on drawn text").
- [ ] Wrapping breaks only at spaces (or after hyphens); no word is split, no line starts with a space.
- [ ] Worst-case-length strings fit their boxes and buttons: the longest string per box, the longest names inside templates, maximum-digit numbers. overflow.txt is empty or every entry is accepted on purpose.
- [ ] Hotkeys are assigned to letters of the translated labels, with no duplicates within a menu. If a key is compared in code and cannot be changed, show the original key in front of the label instead. Either way, every key still triggers the item it names.
- [ ] Typed input (character names, riddle and copy-protection answers, save names) works from an English keyboard, or the patch accepts the English answer and the readme says so.
- [ ] Assembled lines read correctly with singular, plural, vowel-initial and gendered inserts.
- [ ] One spelling variant throughout (lint clean), and the readme states which: en-US or en-GB. Honorific and romanization policy applied consistently.

### In-game checks
- [ ] **Every hotkey in every menu was pressed.**
  - Take character creation all the way to the end. Check that each translated item shows its key letter.
  - Open at least one script-driven choice menu (such as the first-town destination) and compare its buttons with the original game.
  - Translating while the game is still assembling a button row (sprintf and the like) loses the initial letter. Add the initial at draw time.
- [ ] **One conversation was played from start to finish**: line appears, choice made, reply appears, window closes.
- [ ] **Drawn text was read at native size and compared with the translation.**
  - Read at least one confirmation dialog, one help or reference text, and one long description.
  - If the drawn log allows automatic comparison, do that too.
- [ ] Command words the game compares in code are not translated (translation.md).
- [ ] Riddle answers are not printed. Copy-protection answers are shown (not needed if the store version already disabled the check).
- [ ] Tested with the settings players actually use.
  - Example: HoMM3's HD Mod defaults to mode 5 (32-bit colour), which was not the mode used in testing.
  - Also test without DLC, with mods, derived editions, the GOG version, and each scaler.
- [ ] Works with non-ASCII paths and on both the source locale and a 1252 system locale.
  - Players' user names and Documents folders may contain non-ASCII letters (e.g. "José", or Japanese names on a Japanese system). Reproduce with a fake Personal folder in a test registry.
  - Non-ASCII file names passed to A-family APIs get garbled. Convert to W-family APIs (SetCurrentDirectoryA included).
- [ ] Save compatibility was checked.
  - Custom glyph codes are fixed, so saved text stays readable across versions.
  - Either text is converted back to the source form when saving, or only the display is translated.
  - The behaviour after removing the patch was checked and written in the readme.
  - Any feature that does not work with old saves is announced.
- [ ] Every text kind skipped during extraction was listed and checked one by one.
- [ ] Images were inventoried, and places where baked-in source text was left are listed in the readme.
- [ ] The release zip was extracted, installed exactly as its instructions say, and launched (smoke test).
  - If the release DLL's window appears and steals focus, do the in-place launch check with the test DLL. Load the release DLL with the 32-bit `C:\Windows\SysWOW64\rundll32.exe "<dll>",<export name>` and confirm exit code 0 (Syberia).
- [ ] No path inside the zip contains `\`. Confirm that `python -c "import zipfile,sys;print([n for n in zipfile.ZipFile(sys.argv[1]).namelist() if chr(92) in n])" X.zip` prints an empty list. A zip with `\` separators opens in 7-Zip and Expand-Archive but other extractors report it as corrupt (reported for Eschalon Book I).
- [ ] Test cleanup was done (last section of testing.md).
- [ ] The previous release's zip and DLL are archived.

## What goes into the release
- **Zip contents**
  - The patch DLL or data.
  - A readme, saved as UTF-8 (with BOM, so old Notepad versions show any non-ASCII characters) and CRLF.
  - Font licence texts (OFL.txt etc.).
  - Modified source code, if you modified a GPL engine.
- **Building the zip**
  - Use ASCII-only file names inside the zip (e.g. `README.txt`). If the game needs files whose names are in the source encoding, store them as UTF-8 with the UTF-8 flag set (Python's zipfile does this automatically); never write Shift_JIS/GBK names with the UTF-8 flag, or vice versa, since extractors will garble them.
  - Do not use PowerShell's Compress-Archive: it writes `\` as the path separator.
  - Check that files the release script does not pick up (extra DLLs etc.) are not missing.
- **For an update**, start from the previous release zip and replace only the changed files. This causes fewer accidents.
- **What the readme says**
  - Overview, how to install, how to uninstall (deleting the files restores the original language).
  - Variant: en-US or en-GB; honorific and romanization policy if relevant.
  - Supported versions and what is untested (e.g. "the GOG version itself is untested").
  - Known issues. Before listing one, zoom in on the original game and check whether it happens there too. There have been cases where a "known issue" also occurred in the original.
  - Workarounds, e.g. whether the game needs a source system locale for anything left, and how to enter names.
  - Credits.
  - A sentence saying the release contains no program or data from the original game.
- **Screenshots**
  - Focus on real play screens: title screen, field, combat.
  - Capture DOS games at native resolution. Shrinking an upscaled image drops every other line.
  - Blur any personal information such as the Steam user name.

## Handling bug reports
1. Read the report and try to reproduce it. Even if it does not reproduce, fix it if there is a plausible cause. Suspect differences in the reporter's environment (version, mods, settings, paths, DLC, system locale/code page).
2. Find the cause. For random problems such as a struct overflow, read the code instead of bisecting.
3. After fixing, **look sideways for the same cause elsewhere.**
   - Other patches using the same engine or the same encoding.
   - Every place with the same kind of code (fixed-length copies, uppercasing, control codes, shared pointers, ...).
   - A rendering quirk found in one port means checking every related patch.
4. Bump the version and record the changes. Reply to the reporter or close the issue only after confirming with the person you work for.

### Prevention lessons from past reports
| Symptom | Kind of cause | Prevention |
|---|---|---|
| Character creation never finishes / cannot leave town | Hotkey letter lost / translated while the button row was being assembled | Press every key, add initials at draw time |
| Menu key triggers the wrong item | Duplicate hotkeys after translation | Check for duplicates per menu |
| Conversation does not advance | A command word (END/CLOSE) was translated | Find every strcmp target in the exe |
| Almost all text garbled | A control code swallowed the next byte / English bytes ≥ 0x80 read as lead bytes of the source encoding | Read at native size, compare with the drawn log, keep English ASCII or map punctuation to codes the game treats as plain text |
| Letters missing after quotes or dashes; stray kanji | cp1252 punctuation (91–97, 85) in a double-byte path | ASCII punctuation or custom single-byte codes, character check in the drawn log |
| Words split mid-word | Source wrap breaks between any two characters | Space-based pixel wrap in every wrap/fit/linecount function |
| Garbled names or files not found on players' PCs | A-family APIs or CP_ACP with source-encoded text on a 1252 system | Explicit source code page, W-family APIs, test on a 1252 locale |
| Descenders cut off | CJK cell with no descender row | Zoomed native-size check, adjust baseline or line spacing |
| Class names etc. cut off or garbled | Fixed-length copy / first-N-bytes slice (a cut in a UTF-8 sequence breaks the letter) | Know each field's byte limit, unique abbreviations, assert lengths at build time |
| A different text appears | Shared pointer / missed mid-string reference | Slot check, search for mid-string references |
| Clicks do nothing | The trailing mask was dropped when an image was rebuilt | Keep trailing data |
| "Disk full" / garbled folder names | Save-folder name was translated / A-family API used | Keep folder names in the source form, use W-family APIs |
| Typed name or answer rejected | Input expects kana/IME or compares a source-language word | Accept English input, hook the compare, document it |
| Does not start / DLL error | Missing exports / a compatibility shim loads DLLs early | Forward every export, test LoadLibrary |
| Antivirus false positive | Test code, RWX, raw plain-text strings | Clean build, VERSIONINFO, translation in external files, scan locally before release |
| Some text still in the source language | Extraction gap (wrong column, misjudged tag, mod package) | Validate column layout, list skipped kinds, scan every package |
| Garbled text after a movie | GL context recreated | Separate texture-name ranges, rebuild on width check |
| Text does not fit / disappears | Overflow of a fixed rectangle (English is ~1.5× the characters of a CJK source, short labels more) | Shrink, clip, abbreviate, overflow log |
| The game stops when a conversation or choice screen is closed | File positions inside command arguments were not updated after repacking | Test which arguments are positions; leave every choice screen through its exit |
| The end of each paragraph is missing in books | No space before the paragraph mark | Break space before the mark; read paragraph ends |
| An item turns into a different item | A script still uses the source name | Translate names in every script type, or none |
| The shop freezes | A name lookup without a match loops | Reverse table that covers every name used in scripts |
| Save names are garbled or saves do not load | A translated default name went through A-series functions | Save, list, load and delete with the default name |
| The patch does nothing with a mod loader or on some PCs | A compatibility layer loads the system DLL first | Choose another proxy DLL; test with the common mods |
| The patch does nothing with another DOSBox | A build the patch does not know | Support the official build; list unsupported forks |
| Text in old saves is garbled after an update | The glyph order changed | Append only |

## More checks before publishing
- [ ] Opened the text files inside the zip and confirmed that the source text is not in them. If the source is only a lookup key, replace it with a hash. One release had shipped the whole original text until just before publication (Silver).
- [ ] Confirmed by hash that each bundled font is the freely licensed file, not the one installed with the OS.
- [ ] Looked at every picture for the page at full size, next to its caption, before uploading.
- [ ] Read the license agreement of offline games too. Some forbid translation, modification or derived works by name. Report it to the requester and let them decide before anything is published.
- [ ] For games with online play, the readme says to remove the patch before playing online, or says that online play is untested.
- [ ] If the file set changed since the last version, the readme tells players which old files to delete.
- [ ] Listed what was not checked (full playthrough, full screen, other stores, multiplayer) instead of leaving it out.
- [ ] After uploading, downloaded the published zip and compared its hash.

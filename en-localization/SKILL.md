---
name: en-localization
description: Step-by-step guide for building English translation patches for PC games made in other languages (Japanese, Korean, Chinese, German, French, Spanish and others), covering American (en-US) and British (en-GB) English equally. Targets DOS/DOSBox games, native Windows games and newer engines (Unity, Unreal, Infinity Engine EE, Electron and others). Covers engine identification and choosing an injection method, reading and replacing source encodings (Shift_JIS, EUC, GBK, Big5, CP949), replacing fixed-width double-byte fonts with proportional Latin text, adding space-based word wrap, English grammar problems in runtime-assembled text (articles, plurals, pronouns), honorifics, names and register, LLM-assisted parallel translation with glossaries and style sheets, bilingual review, test harnesses, pre-release checks and handling player bug reports. Use for requests such as "translate this game into English", "make an English patch", "English fan translation", "英訳パッチ", "fix a bug in the English patch".
---

# English Game Localization Patch Skill

A guide for turning PC games made in other languages into English with a patch. It was derived from a skill written after localizing about 250 games from English into Japanese: the engine-level techniques (finding text, injecting it, testing, releasing) carry over directly, while encoding, fonts, layout and grammar were rewritten for English as the target and a non-English source. Game titles in parentheses name the game where a technique or lesson came from; use them as leads when you meet a similar engine.

## Rules

1. **Never overwrite the game's files.** Removing the patch DLL or data must bring back the original game. Keep the translation outside the DLL where possible, as UTF-8 text the players can edit. If the game already has an override mechanism that needs no DLL, use it first.
2. **Never ship the original program or data.** Ship images as diffs (XOR etc.) restored at run time, or generate them at run time.
3. **Draw distributed glyphs and images only with freely licensed fonts** (SIL OFL and similar, e.g. Noto). Include the license text and credit it in the readme. Do not use commercial fonts bundled with the OS or office software (MS Gothic, SimSun, Gulim included).
4. **Do not translate strings the game compares or parses**: command words, keywords, resource IDs, strings used to build file names, save-folder names, cheat codes. Translate them only at draw time (references/translation.md, "Strings the game compares").
5. **Every menu item keeps a working hotkey.** Reassign keys from letters of the translated label, unique within each menu. Before release, press every key of every menu in the real game, and finish character creation.
6. **Never print riddle answers outright.** Offer multiple choice with plausible decoys plus "type it yourself". Manual-lookup copy protection is the opposite: showing the answer is fine. If the shipped build already accepts any answer, nothing is needed; check the comparison first.
7. **Pick the variant deliberately.** Decide per project whether the output is en-US or en-GB (spelling, punctuation, dates), record it in the style sheet, and never mix spellings inside one text. State it in the readme.
8. **Treat width, not byte count, as the layout problem.** English is usually longer in characters than a CJK source and shorter than a German or French one, but it is drawn in a different kind of font. Measure in pixels, replace fixed full-width cells with proportional Latin glyphs, add space-based word wrap, and detect overflow automatically.
9. **Do not disturb the person using the PC.** During tests do not bring the game to the foreground, move the real mouse or go fullscreen. Inject input in the background and capture the screen without taking focus (references/testing.md). If foreground input is unavoidable, ask first.
10. **Keep test code out of release builds.** Guard it with `#ifdef <PREFIX>_TEST` and build it only with `build.bat test`. Give every PE you ship a VERSIONINFO resource (author, project URL, language 0x0409 for en-US or 0x0809 for en-GB). Test code and missing VERSIONINFO invite antivirus false positives.
11. **A proxy DLL forwards every export of the real system DLL** (winmm has 192). Generate the list from the real DLL; never hand-pick. A partial list breaks other system DLLs that import from it on users' machines.
12. **Write scripts containing backslashes with a file-writing tool**, not a shell heredoc, which mangles `\\`, `\n` and `\1`. Keep Windows batch files in CRLF.
13. **Ask before downloading** fonts, mods, packages or any other external files.
14. **For games with online features, read the EULA first** (translation, modification, mods, server communication) and make sure data sent to servers stays identical to the original game.
15. **Write the English the target culture actually uses.** American and British players get their own spelling, vocabulary and conventions. Give each character the gender the original gives them (he/she, sir/ma'am, lord/lady), keep the forms of address the setting uses, and keep one string per player gender where the game or the English sentence marks it. Where the source leaves gender, number or subject unmarked, decide from evidence and record it; do not flatten lines into neutral wording or adopt inclusive-language forms as a default. Keep the source's register and profanity level.

## Workflow

```
0 Triage → 1 Investigation → 2 Injection method → 3 Encoding, fonts, layout
 → 4 Extract, translate, merge → 4b Bilingual review → 5 Testing
 → 6 Pre-release checks → 7 Bug reports
```

Details live in references/. Read only what the current stage needs.

| Stage | Read |
|---|---|
| 0–1 Investigation, versions, engine identification | [references/investigation.md](references/investigation.md) |
| 2 Injection methods | [references/injection.md](references/injection.md) |
| 3 Source encodings, fonts, word wrap, text width | [references/encoding-fonts.md](references/encoding-fonts.md) |
| 4 Translation pipeline, variants, honorifics, grammar of assembled text | [references/translation.md](references/translation.md) |
| 4b Bilingual review (meaning, register, glossary) | [references/review.md](references/review.md) |
| Sourced facts: US/UK conventions, UI and game terms, honorifics, romanization, locale formats, code pages, subtitles | [references/english-notes.md](references/english-notes.md) |
| 5 Test harness | [references/testing.md](references/testing.md) |
| 6–7 Pre-release checklist, bug reports | [references/release.md](references/release.md) |
| Find cases by engine | [references/title-index.md](references/title-index.md) |

### 0. Triage
- Identify the editions: Steam, GOG, Epic, regional releases (a Japanese PC original vs a later storefront release), classic vs. remaster, fan patches and mods.
- Look up the same engine or sister titles in [references/title-index.md](references/title-index.md). Translations of sister titles can be reused by exact source-text match.
- Check for official English releases (console ports, later editions) and community translations. Use them for terminology only (names players already know), and respect their licenses.
- For games with online features, read the EULA (rule 14).

### 1. Investigation
- Create a work folder inside the game folder (e.g. `_en\`) with `src/ tools/ text/ work/ build/ capture/ orig/ test/`. Keep findings in a notes file, one section per edition.
- Identify the executable format: for DOS, Watcom LE, Borland, EXEPACK, Turbo Pascal; for Windows, 32/64-bit, ASLR, SteamStub, RTTI. Identify the engine.
- Identify the source encoding (Shift_JIS, EUC-JP, GBK, Big5, CP949, UTF-8/16, cp1252 for European games) and search for text as those bytes, not as ASCII.
- Find the text storage format and the fonts. Identify the whole set of drawing functions (draw, width, wrap, line break) and how they split single- and double-byte characters.
- Text rarely lives in one place. Check exe strings, data files, save data, maps, scripts and text baked into images.
- Check early whether the game has a usable half-width or Latin font, and whether its text path depends on the system code page (A-family APIs, CP_ACP).

### 2–3. Choosing the approach
1. Consider injection methods in this order:
   1. Override without a DLL
   2. File redirection through a proxy DLL
   3. Replacement at load time
   4. Replacement at draw time (hash of the source string → translation)
2. Choose how English is drawn: the game's own half-width font if it has lowercase and is legible, a new proportional Latin font in the freed double-byte glyph space, or full-width Latin letters only as a last resort. Plan space-based wrapping, since CJK wrap breaks between any two characters.
3. Keep English bytes safe for the source text path: in a double-byte path, any byte in the lead-byte range swallows the next byte. Freeze any custom mapping in a file.

### 4. Translation
1. extract (with per-string width limits, speaker and context)
2. chunk (dialogue order, with speakers)
3. Translate in parallel with LLM subagents, attaching the glossary, the style sheet (variant, honorific policy, romanization, register) and the character sheet. Decide proper nouns, name romanization and the character sheet (gender, age, speech style, how each addresses the player) first with a stronger model; translate the body with a lighter model.
4. check_chunk (placeholders, tags, width, leftover source script, full-width punctuation, variant spelling)
5. merge (priority: fixes.json, then automatic fixes, then out/)
6. postfix (term and spelling normalization)
7. make_data / make_font
8. build
9. **Bilingual review**: compare against the source line by line and re-check the character sheet, glossary, subjects, pronouns and number ([references/review.md](references/review.md)). Do not release on format checks alone.

Share one glossary across a series.

### 5. Testing
- **Acceptance evidence**: 0 untranslated strings, 0 format-check errors, 0 mismatches between the drawn-text log and the translation, 100% of the lines read in the bilingual review, and source/target pictures of the main screens side by side. For anything left over, write the count and the reason.
- Test builds get a unique window title, input through shared memory, and a drawn-text log (drawn.txt).
- Capture the screen from the back buffer or the SDL surface.
- Read drawn text at full size and compare it with the translation: look for swallowed letters, wrong glyphs, words split mid-word, uneven spacing, truncation and overflow.
- Test on a system whose code page is not the source's (e.g. Windows with code page 1252), since that is what most players use.
- After testing, restore cfg files, saves, registry entries, placed DLLs and steam_appid.txt.

### 6. Pre-release checks
- Complete the checklist in [references/release.md](references/release.md). Distribution and hosting are out of scope.

### 7. Bug reports
- Try to reproduce first. Even without a reproduction, fix it if the cause is plausible. Suspect differences in the reporter's setup (edition, mods, settings, non-ASCII paths, DLC, system locale and code page).
- After a fix, look for the same cause elsewhere: other patches using the same engine or encoding, and every instance of the same code pattern.
- Add lessons that generalize to the references of this skill.

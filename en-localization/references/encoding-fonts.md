# Source encodings, fonts, glyphs, and line breaking

> The game titles cited in parentheses come from earlier Japanese localization work, where the problem ran the other way (double-byte text into English-built engines). The engine lessons carry over; here the source text is Japanese, Chinese, Korean or a European language and the target is English. Byte ranges and code pages are sourced in [english-notes.md](english-notes.md) (WW, CP, MSCP).

## Character set to support
- **Target set:** printable ASCII plus the typography the style sheet chooses: ’ ‘ “ ” (or straight ' and "), em dash — (US) or spaced en dash – (UK house styles), ellipsis … (or three dots). Decide once per title.
- **Extras that appear in English text:** é ï in loanwords and names (café, naïve), £ € for currency in a setting, ō ū if the romanization keeps Hepburn macrons (Ryūji), × for multipliers. Decide whether to keep or drop each; dropping macrons is common (*unverified*), but then decide ou vs o (Ryuuji / Ryuji) once and put it in the glossary.
- **Scan the whole translation** (including strings that live in the exe) for every character outside the planned set, and fail the build on any miss. A single unplanned character shows up as a blank or a garbled glyph (LEGO SW). For English the usual culprits are curly quotes, dashes and full-width punctuation pasted from the source.

## Reading the source encoding
Find text as bytes in the source encoding, never as ASCII. Grep for a few common UI words encoded in each candidate.

| Encoding (code page) | Lead bytes | Trail bytes | Notes |
|---|---|---|---|
| Shift_JIS / CP932 | 81–9F, E0–FC | 40–7E, 80–FC | A1–DF are single-byte half-width katakana; trail can be 5C (\) |
| EUC-JP (20932/51932) | A1–FE | A1–FE | 8E + A1–DF half-width kana; 8F starts a 3-byte character |
| GBK / CP936 | 81–FE | 40–7E, 80–FE | GB2312 / EUC-CN uses A1–FE pairs; GB18030 adds 4-byte forms |
| Big5 / CP950 | 81–FE (A1–F9 common) | 40–7E, A1–FE | Trail can be 5C |
| CP949 / UHC | 81–FE | 41–5A, 61–7A, 81–FE | EUC-KR proper is A1–FE / A1–FE |
| Johab (1361) | 84–D3 (Hangul) | 41–7E, 81–FE | Older Korean software; check Unicode JOHAB.TXT |
| UTF-8 / UTF-16 | — | — | Modern engines; CJK is 3 bytes in UTF-8 |
| cp1252 / Latin-1 / CP850 | — | — | European sources; accented letters are single bytes ≥ 80 |

- **Trail bytes overlap ASCII** in Shift_JIS, GBK, Big5 and CP949. A byte-wise search for `\`, `@`, `[` or letters finds false hits inside double-byte characters; a game's own code that treats 5C as an escape breaks on ソ and 表 (CP932 83 5C, 95 5C). Parse character by character with the lead-byte test.
- **Full-width ASCII** (Ａ U+FF21, SJIS 82 60; ideographic space U+3000, SJIS 81 40) is common in the source. Do not mistake it for real ASCII when searching, and normalize it in extraction.

## Replacing source text with English
- **Keep English bytes plain ASCII in a double-byte text path.** The draw loop reads a lead byte and then always consumes the next byte. Any English byte in the lead range is read as half of a double-byte character and swallows the following letter. cp1252 curly quotes (91–94), dash (96 97) and ellipsis (85) are all Shift_JIS lead bytes. Use ASCII ' " - ... in such paths, or map typographic punctuation to codes the game draws as single characters (below).
- **A stray lead byte left by truncation or a bad slice** eats the next character or the terminator. Watch fixed-byte copies and "first N bytes" fields (MM2, MM3, Stronghold).
- **Where ASCII bytes are not plain text:** some engines use bytes below 80 as control codes, or treat ASCII as an escape for color, names and wait markers (Gold Box, Krynn). List every control byte before putting English letters in.
- **Code-page-dependent APIs.** A-family Win32 calls, `MultiByteToWideChar(CP_ACP)`, `CreateFontA` with SHIFTJIS_CHARSET and C-runtime `mbstowcs` use the player's system code page. On an English Windows (1252) the source text and the game's own file names turn into mojibake or fail to open. Most players do not run a Japanese or Chinese system locale, so the patch must:
  - pass the source code page (932, 936, 949, 950) explicitly where the remaining source text is converted (Divine Divinity, ToEE did the same with 1252);
  - convert file names stored in the source encoding through the W-family APIs (HoMM3 moved save folders to W APIs);
  - make every translated string ASCII (or UTF-16) so nothing depends on the locale.
- **Typed input:** an English player types ASCII with no IME. Name entry built for kana grids or an IME needs a Latin keyboard path; keep typed answers and passwords that the game compares in the source form, or patch the compare (translation.md).
- **Freeze any custom mapping in a file (codes.json).** If a rebuild reassigns codes, names stored in save files turn into garbage (BaA, Apocalypse).

## What the game's own text code breaks (search for all of it)
- **Character-cell arithmetic:** widths computed as `count × 16` or `bytes × 8`, column counters that assume every character is one full-width cell, cursor positions in cells. Proportional English needs a real width function.
- **Case conversion:** CJK engines often never call toupper, so names and headings drawn in capitals in the source design need English capitals in the data. European sources: C-locale uppercasing breaks accented letters (HoMM1/2, ToEE, Apocalypse, Dungeon Lords), which matters only for names you keep in the source form.
- **Signed bytes:** `movsx`, signed `isalpha`/`isalnum`, `cbw` make 80 and above negative, so the lead-byte test and table lookups misbehave on some paths (Menzoberranzan had 11 sites; HoMM4, Krynn). English ASCII avoids this unless you add codes ≥ 80.
- **C-locale `wcstombs` / `wctomb`:** non-ASCII becomes empty or "(null)" (FoT, SpellForce).
- **Fixed-byte copies:** strncpy, `%c%c%c`, "first 2 characters of the class" sized for double-byte text. One kanji is 2 bytes; the English word is longer than 2 letters and cut short. Check every slice and guard it with a build-time assert (MM2, MM3, Stronghold).
- **Sorting and comparison:** lists sorted by source reading (kana order) appear unsorted in English; decide whether to re-sort and whether anything indexes by position.
- **Shadow passes:** engines that draw the text several times for a shadow or outline must use the new font on every pass (MOO2).

## Supplying a Latin font
- **Options, best first:**
  1. **The game's own half-width font**, if it has lowercase, readable shapes and a width table. Many DOS and early Windows Japanese games carry an 8×16 ASCII font next to the 16×16 kanji font; check lowercase and punctuation.
  2. **A new proportional Latin font** drawn in the game's style (same height, stroke, shadow), with a per-glyph advance. Make the font draw through the game's own routine so color and shadow come for free (HoMM4, Divine Divinity's shadow font). To get the text color, draw a known glyph once and read the pixels back (Interceptor).
  3. **Full-width Latin letters** (SJIS 82 60 onward) need no code change but look spaced out and take twice the width; last resort for a quick test build only.
- **Space freed by the source script.** Once the text is English, the kanji/hanzi/hangul glyph table, its cache and the half-width katakana slots (SJIS A1–DF) are no longer needed. Their storage can hold a Latin font at a larger size, and single-byte slots can carry ’ “ ” — … é as custom codes. Verify that no remaining source text (names kept, debug text, save-file strings) still needs them.
- **Atlases (modern engines):**
  - Add glyphs per texture and recalculate the UVs of the original glyphs (SpellForce). Enlarge the font page (Dragonshard), merge pages at runtime (Enforcer), or composite into an existing font (Elite's DefineFont3).
  - Enlarging the font file overflowed a fixed buffer; leave the file alone and swap the font in at the setup function. Fill unused cells with space records; zero-width records broke loading (Demon Stone).
  - GL: keep a glyph cache per context, use a reserved texture-name range, and regenerate when widths change (KOTOR).
  - After building an atlas, decode it and compare it with the original; new glyphs must not overlap existing ones (LEGO LOTR).
- **Runtime OS fonts** avoid distributing a font at all (TMP CreateFontAsset in W3, CreateDynamicFontFromOSFont in Fallout Shelter). A CJK game that asks GDI for MS Gothic by name gets a substitute on an English system; replace the request with a Latin font explicitly.
- **Missing glyphs often fail silently:** the game skips the character, prints "?", or falls back to another font. Test every planned character in every font size the game uses (Grimoire).

## Fonts (free licenses only)
- **Only SIL OFL or similarly free fonts** for anything distributed: glyphs drawn into bitmap fonts, atlases, and re-rendered images. Never Windows or other commercial fonts. Credit the font and include OFL.txt.
- **High-resolution text and images:** Noto Sans / Noto Serif, Source Sans 3, PT Sans, Fira Sans.
- **Small pixel sizes:** drawing glyphs by hand in the game's own style usually looks best. OFL pixel fonts include Press Start 2P, Silkscreen, VT323, Pixelify Sans, Tiny5 and Departure Mono; m5x7 is CC0; GNU Unifont (OFL or GPL with font exception) covers everything at 8×16. Check each for lowercase, curly quotes and dashes before choosing.
- **DOSBox high-resolution overlay** (Drakkhen, Arena, MOO1): draw sharper text over the scaled output at recorded positions when the original cell is too small for legible proportional English.

## Advance widths and metrics
- **Proportional fonts need width-table entries** for every glyph; a missing entry often defaults to 0 (letters overlap) or to the full cell (gaps).
- **Know who adds letter spacing.** Some engines advance by ink width (Infinity EE); some add their own spacing on top of the advance (LEGO ft2). Set the advance accordingly.
- **Baselines:** Scaleform places the baseline at hhea ascent; without adjusting ascent/descent, descenders (g j p q y) were clipped (HoMM6). CJK fonts often sit glyphs in a square cell with no descender row; English needs one.

## Text width and layout
- **English vs the source:** about 1.5× the characters of Japanese (IGDA), so CJK-sized boxes overflow, short labels most (攻撃 → Attack). In bytes the difference is smaller (a kanji is 2 bytes), so byte limits often hold while pixel widths do not. From German, French, Spanish or Portuguese sources, English is usually shorter.
- **Detect overflow, don't guess:** log each drawn string with its box width, list the overflows, then check them at full size in screenshots.
- **Fixes, roughly in order:** rephrase shorter, allow an extra line, widen the box when the layout is data-driven, condense the font or reduce letter spacing, shrink the em until it fits and clip to the window so nothing disappears (Arcanum).
- **Two wrap functions:** if one measures the box and another draws, patch both, or the last line gets cut (Al-Qadim).
- **Changing line height** means fixing everything positioned from it, such as button y coordinates (EoB1).
- **Vertical text** (tategaki) in the source must become horizontal; that is a layout change, often an image rebuild.
- **Abbreviations** for tight fields, used everywhere the same way: HP, MP, SP, Lv / LV, EXP or XP, ATK, DEF, STR … (english-notes.md). Keep each in the glossary.

## Line breaking
- **CJK wrap breaks between any two characters** and applies kinsoku (no break before 。、」). Fed English, it splits words mid-word. Replace it with a wrap that breaks at spaces and measures in pixels; break at a hyphen only after it.
- **Inserted break spaces in the source** (U+3000 or ASCII spaces added for alignment) must go.
- **Hyphenation:** not needed in normal boxes. If a single long word (a name) cannot fit, shrink or abbreviate rather than hyphenate.
- **Non-breaking spaces** (Mr. Smith, 10 km) are optional polish; use them only if the font and wrap handle U+00A0 or the engine's own glue character.
- **Bytes vs characters:** wraps that count bytes treat each double-byte character as 2; check whether limits were written for full-width characters.
- **Hard line breaks:** source text often has manual breaks every N full-width characters. Strip them before translating and let the new wrap work; keep breaks only where the layout needs them. Some engines stop auto-wrapping when a string contains `\r\n` (LEGO).

## Numbers, dates, counters
- **Only if the engine formats them itself; otherwise leave the game's output alone.**
- Thousands separator comma, decimal point in both variants (1,234.5). Source formats with 万 (10,000) grouping or Y/M/D order need rewriting: 2026年12月5日 → December 5, 2026 (US) / 5 December 2026 (UK).
- Counters (3個, 5人, 2개, 3只) become English plurals: "3 items", "1 item"; English has singular for exactly 1 only (CLDR).
- Ordinals 1st 2nd 3rd 4th, 11th 12th 13th, 21st (CLDR); generate them in code if the source builds 第3.

## Wrap tables, paragraph marks, glyph order and code pages
- **Break-space insertion can overflow the game's word or line table.** The crash came several screens later, in a confirmation dialog, so the cause looked unrelated. Break the lines yourself and insert `\n` instead. Pass calls that only measure text (zero-width boxes) through unchanged. An exception handler in the test build that logs the address and the return addresses on the stack led to the caller (Sacred).
- **Paragraph and line marks (`*`, `<pb>`, `<cr>`) are often read as words.** The source always has a space before them. Without it, the last word before the mark was thrown away. Put a break space before the mark and read the end of each paragraph at full size (Eschalon).
- **Some games cut lines by the byte length of the original string.** If the replacement is shorter, its end disappears. Pad with U+200B to the original length (Democracy 3).
- **Decisions based on text length change with the language.** A narration over 600 characters opened a large window; the shorter translation went to the message line instead. Scale the count (Eschalon: Book I).
- **Text aligned with spaces** needs its padding recomputed after translation, and tokens such as `<2>` must not be split at a line end (Gothic 3).
- **A character that touches the right edge of the box may be dropped by the renderer.** Wrap 1-2 pixels earlier (X3).
- **Never reorder glyphs after release; append only.** Saves may store text as positions in the font atlas, or as your custom codes (Silent Storm, X: Beyond the Frontier). Keep the order in a file and feed it to the font builder.
- **A hard-coded code page garbles typed names.** One game always converted with 1250; replacing it with the system code page for calls from the exe fixed save names (Port Royale 2).
- **Dialog controls choose the code page from the font's character set.** Edit and combo boxes were garbled while labels and buttons looked right; send a font with the right charset (WM_SETFONT) before setting the text (X2).
- **Translated default names become file names.** Save, list, load, overwrite and delete with the default name on a system whose code page is a double-byte one. Hook the A-series file functions, and check `_splitpath` and `_fullpath` in the CRT: a lead byte can swallow the `.` (SpellForce 2).
- **Thin strokes fade when they fall between two pixels.** Render at 4x, try quarter-pixel shifts, and keep the sharpest result; leave a 1-pixel border around each glyph (Gothic II).
- **Switch off synthetic italics** for scripts that have none; they left stray marks (Gothic 3).
- **Line height**: a font with large ascent and descent makes message boxes too tall. Reducing the metrics to about 1.2 em fixed it (Sacred).
- **Selection shown by background colour**: if you draw text yourself, check GetBkMode and fill the band, or the selected line looks like the others (The Longest Journey).
- **High-resolution overlay**: record when each glyph was drawn and drop older glyphs that overlap newer ones, or text from the previous page shows through (Betrayal at Krondor).
- **Check where a font file came from.** The font installed with the OS and the freely licensed one can share a name; compare hashes with the official download before you bundle it. Their glyph sets differ too (Gothic, Rune Classic).

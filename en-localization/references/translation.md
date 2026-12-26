# Translation pipeline

Cases cited in parentheses come from Japanese localization work; the lessons carry over to English as the target. Sourced facts are in [english-notes.md](english-notes.md).

## Standard flow
```
extract.py       source -> src.json / units.json (ID, speaker, context, max width in px/bytes, player-gender variants)
chunk(s).py      chunks in dialogue order with speakers (text/chunks/cNNN.json)
(translate)      light-model subagents (Haiku class) via Workflow: 7 agents x 4 chunks, max 20 concurrent
check_chunk.py   tokens, tags, width, leftover source script, full-width punctuation, variant spelling; re-translate failures
merge.py         priority fixes.json (source key) > fixes_auto > out/; normalizes
postfix.py       postfix.tsv (terms, romanization), then postfix_us.tsv / postfix_gb.tsv for spelling; * and regex allowed
make_patch.py    patch blob, data files, TLK
make_font.py     collect every character used (’ “ ” — … é ō) and check glyph coverage
build.bat [test] build the DLL; make_release.py zips (refuses a test DLL)
```
- Keep the source's manual line breaks as a field, not in the text, and record each box's pixel width.

## Choosing the variant
- **Decide en-US or en-GB before translating** and write it into the style sheet with its conventions: spelling (-ize/-ise, -or/-our), quotes and their punctuation, serial comma, dates, dash style. A text that mixes color and colour reads as careless.
- **Both variants** are cheap for English: translate once, then a spelling pass (`postfix_gb.tsv`: whole word, case- and plural-preserving: color → colour, armor → armour, gray → grey, center → centre, defense → defence, traveler → traveller, license (noun) → licence). Review vocabulary by hand (mom/mum, pants/trousers, flashlight/torch).
- Keys and compared strings keep the code's spelling. SRD rule terms are US-spelled (Armor Class); in en-GB keep them as fixed names or respell all.

## Register and voice
- **Character sheet first** (stronger model): gender, age, status, source speech style, how they address the player and others, tics, dialect, chosen English voice. The source marks keigo and speech levels, gendered endings (わ, ぜ), first-person pronouns (僕, 俺, 儂, 拙者, 本座), 您/你; carry that through word choice, contractions, sentence length and forms of address (sir, my lord, Your Majesty).
- **Role language (yakuwarigo) to English voices:** an old man's 儂/じゃ, samurai speech, a Kansai merchant. Pick an English voice per character (archaic, clipped, flowery, folksy) and keep it in every line. Mapping dialects onto English regional accents is a project decision (english-notes.md); record it.
- **Archaic speech:** thou (subject), thee (object), thy/thine, ye; thou art / hast, he hath / doth. LLMs write "thee is", "thou are", "-est" on third person; if it cannot be kept correct, use formal modern English.
- **Profanity and insults keep the source's strength.** Do not soften or intensify; match severity and intent (the Netflix rule, also the norm for games). Some sources use mild words with strong force (くそ, 他妈的, 씨발); choose by force in context.
- **Player gender:** the source line may not show it, but English needs he/she, sir/ma'am, his/her. Keep one string per gender; if the engine lacks a token, add one in the patch that reads the player's sex from the game state at draw time. Use the gender the original gives each character.
- **Plural "you"** (あなたたち, 你们, 너희): use "you all", "both of you" or rephrase when it matters.

## Honorifics, names and romanization
Two schools exist among English publishers and fan translators; pick one per title and record it in the style sheet (english-notes.md, ANN and LOCX):
- **Keep** (-san, -sama, -kun, -chan, senpai, sensei; hyung, oppa, noona, unnie, -ssi, -nim; shixiong, shijie, gege): common for stories set in Japan, Korea or China where relationships matter, in fan translations, and in series such as the Yakuza games. Explain unfamiliar terms once (glossary, tip screen).
- **Adapt**: drop the suffix and carry the relation in English (Mr. Tanaka, Master, Senior Brother, Big Bro, the name alone, "my lord"); common for stories set elsewhere, for children's titles, and in fully localized series (Ace Attorney's Los Angeles setting).
- Mixing is fine as a rule ("keep senpai, drop -san"), never by accident.
- **Name order:** given-family is traditional in English for Japanese names; Japan's government has asked for family-first since 2019–2020. Korean and Chinese names stay family-first. Decide once; never mix in one roster.
- **Romanization:** Japanese modified Hepburn (shi, chi, tsu, fu, ji; n' before vowels), with or without macrons (Ryūji / Ryuji / Ryuuji: pick one); Korean Revised Romanization (Hong Gil-dong) unless the name has an established spelling (Kim, Lee, Park); Chinese Hanyu Pinyin without tone marks in running text, Wade–Giles only for an older work or a Taiwanese name with an established spelling.
- **Katakana and Hangul loan names:** trace them back to the intended original (ワーウルフ → Werewolf, ファイアボール → Fireball, a German- or Latin-looking name → its real spelling), not a romanization. Check official English art, manuals, logos and ROM data for intended spellings.
- **Names that are ordinary words** (Hana "flower", Ha-neul "sky", 小龙 "little dragon"): keep as names unless the original treats them as meaningful titles; then decide one translated name.

## Runtime-assembled text
- **Articles:** the source has none. "%sを手に入れた" → "You got %s." needs "a/an/the/some" or none: "You got a Potion", "an Ether", "3 Potions", "the Silver Key", "some gold". Give each noun a tag (indefinite article, plural form, uncountable, proper) in the item table and resolve `{a}` / `{the}` at draw time. a/an follows the sound (an hour, a unicorn); store it per item, never compute from the first letter alone.
- **Plurals:** source counters (%d個, %d명, %d只) carry no plural. English needs "1 Potion / 2 Potions"; irregular plurals (Knife/Knives, Mouse/Mice, Sheep) need a plural field. Use singular/plural keys if the engine has them, else "Potions: %d" or "Potion ×%d".
- **Pronouns and possessives:** "%sは自分の剣を…" needs his/her/its/their from the actor's gender and number. Possessive 's: for names ending in s pick one rule (James's / James') in the style sheet.
- **Word order:** Japanese, Korean and Chinese put modifiers first and the verb last; templates built as "%s の %s" (Sword of Fire vs Fire Sword), "%s を %s に使った" must be reordered, which needs per-template translations, not fragment joins.
- **Source grammar code to remove:** particle pickers (を/が, 을/를 / 이/가 chosen from the inserted word's final consonant), Chinese 了 / 的 appended by code, honorific insertion by code. Replace them with English articles and plurals.
- **Capitalization:** a sentence starting with an inserted name or item ("%s attacks!") must capitalize the first letter at draw time if items are stored lowercase. Decide item-name capitalization once (Potion vs potion) in the style sheet.
- **Strategies:** tags in item and name tables (`a/an/the/none`, `plural`, `m/f/n/pl`) with template variables (`{a}`, `{the}`, `{s}`, `{he}`, `{his}`) resolved at draw time; whole-sentence keys, not fragments. Write natural sentences with articles and agreement; do not flatten them.

## Before translating
- **Glossary and style sheet**: each speaker's voice (SpellForce 2), variant, honorific policy, romanization.
- **Proper nouns and context-heavy texts with a stronger model (Sonnet class), body text with the light model** (fheroes2).
- **Reuse existing translations.**
  - Sister titles by exact source match (TFTD from UFO 559 lines, HoMM1 from HoMM2 689, FiD from SF2 21,093).
  - Official English releases, manuals and art books for known names and terms; never copy their text.
  - Fan wikis, community patches (FoT, Elite; DA:O, Darkest Hour): **check the license and ask the authors; do not copy without permission.** Take a line only when its format codes match.
  - Existing proper nouns beat glossary guesses (BG2EE). One series-wide glossary for every title.
- **Width.** Give each string's pixel limit (or characters from the average glyph width). Read loader limits from the exe (MOO2: over-long text aborts). Enforce fixed fields in merge (Dungeon Lords 21/31 bytes); overflow corrupts stats or crashes (Dungeon Hack). Too-tight limits make the model butcher terms; re-expand by regex (Stronghold).
- **UI conventions:** games and platforms use Title Case for menu items (New Game, Save and Quit to Title); Microsoft's house style uses sentence case. Choose per title; messages use sentence case, imperatives ("Press any key"), no routine "Please".
- **Hotkeys:** reassign from the translated label's letters (Quit → Q, Options → O), unique per menu, mark the key in the label. Source menus often have no letter hotkeys (number keys or a cursor); keep the original keys working. Hard-coded keys are shown: "[Q] Quit". Press every key before release.

## After translating: bilingual review
**After the format checks, always check meaning against the source**; sheet and glossary first, body after. See [review.md](review.md).
- Build the character sheet before translating, from introductions, self-reference pronouns, how others address the character, and their lines.
- Decide short terms from kind, definition and usage (general-goods 皿 = plate, not "Plate armor").

## Strings the game compares: do not translate
**Strings the game compares, stores or parses stay in the source form; translate only at draw time.**
- **Detection:** intersect strings in scripts/data with exe constants; for each hit, check the exe: push offset then strcmp/strncmp/_mbscmp means a keyword. List them in the builder's NEVER list (keep_src.json).
- **Cases:** Dark Sun END/CLOSE/MAP/BOOK (translated, conversations stalled); Wizardry 7 answer lists `{02}…/`; Arena's Seth temple name; BTTF LED dates, resource IDs (HoMM4 "Middle" crashed); cheat codes (MOO1/2), NPC party names (Ravenloft), "paragraph N" (Wasteland); name tables that build sprite file names (HoMM1: keep a source copy, repoint); literals merged with config keys (BaA), save names.
- **Save-folder and profile names stay in the source form** (BG2EE: "disk full" on one reporter's PC) and must still open on a 1252 system.
- **Translated labels compared with source strings: map back before the compare** (Arcanum follower commands).
- **Engines using a name's first N bytes** for compares or file names: keep an English→source map (LoL voice files, Ultima V JOIN).
- **Typed answers and passwords** in kana or hanzi cannot be typed on an English keyboard: hook the compare to accept the English answer (case-insensitive), or offer multiple choice.
- **Riddles:** never print the answer. Wordplay on the source language (kanji parts, homophones) needs an English riddle with the same answer, or multiple choice: the answer, decoys, "type it yourself" (Bard's Tale). Manual-lookup copy protection is the opposite: show the answer.

## LLM pitfalls and post-processing
- **Dropped subjects and objects** filled with the wrong person, especially across speaker turns and in narration ("行こう" → "Let's go" vs "I'll go").
- **Gender guessed from the English default:** an unknown speaker becomes "he"; check the sheet. Plural/singular guessed wrong ("敵を倒した" one enemy or all).
- **Translationese:** "It can't be helped", "Let's do our best", "As expected of…", "Is that so?", "…huh?" everywhere, doubled "……", "!?!?". Rewrite as natural English.
- **Honorific drift:** -san kept in one chunk and dropped in another; romanization varying (Ryuuji/Ryūji/Ryuji). Lint against the style sheet.
- **Katakana English back-translated wrongly** (wasei-eigo: マンション "apartment", テンション "excitement"); Chinese four-character idioms translated word by word; Korean homographs (배, 눈, 말).
- **Deduplicated short strings lose context:** 決定 (Confirm / Decision), 戻る (Back / Return), compass letters. Review short UI strings separately (ui_short.py); fix per ID (keyfix.json).
- **unify_dupes erases per-speaker, per-register and per-gender variants** (Geneforge). A line shared by several speakers must fit each of them; split it per speaker where the engine allows (Arcanum).
- **Glossary general words get over-forced** (Divine Divinity). Unify by explicit replacement, not fuzzy (DA:O Shade/Fade).
- **Lyrics may be refused**; translate by hand (DA:O). Reject fixes that drop brand names (Elite). No quotation marks the source lacks (SpellForce); 「」 become English quotes only where they are quotations, not emphasis.
- **Leftovers:** source script, full-width punctuation (、。！？「」) and digits, ～; bracketed "explanations". Flag in check_chunk.
- **Softened profanity, added politeness, moralized lines** the source does not have.
- **Names:** letters dropped (Hexplore lost an é); names that should stay get translated (Stone, Hawk); restore % format case (HoMM4).
- **False "keep" detection** ("Ghost Planet 1.1" taken as a file name, HoMM2). Split long texts: empty pieces marked "-" (Gold Box).

## Check scripts
- check_all.py: MISSING / TOKENS / SRCLEFT (kana, hangul, han) / FULLWIDTH / MOJIBAKE / NO_GLYPH (SpellForce 2). Lints in [review.md](review.md); name_scan.py, glosscheck.py.
- scan_gap.py, cache_scan.py (missed extraction); texttest.py (every string through width, wrap, draw); qa_text.py (conditional prompts, quantity fragments, color spans: Eschalon); *_slots.py (shared pointers).

## Voice and movie transcription
- faster-whisper with word timestamps; re-run some videos with VAD off. Prefer any script found in the game data over ASR text.
- movie_words.py → movie_units.py (FIX dictionary) → hand translation into movies_en.txt → movie_build.py → gen_moviesub.py (FoT, SpellForce, KOTOR, DeathKeep).
- Subtitle norms (2 lines of 42, 20 cps, line breaks, dual speakers, italics, numbers): english-notes.md. A source cue of 13 Japanese characters per line usually needs splitting by time.

## Review builds (for helpers)
- F12 toggles source/English and shows bilingual-table IDs (MOO2, BaA); ID tags in short fixed fields crashed, so test save/load. Review code sits inside `#review{ }` markers, stripped at release (pkg.py).

## Post-release fixes
- `fixes.json` (source key, highest priority). If re-extracting shifts IDs, add via fixes (HoMM6). Per-key overrides (keyfix.json); output without overrides must stay byte-identical (HoMM7).
- Translation in a UTF-8 TSV outside the DLL: players can fix it, fewer AV false positives (W3, Darkest Hour).

## Template and list pitfalls
- **Strip placeholders before testing "source left?"** `$day`, `=name=`, `*x*` counted as untranslated and good templates were discarded (CoQ).
- **Lists:** source enumerators (、, と, 和, 그리고) become "A, B and C" (or with the serial comma) only when every item is translated. Passing capitalized words as names turned "Save and Quit" into "Save, Quit".

## Names, shared lines and leftovers
- **Names in scripts must match the translated table.** `drop_item (Name)` found no match and created the last item in the table instead. Translate every script that looks names up, or none (Eschalon).
- **A lookup without a match can loop forever.** A shop scanned its list until a name was found. If you map translated names back to the source, make sure every name used in scripts has an entry, and report names that map back to two sources (Eschalon: Book III).
- **Hints that paraphrase an item name can collide with another item.** "The sword of courage" was translated as the name of a different sword. Check the item number in the event data (Might and Magic II).
- **Glossary entries of one kind overwrite another kind.** A creature got the name of its trophy, and a skill the name of a profession. List every row where the glossary replaced a better translation (Gothic 3).
- **The same choice text used by several characters** needs either a neutral voice or a key that includes the place of use (Gothic II). For other words with one spelling and two meanings, key by the preceding string (The Quest).
- **Tokens may expand to whole phrases.** A key token became "press 'z'" or "hold 'z'"; write the rest of the sentence to follow that. Test each token type once (Sniper Elite).
- **Runtime word order**: mark the slots, then reorder in one function just before drawing ("Slay 8 X", prefix + item + suffix) (Din's Curse, SpellForce 2).
- **Half-translated lines pass the untranslated check.** Log lines that mix a translated part and a source part (Return to Krondor), and finally read every line that contains only Latin letters; a choice "END" had been missed (ArcaniA).
- **Lines the original gets wrong.** If a label and its action are swapped in the source, translate what actually happens, and note it (Ten Dates, Geneforge 5).
- **Know the order of your override files.** Layers applied after the term replacement keep old terms. Run the term check on the merged result, not on the inputs (Return to Krondor, Queen's Wish 2).
- **Sequels**: reuse by ID + source text first, then by source text alone. For one expansion only about 4,500 lines were left to translate (Gothic 3: Forsaken Gods).

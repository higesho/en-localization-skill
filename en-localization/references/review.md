# Bilingual review (meaning check after translation)

Cases cited in parentheses come from Japanese localization work; the lessons carry over to English as the target.

**Before release, compare the translation with the source line by line.** Format checks (width, encoding, tokens, leftover source text, glossary application) find no meaning errors at all. A title shipped without this step had to be fully re-reviewed after players reported errors (Spiderweb Software RPGs).

Error rates found by review (a title of ~18,000 sentences):
- Body text: ~1.2%
- Per-character notes (character sheet): ~4.5%

One error in the character sheet or glossary spreads to many lines and names, so fix those before the body text.

## Sources of errors (cut them off at translation time)

### Character sheet
- **Notes written by the first agent and inherited by later ones spread errors.** With parallel chunks, the first agent guesses the character from a name and a few lines without the introduction; later agents conform, and the error runs through the whole game.
  - Example: an innkeeper woman became a "haughty scholar"; a fortress's chief administrator became a "timid young apprentice", and that voice entered dozens of lines.
  - With a CJK source the risk is larger: the source rarely uses he/she, so a wrong gender in the sheet turns into wrong pronouns in every narration line, and a wrong speech style (keigo, gruff, archaic) changes the whole voice.
- **Build the sheet before translating, from evidence, with a stronger model.** Decide from:
  1. The introduction: narration and portraits at first appearance.
  2. Self-reference pronouns (僕, 俺, 私, あたし, 儂), gendered sentence endings, Korean kinship terms the character uses (오빠 vs 형 shows the speaker's gender) and how others address them (〜さん, 〜くん, 〜ちゃん, 兄貴, 姉さん).
  3. All of the character's lines (manner: polite, coarse, archaic, dialect).
- **Record per character:** gender (write "unknown" explicitly), age group, how they address the player and others (name, title, honorific under the style sheet's policy), English voice (archaic, folksy, clipped, formal), quirks. No dialect, archaic thou-speech or swearing for a character without evidence.
- **Do not group characters by name alone.** Use "file (town) + name"; different people share names or generic labels (村人, 兵士).
  - Examples: mayors of different towns, multiple ghosts or statues, a merchant and a mayor with one name.
  - One speaker code may be shared by many townsfolk. Split the code by file or town where possible; otherwise write for the speakers who actually use the line and list the exceptions for hand fixes.

### Glossary and names
- **Decide short words from kind, definition source and usage.** A name plus one example is not enough.
  - Examples from the original work: general-goods Plate taken as plate armor, Scales as fish scales (a balance), Divine Host as "host" (an army). The same trap exists in sources: 皿 dish vs plate armor, 鎧 vs 甲, 杖 staff vs wand.
  - Comments in item definitions and presence in ability lists are clues.
- **Do not fix homographs to one glossary translation** (a rank title vs a magical ward; bolts as crossbow ammunition vs lightning). Translate each name-field entry separately.
- **Shortening a name to fit a limit is fine; replacing it with another word or cutting letters into a different name is not.**
  - Not allowed: Drake → "Dragon"; Glantris → "Glatris".
  - Always keep personal names; shorten the title ("Trinket Mage Pryss" → "Mage Pryss" is fine; "Trinket Mage" loses the name).
- **One romanization per name** across the whole game, the glossary and the readme.

## Procedure

```
1 make review jobs (character sheet -> glossary -> body text)
2 review sheet/glossary jobs in parallel -> human checks and applies -> push terms into body text
3 rebuild body jobs (to carry the fixed sheet/glossary) -> review in parallel
4 human checks (read every meaning-type fix) -> apply -> format checks + lints -> build -> release
```
- **Two variants:** if en-GB was derived from en-US by a spelling pass, review the base fully, then the spelling diff plus the variant lint.

### 1. Make jobs
Three kinds; one job = 1,000–2,000 lines (~400 units).

- **Character-sheet job:** per character:
  - current notes
  - source introduction
  - self-reference pronouns and address terms used by and toward the character, with counts
  - number of lines and sample translations, including the pronouns and voice actually used
- **Glossary job:** per term:
  - source, current translation, romanization
  - kind (person, monster, item, ability, quest name, in-text term)
  - width limit and abbreviation, if any
  - definition notes (comments in definition files)
  - usage examples
- **Body job:** in dialogue order.
  - At the top: the sheet entries for characters in that range and the glossary table.
  - Each unit: `@key [kind] {speaker}` with SRC / EN, the width limit, and a hint whether it is a fragment displayed joined to its neighbors (runtime-assembled, %s with unknown number or gender).
  - Identical source + identical translation listed once; a fix applies to all.
  - Add mechanical suspicions as `Note:` lines (see the lint lists below). Tell the reviewer to check each one and fix only real errors.

### 2–3. Parallel review
- Reviewers are a stronger model (Sonnet class). Do not have the light model review its own output.
- Run about 15 in parallel; start the next as each finishes.
- Reviewers return only the fixed units as JSON.
  - Shape: `{"key", "type", "why", "en"}`
  - `type`: meaning / omission / addition / register / speaker / term / fragment / subject / pronoun / number / variant
  - `en`: the full text of the fixed unit
- Check returned JSON with a script: key exists, token rules, width limit, delimiter count, leading/trailing whitespace, variant lint, leftover source script.

### 4. Human check and apply
- **meaning / omission / addition / speaker / subject / fragment: read all, with source, old and new side by side.**
- register / term / pronoun / number / variant: read the list of reasons (why), open the source only for doubtful ones.
- Rejected fixes go to a reject list; hand rewrites to a manual list that beats reviewer output. Log what was applied; back up first.
- **If the glossary overrides body text, fix the glossary entry too.** Glossary-locked strings (quest names etc.) revert otherwise.
- After applying, redo format checks, lints, term propagation and the build.
- State in the release notes that the text was checked against the source, and the main error types.

## Mechanical flags for English (`Note:` lines and post-checks)
- **Leftover source script:** any kana, hangul or han character (`[぀-ヿ㐀-鿿가-힯]`), full-width forms (`[！-～　]`), CJK punctuation (、。「」『』【】・～…… ‥), unless a name is kept on purpose.
- **Variant lint, UK spellings in en-US text:** colour, armour, honour, favour, behaviour, centre, metre (unit), theatre, defence, offence, grey, traveller, cancelled, licence, catalogue, programme (not computer program), -ise/-isation verbs (realise, organise; Oxford -ize text: skip this one), mum, torch (flashlight sense).
- **Variant lint, US spellings in en-GB text:** color, armor, honor, favor, behavior, center, theater, defense, offense, gray, traveler, canceled, license as a noun, catalog, -ize forms if the sheet chose -ise, mom. Keep SRD rule terms (Armor Class) if the sheet fixes them as names.
- **Honorific policy:** `-(san|sama|kun|chan|dono|senpai|sensei|ssi|nim)\b`, oppa, hyung, noona, unnie, shixiong, shijie, gege in a title whose sheet says "adapt"; English titles (Mr., Master) attached to Japanese names where the sheet says "keep".
- **Romanization variants:** names counted in every spelling (ou/ō/oo/o, uu/ū/u, Shi/Si, Tsu/Tu, ji/zi, n'/n); more than one form is a flag.
- **Pronoun vs sheet:** he/him/his within a few words of a female character's name, she/her near a male character, "it" for a person; singular/plural mismatch ("the guards … he").
- **Articles and plurals:** "a [aeiou]" and "an [^aeiou]" (review only: a unicorn, an hour), "1 [A-Z]?[a-z]+s\b", "%d [a-z]+\b" without a plural form, "the the", "a a".
- **Archaic grammar:** "thee (is|are|art|hast)", "thou (are|is|has|have|was)\b", "you (art|hast|dost)", "(he|she|it) \w+est\b", thy before a vowel (thine eyes is the classic form; consistency only).
- **Translationese list:** "It can't be helped", "do (our|my|your) best", "hard work" as a greeting, "as expected of", "Is that so", "…huh" counts per speaker, "!?" and "?!" counts, doubled ellipses.
- **Length and abbreviations:** same abbreviation for the same term everywhere (STR, not Str. in one screen); counts of each spelling variant of a name or term.

## What to put in the reviewer instructions
- The goal is fixing errors, not polishing wording to taste. When unsure, do not submit.
- No skimming. Read 250 lines at a time to the end; for each unit map every source clause, subject (stated or implied), object, negation, number and tense to EN.
- Errors to catch:
  - **Wrong implied subject or object.** "行ってくる" (I'm heading out) rendered as "Go"; who thanks whom.
  - **Polysemy and syntax misreadings.** A spell name read as an ordinary verb or the reverse; a counter read as a quantity of the wrong thing.
  - **Negation, wish and certainty confused.** 〜かもしれない (might) as "is"; 〜はず (should be) as "must"; double negatives (〜ないわけではない).
  - **Literal idioms and set phrases.** 猫の手も借りたい, 一石二鳥; Chinese chengyu; Korean proverbs.
  - **Onomatopoeia and mimetic words** (ドキドキ, ゴゴゴ, 쾅) left as romaji or turned into nonsense; translate as verbs, adverbs or English sound words.
  - **Omitted sentences and additions** not in the source (explanations, softened insults).
  - **Speaker swaps:** player-side lines translated as NPC lines.
- Register: the sheet is the authority; narration's he/she overrides it. Party lines follow the player character's gender through a gender token (add one in the patch if the engine lacks it).
- Before applying a sheet entry to a same-named character, confirm identity from the introduction or location.
- Respect width limits and token rules. When fixing gender or number, fix every pronoun, possessive and verb in the line.
- Do not "fix" forms that are correct in the chosen variant (colour in en-GB, color in en-US) or the chosen honorific policy.
- Final reply: count, breakdown by type, keys of the 3 most serious fixes only (no full text).

## Fixes not to apply
- Register fixes applied to a different character with the same name (giving a young ghost another ghost's archaic thou-speech).
- Names over the width limit; fixes that cut letters from a name, re-romanize it differently, or replace part of it with another word.
- Fixing a homograph general word to one glossary translation.
- Changing the spelling of only some entries so they no longer match the rest (if some entries cannot be fixed within limits, keep them all consistent).
- With source-keyed lookup, rewording a one-word shared fragment for one context; every other use of that source string changes too. Same for adding an article or plural ending to a fragment inserted at run time.
- Rewriting a line shared by both player-gender paths into one gender.
- Conforming to general words in an auto-built bilingual table. Build those tables only from proper-noun-like terms.
- Conforming to bilingual tables that disagree with each other (Freehold vs Yd Freehold translated differently). Count which form dominates the current text, pick one, unify via manual.json (Caves of Qud).
- "Corrections" that switch variant (colour → color in an en-GB text) or honorific policy.
- Reviewer English that reads unnaturally. Where the source leaves gender, number or relation open (a sibling term, a group), decide in English from the scene, record it in the sheet, and rewrite the line by hand.

## Making sure the review is complete and lands in the right rows
- **Write the reading range as numbers in the request.** "Read to the end" is not enough: 3 of 44 reviewers stopped after about 500 of 1,650 lines and reported the job as done (Queen's Wish). Count the lines first and write, for example: `The file has 1782 lines: read it with offsets 1, 251, 501, ... (limit 250 each) until line 1782 and review every unit; stopping early is not acceptable.`
- **Require the last line number read in the reply**, and compare it and the number of tool calls with the file length. If it falls short, run the job again from the start.
- **Check that fixes did not shift to a neighbouring row.** After applying, compare each new text with the old text of the rows within 4 lines; high similarity to a neighbour means a shift. This was found in released patches (Geneforge 2 and 3). Tell reviewers to look for it as well.
- **Characters whose lines need a different voice get their own job.** Body jobs fix only part of a broken or dialect voice. Collect all lines of that character and review them together (Jagged Alliance).
- **Review what was added later.** For DLC or a new version, extract the pairs that were not in the earlier review and review only those (Caves of Qud).
- **Search term variants from the game's own name lists**, lower-case item names included. Capitalized words alone miss many. Run a separate term job for the units that contain variants, and tell reviewers which words are also used in a general sense.
- **If following the term table gives an unnatural sentence, suspect the table.**
- **Placeholders that the game fills with source text**: rewrite the sentence without them and record it as a manual fix, even if the token check complains.
- **Do not split sentences at key markers** into choice parts; the pieces end up in other sentences.
- **Check subtitle fixes against the sound.** A reviewer can be misled by an error in the transcription.
- **Same name, different person**: a name mentioned in dialogue may be the nickname of someone else (Jagged Alliance 2).

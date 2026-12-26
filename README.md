# en-localization — English game localization patch skill

> A combined edition that covers all 15 languages, with any of them as the source or the target, is at [game-localization-skill](https://github.com/higesho/game-localization-skill). Overview of all editions: https://higesho.github.io/ja/skills/

A guide for building English translation patches for PC games made in other languages (Japanese, Korean, Chinese, German, French and others), written as a Claude skill (`SKILL.md` plus reference files). It covers American English (en-US) and British English (en-GB) equally.

It is derived from [jp-localization-skill](https://github.com/higesho/jp-localization-skill), which collects the techniques, decisions and pitfalls from localizing about 250 English PC games into Japanese, from DOS/DOSBox titles to native Windows games and newer engines (Unity, Unreal, Infinity Engine EE, Electron and others). The engine-level parts (finding text, injection, test harnesses, release checks) carry over directly. Encoding, fonts, layout and grammar have been rewritten for the opposite direction: reading Shift_JIS, EUC, GBK, Big5 and CP949 text, replacing fixed-width double-byte fonts with proportional Latin glyphs, adding space-based word wrap, supplying what English must mark and the source leaves open (subject, number, articles, pronoun gender), US/UK spelling, honorifics, name order and romanization, and register.

## Contents

| File | What it covers |
|---|---|
| `en-localization/SKILL.md` | Rules and the overall workflow |
| `references/investigation.md` | Identifying executable formats and engines, finding text by its source encoding, fonts, DOSBox build differences, SteamStub, editions, copy protection |
| `references/injection.md` | Injection methods in order of preference, choosing a proxy DLL, string relocation, rebuilding resources, engine-specific runtime hooks, movie subtitles |
| `references/encoding-fonts.md` | Source encodings and byte ranges, keeping English safe in double-byte text paths, code-page-dependent APIs, supplying a Latin font, widths, word wrap, numbers |
| `references/translation.md` | Extract → parallel LLM translation → merge → normalization pipeline, en-US vs en-GB, register and voice, honorifics, names and romanization, articles/plurals/pronouns in assembled text, strings that must not be translated, LLM pitfalls, check scripts, transcription |
| `references/review.md` | Bilingual review after translation: line-by-line comparison, character sheets and glossary errors, implied subjects, pronoun and variant checks, what not to apply |
| `references/english-notes.md` | Sourced facts: US/UK conventions, Microsoft/Netflix style rules, platform and D&D terms, honorific practice, romanization, CLDR formats, code pages, fonts |
| `references/testing.md` | Background input injection, screen capture, drawn-text logs and automatic comparison, common traps, cleanup |
| `references/release.md` | Pre-release checklist, package contents, handling bug reports, recurrence-prevention table |
| `references/title-index.md` | Index of cases by engine and technique |
| `source-notes/en-as-source.md` | Notes for translating a game *from* English into other languages (outside the skill folder) |

(`references/` means `en-localization/references/`.)

## Usage

- **Claude Code**: put the `en-localization` folder in `~/.claude/skills/` or in a project's `.claude/skills/`. Claude loads it for requests such as "translate this game into English".
- **Claude apps (claude.ai etc.)**: zip the `en-localization` folder and add it with the skill upload feature.
- It also works as a plain manual for people.

## Notes

- The cases cited in the references come from Japanese localization work (English into Japanese). The engine techniques transfer, but always verify on the actual game and edition.
- Respect each game's EULA and copyright when making and distributing patches. Do not ship the original program or data, and use only fonts whose license allows it. Be especially careful with games that have online features.
- Respect the licenses of existing community translations; use them for reference only unless you have permission.
- Script and folder names (`extract.py`, `win.py`, `_en/` etc.) are working names from the original projects. This repository contains no tools.

## License

[CC0 1.0 Universal](LICENSE): free to use, modify and redistribute.

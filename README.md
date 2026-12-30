# VGC Tooltips (v1.6.0)

A professional-grade Google Chrome and Firefox extension designed to inject competitive Pokémon VGC (Video Game Championships) data directly into the sites you already read teams and battles on. This project focuses on high-speed information delivery with a "Perfect Grid" geometric aesthetic inspired by *Pokémon Scarlet & Violet*.

## 🌐 Supported Sites

| Site | Where it runs | How terms are told apart |
| --- | --- | --- |
| **Pokémon Showdown** (`play.` / `replay.`) | The battle log and chat (`.battle-history`) | Wording — "Pikachu **used** Metronome!" is a move, "Incineroar**'s** Metronome" is an item |
| **PokePaste** (`pokepast.es`) | Each set (`article pre`) | Set format — the item is whatever follows **`@`**, an ability follows `Ability:`, a move follows `-` |
| **VR Pastes** (`vrpastes.com`) | Each Pokémon card (`main .grid`), in both Compact and Extended view. Text is matched in English only; images work in every language | Markup — the species is the `<h3>`, moves are the `<ul>`; the Compact view prints no item name, only its icon |
| **Limitless** (`play.limitlesstcg.com`, `limitlessvgc.com`) | Team lists (`.teamlist`) and the usage tables on `/pokemon/<name>` (`.stats-tables`) | Markup — the item, ability, and move lists are separate elements (`.item`, `.ability`, `.attacks`/`.moves`), and each usage table is titled by its heading |
| **Limitless Standings** (`standings.limitlessvgc.com`) | Page content (`.container.content`) | Markup — `.item` and `.ability` as above; the species is a `/pokemon/` link and moves are the `<ul>` beside them |

Both Limitless sites cover **Pokémon Champions** events as well as Scarlet/Violet ones. Champions team sheets write `Stat Alignment: <name>` in the field that SV events use for `Tera Type:`, so the bare alignment name is matched inside that field (`.nature`, `.tera`) and nowhere else.

**Saved local files** (`file:///*`) have no hostname, so they match no profile and fall back to the first one — Showdown. That is deliberate: the only local files worth scanning are saved replay `.html` files, and they carry `.battle-history` like the live site. It also means an *arbitrary* local page shows nothing, even one containing a team paste, because `article pre` is never the container there. Test the local path with a real saved replay, not a hand-written page.

Scanning is confined to the containers above, so navigation, chat headers, and page furniture are left alone. On PokePaste, VR Pastes and Limitless the site's own text colouring is preserved and only the dashed underline is added; on Showdown, terms are recoloured as before.

Adding another site means one entry in `SITE_PROFILES` in `content.js`, plus the match pattern in **both** of `manifest.json`'s lists — `content_scripts.matches` and `web_accessible_resources.matches`. Miss the second and the script loads but cannot fetch its data; `node build.js` fails if the two lists disagree.

## 🌟 Core Functionality

The extension scans the supported pages above in real-time using an optimized TreeWalker "Scanner Engine." When it detects a relevant term, it highlights the word with a category-specific dashed underline. Hovering over these words reveals a custom-built, high-contrast tooltip. On Showdown the scanner also watches for new battle-log lines and highlights them as they arrive.

### Images

Pokémon and item **images** are hoverable too, and show the same tooltips as the text. Images are not limited to the containers above, so team icons in standings and usage lists work as well. Each site identifies its images differently (`images` and `imageTerm` in `SITE_PROFILES`):

| Site | How an image is identified |
| --- | --- |
| **Limitless** (all three) and **VR Pastes** | The image's file name. On VR Pastes this works in every language, unlike the text |
| **PokePaste** | Images are only numbered, so the first line of the set beside them is read instead |
| **Showdown** | Team icons and battle sprites, from the heading of Showdown's own hover box. Ours is placed beside that box. Showdown shows no item images in battle |

A name can belong to more than one library — **Metronome** is both a move and an item — so each match is resolved to the category the page actually means, using either the surrounding wording or the enclosing markup (see the table above). The underline colour and the tooltip always agree. `node build.js` warns if a future data update introduces another such name.

### Data Categories & Visual Language:
- **POKÉMON:** Blue dashed underline. Tooltips feature a horizontal bar graph of base stats (scaled to 255) for instant visual comparison. The border takes the Pokémon's type color, or alternates both for a dual type.
- **MOVES:** Yellow dashed underline. Tooltips show a 4-column grid (Power, Accuracy, PP, Priority) and the move's **Classifications** — see below.
- **ABILITIES:** Green dashed underline. Provides concise descriptive text in a white-bordered frame.
- **ITEMS:** Pink dashed underline. Provides item effects in a sleek gray-bordered frame.
- **MEGA STONES:** Underlined like any item. Hovering one stacks three tooltips: the item, the Mega Evolution it triggers, and that Mega's ability, each identical to the tooltip it gets on its own. A stone shared by several forms (Tatsugirinite, Meowsticite) lists the forms on one Pokémon card, since their stats and ability are identical.
- **STAT ALIGNMENT:** Violet dashed underline. Shows the raised and lowered stat side by side (green/red) with no explanatory sentence, since the boxes already say it; Serious, the only neutral alignment, has no boxes and says so in words instead. *Stat Alignment* is the official term and the tooltip always uses it, with the bare name as the heading — so a mainline sheet's `Adamant Nature` and a Pokémon Champions sheet's `Stat Alignment: Adamant` produce an identical tooltip. Both spellings are matched: the full phrase anywhere, and the bare name *only* inside the alignment field on Limitless, because bare names are ordinary words (Bold, Calm, Serious, Naive) that would otherwise light up chat.

### Move Classifications

**Classification** is what Pokémon Champions calls a move's properties, and it labels exactly **twelve** of them. Pokémon Showdown calls the same idea a *move flag* and tracks **39**, so the tooltip shows the twelve under the game's own names and nothing else:

| Champions Classification | Showdown flag | | Champions Classification | Showdown flag |
| --- | --- | --- | --- | --- |
| Punching | `punch` | | Pulse | `pulse` |
| Sound-Based | `sound` | | Biting | `bite` |
| Dance | `dance` | | Healing | `heal` |
| Slicing | `slicing` | | Ball & Bomb | `bullet` |
| Wind | `wind` | | Explosive | `explosive` |
| Powder | `powder` | | Mental | `mental` |

Pills render in the order the game's own move-filter list uses, so they read the same sequence they do in Champions.

**Contact** is shown too, as a thirteenth pill after the others. Champions does not label it, so it is not a Classification — but it is on 172 of the legal moves and is the most consequential property in battle, since Rough Skin, Static, Flame Body, Rocky Helmet and Iron Barbs all read it. Omitting it would hide a real rule. It is styled the same as the rest and distinguished only by coming last.

For the 522 moves legal in Champions the Classifications come straight from the Champions export, already resolved to official labels. For everything else — most of the dex, and what a Scarlet/Violet page needs — they are derived from Showdown's flags through the table above.

> **Mental is not the Mental Herb cure list**, despite being the same five moves. The item keys on the volatile condition the holder ends up with, not on this property. The overlap is a coincidence of naming, so don't describe either in terms of the other.

## 🏆 Champions-first data

The extension is **Champions-first**: where Pokémon Champions and Pokémon Showdown disagree about something legal in Champions, Champions wins. Showdown still supplies everything Champions does not cover, which is most of the dex, so Scarlet/Violet pages keep working.

This matters more than it sounds, because the two disagree constantly and never loudly — you get a plausible wrong number, not an error:

| Field | Divergence | Example |
| --- | --- | --- |
| **Move PP** | **424 of the 522** legal moves | Shadow Ball is 16, not 15; Protect is 8, not 10 |
| **Move power** | 15 moves | Beak Blast 120, not 100; Trop Kick 85, not 70 |
| **Move accuracy** | 9 moves | Crabhammer 95, not 90; Clangorous Soul never misses |
| **Move type** | 2 moves | Growth is **Grass**; Snap Trap is **Steel** |
| **Move description** | 10 moves, several of them real rebalances | Iron Head flinches **20%**, not 30%; Moonblast drops Sp. Atk **10%**, not 30%; Salt Cure ticks **1/16**, not 1/8 |
| **Ability description** | 2 abilities | Healer is **50%**, not 30%; Unseen Fist also deals 1/4 damage through protection |
| **Stat Alignments** | **21**, not mainline's 25 | Bashful, Docile, Hardy and Quirky do not exist; Serious is the only neutral one |
| **Champions-only entries** | 4 abilities, 16 items | Aura Guard, Eelevate, Fire Mane, Special Order; the Champions-original Mega Stones (Staraptite, Raichunite X/Y, …) |

Species base stats and typing were checked across all 290 legal species **and all 88 Mega forms**, and agree exactly, so `pokemon.json` stays Showdown-sourced and keeps its full-dex coverage.

**The trade-off**, chosen deliberately: a Scarlet/Violet page now shows Champions numbers for anything Champions also has. A saved Showdown replay hovering Shadow Ball reads 16 PP, which is right for Champions and wrong for SV. The four mainline-only alignments get no tooltip at all. Reverting this means preferring the Showdown row in `build.js` — the merge is one branch per library.

### Species naming — why Limitless needs an alias table

The data libraries are keyed on **Pokémon Showdown's** species names, which is what Showdown and PokePaste print:

| Our key | Showdown / PokePaste | Limitless |
| --- | --- | --- |
| `Rotom-Wash` | `Rotom-Wash` | Wash Rotom |
| `Raichu-Alola` | `Raichu-Alola` | Alolan Raichu |
| `Lycanroc-Dusk` | `Lycanroc-Dusk` | Lycanroc Dusk |
| `Meowstic-F` | `Meowstic-F` | Female Meowstic |
| `Floette-Eternal` | `Floette-Eternal` | Eternal Flower Floette |
| `Charizard-Mega-Y` | `Charizard-Mega-Y` | Mega Charizard Y |

The scanner matches literal text, so the Limitless spellings matched nothing at all — as of v1.5.0, 28 form species and 76 Megas with no tooltip, on the site the extension is most used with. Base species matched fine, which is exactly why it went unnoticed.

There is no rule to derive one column from the other, so `data files/limitless-aliases.json` is **read off the site**, not invented. Each alias is an extra key onto the same record, so both spellings resolve to one tooltip and every site keeps working.

Regenerate it when Limitless renames something:

```sh
node fetch_limitless_aliases.js --dry-run   # show what would change
node fetch_limitless_aliases.js             # rewrite the table
npm run build                               # fold it into pokemon.json
```

It fetches one page per Champions-legal form and Mega (~130 requests, rate-limited) and reads the `<h1>`. Entries it cannot reach are recorded rather than guessed: `_omitted` currently holds eight forms with no Limitless page and no sibling to infer from (Gourgeist's sizes, three Squawkabilly colours, Toxtricity-Low-Key, Greninja-Bond). The Champions-original Megas are `derived` — limitlessvgc.com covers Scarlet/Violet and has no page for them, but all 41 Mega pages that do resolve are `Mega <base>` without exception.

**This is a build-time tool.** The extension itself never makes a network request; the table ships inside it.

### Where the data comes from

`data files/champions-logic.json` is the consolidated Regulation M-D export from the [`champions-logic`](https://github.com/pizzacatz/champions_logic) project, which is the authoritative source for the format. It is committed like the Showdown `.ts` sources so builds are reproducible, and it carries its own `data_version` and `data_revision`, both printed by `node build.js`. To update the data, copy a newer export over it and rebuild.

`data files/natures.ts` is no longer read — Stat Alignments now come from the export's 21 rows rather than Showdown's 25 natures.

---

## 📂 File Architecture

### Extension Core (The "Dist" Files)
These files are the engine that runs in your browser. They are also duplicated in the `/dist` folder for clean production use.
- **`manifest.json`**: The extension's "instruction manual." Defines permissions, content scripts, and cross-browser compatibility settings.
- **`content.js`**: The primary logic. Contains the site profiles, the Scanner Engine, the mouseover event delegation, and the tooltip generation logic.
- **`styles.css`**: The visual heart of the project. Defines the "Perfect Grid" geometry, the Pecha Berry-inspired colors, and the typography (Verdana/Monaco).
- **`popup.html` / `popup.js`**: The user interface for the browser toolbar. Allows users to toggle tooltips on/off without refreshing the page.

### Data Libraries (JSON)
Generated from source code to ensure the extension remains lightweight and fast.
- **`pokemon.json`**: Name, Types, and HP/Atk/Def/SpA/SpD/Spe stats, plus the Limitless display-name aliases (see above) as extra keys onto the same records.
- **`moves.json`**: Name, Type, Category, Stats, Priority, `classifications` (official Champions labels, omitted when a move has none), and `contact`.
- **`items.json`**: Name and descriptive effect, plus `megas` on Mega Stones: the resulting Mega's name, types, stats and ability. Champions supplies all 88; Showdown fills in the 5 stones Champions lacks, and leaves the ability off where it only has a placeholder.
- **`abilities.json`**: Name and short description.
- **`natures.json`**: Stat Alignments — Champions' 21, not mainline's 25. Keyed on the full phrase (`Adamant Nature`), with the bare name and the raised and lowered stat. The file and the code keep the name *nature* because that is the key the pages themselves print.

### Development & Build Tools
- **`build.js`**: A custom Node.js script. Converts raw TypeScript source files (`.ts`) from Pokémon Showdown into the optimized `.json` libraries used by the extension, then mirrors every shipping file into `/dist`.
- **`fetch_limitless_aliases.js`**: Rebuilds `data files/limitless-aliases.json` by reading each species' display name off limitlessvgc.com. Build-time only — the extension never makes a network request.
- **`generate_icons.js`**: A Node.js canvas script used to programmatically generate the 16x16, 48x48, and 128x128 icons from the source Pecha Berry artwork.

### Design Archive (Concepts)
These files record the evolution of the UI and can be used for future reference:
- **`icon_concepts.html`**: A showcase of 12+ icon directions including the final "Pecha-Tech" hybrid.
- **`design_perfect_grid.html`**: The prototype for the final stat grid and ribbon system.
- **`design_highlight_showcase.html`**: A comparison of 9 different ways to underline and color terms on the page.
- **`design_showcase.html` / `design_p3_variations.html`**: Initial UI explorations based on the Rotom-Phone and Scarlet/Violet menus.

---

## 🛠 Developer Workflow

0. **Install tooling:** `npm install` (once).
1. **Update Data:** Drop new `.ts` files from the Showdown repository, and/or a newer `champions-logic.json` export, into `/data files` (the repo root also works) and run:
   - `npm run build` — rebuilds all five libraries, or
   - `node build.js moves items` — rebuilds only the named targets (`pokemon`, `moves`, `items`, `abilities`, `natures`, `all`). With no arguments it prompts interactively.
2. **Test:** Load the root folder as an "Unpacked Extension" in Chrome Developer Mode, or run `npm run run:firefox` to open a temporary Firefox profile with `/dist` loaded.
3. **Deploy:** The build copies all 13 shipping files into `/dist` automatically — use that folder for distribution. Pass `--no-dist` to skip the copy, or `node build.js sync` to refresh `/dist` after a code-only change.

The build also reports seven things that are otherwise silent, because each one fails at runtime in a way that looks like something else:

| Check | What it would look like if missed |
| --- | --- |
| A name appearing in more than one data library | One category silently shadows the other |
| A site under `content_scripts` but missing from `web_accessible_resources.matches` | The script loads, then fetches nothing — indistinguishable from "site not supported" |
| A data library missing from `web_accessible_resources.resources` | That category never appears anywhere |
| `manifest.json` disagreeing with `package.json` on the version | Browsers see no update |
| `browser_specific_settings.gecko.id` missing | Firefox keys `storage.sync` on the add-on ID, so the popup toggle does nothing — and Chrome ignores the key, so the bug is Firefox-only |
| A Champions-legal move missing from `moves-data.ts` (fatal) | The build walks the Showdown dex, so a Champions-only move would never be written at all — no tooltip, no error |
| An alias pointing at a species that no longer exists, or shadowing a real one (fatal) | The alias resolves to nothing, or hides the species it collides with |

### Publishing to addons.mozilla.org

```sh
npm run build            # or: node build.js sync
npm run lint:firefox     # the same validator AMO runs on upload
npm run package:firefox  # writes web-ext-artifacts/showdown_tooltips-<version>.zip
```

Upload that zip at [addons.mozilla.org/developers/addon/submit/distribution](https://addons.mozilla.org/developers/addon/submit/distribution). Bump the version in **both** `manifest.json` and `package.json` first — AMO rejects a re-upload of a version it has already seen, and the build fails if the two disagree.

`lint:firefox` reports one warning that is expected and safe to leave: `UNSAFE_VAR_ASSIGNMENT` on the `card.innerHTML` assignment in `content.js`. Everything interpolated there is either a hardcoded string or a value from the bundled JSON libraries; every piece of text that originates from the page is assigned through `textContent` or `createTextNode` instead. Worth saying so in the reviewer notes.

---

## 🔐 Permissions

- **`storage`** — remembers the single on/off toggle from the popup. Nothing else is stored, and nothing is ever sent anywhere; the extension makes no network requests.
- **Site access to `play.pokemonshowdown.com`, `replay.pokemonshowdown.com`, `pokepast.es`, `vrpastes.com`, `play.limitlesstcg.com`, `limitlessvgc.com`, and `standings.limitlessvgc.com`** — where the scanner runs. Each host is listed exactly (plus `www.`), so no other subdomain is granted access.
- **Site access to `file:///*`** — so the extension also works on replay `.html` files you have saved locally. Chrome keeps this switched **off** by default; it only applies if you turn on *Allow access to file URLs* for this extension in `chrome://extensions`. Firefox exposes no equivalent per-extension toggle, so if you rely on saved replays there, confirm it with `npm run run:firefox` opening an actual saved replay — a hand-written local page will show nothing whether or not the permission works, so it cannot tell you anything. If you never open saved replays, leave it off, or delete the two `file:///*` entries from `manifest.json`.

---

## 📝 Changelog

Version history is in [CHANGELOG.md](CHANGELOG.md).

---

## 📜 License

Released under the [MIT License](LICENSE).

The bundled Pokémon data is generated from [Pokémon Showdown](https://github.com/smogon/pokemon-showdown), which is also MIT licensed — see [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md) for the full attribution.

Pokémon and all related names are trademarks of Nintendo, Creatures Inc., and GAME FREAK Inc. This is an unofficial, non-commercial fan project with no affiliation to Nintendo, The Pokémon Company, Smogon, or Pokémon Showdown.

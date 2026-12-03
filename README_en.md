# 1 in 100 Billion

Draw one person from every human who ever lived — and see who you get.

[中文说明](README.md) · English

## Three editions

| Edition | Live | Notes |
| --- | --- | --- |
| New | <https://eric-thy.github.io/100bcards/> | every pack kind sits on the market shelf, claim any time with no limit; gifts unlimited |
| Original | <https://eric-thy.github.io/100bcards/original/> | the market restocks on a timer, three gifts a day |
| Multi-draw | <https://eric-thy.github.io/100bcards/multi/> | pick single or multi draws on the home screen (up to ten, capped by stock); a switch at the bottom turns multi-draw off |

## Features

- Open packs; every card has a pixel-art portrait and a six-axis radar chart
- Binder sorted by rarity, with favourites
- Market, trophies, levels, gifts, card sharing
- **Save export / import / reset** — carry your collection between browsers and devices
- 17 interface languages

## Running

No build step, no dependencies, no network requests.

- Online: <https://eric-thy.github.io/100bcards/>
- Local: open `index.html` directly (`original/index.html` for the original edition, `multi/index.html` for the multi-draw edition)

Progress, the collection and the language choice live in the browser's localStorage (key `human-archive-pixel-2`). Clearing browser data resets them; to move to another device, use Save data below.

## Save data

All three editions have a 📄 button in the bottom-left corner, next to the ⓘ info button. It moves the whole save between browsers and devices:

| Button | What it does |
| --- | --- |
| Export & copy | Packs the whole save (cards, binder, level and experience, packs, trophies, pity counters, language…) into one JSON blob and copies it to the clipboard |
| Download | Saves it as `100bcards-save-YYYYMMDD-HHMM.json` |
| Import this data | Paste the text, verify it, write it and reload |
| Choose file | Pick an exported JSON file instead |
| Clear data | Needs a second tap to confirm, then resets everything |

No account and no server: carry the text or the file to another device and import it; cards, levels and favourites come back as they were.

## Implementation

A single `index.html` holds all of the HTML, CSS and JavaScript: fonts are inlined as base64, cards and packs are drawn live with Canvas and WebGL, and the people data is baked into the script. Profiles, rarities and copy are all generated locally.

## Notes

- `privacy.html`, `contact.html`, `terms.html` and `site.css` are the companion static pages.
- Content and artwork from [100bcards.com](https://100bcards.com/) (Shenhu Xiaode).

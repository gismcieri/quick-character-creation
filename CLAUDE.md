# Quick Character Creation

A single-page app for making and playing level 1 D&D heroes on a phone. Hosted on GitHub Pages from `main`, root folder.

## How it is set up
- Everything is in `index.html`: styles, then the script, then built-in fonts at the very bottom. No build step, no libraries, no network requests. Keep it that way.
- The script has six numbered sections: game data, rules math, saved state, drawing helpers, screens, taps and typing.
- To change wording, spells, gear or numbers, edit section 1 only.
- The font block at the bottom is very long base64 text. Don't read or edit it.

## Rules choices
- Simplified 5e, level 1, proficiency bonus +2.
- Each class style has balanced ability scores: 17, 14, 14, 12, 10, 8. Background bonuses are already included.
- Players can roll instead: in the app (`digital`) or with real dice (`own`). `getScores()` puts the rolls in the same best-to-worst order as the balanced scores, then adds +2 to the highest and +1 to the third.
- Digital rolls are one try only, on purpose. Players can always switch back to balanced.
- Always read scores through `getScores()`, never straight from a style. Armor, health and spells all follow from it.
- Feats, weapon mastery, species subtypes and death saves are left out on purpose.
- If two sources give the same skill, the player gets an extra pick from all skills.

## Things to protect
- Players' heroes live in localStorage under `quick-character-creation`. Backup codes start with `QCC1.`. Don't rename existing ids in the game data, or saved heroes and codes will stop working.
- All typed text must go through `safe()` before it is put in the page.
- Enter must never submit or skip a step.
- This repo is public. Don't add adventure notes or story spoilers.

## Style
Plain, readable JavaScript over clever code. Test at 320 px and 375 px wide.

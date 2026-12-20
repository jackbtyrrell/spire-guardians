**[▶ Play Spire Guardians](https://jackbtyrrell.github.io/spire-guardians/)**

# Spire Guardians

A magic tower defense game for iPhone and iPad. Shadow monsters pour out of a portal and march toward the Crystal Spire. Build magic towers along the road to stop them!

## How to play

- Tap a tower at the bottom, tap a spot on the map, then tap the same spot again to build it.
- Tap a tower on the map to upgrade it. Every tower can get all of its upgrades.
- Press ▶ to send the next wave. Sending a wave early gives bonus gold.
- You have 20 lives and one second chance. Survive 30 waves and beat the Shadow Titan to win!

## What's in the game

- **5 maps:** Moonlit Meadow, Crystal Caves, Twin Falls, Ember Rift and Void Spiral, each harder than the last.
- **3 difficulties:** Easy, Normal and Hard. Harder modes give more points.
- **12 towers:** you start with Magic Bolt and Lightning, and a new one unlocks every 2 waves.

  | Tower | What it does |
  |---|---|
  | Magic Bolt | Fast magic zaps |
  | Lightning | Chains between monsters |
  | Fire | Exploding fireballs |
  | Ice | Slows, and freezes after 3 hits |
  | Gold Well | Extra gold every wave |
  | Poison Vine | Damage over time |
  | Stone Golem | Big stunning punches |
  | Shadow Curse | Extra damage, and sees invisible monsters |
  | Sun Beam | A laser that ramps up |
  | Wind | Pushes monsters back |
  | Rune Circle | Boosts nearby towers |
  | Summoner | Guardians that block the road |

- **8 upgrades per tower:** range, speed, more shots, damage, exploding, bouncing, pierce and critical hits.
- **Magic combos:**
  - Fire or Stone on a frozen monster: SHATTER
  - Lightning on a poisoned monster: SPREAD
  - Wind on a burning monster: FIRESTORM
  - Sun Beam on a cursed monster: ECLIPSE
- **8 kinds of monsters** plus a final boss: Shadow Blob, Speedy Imp, Armor Brute, Ghost, Bat Swarm, Splitter, Healer, Invisible and the Shadow Titan.
- **2 spells:** Meteor and Freeze.
- **Also:** game speeds of 1×, 2× and 3×, sound effects with a mute button, a high score list, and auto-save between waves.

## Play it on a phone or iPad

The game is a single web page with no build step. Host it with GitHub Pages:

1. In the repo, go to **Settings → Pages**.
2. Under **Branch**, pick `main` and `/ (root)`, then press **Save**.
3. After a minute it's live at `https://<username>.github.io/spire-guardians/`.

On iPhone or iPad, open that link in Safari, tap **Share → Add to Home Screen**, and it works like an app, even offline.

Note: GitHub Pages only works on private repos with a paid GitHub plan. On a free account, make the repo public first in **Settings → General → Danger Zone**.

## Files

- `index.html`: the whole game (HTML, CSS and JavaScript)
- `manifest.webmanifest`, `sw.js`, `icon-*.png`: make it installable and playable offline

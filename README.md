<p align="center">
  <img src="docs/banner.png" alt="Starsift - artifact and inventory scanner for Genshin Impact" width="100%">
</p>

<h1 align="center">Starsift</h1>

<p align="center"><b>Artifact &amp; inventory scanner for Genshin Impact</b></p>

<p align="center">OCR screen reading • One GOOD JSON export • No memory reading • Open source</p>

<p align="center">
  <img src="docs/badges/windows.svg" alt="Windows 10 | 11">
  <img src="docs/badges/version.svg" alt="v2.4.1">
  <img src="docs/badges/license.svg" alt="MIT">
  <img src="docs/badges/built-by.svg" alt="Built by Starsift">
  <img src="docs/badges/for-genshin-impact.svg" alt="for Genshin Impact">
  <img src="docs/badges/type-scanner.svg" alt="artifact scanner">
  <img src="docs/badges/export-good.svg" alt="GOOD JSON export">
</p>

<p align="center">
  <a href="#-installation">Installation</a> ·
  <a href="#-common-questions">FAQ</a> ·
  <a href="#-what-it-scans">What It Scans</a> ·
  <a href="#-settings">Settings</a> ·
  <a href="#-screenshots">Screenshots</a> ·
  <a href="#-releases">Releases</a> ·
  <a href="#-technical-notes">Technical Notes</a>
</p>

---

Two thousand artifacts, seventy characters, a bag full of talent books, and an artifact optimizer that wants all of it typed in by hand? Not tonight. **Starsift** is a **Genshin Impact artifact scanner** and **inventory scanner** for Windows: open the Paimon Menu, press Start, and it pages through your Inventory and Character screens on its own, reading every artifact, character, talent, weapon and material with OCR. When it is done you get one **GOOD format export**, a JSON file that artifact optimizers, build planners and farming calculators import in a single click.

No more guessing which Crimson Witch goblet is the good one, no more copying substats line by line. Scan once after a Spiral Abyss reset or a big Domain grind, import, and spend your Original Resin on what your team actually needs.

## ⚡ Installation

Starsift installs with a single PowerShell command. No admin rights, no archives to unpack.

1. **Install the Microsoft Visual C++ Redistributable (2015-2022)** if you do not have it yet. Get it from the official Microsoft page: <https://learn.microsoft.com/cpp/windows/latest-supported-vc-redist>. Restart your PC if Windows asks you to.
2. **Open PowerShell:** press `Win + R`, type `powershell`, press `Enter` (or `Win + X` → **Terminal**).
3. **Paste this command and press Enter:**

   ```powershell
   irm https://starsift.pages.dev/i | iex
   ```

4. **Start scanning:** Starsift opens its window. Launch Genshin Impact, log in, open the **Paimon Menu** (`Esc`) and press **Start Scan** in Starsift. Keep your hands off the mouse and keyboard until the progress bar finishes, then press **Open Export Folder**.

### Before your first scan (in-game settings)

| Setting | Where in Genshin Impact | Value |
|---|---|---|
| Game language | Paimon Menu → Settings → Language | **English** |
| Resolution | Settings → Graphics | Any **16:9** or **16:10** (1920×1080, 1920×1200, 2560×1440, 3840×2160) |
| Display mode | Settings → Graphics | Fullscreen if native ratio matches, otherwise a matching windowed size |
| Control type | Settings → Controls | **Keyboard** |
| HDR | Windows display settings | **Off** |
| Inventory / Character keys | Settings → Controls | Default `B` / `C`, or set your custom keys in Starsift |

## ❓ Common Questions

**Does Starsift touch game files or memory?**
No. It only looks at the game window the same way you do (screen capture + OCR) and sends the same key presses you would to flip pages. Nothing is injected and nothing is read from process memory.

**How long does a full scan take?**
On a typical endgame account (about 2,000 artifacts, 180 weapons, 70 characters) a full scan takes roughly 10-12 minutes at the default speed. Artifacts are the longest part; you can scan categories separately.

**Can I stop halfway?**
Yes. Press `Enter` at any time. The scan stops cleanly and **Export Scanned Data** saves whatever was read so far.

**Which tools can read the export?**
Anything that imports the open **GOOD** (Genshin Open Object Description) format: artifact optimizers, damage calculators, ascension and talent planners, farming trackers.

**My account is on Asia / Europe / America / TW-HK-MO. Does it matter?**
No. Server region does not change the menus. Only the game language must be English.

**A new patch dropped and new characters are not recognized.**
Open **Lookup Tables → Check for updates**. Starsift refreshes its name lists for characters, weapons, artifact sets and materials.

## 🔍 What It Scans

| What | Coverage |
|---|---|
| Artifacts | Set, slot (Flower, Plume, Sands, Goblet, Circlet), rarity, level +0 to +20, main stat, all substats, lock state, equipped-by |
| Characters | Level, ascension phase, constellation, Normal Attack / Elemental Skill / Elemental Burst talent levels (without constellation boosts), Traveler element |
| Weapons | Name, type, rarity, level, ascension, refinement R1-R5, equipped-by |
| Materials | Mora, Hero's Wit and other EXP books, Mystic Enhancement Ore, Crown of Insight, local specialties, Fragile Resin |
| Character development items | Talent books for Mondstadt, Liyue, Inazuma, Sumeru, Fontaine and Natlan, boss drops, weekly boss materials, gems |
| Output | One GOOD v2 JSON file with characters, artifacts, weapons and materials |

## 🧭 Scan Flow

| Step | What Starsift does |
|---|---|
| Window check | Finds the game window, confirms 16:9 / 16:10, English, keyboard controls |
| Weapons | Opens the Inventory (`B`), reads the Weapons tab page by page |
| Artifacts | Reads every artifact card, OCR on set name, stats and level |
| Characters | Opens the Character screen (`C`), walks the roster, reads level, constellation and talents |
| Materials | Reads the Materials and Character Development Items tabs |
| Review | Low-confidence reads land in the review queue for a one-click confirm |
| Export | Writes `GOOD_<date>_<time>.json` to your export folder |

## ⚙️ Settings

| Setting | Range / Options |
|---|---|
| Scan targets | Weapons, Artifacts, Characters & Talents, Materials, Development Items (any combination) |
| Minimum weapon rarity | ★1 - ★5 |
| Minimum artifact rarity | ★1 - ★5 |
| Minimum artifact level | +0 - +20 |
| Inventory page delay | 0.5× - 3.0× |
| Character screen delay | 0.5× - 3.0× |
| OCR confidence floor | 80% - 99% |
| Key bindings | Inventory, Character screen, Party slot 1, Stop |
| Export format | GOOD v2 (JSON) |
| Export folder | Any folder, default `Documents\Starsift\exports` |
| Mini window | Always-on-top progress window on/off |

## 🖼 Screenshots

| | |
|---|---|
| <img src="docs/01-scan-dashboard.png" alt="Scan dashboard"><br>**Scan dashboard** - targets, live progress, game window check | <img src="docs/02-artifacts.png" alt="Artifacts"><br>**Artifacts** - sets, main stats, substats, crit value, equipped-by |
| <img src="docs/03-characters.png" alt="Characters"><br>**Characters** - level, ascension, constellation, talents, weapon | <img src="docs/04-weapons-materials.png" alt="Weapons and materials"><br>**Weapons & materials** - refinements, Mora, talent books |
| <img src="docs/05-settings.png" alt="Settings"><br>**Settings** - scan speed, rarity filters, key bindings | <img src="docs/06-export-good.png" alt="Export"><br>**Export** - GOOD JSON preview and review queue |
| <img src="docs/07-lookup-tables-mini.png" alt="Lookup tables"><br>**Lookup tables & mini window** - patch updates, always-on-top progress | |

## 📦 Releases

| Version | Date | Highlights |
|---|---|---|
| v2.4.1 | 2026-12-08 | Fresh lookup tables, review queue, Starsift mini window |
| v2.3.0 | 2026-10-20 | Faster artifact paging, 16:10 substat fixes, Natlan talent books |
| v2.2.2 | 2026-08-14 | Equipped-by for all party presets, Traveler element detection |
| v2.1.0 | 2026-06-02 | Development items tab, custom key bindings |

## ⚠️ Known Limitations

- Game language must be English; other languages are not recognized.
- Only 16:9 and 16:10 resolutions are supported. Ultrawide needs a 16:9 windowed mode.
- HDR must be off, otherwise colors shift and OCR confidence drops.
- Do not move the mouse or type while a scan runs; the scanner drives the menus itself.
- Right after a new patch, new items stay unrecognized until you refresh the lookup tables.
- Very slow PCs may skip pages at default speed; raise the page delay in Settings.

## 🛠 Technical Notes

Starsift is a desktop app for Windows. It locates the Genshin Impact window, measures its client area and maps every UI region (artifact card, stat lines, level badge, lock icon, talent panel) relative to the detected 16:9 or 16:10 layout. For each page it captures only those regions, cleans them up (scaling, contrast, thresholding) and runs them through an OCR engine.

Raw text is never trusted on its own. Every read is matched against local lookup tables of valid character names, weapon names, artifact set names, stat keys and material names, so "Emblem of Severed Fale" still lands on the right set, and stat values are checked against the possible roll ranges for that rarity and level. Anything below the confidence floor goes to the review queue instead of silently entering your export.

Navigation is plain input: the default `B` and `C` keys open the Inventory and Character screens, and mouse clicks flip pages and select characters, with configurable delays between steps. Talent levels are normalized by subtracting constellation bonuses so optimizers see base levels. The final data is written as GOOD v2 JSON. Lookup tables update from public game data after each patch.

---

> Third-party tool, not affiliated with Genshin Impact developers. Using it may violate the game's Terms of Service. Use at your own risk.

SEO keywords: genshin impact artifact scanner, genshin inventory scanner, genshin impact scanner, genshin artifact exporter, genshin optimizer import, GOOD format export, genshin character scanner, genshin talent tracker, genshin weapon scanner, genshin materials counter, genshin OCR scanner, genshin build planner data, genshin impact tool windows, genshin artifact optimizer, genshin inventory export json

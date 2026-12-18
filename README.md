<div align="center">

<a href="https://cdn.jsdelivr.net/gh/FPL-Analyzer/FPL-Analyzer-kits@main/media/showcase.mp4">
  <picture>
    <source media="(prefers-reduced-motion: reduce)" srcset="media/poster.png">
    <img src="media/preview.webp" width="100%" alt="FPL Analyzer Kits, 2026/27. Watch the 20-second showcase.">
  </picture>
</a>

**Illustrated Premier League shirts for fantasy squads, player cards and match graphics.**<br>
Club colours and patterns, without crests, sponsors or manufacturer logos.

<a href="GALLERY.md"><img alt="20 clubs" src="https://img.shields.io/badge/clubs-20-ffc52b?style=flat-square&amp;labelColor=212126"></a>
<a href="manifest.json"><img alt="108 SVG kits" src="https://img.shields.io/badge/SVG_kits-108-ffc52b?style=flat-square&amp;labelColor=212126"></a>
<a href="LICENSE"><img alt="MIT license" src="https://img.shields.io/badge/license-MIT-ffc52b?style=flat-square&amp;labelColor=212126"></a>
<a href="https://github.com/FPL-Analyzer/FPL-Analyzer-kits/stargazers"><img alt="GitHub stars" src="https://img.shields.io/github/stars/FPL-Analyzer/FPL-Analyzer-kits?style=flat-square&amp;labelColor=212126&amp;color=ffc52b&amp;logo=github"></a>

[**Watch the film (20s)**](https://cdn.jsdelivr.net/gh/FPL-Analyzer/FPL-Analyzer-kits@main/media/showcase.mp4) · [**MP4**](https://raw.githubusercontent.com/FPL-Analyzer/FPL-Analyzer-kits/main/media/showcase.mp4) · [**Browse all kits**](GALLERY.md) · [**Download SVG or PNG**](https://kits.fpl-analyzer.com/library) · [**Get the ZIP**](https://github.com/FPL-Analyzer/FPL-Analyzer-kits/archive/refs/heads/main.zip)

</div>

## One club, five shirts

Every club has three outfield shirts and two goalkeeper shirts. If two teams wear similar colours, switch one to its away or third kit. Here’s the full set for Crystal Palace.

| [Home](Home%20kits/) | [Away](Away%20kits/) | [Third](Third%20kits/) | [Goalkeeper](GKP%20kits/) | [Away goalkeeper](GKP%20kits/) |
| :---: | :---: | :---: | :---: | :---: |
| <a href="Home%20kits/CRY.svg"><img src="Home%20kits/CRY.svg" width="125" alt="Crystal Palace white home shirt with a red and blue sash"></a> | <a href="Away%20kits/CRY_AWAY.svg"><img src="Away%20kits/CRY_AWAY.svg" width="125" alt="Black away shirt with red and blue trim"></a> | <a href="Third%20kits/CRY_THIRD.svg"><img src="Third%20kits/CRY_THIRD.svg" width="125" alt="Red and blue lightning pattern"></a> | <a href="GKP%20kits/CRY_GK.svg"><img src="GKP%20kits/CRY_GK.svg" width="125" alt="Green goalkeeper shirt"></a> | <a href="GKP%20kits/CRY_AWAY_GK.svg"><img src="GKP%20kits/CRY_AWAY_GK.svg" width="125" alt="Orange away goalkeeper shirt"></a> |

## Special editions

The [eight special editions](GALLERY.md#special-editions) include Brighton’s 125th anniversary shirt, Chelsea’s pre-match kit and Liverpool’s Gold Leaf design. Select a shirt to open the SVG.

<p align="center">
  <a href="Special%20kits/BHA_125.svg"><img src="Special%20kits/BHA_125.svg" width="11%" alt="Brighton 125th anniversary"></a>
  <a href="Special%20kits/CHE_PREMATCH.svg"><img src="Special%20kits/CHE_PREMATCH.svg" width="11%" alt="Chelsea pre-match"></a>
  <a href="Special%20kits/COV_PINK.svg"><img src="Special%20kits/COV_PINK.svg" width="11%" alt="Coventry Pink"></a>
  <a href="Special%20kits/LIV_SPZL.svg"><img src="Special%20kits/LIV_SPZL.svg" width="11%" alt="Liverpool SPZL"></a>
  <a href="Special%20kits/LIV_GOLD_LEAF.svg"><img src="Special%20kits/LIV_GOLD_LEAF.svg" width="11%" alt="Liverpool Gold Leaf"></a>
  <a href="Special%20kits/MCI_ESPORTS.svg"><img src="Special%20kits/MCI_ESPORTS.svg" width="11%" alt="Manchester City Esports"></a>
  <a href="Special%20kits/MCI_SPECIAL.svg"><img src="Special%20kits/MCI_SPECIAL.svg" width="11%" alt="Manchester City Special"></a>
  <a href="Special%20kits/MUN_SPZL.svg"><img src="Special%20kits/MUN_SPZL.svg" width="11%" alt="Manchester United SPZL"></a>
</p>

## Use a kit

Choose a shirt in the [live library](https://kits.fpl-analyzer.com/library) to preview it on a pitch or download it as an SVG or PNG. To display a shirt on your site, use its SVG URL directly.

```html
<img src="https://kits.fpl-analyzer.com/kits/CRY_THIRD.svg"
     alt="Crystal Palace third kit" width="64" height="64">
```

For a squad view, start with the team’s FPL `short_name` and add the shirt suffix.

| Home | Away | Third | GK home | GK away |
| --- | --- | --- | --- | --- |
| `CRY.svg` | `CRY_AWAY.svg` | `CRY_THIRD.svg` | `CRY_GK.svg` | `CRY_AWAY_GK.svg` |

The [JSON manifest](manifest.json) lists every shirt by club, including special editions. Use `path` for the file in this repository or `url` for the hosted SVG.

<details>
<summary>Find a shirt by ID with JavaScript</summary>

```js
// Run from the repository root on a local web server.
const response = await fetch("./manifest.json");
const { clubs } = await response.json();
const kits = clubs.flatMap(club => club.kits);
const shirt = kits.find(kit => kit.id === "LIV_GOLD_LEAF");

console.log(shirt.path); // Special kits/LIV_GOLD_LEAF.svg
console.log(shirt.url);  // https://kits.fpl-analyzer.com/kits/LIV_GOLD_LEAF.svg
```

</details>

## Star history

<p align="center">
  <a href="https://www.star-history.com/#FPL-Analyzer/FPL-Analyzer-kits&amp;Date">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/svg?repos=FPL-Analyzer/FPL-Analyzer-kits&amp;type=Date&amp;theme=dark">
      <img width="680" src="https://api.star-history.com/svg?repos=FPL-Analyzer/FPL-Analyzer-kits&amp;type=Date" alt="GitHub stars for FPL Analyzer Kits over time">
    </picture>
  </a>
</p>

## License and feedback

The kits are available under the [MIT license](LICENSE). Keep the copyright and license notice with your copy. A link to [FPL Analyzer](https://www.fpl-analyzer.com/) is appreciated.

[Report a kit issue](https://github.com/FPL-Analyzer/FPL-Analyzer-kits/issues/new) with the shirt ID and a screenshot so we can reproduce it.

---

<p align="center">
  <a href="https://www.fpl-analyzer.com/"><strong>FPL Analyzer</strong></a> &nbsp; · &nbsp;
  <a href="https://x.com/FPL_Analyzer_">X</a> &nbsp; · &nbsp;
  <a href="https://www.instagram.com/fplanalyzer">Instagram</a> &nbsp; · &nbsp;
  <a href="https://www.youtube.com/@FPLAnalyzer">YouTube</a>
</p>

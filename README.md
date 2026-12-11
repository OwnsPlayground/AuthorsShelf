# Author’s Shelf

A local-first, illustrated bookshelf and reading space for writers.

This repository contains the completed **Web Edition (v0.14.10)** and will be used for the upcoming **Obsidian plugin (starting at v1.0.0)**.

## Web Edition · Animated Demo

### An illustrated bookshelf for your stories

<img src="./docs/media/AuthorsShelf-README-Demo.gif" alt="Author’s Shelf interactive bookshelf and 3D book preview" width="480">

Browse your personal library as a collection of illustrated books. Hover to explore, pull a book out of the shelf, view its cover in 3D, and open it for reading. Book covers are customizable, with a focus on a calm, tactile, hand-crafted feel.

### Three art styles, multiple ways to arrange

<table>
  <tr>
    <td width="50%" align="center" valign="top">
      <img src="./docs/media/AuthorsShelf-Styles-and-Layouts-Clean.gif" alt="Author’s Shelf: three art styles and bookshelf layouts" width="320"><br>
      <sub>Art styles &amp; bookshelf layouts</sub>
    </td>
    <td width="50%" align="center" valign="top">
      <img src="./docs/media/AuthorsShelf-Reading-Modes.gif" alt="Author’s Shelf: paginated book reading and continuous scrolling" width="320"><br>
      <sub>Two reading modes</sub>
    </td>
  </tr>
</table>

Switch between three visual modes and three library layouts:

- **Upright bookshelf** — stand books together on a continuous shelf and unfold a cover before opening it.
- **Mixed bookshelf** — combine upright books and horizontal stacks; use arrangement mode to drag and reposition books.
- **Creation timeline** — browse works grouped by their creation dates, newest first.

Read in **paginated mode** for a book-like page-turning experience, or switch to **continuous scroll mode** to read chapters in a flowing layout.

Other Web Edition features include local folder import for manuscript chapters, a customizable reading experience, book-cover design options, and local reading progress.

## Web Edition

The standalone web app lives in [`web/`](./web/).

- [Open the web app source](./web/index.html)
- [Standalone reader](./web/reader.html)
- [Web Edition documentation and changelog](./web/README.md)

To run it, download the files in `web/` into the **same local directory**, then open `index.html` in desktop **Google Chrome or Microsoft Edge**. No installation or external service is required. Safari is not a supported testing target for this edition.

Features include three illustration modes, upright/stacked/mixed bookshelf layouts, adjustable shelf arrangement, interactive 3D book previews, a creation timeline, local folder import, and reading modes. Some browser permissions and local persistence behaviors depend on the browser. See the web documentation for implementation limitations.

## Versioning

| Version | Edition | Status |
| --- | --- | --- |
| v0.0.0–v0.14.10 | Standalone Web Edition | Frozen development baseline |
| v1.0.0+ | Obsidian Plugin | Planned |

The Obsidian edition is **not included yet**.

## Privacy and source material

Author’s Shelf is designed for local use. The published source does not contain anyone's personal manuscripts, annotations, reading history, or browser storage. **Do not commit your own novel folders, exports, or backups to this public repository.**

The web implementation aims to keep manuscript text local and avoid remote services. This is a design goal, **not a completed independent privacy/security audit**. Consult [the web documentation](./web/README.md) for known limitations.

## License

No open-source license has been selected yet. Until one is added, this repository does not grant an open-source license to reuse or redistribute its code.
<p>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="tympan-logo-dark.svg">
    <img src="tympan-logo.svg" alt="Tympan" height="44">
  </picture>
</p>

# Formally verified typesetting for agents

**Tympan** and **Frisket** are a paired open-source publishing toolchain built for agents and engineers who refuse to ship broken diagrams, overflowing documents, or mangled slide decks. On a hand printing press, the *tympan* holds the sheet in exact register and the *frisket* folds over it to keep margins clean and stray ink off the page.

[**Website & Gallery →**](https://tympan-dev.github.io/) · [Tympan](https://github.com/tympan-dev/tympan) · [Frisket](https://github.com/tympan-dev/frisket) · [Tympan RFCs](https://github.com/tympan-dev/tympan/tree/main/docs/rfcs) · [Frisket RFCs](https://github.com/tympan-dev/frisket/tree/main/docs/rfcs)

---

## The toolchain

| Tool | What it sets | Output formats | Formal verification |
|---|---|---|---|
| **[Tympan](https://github.com/tympan-dev/tympan)** (`v0.10.0`) | Diagrams, sequences, timelines, charts, slots cards, parametric packs & auto-arranged grids (`tympan arrange`, `tympan mcp`) | Outlined & selectable-WOFF2 SVG, pixel-snapped PNG, animated GIF, checked in-process `Drawing` | **53** Lean 4 kernel claims (`141` mutants killed, `0` panics, `0` unsafe) + **5 Alloy 6** & **4 TLA+** specs |
| **[Frisket](https://github.com/tympan-dev/frisket)** (`v0.6.0`) | Checked documents, 2-column academic papers, and Swiss 16:9 slide decks with native in-process vector Tympan figures | Vector PDF, pure-Rust `.pptx`, HTML Diff-Hunk Workbench, comment-safe Google Docs & Slides (`@OnlyCurrentDoc`), deterministic `.typ` | **26** Lean 4 kernel claims (`26` mutants killed, `0` panics, `0` unsafe, zero ratchet debt) + **3 Alloy 6** & **3 TLA+** specs |

Both projects share an exact integer unit law (`1 in = 3,657,600 sub = 4 EMU`), the built-in APCA-checked typography kits (`Inter`, `JetBrains Mono`, `Source Serif 4`), pure star crate architectures enforced by [Tauten](https://github.com/tauten-dev/tauten) `v2.1.0`, and structured JSON reports with tried fixes so an agent that cannot see the rendered page still knows exactly what did not fit.

---

<p>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/tympan-dev/tympan/main/gallery/showcase/renders/foundry.dark.svg">
    <img src="https://raw.githubusercontent.com/tympan-dev/tympan/main/gallery/showcase/renders/foundry.light.svg" alt="Botanical Atlas Publishing Foundry drawn by Tympan 0.10.0 with adaptive nine-slice scallop cloud backdrop, framed floating legend card, slots card with footer hairline, and certified curves.">
  </picture>
</p>

<sub>Drawn by Tympan 0.10.0 from <a href="https://github.com/tympan-dev/tympan/blob/main/gallery/showcase/foundry.toml">foundry.toml</a>. Explore diagrams, documents, and 16:9 slide decks at <a href="https://tympan-dev.github.io/gallery.html">tympan-dev.github.io</a>.</sub>

## Install

```sh
# Tympan (Linux x86_64 static binary, SHA-256 verified)
curl -fsSL https://tympan-dev.github.io/install.sh | sh
```

All repositories under `tympan-dev` are open source under the MIT licence.

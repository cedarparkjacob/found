# found

A research library of open-source projects worth studying and adapting in Ludden projects.

The goal is to make source code easy to inspect and reuse—not to make these projects runtime dependencies of Ludden sites.

## Source snapshots already included

### Forest / WebGPU environment

- **Local source:** [`forest/`](forest/)
- **Upstream:** [Noniv/abyssal-garden](https://github.com/Noniv/abyssal-garden)
- **License:** MIT; original LICENSE is included.
- **Pinned upstream revision:** `a596354eff400d458bc2aeb9bdf5e0a9734b2bcf`
- **Why:** Original source behind the Forest Flight adaptation at [ludden.uk/forest](https://ludden.uk/forest/). Useful for WebGPU rendering, procedural environments, shaders, and interactive background effects.
- **Contents:** HTML build, readable source, build scripts, package files, README, prompt, and license.

### CrossPiX

- **Local source:** [`crosspix/`](crosspix/)
- **Upstream:** [msfstef/CrossPiX](https://github.com/msfstef/CrossPiX)
- **License:** GPL-3.0; original LICENSE is included.
- **Pinned upstream revision:** `e89cfb8e73aea5f12d355a7f376327fd9e588ea1`
- **Why:** Image-to-cross-stitch pattern generation, color quantization, DMC thread matching, and PDF export. Particularly relevant to the Ludden cross-stitch project.
- **Contents:** React application source, color mapper, pixelator, pattern maker, PDF generator, DMC mapping utilities, package files, and license. Some binary assets from upstream (such as sample images and icons) are not included in this source-focused snapshot.
- **License note:** GPL-3.0 obligations apply when distributing this code or derivative works. Review before incorporating it into another project.

## Reference projects

These folders contain project notes and direct upstream links, not full copies of the upstream source. This keeps large projects and projects with separately licensed assets from bloating this repository. Open the linked GitHub repository to browse the complete source.

### Pixelit and cross-stitch image processing

- [`dithermark/`](dithermark/) — [allen-garvey/dithermark](https://github.com/allen-garvey/dithermark). MIT. Image dithering, color quantization, WebGL processing, and offline builds.
- [`image-to-pixel/`](image-to-pixel/) — [Tezumie/Image-to-Pixel](https://github.com/Tezumie/Image-to-Pixel). MIT declared in package metadata. Image/video pixelation, palette reduction, dithering, WebGL shaders, CPU fallback, and sprite-sheet workflows.
- [`embroiderly/`](embroiderly/) — [embroidery-space/embroiderly](https://github.com/embroidery-space/embroiderly). GPL-3.0-or-later application source; docs and bundled assets have separate licenses. Full cross-stitch design workflow, editing, symbols, thread palettes, and exports.

### Ludden mini-games and classroom activities

- [`phaser/`](phaser/) — [phaserjs/phaser](https://github.com/phaserjs/phaser). MIT. Browser game framework for rendering, animation, scenes, physics, and input.
- [`memory-game/`](memory-game/) — [taniarascia/memory](https://github.com/taniarascia/memory). MIT. Small vanilla-JavaScript memory game with shuffling, matching, flips, and turn logic.
- [`rhova/`](rhova/) — [Cereal38/rhova](https://github.com/Cereal38/rhova). MIT. Real-time quiz rooms, room codes, QR joining, and multiplayer quiz flow.

### Crackpacks / Pokémon and MTG

- [`mtgjson/`](mtgjson/) — [mtgjson/mtgjson](https://github.com/mtgjson/mtgjson). MIT. Structured Magic card and set data plus dataset build scripts. Card artwork and underlying third-party IP remain separate.
- [`pokecollect/`](pokecollect/) — [Trust1509/pokecollect](https://github.com/Trust1509/pokecollect). MIT. Pokémon collection grid, binders, catalog, card scanning, OCR, and statistics.
- [`mtg-librarian/`](mtg-librarian/) — [kellenwhitaker/MTG-Librarian](https://github.com/kellenwhitaker/MTG-Librarian). GPL-3.0. MTG collection management, deck editing, simulator, pricing history, and import/export.

### Ludden file storage

- [`filegator/`](filegator/) — [filegator/filegator](https://github.com/filegator/filegator). MIT. Nested folders, file navigation, permissions, bulk downloads, and S3-compatible storage. Current v8 is a Go server application, not a drop-in Cloudflare Worker frontend.

### MTG draft simulator

- **Upstream:** [Senryoku/Draftmancer](https://github.com/Senryoku/Draftmancer)
- **License:** MIT
- **Pinned upstream revision reviewed:** `2c5e5ba865e9d1ef16b2eae78a940f548ad86fa8`
- **Why:** Multiplayer MTG draft and sealed simulator. Relevant to Crackpacks and future MTG limited-format tools.
- **Collection plan:** Keep as a separate fork/reference rather than copying the full repository here; its repository is very large.

## License and reuse reminders

- MIT projects generally allow reuse when the required copyright and license notices are retained.
- GPL projects have additional obligations when distributing derivative works. Review those obligations before incorporating GPL code into a distributed Ludden project.
- A repository's code license does not automatically cover bundled fonts, images, card artwork, sample patterns, datasets, or third-party dependencies.
- Check the upstream license and current revision before actually reusing code; these notes are a research index, not legal advice.

## Adding another project

For every source snapshot, record:
1. Original repository URL and author.
2. License and required notices.
3. Exact commit SHA copied.
4. Which Ludden project it may help and what ideas/code are relevant.
5. Whether it is a full source snapshot, a fork, or only a reference.

Prefer permissively licensed projects (MIT, BSD, Apache-2.0) when code may be adapted into Ludden projects with different licenses.
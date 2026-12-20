# found

A research library of open-source projects worth studying and adapting in Ludden projects.

The goal is to make source code easy to inspect and reuse—not to make these projects runtime dependencies of Ludden sites.

## How this repository is organized

- Small, useful projects: keep a source snapshot in its own folder, with the upstream URL, pinned revision, license, and attribution.
- Large applications: keep a separate GitHub fork or clone and store a reference page here. This avoids bloating this repository.
- When adapting code, preserve the original license and copyright notices, and check the license before copying code into a Ludden project.

## Projects to collect

### Forest / WebGPU environment

- **Upstream:** [Noniv/abyssal-garden](https://github.com/Noniv/abyssal-garden)
- **License:** MIT
- **Why:** Original source behind the Forest Flight adaptation at [ludden.uk/forest](https://ludden.uk/forest/). Useful for WebGPU rendering, procedural environments, shaders, and interactive background effects.
- **Pinned upstream revision:** `a596354eff400d458bc2aeb9bdf5e0a9734b2bcf`
- **Collection plan:** Add a source snapshot under `forest/`, retaining its LICENSE and attribution.

### Draftmancer

- **Upstream:** [Senryoku/Draftmancer](https://github.com/Senryoku/Draftmancer)
- **License:** MIT
- **Why:** Multiplayer MTG draft and sealed simulator. Relevant to Crackpacks and future MTG limited-format tools.
- **Pinned upstream revision:** `2c5e5ba865e9d1ef16b2eae78a940f548ad86fa8`
- **Collection plan:** Keep as a separate fork/reference rather than copying the full repository here; its repository is very large. Add selected source excerpts or smaller components here only when useful, with attribution.

### CrossPiX

- **Upstream:** [msfstef/CrossPiX](https://github.com/msfstef/CrossPiX)
- **License:** GPL-3.0
- **Why:** Image-to-cross-stitch pattern generation, color quantization, DMC thread matching, and PDF export. Relevant to the Ludden cross-stitch project.
- **Pinned upstream revision:** `e89cfb8e73aea5f12d355a7f376327fd9e588ea1`
- **Collection plan:** Add a source snapshot under `crosspix/`, retaining its GPL-3.0 license and notices. Any derivative distribution must comply with GPL-3.0.

## Adding another project

Before adding a project, record:

1. Original repository URL and author.
2. License and required notices.
3. Exact commit SHA copied.
4. Which Ludden project it may help and what ideas/code are relevant.
5. Whether it is a full snapshot, a fork, or only a reference.

Prefer permissively licensed projects (MIT, BSD, Apache-2.0) when code may be adapted into Ludden projects with different licenses. Review GPL and other copyleft obligations before incorporating code into a distributed project.

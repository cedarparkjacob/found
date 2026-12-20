# found

A research library of open-source projects worth studying and adapting in Ludden projects.

The goal is to make source code easy to inspect and reuse—not to make these projects runtime dependencies of Ludden sites.

## Projects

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

### Draftmancer

- **Upstream:** [Senryoku/Draftmancer](https://github.com/Senryoku/Draftmancer)
- **License:** MIT
- **Pinned upstream revision reviewed:** `2c5e5ba865e9d1ef16b2eae78a940f548ad86fa8`
- **Why:** Multiplayer MTG draft and sealed simulator. Relevant to Crackpacks and future MTG limited-format tools.
- **Collection plan:** Keep as a separate fork/reference rather than copying the full repository here; its repository is very large. The original source remains available at the upstream link.

## Adding another project

For every new project, record:

1. Original repository URL and author.
2. License and required notices.
3. Exact commit SHA copied.
4. Which Ludden project it may help and what ideas/code are relevant.
5. Whether it is a full source snapshot, a fork, or only a reference.

Prefer permissively licensed projects (MIT, BSD, Apache-2.0) when code may be adapted into Ludden projects with different licenses. Review GPL and other copyleft obligations before incorporating code into a distributed project.

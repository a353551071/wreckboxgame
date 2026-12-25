# Wreckbox Game Online & .wmod Guide Hub

Play **Wreckbox (v2.3)** directly in your browser and explore English/Spanish/Portuguese guides for weapons, controls, and custom `.wmod` mods.

- **Live Site**: [wreckboxgame.com](https://wreckboxgame.com/)
- **Wreckbox Mods (.wmod) Hub & AI Builder**: [wreckboxgame.com/mods/](https://wreckboxgame.com/mods/)
- **5 Bomb Types & Disasters Guide**: [wreckboxgame.com/guides/weapons-and-bombs/](https://wreckboxgame.com/guides/weapons-and-bombs/)
- **English Language Switch & Hotkeys (`H`, `T`, `P`, `R`)**: [wreckboxgame.com/guides/controls-and-english/](https://wreckboxgame.com/guides/controls-and-english/)
- **v2.3 Update Notes**: [wreckboxgame.com/updates/v2-3/](https://wreckboxgame.com/updates/v2-3/)

## Architecture Highlights

- **Astro 5 + Tailwind CSS v4** static generation (19 localized routes across `en`, `es`, and `pt` with reciprocal `hreflang` tags).
- **Zero-Bloat Media**: Official v2.3 gameplay video (`youtube-nocookie.com`) loads via a click-to-play facade so initial LCP stays fast.
- **Official Attribution**: Embeds the creator's authorized [itch.io](https://itslamba.itch.io/wreckbox) web build without re-hosting base game binaries.

# Grandma-s-tips
# StitchLab

> Open source, AI-powered portal to create, personalize and learn knitting, crochet and cross-stitch projects, with step-by-step 3D tutorials.

**Status:** early stage / planning. The vision below is the roadmap, not a list of finished features. Contributions and ideas are welcome.

## Why this project

Knitting, crochet and cross-stitch resources are scattered across videos, blogs, paid courses and old magazines. Patterns are hard to adapt (different size, yarn or colors), and old paper magazines are locked in scans that nobody can easily reuse. StitchLab aims to be a free, open and friendly place where anyone can learn the craft and make patterns their own.

## Planned features

- **Photo to pattern:** upload a photo (a garment, a drawing, a motif) and get a customizable pattern.
- **Magazine to project:** turn scans or photos of old magazine patterns into clean, editable, step-by-step projects.
- **Personalization:** adjust size, yarn weight, hook/needle size, colors and stitch count.
- **3D step-by-step tutorials:** visual guides that show each stitch and each row as you go.
- **Beginner guide:** stitch glossary, techniques and starter projects, free and translatable.
- **Craft support:** crochet, knitting and cross-stitch.
- **Later (to be decided):** a community area and a shop with additional projects.

## Tech stack

- **Hosting:** [Cloudflare](https://www.cloudflare.com/) (Workers, Pages, R2, D1 and Workers AI as needed)
- **Infrastructure as code:** [Alchemy](https://alchemy.run/) (TypeScript)
- **AI:** vision and language models for image analysis, pattern generation and text parsing
- **3D:** web-based 3D rendering for interactive tutorials (e.g. Three.js)
- **Frontend:** TypeScript web app

The stack may evolve as the project grows.

## Getting started

```bash
git clone https://github.com/<your-username>/stitchlab.git
cd stitchlab
npm install
```

Create a `.env` file with your Cloudflare credentials (see `.env.example` once available), then deploy with Alchemy:

```bash
npx alchemy deploy
```

Local development:

```bash
npm run dev
```

## Roadmap

- [ ] Beginner guide (crochet basics, stitch glossary)
- [ ] Project structure and Alchemy deployment on Cloudflare
- [ ] Pattern data format (rows, stitches, colors, sizes)
- [ ] Photo to pattern prototype
- [ ] Magazine scan to pattern prototype
- [ ] 3D step-by-step viewer
- [ ] Knitting and cross-stitch support
- [ ] Community and translations
- [ ] Optional shop with extra projects

## A note on copyright

Magazine patterns are often protected by copyright. StitchLab is intended for patterns you own, public domain material, or content shared with permission. Please do not upload or share protected patterns you do not have the right to use.

## Contributing

Contributions are welcome: code, documentation, translations, pattern designs, bug reports and ideas. Open an issue to discuss a change, then send a pull request.

## License

- Code: MIT License
- Guides and written content: CC BY-SA 4.0

## Support

If you find this project useful, star the repository and share it with other makers.

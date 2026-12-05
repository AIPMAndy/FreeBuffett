# FreeBuffett

A free, bilingual, source-linked research toolkit for learning from Warren Buffett's published work and making more disciplined business decisions. Independent, unofficial, no investment recommendations.

## Run locally / 本地运行

Open `index.html` in a browser, or run `python3 -m http.server 8000` in this directory and visit `http://localhost:8000`.

## v0.1.0

- EN / 简体中文 interface
- Search and filter nine curated source records (seven verified individual annual-letter URLs and two collection links)
- Six independently written study cards with source references
- Private decision journal with local storage and Markdown export
- Responsive static HTML; no backend, API keys, external runtime dependencies or tracking

## Sources & limitations

- [Warren Buffett Through the Years](https://12mv2.com/wp-content/uploads/2023/05/web_v31.pdf#page=1), compiled by Kevin G; [compiler's site](https://12mv2.com/compilations/). The web-indexed 2023 edition's table of contents was inspected. The PDF itself could not be downloaded or rendered in the development environment, so this release is a curated entry point, not a comprehensive full-text index.
- [Berkshire Hathaway's official annual-letter index](https://www.berkshirehathaway.com/letters/letters.html), listing 1977–2024. The seven individual URLs in this release were resolved from that index. Study cards refer to the 1977, 1983, 1996, 2022 and 2024 letters.
- The project does not rehost or translate the complete compilation or letters. Source documents remain subject to their respective rights. MIT applies only to original project code and original project materials, not external documents, names or marks.
- Local browser storage is not an encrypted backup. Export records before clearing browser data.

## Publish on GitHub Pages

Create a public repository named `FreeBuffett`, upload the contents of this folder at its root, then enable **Settings → Pages → Deploy from a branch → main / (root)**. The static site has no required paid service. GitHub availability and hosting limits apply.

## Roadmap

1. Add verified source-level metadata for all official letters and relevant interviews.
2. Add chronological study paths and original case notes with source citations.
3. Add user-supplied local PDF indexing only after rights, browser performance, and security review. Do not redistribute source text without permission.
4. Add a portable journal import and automated tests.

## Contributing

Contribute original study notes, documented fixes, and verified primary-source links. Do not submit pirated full texts, fabricated quotations, investment promotions, or personal data. Clearly distinguish interpretation from direct quotation.

## License

MIT for original project materials; third-party material excluded. See LICENSE.

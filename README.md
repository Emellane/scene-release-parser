<div align="center">

# scene-release-parser

**JavaScript (ESM) library & CLI for parsing scene release names into structured metadata**

[![JavaScript](https://img.shields.io/badge/JavaScript-ESM-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)
[![TypeScript](https://img.shields.io/badge/TypeScript-Declarations%20Included-3178C6?style=for-the-badge&logo=typescript&logoColor=white)](index.d.ts)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow?style=for-the-badge)](LICENSE)
[![GitHub stars](https://img.shields.io/github/stars/Emellane/scene-release-parser?style=for-the-badge&color=1e293b)](https://github.com/Emellane/scene-release-parser/stargazers)

</div>

---

## Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Installation & Usage](#installation--usage)
- [CLI Usage](#cli-usage)
- [Tests](#tests)
- [Changelog & Upstream](#changelog--upstream)
- [License](#license)

---

## Overview

**scene-release-parser** (`release-parser` `v1.5.3`) parses scene release strings (Movies, TV Shows, Games, Music, Apps, Books) into clean, structured JSON objects. This repository is a **patched fork** of [`pr0pz/scene-release-parser`](https://github.com/pr0pz/scene-release-parser) fixing an unhandled `undefined` variable in `v1.5.3`.

---

## Features

- **Multi-Section Scene Parsing** — Extracts `title`, `titleExtra`, `group`, `year`, `date`, `season`, `episode`, `disc`, `flags`, `source`, `format`, `resolution`, `audio`, `language`, `country`, and `type`.
- **Zero Runtime Dependencies** — Pure ES Module JavaScript (`"type": "module"`).
- **TypeScript Support** — Includes type definitions in `index.d.ts`.
- **Built-in CLI** — Exposes `release-parser` binary via `cli.js`.

---

## Tech Stack

| Component | Details (verified in `package.json`) |
| :--- | :--- |
| **Runtime** | Node.js (ES Modules, `"type": "module"`) |
| **Core Files** | `ReleaseParser.js`, `ReleasePatterns.js`, `cli.js`, `index.d.ts` |
| **Dev & Testing** | `mocha` (`^11.7.4`), `nodemon` (`^3.1.10`) |

---

## Project Structure

```text
├── ReleaseParser.js              # Core release parsing engine
├── ReleasePatterns.js            # Scene regex patterns & section rules
├── cli.js                        # CLI entrypoint (release-parser)
├── index.d.ts                    # TypeScript declarations
├── changelog.txt                 # Version history up to v1.5.3
└── test/
    ├── ReleaseParser.test.js     # Mocha test suite
    └── ParserTest.js             # Development playground / watch script
```

---

## Installation & Usage

### Install from GitHub

```bash
npm install git+https://github.com/Emellane/scene-release-parser.git
```

### JavaScript / TypeScript Example

```js
import ReleaseParser from 'release-parser';

const release = ReleaseParser(
  '24.S02E02.9.00.Uhr.bis.10.00.Uhr.German.DL.TV.Dubbed.DVDRip.SVCD.READ.NFO-c0nFuSed',
  'tv'
);

console.log(release);
```

---

## CLI Usage

```bash
node cli.js "Movie.Title.2024.1080p.WEB.H264-GROUP"
```

---

## Tests

```bash
npm test    # Runs mocha test/ReleaseParser.test.js
npm start   # Runs nodemon test/ParserTest.js
```

---

## Changelog & Upstream

- **Upstream:** [`pr0pz/scene-release-parser`](https://github.com/pr0pz/scene-release-parser) by Wellington Estevo (`info@propz.de`).
- **v1.5.3 Patch (in `changelog.txt`):** Fixed unhandled `undefined` variable.

---

## License

Distributed under the **MIT License** — see `package.json` and `LICENSE` (if present in upstream).

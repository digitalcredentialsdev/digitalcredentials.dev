# digitalcredentials.dev

Source for [digitalcredentials.dev](https://digitalcredentials.dev), a resource for developers implementing issuance and presentation of verifiable digital credentials using the Digital Credentials API.

The site covers:

- Issuing verifiable digital credentials via the Digital Credentials API
- Requesting presentation of verifiable digital credentials via the Digital Credentials API
- Platform and ecosystem support for APIs and protocols

The site is built with [Docusaurus](https://docusaurus.io/).

## Getting started

Requirements: Node.js 20 or later (see [.node-version](.node-version); [mise](https://mise.jdx.dev/) users can run `mise install`).

```bash
npm install
npm start
```

`npm start` runs a local development server at http://localhost:3000 with live reload.

## Commands

| Command         | Description                                          |
| --------------- | ---------------------------------------------------- |
| `npm start`     | Start the local development server                   |
| `npm run build` | Build the static site into `build/`                  |
| `npm run serve` | Serve the production build locally                   |
| `npm run lint`  | Lint Markdown and MDX content with ESLint            |
| `npm run clear` | Clear the Docusaurus cache and generated assets      |

## Repository layout

| Path                   | Contents                                      |
| ---------------------- | --------------------------------------------- |
| `docs/`                | Site content (Markdown / MDX)                 |
| `src/`                 | Custom React components, pages and CSS        |
| `static/`              | Static assets (images, icons)                 |
| `docusaurus.config.js` | Site configuration                            |
| `sidebars.js`          | Sidebar configuration                         |
| `.cspell/`, `cspell.json` | Spell-check configuration and custom dictionary |

## Contributing

Contributions are welcome. See [CONTRIBUTING.md](CONTRIBUTING.md). To report a problem or suggest new content, [open an issue](https://github.com/digitalcredentialsdev/digitalcredentials.dev/issues/new/choose).

## License

All content, unless otherwise indicated, is licensed under [CC BY-NC-ND 4.0](https://creativecommons.org/licenses/by-nc-nd/4.0/), with additional terms. See [LICENSE.md](LICENSE.md).

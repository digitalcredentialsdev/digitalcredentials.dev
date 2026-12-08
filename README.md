# digitalcredentials.dev

Source for [digitalcredentials.dev](https://digitalcredentials.dev), a resource for developers implementing issuance and presentation of verifiable digital credentials using the Digital Credentials API.

The site covers:

- Issuing verifiable digital credentials via the Digital Credentials API
- Requesting presentation of verifiable digital credentials via the Digital Credentials API
- Platform and ecosystem support for APIs and protocols

The site is built with [Docusaurus](https://docusaurus.io/).

## Getting started

Tooling is managed with [mise](https://mise.jdx.dev/) (see [mise.toml](mise.toml)), which installs the pinned Node.js version and runs the project tasks.

```bash
mise trust     # first time only
mise install   # install Node.js and tools
mise run start # installs dependencies, then starts the dev server
```

`mise run start` runs a local development server at http://localhost:3000 with live reload.

Without mise: install the Node.js version in [.node-version](.node-version), then run `npm ci && npm start`.

## Tasks

Run `mise tasks` to list them, and `mise run <task>` to run one.

| Task                  | Description                                          |
| --------------------- | ---------------------------------------------------- |
| `mise run setup`      | Install npm dependencies (`npm ci`)                  |
| `mise run start`      | Start the local development server                   |
| `mise run build`      | Build the static site into `build/`                  |
| `mise run serve`      | Serve the production build locally                   |
| `mise run lint`       | Lint Markdown and MDX content with ESLint            |
| `mise run spell`      | Spell-check docs with cspell                         |
| `mise run check`      | Run lint, spell-check and build                      |
| `mise run clear`      | Clear the Docusaurus cache and generated assets      |
| `mise run headings`   | Write explicit heading IDs into docs                 |

Tasks that need dependencies run `setup` automatically. The equivalent `npm run` scripts in [package.json](package.json) still work.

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

# Contributing to digitalcredentials.dev

Thanks for helping improve digitalcredentials.dev! Corrections, new content and reference updates (platform and device support, etc.) are all welcome.

## Ways to contribute

- **Report a content problem or request new content:** [open an issue](https://github.com/digitalcredentialsdev/digitalcredentials.dev/issues/new/choose) using the matching template.
- **Report a bug with the site itself:** use the bug report or technical issue template.
- **Fix or add content:** open a pull request (see below).

For larger changes or new pages, please open an issue first so we can agree on the approach before you invest time.

## Local setup

Requires Node.js 20 or later.

```bash
git clone https://github.com/digitalcredentialsdev/digitalcredentials.dev.git
cd digitalcredentials.dev
npm install
npm start
```

The site is served at http://localhost:3000 and reloads as you edit files in `docs/`.

## Making changes

1. Fork the repository and create a branch from `main`.
2. Make your changes. Content lives in [docs/](docs/) as Markdown/MDX.
3. Check your work:
   ```bash
   npm run lint     # Markdown/MDX lint
   npm run build    # catches broken links and build errors
   ```
4. Open a pull request against `main` and fill in the [pull request template](.github/PULL_REQUEST_TEMPLATE.md).

### Guidelines

- Keep pull requests small and focused.
- Use descriptive commit messages.
- Use the Draft PR feature for work in progress, and avoid force-pushing once a PR has received reviews or comments.
- Link to primary sources (specifications, vendor documentation) for technical and support claims, especially in reference content.
- Spelling is checked with [cspell](https://cspell.org/). Add legitimate technical terms to [.cspell/custom.txt](.cspell/custom.txt).
- Pull requests from forks must be reviewed by a maintainer before CI builds run.

## Review

Pull requests are reviewed by the [site maintainers](.github/CODEOWNERS). We may ask for changes before merging.

## License

Please read [LICENSE.md](LICENSE.md) before contributing. Site content is licensed under CC BY-NC-ND 4.0 with additional terms.

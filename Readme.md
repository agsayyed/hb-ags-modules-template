# hb-ags-modules-template

A starter template for building your own [HBStack](https://hbstack.dev/)-compatible Hugo modules.

It gives you a working example module (`ags-hello`), the folder layout HBStack expects for assets, and tooling for linting, formatting and versioning, so you can start writing your module straight away.

> When you create a new module from this template, replace this README with your module's own.

## What's inside

| Path | What it is |
| --- | --- |
| `layouts/partials/hb/modules/ags-hello/` | Example module templates |
| `layouts/shortcodes/ags-hello.html` | Example shortcode that renders the module |
| `assets/hb/modules/ags-hello/` | Example TypeScript and SCSS, built by HBStack's asset pipeline |
| `data/hb/modules/ags-hello/params.yaml` | Example module parameters |
| `hugo.yaml` | Test-site config that imports HBStack and this module |
| `scripts/` | `sync-version.js` and `auto-release.js` for releases |
| `.github/workflows/ci.yaml` | CI that lints on every push and pull request to `main` |
| `Readme/` | Longer guides (see below) |

## Quick start

1. Click **Use this template** on GitHub (or clone the repo) and name your new module.
2. Rename `ags-hello` to your module's name in the folder names and templates.
3. Update the module path in `go.mod`, and the `name`, `description` and `repository` fields in `package.json`.
4. Install the tools:

   ```bash
   pnpm install
   ```

5. Run the test site and check your module:

   ```bash
   hugo server
   ```

6. Lint and format before you commit:

   ```bash
   pnpm run lint
   pnpm run format
   ```

## Releasing

Use [conventional commits](https://www.conventionalcommits.org/) (for example `feat: add dark mode`) and tag releases with [semantic versioning](https://semver.org/). `pnpm run sync-version` copies the latest tag's version into `package.json`. The full steps are in [Readme/05-workflow.md](./Readme/05-workflow.md).

## Guides

1. [Hugo modules](./Readme/01-hugo-modules.md)
2. [HBStack modules](./Readme/02-hbstack-modules.md)
3. [Using this template](./Readme/03-using-module-template.md)
4. [Module building example](./Readme/04-module-building-example.md)
5. [Workflow](./Readme/05-workflow.md)

## More HBStack modules by agsayyed

- [ags-tutorial](https://github.com/agsayyed/ags-tutorial): tutorial layout for HBStack docs
- [ags-markmap](https://github.com/agsayyed/ags-markmap): interactive mind maps from page headings
- [ags-mcq](https://github.com/agsayyed/ags-mcq): multiple-choice quizzes from YAML

## License

MIT. See [LICENSE](./LICENSE).

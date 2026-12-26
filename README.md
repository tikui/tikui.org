# tikui.org

![Tikui logo](./logo.svg)

Source of [tikui.org](https://tikui.org), the website of Tikui, a tool to create web pattern libraries. The website is itself built with Tikui.

> To use Tikui in your own project, follow the [Get started](https://tikui.org/get-started.html) guide.

## Prerequisites

- [mise](https://mise.jdx.dev): run `mise install` at the root of the repository to install the Node.js version pinned in `mise.toml`
- or, if you install Node.js by other means, [Node.js](https://nodejs.org) `22.12.0` minimum

## Development

### Install dependencies

After cloning the repository, run this command at its root:

```bash
npm install
```

This also installs the Git hooks with [lefthook](https://lefthook.dev) (format check on commit).

> If your clone was made when the project used husky, `lefthook install` may complain about `core.hooksPath`. Remove it once with:
>
> ```bash
> git config --unset core.hooksPath
> ```

### Commands

| Command                | Description                                                         |
| ---------------------- | ------------------------------------------------------------------- |
| `npm run serve`        | Run the website locally on [localhost:3000](http://localhost:3000/) |
| `npm run build`        | Build the website into `dist/`                                      |
| `npm run preview`      | Serve the built website on [localhost:3000](http://localhost:3000/) |
| `npm run format`       | Format the files with [Prettier](https://prettier.io)               |
| `npm run format:check` | Check the format, as done by the pre-commit hook and the CI         |

## Structure

The website is written with [Pug](https://pugjs.org), in `src/`:

- the pages and their layouts are at the root (`index.pug`, `get-started.pug`, `layout.pug`…), and the detailed documentation pages are in `doc/`
- the components of the website are in `atom/`, `molecule/`, `organism/` and `template/`, following [Atomic Design](https://atomicdesign.bradfrost.com/table-of-contents/)
- the images are in `assets/`

There are no styles in this repository: they come from the [`tikuidoc-tikui`](https://www.npmjs.com/package/tikuidoc-tikui) package.

## Deployment

The CI (see [`.gitlab-ci.yml`](./.gitlab-ci.yml)) deploys the website on GitLab Pages from the `main` branch.

## License

[MIT](./LICENSE)

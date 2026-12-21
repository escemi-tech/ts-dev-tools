# Workspace setup and checks

Use a Node.js version supported by the [workspace](../../package.json).
Install the latest stable pnpm and keep npm and Yarn Classic on your `PATH`.
The package manager tests run all three CLIs.

```sh
npm install -g pnpm
pnpm install --frozen-lockfile
```

## Checks

Run these commands from the workspace root.

```sh
pnpm run lint:ci
pnpm run build
pnpm exec tsc --noEmit
pnpm run test:ci
```

The root type check includes the tests. Build first so the React workspace
can resolve core's declarations. Lerna builds the packages before running
tests. If you invoke Vitest directly, run `pnpm run build` first so the CLI
tests exercise the current `dist/bin.js`.

Use `pnpm run test` for tests without coverage. `pnpm run ci` applies Biome
fixes, builds the packages, and runs tests with coverage.

To refresh generated test projects, remove `node_modules/.cache/ts-dev-tools`.
Set `NX_SKIP_NX_CACHE=true` to rerun tasks without using cached results.

## Dependency updates

Commit the generated lockfile with manifest changes. The
[workspace configuration](../../pnpm-workspace.yaml) disables pnpm's release
age check. [Dependabot](../../.github/dependabot.yml) applies its own cooldown.

See the [contributing guide](../../CONTRIBUTING), [code of conduct](../../CODE-OF-CONDUCT.md),
and [issue tracker](https://github.com/escemi-tech/ts-dev-tools/issues).

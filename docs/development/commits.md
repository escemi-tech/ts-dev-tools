# Commits and pull request titles

Use the [shared Hoverkraft commit policy](https://github.com/hoverkraft-tech/commitlint-config/blob/main/docs/usage/commits.md)
for commits and pull request titles, including automated dependency updates.
The root `.commitlintrc.json` combines the shared policy with
`@commitlint/config-nx-scopes`, using the versions pinned in the lockfile.
Any supplied scope must match an Nx project. Unscoped commits remain valid.
Dependabot uses `build: ...` because its generic `deps` and `deps-dev` scopes are
not project names.

Use Node.js 24 or newer and install the repository dependencies from its root:

```sh
pnpm install --frozen-lockfile --ignore-scripts
printf '%s\n' 'build: Bump package dependencies' | npx --no-install commitlint
```

Conventional types and required subjects are blocking errors. Casing and line
lengths produce warnings. Do not use `--strict`, which would turn these style
warnings into failures. No author or bot is exempt from the policy.

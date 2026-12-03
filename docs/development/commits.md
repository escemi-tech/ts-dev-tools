# Commits and pull request titles

Use the [shared Hoverkraft commit policy](https://github.com/hoverkraft-tech/commitlint-config/blob/main/docs/usage/commits.md)
for commits and pull request titles, including automated dependency updates.
The root `.commitlintrc.json` extends the package version pinned in the lockfile.

Use Node.js 24 or newer and install the repository dependencies from its root:

```sh
pnpm install --frozen-lockfile --ignore-scripts
printf '%s\n' 'build(deps): Bump package dependencies' | npx --no-install commitlint
```

Conventional types and required subjects are blocking errors. Casing and line
lengths produce warnings. Do not use `--strict`, which would turn these style
warnings into failures. No author or bot is exempt from the policy.

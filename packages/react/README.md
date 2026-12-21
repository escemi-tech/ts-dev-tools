[![Homepage](https://repository-images.githubusercontent.com/306680259/8d077b80-19cd-11eb-8625-f2b1a474d4a9)](https://escemi-tech.github.io/ts-dev-tools/)

[![npm](https://img.shields.io/npm/v/@ts-dev-tools/core)](https://www.npmjs.com/package/@ts-dev-tools/core) [![Continuous integration](https://github.com/escemi-tech/ts-dev-tools/workflows/Continuous%20Integration/badge.svg)](https://github.com/escemi-tech/ts-dev-tools/actions?query=workflow%3A%22Continuous+Integration%22) [![](https://codecov.io/gh/escemi-tech/ts-dev-tools/branch/main/graph/badge.svg?token=mVB3P7BFzR)](https://codecov.io/gh/escemi-tech/ts-dev-tools) [![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](https://github.com/escemi-tech/ts-dev-tools/blob/main/CONTRIBUTING) [![Sponsor](https://img.shields.io/badge/%E2%9D%A4-Sponsor-ff69b4)](https://github.com/sponsors/neilime) [![GitHub stars](https://img.shields.io/github/stars/escemi-tech/ts-dev-tools?logo=github)](https://github.com/escemi-tech/ts-dev-tools)

# Welcome to @ts-dev-tools/react ⚛️

## Typescript dev tools for a [ReactJS](https://reactjs.org/) project

---

## What's included

### Inherit from [`@ts-dev-tools/core`](https://github.com/escemi-tech/ts-dev-tools/tree/main/packages/)

### 👕 Code quality

- Reuse the [Biome](https://biomejs.dev/) linting and formatting workflow from [@ts-dev-tools/core](https://github.com/escemi-tech/ts-dev-tools/tree/main/packages/core)

### 🧪 Tests

- Configure [Vitest](https://vitest.dev/) with the `jsdom` environment for React projects
- Install react tests libraries:
  - [@testing-library/jest-dom](https://testing-library.com/docs/ecosystem-jest-dom): Custom DOM matchers for Vitest tests
  - [@testing-library/react](https://testing-library.com/docs/react-testing-library/intro/): Simple and complete React DOM testing utilities
  - [@testing-library/react-hooks](https://react-hooks-testing-library.com/): Simple and complete React hooks testing utilities
  - [react-test-renderer](https://www.npmjs.com/package/react-test-renderer/): React renderer required by `@testing-library/react-hooks`

### 📖 Types

- [@types/react](https://www.npmjs.com/package/@types/react)
- [@types/react-dom](https://www.npmjs.com/package/@types/react-dom)

---

## Usage

Check the [Node.js and native compiler requirements](https://github.com/escemi-tech/ts-dev-tools#usage) before installing.

### _1_. Install

```sh
npm install --save-dev @ts-dev-tools/react
```

Or

```sh
pnpm add --save-dev @ts-dev-tools/react
```

Or

```sh
yarn add --dev @ts-dev-tools/react
```

Vitest 5 stores generated artifacts under `.vitest/`. Add that directory to your `.gitignore` if it is not already ignored.

### _2_. Enable ts-dev-tools

```sh
npm exec ts-dev-tools install
```

Or

```sh
pnpm ts-dev-tools install
```

Or

```sh
yarn ts-dev-tools install
```

⚠️ If your package is using yarn, is not private and you're publishing it on a registry like npmjs.com, you need to disable postinstall script using [pinst](https://github.com/typicode/pinst). Otherwise, postinstall will run when someone installs your package and result in an error.

---
name: pauls-project-setup
description: Paul's stack and tooling conventions for new projects, repositories, and CI workflows.
---

# Paul's Project Setup

Use these baseline conventions when initializing a project, configuring tooling, or adding CI workflows.

## Stack & Tooling

- **Package Manager & Runtime**: `pnpm`, ESM (`"type": "module"`), and Node.js 24+ (`"engines": { "node": ">=24" }`). Execute Node `.ts` files directly (`node script.ts`).
- **Isomorphic Core**: Keep core logic in DOM-free modules testable directly in Node (`node --test`), with a thin browser presentation layer.
- **TypeScript**: Write `.ts` for both Node and client-side code, checked via a single root `tsconfig.json` (`target: "esnext"`, `module: "nodenext"`, `erasableSyntaxOnly: true`, `verbatimModuleSyntax: true`, `allowImportingTsExtensions: true`, `noEmit: true`, `strict: true`, `skipLibCheck: true`). For intentionally zero-build browser modules, use the `buildless-types` skill (`.js` + JSDoc).
- **Bundling**:
  - **Vite 8**: Standalone browser apps rooted at `index.html` (assets, WASM/WebGL, HMR).
  - **`esbuild`**: Node-served companion UIs, Chrome extensions (`iife`/`esm`), Web Workers, and `scripts/build.js` pipelines.
  - **`tsdown`**: npm packages, libraries, and published CLIs.
- **Testing**: `node --test`.

## `package.json`

```json
{
  "type": "module",
  "engines": {
    "node": ">=24"
  },
  "scripts": {
    "test": "pnpm run typecheck && pnpm run test:node",
    "test:node": "node --test test/**/*.test.ts",
    "typecheck": "tsc --noEmit",
    "lint": "oxlint",
    "preflight": "pnpm typecheck && pnpm lint && pnpm test"
  }
}
```

## Linting (`.oxlintrc.json`)

For the minimal AST-only baseline, use `.oxlintrc.json` below; for the full standalone type-aware setup (`oxlint.config.ts` + `tsrs`) and how both work, see [references/linting.md](references/linting.md).

```json
{
  "$schema": "./node_modules/oxlint/configuration_schema.json",
  "env": {
    "node": true,
    "browser": true,
    "builtin": true
  },
  "rules": {
    "no-unused-vars": [
      "error",
      {
        "argsIgnorePattern": "^_",
        "varsIgnorePattern": "^_",
        "caughtErrorsIgnorePattern": "^.*$"
      }
    ],
    "no-explicit-any": "error",
    "typescript/no-restricted-types": [
      "error",
      {
        "types": {
          "unknown": "Restrict weak/imprecise unknown type usages."
        }
      }
    ]
  }
}
```

## GitHub Actions & CI

- **`.github/workflows/ci.yml`**: Trigger on push to `main` and `pull_request`, with top-level `permissions: contents: read`, PR-only `concurrency` cancellation, and `env: FORCE_JAVASCRIPT_ACTIONS_TO_NODE24: true`. Single named job on `ubuntu-latest`: `actions/checkout@v7` (`persist-credentials: false`), `pnpm/action-setup@v6`, `actions/setup-node@v7` (Node 24, `pnpm` cache), `pnpm install --frozen-lockfile`, and `pnpm run preflight`.
- **`.github/dependabot.yml`**:
  - `npm`: weekly on Sunday, `open-pull-requests-limit: 2`, 7-day `cooldown`, ignore `version-update:semver-major` for `*`, and a single group (`everything: "*"`).
  - `github-actions`: monthly, `open-pull-requests-limit: 1`, 14-day `cooldown`, and a single group (`all: "*"`).
- **Zizmor**: Pin every `uses:` to a commit SHA (`# vX.Y.Z` comment) and audit with:
  ```sh
  uvx zizmor@1.25.2 --fix=all --persona=pedantic --gh-token="$(gh auth token)" .github/
  ```

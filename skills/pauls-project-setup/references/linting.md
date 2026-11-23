# TypeScript & JavaScript Linting

Two tiers built on `oxlint`:

- **Tier 1 — Minimal Baseline (`.oxlintrc.json`)**: AST-only checks with zero extra backend dependencies. Fine for small scripts and prototypes.
- **Tier 2 — Strict Type-Aware Setup (`oxlint.config.ts` + `tsrs`)**: Node 24+ config backed by [`tsrs`](https://github.com/oxc-project/tsrs) (Oxc's Rust port of TypeScript 7). Catches floating/misused promises, `any` leaks from `JSON.parse()`, unsafe casts, dead assignments, and type-import errors — standalone with no `jig` dependency.

---

## Tier 1: Minimal Baseline (`.oxlintrc.json`)

Install `oxlint` only (`pnpm add -D oxlint`), keep `"lint": "oxlint"` in `package.json`, and use `.oxlintrc.json`:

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

---

## Tier 2: Strict Type-Aware Setup (`oxlint.config.ts` + `tsrs`)

### 1. Install Dependencies

```sh
pnpm add -D oxlint@^1.94.0 tsrs@^7.1.0-beta.tsrs4 @types/node@^24
```

### 2. How It Works

1. **Native TS config execution**: Node 24+ runs `oxlint.config.ts` directly without a build step, using `defineConfig` from `oxlint`.
2. **Type-aware linting via `tsrs`**: `options: { typeAware: true }` tells `oxlint` to invoke `tsrs` using the repo's root `tsconfig.json`.
   - **TypeScript 7 note**: TS 7 defaults `types` to `[]`. Include `"types": ["node"]` in `tsconfig.json` alongside `@types/node` so `node:*` imports don't resolve to `error`-type and cascade `typescript/no-unsafe-*` errors.
   - **Keep `tsc --noEmit` in `preflight`**: Oxlint runs lint and type-aware rules, not full `tsc` compiler diagnostics unless `options.typeCheck: true` is set. Keep `"typecheck": "tsc --noEmit"` and `"lint": "oxlint"` in `package.json`.
3. **Boundary `unknown` vs. `any` leak containment**:
   - Tier 1's global ban on `unknown` forces workarounds (like `JsonValue | object` aliases) and breaks standard `catch (err: unknown)` annotations.
   - Tier 2 **allows `unknown` at external boundaries** (even requiring it in promise catches via `typescript/use-unknown-in-catch-callback-variable`) and makes `any` toxic via `typescript/no-explicit-any`, `typescript/no-unsafe-*`, and `typescript/no-unsafe-type-assertion`.
   - Because TypeScript types `JSON.parse()` as returning `any`, add a tiny boundary wrapper so callers narrow `unknown` cleanly:

     ```ts
     export function isRecord(val: unknown): val is Record<string, unknown> {
       return typeof val === 'object' && val !== null && !Array.isArray(val);
     }

     export function parseJson(raw: string): unknown {
       return JSON.parse(raw);
     }
     ```

   - *(Optional)* If you use a single audited escape helper (`src/unsafe-cast.ts`), exempt that one file via an `overrides` entry (included below) instead of sprinkling inline suppressions.
4. **`node:test` compatibility**: `@types/node` declares `describe`, `it`, and `test` as returning `Promise<void>`. `allowForKnownSafeCalls` keeps `node:test` suites clean while still catching forgotten `await`s inside tests and application code.
5. **Unused disable directives**: `reportUnusedDisableDirectives: 'error'` prevents stale `oxlint-disable` / `eslint-disable` comments from accumulating.

### 3. `oxlint.config.ts`

```ts
import { defineConfig } from 'oxlint';

export default defineConfig({
  env: {
    node: true,
    browser: true,
    builtin: true,
  },
  ignorePatterns: ['dist/**', 'node_modules/**'],
  plugins: ['promise', 'unicorn', 'typescript', 'import', 'oxc'],
  options: {
    typeAware: true,
    reportUnusedDisableDirectives: 'error',
  },
  rules: {
    'no-unused-vars': [
      'error',
      {
        argsIgnorePattern: '^_',
        varsIgnorePattern: '^_',
        caughtErrorsIgnorePattern: '^.*$',
      },
    ],
    eqeqeq: 'error',
    'no-eval': 'error',
    'no-useless-assignment': 'error',
    'no-useless-catch': 'error',
    'no-empty': ['warn', { allowEmptyCatch: false }],
    'default-case': 'error',
    'no-promise-executor-return': 'error',

    // Enforce node:test over Jest/Vitest
    'no-restricted-imports': [
      'error',
      {
        paths: [
          { name: 'vitest', message: 'Please use node:test instead of vitest.' },
          { name: '@jest/globals', message: 'Please use node:test instead of Jest globals.' },
        ],
        patterns: [{ group: ['jest', 'jest/*'], message: 'Jest is forbidden. Use node:test.' }],
      },
    ],

    // Structural hotspot warnings
    'max-depth': ['warn', { max: 4 }],
    'max-lines-per-function': ['warn', { max: 100 }],
    'max-params': ['warn', { max: 4 }],

    // Buildless ESM & import hygiene (pairs with verbatimModuleSyntax)
    'import/no-self-import': 'error',
    'typescript/consistent-type-imports': 'error',
    'typescript/no-import-type-side-effects': 'error',
    'unicorn/prefer-node-protocol': 'error',

    // Type safety & boundary narrowing
    'typescript/no-explicit-any': 'error',
    'typescript/ban-ts-comment': ['error', { 'ts-expect-error': 'allow-with-description' }],
    'typescript/use-unknown-in-catch-callback-variable': 'error',
    'typescript/no-unsafe-argument': 'error',
    'typescript/no-unsafe-assignment': 'error',
    'typescript/no-unsafe-call': 'error',
    'typescript/no-unsafe-member-access': 'error',
    'typescript/no-unsafe-return': 'error',
    'typescript/no-unsafe-type-assertion': 'error',
    'typescript/no-unnecessary-type-assertion': 'error',
    'typescript/no-confusing-non-null-assertion': 'error',
    'typescript/no-redundant-type-constituents': 'error',
    'typescript/no-duplicate-type-constituents': 'error',
    'typescript/no-base-to-string': 'error',
    'typescript/restrict-template-expressions': 'error',

    // Async, control flow, and correctness (type-aware)
    'typescript/no-floating-promises': [
      'error',
      {
        allowForKnownSafeCalls: [
          {
            from: 'package',
            package: 'node:test',
            name: ['test', 'suite', 'describe', 'it', 'before', 'after', 'beforeEach', 'afterEach'],
          },
        ],
      },
    ],
    'typescript/no-misused-promises': 'error',
    'typescript/await-thenable': 'error',
    'typescript/return-await': ['error', 'error-handling-correctness-only'],
    'typescript/only-throw-error': 'error',
    'typescript/unbound-method': 'error',
    'typescript/require-array-sort-compare': 'error',
    'typescript/switch-exhaustiveness-check': [
      'error',
      {
        allowDefaultCaseForExhaustiveSwitch: true,
        considerDefaultExhaustiveForUnions: true,
      },
    ],

    // Promise / Oxc / Unicorn bug catchers
    'promise/no-multiple-resolved': 'error',
    'promise/no-return-in-finally': 'error',
    'oxc/missing-throw': 'error',
    'oxc/no-accumulating-spread': 'error',
    'unicorn/no-object-as-default-parameter': 'error',
    'unicorn/no-invalid-fetch-options': 'error',
    'unicorn/no-invalid-remove-event-listener': 'error',
    'unicorn/no-array-fill-with-reference-type': 'error',
    'unicorn/prefer-set-has': 'error',
  },
  overrides: [
    {
      files: ['**/*.test.*', '**/*.spec.*', '**/tests/**', '**/test/**'],
      rules: {
        'max-lines-per-function': 'off',
      },
    },
    {
      files: ['**/*.{js,jsx,mjs,cjs}'],
      rules: {
        'typescript/no-unsafe-argument': 'off',
        'typescript/no-unsafe-assignment': 'off',
        'typescript/no-unsafe-call': 'off',
        'typescript/no-unsafe-member-access': 'off',
        'typescript/no-unsafe-return': 'off',
      },
    },
    {
      files: ['src/unsafe-cast.ts'],
      rules: {
        'typescript/no-explicit-any': 'off',
        'typescript/no-unsafe-return': 'off',
        'typescript/no-unsafe-type-assertion': 'off',
      },
    },
  ],
});
```

### 4. Common Project Tuning & Existing-Repo Rollout

- **Lit / DOM event handler bindings**: Disable `'typescript/unbound-method': 'off'` in projects using `@click=${this._handler}` class method references.
- **Custom `.toString()` value objects**: `typescript/restrict-template-expressions` rejects non-primitive objects in `` `${val}` `` even when `.toString()` is defined; relax or disable it (or `typescript/no-base-to-string`) if it clashes with formatting helpers.
- **Migrating an existing codebase**: Commit `oxlint.config.ts` with any newly failing rules temporarily set to `'off'` so CI stays green, then remove one disable at a time with fixes (or leave documented project overrides `'off'`).

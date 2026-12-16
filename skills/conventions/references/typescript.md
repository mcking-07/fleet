# TypeScript

## Tooling

- Pin the Node version in `.nvmrc`.
- Use ESM only: `"type": "module"` in `package.json`.
- Use npm, and lock dependencies with `npm-shrinkwrap.json`. In a package, keep the lockfile out of the published tarball with `files` in `package.json`. Use pnpm for a workspace that holds several packages, and Bun when the runtime is Bun. Each locks with its own lockfile.
- Lint and format with ESLint, using the config below. Do not add Prettier.
- Type-check with `tsc --noEmit`, using the config below.
- Before each commit, run lint, the type check, and the tests.

## Naming

- Give every type a name that ends in `Type`: `OrderType`, `HandlerType`.
- Give every generic parameter a name that ends in `Type`: `ResponseType`, `ErrorType`. Never use `T`.
- Put the role before the suffix: `*EntityType` for stored rows, `*ParamsType` for write inputs, `*OptionsType` for optional settings, `*ResultType` for outputs.

Exception: a public type has no `Type` suffix. A type is public when the package entry point exports it: `QueueConfig`, not `QueueConfigType`. A public type has one name, so do not alias it with a suffix internally.

## Modules

- Write import paths without an extension: `from '../errors'`.
- Import Node builtins with the `node:` prefix: `from 'node:fs/promises'`.
- Use `import type` for type-only imports.
- Import external packages first, then internal modules grouped by layer.
- Use named exports only. Put one `export { ... };` or `export type { ... };` list at the end of the file.
- Give every folder a barrel `index.ts` that re-exports its public members.

Exceptions:

- Use a default export where a tool requires one, such as a runtime entry point or `eslint.config.ts`.
- When Node runs the TypeScript files directly, without a bundler, write relative imports with the `.ts` extension.

## Functions and Variables

- Write functions as arrow functions: `const parse = (input: string) => ...`. Do not write `function` declarations.
- Use `const` for every binding. Do not use `let` or `var`. When a value must change, keep it in a `const` object named for what it holds, such as `state` or `count`.
- Destructure object access. Build strings with template literals.
- Use `??` and `?.` instead of explicit null checks.
- Do not use the non-null assertion `!`. Guard the value instead.
- Use a ternary to pick between two values, and `if` for everything else.

## Grouping

- Keep a guard with the action it protects, then leave one blank line.
- Keep a log line with the call it reports: directly above it, or with the values it names.
- Leave one blank line before the final `return`, unless the body is one group.

## Classes

- Put one class in each file, and name the file after the class.
- Write methods as arrow-function properties: `find = async (id: string) => { ... };`, or `find = safe(async (id: string) => { ... });` when wrapped.
- Write private helpers as arrow properties too.
- Declare fields as `private readonly`, and assign them in the constructor. Do not use parameter properties.
- Put a blank line between methods, and none between the fields and the constructor.

Exception: use regular method syntax for overloaded signatures, and for methods a subclass overrides. An arrow property cannot declare overloads, and a subclass cannot reach it through `super`, because it lives on the instance, not the prototype.

## Types

- Use `type`, not `interface`.
- Use string literal unions, not `enum`.
- Check constant maps and config objects with `satisfies`.
- Keep types in a `types/` folder, with one file per domain concept. Re-export them from `types/index.ts`.
- Name one alias for free-form objects (`Record<string, unknown>`), and use it everywhere.
- Do not use `any`.

Exceptions:

- Use `interface` for ambient declarations that must merge.
- Generic type plumbing may use `any`. Add a disable directive for that line.

## Errors

- Extend every error class from one `BaseError(message, code, payload)`, and give each class its own file.
- Throw with a one-line guard: `if (!order) throw new NotFound('order not found', { id });`.
- Wrap a call that can throw with [`safe-wrapper`](https://www.npmjs.com/package/safe-wrapper), and handle the returned `[error, result]` tuple. When one scope holds several, prefix the error: `[repo_error, repo]`. Do not write `try` and `catch` anywhere else.
- Import `safe` from one module of the project, such as `common/safe.ts`. Its default transformer logs the caught error, so callers do not log it again.
- Wrap the definition, not the call: `const request = safe(async (url: URL) => ...)`, not `safe(request)(url)`.

Exception: wrap the call when the function comes from outside the module, such as a plugin or a scheduled task: `safe(action.execute)(scheduled)`.

## ESLint Config

Save as `eslint.config.ts`.

```ts
import js from '@eslint/js';
import globals from 'globals';
import ts from 'typescript-eslint';

const config = [
  {
    ignores: ['dist/**', 'node_modules/**', '.scratchpad/**'],
  },
  js.configs.recommended,
  ...ts.configs.recommended,
  {
    files: ['src/**/*.ts'],

    languageOptions: {
      ecmaVersion: 'latest',
      sourceType: 'module',
      globals: {
        ...globals.builtin, ...globals.node, ...globals.es2020,
      },
      parser: ts.parser,
      parserOptions: {
        project: './tsconfig.json',
      },
    },

    linterOptions: {
      reportUnusedDisableDirectives: 'error',
    },

    rules: {
      '@typescript-eslint/no-unused-vars': ['error', { argsIgnorePattern: '^_' }],
      '@typescript-eslint/no-explicit-any': 'error',
      '@typescript-eslint/explicit-function-return-type': 'off',
      '@typescript-eslint/explicit-module-boundary-types': 'off',
      '@typescript-eslint/no-non-null-assertion': 'warn',
      '@typescript-eslint/prefer-nullish-coalescing': 'error',
      '@typescript-eslint/prefer-optional-chain': 'error',
      '@typescript-eslint/consistent-type-imports': ['error', { prefer: 'type-imports', disallowTypeAnnotations: false }],
      '@typescript-eslint/no-unsafe-function-type': 'off',
      '@typescript-eslint/no-floating-promises': 'error',
      '@typescript-eslint/no-misused-promises': 'error',
      '@typescript-eslint/await-thenable': 'error',

      'constructor-super': 'error',
      'curly': ['error', 'multi-line'],
      'default-case-last': 'error',
      'default-param-last': ['error'],
      'dot-notation': ['error', { allowKeywords: true }],
      'eqeqeq': ['error', 'smart'],
      'indent': ['error', 2],
      'max-len': ['error', { code: 200, tabWidth: 2 }],
      'no-console': ['error', { allow: ['debug'] }],
      'no-const-assign': 'error',
      'no-dupe-args': 'error',
      'no-dupe-keys': 'error',
      'no-empty': 'error',
      'no-throw-literal': 'error',
      'no-unneeded-ternary': ['error', { defaultAssignment: false }],
      'no-unreachable': 'error',
      'no-unreachable-loop': 'error',
      'no-unsafe-finally': 'error',
      'no-unused-expressions': 'error',
      'no-use-before-define': 'off',
      'no-useless-call': 'error',
      'no-useless-catch': 'error',
      'no-useless-constructor': 'error',
      'no-useless-return': 'error',
      'object-shorthand': ['error', 'always'],
      'prefer-const': ['error', { destructuring: 'all' }],
      'prefer-destructuring': ['error', { object: true, array: true }],
      'prefer-spread': 'error',
      'prefer-template': 'error',
      'quotes': ['error', 'single'],
      'semi': ['error', 'always'],
      'sort-imports': ['error', { ignoreDeclarationSort: true }],
      // 'sort-keys': ['error', 'asc', { caseSensitive: true, natural: true }],
    },
  },
  {
    files: ['tests/**/*.ts'],

    languageOptions: {
      ecmaVersion: 'latest',
      sourceType: 'module',
      globals: {
        ...globals.builtin, ...globals.node,
      },
      parser: ts.parser,
      parserOptions: {
        project: './tsconfig.json',
      },
    },

    rules: {
      '@typescript-eslint/no-unused-vars': ['error', { argsIgnorePattern: '^_' }],
      '@typescript-eslint/no-explicit-any': 'error',
      '@typescript-eslint/consistent-type-imports': ['error', { prefer: 'type-imports', disallowTypeAnnotations: false }],
      '@typescript-eslint/prefer-nullish-coalescing': 'error',
      '@typescript-eslint/prefer-optional-chain': 'error',
      '@typescript-eslint/no-floating-promises': 'off',
      '@typescript-eslint/no-misused-promises': 'off',

      'curly': ['error', 'multi-line'],
      'eqeqeq': ['error', 'smart'],
      'indent': ['error', 2],
      'no-console': 'off',
      'no-throw-literal': 'error',
      'no-unused-expressions': 'error',
      'prefer-const': ['error', { destructuring: 'all' }],
      'prefer-template': 'error',
      'quotes': ['error', 'single'],
      'semi': ['error', 'always'],
    },
  }
];

export default config;
```

Add to `ignores` for the kind of project:

- An application on Cloudflare Workers: `'.wrangler/**'`.

## TypeScript Config

Save as `tsconfig.json`.

```jsonc
{
  "compilerOptions": {
    // language target and environment
    "target": "ESNext",
    "lib": ["ESNext"],
    "module": "Preserve",
    "moduleDetection": "force",
    "types": ["node"],
    "allowJs": true,

    // module resolution
    "moduleResolution": "bundler",
    "allowImportingTsExtensions": true,
    "forceConsistentCasingInFileNames": true,
    "resolveJsonModule": true,

    // strictness and type safety
    "strict": true,
    "noUncheckedIndexedAccess": true,
    "noFallthroughCasesInSwitch": true,
    "noImplicitOverride": true,

    // code quality
    "noUnusedLocals": true,
    "noUnusedParameters": true,
    "noPropertyAccessFromIndexSignature": false,

    // module interoperability
    "esModuleInterop": true,
    "verbatimModuleSyntax": true,

    // build and emit
    "noEmit": true,
    "isolatedModules": true,
    "skipLibCheck": true,
    "noErrorTruncation": true
  },
  "include": ["src/**/*", "tests/**/*"],
  "exclude": ["node_modules"]
}
```

Add to `types` for the kind of project:

- An application on Cloudflare Workers: `["@cloudflare/workers-types", "@cloudflare/vitest-pool-workers/types", "node"]`.
- A frontend built with Vite: `["vite/client", "node"]`. Also set `"lib": ["ESNext", "DOM", "DOM.Iterable"]`, and `"jsx": "react-jsx"` for React.

A library that emits its own declarations with `tsc` changes these options:

- Remove `"noEmit": true`.
- Set `"module": "nodenext"` and `"moduleResolution": "nodenext"`.
- Set `"declaration": true` and `"emitDeclarationOnly": true`.
- Set `rootDir` to the source folder and `outDir` to the build output folder.

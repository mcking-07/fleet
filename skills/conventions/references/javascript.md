# JavaScript

## Tooling

- Pin the Node version in `.nvmrc`.
- Use ESM only: `"type": "module"` in `package.json`.
- Use npm, and lock dependencies with `npm-shrinkwrap.json`. In a package, keep the lockfile out of the published tarball with `files` in `package.json`. Use pnpm for a workspace that holds several packages, and Bun when the runtime is Bun. Each locks with its own lockfile.
- Lint and format with ESLint, using the config below. Do not add Prettier.
- Before each commit, run lint and the tests.

## Modules

- Write relative imports with the `.js` extension: `from '../errors/index.js'`. Node does not resolve paths without it.
- Import Node builtins with the `node:` prefix: `from 'node:fs/promises'`.
- Import external packages first, then internal modules grouped by layer.
- Use named exports only. Put one `export { ... };` list at the end of the file.
- Give every folder a barrel `index.js` that re-exports its public members.
- Name files `.js`. Use `.mjs` only for an ESM script inside a CommonJS project, and `.cjs` only for a tool that requires a CommonJS config.

Exceptions:

- When a bundler resolves the imports, such as esbuild building a package, write them without the extension.
- Use a default export where a tool requires one, such as a runtime entry point or `eslint.config.js`.

## Functions and Variables

- Write functions as arrow functions: `const parse = (input) => ...`. Do not write `function` declarations.
- Use `const` for every binding. Do not use `let` or `var`. When a value must change, keep it in a `const` object named for what it holds, such as `state` or `count`.
- Destructure object access. Build strings with template literals.
- Use `??` and `?.` instead of explicit null checks. No lint rule checks this in JavaScript.
- Await or return every promise. No lint rule catches a floating promise in JavaScript.
- Use a ternary to pick between two values, and `if` for everything else.

## Grouping

- Keep a guard with the action it protects, then leave one blank line.
- Keep a log line with the call it reports: directly above it, or with the values it names.
- Leave one blank line before the final `return`, unless the body is one group.

## Classes

- Put one class in each file, and name the file after the class.
- Write methods as arrow-function properties: `find = async (id) => { ... };`, or `find = safe(async (id) => { ... });` when wrapped.
- Write private helpers as arrow properties too.
- Assign fields in the constructor as plain properties: `this.client = client;`. Do not reassign them after the constructor.
- Put a blank line between methods, and none between the fields and the constructor.

Exception: use regular method syntax for methods a subclass overrides. A subclass cannot reach an arrow property through `super`, because it lives on the instance, not the prototype.

## Types

- Do not add types. Do not write JSDoc type tags, `// @ts-check`, a `jsconfig.json`, or `.d.ts` files.
- When a module needs types, write it in TypeScript instead.

## Errors

- Extend every error class from one `BaseError(message, code, payload)`, and give each class its own file.
- Throw with a one-line guard: `if (!order) throw new NotFound('order not found', { id });`.
- Wrap a call that can throw with [`safe-wrapper`](https://www.npmjs.com/package/safe-wrapper), and handle the returned `[error, result]` tuple. When one scope holds several, prefix the error: `[repo_error, repo]`. Do not write `try` and `catch` anywhere else.
- Import `safe` from one module of the project, such as `common/safe.js`. Its default transformer logs the caught error, so callers do not log it again.
- Wrap the definition, not the call: `const request = safe(async (url) => ...)`, not `safe(request)(url)`.

Exception: wrap the call when the function comes from outside the module, such as a plugin or a scheduled task: `safe(action.execute)(scheduled)`.

## ESLint Config

Save as `eslint.config.js`.

```js
import js from '@eslint/js';
import globals from 'globals';

const config = [
  {
    ignores: ['dist/**', 'node_modules/**', '.scratchpad/**'],
  },
  js.configs.recommended,
  {
    files: ['src/**/*.js'],

    languageOptions: {
      ecmaVersion: 'latest',
      sourceType: 'module',
      globals: {
        ...globals.builtin, ...globals.node, ...globals.es2020,
      },
    },

    linterOptions: {
      reportUnusedDisableDirectives: 'error',
    },

    rules: {
      'no-unused-vars': ['error', { argsIgnorePattern: '^_' }],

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
    files: ['tests/**/*.js'],

    languageOptions: {
      ecmaVersion: 'latest',
      sourceType: 'module',
      globals: {
        ...globals.builtin, ...globals.node,
      },
    },

    rules: {
      'no-unused-vars': ['error', { argsIgnorePattern: '^_' }],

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

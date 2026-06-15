# Lodash Tree Shaking & On-Demand Loading Best Practices

## Overview

Lodash is distributed as a UMD module (`lodash.js`) — a single self-executing function that
exposes the entire `_` namespace. Because all ~300 methods are defined inside one IIFE with
internal cross-references, **no bundler can perform Tree Shaking on `import _ from 'lodash'`**.

This guide covers every viable approach to reduce Lodash's footprint in your production bundle,
with configuration examples for mainstream build tools and measured size comparisons.

## Bundle Size Baseline

| Build                       | Raw       | Gzipped   |
|-----------------------------|-----------|-----------|
| `lodash` (full)             | 550.0 kB  | 96.1 kB   |
| `lodash.min.js`             | 71.7 kB   | 25.3 kB   |
| `lodash/core`               | 117.1 kB  | 24.3 kB   |
| `lodash/fp`                 | 30.2 kB   | 7.0 kB    |
| Single method (e.g. `debounce`) | ~2–5 kB | ~0.8–1.5 kB |

> Data measured against `lodash@4.18.1` dist output.
> "Single method" varies by function and its transitive internal dependencies.

---

## Approach 1: Cherry-Pick via Per-Method Packages

The most reliable method — works with **every** bundler, zero plugin required.

```js
// BAD — pulls in the entire 550 kB library
import _ from 'lodash';
_.debounce(fn, 300);
_.get(obj, 'a.b');

// GOOD — only the modules you actually use
import debounce from 'lodash/debounce';
import get from 'lodash/get';

debounce(fn, 300);
get(obj, 'a.b');
```

Each method is published as a standalone CommonJS module under `lodash/<method>`.
Internal dependencies are resolved by the module graph, so you only pay for what you use.

### FP variant

```js
import curry from 'lodash/fp/curry';
import pipe from 'lodash/fp/pipe';
```

### Category imports

```js
// Loads all methods in a category (use sparingly)
import array from 'lodash/array';
```

---

## Approach 2: lodash-es + Tree Shaking

[`lodash-es`](https://www.npmjs.com/package/lodash-es) republishes every Lodash method as
an ES module with `export` statements. Modern bundlers can then eliminate unused exports.

### Install

```shell
npm install lodash-es
```

### Usage

```js
// Named imports — unused exports are eliminated at build time
import { debounce, get, cloneDeep } from 'lodash-es';
```

### Caveats

- `lodash-es` is **not** fully Tree-Shakeable in practice. Many methods reference shared
  internal modules (`_baseGet`, `_root`, etc.) that form a dense dependency graph.
  You typically recover 40–70 % of the full build, not 100 % of unused code.
- `lodash-es` does **not** work in Node.js (`require('lodash-es')` fails).
  Use it only for browser-targeted bundles.
- Always verify output size with a bundle analyzer (see [Verification](#verification)).

### Webpack (v4 / v5)

No extra configuration needed. Ensure:

```js
// webpack.config.js
module.exports = {
  mode: 'production',        // enables Tree Shaking
  optimization: {
    usedExports: true,       // mark unused exports (default in production)
    sideEffects: true,       // respect package.json "sideEffects" field
  },
};
```

### Vite (v4 / v5 / v6)

Vite uses Rollup for production builds. Tree Shaking is enabled by default.

```js
// vite.config.js — typically no changes needed
import { defineConfig } from 'vite';

export default defineConfig({
  build: {
    rollupOptions: {
      treeshake: true,       // default: true
    },
  },
});
```

### Rollup

```js
// rollup.config.mjs
import { nodeResolve } from '@rollup/plugin-node-resolve';
import commonjs from '@rollup/plugin-commonjs';

export default {
  input: 'src/index.js',
  output: { file: 'dist/bundle.js', format: 'es' },
  treeshake: true,           // default: true
  plugins: [nodeResolve(), commonjs()],
};
```

### esbuild

```shell
esbuild src/index.js --bundle --minify --tree-shaking=true --outfile=dist/bundle.js
```

> esbuild's Tree Shaking is on by default for `--bundle`. It removes unused ESM exports
> but shares the same internal-dependency limitation as other bundlers with `lodash-es`.

---

## Approach 3: babel-plugin-lodash

Automatically transforms `import _ from 'lodash'` into per-method cherry-picked imports
at compile time. This lets you keep the familiar `_.method()` syntax in source code while
getting the bundle-size benefit of Approach 1.

### Install

```shell
npm install --save-dev babel-plugin-lodash
```

### Babel configuration

```json
// .babelrc  or  babel.config.json
{
  "plugins": ["lodash"]
}
```

### What it does

```js
// Source (what you write)
import _ from 'lodash';
_.debounce(fn, 300);
_.get(obj, 'a.b.c');

// Compiled output (what the bundler sees)
import _debounce from 'lodash/debounce';
import _get from 'lodash/get';
_debounce(fn, 300);
_get(obj, 'a.b.c');
```

### Options

```json
{
  "plugins": [
    ["lodash", {
      "id": ["lodash", "lodash-es", "lodash/fp"],
      "cwd": "."
    }]
  ]
}
```

| Option | Default         | Description                                    |
|--------|-----------------|------------------------------------------------|
| `id`   | `["lodash"]`    | Module specifiers to transform                 |
| `cwd`  | `"."`           | Working directory for resolving per-method paths|

---

## Approach 4: lodash-webpack-plugin (Webpack Only)

Replaces Lodash's feature-detection and polyfill branches with smaller stubs.
This is a **complement** to the approaches above, not a replacement.

### Install

```shell
npm install --save-dev lodash-webpack-plugin
```

### Webpack configuration

```js
// webpack.config.js
const LodashModuleReplacementPlugin = require('lodash-webpack-plugin');

module.exports = {
  // ...
  plugins: [
    new LodashModuleReplacementPlugin({
      // Enable only the features you use:
      cloning: true,
      collections: true,
      paths: true,
      shorthands: true,
    }),
  ],
};
```

### Available feature flags

| Flag            | What it enables                                       |
|-----------------|-------------------------------------------------------|
| `shorthands`    | Iteratee shorthands (`_.map(arr, 'prop')`)            |
| `cloning`       | `_.clone`, `_.cloneDeep`                              |
| `currying`      | `_.curry`, `_.curryRight`                             |
| `caching`       | `_.memoize`, `_.memoize.Cache`                        |
| `collections`   | Methods that iterate collections                      |
| `exotics`       | Support for buffers, typed arrays, etc.               |
| `guards`        | Guard checks for arguments object, DOM nodes          |
| `metadata`      | Function metadata (`_.memoize` cache, etc.)           |
| `deburring`     | Unicode deburring in `_.words`, `_.deburr`            |
| `unicode`       | Full Unicode support in string methods                |
| `chaining`      | `_(...).value()` wrapper chain                       |
| `memoizing`     | `_.memoize` support                                   |
| `coercions`     | Type coercion in `_.toInteger`, etc.                  |
| `paths`         | Deep property paths (`_.get(obj, 'a[0].b')`)         |
| `placeholders`  | Argument placeholders in `_.partial`, `_.curry`       |

> Omitting unused feature flags can reduce the full build by **10–35 %**.

---

## Approach 5: Aliasing `lodash` to `lodash-es` in Bundlers

If your codebase already uses `import _ from 'lodash'` everywhere and migrating to
`lodash-es` is impractical, configure an alias so the bundler resolves `lodash` → `lodash-es`.

### Webpack

```js
// webpack.config.js
module.exports = {
  resolve: {
    alias: {
      lodash: 'lodash-es',
    },
  },
};
```

### Vite

```js
// vite.config.js
export default defineConfig({
  resolve: {
    alias: {
      lodash: 'lodash-es',
    },
  },
});
```

### Rollup

```js
// rollup.config.mjs
import alias from '@rollup/plugin-alias';

export default {
  plugins: [
    alias({
      entries: [{ find: 'lodash', replacement: 'lodash-es' }],
    }),
  ],
};
```

---

## Approach Comparison

| Approach              | Effort | Size Reduction | Bundler Agnostic | Node.js Compatible |
|-----------------------|--------|----------------|-------------------|--------------------|
| Cherry-pick imports   | Medium | ★★★★★          | Yes               | Yes                |
| `lodash-es`           | Low    | ★★★☆☆          | Yes               | No                 |
| `babel-plugin-lodash` | Low    | ★★★★★          | Yes (via Babel)   | Yes                |
| `lodash-webpack-plugin` | Low  | ★★☆☆☆          | No (Webpack only) | Yes                |
| Bundler alias         | Low    | ★★★☆☆          | Varies            | No                 |

---

## Recommended Strategies by Project Type

### Small project (≤10 Lodash methods used)

Use **cherry-pick imports** directly. No tooling required.

```js
import debounce from 'lodash/debounce';
import throttle from 'lodash/throttle';
import get from 'lodash/get';
```

### Medium project (10–50 methods, Webpack)

Combine **`babel-plugin-lodash`** + **`lodash-webpack-plugin`** for maximum reduction
with minimal code changes.

### Medium project (10–50 methods, Vite / Rollup)

Use **`lodash-es`** with named imports, optionally combined with a bundler alias.

```js
import { debounce, throttle, get } from 'lodash-es';
```

### Large project (50+ methods, or `_.method()` used pervasively)

1. Install `babel-plugin-lodash` — keeps existing `_.method()` syntax
2. Add `lodash-webpack-plugin` if using Webpack
3. Migrate hot paths to native equivalents where feasible (see below)

---

## Native JavaScript Alternatives

Before reaching for a Lodash method, consider whether a native equivalent exists.
Modern JavaScript (ES2015+) covers many common use cases:

| Lodash                  | Native Alternative                                    |
|-------------------------|-------------------------------------------------------|
| `_.map(arr, fn)`        | `arr.map(fn)`                                         |
| `_.filter(arr, fn)`     | `arr.filter(fn)`                                      |
| `_.find(arr, fn)`       | `arr.find(fn)`                                        |
| `_.includes(arr, val)`  | `arr.includes(val)`                                   |
| `_.keys(obj)`           | `Object.keys(obj)`                                    |
| `_.values(obj)`         | `Object.values(obj)`                                  |
| `_.entries(obj)`        | `Object.entries(obj)`                                 |
| `_.assign(a, b)`        | `Object.assign({}, a, b)` or `{ ...a, ...b }`        |
| `_.flatten(arr)`        | `arr.flat()`                                          |
| `_.uniq(arr)`           | `[...new Set(arr)]`                                   |
| `_.isArray(val)`        | `Array.isArray(val)`                                  |
| `_.isString(val)`       | `typeof val === 'string'`                             |
| `_.isNil(val)`          | `val == null`                                         |
| `_.noop()`              | `() => {}`                                            |
| `_.identity(val)`       | `val => val`                                          |
| `_.repeat(str, n)`      | `str.repeat(n)`                                       |
| `_.startsWith(s, p)`    | `s.startsWith(p)`                                     |
| `_.endsWith(s, p)`      | `s.endsWith(p)`                                       |
| `_.trim(str)`           | `str.trim()`                                          |
| `_.padStart(str, n, c)` | `str.padStart(n, c)`                                  |

> **Keep Lodash for**: `debounce`, `throttle`, `cloneDeep`, `get`, `set`, `merge`,
> `isEqual`, `groupBy`, `sortBy`, `template`, and other methods with non-trivial
> edge-case handling that native APIs don't cover.

---

## Verification

Always measure actual output rather than relying on estimates.

### webpack-bundle-analyzer

```shell
npm install --save-dev webpack-bundle-analyzer
```

```js
// webpack.config.js
const { BundleAnalyzerPlugin } = require('webpack-bundle-analyzer');

module.exports = {
  plugins: [new BundleAnalyzerPlugin()],
};
```

### Vite — `rollup-plugin-visualizer`

```shell
npm install --save-dev rollup-plugin-visualizer
```

```js
// vite.config.js
import { visualizer } from 'rollup-plugin-visualizer';

export default defineConfig({
  plugins: [visualizer({ open: true })],
});
```

### Quick CLI check with `source-map-explorer`

```shell
npm install --save-dev source-map-explorer
npx source-map-explorer dist/**/*.js
```

### Manual size check

```shell
# Build, then compare:
npx webpack --profile --json > stats.json
# Or for a quick gzip size:
gzip -c dist/bundle.js | wc -c
```

---

## Common Pitfalls

### 1. `import _ from 'lodash'` defeats Tree Shaking

The default import loads the entire UMD bundle. Even with `lodash-es`,
the default import (`import _`) prevents named-export elimination.

```js
// BAD
import _ from 'lodash-es';      // pulls everything
_.debounce(fn, 300);

// GOOD
import { debounce } from 'lodash-es';  // only what you use
```

### 2. Side-effect imports

```js
// BAD — executes the module for its side effects, includes everything
import 'lodash';
```

### 3. Mixing `lodash` and `lodash-es`

Installing both packages causes duplicate copies in the bundle. Pick one.

### 4. `require()` bypasses Tree Shaking

```js
// BAD — CommonJS require is opaque to static analysis
const _ = require('lodash');
```

Use ESM `import` statements exclusively.

### 5. Re-exporting from a barrel file

```js
// utils/index.js — BAD: re-exports force bundler to include everything
export { default as debounce } from 'lodash/debounce';
export { default as get } from 'lodash/get';
// ...50 more methods
```

Even if the consumer only imports `debounce`, some bundlers cannot eliminate
the other re-exports. Import directly from `lodash/<method>` instead.

### 6. `lodash-webpack-plugin` alone is insufficient

The plugin removes feature-detection branches (saving ~10–35 %), but does **not**
eliminate unused methods. Combine it with cherry-pick imports or `babel-plugin-lodash`.

---

## ESLint Enforcement

Prevent accidental full imports with [`eslint-plugin-lodash`](https://www.npmjs.com/package/eslint-plugin-lodash):

```shell
npm install --save-dev eslint-plugin-lodash
```

```js
// eslint.config.mjs  (flat config)
import lodash from 'eslint-plugin-lodash';

export default [
  {
    plugins: { lodash },
    rules: {
      'lodash/import-scope': ['error', 'method'],   // require per-method imports
      'lodash/prefer-lodash-method': 'off',          // optional: prefer native
    },
  },
];
```

---

## Summary

1. **Never** use `import _ from 'lodash'` in production code.
2. **Prefer** `import method from 'lodash/method'` — zero config, best reduction.
3. **Use** `babel-plugin-lodash` if you want to keep `_.method()` syntax.
4. **Add** `lodash-webpack-plugin` on Webpack projects for extra savings.
5. **Consider** `lodash-es` for ESM-native projects (Vite, Rollup).
6. **Replace** simple utilities with native JS where feasible.
7. **Verify** with a bundle analyzer — don't guess.

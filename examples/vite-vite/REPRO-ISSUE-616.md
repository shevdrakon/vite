# Reproduction: Remote entry deadlock when shared React ends up in entry chunk

**Issue:** https://github.com/module-federation/vite/issues/616

## What this reproduces

When a **remote** bundles a shared dependency (`react`) into the **entry chunk**,
the app can silently hang in production builds. No errors are logged.

This repo reproduces the issue **inside `vite-remote`** by importing a non-shared
library (`react-router`) from the entry file, which **transitively pulls React
into the entry chunk**.

---

## Root cause (why it hangs)

Module Federation rewrites shared module imports with **top-level `await`**. The
intended load sequence is:

1. Load `main.js` (entry) — small, no shared modules
2. Load `remoteEntry.js` — registers shared promises
3. Load app chunks
4. Shared `await` resolves

When **React is inside the entry chunk**, the sequence breaks:

1. `main.js` loads and contains `react`
2. `main.js` hits `await` for shared `react`
3. `remoteEntry.js` hasn’t executed yet → no promise exists
4. **Deadlock** — app silently freezes

---

## Changes made (vite-remote)

### 1) `vite-remote/src/main.withRouter.jsx` (new entry)

Static import of `react-router` from the entry file. This is a **non-shared
dependency** that transitively imports React, forcing React into the entry
chunk.

### 2) `vite-remote/index.html` (modified)

The entry script now points to `main.withRouter.jsx`.

### 3) `vite-remote/package.json`

Adds:

- `react-router`
- `react-router-dom`

### 4) `vite-remote/vite.config.js`

Production build is configured to make the output easier to inspect:

- `minify: false`

---

## Steps to reproduce

```bash
# 1. Install deps (repo root)
pnpm install

# 2. Build + preview the remote
cd examples/vite-vite/vite-remote
pnpm build
pnpm preview
```

Then open:

```
http://localhost:5176/testbase/
```

---

## Expected

Remote renders normally.

## Actual

**Silent hang** — blank page, no console errors.
The shared React `await` in the entry chunk never resolves.

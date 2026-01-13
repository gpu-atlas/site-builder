# site-builder Plan

## Goal

Bring `site-builder` to a Bun + Vite + Preact baseline, then add a minimal SSG/prerender pipeline and data ingestion.

## Step 1 — Vite + Preact baseline (Bun)

**Outcome:** You can run a dev server and build a static bundle using Bun, while preserving existing tooling configs.

**Commands (run in `site-builder/`):**

1. Scaffold Vite + Preact (TypeScript) in a subdir to avoid clobbering tooling:

```bash
bunx create-vite tmp-vite --template preact-ts
```

2. Install deps in the subdir (if not already installed):

```bash
bun install --cwd tmp-vite
```

3. Move/merge the Vite scaffold into repo root (preserve existing configs like biome/commitlint/lefthook). Suggested merge list:
   * Move `tmp-vite/index.html` to repo root `index.html`.
   * Move `tmp-vite/vite.config.ts` to repo root.
   * Move `tmp-vite/src/` into repo root `src/` (overwrite if empty).
   * Move `tmp-vite/public/` into repo root `public/` (overwrite if empty).
   * Merge `tmp-vite/package.json` into repo root `package.json` (scripts + deps).
   * Remove the scaffold dir once merged: `rm -rf tmp-vite`.
4. Run dev server from repo root:

```bash
bun run dev
```

5. Build:

```bash
bun run build
```

**Expected files:**

* `vite.config.ts`
* `index.html`
* `src/main.tsx`, `src/App.tsx`

**Definition of done:** `bun run dev` loads a Preact app and `bun run build` completes without errors.

***

## Step 2 — Project layout alignment (no SSG yet)

**Outcome:** The repo structure matches the architecture in `docs/overview.md`.

**Commands:**

```bash
mkdir -p build posts public src/routes src/components
```

**Checklist:**

* `build/` for data compilation + prerender scripts.
* `posts/` for markdown blog posts.
* `public/` for static assets.
* `src/routes/` and `src/components/` for app structure.

**Definition of done:** App still runs and routes can be scaffolded later.

***

## Step 3 — Minimal prerender / SSG (custom script)

**Outcome:** Static HTML for key routes is produced at build time.

**Commands (example flow):**

1. Run Vite build:

```bash
bun run build
```

2. Run prerender script (once added):

```bash
bun run prerender
```

**Notes:**

* Use a custom Bun prerender script that imports the app and renders routes with `preact-render-to-string`.
* Use Preact Router for routing; the prerender script will iterate a route list.
* Start with `/` and `/blog` only, then extend to `/blog/:slug`.

**Definition of done:** `dist/index.html` and `dist/blog/index.html` are fully rendered HTML.

***

## Step 4 — Data and markdown ingestion

**Outcome:** GPU data and posts are compiled into artifacts the site uses.

**Commands (example flow):**

1. Compile data (once script exists):

```bash
bun run compile:data
```

2. Compile posts (once script exists):

```bash
bun run compile:posts
```

3. Full build pipeline (once wired):

```bash
bun run build
```

**Notes:**

* These commands depend on scripts you’ll add later.
* Keep them separate at first for debugging.

**Definition of done:** `dist/data.json` exists and `/blog/:slug` pages are generated.

***

## Notes

* Keep Bun as the runtime and script runner.
* Do not commit `dist/` unless explicitly requested.
* Prefer incremental milestones: make the app run first, then add SSG, then data.
* Use `gpu-data` as a git submodule (path to be finalized).

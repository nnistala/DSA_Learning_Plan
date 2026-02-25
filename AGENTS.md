# AGENTS.md

## Cursor Cloud specific instructions

### Project overview

Single-service Next.js 14 static site (DSA Learning Plan). All code lives in `/workspace/app/`. No backend, no database, no Docker.

### Running the dev server

```bash
cd app && yarn dev
```

The server starts on `http://localhost:3000` by default.

### Build

```bash
cd app && yarn build
```

Builds a static export to the `out/` directory. The `next.config.js` sets `output: 'export'`, `eslint.ignoreDuringBuilds: true`, and `typescript.ignoreBuildErrors: true`.

### Linting

`yarn lint` (which runs `next lint`) does **not** work due to a pre-existing incompatibility: the codebase pins ESLint 9.24.0 and `eslint-plugin-react-hooks` 4.6.0. ESLint 9 removed legacy API methods (`context.getSource`) that the react-hooks plugin 4.x relies on, and Next.js 14's `next lint` uses removed ESLint options (`useEslintrc`, `extensions`, etc.). This is not an environment issue — it is a dependency version conflict in `package.json`.

### Key caveats

- **No lockfile committed.** Both `yarn.lock` and `package-lock.json` are in `.gitignore`. Running `yarn install` will resolve fresh versions for transitive dependencies each time.
- **`.yarnrc.yml` references `/opt/hostedapp/node/yarn/cache`** as cache folder. Yarn Classic (1.x, which is installed) ignores this file, so it has no effect. If the project ever migrates to Yarn Berry, this path may need updating.
- **No automated tests.** There is no test framework configured and no test scripts in `package.json`.
- **Seed script is dead code.** `app/scripts/seed.ts` references `@prisma/client` but Prisma is not installed and there is no schema. Ignore it.
- **GitHub Pages deployment.** In production builds, `basePath` and `assetPrefix` are set to `/DSA_Learning_Plan` via `NODE_ENV === 'production'` checks in `next.config.js`. Local dev uses empty base path.

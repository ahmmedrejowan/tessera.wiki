# Building from source

```bash
git clone https://github.com/ahmmedrejowan/tessera.git
cd tessera
npm install
```

Node 24 or newer. Nothing else is needed: Kopia, rclone and Syncthing are only fetched by the app
if you turn on backups or sync.

## Running it

```bash
npm run dev          # the app, with the window reloading as you save
```

`TESSERA_USER_DATA=/tmp/somewhere npm run dev` runs it against a throwaway data folder, which is
the easy way to try first-run behaviour without touching your own library.

## Checking it

```bash
npm run typecheck    # both TypeScript projects
npm test             # the unit tests
npm run build        # bundle main, preload and renderer
npm run test:e2e     # drive the built app: needs npm run build first
```

The end to end suite starts the real app with a throwaway data folder, one test at a time. Run one
file with `node test/e2e/run.mjs agents`.

## Packaging

```bash
npm run package      # an unpacked app in release/, for a quick look
npm run dist         # installers for this computer
```

macOS builds are signed ad hoc (`scripts/adhoc-sign.cjs`) unless certificates are present. The
release workflow signs and notarises when the repository has the secrets for it, and otherwise
produces the same unsigned builds anyone can make.

## The repository

- `src/` the app. See [Architecture](Architecture).
- `test/` unit tests, and `test/e2e/` the ones that drive the app.
- `build/` icons, entitlements, the electron-builder config.
- `scripts/` icon generation, ad-hoc signing, screenshots, release notes.
- `.github/workflows/` CI on three systems, and the release builds.

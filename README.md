# PoC 1 Portability Sample

This folder is disposable synthetic test content for PoC 1. It is a minimal Vite + TypeScript static frontend with one page. It is not part of any application and contains no real project data.

## Purpose

- Show a visible synthetic identity and the fixed public marker `HYDRA_PORTABILITY_SAMPLE_OK`. The marker is required by the approved test plan and is not branding.
- Prepare a small static site for a later, separately approved Render Free static-site test.
- Keep the project small: one HTML page, one TypeScript entry, one CSS file, one SVG marker, and two pinned dev dependencies.

## Status

Dependency security remediation and a recorded local build verification were completed on 2026-12-19. Vite was updated from 6.0.7 to 6.4.6 to remove the reported Vite and esbuild findings; TypeScript remains 5.7.2. The pinned dependencies are installed and `package-lock.json` is generated. In the recorded verification run, `npm ci`, `npm run typecheck`, `npm run build`, and `npm audit` passed with Node.js `v26.13.0` and npm `12.2.1`. The last recorded `npm audit` result was 0 vulnerabilities. These commands were not rerun for this documentation update. No server is started. No Git repository, account, remote repository, service, or deployment is created.

## Dependencies

- Vite `6.4.6` (dev dependency)
- TypeScript `5.7.2` (dev dependency)
- No runtime dependencies
- `package-lock.json` is present and pins the resolved dependency tree for `npm ci`.

## Recorded toolchain warning and audit

The following are recorded results from the local verification on 2026-12-19 with Node.js `v26.13.0` and npm `12.2.1`. They were not rerun for this documentation update.

- In that recorded run, npm `12.2.1` blocked the `esbuild@0.25.12` postinstall script because it was not covered by `allowScripts`.
- The installation and subsequent build succeeded using the installed Windows binary.
- The warning was not suppressed or bypassed.
- No additional install scripts were authorized.
- The last recorded `npm audit` result was 0 vulnerabilities.

## Build settings

- Type check: `npm run typecheck` (`tsc --noEmit`)
- Production build: `npm run build` (`vite build`)
- Vite configuration: `vite.config.ts` sets `build.outDir` to `"dist"` and `emptyOutDir` to `true`
- Expected output directory: `dist/`
- Later Render build command: `npm ci && npm run typecheck && npm run build`
- Later Render publish directory: `dist`

These commands passed in the recorded local build verification on 2026-12-19 and were not rerun for this documentation update. The future approved experiment must run them only inside this synthetic folder.

## Intended later Render test

After separate owner approval and an actual-interface check, this page may go into a new public disposable repository and deploy once as a Render Free static site. Stop if the signup or deployment interface requests a payment method or shows a paid requirement. Stay far below the documented Hobby 5 GB monthly outbound bandwidth and included pipeline minutes. Delete the Render service, public repository, and local copy immediately after evidence is recorded.

## Files

- `index.html` - static page with title, identity, and fixed marker
- `src/main.ts` - sets the `data-poc1="ok"` attribute and imports CSS
- `src/styles.css` - simple local layout and styles
- `public/marker.svg` - small local SVG marker
- `package.json` - scripts and pinned dev dependencies
- `package-lock.json` - lockfile for `npm ci`
- `tsconfig.json` - strict TypeScript check settings
- `vite.config.ts` - Vite build configuration
- `.gitignore` - ignores `node_modules/` and `dist/`
- `MANIFEST.sha256` - SHA-256 hashes for project files except the manifest itself (excludes generated `node_modules/` and `dist/`)
- `README.md` - this file

Verify the manifest from this folder with:

```sh
sha256sum -c MANIFEST.sha256
```

## Boundaries

This sample must not include application source, accounts, analytics, tracking, credentials, secrets, environment files, or user data. Do not add external APIs, remote fonts, CDNs, or other network calls.

# PoC 1 Portability Sample

This folder is disposable synthetic test content for PoC 1. It is a minimal Vite + TypeScript static frontend with one page. It is not part of any application and contains no real project data.

## Purpose

- Show a visible synthetic identity and the fixed public marker `HYDRA_PORTABILITY_SAMPLE_OK`. The marker is required by the approved test plan and is not branding.
- Provide a small static site for the approved Render Free static-site test.
- Keep the project small: one HTML page, one TypeScript entry, one CSS file, one SVG marker, and two pinned dev dependencies.

## Status

Dependency security remediation and a recorded local build verification were completed on 2026-12-19. Vite was updated from 6.0.7 to 6.4.6 to remove the reported Vite and esbuild findings; TypeScript remains 5.7.2. The pinned dependencies are installed and `package-lock.json` is generated. In the recorded verification run, `npm ci`, `npm run typecheck`, `npm run build`, and `npm audit` passed with Node.js `v26.13.0` and npm `12.2.1`. The last recorded `npm audit` result was 0 vulnerabilities. These commands were not rerun for this documentation update.

The project is published in the public repository `https://github.com/hydramediastudios/hydra-compute-poc1-synthetic` on the default branch `main`. Commit `40f80d89d2d384007873bbc9d526da13412b7908` deployed successfully as a Render Static Site at `https://hydra-compute-poc1-synthetic.onrender.com`. The live page was opened and verified: the visible title `PoC 1 Portability Sample`, the visible synthetic content, and the fixed public marker `HYDRA_PORTABILITY_SAMPLE_OK` were confirmed. No payment method was requested or entered.

This deployment proves only a small synthetic static-site workload. It does not prove portability of full Hydra applications or isolated workers.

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
- Render branch: `main`
- Render build command: `npm ci && npm run typecheck && npm run build`
- Render publish directory: `dist`

These commands passed in the recorded local build verification on 2026-12-19 and were not rerun for this documentation update. The Render Static Site uses the same build command and publish directory.

## Deployment record

- Public repository: `https://github.com/hydramediastudios/hydra-compute-poc1-synthetic`
- Default branch: `main`
- Deployment commit: `40f80d89d2d384007873bbc9d526da13412b7908`
- Render Static Site: `https://hydra-compute-poc1-synthetic.onrender.com`
- Result: Deployment succeeded and the live page was verified.
- Live checks: Visible title `PoC 1 Portability Sample`, visible synthetic content, and marker `HYDRA_PORTABILITY_SAMPLE_OK`.
- Payment: No payment method was requested or entered.
- Scope: This proves only a small synthetic static-site workload, not portability of full Hydra applications or isolated workers.

No databases, web services, persistent disks, environment secrets, custom domains, analytics, or other services were added.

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

# Stackline changelog

## 1.1.1

- Development and build dependencies moved to fixed releases: `terser` 5.51.4 (CVE-2026-140012), `vite` 8.4.4 (CVE-2026-140097).
- CI and release builds run on the Node.js 24.24.0 security release (Node.js 22 and 26 lanes moved to 22.24.0 and 26.15.1 where tested).
- `npm audit` of the development install reports 0 vulnerabilities (previously 2).

## 1.1.0

- Synchronize runtime files and type declarations with tslib 2.9.1.
- Include upstream tests for additional import-extension mappings and case matching.
- Refresh consumer tooling and verify packed CJS/ESM behavior and zero audit findings.

## 1.0.0

- Adopt maintenance from `tslib@2.8.1` with preserved source history and license.
- Maintenance adoption with preserved runtime payload. No runtime defect correction is claimed. Reports remain visible for subsequent targeted reproduction.
- Add tested, reproducible artifact publication with npm provenance and immutable release evidence.

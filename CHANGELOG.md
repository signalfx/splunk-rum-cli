# Changelog

All notable changes to this project will be documented in this file.

## Version 2.0.0

### Breaking Changes

- Raised the minimum supported Node.js version from 18 to 22.23.5 (#169).

### Security

- Updated `axios` (1.16.0 → 1.22.0) and `follow-redirects` (1.16.0 → 1.16.3) (#152, #166, #168, #171, #174).
- Updated `glob` (11.1.0 → 14.0.9) and its `minimatch` dependency (10.2.5 → 11.0.8) (#170, #173).
- Updated `brace-expansion` to 1.1.22, 2.1.8, and 5.1.4 and `js-yaml` to 3.15.3 and 4.3.3 (#159, #160, #167, #173).
- Updated `@babel/core` to 7.29.7 and `cross-spawn` to 7.1.2 (#161, #173).

### Maintenance

- Pinned local development and GitHub Actions to Node.js 24.22.3 and updated `actions/setup-node` to 7.2.0 (#169, #172).
- Updated the GitLab SAST template reference (#158).

## Version 1.0.1

### Changed

- Updated API endpoint domain from `*.signalfx.com` to `*.observability.splunkcloud.com` for Android, iOS dSYM, and source map uploads (#145).

### Security

- Upgraded `axios` (1.8.2 → 1.13.2) and `glob` (11.0.0 → 11.1.0) to address security vulnerabilities (#143).
- Upgraded `axios` (→ 1.15.0) and `minimatch` (→ 10.2.5) to address security vulnerabilities (#148).
- Applied grouped security updates: `axios` (1.15.0 → 1.16.0), `form-data` (4.0.5 → 4.0.6), `picomatch` (2.3.1 → 2.3.2, CVE-2026-33671 / CVE-2026-33672), and `flatted` (3.3.1 → 3.4.2, CWE-1321) (#149).

### Maintenance

- Bumped `@typescript-eslint/eslint-plugin` from 8.14.0 to 8.64.0 (#130).
- Bumped `actions/setup-node` from 4.1.0 to 7.0.0 in CI (#128).

## Version 1.0.0

This is the first official release of the project.

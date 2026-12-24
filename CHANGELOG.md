# Changelog

This project follows [Semantic Versioning](https://semver.org/).

## 0.1.1

### Fixed

- Import `index.scss` and `App.scss` instead of `.css` files that were never in the repository, and declare `sass` so that the build can compile them.
- Remove the `@mui/material` theme from `index.tsx`. The package was never declared and no component used the theme.

### Changed

- Declare the supported Node.js range (22 or newer) in `package.json`. No version was declared before.

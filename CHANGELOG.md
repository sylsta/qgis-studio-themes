# Changelog

Notable changes to QGIS Studio Themes. Earlier versions are described in the
`changelog` field of `metadata.txt`, which QGIS's Plugin Manager shows.

## Unreleased

### Added

- Continuous integration (GitHub Actions) on every push and pull request: lint (ruff), checks of the metadata, themes, SVG files and translations, and tests of the plugin in QGIS 4.0, 4.2 and 4.4.
- For developers: how to run the tests locally, in `tests/README.md`.

### Fixed

- Ribbon: toolbar fields (snapping tolerance and units, plugins' combo boxes and search fields) no longer disappear from the ribbon, and no longer cover buttons once back on their toolbar.
- Panels stay readable after switching themes without restarting QGIS (dark text on a dark background, or the reverse).
- List by Data Source: a password written in a service's address is no longer shown.
- List by Data Source: legend symbols are shown, and an opened legend stays open when the list updates.
- List by Data Source: virtual rasters are no longer listed as web services.

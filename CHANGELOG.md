# Changelog

All notable changes to this project are documented in this file.

This project uses CalVer in the `YYYY.MM.DD` format.

## [Unreleased]

### Added
- The interface translation for the browser's own language is stored when the
  app is installed, so the interface is translated offline from the first start.

### Fixed
- A new version now waits until all viewer windows are closed. Before, an update
  that arrived while the viewer was open left it unable to open PDFs until it
  was reloaded.
- On `localhost`, files come from the running server first: edits show on
  reload, and other projects on the same port no longer open the PDF viewer.
- PDFs with an uppercase `.PDF` extension are no longer cached.

## [2026.12.25]

### Fixed
- CMaps, standard fonts, toolbar images, and the fallback locale are now cached
  when the app is installed, so PDFs that need them (including many Japanese
  PDFs) work offline after a single online visit.

## [2026.08.31]

### Added
- Installable PWA metadata and Yomitan PDF Viewer icons for the browser and
  installed app.
- A three-bar toolbar menu for viewer configuration and additional controls.

# Changelog

## 1.0.4

### Patch Changes

- 9327ca4: Maps are built in popover previews instead of an empty box (needs Quartz 5.6, which announces previews with a `popover` event).

## 1.0.3

### Patch Changes

- 0cab34c: Map images load on sites served under a base path (`/sub/assets/world.svg`, was `/assets/world.svg`, a 404). The page no longer contains the build machine's absolute paths to the map images.

## 1.0.2

### Patch Changes

- c4fe2bd: Bundles `@quartz-community/utils` 1.1.0: a short wikilink to an Obsidian folder note (`[[Topic]]` for `Topic/Topic.md`) reaches the folder page, and anchors to headings use the same slug as heading ids. `github-slugger` is no longer a dependency of this plugin.

## 1.0.1

### Patch Changes

- 9601667: Releases are published from GitHub Actions with npm trusted publishing, so each version on npm now carries provenance linking it to the commit and workflow that built it. No changes to the package itself.

## 1.0.0

### Major Changes

- Stable 1.0 release. All `@quartz-community/*` dependencies now use `^1.0.0` ranges.

  Pre-1.0 caret ranges pinned the minor version (`^0.2.1` means `>=0.2.1 <0.3.0`), so
  published fixes to shared packages could never be resolved by dependents. Moving the
  ecosystem to 1.0 makes caret ranges behave conventionally.

## 0.1.2

### Patch Changes

- c8a6e49: Remove stale `defaultPosition: "inline"` from component manifest.

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/)
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added

- Initial Quartz community plugin template.
